# JSON API on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/359086b7c5f87a2a642d3dd5615c282fe174fb35/scripts/bench/servers/apisrv-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-apisrv.csv)

Each client checks a greeting, fetches an item by ID and posts
a JSON item on one connection. It checks all three HTTP/1.1 status
lines and bodies, including the incremented ID.

The Ryzen 9 5950X ran all 24 orders of the four builds on 24 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 40.82 | **39.09** | 141.54 | 118.18 |
| native | 2,000 | Peak (MiB) | **5.45** | 7.36 | 58.89 | 8.38 |
| native | 2,000 | Minor faults | 1,564.0 | **1,135.5** | 1,662.0 | 2,530.5 |
| native | 10,000 | Time (ms) | 193.86 | **189.12** | 1,386.51 | 2,168.02 |
| native | 10,000 | Peak (MiB) | **6.35** | 7.53 | 167.35 | 25.76 |
| native | 10,000 | Minor faults | 2,051.5 | **1,500.5** | 3,519.0 | 6,961.5 |
| base | 2,000 | Time (ms) | 40.38 | **39.47** | 143.54 | 120.05 |
| base | 2,000 | Peak (MiB) | **5.43** | 7.33 | 59.70 | 8.66 |
| base | 2,000 | Minor faults | 1,558.0 | **1,133.0** | 1,675.0 | 2,593.5 |
| base | 10,000 | Time (ms) | 193.33 | **192.30** | 1,391.25 | 2,178.50 |
| base | 10,000 | Peak (MiB) | **6.42** | 7.63 | 168.48 | 26.14 |
| base | 10,000 | Minor faults | 2,028.0 | **1,522.0** | 3,562.5 | 7,105.0 |

With native tuning and 10,000 clients, the median peak was
7.53 MiB in Paslang and 25.76 MiB in Rust. The API used up to 1.91 MiB more
peak memory than the previous build. All four median times fell.
With native tuning and 2,000 clients, minor faults fell by 27.4%.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Json-API/91ed7c9833c5a2ff415ff7d7338e399242cc4cc1)

## Implementation

Paslang starts with 256 bytes of input space per connection and
keeps route segment offsets local to the request. The API serializes
a typed record for the response, like the Go and Rust versions.
It still parses the incoming JSON. The client locates Content-Length
within the header and checks the full body. Go uses net/http and
encoding/json. Rust uses Axum, Hyper, Tokio and Serde.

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
| 2,000 | RSS (MiB) | 24.53 | **22.39** | 95.14 | 36.14 |
| 2,000 | Minor faults | 1,954.0 | **1,318.0** | 2,050.5 | 8,358.0 |
| 10,000 | RSS (MiB) | 106.56 | **101.26** | 338.81 | 160.06 |
| 10,000 | Minor faults | 8,531.5 | **7,197.0** | 24,228.5 | 40,061.5 |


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
| native | 10,000 | SYN retries | 0.0 | 0.0 | 4,964.5 | 5,380.5 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,107.5 | 5,482.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -1.73 (-4.2%) | -79.09 (-66.9%) | Rust |
| native | 2,000 | Peak (MiB) | +1.91 (+35.0%) | -1.02 (-12.2%) | Rust |
| native | 2,000 | Minor faults | -428.5 (-27.4%) | -526.5 (-31.7%) | Go |
| native | 10,000 | Time (ms) | -4.75 (-2.4%) | -1,197.40 (-86.4%) | Go |
| native | 10,000 | Peak (MiB) | +1.18 (+18.6%) | -18.23 (-70.8%) | Rust |
| native | 10,000 | Minor faults | -551.0 (-26.9%) | -2,018.5 (-57.4%) | Go |
| base | 2,000 | Time (ms) | -0.91 (-2.3%) | -80.59 (-67.1%) | Rust |
| base | 2,000 | Peak (MiB) | +1.91 (+35.2%) | -1.32 (-15.3%) | Rust |
| base | 2,000 | Minor faults | -425.0 (-27.3%) | -542.0 (-32.4%) | Go |
| base | 10,000 | Time (ms) | -1.03 (-0.5%) | -1,198.95 (-86.2%) | Go |
| base | 10,000 | Peak (MiB) | +1.21 (+18.9%) | -18.51 (-70.8%) | Rust |
| base | 10,000 | Minor faults | -506.0 (-25.0%) | -2,040.5 (-57.3%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p882-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 43.34 | 122.95 | 0.353 | 7.06 | 44.86 | 0.157 |
| native | 10,000 | 200.80 | 1274.65 | 0.147 | 9.82 | 150.49 | 0.065 |
| base | 2,000 | 42.19 | 142.14 | 0.297 | 7.45 | 45.74 | 0.163 |
| base | 10,000 | 196.17 | 1433.63 | 0.138 | 9.73 | 167.55 | 0.058 |
