# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/69c11293b6099a546518cc5de6c57c1633f961b2) · [Previous revision](https://github.com/garacil/paslang/commit/9369811691f595cda25b8e2af029d3e10a0c0fc1) · [Source and commands](https://github.com/garacil/paslang/tree/69c11293b6099a546518cc5de6c57c1633f961b2/scripts/bench/gc#concurrent-allocation-bursts) · [Download all 400 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p886-bursts.csv)

On 25 December 2026 we ran two pairs of 20-round series on an AMD Ryzen 9
5950X, Linux 7.3.8-arch1-1, pinned to logical CPUs 11–14 on four separate
cores. We used the native CPU and tuning options in both Paslang
builds, GCC 16.2.1 with `-O3 -march=native -pthread`, Rust 1.100.1
with `-O -C target-cpu=native` and Go 1.27.5 with `GOAMD64=v3`.
Paslang and Go used four processors each. The order balances launch
positions and adjacent programs. In each pair B reverses the order of A.
The second pair checks the variation in p99. All five executables
were byte-identical across the two runs. The CSV adds a run number
to the two output files, preserving the original series and order.

## Medians across 80 launches per executable

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 18.58 | 225.73 | **56.87** | **76.26** |
| Previous Paslang | **17.66** | **237.46** | 247.57 | 307.60 |
| C (GCC) | 32.86 | 127.64 | — | — |
| Go | 34.15 | 122.83 | 80.45 | 123.20 |
| Rust | 38.01 | 110.33 | — | — |

Paslang finished ahead of C, Go and Rust in all four series. Compared
with the preceding Paslang revision, median elapsed time rose 5.20%
and the median GC p99 fell 75.21%. Go had the lower p99 in the first of four series.

Each process launched four tasks per wave for 128 waves. Each task
allocated eight batches of 1,024 separate 32-byte records and read
each batch in reverse order before starting the next. All 400 processes returned the expected
sum of 35,187,610,091,520. The elapsed time includes process and task
startup, allocation, reading, release and shutdown. Throughput divides
4,194,304 records by median elapsed time. C and Rust create OS threads
with pthreads and std::thread, Go uses goroutines and Paslang uses
pasroutines. This measures the whole workload, including the different
costs of launching tasks.

For each completed GC cycle we sum the global stops. Both runtimes
use the same percentile index, the integer part of the number of cycles
times the percentile divided by 100. We then take the median across
processes. Fewer than 100 cycles completed in each process, so each p99
is that process’s maximum. C uses malloc/free and Rust uses Box. Neither
has a tracing collector in this test.

## Series 1A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 18.77 | 223.42 | **58.24** | 91.63 |
| Previous Paslang | **18.05** | **232.35** | 248.07 | 319.36 |
| C (GCC) | 32.65 | 128.45 | — | — |
| Go | 34.30 | 122.28 | 78.47 | **88.18** |
| Rust | 37.94 | 110.55 | — | — |

## Series 1B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 18.47 | 227.06 | **55.32** | **85.39** |
| Previous Paslang | **17.61** | **238.15** | 258.75 | 305.22 |
| C (GCC) | 32.56 | 128.80 | — | — |
| Go | 33.92 | 123.64 | 82.66 | 136.62 |
| Rust | 37.83 | 110.88 | — | — |

## Series 2A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 18.50 | 226.73 | **56.74** | **68.23** |
| Previous Paslang | **17.30** | **242.48** | 219.55 | 282.37 |
| C (GCC) | 33.25 | 126.14 | — | — |
| Go | 34.26 | 122.41 | 76.25 | 124.76 |
| Rust | 38.65 | 108.51 | — | — |

## Series 2B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 18.60 | 225.55 | **57.22** | **74.93** |
| Previous Paslang | **17.82** | **235.40** | 250.12 | 315.02 |
| C (GCC) | 32.86 | 127.64 | — | — |
| Go | 34.19 | 122.66 | 75.05 | 172.97 |
| Rust | 37.84 | 110.84 | — | — |

## What changed

The collector withdraws the stop request before releasing any worker.
A running worker checks the request before reading the generation it
will wait on. This keeps a worker from acknowledging the same stop twice.
Workers can now join a stop when they refill their allocation caches.
The collector allows time for the program to make progress between long
stops and skips groups of slots whose mark bits are already all set.

[Collector protocol](https://github.com/garacil/paslang/blob/69c11293b6099a546518cc5de6c57c1633f961b2/docs/GC.md) · [Controlled regression](https://github.com/garacil/paslang/blob/69c11293b6099a546518cc5de6c57c1633f961b2/scripts/inject_gc_stop.py) · [Separate tree and turnover workloads](Collector-pauses)
