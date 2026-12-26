# Performance comparisons

[Benchmark index](Benchmarks) · [Reproduction guide](Ryzen-9-reproduction) · [Coverage by program](#coverage-by-program)

## Ryzen 9 5950X results

On **23 December 2026**, Paslang had the lowest median in **96 of 96
comparisons** in each of two series on an AMD Ryzen 9 5950X.
We ran Paslang, Go 1.27.5 and Rust 1.100.1 on Linux 7.3.8.

The tables cover 92 timings and four peak memory readings. The original
118 rows covered 94 distinct measurements. We also included two cases
from the text, forwarding a global address and the vector loop at
depth 576. Each series used all six execution orders equally often.
The second reversed the sequence. **Bold** marks the lowest median
after pooling the measured rounds from both series. Lower is better.

[N-body, Mandelbrot, spectral norm and FASTA with C, Rust and Go](#numeric-benchmarks-on-the-ryzen-9-5950x)

[Terminal session timings and peak memory](Terminal-sessions)

[Plain HTTP timings and peak memory](Plain-HTTP)

[JSON API timings and peak memory](Json-API)

[Collector pauses and elapsed time](Collector-pauses)

[Concurrent recursion timings](Concurrent-recursion)

[Cache replacement timings and peak memory](Cache-replacement)

[Stack growth, page faults and peak memory](Stack-growth)

[New dispatch measurements for active and parked workers](Parallel-dispatch)

In 7 comparisons the lowest two medians differed by at most 1% in
at least one series. In 6, Paslang's interquartile range overlapped
that of Go or Rust. Treat the two 4 KiB reads as practical ties with
Rust. In that run Rust had lower mean and p99 dispatch overhead, and Go
incurred fewer minor page faults in the stack tests. See the
[separate series, dispatch tails and page faults](https://github.com/garacil/paslang/wiki/Ryzen-9-reproduction#both-series)
and the [previous 82 of 96 results](https://github.com/garacil/paslang/blob/64a3fa657b8f0bb066667dd985b0cb5b9f7aa5e1/README.md#benchmarks).

[Medians and quartiles](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9.csv) · [Individual rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) · [Method and source code](https://github.com/garacil/paslang/wiki/Ryzen-9-reproduction) · [Earlier tables](https://github.com/garacil/paslang/blob/5baaddd5501bc72dbcf49a1c85acbb682a953abc/README.md#benchmarks)

### Services, concurrency and stacks

The 16-worker test uses 100 µs bodies, a 200 µs pause and a 1,500 µs
spin budget. The launch test starts a new Rust OS thread per task.
The million-task test uses Tokio on one thread. The channel test uses
two unbuffered channels and one Rust worker thread.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 128,000 socket echoes, 4 CPUs, ms | **252.373** | 292.772 | 368.489 |
| 400,128 requests to 16 parked handlers, 4 CPUs, ms | **366.238** | 371.054 | 3,078.987 |
| 250,000 channel receives into record fields, ms | **7.699** | 19.191 | 10.519 |
| b4chan, one million round trips, ms | **83.215** | 303.128 | 14,132.120 |
| b3spawn, one million tasks, ms | **42.643** | 529.074 | 317.814 |
| Launch, compute and join, fresh Rust thread, ns/task | **302.235** | 419.604 | 38,463.667 |
| Last of 16 workers to start, µs | **0.4900** | 0.6150 | 1.100 |
| Dispatch through return minus one body, µs | **0.8925** | 61.199 | 1.252 |
| Four page readers, 1 CPU, scheduler limit 4, ms | **49.132** | 54.514 | 82.528 |
| Four page readers, 1 CPU, scheduler limit 1, ms | **41.620** | 48.084 | 82.519 |
| Four page readers, 4 CPUs, scheduler limit 4, ms | **24.459** | 37.337 | 26.610 |
| 20 descents to a million calls, 1 CPU, ms | **81.649** | 181.325 | 192.331 |
| 2,000 tasks × 20,000 calls, 1 CPU, ms | **164.085** | 1,737.003 | 816.094 |
| 20 descents to a million calls, 32 CPUs, ms | **84.030** | 180.540 | 192.883 |
| 2,000 tasks × 20,000 calls, 32 CPUs, ms | **27.896** | 119.199 | 150.448 |
| 8 million closures in 64 slots, ms | **33.628** | 199.250 | 97.176 |
| 32,768 short requests retained by closures, ms | **1.904** | 4.110 | 4.598 |

### Service bursts on loopback

With at least 32 routines waiting for I/O, Paslang now makes one
extra search for work before the final checks for sleep. This limits
repeated calls to `epoll_wait` with a zero timeout.

Paslang led Go and Rust in **12 of 12** cases for each of elapsed
time, peak RSS and minor faults. These 1,152 processes are separate
from the 96 comparisons above. Each run counts all clients launched.
The number active at once depends on scheduling. The TCP comparisons
cover two Paslang builds, Go and Rust. The Unix socket test below
also includes C.

In a [separate test with every connection held open](https://github.com/garacil/paslang/wiki/Open-connections),
Paslang led both peers in resident memory and minor faults across
all six combinations of service and client count.

### Terminal sessions on loopback

Each client checks a greeting, a name change, an echo, an unknown
command and a farewell. A separate writer handles each session.
Its channel can hold 64 lines. The server counts the quit before sending `bye`.

The Ryzen 9 5950X ran all 24 orders of the four builds on 26 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 34.02 | **33.50** | 114.28 | 102.33 |
| native | 2,000 | Peak (MiB) | **4.58** | 4.59 | 51.12 | 4.96 |
| native | 2,000 | Minor faults | **707.0** | 708.0 | 1,403.5 | 1,211.5 |
| native | 10,000 | Time (ms) | 163.81 | **163.37** | 4,162.21 | 4,161.11 |
| native | 10,000 | Peak (MiB) | **7.18** | 7.20 | 142.53 | 13.14 |
| native | 10,000 | Minor faults | **1,049.0** | 1,050.5 | 3,635.5 | 3,898.0 |
| base | 2,000 | Time (ms) | 33.75 | **33.10** | 116.72 | 99.67 |
| base | 2,000 | Peak (MiB) | **4.57** | 4.59 | 51.31 | 4.96 |
| base | 2,000 | Minor faults | **698.5** | 717.0 | 1,389.5 | 1,221.5 |
| base | 10,000 | Time (ms) | 164.27 | **161.64** | 3,178.21 | 4,146.38 |
| base | 10,000 | Peak (MiB) | **7.18** | 7.19 | 148.65 | 13.35 |
| base | 10,000 | Minor faults | **1,040.0** | 1,044.0 | 3,286.0 | 3,880.5 |

With native tuning and 10,000 sessions, the median peak was
7.20 MiB in Paslang and 13.14 MiB in Rust. The new build had a lower
median time than the previous build in all four cases.
The wiki lists differences for each load and profile.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Reproduce the comparison](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/termd-rust/README.md) · [Raw samples and Go budget](https://github.com/garacil/paslang/wiki/Terminal-sessions)

**Terminal sessions held open after the greeting**

| Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 2,000 | RSS (MiB) | **10.01** | 11.86 | 66.13 | 12.97 |
| 2,000 | Minor faults | **743.0** | 748.0 | 1,742.0 | 2,543.0 |
| 10,000 | RSS (MiB) | 43.21 | **43.20** | 229.65 | 48.11 |
| 10,000 | Minor faults | 2,602.5 | **2,464.5** | 28,027.5 | 11,658.5 |

These are medians of four native runs with both endpoints still open.
We checked 4,001 or 20,001 sockets before reading resident memory and
minor faults. At 10,000 sessions, Paslang used less memory than Rust in 4 of 4 rounds.
Paslang used 42.13 to 44.34 MiB
and Rust used 47.75 to 48.15 MiB.
[All three services and raw data](https://github.com/garacil/paslang/wiki/Open-connections).

### Plain HTTP on loopback

Each client checks three HTTP/1.1 greetings on one connection.
A final connection checks the JSON counts for requests, connections
and errors.

The Ryzen 9 5950X ran all 24 orders of the four builds on 26 December
2026. Each burst cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Clients | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | **28.07** | 28.40 | 128.66 | 107.79 |
| native | 2,000 | Peak (MiB) | 4.61 | 4.61 | 58.53 | 7.54 |
| native | 2,000 | Minor faults | 859.5 | **859.0** | 1,643.5 | 2,307.0 |
| native | 10,000 | Time (ms) | **138.84** | 143.33 | 1,380.37 | 2,137.31 |
| native | 10,000 | Peak (MiB) | 7.14 | **7.09** | 162.00 | 24.11 |
| native | 10,000 | Minor faults | **1,052.5** | 1,054.5 | 3,538.5 | 6,676.0 |
| base | 2,000 | Time (ms) | **28.42** | 28.54 | 126.84 | 104.29 |
| base | 2,000 | Peak (MiB) | 4.67 | **4.65** | 57.27 | 7.63 |
| base | 2,000 | Minor faults | 861.0 | **860.0** | 1,599.5 | 2,337.0 |
| base | 10,000 | Time (ms) | 141.84 | **141.36** | 1,398.75 | 1,386.38 |
| base | 10,000 | Peak (MiB) | 7.17 | **7.12** | 164.02 | 24.22 |
| base | 10,000 | Minor faults | **1,053.0** | 1,053.5 | 3,475.5 | 6,705.0 |

With native tuning and 10,000 clients, the median peak was
7.09 MiB in Paslang and 24.11 MiB in Rust. The new build had a lower
median time than the previous build in one of the four cases.
The wiki lists differences for each load and profile.

The 10,000-client burst can fill the TCP accept queue. Elapsed times
include retries. The [open-connection diagnostic](https://github.com/garacil/paslang/wiki/Open-connections)
holds all sockets open after the first response.

[Reproduce the comparison](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/httpd-rust/README.md) · [Raw samples and Go budget](https://github.com/garacil/paslang/wiki/Plain-HTTP)

### JSON API on loopback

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

[Reproduce the comparison](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/apisrv-rust/README.md) · [Raw samples and Go budget](https://github.com/garacil/paslang/wiki/Json-API)

### Paired native runs

The first native HTTP series at 10,000 clients showed a higher median
than the previous build. To check for a change we repeated all six
native loads separately. We kept both series and used the same
binaries, output checks and environment. [All 1,440 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-confirm.csv).

| Service | Clients | Previous Paslang (ms) | Paslang (ms) | Median paired difference (ms) | 95% interval (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| httpd | 2,000 | 28.82 | 28.64 | 0.04 | -0.34 to 0.20 |
| httpd | 10,000 | 141.73 | 142.90 | 0.87 | -0.06 to 1.97 |
| termd | 2,000 | 33.74 | 33.58 | -0.13 | -0.60 to 0.53 |
| termd | 10,000 | 165.57 | 166.01 | 0.13 | -1.71 to 2.42 |
| apisrv | 2,000 | 38.53 | 38.72 | 0.05 | -0.27 to 0.29 |
| apisrv | 10,000 | 187.00 | 187.55 | -0.07 | -1.31 to 2.13 |

Each block shuffled the six loads, selected the first build at
random per load and reversed the order for the next pair. Each
service and load ran in 120 pairs over 60 blocks. The difference
subtracts the previous time from the new one within each pair.
The last column is a 95% bootstrap interval for the median paired
difference using 10,000 resamples. All six intervals include
zero. The repeat leaves the direction of these differences uncertain.

### Unix socket echo

Each of 64 clients exchanges 2,000 messages of 64 bytes with a server
over a Unix socket pair. The Ryzen 9 5950X ran all 24 orders of the
four programs per core count on 26 December 2026. Each cell gives
the median of 24 runs. The second series reversed all 192 launches.
All 384 processes printed 16,437,760.

| Series | Physical cores | Measure | Paslang | C (GCC) | Rust | Go |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| First | 1 | Elapsed (ms) | **1,023.21** | 1,530.11 | 1,514.04 | 1,065.39 |
| First | 4 | Elapsed (ms) | **247.78** | 370.39 | 366.59 | 288.95 |
| Reverse | 1 | Elapsed (ms) | **1,022.87** | 1,534.28 | 1,513.95 | 1,065.18 |
| Reverse | 4 | Elapsed (ms) | **244.86** | 370.94 | 366.70 | 288.88 |

Paslang completed the 128,000 exchanges fastest on both CPU sets.
C and Rust used less peak memory, and all three peers incurred
fewer minor page faults than Paslang.
[CPU, memory, paired differences and samples](https://github.com/garacil/paslang/wiki/Socket-pairs).

### Collector pauses

Each value is in **microseconds** on the same Ryzen 9. We summed the
global stops in each completed collection, then took each process's
mean and maximum. The table shows the median of each statistic over
24 fresh processes per program on 23 December 2026.

| CPUs | Workload | Paslang mean | Go mean | Paslang max | Go max |
| ---: | --- | ---: | ---: | ---: | ---: |
| 4 | Depth-18 trees | **7.71** | 19.18 | **28.47** | 69.79 |
| 4 | 256 MiB turnover | **15.62** | 24.48 | **25.36** | 36.56 |
| 32 | Depth-18 trees | **9.33** | 44.63 | **45.17** | 345.77 |
| 32 | 256 MiB turnover | **22.80** | 80.13 | **38.13** | 289.51 |

Paslang had shorter mean and maximum cycle pauses on both workloads.
Go completed the 256 MiB turnover sooner. Rust frees its trees through
ownership, so its comparison is in the elapsed-time and memory tables.
This series is separate from the 96 comparisons above.

[Workloads and budget](https://github.com/garacil/paslang/blob/a251fec62a177c418d10ec9ad8b13dfbf8a8535d/scripts/bench/gc/README.md#cycle-pauses) · [Timings, memory and raw samples](https://github.com/garacil/paslang/wiki/Collector-pauses)

### Sixteen routines in deep recursion

On 23 December 2026 we measured how long all sixteen routines took
to reach the bottom of their stacks on the same Ryzen 9. Each time
is a median in milliseconds over 40 processes. Narrow and alternating
use 30,000 calls through one and two functions respectively. Wide uses
6,000 calls with 48 extra integers in every frame.

| CPUs | Recursion | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: |
| 1 | Narrow | **3.544** | 40.261 | 11.663 |
| 1 | Alternating | **3.332** | 39.885 | 11.453 |
| 1 | Wide | **8.823** | 15.263 | 20.204 |
| 16 | Narrow | **1.576** | 7.493 | 1.725 |
| 16 | Alternating | **1.516** | 7.207 | 1.870 |
| 16 | Wide | **2.495** | 8.954 | 2.674 |

Paslang had the lowest median time in all six descents. Rust used less
peak resident memory. On 16 CPUs Go finished the subsequent forced
collection sooner. These additional timings are separate from the
96 comparisons above.

[Programs and method](https://github.com/garacil/paslang/blob/ed1c750aa672c78f38322e903751cf1c2ff00757/scripts/bench/gc/README.md#concurrent-recursion-on-ryzen-9-p752-23-december-2026) · [Both series, memory and controls](https://github.com/garacil/paslang/wiki/Concurrent-recursion)

### Replacing a 48 MiB cache

On 23 December 2026 each program filled and dropped a cache twenty
times on four cores of the same Ryzen 9. Each row gives the median of
48 processes across two balanced series. Entries are written sparsely,
so peak resident memory can fall below the logical cache size.

| Other workers | Metric | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: |
| 0 | Time (ms) | **129.0** | 149.0 | 568.5 |
| 0 | Peak MiB | **45.7** | 97.6 | 50.2 |
| 4 | Time (ms) | **180.0** | 309.0 | 774.5 |
| 4 | Peak MiB | **45.5** | 99.2 | 50.4 |

Paslang had the lowest elapsed time and peak memory in both cases.
Go incurred fewer minor page faults. The three compilers could
optimize the temporary buffers freely. These additional measurements
are separate from the 96 comparisons above.

[Cache programs and method](https://github.com/garacil/paslang/blob/f104fd67c4ad3b71dc4377c845e733fec8181450/scripts/bench/gc/README.md#replacing-a-cache-on-ryzen-9-p768-23-december-2026) · [Both series and collector checks](https://github.com/garacil/paslang/wiki/Cache-replacement)

### Stack growth after the allocator change

On 23 December 2026 we repeated both recursive workloads on the same
Ryzen 9. Each number is the median of 48 processes across two balanced
series. The counts include startup and stack growth. Lower is better
in every row.

| Descents × depth | CPUs | Metric | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: |
| 20 × 1,000,000 | 1 | ms | **73.621** | 181.730 | 185.193 |
| 20 × 1,000,000 | 1 | Minor faults | **70** | 159 | 7,898 |
| 20 × 1,000,000 | 1 | Peak KiB | **22,700** | 62,004 | 33,666 |
| 2,000 × 20,000 | 1 | ms | **94.550** | 1,734.681 | 810.438 |
| 2,000 × 20,000 | 1 | Minor faults | **78** | 130 | 316,392.5 |
| 2,000 × 20,000 | 1 | Peak KiB | **2,260** | 9,762 | 52,112 |
| 20 × 1,000,000 | 16 | ms | **75.908** | 175.636 | 197.186 |
| 20 × 1,000,000 | 16 | Minor faults | **78** | 174 | 7,898 |
| 20 × 1,000,000 | 16 | Peak KiB | **22,732** | 63,016 | 33,404 |
| 2,000 × 20,000 | 16 | ms | **19.818** | 124.529 | 168.282 |
| 2,000 × 20,000 | 16 | Minor faults | **136** | 215 | 316,363.5 |
| 2,000 × 20,000 | 16 | Peak KiB | **14,594** | 26,212 | 57,216 |
| 20 × 1,000,000 | 32 | ms | **77.002** | 177.933 | 194.752 |
| 20 × 1,000,000 | 32 | Minor faults | **87** | 185 | 7,898 |
| 20 × 1,000,000 | 32 | Peak KiB | **22,768** | 63,104 | 33,268 |
| 2,000 × 20,000 | 32 | ms | **20.304** | 120.287 | 151.123 |
| 2,000 × 20,000 | 32 | Minor faults | **180.5** | 276 | 316,373 |
| 2,000 × 20,000 | 32 | Peak KiB | **22,844** | 38,608 | 56,996 |

Peak memory for 2,000 descents rose from 1,792 to 2,260 KiB on one CPU.
It remained below Go and Rust at all three CPU counts.
See the [new stack measurements](https://github.com/garacil/paslang/wiki/Stack-growth) for the previous compiler,
the base build, both series and [individual samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p545-stack.csv).
These runs are separate from the original 96 comparisons.

### Parallel dispatch after the scheduler change

On 23 December 2026 we repeated the 16-worker test on the same Ryzen 9.
These measurements are separate from the original 96 comparisons.
Each body runs for 100 µs. The caller waits 200 µs between warm calls.
At 8 and 30 ms, helpers can park after 1,500 µs of active waiting.
All times are in µs. Lower is better.

| Pause | Interval | Statistic | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: |
| 200 µs | Last start | p50 | **0.500** | 0.610 | 1.130 |
| 200 µs | Last start | mean | **0.592** | 2.281 | 1.203 |
| 200 µs | Last start | p99 | **1.021** | 1.940 | 1.890 |
| 200 µs | Return minus body | p50 | **0.913** | 61.143 | 1.272 |
| 200 µs | Return minus body | mean | **1.025** | 49.766 | 1.438 |
| 200 µs | Return minus body | p99 | **2.292** | 73.724 | 2.862 |
| 8 ms | Last start | p50 | **13.960** | 109.683 | 15.551 |
| 8 ms | Last start | mean | **14.984** | 113.577 | 17.330 |
| 8 ms | Last start | p99 | **27.521** | 148.843 | 40.681 |
| 8 ms | Return minus body | p50 | **14.292** | 178.916 | 15.773 |
| 8 ms | Return minus body | mean | **15.472** | 195.234 | 19.963 |
| 8 ms | Return minus body | p99 | **28.393** | 837.170 | 44.693 |
| 30 ms | Last start | p50 | **31.421** | 232.755 | 229.195 |
| 30 ms | Last start | mean | **90.832** | 264.158 | 148.117 |
| 30 ms | Last start | p99 | 717.966 | 578.383 | **388.178** |
| 30 ms | Return minus body | p50 | **31.983** | 313.159 | 236.118 |
| 30 ms | Return minus body | mean | **100.241** | 361.705 | 154.728 |
| 30 ms | Return minus body | p99 | 1530.966 | 1622.918 | **398.581** |
| 30 ms repeat | Last start | p99 | **371.138** | 569.790 | 392.466 |
| 30 ms repeat | Return minus body | p99 | **390.538** | 894.526 | 406.939 |

Each language ran 48,000 warm calls and 600 calls at each longer pause.
The slowest calls varied widely after 30 ms, so we repeated that case
with 1,800 more calls per language across all six program orders.
The last two rows show this separate check.

Across [all seven pauses and both body lengths](Parallel-dispatch),
Paslang had the lowest median and mean in all 28 comparisons and
the lowest p99 in 18. With a 20 µs body after 8 ms, the median return
overheads differed by just 0.040 µs between Paslang and Rust.
The winner changed with the order. Treat this as a practical tie.

### Files, datagrams and calls to C

Each UDP test includes socket setup and exit. Both use a single
scheduler processor. The second allows the two logical CPUs on one
core. Positional reads time only the loop. Short and long file rows
measure time and peak resident memory (RSS) in separate runs.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Cached 4 KiB positional read, ns/read | **787.748** | 905.751 | 788.704 |
| Direct 4 KiB positional read, µs/read | **15.296** | 15.946 | 15.313 |
| 8,192 UDP datagrams of 4 KiB, 1 CPU, ms | **33.978** | 42.994 | 34.616 |
| 8,192 UDP datagrams of 4 KiB, 2 SMT siblings, ms | **33.967** | 42.172 | 34.673 |
| 256 in-memory SQLite queries, ms | **90.215** | 91.735 | 90.748 |
| Optional C call, compare 16 bytes, ns/call | **2.797** | 70.149 | 2.982 |
| 64 request lines read into record fields, ms | **0.4233** | 0.9770 | 0.7471 |
| One line over 1 MiB and 63 short lines, 64 record fields, ms | **1.403** | 1.570 | 1.517 |
| 32,768 short requests from a regular file, 64 fields per batch, ms | **1.908** | 3.582 | 3.230 |
| Short file, peak RSS, KiB | **1,692** | 5,732 | 2,284 |
| 4,096 long lines from a regular file, 64 fields per batch, ms | **7.340** | 30.276 | 15.950 |
| Long file, peak RSS, KiB | **1,692** | 8,308 | 3,816 |
| 4,096 long lines from a pipe, 64 fields per batch, ms | **8.950** | 34.141 | 18.660 |

### JSON, HTTP and embedded text

The JSON writers rotate 12 values. Parsing builds a document and
counts its values. The HTTP programs parse the same six requests,
including fixed-length and chunked bodies. The two checksum rows
measure the loop and the complete process separately.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Write 200,000 flat JSON objects, ms | **54.973** | 265.048 | 86.456 |
| Write 200,000 nested JSON objects, ms | **73.601** | 279.311 | 85.050 |
| Write 200,000 flat JSON objects, KiB | **484** | 2,180 | 2,450 |
| Write 200,000 nested JSON objects, KiB | **484** | 2,188 | 2,440 |
| Parse seven JSON files and count values, 10 passes, ms | **247.718** | 504.798 | 325.743 |
| Parse 200,000 HTTP/1.1 requests with bodies, ms | **150.937** | 451.262 | 164.974 |
| Embedded text checksum, 125 KiB × 256, loop, ms | **13.389** | 39.206 | 38.831 |
| Embedded text checksum, 125 KiB × 256, whole process, ms | **13.766** | 40.118 | 39.518 |

### Maps, trees and strings

The long-string tests make 4,096 copies unless they explicitly retain a
reference. A private ring keeps the last 64 copies for a second pass.
Other variants retain a character pointer or publish the array address.
THP means Linux transparent huge pages.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| b5map, integer keys, ms | **81.623** | 127.535 | 88.816 |
| b6smap, string keys, ms | **313.353** | 394.848 | 346.763 |
| b11tree, B+ tree with one million keys, ms | **238.802** | 319.580 | 306.364 |
| Append 20 million integers and sum them, ms | **31.472** | 163.364 | 35.594 |
| b8ptr, 32 MiB buffer and linked list, ms | **69.730** | 100.157 | 85.379 |
| b2str, string construction, ms | **57.335** | 102.805 | 124.661 |
| 4,096 fresh 69-byte strings, ms | **0.4539** | 1.053 | 0.7960 |
| 4,096 long strings retained by reference, ms | **0.5651** | 1.184 | 1.383 |
| 4,096 owned copies of long strings, 64 live, ms | **3.140** | 5.481 | 3.532 |
| 4,096 long copies into 64 reusable buffers, ms | **2.006** | 2.624 | 3.150 |
| 4,096 private string copies, last 64 retained, ms | **2.651** | 5.446 | 3.785 |
| 4,096 private string copies, all retained, host THP, ms | **7.045** | 9.740 | 30.492 |
| 4,096 private string copies, all retained, THP off, ms | **29.950** | 34.728 | 30.512 |
| 4,096 copies, last 64 and an older character pointer, ms | **2.635** | 5.578 | 3.872 |
| All 4,096 strings and one character pointer, ms | **7.062** | 9.806 | 30.854 |
| 4,096 string copies, published array pointer, last 64 retained, ms | **2.669** | 5.532 | 3.794 |
| 4,096 string copies, published array pointer, all retained, ms | **7.135** | 9.752 | 30.642 |

### Retained strings across workers

Each test keeps 512 copies alive until every worker finishes.
The host allowed transparent huge pages. The off setting applies only
to the measured processes.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 65,539 bytes, 4 workers, host THP, ms | **3.932** | 8.986 | 6.334 |
| 65,539 bytes, 4 workers, THP off, ms | **5.659** | 10.491 | 6.067 |
| 65,539 bytes, 1 worker, THP host, ms | **5.210** | 5.869 | 18.769 |
| 65,539 bytes, 1 worker, THP off, ms | **17.722** | 20.586 | 18.513 |
| 65,535 bytes, 4 workers, THP host, ms | **3.898** | 8.335 | 6.213 |
| 65,535 bytes, 4 workers, THP off, ms | **5.677** | 9.743 | 6.165 |
| 65,535 bytes, 1 worker, THP host, ms | **5.191** | 5.657 | 18.801 |
| 65,535 bytes, 1 worker, THP off, ms | **17.569** | 19.438 | 18.430 |

### Memory copies and arrays

The streaming test uses 2 MiB blocks. The 64 KiB reuse test uses
ordinary copies. The integer tests process 65,536 arrays. Fill and
score time separate phases. The pointer tests include both and feed
each score into the next fill.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Copy 1 byte, ns/pass | **2.355** | 4.285 | 3.895 |
| Copy 128 bytes, ns/pass | **4.481** | 11.044 | 11.009 |
| Copy 256 bytes, ns/pass | **5.070** | 11.125 | 10.788 |
| 1,024 bytes, one buffer pair, ns/pass | **13.116** | 18.555 | 18.171 |
| 64 KiB, one buffer pair, ns/pass | **1,231.670** | 1,297.264 | 1,262.116 |
| 1 GiB through two reused 64 KiB buffers, ms | **20.163** | 20.879 | 20.589 |
| 1 GiB through two 128 MiB buffers, streaming, ms | **50.149** | 50.797 | 51.506 |
| Two 64 MiB rotations, ms | **14.761** | 22.077 | 16.373 |
| Two 192 MiB rotations, ms | **116.746** | 163.517 | 139.494 |
| Zeroed local array, ns/call | **305.435** | 342.879 | 314.601 |
| Pass a scratch array address, ns/call | **3.121** | 343.056 | 12.794 |
| Overwrite the entire local array, ns/call | **617.958** | 999.226 | 632.155 |
| Forward a global address, ns/call | **1.618** | 3.592 | 1.766 |
| Four integers per array, fill phase, ms | **0.1543** | 0.3170 | 0.1673 |
| 64 integers per array, fill phase, ms | **0.9385** | 5.642 | 2.398 |
| 64 integers per array, shift and XOR phase, ms | **0.6165** | 2.400 | 0.8973 |
| 64 integers per array, local pointer, ms | **2.164** | 9.566 | 3.951 |
| 64 integers per array, private global pointer, ms | **2.190** | 13.507 | 3.817 |

### Startup, arguments and arithmetic

The argument tests scan an in-memory array one million times.
The vector loops perform the same number of fused multiply-adds.
The single-interval XOR measurements include the cost of the timer.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Process startup and one numeric pass, ms | **0.3805** | 0.9714 | 0.7226 |
| 33,554,432 integer conversions and additions, ms | **30.236** | 31.164 | 30.546 |
| Scan mixed arguments by index, ms | **11.153** | 22.380 | 13.552 |
| Scan grouped arguments by index, ms | **14.917** | 25.610 | 17.988 |
| Scan odd arguments by index, ms | **10.546** | 20.105 | 13.921 |
| b7narrow, narrow integers, ms | **200.528** | 358.290 | 240.336 |
| b1loop, arithmetic loop, ms | **887.413** | 889.848 | 887.838 |
| b10rot, 100 million xoshiro256 outputs, ms | **89.080** | 90.104 | 95.370 |
| b9hash, SHA-256 and CRC-32C over 1 MiB, ms | **51.437** | 53.833 | 51.791 |
| 4 × 16 FMA, depth 576, ms | **45.887** | 102.932 | 46.241 |
| 4 × 16 FMA, depth 2,304, ms | **45.258** | 101.716 | 45.983 |
| XOR through 2 billion, including timer, ms | **0.000640** | 592.872 | 74.133 |
| XOR through 2 billion, global counter, including timer, ms | **0.000630** | 1,185.305 | 74.150 |
| XOR over 20,000 varying intervals, ms | **0.0509** | 291.609 | 36.849 |
| 100,000 array sums, 205,551,227 integers, ms | **8.003** | 122.764 | 8.808 |

## Numeric benchmarks on the Ryzen 9 5950X

On 25 December 2026, Paslang had the lowest median in all four tests
in both series with **scalar source in every language**. The compiler
generated vector instructions for the original Paslang loops.
We used one calculation thread on CPU 14. The table gives elapsed
**milliseconds** over 24 runs per cell, including process startup and
output. We verified all four outputs byte for byte before timing.

| Workload and input | Paslang (scalar source) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **194.12** | 405.45 | 252.25 | 322.47 |
| Mandelbrot, 3,200 × 3,200 | **193.20** | 686.41 | 706.77 | 681.97 |
| Spectral norm, n = 2,200 | **172.55** | 263.16 | 258.93 | 258.78 |
| FASTA, n = 2,500,000 | **205.12** | 358.04 | 329.66 | 355.76 |

[Programs and runner](https://github.com/garacil/paslang/tree/main/scripts/bench/numeric) · [Both series and checks](https://github.com/garacil/paslang/wiki/Numeric-benchmarks) · [384 individual timings](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-final-ryzen9.csv)

**Earlier compiler with explicit SIMD**

The following comparison used the same inputs and a different Paslang
program on the [earlier compiler](https://github.com/garacil/paslang/commit/80561925bd8085c44c19cfe7c18e2571e9b86093).
It used hand-written AVX2 assembly for N-body and `V256` operations for
the other tests. The other three languages used scalar source.

| Workload and input | Paslang (explicit SIMD) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **168.44** | 406.98 | 253.70 | 328.08 |
| Mandelbrot, 3,200 × 3,200 | **256.16** | 692.70 | 717.98 | 689.21 |
| Spectral norm, n = 2,200 | **67.44** | 265.94 | 261.47 | 261.21 |
| FASTA, n = 2,500,000 | **132.60** | 359.64 | 331.42 | 359.39 |

[384 timings with explicit SIMD](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-ryzen9.csv) · [Earlier scalar control](https://github.com/garacil/paslang/wiki/Numeric-benchmarks#scalar-control)

Both comparisons are separate from the 96 results above.

---

## Earlier measurements by compiler revision

The remaining sections preserve the original measurements on each machine. The 96 comparisons from 23 December use a single build across all workloads.

## Ryzen 9 5950X, December 16–22, 2026

[Ryzen 9 benchmark details](Benchmarks-Ryzen-5950X) · [December 19 medians and quartiles](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen-5950x-dec19.csv) · [All 320 JSON rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p638-json.csv)

[Closure samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p748-closures.csv) · [Recursion samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p870-stackgrow.csv) · [Record input samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p868-readplace.csv)

Paslang recorded the lowest median in **59 of the 59 rows** below.
The two tables cover selected workloads and include four memory measurements.
Two rows time the same embedded text checksum. Paslang led both
the loop and the whole process in both series. The loop fell from
38.883 to **13.428 ms**. The [optional C call](Benchmarks-Ryzen-5950X#full-sqlite-queries-on-the-ryzen-9-5950x-p873)
took **2.836 ns** against 3.022 ns in Rust and 70.409 ns in Go.
The [256 SQLite queries](Benchmarks-Ryzen-5950X#full-sqlite-queries-on-the-ryzen-9-5950x-p873)
took **89.861 ms** in Paslang, 90.771 ms in Rust and 91.801 ms in Go.
Paslang led both series with overlapping quartiles against Rust.
In the [read and UDP tests](Benchmarks-Ryzen-5950X#short-system-calls-p830), Paslang had the lowest median
in both orders. It read 4 KiB from cache in **762.246 ns** and handled
8,192 UDP datagrams on one CPU in **34.005 ms**. Direct reads were
effectively tied with Rust at about **15.35 µs**.

Creating [eight million closures in 64 slots](Benchmarks-Ryzen-5950X#retained-closures)
took **33.565 ms**, down from 567.200 ms. Paslang took **65.5% less
time than Rust** and **83.1% less than Go**. When the old closure
cannot be used after replacement, the compiler reuses the storage
in its slot. Keeping 32,768 input lines in closures took **1.768 ms**
against 4.079 ms in Go and 4.503 ms in Rust.

[Recursive calls](Benchmarks-Ryzen-5950X#recursive-calls)
used 16 bytes of stack per frame. Twenty descents to a million calls
took **78.787 ms** on one CPU. Running 2,000 tasks to a depth of
20,000 calls each took **33.085 ms** on 32 CPUs. Paslang had the
lowest time and peak resident memory in all four cases. Go incurred
the fewest minor page faults.

Reading [one line over 1 MiB and 63 short lines](Benchmarks-Ryzen-5950X#reading-an-oversized-line)
took **1.362 ms** in Paslang, down from 1.797 ms. That was **7.1% less
time than Rust** and **15.6% less than Go**. Paslang reused its input
buffer and cut peak resident memory from 2,580 to 1,692 KiB. In the
second series Paslang took 1.386 ms, Rust 1.484 ms and Go 1.618 ms.

Paslang read [32,768 short requests](Benchmarks-Ryzen-5950X#private-input-records)
into record fields in **1.765 ms**, down from 3.079 ms. That took
**44.9% less time than Rust** and **51.0% less than Go**. Reversing
the run order gave 1.767 ms for Paslang, 3.182 ms for Rust and
3.535 ms for Go.

Reading 4,096 long lines from a file took **7.593 ms**, down from
11.044 ms. The same input through a pipe took **8.437 ms**. Reusing
storage for private records cut peak RSS from 2,836 KiB for the
short file and 12,260 KiB for the long file to 1,692 KiB for each.
The same program with empty input peaked at 1,692 KiB. Minor page faults fell
from 677 to 49 and from 1,110 to 321, respectively.

Paslang made [4,096 owned copies of long strings](Benchmarks-Ryzen-5950X#copying-long-strings)
in **3.042 ms**, down from 7.317 ms. It took **12.5% less time than
Rust** and **45% less than Go**. The compiler reused 64 private buffers
while copying all 54,637,568 bytes.

With [explicit buffer reuse](Benchmarks-Ryzen-5950X#explicit-buffer-reuse),
the same 4,096 copies took **2.054 ms** in Paslang, 2.851 ms in Go
and 3.163 ms in Rust. Paslang used **28.0% less time than Go** and
**35.1% less than Rust**. Grouping the private strings in memory
cut median minor page faults from 724 to 90.

When the program [retained the last 64 copies](Benchmarks-Ryzen-5950X#retaining-the-last-64-strings)
and checked the row array's address, Paslang took **2.612 ms**, down
from 3.608 ms. That was **29.3% less time than Rust** and **52.6% less
than Go**.

[Keeping all 4,096 strings](Benchmarks-Ryzen-5950X#retaining-all-string-copies)
took **7.325 ms** in Paslang, down from 13.545 ms. That was **25.5%
less time than Go** and **75.6% less than Rust** with the host's page
policy. With transparent huge pages disabled, Paslang and Rust were
within 0.5% of each other.

In the [16-worker loop](Benchmarks-Ryzen-5950X#parallel-work),
the last worker started after **0.600 µs**, compared with 0.660 µs in Go
and 1.180 µs in Rust. Median overhead through return fell from 1.102
to **0.972 µs**. Rust had lower mean and 99th-percentile overhead.

On the Ryzen 9 5950X, Paslang wrote 200,000 flat JSON objects in
**53.65 ms**, using **38% less time than Rust** and **80% less than Go**.
With two nested groups the reductions were 13% and 73%. The Paslang
process peaked at 504 KiB in both tests. The hand-written two-pass
Paslang encoder used 464 KiB and took 136.66 and 147.28 ms.

Paslang also recorded the lowest median in all **96 short-copy layouts**
in each of two runs. For an aligned 256-byte copy, the median fell from
11.199 to 5.450 ns per pass. The loop writes the first source byte and
reads the destination on every pass.

### Workloads where Paslang recorded the lowest median

These December 18–19, 2026 measurements used Linux amd64, Go 1.27.5 and
Rust 1.100.1. Each row identifies the compiler milestone measured.
Times and peak resident memory come from separate runs. Where there were
two launch orders the table gives the first. **Bold** marks the lowest
median in each row. Small leads may fall within run-to-run variation.

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Flat JSON, native (P638), ms | **53.650** | 265.422 | 86.177 |
| Nested JSON, native (P638), ms | **74.239** | 278.911 | 84.986 |
| Flat JSON, native (P638), KiB | **504** | 2184 | 2452 |
| Nested JSON, native (P638), KiB | **504** | 2192 | 2436 |
| Mixed arguments, index (P860), ms | **11.538** | 22.372 | 13.571 |
| Grouped arguments, index (P860), ms | **15.879** | 25.594 | 17.937 |
| Odd arguments, index (P860), ms | **10.816** | 20.081 | 13.901 |
| 1 byte (P856), ns/pass | **2.141** | 4.279 | 3.905 |
| 128 bytes (P856), ns/pass | **4.285** | 11.026 | 11.022 |
| 256 bytes (P856), ns/pass | **5.450** | 11.130 | 10.812 |
| Zeroed local (P861), ns/call | **306.666** | 342.491 | 314.107 |
| Scratch address (P861), ns/call | **3.274** | 342.692 | 13.030 |
| Full overwrite (P861), ns/call | **618.483** | 998.137 | 632.158 |
| Two 64 MiB rotations (P862), ms | **15.838** | 22.002 | 16.290 |
| Two 192 MiB rotations (P862), ms | **43.148** | 65.287 | 49.373 |
| 4 × 16 FMA, depth 2,304 (P864), ms | **46.181** | 101.647 | 46.593 |

The [JSON writers](Benchmarks-Ryzen-5950X#writing-json-objects) rotate twelve string values and reject
duplicate names, malformed UTF-8 and Unicode noncharacters. Each median
covers 40 rounds. The argument tests scan an in-memory array one million
times. The local arrays hold 32 KiB. Passing an address without reading
the array and overwriting the whole array measure different work.

The [4 × 16 vector loop](Benchmarks-Ryzen-5950X#floating-point-vector-loops) performs 2,415,919,104 fused
multiply-adds per run. Its lead over Rust at depth 2,304 is under 1%.
At depth 576, Rust led with 46.230 ms against 47.641 for Paslang and
102.775 for Go. In a separate test, forwarding a global address took
1.801 ns in Paslang and 1.784 ns in Rust. The order reversed in the
second series.

### Other workloads on the same processor

The array tests process 65,536 arrays. The eight P844 cases keep
512 copies alive until the workers finish. P831 replaces 64 strings
per batch and scores them before filling the next batch. P865 uses
the same input with 64 buffers that the program reuses. P835 moves
each batch into a ring and revisits the final 64 strings. P836
keeps all 4,096 copies and revisits each one. P812 uses
a Paslang future, a Go goroutine and a fresh Rust OS thread for
each task. A Rust thread pool would measure a different operation.

The following measurements span December 16–22. The UDP rows time
a complete process. Both use one scheduler processor. The second
also allows the sibling logical CPU on the same core. The read
rows time the loop alone. The older P807 read measurements remain
in the [Ryzen 9 results](Benchmarks-Ryzen-5950X#file-reads-and-memory).

| Workload and unit | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Four integers per array, fill phase (P843), ms | **0.161** | 0.325 | 0.168 |
| 64 integers per array, fill phase (P840), ms | **0.9504** | 5.6514 | 2.3936 |
| 64 integers per array, shift and XOR phase (P840), ms | **0.6217** | 2.3959 | 0.8967 |
| 64 integers per array, local pointer (P840), ms | **4.5939** | 10.7413 | 5.0883 |
| 64 integers per array, private global pointer (P840), ms | **3.4276** | 14.7103 | 4.9522 |
| 1 GiB through two 128 MiB buffers (P842), ms | **53.764** | 53.974 | 57.483 |
| 1,024 bytes, one buffer pair (P848), ns/pass | **12.972** | 18.545 | 18.139 |
| 64 KiB, one buffer pair (P848), ns/pass | **1241.736** | 1293.568 | 1265.132 |
| 512 retained strings of 65,539 bytes, 4 workers, host THP (P844), ms | **4.062** | 9.462 | 6.264 |
| Same strings, transparent huge pages disabled (P844), ms | **5.819** | 10.633 | 6.189 |
| 65,539 bytes, 1 worker, THP host (P844), ms | **5.208** | 6.079 | 19.431 |
| 65,539 bytes, 1 worker, THP off (P844), ms | **17.919** | 20.997 | 18.659 |
| 65,535 bytes, 4 workers, THP host (P844), ms | **4.018** | 8.710 | 6.225 |
| 65,535 bytes, 4 workers, THP off (P844), ms | **5.743** | 9.983 | 6.190 |
| 65,535 bytes, 1 worker, THP host (P844), ms | **5.194** | 5.820 | 19.330 |
| 65,535 bytes, 1 worker, THP off (P844), ms | **17.815** | 19.982 | 18.708 |
| 4,096 owned copies of long strings, 64 live (P831), ms | **3.042** | 5.535 | 3.476 |
| 4,096 long copies into 64 reusable buffers (P865), ms | **2.054** | 2.851 | 3.163 |
| 4,096 string copies, published array pointer, last 64 retained (P835), ms | **2.612** | 5.506 | 3.693 |
| 4,096 string copies, published array pointer, all retained (P836), ms | **7.325** | 9.838 | 29.959 |
| 8 million closures in 64 slots (P748), ms | **33.565** | 198.804 | 97.279 |
| 32,768 short requests retained by closures (P748), ms | **1.768** | 4.079 | 4.503 |
| Deep recursion, 1 CPU (P870), ms | **78.787** | 184.532 | 185.407 |
| Many recursive tasks, 1 CPU (P870), ms | **151.100** | 1790.053 | 809.703 |
| Deep recursion, 32 CPUs (P870), ms | **80.127** | 176.363 | 198.730 |
| Many recursive tasks, 32 CPUs (P870), ms | **33.085** | 120.397 | 151.171 |
| One line over 1 MiB and 63 short lines, 64 record fields (P867), ms | **1.362** | 1.614 | 1.467 |
| 32,768 short requests from a regular file, 64 fields per batch (P868), ms | **1.765** | 3.603 | 3.204 |
| 32,768 short requests from a regular file, 64 fields per batch (P868), KiB | **1,692** | 7,788 | 2,288 |
| 4,096 long lines from a regular file, 64 fields per batch (P868), ms | **7.593** | 29.834 | 15.556 |
| 4,096 long lines from a regular file, 64 fields per batch (P868), KiB | **1,692** | 8,308 | 3,826 |
| Same 4,096 long lines through a pipe, 64 fields per batch (P868), ms | **8.437** | 31.848 | 16.502 |
| Launch, compute and join, fresh Rust thread (P812), ns/task | **326.113** | 441.003 | 39,470.754 |
| 256 in-memory SQLite queries (P873), ms | **89.861** | 91.801 | 90.771 |
| Last of 16 workers to start (P859b), µs | **0.600** | 0.660 | 1.180 |
| Dispatch overhead through return (P859b), µs | **0.972** | 61.143 | 1.332 |
| Optional C call, compare 16 bytes (P873), ns/call | **2.836** | 70.409 | 3.022 |
| Cached 4 KiB positional read (P830), ns/read | **762.246** | 895.755 | 767.108 |
| Direct 4 KiB positional read (P830), µs/read | **15.345** | 16.000 | 15.371 |
| 8,192 UDP datagrams of 4 KiB, 1 CPU (P830), ms | **34.005** | 42.979 | 34.635 |
| 8,192 UDP datagrams of 4 KiB, 2 SMT siblings (P830), ms | **32.431** | 39.940 | 33.166 |
| Embedded text checksum, 125 KiB × 256, loop (P872), ms | **13.428** | 39.234 | 38.883 |
| Embedded text checksum, 125 KiB × 256, whole process (P872), ms | **15.058** | 41.628 | 40.990 |

Lower is better. Where a test ran in multiple series, the table shows
the first series of the named milestone. The array, closure, stack
and string tests include process startup and
exit. The dispatch used 100 µs bodies, a 200 µs pause and a 1,500 µs
spin budget. Dispatch overhead subtracts the duration of one body.
THP stands for transparent huge pages.

The [embedded text test](Benchmarks-Ryzen-5950X#embedded-text) processes
32,768,000 bytes. After the low byte of the accumulator repeats,
Paslang runs four passes together and combines their results in order.
The reverse series took **13.420 ms** for the loop against 39.224 ms in Go
and 38.872 ms in Rust.

The whole-process row includes the Python driver's cost of starting
the program, collecting its output and waiting for exit. In the reverse
series Paslang took **15.030 ms**, Go 41.571 ms and Rust 40.949 ms.

[Full comparison and measurement methods](Benchmarks-Ryzen-5950X)

## Ryzen 7 4800H, December 7–16, 2026

Paslang recorded the lowest median for ready channel receives, sustained socket echoes, small request batches and short owned strings. For long strings the result depends on ownership. Copying 4,096 long strings into 64 reusable buffers fell from 8.787 to 3.303 ms in paslang. Rust took 3.336 ms, a difference of 1% with overlapping middle halves. In a separate test that retained the last 64 of 4,096 owned strings, paslang fell from 26.203 to 5.226 ms, close to Rust at 5.462 ms. When one pointer to an older string also stayed live, the bounded test improved from 26.535 to 5.432 ms. Rust measured 5.328 ms, with overlapping middle halves. On December 11, P782 and Rust again overlapped in the 64-slot ring. When all 4,096 copies stayed live, paslang's peak fell from 61,360 to 58,160 KiB. Go had the lowest elapsed time on that input. [Ownership benchmark and checksums](https://github.com/garacil/paslang/blob/c7dd9edaa36828f087e3ed5618f651d7c41513ce/scripts/bench/readplace/lifetime/README.md)

| Workload (median ms, lower is faster) | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Process startup and one numeric pass (P777) | **0.413** | 1.566 | 1.149 |
| 33,554,432 integer-to-Double conversions and additions (P777) | **24.628** | 26.301 | 25.101 |
| 250,000 selected integers written into record fields (P759) | **8.456** | 22.922 | 11.440 |
| 128,000 socket echoes, 4 processors (P777) | **278.924** | 320.792 | 376.623 |
| 870,000 CRC-32C checksums of 4 KiB, 1 CPU (P805) | **543.172** | 820.664 | 772.169 |
| 1 GiB through two 128 MiB buffers, 2 MiB blocks, streaming (P806) | 172.525 | 176.629 | **170.849** |
| 1 GiB between reused 64 KiB buffers, ordinary copies (P806) | 16.071 | 16.609 | **15.888** |
| 8,192 UDP datagrams of 4,096 bytes and an atomic count, 1 CPU (P830) | 34.507 | 42.424 | **33.278** |
| About 400,000 requests to 16 parked handlers, 4 processors (P765) | **330.6** | 729.7 | 5,565.3 |
| Four page readers, 1 CPU, limit 4 (P787) | **109.780** | 126.782 | 117.126 |
| Four page readers, 1 CPU, limit 1 (P787) | **85.321** | 95.017 | 114.085 |
| Four page readers, 4 CPUs, limit 4 (P787) | **74.522** | 85.311 | 77.298 |
| 64 request lines read into record fields (P779) | **0.439** | 1.496 | 0.782 |
| 4,096 fresh 69-byte strings (P779) | **0.698** | 1.879 | 0.931 |
| 4,096 long strings copied into reusable buffers (P779) | **3.303** | 3.517 | 3.336 |
| 4,096 long strings retained by reference (P779) | **1.351** | 2.085 | 1.628 |
| 4,096 long lines read from a regular file (P779) | 32.861 | 45.893 | **19.346** |
| 4,096 fresh long strings (P779) | 28.090 | 15.400 | **3.773** |
| 4,096 long copies, last 64 held (P780) | **5.226** | 19.136 | 5.462 |
| 4,096 long copies, all held (P780) | 43.991 | 38.558 | **37.206** |
| 4,096 long copies, last 64 and one older character pointer held (P781) | 5.432 | 22.263 | **5.328** |
| 4,096 long copies, all copies and one character pointer held (P781) | 44.309 | 45.893 | **37.780** |
| 4,096 long copies, all held (P782) | 41.789 | **28.642** | 36.740 |
| 4,096 long copies, last 64 and one older character pointer held (P782) | **5.207** | 19.445 | 5.211 |
| 65,536 arrays of 64 integers, pointer held locally (P783) | 9.880 | 10.057 | **3.631** |
| 65,536 arrays of 64 integers, pointer held globally (P783) | 23.714 | 17.562 | **3.621** |
| 4,096 string copies, pointer to local rows, last 64 copies held (P783) | 27.454 | 19.667 | **4.991** |
| 4,096 string copies, pointer to local rows, all copies held (P783) | 43.072 | **25.882** | 38.304 |
| 4,096 string copies, pointer to local rows, last 64 copies held (P785) | 7.410 | 28.399 | **5.650** |
| 4,096 string copies, pointer to local rows, all copies held (P785) | 49.357 | 53.966 | **44.915** |
| 65,536 arrays of 64 integers, fill phase (P786) | 3.085 | 6.452 | **2.830** |
| 65,536 arrays of 64 integers, score phase (P786) | 2.778 | 2.771 | **1.460** |
| 65,536 arrays of 64 integers, pointer held locally (P786) | 6.019 | 9.960 | **3.640** |
| 65,536 arrays of 64 integers, pointer held globally (P786) | 19.846 | 17.659 | **3.662** |
| 4,096 private string copies, all held, host THP policy (P784) | 27.577 | **24.909** | 37.249 |
| 4,096 private string copies, all held, THP disabled (P784) | 42.046 | 46.300 | **38.530** |
| 4,096 private string copies, last 64 held (P784) | **5.096** | 19.684 | 5.380 |
| 512 copies of 65,539 bytes, one worker (P784) | **12.384** | 13.155 | 23.103 |
| 512 copies of 65,539 bytes, four workers (P784) | 14.213 | 32.853 | **10.111** |
| XOR of 0 through 2,000,000,000 (P757, includes timer overhead) | **0.001467** | 482.859 | 68.468 |
| XOR of 0 through 2,000,000,000 with a global counter (P760, includes timer overhead) | **0.001466** | 3777.537 | 70.170 |
| XOR over 20,000 varying intervals (P757) | **0.079584** | 237.731 | 38.101 |
| 100,000 array sums, 205,551,227 integers (P757) | **8.239** | 101.340 | 10.225 |

These December 7–16, 2026 measurements used Linux amd64 on a Ryzen 7 4800H, Go 1.27.4 and Rust 1.100.1. Each row names the paslang milestone measured. Bold marks the lowest median for the stated workload. The socket and handler tests use pasroutines in paslang, goroutines in Go and native threads in the Rust examples.

## Integer reductions

With a counter from a separately compiled unit, paslang reduced the XOR median from 3773.828 ms to 0.001466 ms. The program's own counter took 0.001397 ms. Both use the same endpoint formula and both times are close to the cost of reading the clock. [Global counter programs and 18 rounds](https://github.com/garacil/paslang/blob/56350ea7b186bce782ad0ebfe0b8b5d3d1fb9a20/scripts/bench/tally/README.md)

Paslang calculated each XOR from the endpoints of the interval. Rust processed 16 counters per iteration and Go processed one. The single interval took 1.467 microseconds in paslang, close to the timer overhead. The batch of 20,000 varying intervals covers 983,102,371 terms and gives a more useful comparison.

| Timed work | Lowest median | How the 20 rounds split |
| --- | ---: | --- |
| XOR batch, ordinary loops | paslang 0.079584 ms | Paslang was fastest in all 20 rounds. |
| XOR batch, manual Rust formula vs automatic paslang optimization | Rust 0.034851 ms | The manual formula took less time in 16 rounds and paslang in four. |
| Sums of changing arrays | paslang 8.239 ms | Paslang was fastest in 13 rounds and Rust in seven. |

For the array sums, paslang's median fell from 54.086 ms to 8.239 ms. Both paslang and Rust used four AVX2 accumulators. The middle 50% of the samples spanned 7.673–8.352 ms for paslang and 7.358–10.712 ms for Rust. These results support comparable performance on this input.

Each executable ran on logical CPU 2 after one warm-up. The runner rotated execution order and checked every answer. Timings apply to Linux amd64. Arm64 correctness was checked under QEMU.

[All 260 timings in nanoseconds (CSV)](https://github.com/garacil/paslang/blob/8db8ae263b16f71c2d04251cf61398965bbaf560/scripts/bench/reductions/samples.csv) · [Source loops and quartile calculation](https://github.com/garacil/paslang/blob/8db8ae263b16f71c2d04251cf61398965bbaf560/scripts/bench/reductions/README.md#check-the-published-numbers) · [Reproduce the benchmark](https://github.com/garacil/paslang/blob/8db8ae263b16f71c2d04251cf61398965bbaf560/scripts/bench/reductions/README.md#reproduce) · [Compiler rules](Control-Flow)

## Dense string copies on Linux

Keeping all 4,096 string copies took 27.577 ms in paslang, down from 41.198 ms, against Go 24.909 and Rust 37.249. Median minor faults fell from 14,736 to 3,253.5 and peak RSS rose from 58,160 to 59,248 KiB. With transparent huge pages disabled for the child, paslang took 42.046 ms against 42.379 before. For 512 copies of 65,539 bytes, one worker took 12.384 ms against 24.733 before. Four workers took 14.213 ms against 14.440 before, with overlapping middle halves. [Programs and Linux page policy](https://github.com/garacil/paslang/blob/e5ac5fd4edf93ae8f296c306583c69f279c31915/scripts/bench/readplace/lifetime/README.md#p784-dense-string-copies-on-linux)

## Filling an integer array

Filling 65,536 arrays of 64 integers took 3.085 ms in paslang, against 6.509 before, 2.830 in Rust and 6.452 in Go. The original process, which also reads each array to compute the seed for the next local call, took 6.019 ms, against 9.858 before, 3.640 in Rust and 9.960 in Go. [Sources and measurements](https://github.com/garacil/paslang/blob/518a82e1767130a3a0bc12701368b963224a4d18/scripts/bench/aggregateidentity/README.md#p786-integer-array-fill)

## String buffers when the array address is observed

With only an identity check on the published array, the 64-slot ring of 4,096 string copies took 7.410 ms in paslang, against 33.493 before, 5.650 in Rust and 28.399 in Go. Paslang charged 1,744,096 bytes in the measured loops, down from 54,989,000. Keeping all 4,096 strings took 49.357 ms, against 47.850 before, 44.915 in Rust and 53.966 in Go. [Sources and measurements](https://github.com/garacil/paslang/blob/016b0827c35661b7afc926784f9948d3b3607610/scripts/bench/aggregateidentity/README.md)

## References to local arrays across stack growth

Typed references held in records now keep the identity of a live local array, record or selected member across stack growth and collection. A borrowed array stays in the frame, including across unit boundaries. In 24 native amd64 samples, checking a local pointer across 65,536 activations with 64 integers took 9.880 ms, against 9.869 before, 10.057 in Go and 3.631 in Rust. Publishing the pointer took 23.714 ms, against 15.606 before the correction, 17.562 in Go and 3.621 in Rust. Paslang and Go charged 512 bytes per publication. Rust kept the array in a fixed stack frame. The 4,096-copy string ring with its array address published took 27.454 ms, against 27.223 before, 19.667 in Go and 4.991 in Rust. The decimal and JSON control reproduced the previous release's complete loaded executable and 27,024,256 charged bytes. [Programs and measurement conditions](https://github.com/garacil/paslang/blob/8144101fab4b0389c8d547d4316643edaf770bb7/scripts/bench/aggregateidentity/README.md)

## Retaining strings near a page boundary

P782 packs independent fresh string copies near 4 KiB boundaries into slots sized for the payload and its ownership byte. A size class starts with space for one copy and grows with demand. The 4,096-copy input retained 54,637,568 useful bytes. Occupied slots fell from 60,936,192 to 54,968,320 bytes. On a Ryzen 7 4800H, median process time across 24 runs fell from 43.660 to 41.789 ms, peak RSS from 61,360 to 58,160 KiB, and minor faults from 15,546 to 14,736. Go took 28.642 ms and Rust 36.740 ms. The 64-slot ring with one older character pointer took 5.207 ms against Rust's 5.211 ms, with overlapping middle halves. A separate process-level experiment traced much of Go's all-live advantage to the timing of Linux huge-page advice. [Programs and measurement conditions](https://github.com/garacil/paslang/blob/c7dd9edaa36828f087e3ed5618f651d7c41513ce/scripts/bench/readplace/lifetime/README.md)

## Replacing owned strings

For 128 replacements of an 8,191-byte local string, paslang's loop time fell from 527.265 to 10.057 µs. Go and Rust each measured 10.127 µs. The optimized interquartile ranges overlapped. Both tested paslang targets charged zero bytes during this loop.

In P780, with 4,096 long copies in the public 64-slot ring, paslang's peak resident memory fell from 16,462 to 3,504 KiB. When one interior pointer outlived all replacements in the three-mode control, paslang preserved the old byte and took 26.579 ms, Go took 19.483 ms and Rust took 5.396 ms. [Retention policies, checksums and reproduction](https://github.com/garacil/paslang/blob/6af424c0d757f4c51ac89b0cb8bc09ba555697d6/scripts/bench/readplace/lifetime/README.md)

## Keeping one pointer across string replacements

P781 lets other rows reuse their buffers when one character pointer outlives all 4,096 replacements. With the last 64 strings held, peak resident memory fell from 16,576 to 3,504 KiB and median minor page faults fell from 4,967 to 928. In a separate run, collections fell from 13 to zero. Paslang's middle half of elapsed times was 5.173–5.844 ms and Rust's was 4.903–6.107 ms.

With all 4,096 copies live, the strings contained 54,637,568 bytes of payload in 60,936,192 bytes of paslang heap slots. Median times were 44.309 ms for paslang, 45.893 ms for Go and 37.780 ms for Rust. [Programs, checksums and allocation controls](https://github.com/garacil/paslang/blob/8c7df372762149263c26c2d7d29a59c7801e3ad7/scripts/bench/readplace/lifetime/README.md)

## Strings and line input

On December 10, all three x86-64-v3 executables ran on one logical CPU. The driver checked every process’s output against the same reference checksum. Short strings are 69 bytes. Long strings cycle through eight lengths from 17 to 65,539 bytes. Each batch fills and then scores 64 slots. Fresh copies allocate an independent string, reuse copies every byte into an owned buffer, and alias retains the immutable template.

| Strings (30 runs, median ms) | Previous paslang | P779 | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Short, 256, fresh | 0.452 | **0.458** | 1.568 | 0.828 |
| Short, 256, reuse | 0.438 | **0.445** | 1.616 | 0.79 |
| Short, 256, alias | 0.441 | **0.449** | 1.62 | 0.792 |
| Short, 4,096, fresh | 0.664 | **0.698** | 1.879 | 0.931 |
| Short, 4,096, reuse | 0.496 | **0.479** | 1.63 | 0.8 |
| Short, 4,096, alias | 0.457 | **0.468** | 1.652 | 0.828 |
| Long, 256, fresh | 7.005 | 4.498 | 3.702 | **2.48** |
| Long, 256, reuse | 2.36 | **2.092** | 2.633 | 2.264 |
| Long, 256, alias | 1.337 | **1.436** | 2.174 | 1.632 |
| Long, 4,096, fresh | 35.994 | 28.09 | 15.4 | **3.773** |
| Long, 4,096, reuse | 8.787 | **3.303** | 3.517 | 3.336 |
| Long, 4,096, alias | 1.387 | **1.351** | 2.085 | 1.628 |

For 4,096 fresh long strings, P779 reduced median peak RSS from 19,548 to 15,976 KiB. Go used 10,302 KiB and Rust 4,664 KiB. Paslang copied the same 54,637,568 payload bytes and reduced allocator clearing from 43,753,144 to 4,469,833 bytes. In a separate test that reread all surviving strings, Rust took 5.328 ms when 64 copies stayed live and 37.375 ms when all 4,096 stayed live. Paslang took 26.792 and 43.297 ms respectively. [Copy programs, commands and measurements](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/readplace/copies/README.md)

Bold compares P779, Go and Rust. The previous paslang column shows the cost before P779.

The reader consumes identical newline-delimited inputs. Each executable ran 50 times on the first six rows and 25 times on each 4,096-line replay. Timings include receiver startup and exit. The pipe producer ran on a separate CPU. The sustained input contains 54,641,664 bytes.

| Reader (median ms) | Previous paslang | P779 | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 64 requests, fields | 0.435 | **0.439** | 1.496 | 0.782 |
| 32,768 requests, fields | 4.438 | 4.379 | 5.049 | **3.805** |
| 32,768 requests, closures | 6.276 | 6.393 | 5.738 | **4.826** |
| 256 long lines, fields | 3.951 | 3.906 | 6.527 | **2.852** |
| One oversized line and 63 short lines, fields | 2.203 | 2.154 | 3.225 | **1.853** |
| 32,768 requests over a pipe, fields | 4.529 | 4.572 | 6.016 | **3.812** |
| 4,096 long lines, regular file | 38.998 | 32.861 | 45.893 | **19.346** |
| 4,096 long lines, pipe | 39.622 | 34.072 | 45.908 | **19.018** |

Paslang led both peers on the 64-request batch and beat Go on the sustained field reads. Rust led the longer replays. The 32,768-request pipe and regular-file results overlap the previous SDK’s distributions. Capturing each request in a closure costs more in paslang than either reference at that size. [Inputs, commands and reader results](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/readplace/README.md)

## Streaming copies and reuse

In the [buffer copy test](https://github.com/garacil/paslang/blob/main/scripts/bench/streamcopy/README.md), `MoveNT` copied 1 GiB through two 128 MiB buffers in 172.525 ms, down from 271.091 ms with `Move`. Rust used explicit AVX streaming stores and Go used `copy`. When each buffer held just 64 KiB and the program reused it immediately, ordinary `Move` took 16.071 ms against 87.950 ms for `MoveNT`. The two rows show the appropriate copy for each access pattern.

## CRC-32C on a streaming buffer

On 16 December 2026, each program read 870,000 blocks of 4096 bytes
from a 128 MiB array on one logical processor of an AMD Ryzen 7 4800H.
The table gives medians over 12 timed rounds. All three programs
produced the same sum of checksums.

The [pointer overload](Strings-and-Hashing#hashing-a-byte-range) took
543.172 ms. The previous compiler took 589.395 ms with a reusable
string and 1571.707 ms with a fresh string for each block. Direct
hashing took 7.8% and 65.4% less time respectively. Rust used three
SSE4.2 chains and Go used the Castagnoli table in its standard library.
These figures cover the checksum loop alone.

[Programs, commands and quartiles](https://github.com/garacil/paslang/tree/44f10e6360bf424a509fdb0053fe5f82bcc2b3cb/scripts/bench/hashrange)

## UDP loopback with an atomic receive count

Each process sent 8,192 datagrams of 4,096 bytes between two local sockets on one logical CPU. Each receive reused a buffer and incremented a 32-bit atomic counter. The driver verified the checksum and count, rotated all six language orders and timed 30 runs per language after six warmups. The times include startup, socket setup and exit. They exclude parsing and TLS.

| Implementation | Median ms | 25th–75th percentile ms |
| --- | ---: | ---: |
| paslang (P830) | 34.507 | 34.412–34.754 |
| Go | 42.424 | 41.901–42.885 |
| Rust | **33.278** | 33.119–33.483 |

Preparing the destination once and avoiding an unnecessary clock read reduced paslang's median from 50.498 to 41.352 ms. The scheduler now observes the same system call twice before asking the only active routine to wake the monitor on return. That change brought the median down another 16.6% to 34.507 ms. Paslang took 18.7% less time than Go and 3.7% more than Rust.

A separate comparison of the two paslang builds found that voluntary context switches fell from 771 to 14 per process at the median. With a second routine parked on a channel both builds recorded 62. [Programs, commands and measurement method](https://github.com/garacil/paslang/tree/fbed1a061b9af03328e0d2e1f0b7d5ac17dca0dc/scripts/bench/udpqueue)

## Startup, arithmetic, channels and sockets

December 9, P777. One pass exposes process-entry overhead. A full sweep does 8,192 passes over 4,096 signed integers with an ordered binary64 sum. The two reply times are measured inside the process. Echo-service times include process entry and exit. The sample counts per executable were 120 for one pass, 48 for the full sweep, 80 per processor count for replies and eight per processor count for the service.

| Workload and unit | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| One-pass computation, process ms | **0.413** | 1.566 | 1.149 |
| Full computation, process ms | **24.628** | 26.301 | 25.101 |
| First reply, 1 processor, µs | **104.971** | 121.314 | 222.689 |
| Second reply, 1 processor, µs | **16.692** | 27.517 | 79.933 |
| First reply, 4 processors, µs | 136.993 | **122.502** | 172.787 |
| Second reply, 4 processors, µs | **35.550** | 50.704 | 87.826 |
| 128,000 echoes, 1 processor, ms | **874.201** | 944.544 | 1251.306 |
| 128,000 echoes, 4 processors, ms | **278.924** | 320.792 | 376.623 |

Lazy poller initialization reduced one-pass process time from 0.485 to 0.413 ms. The first socket reply now includes initialization. Go recorded the lowest first-reply median at four processors, with overlapping middle halves. Rust uses two native threads per exchange in the first-reply example. [Socket and process benchmarks](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/firstpoll/README.md) · [Ordered sum and startup controls](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/inttodouble/README.md)

| Ready buffered channels (median ms) | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 1,000,000 selected integers converted to Double (P773) | **34.648** | 82.470 | 42.189 |
| 250,000 selected integers written into record fields (P759) | **8.456** | 22.922 | 11.440 |

Exactly one of two capacity-one channels is ready at each selection. Rust uses crossbeam-channel 0.5.15. The first row uses 24 runs on December 8, the field row 60 runs on December 10. [Numeric receive and conversion](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/inttodouble/README.md) · [Record-field destination](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/readplace/README.md#receiving-into-the-selected-record-field)

## Scheduler, collector and memory

With four readers sharing one CPU and a scheduler limit of four, paslang cut the median time from 167.308 to 109.780 ms. A limit of one was faster still at 85.321 ms. The limit applies to paslang and Go. Rust used four native threads throughout. This test times an application queue with a barrier in each round. [Page queue benchmark and samples](https://github.com/garacil/paslang/blob/8b8dc21168f5ac7abcfe24c379d94c0676655853/scripts/bench/gc/README.md#four-readers-on-one-cpu-p787)

P765 timed about 400,000 sequential requests to 16 handlers parked 30,000 frames deep. Each request wakes one handler. Seven rounds per configuration ran on December 7. Rust parks native threads in this example.

| Parked handlers (median ms) | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 4 processors | **330.6** | 729.7 | 5,565.3 |
| 16 processors | **371.4** | 790.1 | 6,599.9 |

Paslang finished the 16-processor run first. Its longest batch took 10.1 ms, compared with 7.0 ms in Go and 7.6 ms in Rust. Total elapsed time and tail latency favor different implementations. [Parked handlers and collector pauses](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/gc/README.md#handlers-that-sleep-where-they-ran-p765)

| Runtime workload and metric (lower is better) | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Spawn calls with captured arguments, 4 cores (P747, ms) | **7.90** | 12.70 | 162.35 |
| Sparse survivors, peak increase in anonymous memory (P709, KiB) | **2,224** | 2,860 | 2,656 |
| 2,097,152 object replacements (P726, ms) | 29.56 | 51.31 | **21.18** |
| Fill and drop a 48 MiB cache on 4 processors (P767, ms) | 1,210 | 1,088 | **638** |
| Same cache, peak RSS (MiB) | 223 | 103 | **50** |
| Create 8 million closures in 64 slots (P746, ms) | 672.93 | 183.28 | **91.75** |

The spawn test creates one scoped OS thread per Rust call. The sparse-memory test retains one in 64 records after each wave and samples anonymous memory above each process’s starting footprint. The cache row measures whole-process peak RSS. Rust uses ownership and drop for these workloads. [GC, spawn and memory workloads](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/gc/README.md)

## Compiler, data structures, checksums and servers

These comparisons come from different campaigns. Each number below is paslang elapsed time divided by the named reference time, except where the row gives milliseconds or connections per second. A time ratio of 0.70 means paslang used 30% less time. An em dash means this row has no matching published measurement.

| Workload and profile | Against Go | Against Rust | Finding |
| --- | --- | --- | --- |
| Empty counted loop, P753, Dec 5 (ms) | 0.002 vs 474.108 (Go v3) | 0.002 vs 470.764 (inclusive range) | Paslang eliminates the loop. Its measured interval is essentially the clock reads. |
| 32 MiB pointer walk, P231, plain native / base | 0.8550 / 0.7168 | 0.5810 / 0.5807 (musl) | Both CPU profiles favor paslang. Pointer checking cost 5.18× / 5.38× its own plain time. |
| 100 million xoshiro256 outputs, P230, native | 0.9374 | 0.9742 (GNU), 0.9862 (musl) | Paslang led on time. Musl Rust used 380 KiB peak RSS against 396 KiB for paslang. |
| 20 million integer appends, P254, native / base | 0.712877 / 0.681668 | Rust time target open | Paslang used about 43% less peak memory than Go. |
| SHA-1 (base), Adler-32 (native / base), P548 | 0.753 / 0.716 / 0.718 | — | These three rows passed the strict Go gates. Seven other hash rows missed a budget. |
| String-key map, native, November 13 | 0.787 | 0.725 (GNU), 0.657 (musl) | Paslang passed both time and memory gates across all five recorded profiles. |
| Fused multiply-add, historical development build, native / base | 0.988 / 0.915 | 2.668 (GNU native), 2.693 / 1.379 (musl) | Both Go profiles passed. Rust led in every measured profile. |
| Build strings from decimal integers, P229, native / base | 0.675 / 0.701 | — | 40 alternating rounds on Ryzen 7 4800H. |
| Parse JSON corpus, P203, native / base | 0.560 / 0.613 (Go v2) | — | Seven alternating rounds. P211 also recorded per-operation results across seven corpus files. |
| Typed JSON encode / decode, native | 0.79 / 0.77 (Go v2) | — | Decoded records peaked at 55 MB versus 40 MB for Go in P280. |
| Case conversion and comparison, P223, native / base | Uppercase 0.040 / 0.048, lowercase 0.032 / 0.039, case-insensitive equality 0.058 / 0.114 | — | Same inputs, 40 alternating rounds. |
| File I/O, P223, native / base | Small writes 0.935 / 0.939, small reads 0.941 / 0.942 | — | Small-block I/O on the recorded host. |
| Concurrency and synchronization, P223, native / base | Pipeline 0.574 / 0.710, fan-in 0.436 / 0.426, mutex 0.666 / 0.618, condition 0.497 / 0.472 | — | Each operation was timed separately. |
| Exceptions, P223, native / base | 0.069 / 0.071 | — | Repeated raise and recovery. |
| HTTP/1.1 request parsing, P479, native / base | 0.69 / 0.66 | — | 200,000 requests, nine alternating rounds. |
| HTTP/2 client, P617, concurrent streams, native / base | 0.26 / 0.27 | — | Scripted socket pair, three rounds while a release build ran. |
| HTTP/1.1 / terminal server, 10,000 in-process clients | 0.57 / 0.55 | — | September 2026, Ryzen 9 5950X. |
| TLS 1.3, native, loopback connection rate | 1,689 vs 1,817 connections/s | — | Go led on connection rate and on transfer rate (643 vs 282 MiB/s). |

The historical server tests used in-process clients. TLS measures a separate service with a verified client. For stack scanning, a full collection with wide frames took 3.27 ms in paslang and 6.15 ms in Go with one processor. With 16 processors Go took 1.33 ms and paslang 3.06 ms. Rust has no tracing stack-scan phase. [Compiler, pointer, rotation, hash and TLS studies](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/README.md) · [Recorded string, JSON and HTTP comparisons](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/run.py) · [Deep stack measurements](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/gc/README.md#the-walk-of-a-deep-stack-p734) · [Historical server grid](Benchmarks#the-servers)

## Coverage by program

The current harness defines 47 Go programs (224 sections) and Rust twins for 12 programs (29 sections). The inventory lists every program. The three right-hand columns show strict passes / recorded comparisons in the **November 13 frozen campaign**. That campaign recorded 50 passes in 140 runtime comparisons. Its gates include time, upper quartile and memory. A separate 3,000-function compile-and-link probe missed its timing target in all five profiles. A dash means the archive contains no comparison for that program and reference. The dated studies above give later results for individual workloads.

| Harness program | Workload | Go sections | Rust sections | Go passes / runs¹ | Rust GNU¹ | Rust musl¹ |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [b1loop](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b1loop.paslang) | Arithmetic loop | 1 | 1 | 0/2 | 0/1 | 0/2 |
| [b2str](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b2str.paslang) | String construction | 1 | 1 | 2/2 | 0/1 | 0/2 |
| [b3spawn](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b3spawn.paslang) | Spawn and join | 1 | 0 | — | — | — |
| [b4chan](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b4chan.paslang) | Channel round trips | 1 | 0 | — | — | — |
| [b5map](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b5map.paslang) | Integer maps | 1 | 1 | 0/2 | 0/1 | 0/2 |
| [b6smap](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b6smap.paslang) | String maps | 1 | 1 | 2/2 | 1/1 | 2/2 |
| [b7narrow](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b7narrow.paslang) | Narrow integers | 1 | 1 | 1/2 | 0/1 | 0/2 |
| [b8ptr](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b8ptr.paslang) | Pointer walks | 1 | 1 | 0/2 | 1/1 | 2/2 |
| [b9hash](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b9hash.paslang) | SHA-256 and CRC-32C | 1 | 0 | — | — | — |
| [b10rot](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b10rot.paslang) | Rotations and PRNG | 1 | 1 | 2/2 | 1/1 | 2/2 |
| [b11tree](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b11tree.paslang) | Ordered tree | 1 | 0 | — | — | — |
| [b12num](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b12num.paslang) | Numeric text conversion | 5 | 0 | — | — | — |
| [b13strw](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b13strw.paslang) | String operations | 8 | 0 | — | — | — |
| [b14sort](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b14sort.paslang) | Sorting | 3 | 3 | 4/6 | 1/3 | 2/6 |
| [b15io](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b15io.paslang) | File I/O | 2 | 0 | — | — | — |
| [b16net](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b16net.paslang) | Sockets | 2 | 0 | — | — | — |
| [b17conc](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b17conc.paslang) | Concurrent pipelines | 4 | 0 | — | — | — |
| [b18sync](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b18sync.paslang) | Synchronization | 6 | 0 | — | — | — |
| [b19heap](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b19heap.paslang) | Binary heaps | 2 | 0 | — | — | — |
| [b20hash](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b20hash.paslang) | Hashes and checksums | 10 | 0 | — | — | — |
| [b21text](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b21text.paslang) | Hex and Unicode text | 2 | 0 | — | — | — |
| [b22rand](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b22rand.paslang) | Random numbers | 5 | 0 | — | — | — |
| [b23date](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b23date.paslang) | Dates | 3 | 0 | — | — | — |
| [b24math](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b24math.paslang) | Math functions | 11 | 11 | 4/22 | 3/11 | 4/22 |
| [b25exec](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b25exec.paslang) | Processes | 2 | 0 | — | — | — |
| [b26slice](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b26slice.paslang) | Slice append | 2 | 2 | 4/4 | 1/2 | 2/4 |
| [b27call](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b27call.paslang) | Indirect calls | 3 | 0 | — | — | — |
| [b28stack](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b28stack.paslang) | Stack growth | 2 | 0 | — | — | — |
| [b29exc](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b29exc.paslang) | Exceptions | 1 | 0 | — | — | — |
| [b30gc](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b30gc.paslang) | Garbage collection | 1 | 0 | — | — | — |
| [b31map](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b31map.paslang) | Map operations | 5 | 5 | 0/10 | 3/5 | 6/10 |
| [b32fs](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b32fs.paslang) | Filesystem | 2 | 0 | — | — | — |
| [b33utf8](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b33utf8.paslang) | UTF-8 validation | 2 | 0 | — | — | — |
| [b34json](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b34json.paslang) | JSON documents | 7 | 0 | — | — | — |
| [b35bind](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b35bind.paslang) | Typed JSON encoding | 4 | 0 | — | — | — |
| [b36unbind](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b36unbind.paslang) | Typed JSON decoding | 2 | 0 | — | — | — |
| [b37json](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b37json.paslang) | JSON corpus | 98 | 0 | — | — | — |
| [b38xml](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b38xml.paslang) | XML | 1 | 0 | — | — | — |
| [b39flate](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b39flate.paslang) | DEFLATE and gzip | 3 | 0 | — | — | — |
| [b40mail](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b40mail.paslang) | Mail | 4 | 0 | — | — | — |
| [b41base64](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b41base64.paslang) | Base64 | 1 | 0 | — | — | — |
| [b42http](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b42http.paslang) | HTTP/1.1 request parsing | 1 | 0 | — | — | — |
| [b43real](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b43real.paslang) | Real arithmetic | 1 | 0 | — | — | — |
| [b44fma](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b44fma.paslang) | Fused multiply-add | 1 | 1 | — | — | — |
| [b45nist](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b45nist.paslang) | NIST curves | 2 | 0 | — | — | — |
| [b46http2](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b46http2.paslang) | HTTP/2 client | 3 | 0 | — | — | — |
| [b47streams](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/b47streams.paslang) | HTTP/1.1 and line streams | 2 | 0 | — | — | — |

¹ Each denominator counts section/profile comparisons. Each comparison used 40 alternating pairs for timing and five separate peak-memory samples per executable. The archive identifies each section, CPU profile, exact ratio and verdict. [Frozen result grids and raw records](Benchmark-Results-P525-405) · [Current Go programs](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/run.py) · [Rust twins](https://github.com/garacil/paslang/blob/9a9c3b2b1952975ccc3908838e5c66a6f6325149/scripts/bench/run_refs.py)
