# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1) · [P887](https://github.com/garacil/paslang/commit/8703ac92371a8c9eb6f8c9f2b778cf4865a4795d) · [P886](https://github.com/garacil/paslang/commit/69c11293b6099a546518cc5de6c57c1633f961b2) · [Reproduction commands](https://github.com/garacil/paslang/tree/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1/scripts/bench/gc#concurrent-allocation-bursts) · [All 4,000 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p888-bursts.csv)

## Elapsed time and pauses

On 26 December 2026 Paslang allocated and read 4,194,304 records in
15.32 ms on four AMD Ryzen 9 5950X cores. These medians cover 400
process launches per program. The previous build is P887.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.32** | **273.71** | **52.20** | **65.71** |
| Previous Paslang build | 15.47 | 271.05 | 56.80 | 72.94 |
| C (GCC) | 32.72 | 128.18 | — | — |
| Go | 33.99 | 123.40 | 74.21 | 105.31 |
| Rust | 37.94 | 110.54 | — | — |

Paslang beat C, Go and Rust in all 400 rounds. Its median time fell
0.97% from P887. Its GC p95 and p99 medians beat Go in all 20 series.
On individual rounds it beat Go 301 times on p95 and 313 times on p99.
It beat P887 on p99 in 16 of 20 series.

The GC columns are medians of percentiles within each process.
Both collectors sum all global stops of one cycle. Each process
recorded fewer than 100 cycles, so its p99 equals its maximum.
C and Rust release the records explicitly or through ownership.

## Longest cycles

Here the percentiles are across the 400 process maxima per program,
using the nearest rank. All times are in microseconds.

| Program | p90 | p95 | p99 | Maximum | Processes above 200 µs |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paslang | 141.783 | 177.663 | 297.107 | 901.238 | 15 |
| P887 | 179.243 | 230.464 | 353.796 | 571.691 | 30 |
| Go | 186.793 | 195.484 | 266.385 | 5290.822 | 17 |

The 95th percentile fell 22.91% from P887. Half as many launches
exceeded 200 µs. The single largest pause increased to 901.24 µs
(series 9A, round 19). Go had a lower 99th percentile across process
maxima in both the primary and control groups. Its control value was
291.91 µs against 325.33 µs for Paslang.

None of 640 candidate launches reached the 1,973.683 µs seen on
25 December. Treating launches as independent with a constant event
probability, the one-sided 95% upper bound per launch is
`1 - 0.05^(1/640)`, or 0.47%. Shared machine conditions can correlate
launches. The original observation and the new maximum have no
scheduling trace, so their individual causes remain unknown.

## What changed

After scanning the last pending stacks, the collector used to wake the
workers, run a concurrent trace and stop them again. If the private
queue is empty and time remains in the current pause budget, the
collector now goes straight to the termination checks. Those checks
still inspect globals, late roots, write buffers and channel transfers.
They resume concurrent tracing if there is more work. The original
pause clock keeps running throughout.

In a separate diagnostic run, phase timestamps and Linux context
switches used the same monotonic clock. For P887, 11,369 of 12,415
cycles needed a third stop. All 12,352 candidate cycles used two.
Median time waiting for stops fell from 10.00 to 6.50 µs per cycle.
Median time in the final stack visit was 6.19 and 6.24 µs respectively.
The collector was off CPU for more than 25 µs in all 28 baseline and
17 candidate cycles longer than 150 µs. The two diagnostic groups
had 320 launches each and are separate from the timing tables.

