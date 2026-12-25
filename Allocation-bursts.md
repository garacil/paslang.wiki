# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/8703ac92371a8c9eb6f8c9f2b778cf4865a4795d) · [Previous revision](https://github.com/garacil/paslang/commit/69c11293b6099a546518cc5de6c57c1633f961b2) · [Control before the collector fix](https://github.com/garacil/paslang/commit/9369811691f595cda25b8e2af029d3e10a0c0fc1) · [Reproduction commands](https://github.com/garacil/paslang/tree/8703ac92371a8c9eb6f8c9f2b778cf4865a4795d/scripts/bench/gc#concurrent-allocation-bursts) · [All 800 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p887-bursts.csv)

## Elapsed time and pauses

On 25 December 2026 Paslang took 15.11 ms to allocate and read
4,194,304 records across 128 waves of four tasks. The previous revision
took 17.35 ms in the same comparison. Each row summarizes 80 processes.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.11** | **277.64** | 56.19 | 66.55 |
| Previous Paslang | 17.35 | 241.68 | **56.10** | **64.94** |
| C (GCC) | 32.38 | 129.52 | — | — |
| Go | 34.64 | 121.07 | 68.87 | 92.53 |
| Rust | 37.53 | 111.76 | — | — |

Paslang finished first in each of four series. Both pause percentiles were
lower than Go's in all four. Elapsed time fell 12.95% from the previous
Paslang revision. The median p95 rose by 0.10 µs and p99 by 1.61 µs.

## Control before the collector fix

We repeated all four series with the older control in place of the previous
revision. The same candidate finished first and had lower pause percentiles
than Go in every series. Relative to the older control, elapsed time fell
11.64% and p99 fell 77.97%. The two comparisons are reported separately.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.31** | **273.95** | **55.97** | **67.13** |
| Before the stop fix | 17.33 | 242.07 | 233.89 | 304.74 |
| C (GCC) | 32.45 | 129.25 | — | — |
| Go | 34.40 | 121.92 | 71.55 | 86.89 |
| Rust | 37.46 | 111.97 | — | — |

## Variation across launches

Paslang took less elapsed time than all three other languages in each
of the 160 rounds across both groups. Its p99 was lower than Go's in
61 of 80 main rounds and 56 of 80 control rounds. One of the 160
Paslang processes recorded more than 1 ms of pauses in a single cycle.

Elapsed MAD is the median absolute deviation from the median elapsed
time. Peak is the largest pause sum for a single cycle anywhere in the
80 processes. The 1.97 ms peak occurred in round 2 of the first series.
The timings alone cannot tell us why it occurred.

| Group | Program | Elapsed MAD (ms) | Peak (µs) |
| --- | --- | ---: | ---: |
| main | Paslang | 0.486 | 1973.68 |
| main | Previous Paslang | 0.795 | 184.39 |
| main | C (GCC) | 0.272 | — |
| main | Go | 1.082 | 230.48 |
| main | Rust | 0.354 | — |
| prior | Paslang | 0.664 | 276.48 |
| prior | Before the stop fix | 0.714 | 1438.78 |
| prior | C (GCC) | 0.269 | — |
| prior | Go | 1.068 | 517.58 |
| prior | Rust | 0.348 | — |

## How to read the series

All measurements used the AMD Ryzen 9 5950X on Linux 7.3.8-arch1-1.
CPUs 11–14 are on four separate physical cores. We used native CPU and
tuning options in Paslang, GCC 16.2.1 with `-O3 -march=native -pthread`,
Rust 1.100.1 with `-O -C target-cpu=native` and Go 1.27.5 with
`GOAMD64=v3`. Both runtimes used four processors. We ran the unchanged
benchmark four times, alternating the main comparison and the control.
Each run has two series of 20 rounds. Series B reverses A, balancing
positions and neighbouring programs. Executables shared between runs
were identical byte for byte.

In the CSV, `group` selects `main` or `prior` and `run` selects 1 or 2
within that group. The `previous` executable is the preceding revision
in `main` and the revision before the stop fix in `prior`. Times are in
nanoseconds. Each of the 800 launches returned 35,187,610,091,520.

