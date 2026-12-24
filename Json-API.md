# Json API on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/091dcedf0fc82f334c7c50c317ca65afd84a4010/scripts/bench/servers/apisrv-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-apisrv.csv)

Each client checks a greeting, fetches an item by ID and posts
a JSON item on one connection. It checks all three HTTP/1.1 status
lines and bodies, including the incremented ID.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 66.79 | **39.68** | 135.14 | 108.63 |
| native | 2,000 | Peak (MiB) | 28.91 | **5.44** | 58.90 | 8.13 |
| native | 2,000 | Minor faults | 9,519.0 | **1,578.0** | 1,686.5 | 2,439.5 |
| native | 10,000 | Time (ms) | 285.42 | **188.95** | 1,272.07 | 2,126.52 |
| native | 10,000 | Peak (MiB) | 40.79 | **6.23** | 165.95 | 26.52 |
| native | 10,000 | Minor faults | 27,721.0 | **2,005.5** | 22,885.0 | 7,179.5 |
| base | 2,000 | Time (ms) | 64.41 | **39.65** | 124.21 | 107.87 |
| base | 2,000 | Peak (MiB) | 29.32 | **5.38** | 58.70 | 8.70 |
| base | 2,000 | Minor faults | 9,420.5 | **1,552.0** | 1,640.0 | 2,550.0 |
| base | 10,000 | Time (ms) | 292.51 | **189.97** | 1,285.63 | 1,388.68 |
| base | 10,000 | Peak (MiB) | 40.77 | **6.16** | 161.96 | 26.72 |
| base | 10,000 | Minor faults | 27,719.5 | **1,970.0** | 22,814.5 | 7,201.5 |

At 10,000 clients with native tuning, peak RSS fell by
34.57 MiB from the previous build. Paslang used 20.29 MiB
less than Rust. The API completed all 30,000 requests in 188.95 ms on
native, down from 285.42 ms. Minor faults fell by 92.8%.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Json-API/b35933b7e70e6d817417361ca1777a6356b0175b)

## What changed

Paslang starts with 256 bytes of input space per connection and
keeps route segment offsets local to the request. The API serializes
a typed record for the response, like the Go and Rust versions.
It still parses the incoming JSON. The client locates Content-Length
within the header and checks the full body. Go uses net/http and
encoding/json. Rust uses Axum, Hyper, Tokio and Serde.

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
| 2,000 | RSS (MiB) | 29.91 | **23.77** | 82.47 | 36.05 |
| 2,000 | Minor faults | 6,496.5 | **1,987.0** | 12,916.5 | 8,346.0 |
| 10,000 | RSS (MiB) | 114.44 | **104.63** | 325.50 | 159.93 |
| 10,000 | Minor faults | 28,784.0 | **21,261.0** | 73,278.5 | 40,050.5 |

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
| native | 10,000 | SYN retries | 0.0 | 0.0 | 4,597.5 | 5,334.5 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 4,959.5 | 5,252.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -27.10 (-40.6%) | -68.95 (-63.5%) | Rust |
| native | 2,000 | Peak (MiB) | -23.47 (-81.2%) | -2.70 (-33.2%) | Rust |
| native | 2,000 | Minor faults | -7,941.0 (-83.4%) | -108.5 (-6.4%) | Go |
| native | 10,000 | Time (ms) | -96.47 (-33.8%) | -1,083.11 (-85.1%) | Go |
| native | 10,000 | Peak (MiB) | -34.57 (-84.7%) | -20.29 (-76.5%) | Rust |
| native | 10,000 | Minor faults | -25,715.5 (-92.8%) | -5,174.0 (-72.1%) | Rust |
| base | 2,000 | Time (ms) | -24.75 (-38.4%) | -68.22 (-63.2%) | Rust |
| base | 2,000 | Peak (MiB) | -23.94 (-81.6%) | -3.32 (-38.2%) | Rust |
| base | 2,000 | Minor faults | -7,868.5 (-83.5%) | -88.0 (-5.4%) | Go |
| base | 10,000 | Time (ms) | -102.53 (-35.1%) | -1,095.65 (-85.2%) | Go |
| base | 10,000 | Peak (MiB) | -34.62 (-84.9%) | -20.56 (-77.0%) | Rust |
| base | 10,000 | Minor faults | -25,749.5 (-92.9%) | -5,231.5 (-72.6%) | Rust |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 42.47 | 132.27 | 0.323 | 7.92 | 45.47 | 0.174 |
| native | 10,000 | 196.97 | 2198.61 | 0.090 | 11.60 | 169.51 | 0.068 |
| base | 2,000 | 43.02 | 152.00 | 0.284 | 8.00 | 45.25 | 0.177 |
| base | 10,000 | 195.60 | 2176.77 | 0.090 | 10.18 | 157.92 | 0.064 |
