# HTTP/1.1 JSON API

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/690f6233d08a1d30f3a4d92a15489d9bc2e20e25/scripts/bench/servers/apisrv-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p444-api.csv)

Each client opened one TCP connection and checked three HTTP/1.1
responses from a JSON API. The times include both ends on the same
Ryzen 9 5950X, from process launch through shutdown. We ran all 24
orders of the four programs on 23 December 2026. Each cell shows
the median of 24 runs.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 211.49 | **93.66** | 133.67 | 106.92 |
| native | 2,000 | Peak (MiB) | 52.89 | 39.20 | 51.13 | **8.61** |
| native | 10,000 | Time (ms) | 1,336.05 | **357.32** | 1,330.77 | 1,772.56 |
| native | 10,000 | Peak (MiB) | 110.10 | 47.14 | 168.91 | **26.63** |
| base | 2,000 | Time (ms) | 211.79 | **90.29** | 135.72 | 110.67 |
| base | 2,000 | Peak (MiB) | 53.47 | 38.76 | 59.00 | **7.96** |
| base | 10,000 | Time (ms) | 1,292.28 | **362.07** | 1,373.45 | 2,159.52 |
| base | 10,000 | Peak (MiB) | 108.75 | 46.70 | 166.42 | **26.71** |

Paslang finished first at both loads in both profiles. Rust used
the least memory. The 10,000-client burst can fill the TCP accept
queue, so retransmissions account for part of the time difference.
This experiment is separate from the 96 comparisons in the performance grid.

## What the clients checked

Each client requested a text greeting and a JSON item by numeric ID,
then posted a JSON item and checked the incremented ID. The programs
checked 6,000 or 30,000 replies including the status and exact body.
The burst runs used 32 logical CPUs on Linux 7.3.8, Go 1.27.5 and Rust
1.100.1. The native profile used Paslang native tuning, Go v3 and Rust
native. The base profile used Paslang base, Go v1 and Rust x86-64.
The [previous Paslang build](https://github.com/garacil/paslang/commit/a251fec62a177c418d10ec9ad8b13dfbf8a8535d) ran its own
client and server. The [new build](https://github.com/garacil/paslang/commit/690f6233d08a1d30f3a4d92a15489d9bc2e20e25) reuses
client read storage, so this measures the complete application.

## Connection queues and memory

Linux can wait for readers while expanding a shared descriptor table.
The TCP listener now asks for space for one backlog before the burst.
Up to three extra routines help accept queued connections. Short headers
store two fields inline and keep each parsed name and value together.
JSON constructors reserve space using the input item count.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Minor faults | 22,013.5 | 14,694.0 | 3,909.0 | **2,512.0** |
| native | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| native | 10,000 | Minor faults | 36,775.5 | 45,713.0 | 15,371.0 | **7,157.5** |
| native | 10,000 | SYN retries | 3,256.5 | **0.0** | 5,227.0 | 5,394.5 |
| base | 2,000 | Minor faults | 20,798.5 | 14,727.0 | **1,669.0** | 2,453.0 |
| base | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| base | 10,000 | Minor faults | 32,911.0 | 45,335.5 | **3,565.5** | 7,183.0 |
| base | 10,000 | SYN retries | 1,775.0 | **0.0** | 5,287.5 | 5,661.5 |

The next table counts processes out of 24 during which Linux reported
at least one SYN retransmission. The counters cover the whole host.
No runs were removed. The memory column above comes from wait4 and
includes clients and server. No process had a major page fault.

| Profile | Clients | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 0 | 0 | 0 | 0 |
| native | 10,000 | 24 | 0 | 24 | 24 |
| base | 2,000 | 0 | 0 | 0 | 0 |
| base | 10,000 | 23 | 0 | 24 | 24 |

## Independent Go check

The standard server benchmark used three alternating rounds, with a
separate traced process for memory. Its base profile disables optional
Go CPU features on the same v3 executable. The time ratio is the
median of the paired ratios. The memory ratio divides the medians.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 102.41 | 132.72 | 0.693 | 37.53 | 43.24 | 0.868 |
| native | 10,000 | 374.36 | 1311.24 | 0.294 | 46.14 | 163.68 | 0.282 |
| base | 2,000 | 103.13 | 123.36 | 0.741 | 35.78 | 39.51 | 0.906 |
| base | 10,000 | 329.81 | 1303.81 | 0.257 | 50.12 | 162.06 | 0.309 |

All four apisrv rows passed both 0.99 limits with matching output.
The complete target also ran httpd, dnsd and termd. Its aggregate
verdict was a failure because httpd and termd exceeded their budgets
in some rows. The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p444-servers.json) retains all
16 rows with executable paths relative to the build directory.