Each task allocates eight batches of 1,024 separate 32-byte records and
reads all four fields in reverse record order. The elapsed time includes
startup, task creation, allocation, reading, release and shutdown. C and
Rust use OS threads, Go uses goroutines and Paslang uses pasroutines.
Throughput divides 4,194,304 records by median elapsed time.

Go and Paslang sum the global stops of each completed collection. They
sort those sums and use the zero-based index equal to the integer part of
the cycle count times the percentile divided by 100. Each p99 was the
process maximum because every process completed fewer than 100 cycles.
The tables show medians across processes. C uses malloc/free and Rust
uses Box. Neither has a tracing collector in this test.

## Main comparison 1A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.24** | **275.15** | 58.28 | 72.89 |
| Previous Paslang | 17.27 | 242.90 | **55.98** | **65.13** |
| C (GCC) | 32.48 | 129.14 | — | — |
| Go | 34.59 | 121.25 | 71.55 | 82.30 |
| Rust | 37.57 | 111.63 | — | — |

## Main comparison 1B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **14.72** | **284.92** | **53.86** | **64.41** |
| Previous Paslang | 17.28 | 242.67 | 57.48 | 64.57 |
| C (GCC) | 32.38 | 129.52 | — | — |
| Go | 35.18 | 119.22 | 67.90 | 118.48 |
| Rust | 37.78 | 111.02 | — | — |

## Main comparison 2A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.32** | **273.85** | **55.88** | 66.41 |
| Previous Paslang | 17.35 | 241.78 | 56.17 | **65.38** |
| C (GCC) | 32.41 | 129.42 | — | — |
| Go | 34.59 | 121.27 | 69.14 | 137.42 |
| Rust | 37.48 | 111.90 | — | — |

## Main comparison 2B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.14** | **277.10** | 59.19 | 64.67 |
| Previous Paslang | 17.46 | 240.25 | **55.02** | **64.59** |
| C (GCC) | 32.30 | 129.85 | — | — |
| Go | 34.61 | 121.20 | 64.52 | 92.04 |
| Rust | 37.35 | 112.30 | — | — |

## Control 1A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.64** | **268.12** | **56.19** | **63.29** |
| Before the stop fix | 17.28 | 242.80 | 229.15 | 304.48 |
| C (GCC) | 32.44 | 129.30 | — | — |
| Go | 33.65 | 124.65 | 72.33 | 106.53 |
| Rust | 37.63 | 111.47 | — | — |

## Control 1B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.35** | **273.21** | **58.45** | **66.50** |
| Before the stop fix | 17.18 | 244.16 | 238.77 | 323.96 |
| C (GCC) | 32.50 | 129.04 | — | — |
| Go | 34.19 | 122.69 | 69.25 | 83.04 |
| Rust | 37.64 | 111.43 | — | — |

## Control 2A

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.09** | **277.91** | **57.15** | **78.70** |
| Before the stop fix | 17.49 | 239.86 | 235.12 | 305.29 |
| C (GCC) | 32.33 | 129.75 | — | — |
| Go | 34.48 | 121.65 | 72.73 | 90.25 |
| Rust | 37.26 | 112.56 | — | — |

## Control 2B

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.14** | **276.96** | **53.92** | **66.94** |
| Before the stop fix | 17.34 | 241.94 | 221.04 | 292.40 |
| C (GCC) | 32.44 | 129.30 | — | — |
| Go | 35.31 | 118.79 | 69.17 | 86.89 |
| Rust | 37.54 | 111.72 | — | — |

## What changed

For small pointer-free objects, the compiler resolves the size class of
`New` at compile time. The fast path checks that the current processor
owns a clean slot and advances the cursor. The regular allocator handles
all refills and clearing. When the sweep found no survivors the allocator
can hand out the remaining slots in one run. The stop protocol is unchanged.

[Allocation and collector design](https://github.com/garacil/paslang/blob/8703ac92371a8c9eb6f8c9f2b778cf4865a4795d/docs/GC.md) · [Boundary and reuse tests](https://github.com/garacil/paslang/blob/8703ac92371a8c9eb6f8c9f2b778cf4865a4795d/scripts/check_gc_new.py) · [Earlier 400 measurements](https://raw.githubusercontent.com/wiki/garacil/paslang/p886-bursts.csv) · [Separate tree and turnover workloads](Collector-pauses)
