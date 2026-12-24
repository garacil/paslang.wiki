# Plain HTTP on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/091dcedf0fc82f334c7c50c317ca65afd84a4010/scripts/bench/servers/httpd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-httpd.csv)

Each client checks three HTTP/1.1 greetings on one connection.
A final connection checks the JSON counts for requests, connections
and errors.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 29.43 | **28.48** | 131.51 | 106.44 |
| native | 2,000 | Peak (MiB) | 5.81 | **2.56** | 58.63 | 7.58 |
| native | 2,000 | Minor faults | 2,284.0 | **1,055.0** | 1,649.0 | 2,322.5 |
| native | 10,000 | Time (ms) | **141.88** | 143.63 | 1,378.94 | 1,753.18 |
| native | 10,000 | Peak (MiB) | 13.97 | **5.13** | 161.87 | 24.22 |
| native | 10,000 | Minor faults | 4,175.0 | **1,309.0** | 13,006.0 | 6,623.0 |
| base | 2,000 | Time (ms) | 29.45 | **28.60** | 127.98 | 107.01 |
| base | 2,000 | Peak (MiB) | 5.82 | **2.57** | 58.46 | 8.08 |
| base | 2,000 | Minor faults | 2,333.0 | **1,058.5** | 1,643.5 | 2,447.0 |
| base | 10,000 | Time (ms) | 144.70 | **141.96** | 1,383.37 | 2,160.80 |
| base | 10,000 | Peak (MiB) | 14.58 | **5.14** | 160.17 | 24.63 |
| base | 10,000 | Minor faults | 4,272.5 | **1,298.0** | 15,401.5 | 6,712.0 |

At 10,000 clients with native tuning, peak RSS fell by
8.84 MiB from the previous build. Paslang used 19.09 MiB
less than Rust.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Plain-HTTP/b35933b7e70e6d817417361ca1777a6356b0175b)

## What changed

Paslang reads protocol lines into stack space before allocating
the received bytes and sizes each HTTP response once. Go uses
net/http. Rust runs the measured routes on Axum with Hyper and
Tokio. All programs check 6,000 or 30,000 greetings and fetch
`/stats.json` over one more connection.

The scheduler returns groups of four finished routines for reuse
across processors. The allocator lends disjoint runs from empty
small spans. With many processors and a small live heap, the collector
starts marking earlier and checks how many pages old objects occupy.
The HTTP server passes two arguments to each connection routine and
shares a formatted Date header across connections. Short JSON replies
start with smaller output and nesting buffers.

## Fixed open connections

| Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | 13.32 | **12.78** | 84.12 | 35.85 |
| 2,000 | Minor faults | 1,308.0 | **1,048.0** | 12,364.0 | 8,305.0 |
| 10,000 | RSS (MiB) | 55.71 | **47.37** | 331.31 | 158.61 |
| 10,000 | Minor faults | 8,801.5 | **7,228.0** | 75,319.0 | 39,729.0 |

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

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,182.5 | 5,339.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,138.5 | 5,485.5 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -0.96 (-3.3%) | -77.96 (-73.2%) | Rust |
| native | 2,000 | Peak (MiB) | -3.25 (-55.9%) | -5.02 (-66.2%) | Rust |
| native | 2,000 | Minor faults | -1,229.0 (-53.8%) | -594.0 (-36.0%) | Go |
| native | 10,000 | Time (ms) | +1.75 (+1.2%) | -1,235.31 (-89.6%) | Go |
| native | 10,000 | Peak (MiB) | -8.84 (-63.3%) | -19.09 (-78.8%) | Rust |
| native | 10,000 | Minor faults | -2,866.0 (-68.6%) | -5,314.0 (-80.2%) | Rust |
| base | 2,000 | Time (ms) | -0.85 (-2.9%) | -78.41 (-73.3%) | Rust |
| base | 2,000 | Peak (MiB) | -3.25 (-55.9%) | -5.52 (-68.3%) | Rust |
| base | 2,000 | Minor faults | -1,274.5 (-54.6%) | -585.0 (-35.6%) | Go |
| base | 10,000 | Time (ms) | -2.74 (-1.9%) | -1,241.41 (-89.7%) | Go |
| base | 10,000 | Peak (MiB) | -9.44 (-64.7%) | -19.49 (-79.1%) | Rust |
| base | 10,000 | Minor faults | -2,974.5 (-69.6%) | -5,414.0 (-80.7%) | Rust |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 31.75 | 131.81 | 0.241 | 5.21 | 43.80 | 0.119 |
| native | 10,000 | 144.37 | 2139.08 | 0.071 | 6.83 | 164.95 | 0.041 |
| base | 2,000 | 31.25 | 121.60 | 0.257 | 5.43 | 44.98 | 0.121 |
| base | 10,000 | 152.62 | 1271.83 | 0.121 | 6.62 | 175.80 | 0.038 |
