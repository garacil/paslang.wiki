# Terminal sessions on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/091dcedf0fc82f334c7c50c317ca65afd84a4010/scripts/bench/servers/termd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-termd.csv)

Each client checks a greeting, a name change, an echo, an unknown
command and a farewell. Each session has a separate writer with a
64-line channel. The server counts the quit before sending `bye`.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | **34.70** | 34.91 | 129.99 | 103.10 |
| native | 2,000 | Peak (MiB) | 6.59 | **4.58** | 41.75 | 5.07 |
| native | 2,000 | Minor faults | 1,155.0 | **814.5** | 6,260.5 | 1,215.5 |
| native | 10,000 | Time (ms) | **170.78** | 172.09 | 4,159.66 | 4,169.98 |
| native | 10,000 | Peak (MiB) | 11.42 | **6.36** | 140.31 | 12.94 |
| native | 10,000 | Minor faults | 3,795.5 | **1,355.5** | 7,478.5 | 3,862.5 |
| base | 2,000 | Time (ms) | **33.70** | 34.92 | 119.13 | 101.07 |
| base | 2,000 | Peak (MiB) | 4.67 | **4.60** | 51.20 | 4.98 |
| base | 2,000 | Minor faults | 1,146.0 | **833.0** | 1,389.0 | 1,205.5 |
| base | 10,000 | Time (ms) | 172.13 | **169.31** | 4,145.92 | 4,164.03 |
| base | 10,000 | Peak (MiB) | 11.21 | **5.28** | 142.91 | 12.92 |
| base | 10,000 | Minor faults | 3,813.0 | **1,327.5** | 4,319.5 | 3,891.5 |

At 10,000 sessions with native tuning, peak RSS fell by
5.07 MiB from the previous build. Paslang used 6.59 MiB
less than Rust. With all sessions held open, Rust used less memory.
The largest increase in Paslang time from the previous build was
3.6% at 2,000 sessions on base.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Terminal-sessions/b35933b7e70e6d817417361ca1777a6356b0175b)

## What changed

Each session registers a guest name in a shared map under a mutex.
The writer closes the socket after draining the channel. Paslang
can then reuse the record and channel for a new guest. The cache
holds at most 64 idle records. The server removes the old guest
before sending the end marker. Broadcast holds the map lock through
each send. A writer can only return a record after its last message.

Clients can make up to five connection attempts. Each greeting has
a three-second deadline. Go uses goroutines and buffered channels.
Rust uses Tokio tasks and bounded channels. None of the clients
broadcast during the timed run.

The scheduler returns groups of four finished routines for reuse
across processors. The allocator lends disjoint runs from empty
small spans. With many processors and a small live heap, the collector
starts marking earlier and checks how many pages old objects occupy.
The HTTP server passes two arguments to each connection routine and
shares a formatted Date header across connections. Short JSON replies
start with smaller output and nesting buffers.

## Fixed open connections

| Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | 18.02 | 17.44 | 56.49 | **12.93** |
| 2,000 | Minor faults | 1,506.5 | **1,216.0** | 6,224.0 | 2,546.0 |
| 10,000 | RSS (MiB) | 78.04 | 74.98 | 234.55 | **47.67** |
| 10,000 | Minor faults | 15,519.5 | 13,327.0 | 49,686.5 | **11,569.5** |

The table gives medians of four native runs per build and load. Both
endpoints were still open after the first response. The table shows
current resident memory from Linux smaps_rollup and cumulative minor
faults from procfs at that instant. It uses a different workload from
the timed runs. [Protocol and raw data](Open-connections).

## Measurements

The [previous build](https://github.com/garacil/paslang/commit/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51) and
[new build](https://github.com/garacil/paslang/commit/091dcedf0fc82f334c7c50c317ca65afd84a4010) each ran their own client
and server. Linux 7.3.8 exposed 32 logical CPUs. Go 1.27.5 used
v3 and Rust 1.100.1 used native tuning for the native comparison.
Base used Go v1 and Rust x86-64. Each program ran six times in
each position per load and profile. No samples were dropped.
The TCP counters cover the whole host. No process had a major fault.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,834.5 | 5,911.5 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,765.5 | 5,860.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Sessions | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | +0.21 (+0.6%) | -68.18 (-66.1%) | Rust |
| native | 2,000 | Peak (MiB) | -2.02 (-30.6%) | -0.49 (-9.7%) | Rust |
| native | 2,000 | Minor faults | -340.5 (-29.5%) | -401.0 (-33.0%) | Rust |
| native | 10,000 | Time (ms) | +1.31 (+0.8%) | -3,987.58 (-95.9%) | Go |
| native | 10,000 | Peak (MiB) | -5.07 (-44.4%) | -6.59 (-50.9%) | Rust |
| native | 10,000 | Minor faults | -2,440.0 (-64.3%) | -2,507.0 (-64.9%) | Rust |
| base | 2,000 | Time (ms) | +1.22 (+3.6%) | -66.15 (-65.4%) | Rust |
| base | 2,000 | Peak (MiB) | -0.07 (-1.5%) | -0.38 (-7.6%) | Rust |
| base | 2,000 | Minor faults | -313.0 (-27.3%) | -372.5 (-30.9%) | Rust |
| base | 10,000 | Time (ms) | -2.83 (-1.6%) | -3,976.61 (-95.9%) | Go |
| base | 10,000 | Peak (MiB) | -5.94 (-52.9%) | -7.64 (-59.1%) | Rust |
| base | 10,000 | Minor faults | -2,485.5 (-65.2%) | -2,564.0 (-65.9%) | Rust |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 41.26 | 131.69 | 0.313 | 5.30 | 41.54 | 0.128 |
| native | 10,000 | 173.17 | 2189.44 | 0.075 | 7.63 | 146.54 | 0.052 |
| base | 2,000 | 41.78 | 121.58 | 0.344 | 4.64 | 34.91 | 0.133 |
| base | 10,000 | 175.32 | 2196.18 | 0.080 | 7.08 | 150.36 | 0.047 |
