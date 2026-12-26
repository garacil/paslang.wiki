# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/1b4dcaf7ab5b5e9e2fff6324f1f686e2d15b6eed) · [P889](https://github.com/garacil/paslang/commit/a3903d3a9bd836ba03744a160d442bb1dfd4571d) · [Reproduction commands](https://github.com/garacil/paslang/tree/1b4dcaf7ab5b5e9e2fff6324f1f686e2d15b6eed/scripts/bench/gc#concurrent-allocation-bursts) · [All 40,000 launches](https://raw.githubusercontent.com/wiki/garacil/paslang/p890-bursts.csv)

## Elapsed time and pauses

On 26 December 2026 each process allocated and read 4,194,304 records
in 128 waves of four tasks on four Ryzen 9 5950X cores. All programs
returned the same checksum. Each row summarizes 8,000 launches, including
process and task startup. P889 is the preceding Paslang build.

| Program | Elapsed (ms) | CPU (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paslang | **14.00** | **38.42** | **299.70** | **51.29** | 64.06 |
| P889 | 14.98 | 42.01 | 279.96 | 51.31 | **63.38** |
| C (GCC) | 32.62 | 107.25 | 128.57 | — | — |
| Go | 33.99 | 85.63 | 123.39 | 77.38 | 117.45 |
| Rust | 37.80 | 124.40 | 110.97 | — | — |

Paslang finished ahead of C, Go and Rust in all 8,000 rounds.
It finished 6.59% sooner than P889 and used 8.54% less CPU time
across all threads. The compiler kept the allocation result in a
register, removed a redundant index check and summed four adjacent
integer fields in pairs.

GC columns show the medians of the per-process percentiles. Each
collector sums the global stops per cycle. Each process recorded
fewer than 100 cycles, so its p99 equaled the longest cycle. C and
Rust have no tracing GC here.

Go led on the 99th percentile across process maxima at 293.26 µs,
against 337.45 µs for Paslang and 337.00 µs for P889. Five Paslang
processes exceeded 1 ms, compared with two for P889 and four for Go.
These runs are separate from the 96 comparisons.

## Longest cycles

Sort the longest cycles from each program's 8,000 launches. The 7,920th
value gives the 99th percentile across launches. Counts use strict
thresholds. No trace was taken during these measurements, so the cause
of any individual peak is unknown.

| Program | p95 (µs) | p99 (µs) | Peak (µs) | >150 µs | >200 µs | >300 µs | >500 µs | >1 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Paslang | 164.354 | 337.447 | 2875.28 | 494 | 266 | 107 | 22 | 5 |
| P889 | 151.554 | 336.998 | 1408.576 | 418 | 223 | 116 | 13 | 2 |
| Go | 210.375 | 293.256 | 1505.7 | 3137 | 498 | 73 | 12 | 4 |

## CPU time and scheduling

The parent read resource counters before and after each timed process.
The two switch columns give median counts per process.

| Program | Median CPU (ms) | Mean CPU (ms) | Voluntary | Involuntary |
| --- | ---: | ---: | ---: | ---: |
| Paslang | 38.4160 | 38.1180 | 659 | 17 |
| P889 | 42.0050 | 41.7780 | 697 | 17 |
| Go | 85.6275 | 85.6956 | 1349 | 79 |
| C (GCC) | 107.2450 | 107.5573 | 198 | 166 |
| Rust | 124.3985 | 124.2732 | 228 | 173 |

## Uncertainty

Each of 200 blocks contains two reversed series. The intervals below
use 10,000 paired bootstrap draws of complete blocks. Negative changes
favour the current compiler.

| Statistic | Change from P889 | 95% interval | Change from Go | 95% interval |
| --- | ---: | ---: | ---: | ---: |
| Elapsed (ms) | −0.987 | −1.016 to −0.960 | −19.998 | −20.040 to −19.954 |
| CPU (ms) | −3.589 | −3.622 to −3.556 | −47.212 | −47.293 to −47.137 |
| Median p95 (µs) | −0.025 | −0.428 to 0.316 | −26.096 | −26.776 to −25.460 |
| Median p99 (µs) | 0.675 | 0.080 to 1.316 | −53.391 | −56.152 to −50.196 |
| p99 across maxima (µs) | 0.449 | −29.370 to 21.149 | 44.191 | 13.657 to 62.622 |

## Code and controls

The benchmark sources were unchanged. Each run returned 35187610091520.
The host ran Linux 7.3.8 on cores 11–14. GCC 16.2.1 used -O3 and
-march=native, Rust 1.100.1 used -O and target-cpu=native, Go 1.27.5
used GOAMD64=v3, and both Paslang builds used native CPU and tuning.
Go and Paslang each had four logical processors available. C and Rust
start four OS threads per wave.

Go relies on the loop test at the store. Paslang can now do the same
when the parser's saved bound folds to a constant and only the loop can
write the index. The address returned by New moves from RAX to R9.
Rust and Paslang add two pairs of fields with a memory operand. GCC
loads all four at once and extracts the high pair. On arm64 Paslang
uses a pair load and NEON. Arm64 measurements here cover correctness
under QEMU only.

A separate experiment used 600 launches each of P889, the scalar
candidate and a packed assembly prototype. Their median times were
14.909, 14.274 and 13.864 ms. The main table uses the compiler's
own packed code.

[Previous P889 study and controls](https://github.com/garacil/paslang/wiki/Allocation-bursts/e84ea7586c9601d6126931a1be6b84fe4ed9fe57) · [Tree and turnover workloads](Collector-pauses)