[Collector design](https://github.com/garacil/paslang/blob/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1/docs/GC.md) · [Stop count test](https://github.com/garacil/paslang/blob/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1/testdata/gclaststop.paslang) · [Generation checks](https://github.com/garacil/paslang/blob/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1/scripts/inject_gc_stop.py)

## Control against P886

Another 240 launches per program used P886 as the reference.
The candidate took 15.37 ms against 17.46 ms. Its median p99 fell
from 71.60 to 64.23 µs. The candidate beat both Go pause medians in
all 12 series and beat C, Go and Rust in every round.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.37** | **272.95** | **52.26** | **64.23** |
| P886 | 17.46 | 240.21 | 58.48 | 71.60 |
| C (GCC) | 32.73 | 128.16 | — | — |
| Go | 33.89 | 123.75 | 73.56 | 113.78 |
| Rust | 38.02 | 110.32 | — | — |

## Workload and sample order

Each process ran 128 waves of four tasks. Each task allocated eight
batches of 1,024 separate 32-byte records and read them in reverse
order. Every checksum was 35,187,610,091,520. Timings include process
startup, creation and joining of tasks, allocation and reclamation.
C used pthreads and Rust used OS threads. Go and Paslang used their
runtime schedulers. These results cover the whole workload.

Linux 7.3.8-arch1-1 ran the programs on CPUs 11–14, four physical cores.
GCC 16.2.1 used `-O3 -march=native -pthread`, Rust 1.100.1 used
`-O -C target-cpu=native`, Go 1.27.5 used `GOAMD64=v3`, and Paslang
used `-cpu native -tune native`. Go and Paslang used four processors.
Each pair of balanced series reverses the order of the 100 launches
in the first series. All samples are included.

The CSV group `base` has the 800 initial observations of P887 against
P886. The `main` group has 2,000 observations against P887, and
`prior` has 1,200 against P886. The version column identifies the
compiler used for every row. Each table below reports medians of 20
launches per program in each series.

### Initial comparison, P887 against P886

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| P887 | **16.03** | **261.63** | **58.38** | 73.43 |
| P886 | 18.16 | 230.98 | 58.64 | 70.69 |
| C (GCC) | 32.53 | 128.94 | — | — |
| Go | 34.62 | 121.16 | 73.56 | 90.22 |
| Rust | 37.63 | 111.46 | — | — |

| Series | Paslang ms | p95 µs | p99 µs | Reference ms | p95 µs | p99 µs | C ms | Rust ms | Go ms | p95 µs | p99 µs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1A | 15.93 | 56.62 | 75.20 | 18.41 | 56.01 | 71.77 | 32.67 | 38.04 | 34.70 | 78.76 | 150.31 |
| 1B | 16.03 | 58.54 | 72.39 | 18.35 | 62.63 | 77.98 | 32.51 | 37.62 | 33.72 | 82.26 | 108.76 |
| 2A | 16.10 | 54.04 | 70.77 | 17.59 | 59.10 | 62.55 | 32.41 | 37.66 | 34.17 | 65.34 | 79.41 |
| 2B | 16.13 | 59.27 | 70.85 | 18.05 | 55.98 | 66.49 | 32.53 | 37.54 | 34.72 | 81.02 | 93.02 |
| 3A | 15.75 | 64.56 | 76.82 | 18.63 | 54.92 | 81.71 | 32.60 | 37.80 | 35.11 | 78.11 | 100.90 |
| 3B | 15.93 | 56.50 | 75.46 | 17.94 | 58.09 | 68.41 | 32.53 | 37.60 | 34.60 | 64.11 | 83.54 |
| 4A | 15.91 | 61.12 | 96.70 | 18.73 | 56.15 | 70.47 | 32.34 | 37.67 | 34.56 | 62.68 | 90.93 |
| 4B | 16.19 | 59.07 | 70.15 | 18.06 | 61.75 | 83.17 | 32.52 | 37.57 | 34.60 | 68.06 | 110.81 |

### Candidate against P887

| Series | Paslang ms | p95 µs | p99 µs | Reference ms | p95 µs | p99 µs | C ms | Rust ms | Go ms | p95 µs | p99 µs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1A | 15.06 | 48.49 | 63.85 | 15.43 | 56.52 | 76.71 | 33.14 | 38.07 | 34.98 | 70.00 | 84.75 |
| 1B | 15.23 | 51.40 | 56.90 | 15.46 | 57.44 | 73.69 | 32.71 | 37.77 | 35.42 | 69.81 | 134.84 |
| 2A | 15.36 | 53.36 | 65.17 | 15.26 | 54.62 | 76.18 | 32.85 | 37.73 | 33.44 | 82.24 | 159.30 |
| 2B | 15.19 | 56.23 | 66.91 | 15.43 | 55.32 | 62.42 | 32.74 | 37.87 | 33.30 | 79.11 | 106.32 |
| 3A | 15.36 | 52.20 | 69.81 | 15.74 | 58.37 | 82.96 | 32.65 | 37.80 | 33.53 | 75.58 | 94.37 |
| 3B | 15.29 | 49.98 | 71.74 | 15.63 | 59.52 | 72.72 | 32.55 | 37.78 | 33.33 | 76.64 | 100.32 |
| 4A | 15.10 | 57.60 | 74.44 | 15.50 | 56.35 | 70.69 | 32.61 | 37.72 | 33.78 | 74.19 | 86.43 |
| 4B | 15.41 | 51.80 | 66.66 | 14.98 | 57.10 | 82.38 | 32.73 | 37.90 | 33.76 | 65.03 | 94.29 |
| 5A | 15.46 | 51.89 | 74.89 | 15.27 | 57.57 | 67.05 | 32.61 | 37.94 | 33.25 | 59.90 | 94.49 |
| 5B | 15.35 | 52.62 | 59.83 | 15.52 | 52.74 | 68.03 | 32.69 | 37.66 | 33.95 | 81.52 | 112.22 |
| 6A | 14.89 | 50.70 | 61.24 | 15.45 | 51.71 | 69.45 | 32.65 | 37.53 | 33.89 | 67.14 | 90.29 |
| 6B | 15.30 | 50.53 | 70.31 | 15.27 | 53.27 | 62.31 | 32.65 | 38.08 | 33.98 | 71.56 | 98.02 |
| 7A | 15.38 | 49.43 | 66.85 | 15.32 | 57.60 | 79.12 | 32.49 | 38.55 | 33.71 | 80.33 | 164.81 |
| 7B | 15.44 | 52.27 | 77.76 | 15.35 | 61.29 | 87.34 | 32.85 | 37.89 | 33.94 | 74.87 | 128.93 |
| 8A | 15.47 | 53.17 | 77.45 | 15.62 | 60.29 | 98.92 | 33.31 | 38.35 | 33.98 | 65.79 | 87.05 |
| 8B | 15.23 | 49.94 | 55.72 | 15.49 | 56.27 | 64.78 | 32.59 | 37.95 | 34.60 | 72.61 | 147.07 |
| 9A | 15.49 | 54.45 | 64.23 | 15.77 | 57.00 | 71.95 | 32.78 | 38.11 | 34.33 | 81.42 | 98.34 |
| 9B | 15.48 | 55.09 | 77.45 | 15.67 | 60.22 | 88.66 | 33.10 | 38.05 | 33.43 | 76.37 | 92.69 |
| 10A | 15.56 | 51.16 | 62.07 | 15.45 | 63.20 | 76.89 | 32.85 | 37.75 | 34.67 | 72.72 | 116.63 |
| 10B | 15.47 | 53.05 | 63.66 | 15.30 | 55.55 | 74.02 | 32.93 | 37.92 | 34.45 | 76.59 | 125.21 |

### Candidate against P886

| Series | Paslang ms | p95 µs | p99 µs | Reference ms | p95 µs | p99 µs | C ms | Rust ms | Go ms | p95 µs | p99 µs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1A | 15.42 | 52.99 | 71.65 | 17.64 | 58.10 | 72.41 | 32.83 | 38.42 | 33.21 | 71.89 | 102.16 |
| 1B | 14.98 | 49.87 | 63.57 | 17.47 | 61.90 | 77.55 | 32.97 | 37.82 | 33.48 | 82.38 | 134.01 |
| 2A | 15.12 | 55.09 | 60.90 | 17.19 | 58.25 | 70.65 | 32.56 | 37.79 | 33.77 | 81.44 | 138.31 |
| 2B | 15.06 | 51.74 | 58.82 | 17.36 | 60.22 | 66.86 | 32.54 | 37.70 | 34.43 | 52.74 | 93.94 |
| 3A | 15.30 | 51.15 | 59.40 | 17.47 | 63.95 | 76.20 | 32.96 | 38.07 | 33.24 | 81.19 | 125.38 |
| 3B | 15.33 | 53.00 | 78.22 | 17.18 | 56.97 | 63.77 | 32.89 | 38.02 | 33.92 | 73.98 | 102.74 |
| 4A | 15.61 | 53.75 | 63.89 | 17.41 | 56.81 | 68.84 | 32.72 | 37.87 | 34.27 | 76.07 | 93.01 |
| 4B | 15.28 | 51.28 | 64.30 | 17.55 | 56.53 | 69.06 | 32.58 | 38.61 | 33.62 | 64.28 | 88.85 |
| 5A | 15.40 | 53.05 | 66.38 | 17.75 | 58.77 | 81.55 | 33.21 | 38.01 | 33.91 | 70.64 | 150.38 |
| 5B | 15.21 | 51.64 | 60.90 | 17.38 | 58.51 | 66.72 | 32.86 | 37.75 | 34.39 | 69.80 | 116.39 |
| 6A | 15.56 | 53.33 | 70.22 | 17.66 | 58.99 | 75.00 | 32.69 | 38.27 | 33.57 | 76.18 | 90.50 |
| 6B | 15.34 | 53.92 | 86.94 | 17.76 | 58.64 | 82.41 | 32.69 | 37.77 | 33.82 | 62.38 | 109.96 |

[Earlier P887 data](https://raw.githubusercontent.com/wiki/garacil/paslang/p887-bursts.csv) · [Earlier P886 data](https://raw.githubusercontent.com/wiki/garacil/paslang/p886-bursts.csv) · [Tree and turnover workloads](Collector-pauses)
