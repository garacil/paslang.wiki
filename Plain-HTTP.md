# Plain HTTP on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/359086b7c5f87a2a642d3dd5615c282fe174fb35/scripts/bench/servers/httpd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-httpd.csv)

Each client checks three HTTP/1.1 greetings on one connection.
A final connection checks the JSON counts for requests, connections
and errors.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 29.47 | **29.15** | 135.43 | 120.18 |
| native | 2,000 | Peak (MiB) | **2.67** | 4.65 | 58.52 | 8.05 |
| native | 2,000 | Minor faults | 1,060.5 | **863.0** | 1,591.5 | 2,404.0 |
| native | 10,000 | Time (ms) | **146.84** | 147.21 | 1,349.46 | 1,395.73 |
| native | 10,000 | Peak (MiB) | **5.17** | 7.12 | 164.72 | 23.52 |
| native | 10,000 | Minor faults | 1,424.5 | **1,098.0** | 3,491.0 | 6,535.0 |
| base | 2,000 | Time (ms) | **29.32** | 29.47 | 138.86 | 117.25 |
| base | 2,000 | Peak (MiB) | **4.54** | 4.63 | 58.38 | 8.09 |
| base | 2,000 | Minor faults | 1,064.0 | **865.0** | 1,631.0 | 2,424.5 |
| base | 10,000 | Time (ms) | **146.23** | 147.30 | 1,392.80 | 2,176.71 |
| base | 10,000 | Peak (MiB) | **5.18** | 7.17 | 165.74 | 23.21 |
| base | 10,000 | Minor faults | 1,447.5 | **1,090.0** | 3,469.0 | 6,450.5 |

With native tuning and 10,000 clients, the median peak was
7.12 MiB in Paslang and 23.52 MiB in Rust. Compared with the previous build, HTTP used up
to 1.99 MiB more peak memory. Three median times rose by 0.3% to 0.7%.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Plain-HTTP/91ed7c9833c5a2ff415ff7d7338e399242cc4cc1)

## Implementation

Paslang reads protocol lines into stack space before allocating
the received bytes and sizes each HTTP response once. Go uses
net/http. Rust runs the measured routes on Axum with Hyper and
Tokio. All programs check 6,000 or 30,000 greetings and fetch
`/stats.json` over one more connection.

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

| Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | 12.94 | **11.64** | 90.94 | 35.80 |
| 2,000 | Minor faults | 1,019.0 | **881.5** | 2,049.0 | 8,277.0 |
| 10,000 | RSS (MiB) | 51.02 | **45.59** | 334.16 | 158.50 |
| 10,000 | Minor faults | 3,547.0 | **2,716.0** | 21,217.0 | 39,691.5 |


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

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,091.0 | 5,309.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,275.0 | 5,528.5 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -0.32 (-1.1%) | -91.03 (-75.7%) | Rust |
| native | 2,000 | Peak (MiB) | +1.99 (+74.6%) | -3.39 (-42.2%) | Rust |
| native | 2,000 | Minor faults | -197.5 (-18.6%) | -728.5 (-45.8%) | Go |
| native | 10,000 | Time (ms) | +0.37 (+0.3%) | -1,202.25 (-89.1%) | Go |
| native | 10,000 | Peak (MiB) | +1.95 (+37.7%) | -16.40 (-69.7%) | Rust |
| native | 10,000 | Minor faults | -326.5 (-22.9%) | -2,393.0 (-68.5%) | Go |
| base | 2,000 | Time (ms) | +0.16 (+0.5%) | -87.77 (-74.9%) | Rust |
| base | 2,000 | Peak (MiB) | +0.09 (+2.0%) | -3.46 (-42.8%) | Rust |
| base | 2,000 | Minor faults | -199.0 (-18.7%) | -766.0 (-47.0%) | Go |
| base | 10,000 | Time (ms) | +1.07 (+0.7%) | -1,245.50 (-89.4%) | Go |
| base | 10,000 | Peak (MiB) | +1.99 (+38.4%) | -16.04 (-69.1%) | Rust |
| base | 10,000 | Minor faults | -357.5 (-24.7%) | -2,379.0 (-68.6%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 31.48 | 132.18 | 0.239 | 5.60 | 39.93 | 0.140 |
| native | 10,000 | 153.01 | 1407.28 | 0.103 | 6.79 | 166.77 | 0.041 |
| base | 2,000 | 31.28 | 141.95 | 0.220 | 5.32 | 44.02 | 0.121 |
| base | 10,000 | 152.43 | 1241.79 | 0.123 | 7.65 | 146.52 | 0.052 |
