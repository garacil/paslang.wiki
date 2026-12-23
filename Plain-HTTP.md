# Plain HTTP on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/e32bfeb4eb58d2110c77204735e464659d1ee83e/scripts/bench/servers/httpd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p880-httpd.csv)

Each client opened one TCP connection and checked three HTTP/1.1
greetings. A final request checked the counters as JSON. These
times include both clients and server on the same
Ryzen 9 5950X, from process launch through shutdown. We ran all 24
orders of the four programs on 23 December 2026. Each cell shows
the median of 24 runs.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 139.76 | **35.13** | 129.04 | 103.15 |
| native | 2,000 | Peak (MiB) | 34.64 | 18.48 | 59.01 | **7.90** |
| native | 10,000 | Time (ms) | 1,261.69 | **159.33** | 1,397.86 | 2,144.40 |
| native | 10,000 | Peak (MiB) | 89.53 | 35.23 | 163.17 | **23.99** |
| base | 2,000 | Time (ms) | 134.82 | **34.17** | 128.08 | 106.83 |
| base | 2,000 | Peak (MiB) | 34.00 | 18.58 | 58.47 | **7.76** |
| base | 10,000 | Time (ms) | 1,297.55 | **160.02** | 1,392.54 | 1,375.39 |
| base | 10,000 | Peak (MiB) | 90.05 | 32.85 | 166.80 | **23.69** |

Paslang finished first at both loads in both profiles. Peak memory
includes the clients. The 10,000-client burst can fill the TCP
accept queue. Elapsed times include retransmissions.
This experiment is separate from the 96 comparisons in the performance grid.

## What the clients checked

Each client made three GET requests for `/hello` over one socket.
After checking all 6,000 or 30,000 replies, a new connection fetched
`/stats.json`. All three programs verified the connection, request and
error counts. Paslang uses a simple HTTP parser over pasnet. Go uses
net/http. Rust runs the measured routes on Axum with Hyper and Tokio.
The times cover both ends and the cost of their different HTTP stacks.

The burst runs used 32 logical CPUs on Linux 7.3.8, Go 1.27.5 and Rust
1.100.1. The native profile used Paslang native tuning, Go v3 and Rust
native. The base profile used Paslang base, Go v1 and Rust x86-64.
The [previous Paslang build](https://github.com/garacil/paslang/commit/690f6233d08a1d30f3a4d92a15489d9bc2e20e25) ran its own
client and server, as did the [new build](https://github.com/garacil/paslang/commit/e32bfeb4eb58d2110c77204735e464659d1ee83e).

## Connection queues and memory

Linux can wait for readers while expanding a shared descriptor table.
The server now requests room for 4,096 descriptors before workers start.
It closes the temporary duplicate immediately and keeps listening even
if the request fails. Four acceptors share one listener. The client
launcher reads the port once. Line reads start with 256 bytes and
search only the new bytes after a partial read.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Minor faults | 8,961.0 | 4,847.5 | **1,631.0** | 2,312.0 |
| native | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| native | 10,000 | Minor faults | 18,425.5 | 12,003.0 | **3,429.0** | 6,511.0 |
| native | 10,000 | SYN retries | 2,711.0 | **0.0** | 5,280.0 | 5,358.0 |
| base | 2,000 | Minor faults | 8,895.5 | 4,804.0 | **1,608.5** | 2,372.5 |
| base | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| base | 10,000 | Minor faults | 19,192.5 | 12,075.5 | **3,449.5** | 6,507.5 |
| base | 10,000 | SYN retries | 4,190.5 | **0.0** | 5,014.5 | 5,258.5 |

The next table counts processes out of 24 during which Linux reported
at least one SYN retransmission. The counters cover the whole host.
No runs were removed. The memory column above comes from wait4 and
includes clients and server. No process had a major page fault.

| Profile | Clients | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 0 | 0 | 0 | 0 |
| native | 10,000 | 23 | 0 | 24 | 24 |
| base | 2,000 | 0 | 0 | 0 | 0 |
| base | 10,000 | 24 | 0 | 24 | 24 |

## Independent Go check

The standard server benchmark used three alternating rounds, with a
separate traced process for memory. Its base profile disables optional
Go CPU features on the same v3 executable. The time ratio is the
median of the paired ratios. The memory ratio divides the medians.

| Profile | Clients | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 41.16 | 121.81 | 0.338 | 19.65 | 42.78 | 0.459 |
| native | 10,000 | 155.12 | 1382.29 | 0.127 | 36.11 | 154.79 | 0.233 |
| base | 2,000 | 41.28 | 112.41 | 0.368 | 20.35 | 46.72 | 0.435 |
| base | 10,000 | 167.81 | 1373.14 | 0.122 | 31.50 | 160.47 | 0.196 |

All four httpd rows passed both 0.99 limits with matching output.
The complete target also checked apisrv, dnsd and termd. Rows over
budget were termd base 2,000, termd native 2,000. The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p880-servers.json) retains all
16 rows with executable paths relative to the build directory.
