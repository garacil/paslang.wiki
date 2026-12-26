# Plain HTTP on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/httpd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-httpd.csv)

Each client checks three HTTP/1.1 greetings on one connection.
A final connection checks the JSON counts for requests, connections
and errors.

The Ryzen 9 5950X ran all 24 orders of the four builds on 26 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | **28.07** | 28.40 | 128.66 | 107.79 |
| native | 2,000 | Peak (MiB) | 4.61 | 4.61 | 58.53 | 7.54 |
| native | 2,000 | Minor faults | 859.5 | **859.0** | 1,643.5 | 2,307.0 |
| native | 10,000 | Time (ms) | **138.84** | 143.33 | 1,380.37 | 2,137.31 |
| native | 10,000 | Peak (MiB) | 7.14 | **7.09** | 162.00 | 24.11 |
| native | 10,000 | Minor faults | **1,052.5** | 1,054.5 | 3,538.5 | 6,676.0 |
| base | 2,000 | Time (ms) | **28.42** | 28.54 | 126.84 | 104.29 |
| base | 2,000 | Peak (MiB) | 4.67 | **4.65** | 57.27 | 7.63 |
| base | 2,000 | Minor faults | 861.0 | **860.0** | 1,599.5 | 2,337.0 |
| base | 10,000 | Time (ms) | 141.84 | **141.36** | 1,398.75 | 1,386.38 |
| base | 10,000 | Peak (MiB) | 7.17 | **7.12** | 164.02 | 24.22 |
| base | 10,000 | Minor faults | **1,053.0** | 1,053.5 | 3,475.5 | 6,705.0 |

With native tuning and 10,000 clients, the median peak was
7.09 MiB in Paslang and 24.11 MiB in Rust. The new build had a lower
median time than the previous build in one of the four cases.
The wiki lists differences for each load and profile.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Plain-HTTP/c451d00f5ba31a93621708e55af3261787eb948a)

## Implementation

Paslang reads protocol lines into stack space before allocating
the received bytes and sizes each HTTP response once. Go uses
net/http. Rust runs the measured routes on Axum with Hyper and
Tokio. All programs check 6,000 or 30,000 greetings and fetch
`/stats.json` over one more connection.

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

| Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | **11.61** | 11.62 | 87.89 | 35.86 |
| 2,000 | Minor faults | 914.0 | **884.5** | 2,047.5 | 8,297.0 |
| 10,000 | RSS (MiB) | 43.27 | **43.22** | 322.97 | 158.58 |
| 10,000 | Minor faults | **2,158.5** | 2,162.0 | 47,868.5 | 39,714.5 |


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

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,060.0 | 5,277.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,395.5 | 5,272.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | +0.33 (+1.2%) | -79.39 (-73.6%) | Rust |
| native | 2,000 | Peak (MiB) | +0.00 (+0.0%) | -2.93 (-38.9%) | Rust |
| native | 2,000 | Minor faults | -0.5 (-0.1%) | -784.5 (-47.7%) | Go |
| native | 10,000 | Time (ms) | +4.49 (+3.2%) | -1,237.04 (-89.6%) | Go |
| native | 10,000 | Peak (MiB) | -0.05 (-0.7%) | -17.02 (-70.6%) | Rust |
| native | 10,000 | Minor faults | +2.0 (+0.2%) | -2,484.0 (-70.2%) | Go |
| base | 2,000 | Time (ms) | +0.12 (+0.4%) | -75.75 (-72.6%) | Rust |
| base | 2,000 | Peak (MiB) | -0.02 (-0.3%) | -2.97 (-39.0%) | Rust |
| base | 2,000 | Minor faults | -1.0 (-0.1%) | -739.5 (-46.2%) | Go |
| base | 10,000 | Time (ms) | -0.48 (-0.3%) | -1,245.02 (-89.8%) | Rust |
| base | 10,000 | Peak (MiB) | -0.04 (-0.6%) | -17.10 (-70.6%) | Rust |
| base | 10,000 | Minor faults | +0.5 (+0.0%) | -2,422.0 (-69.7%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 32.75 | 111.59 | 0.285 | 5.35 | 46.48 | 0.115 |
| native | 10,000 | 145.16 | 1255.92 | 0.116 | 6.64 | 156.98 | 0.042 |
| base | 2,000 | 31.05 | 121.72 | 0.261 | 5.06 | 43.23 | 0.117 |
| base | 10,000 | 154.24 | 1373.11 | 0.112 | 6.64 | 155.73 | 0.043 |
