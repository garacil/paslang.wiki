# JSON API on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/apisrv-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-apisrv.csv)

Each client checks a greeting, fetches an item by ID and posts
a JSON item on one connection. It checks all three HTTP/1.1 status
lines and bodies, including the incremented ID.

The Ryzen 9 5950X ran all 24 orders of the four builds on 26 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 38.58 | **38.28** | 131.82 | 108.55 |
| native | 2,000 | Peak (MiB) | **7.36** | 7.39 | 58.92 | 8.51 |
| native | 2,000 | Minor faults | **1,095.0** | 1,101.0 | 1,646.0 | 2,482.5 |
| native | 10,000 | Time (ms) | 185.67 | **184.16** | 1,388.87 | 2,150.62 |
| native | 10,000 | Peak (MiB) | 7.55 | **7.46** | 162.75 | 26.97 |
| native | 10,000 | Minor faults | 1,501.5 | **1,438.0** | 3,654.0 | 7,265.0 |
| base | 2,000 | Time (ms) | **38.24** | 38.28 | 136.02 | 109.69 |
| base | 2,000 | Peak (MiB) | **7.38** | 7.44 | 58.77 | 8.72 |
| base | 2,000 | Minor faults | **1,060.5** | 1,121.5 | 1,680.5 | 2,544.5 |
| base | 10,000 | Time (ms) | 187.08 | **186.51** | 1,369.17 | 1,387.03 |
| base | 10,000 | Peak (MiB) | **7.47** | 7.52 | 168.56 | 27.47 |
| base | 10,000 | Minor faults | **1,433.0** | 1,463.0 | 3,556.0 | 7,566.5 |

With native tuning and 10,000 clients, the median peak was
7.46 MiB in Paslang and 26.97 MiB in Rust. The new build had a lower
median time than the previous build in three of the four cases.
The wiki lists differences for each load and profile.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Previous report](https://github.com/garacil/paslang/wiki/Json-API/c451d00f5ba31a93621708e55af3261787eb948a)

## Implementation

Paslang starts with 256 bytes of input space per connection and
keeps route segment offsets local to the request. The API serializes
a typed record for the response, like the Go and Rust versions.
It still parses the incoming JSON. The client locates Content-Length
within the header and checks the full body. Go uses net/http and
encoding/json. Rust uses Axum, Hyper, Tokio and Serde.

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
| 2,000 | RSS (MiB) | **22.35** | 22.38 | 93.18 | 36.20 |
| 2,000 | Minor faults | **1,317.0** | 1,320.0 | 2,087.0 | 8,370.0 |
| 10,000 | RSS (MiB) | 101.39 | **99.45** | 338.90 | 159.95 |
| 10,000 | Minor faults | **7,300.0** | 7,312.5 | 48,937.0 | 40,049.0 |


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
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,292.5 | 5,383.0 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,057.0 | 5,257.5 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Clients | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -0.30 (-0.8%) | -70.27 (-64.7%) | Rust |
| native | 2,000 | Peak (MiB) | +0.04 (+0.5%) | -1.12 (-13.1%) | Rust |
| native | 2,000 | Minor faults | +6.0 (+0.5%) | -545.0 (-33.1%) | Go |
| native | 10,000 | Time (ms) | -1.51 (-0.8%) | -1,204.70 (-86.7%) | Go |
| native | 10,000 | Peak (MiB) | -0.09 (-1.2%) | -19.51 (-72.3%) | Rust |
| native | 10,000 | Minor faults | -63.5 (-4.2%) | -2,216.0 (-60.6%) | Go |
| base | 2,000 | Time (ms) | +0.04 (+0.1%) | -71.40 (-65.1%) | Rust |
| base | 2,000 | Peak (MiB) | +0.06 (+0.8%) | -1.28 (-14.7%) | Rust |
| base | 2,000 | Minor faults | +61.0 (+5.8%) | -559.0 (-33.3%) | Go |
| base | 10,000 | Time (ms) | -0.57 (-0.3%) | -1,182.66 (-86.4%) | Go |
| base | 10,000 | Peak (MiB) | +0.05 (+0.7%) | -19.95 (-72.6%) | Rust |
| base | 10,000 | Minor faults | +30.0 (+2.1%) | -2,093.0 (-58.9%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 42.70 | 122.09 | 0.347 | 8.34 | 45.51 | 0.183 |
| native | 10,000 | 197.44 | 1268.35 | 0.150 | 9.75 | 142.18 | 0.069 |
| base | 2,000 | 41.53 | 121.65 | 0.341 | 7.93 | 43.66 | 0.182 |
| base | 10,000 | 188.34 | 1391.78 | 0.135 | 8.99 | 156.51 | 0.057 |
