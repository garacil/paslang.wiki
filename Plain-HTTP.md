# Plain HTTP on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51/scripts/bench/servers/httpd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-httpd.csv)

Each client checks three HTTP/1.1 greetings on one connection.
A final connection checks the JSON counts for requests, connections
and errors.

The Ryzen 9 5950X ran all 24 orders of the four builds on 23 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 33.43 | **29.20** | 131.51 | 104.72 |
| native | 2,000 | Peak (MiB) | 17.34 | **5.83** | 58.74 | 7.99 |
| native | 10,000 | Time (ms) | 161.39 | **141.17** | 1,380.20 | 2,139.51 |
| native | 10,000 | Peak (MiB) | 32.58 | **14.30** | 163.81 | 24.82 |
| base | 2,000 | Time (ms) | 34.37 | **29.09** | 128.73 | 108.69 |
| base | 2,000 | Peak (MiB) | 17.79 | **5.64** | 58.55 | 7.76 |
| base | 10,000 | Time (ms) | 162.05 | **142.36** | 1,376.35 | 1,381.64 |
| base | 10,000 | Peak (MiB) | 33.37 | **13.82** | 164.63 | 24.16 |

Paslang took the least time and memory in all four cases.
Go had the fewest minor faults at both loads in both profiles.

The 10,000-client burst can fill the TCP accept queue. Elapsed
times include retries. The counts are total clients launched.
The number active at once depends on scheduling.
These runs are separate from the 96 comparisons in the performance grid.

[Previous report](https://github.com/garacil/paslang/wiki/Plain-HTTP/574540970627939b17a7a9f76f86aa1ba40029e4)

## What changed

Paslang reads protocol lines into stack space before allocating
the received bytes and sizes each HTTP response once. Go uses
net/http. Rust runs the measured routes on Axum with Hyper and
Tokio. All programs check 6,000 or 30,000 greetings and fetch
`/stats.json` over one more connection.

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
| native | 2,000 | Minor faults | 5,183.0 | 2,304.5 | **1,651.0** | 2,418.0 |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | Minor faults | 12,667.0 | 4,292.5 | **3,438.0** | 6,878.5 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,192.0 | 5,357.0 |
| base | 2,000 | Minor faults | 5,295.5 | 2,301.5 | **1,616.5** | 2,368.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | Minor faults | 13,227.5 | 4,288.5 | **3,478.0** | 6,803.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,198.5 | 5,248.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -4.24 (-12.7%) | -75.53 (-72.1%) | Rust |
| native | 2,000 | Peak (MiB) | -11.52 (-66.4%) | -2.17 (-27.1%) | Rust |
| native | 2,000 | Minor faults | -2,878.5 (-55.5%) | +653.5 (+39.6%) | Go |
| native | 10,000 | Time (ms) | -20.22 (-12.5%) | -1,239.03 (-89.8%) | Go |
| native | 10,000 | Peak (MiB) | -18.28 (-56.1%) | -10.52 (-42.4%) | Rust |
| native | 10,000 | Minor faults | -8,374.5 (-66.1%) | +854.5 (+24.9%) | Go |
| base | 2,000 | Time (ms) | -5.28 (-15.4%) | -79.60 (-73.2%) | Rust |
| base | 2,000 | Peak (MiB) | -12.15 (-68.3%) | -2.12 (-27.4%) | Rust |
| base | 2,000 | Minor faults | -2,994.0 (-56.5%) | +685.0 (+42.4%) | Go |
| base | 10,000 | Time (ms) | -19.69 (-12.2%) | -1,233.99 (-89.7%) | Go |
| base | 10,000 | Peak (MiB) | -19.55 (-58.6%) | -10.33 (-42.8%) | Rust |
| base | 10,000 | Minor faults | -8,939.0 (-67.6%) | +810.5 (+23.3%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 31.26 | 131.74 | 0.237 | 10.30 | 43.05 | 0.239 |
| native | 10,000 | 145.40 | 1435.18 | 0.101 | 16.18 | 157.16 | 0.103 |
| base | 2,000 | 31.14 | 112.81 | 0.276 | 10.22 | 43.30 | 0.236 |
| base | 10,000 | 146.93 | 2201.76 | 0.070 | 16.38 | 158.23 | 0.104 |
