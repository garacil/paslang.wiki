# Terminal sessions on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/3e8c2964b07d2ed6076d9bedb885d31861068cf7/scripts/bench/servers/termd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p238-termd.csv)

Each client read the greeting, set its name, echoed its ID, checked
an unknown command and quit. Times include both clients and server
on the Ryzen 9 5950X, from launch through exit. On 23 December 2026
we ran all 24 orders of the four programs. Cells show medians of
24 runs.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 132.66 | **67.06** | 114.50 | 101.38 |
| native | 2,000 | Peak (MiB) | 32.94 | 32.14 | 51.41 | **4.99** |
| native | 10,000 | Time (ms) | 1,173.12 | **309.14** | 4,134.74 | 4,155.51 |
| native | 10,000 | Peak (MiB) | 120.95 | 98.09 | 146.43 | **12.96** |
| base | 2,000 | Time (ms) | 136.71 | **72.81** | 122.87 | 100.21 |
| base | 2,000 | Peak (MiB) | 31.13 | 35.33 | 52.28 | **4.95** |
| base | 10,000 | Time (ms) | 1,187.89 | **302.54** | 2,141.86 | 4,145.63 |
| base | 10,000 | Peak (MiB) | 126.60 | 95.57 | 143.29 | **13.23** |

Paslang had the lowest elapsed medians. Rust used the least memory.
At 2,000 sessions on the base profile, Paslang used 4.20 MiB more
than the prior build. The 10,000-session burst can fill the TCP
accept queue. Elapsed times include retransmissions and greeting
retries. Peak memory includes the clients.

The separate Go server check passed all 16 combinations of server,
profile and load for both time and peak memory. These results are
separate from the 96 comparisons in the performance grid.

## What the clients checked

Each connection has one session task and a separate writer. A
64-line channel carries the replies. A mutex protects the session
map. Each client checks the greeting and all four replies. The
session leaves the map before the writer sends `bye`. The counters
must show every session quit and zero errors. Rust uses Tokio
with a bounded channel and Go uses a goroutine and channel pair.
Each client can attempt five connections, with a three-second
deadline per greeting.

The burst runs used 32 logical CPUs on Linux 7.3.8, Go 1.27.5 and Rust
1.100.1. The native profile used Paslang native tuning, Go v3 and Rust
native. The base profile used Paslang base, Go v1 and Rust x86-64.
The [previous Paslang build](https://github.com/garacil/paslang/commit/e32bfeb4eb58d2110c77204735e464659d1ee83e) ran its own
client and server, as did the [new build](https://github.com/garacil/paslang/commit/3e8c2964b07d2ed6076d9bedb885d31861068cf7).

## Connection queues and memory

Linux can wait for readers while expanding a shared descriptor table.
The server now requests room for 4,096 descriptors before workers start.
It closes the temporary duplicate immediately and keeps listening even
if the request fails. Four acceptors share one listener. The client
launcher reads the port once. A single deadline covers the entire
greeting, including waits after a short read.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Minor faults | 7,357.5 | 6,653.0 | 1,399.0 | **1,201.5** |
| native | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| native | 10,000 | Minor faults | 17,430.0 | 16,723.0 | **3,403.5** | 3,868.5 |
| native | 10,000 | SYN retries | 1,306.5 | **0.0** | 5,717.5 | 5,887.0 |
| base | 2,000 | Minor faults | 7,495.0 | 6,895.5 | 1,442.5 | **1,208.5** |
| base | 2,000 | SYN retries | **0.0** | **0.0** | **0.0** | **0.0** |
| base | 10,000 | Minor faults | 17,684.5 | 16,485.5 | **3,348.0** | 3,876.0 |
| base | 10,000 | SYN retries | 1,039.0 | **0.0** | 5,580.0 | 5,888.0 |

The next table counts processes out of 24 during which Linux reported
at least one SYN retransmission. The counters cover the whole host.
No runs were removed. The memory column above comes from wait4 and
includes clients and server. No process had a major page fault.

| Profile | Sessions | Previous Paslang | Paslang | Go | Rust |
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

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 71.36 | 102.01 | 0.703 | 20.67 | 34.05 | 0.607 |
| native | 10,000 | 288.24 | 4172.83 | 0.069 | 75.00 | 149.38 | 0.502 |
| base | 2,000 | 52.20 | 111.53 | 0.465 | 30.04 | 39.67 | 0.757 |
| base | 10,000 | 346.73 | 4194.75 | 0.082 | 58.54 | 151.36 | 0.387 |

All four termd rows passed both 0.99 limits with matching output.
The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p238-servers.json) retains all 16 rows,
including httpd, dnsd and apisrv. All 16 passed.

## Forty alternating rounds per profile and load

The [selected run](https://raw.githubusercontent.com/wiki/garacil/paslang/p238-forty.json) used the same server
budgets and separate peak measurements. It ran 320 timed and 320
traced processes. Q3 is the upper quartile of the paired time
ratios. Lower is better in every column.

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Q3 | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 71.33 | 111.87 | 0.589 | 0.695 | 22.01 | 41.66 | 0.528 |
| native | 10,000 | 314.95 | 2197.57 | 0.141 | 0.207 | 79.79 | 146.76 | 0.544 |
| base | 2,000 | 71.48 | 111.57 | 0.631 | 0.706 | 20.88 | 39.90 | 0.523 |
| base | 10,000 | 306.07 | 4135.80 | 0.106 | 0.224 | 69.29 | 144.88 | 0.478 |
