# Json API on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51/scripts/bench/servers/apisrv-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-apisrv.csv)

Each client checks a greeting, fetches an item by ID and posts
a JSON item on one connection. It checks all three HTTP/1.1 status
lines and bodies, including the incremented ID.

The Ryzen 9 5950X ran all 24 orders of the four builds on 23 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 92.74 | **62.97** | 126.15 | 109.46 |
| native | 2,000 | Peak (MiB) | 39.02 | 27.79 | 59.04 | **8.65** |
| native | 10,000 | Time (ms) | 364.69 | **288.86** | 1,416.01 | 2,150.52 |
| native | 10,000 | Peak (MiB) | 46.52 | 40.36 | 168.67 | **26.58** |
| base | 2,000 | Time (ms) | 92.69 | **63.39** | 135.52 | 108.24 |
| base | 2,000 | Peak (MiB) | 38.82 | 29.53 | 59.06 | **9.07** |
| base | 10,000 | Time (ms) | 362.10 | **287.05** | 1,401.58 | 2,133.18 |
| base | 10,000 | Peak (MiB) | 46.88 | 40.45 | 171.66 | **26.82** |

Paslang finished first in all four cases. Rust used the least
memory and Go had the fewest minor faults. At 10,000 clients on
native, Paslang used 6.16 MiB less than the previous build and
13.78 MiB more than Rust.

The 10,000-client burst can fill the TCP accept queue. Elapsed
times include retries. The counts are total clients launched.
The number active at once depends on scheduling.
These runs are separate from the 96 comparisons in the performance grid.

[Previous report](https://github.com/garacil/paslang/wiki/Json-API/574540970627939b17a7a9f76f86aa1ba40029e4)

## What changed

Paslang starts with 256 bytes of input space per connection and
keeps route segment offsets local to the request. The API serializes
a typed record for the response, like the Go and Rust versions.
It still parses the incoming JSON. The client locates Content-Length
within the header and checks the full body. Go uses net/http and
encoding/json. Rust uses Axum, Hyper, Tokio and Serde.

Paslang now yields earlier during bursts when many tasks are waiting
for I/O. It can reuse finished tasks sooner. Initial stacks come from
16 KiB blocks per scheduler processor. New amd64 tasks can start
with more stack space when multiple I/O waits are outstanding.
Each client still has its own task and performs the same requests.

## Measurements

The [previous build](https://github.com/garacil/paslang/commit/3e8c2964b07d2ed6076d9bedb885d31861068cf7) and
[new build](https://github.com/garacil/paslang/commit/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51) each ran their own client
and server. Linux 7.3.8 exposed 32 logical CPUs. Go 1.27.5 used
v3 and Rust 1.100.1 used native tuning for the native comparison.
Base used Go v1 and Rust x86-64. Each program ran six times in
each position per load and profile. No samples were dropped.
The TCP counters cover the whole host. No process had a major fault.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Minor faults | 15,941.0 | 9,007.0 | **1,628.0** | 2,512.5 |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | Minor faults | 46,462.5 | 27,192.5 | **3,475.5** | 7,228.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 4,958.5 | 5,452.5 |
| base | 2,000 | Minor faults | 14,838.5 | 9,080.0 | **1,664.0** | 2,652.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | Minor faults | 46,488.0 | 27,683.0 | **3,538.0** | 7,273.5 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,172.5 | 5,305.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -29.76 (-32.1%) | -46.49 (-42.5%) | Rust |
| native | 2,000 | Peak (MiB) | -11.23 (-28.8%) | +19.14 (+221.4%) | Rust |
| native | 2,000 | Minor faults | -6,934.0 (-43.5%) | +7,379.0 (+453.3%) | Go |
| native | 10,000 | Time (ms) | -75.83 (-20.8%) | -1,127.14 (-79.6%) | Go |
| native | 10,000 | Peak (MiB) | -6.16 (-13.2%) | +13.78 (+51.8%) | Rust |
| native | 10,000 | Minor faults | -19,270.0 (-41.5%) | +23,717.0 (+682.4%) | Go |
| base | 2,000 | Time (ms) | -29.30 (-31.6%) | -44.85 (-41.4%) | Rust |
| base | 2,000 | Peak (MiB) | -9.29 (-23.9%) | +20.47 (+225.7%) | Rust |
| base | 2,000 | Minor faults | -5,758.5 (-38.8%) | +7,416.0 (+445.7%) | Go |
| base | 10,000 | Time (ms) | -75.04 (-20.7%) | -1,114.53 (-79.5%) | Go |
| base | 10,000 | Peak (MiB) | -6.43 (-13.7%) | +13.63 (+50.8%) | Rust |
| base | 10,000 | Minor faults | -18,805.0 (-40.5%) | +24,145.0 (+682.4%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 71.48 | 122.08 | 0.588 | 33.64 | 48.01 | 0.701 |
| native | 10,000 | 274.32 | 1383.52 | 0.197 | 41.52 | 160.01 | 0.259 |
| base | 2,000 | 72.59 | 121.66 | 0.597 | 36.23 | 47.26 | 0.767 |
| base | 10,000 | 288.96 | 1393.23 | 0.232 | 38.41 | 168.00 | 0.229 |
