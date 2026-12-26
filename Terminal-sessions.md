# Terminal sessions on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/termd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-termd.csv)

Each client checks a greeting, a name change, an echo, an unknown
command and a farewell. A separate writer handles each session.
Its channel can hold 64 lines. The server counts the quit before sending `bye`.

The Ryzen 9 5950X ran all 24 orders of the four builds on 26 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 34.02 | **33.50** | 114.28 | 102.33 |
| native | 2,000 | Peak (MiB) | **4.58** | 4.59 | 51.12 | 4.96 |
| native | 2,000 | Minor faults | **707.0** | 708.0 | 1,403.5 | 1,211.5 |
| native | 10,000 | Time (ms) | 163.81 | **163.37** | 4,162.21 | 4,161.11 |
| native | 10,000 | Peak (MiB) | **7.18** | 7.20 | 142.53 | 13.14 |
| native | 10,000 | Minor faults | **1,049.0** | 1,050.5 | 3,635.5 | 3,898.0 |
| base | 2,000 | Time (ms) | 33.75 | **33.10** | 116.72 | 99.67 |
| base | 2,000 | Peak (MiB) | **4.57** | 4.59 | 51.31 | 4.96 |
| base | 2,000 | Minor faults | **698.5** | 717.0 | 1,389.5 | 1,221.5 |
| base | 10,000 | Time (ms) | 164.27 | **161.64** | 3,178.21 | 4,146.38 |
| base | 10,000 | Peak (MiB) | **7.18** | 7.19 | 148.65 | 13.35 |
| base | 10,000 | Minor faults | **1,040.0** | 1,044.0 | 3,286.0 | 3,880.5 |

With native tuning and 10,000 sessions, the median peak was
7.20 MiB in Paslang and 13.14 MiB in Rust. The new build had a lower
median time than the previous build in all four cases.
The wiki lists differences for each load and profile.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Terminal-sessions/c451d00f5ba31a93621708e55af3261787eb948a)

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

With at least 32 routines waiting for I/O, each idle worker makes
one spinning search after the initial search. It still checks for
work after leaving the spinning state and before sleeping. The
scheduler keeps its existing rule for yielding to new handlers.

Paslang stores 56 poll records per mapped leaf page. An amd64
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
| 2,000 | RSS (MiB) | **10.01** | 11.86 | 66.13 | 12.97 |
| 2,000 | Minor faults | **743.0** | 748.0 | 1,742.0 | 2,543.0 |
| 10,000 | RSS (MiB) | 43.21 | **43.20** | 229.65 | 48.11 |
| 10,000 | Minor faults | 2,602.5 | **2,464.5** | 28,027.5 | 11,658.5 |

At 10,000 sessions, Paslang used less memory than Rust in 4 of 4 rounds.
Paslang used 42.13 to 44.34 MiB
and Rust used 47.75 to 48.15 MiB.
The table gives medians of four native runs per build and load. Both
endpoints were still open after the first response. The table shows
current resident memory from Linux smaps_rollup and cumulative minor
faults from procfs at that instant. It uses a different workload from
the timed runs. [Protocol and raw data](Open-connections).

## Measurements

The [previous build](https://github.com/garacil/paslang/commit/c7e63bc3cec5f053dd9c3a143878e11d3ac8737c) and
[new build](https://github.com/garacil/paslang/commit/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311) each ran their own client
and server. Linux 7.3.8 exposed 32 logical CPUs. Go 1.27.5 used
v3 and Rust 1.100.1 used native tuning for the native comparison.
Base used Go v1 and Rust x86-64. Each program ran six times in
each position per load and profile. No samples were dropped.
Linux transparent huge pages were set to always. The TCP counters cover the
whole host. No process had a major fault.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,809.5 | 5,874.5 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,619.5 | 5,864.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Sessions | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -0.52 (-1.5%) | -68.83 (-67.3%) | Rust |
| native | 2,000 | Peak (MiB) | +0.01 (+0.2%) | -0.37 (-7.4%) | Rust |
| native | 2,000 | Minor faults | +1.0 (+0.1%) | -503.5 (-41.6%) | Rust |
| native | 10,000 | Time (ms) | -0.44 (-0.3%) | -3,997.73 (-96.1%) | Rust |
| native | 10,000 | Peak (MiB) | +0.02 (+0.2%) | -5.94 (-45.2%) | Rust |
| native | 10,000 | Minor faults | +1.5 (+0.1%) | -2,585.0 (-71.1%) | Go |
| base | 2,000 | Time (ms) | -0.65 (-1.9%) | -66.57 (-66.8%) | Rust |
| base | 2,000 | Peak (MiB) | +0.03 (+0.6%) | -0.37 (-7.4%) | Rust |
| base | 2,000 | Minor faults | +18.5 (+2.6%) | -504.5 (-41.3%) | Rust |
| base | 10,000 | Time (ms) | -2.63 (-1.6%) | -3,016.56 (-94.9%) | Go |
| base | 10,000 | Peak (MiB) | +0.01 (+0.1%) | -6.16 (-46.2%) | Rust |
| base | 10,000 | Minor faults | +4.0 (+0.4%) | -2,242.0 (-68.2%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 41.36 | 121.71 | 0.345 | 4.48 | 43.59 | 0.103 |
| native | 10,000 | 172.39 | 2208.03 | 0.079 | 6.81 | 143.93 | 0.047 |
| base | 2,000 | 41.38 | 111.63 | 0.370 | 5.67 | 42.99 | 0.132 |
| base | 10,000 | 176.21 | 1242.71 | 0.134 | 8.69 | 149.54 | 0.058 |
