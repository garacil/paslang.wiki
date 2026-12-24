# Terminal sessions on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/359086b7c5f87a2a642d3dd5615c282fe174fb35/scripts/bench/servers/termd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-termd.csv)

Each client checks a greeting, a name change, an echo, an unknown
command and a farewell. A separate writer handles each session.
Its channel can hold 64 lines. The server counts the quit before sending `bye`.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 34.41 | **33.67** | 129.23 | 115.98 |
| native | 2,000 | Peak (MiB) | 4.66 | **4.63** | 51.34 | 4.96 |
| native | 2,000 | Minor faults | 925.0 | **720.5** | 1,394.5 | 1,202.5 |
| native | 10,000 | Time (ms) | 171.83 | **164.78** | 2,232.42 | 4,164.21 |
| native | 10,000 | Peak (MiB) | 7.38 | **7.19** | 145.30 | 13.23 |
| native | 10,000 | Minor faults | 1,367.0 | **1,070.0** | 3,248.5 | 3,888.0 |
| base | 2,000 | Time (ms) | 35.00 | **33.88** | 127.45 | 112.49 |
| base | 2,000 | Peak (MiB) | 4.68 | **4.58** | 51.11 | 4.89 |
| base | 2,000 | Minor faults | 904.0 | **720.5** | 1,379.0 | 1,208.5 |
| base | 10,000 | Time (ms) | 169.69 | **164.64** | 4,178.55 | 4,169.83 |
| base | 10,000 | Peak (MiB) | 7.25 | **7.24** | 144.45 | 12.99 |
| base | 10,000 | Minor faults | 1,412.5 | **1,067.5** | 3,267.0 | 3,871.5 |

With native tuning and 10,000 sessions, the median peak was
7.19 MiB in Paslang and 13.23 MiB in Rust. The open-connection test measures idle sessions separately.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Terminal-sessions/91ed7c9833c5a2ff415ff7d7338e399242cc4cc1)

## Implementation

Each session registers a guest name in a shared map under a mutex.
Paslang starts a writer when the first line arrives. While it runs,
further messages use a bounded channel allocated on demand. The
writer exits when the queue drains. Only a final
message closes the socket, after all earlier replies. Paslang
can then reuse the record and channel for a new guest. The cache
holds at most 64 idle records. The server removes the old guest
before sending the end marker. Broadcast holds the map lock through
each send. A writer can only return a record after its last message.

Clients can make up to five connection attempts. Each greeting has
a three-second deadline. Go uses goroutines and buffered channels.
Rust uses Tokio tasks and bounded channels. None of the clients
broadcast during the timed run.

Paslang now stores 56 poll records per mapped leaf page. An amd64
processor can fit nine routines in a 16 KiB slab during concurrent
network waits. A refill asks Linux to prepare its pages for writing.
The connection check uses a temporary address buffer only after
the wait. Short line reads start with 112 bytes on the stack.

Paslang also checks how the first 2 MiB of the heap filled. With
at least eight processors and transparent huge pages enabled by
default, a new single-page span can start the second 2 MiB on a
huge page if single-page spans took at least 75% of the first.
This can raise peak RSS while reducing the number of page faults.
The policy can request one extra huge page per process on this host.

## Fixed open connections

| Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | 17.40 | **10.03** | 67.13 | 12.92 |
| 2,000 | Minor faults | 1,233.0 | **737.5** | 1,734.5 | 2,526.0 |
| 10,000 | RSS (MiB) | 77.20 | **46.57** | 257.49 | 48.06 |
| 10,000 | Minor faults | 5,559.5 | **3,357.0** | 5,754.0 | 11,648.5 |

At 10,000 sessions, Paslang used less memory than Rust in 4 of 4 rounds.
Paslang used 45.32 to 47.67 MiB
and Rust used 47.90 to 48.06 MiB.
The table gives medians of four native runs per build and load. Both
endpoints were still open after the first response. The table shows
current resident memory from Linux smaps_rollup and cumulative minor
faults from procfs at that instant. It uses a different workload from
the timed runs. [Protocol and raw data](Open-connections).

## Measurements

The [previous build](https://github.com/garacil/paslang/commit/091dcedf0fc82f334c7c50c317ca65afd84a4010) and
[new build](https://github.com/garacil/paslang/commit/359086b7c5f87a2a642d3dd5615c282fe174fb35) each ran their own client
and server. Linux 7.3.8 exposed 32 logical CPUs. Go 1.27.5 used
v3 and Rust 1.100.1 used native tuning for the native comparison.
Base used Go v1 and Rust x86-64. Each program ran six times in
each position per load and profile. No samples were dropped.
Linux transparent huge pages were set to always. The TCP counters cover the
whole host. No process had a major fault.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,618.0 | 5,842.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,908.5 | 5,876.5 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Sessions | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -0.74 (-2.2%) | -82.31 (-71.0%) | Rust |
| native | 2,000 | Peak (MiB) | -0.03 (-0.5%) | -0.33 (-6.6%) | Rust |
| native | 2,000 | Minor faults | -204.5 (-22.1%) | -482.0 (-40.1%) | Rust |
| native | 10,000 | Time (ms) | -7.05 (-4.1%) | -2,067.64 (-92.6%) | Go |
| native | 10,000 | Peak (MiB) | -0.20 (-2.7%) | -6.04 (-45.7%) | Rust |
| native | 10,000 | Minor faults | -297.0 (-21.7%) | -2,178.5 (-67.1%) | Go |
| base | 2,000 | Time (ms) | -1.12 (-3.2%) | -78.61 (-69.9%) | Rust |
| base | 2,000 | Peak (MiB) | -0.10 (-2.0%) | -0.31 (-6.3%) | Rust |
| base | 2,000 | Minor faults | -183.5 (-20.3%) | -488.0 (-40.4%) | Rust |
| base | 10,000 | Time (ms) | -5.05 (-3.0%) | -4,005.18 (-96.1%) | Rust |
| base | 10,000 | Peak (MiB) | -0.01 (-0.1%) | -5.75 (-44.3%) | Rust |
| base | 10,000 | Minor faults | -345.0 (-24.4%) | -2,199.5 (-67.3%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 41.44 | 121.74 | 0.345 | 4.36 | 41.55 | 0.105 |
| native | 10,000 | 173.64 | 2206.38 | 0.079 | 8.05 | 146.16 | 0.055 |
| base | 2,000 | 41.84 | 121.67 | 0.341 | 5.19 | 40.06 | 0.129 |
| base | 10,000 | 163.79 | 2219.33 | 0.074 | 7.99 | 140.61 | 0.057 |
