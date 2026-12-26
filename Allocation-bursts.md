# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/c7e63bc3cec5f053dd9c3a143878e11d3ac8737c) · [P890](https://github.com/garacil/paslang/commit/1b4dcaf7ab5b5e9e2fff6324f1f686e2d15b6eed) · [Reproduction commands](https://github.com/garacil/paslang/tree/c7e63bc3cec5f053dd9c3a143878e11d3ac8737c/scripts/bench/gc#concurrent-allocation-bursts) · [All 58,800 launches](https://raw.githubusercontent.com/wiki/garacil/paslang/p891-bursts.csv)

## Elapsed time and pauses

On 26 December 2026 each process allocated and read 4,194,304 records
in 128 waves of four tasks on four Ryzen 9 5950X cores. All programs
returned the same checksum. Each row summarizes 8,400 launches,
including process and task startup. P888 through P890 are earlier
Paslang builds.

| Program | Elapsed (ms) | CPU (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paslang P891 | 13.98 | **37.93** | 300.02 | **48.41** | **59.71** |
| P890 | **13.97** | 38.24 | **300.33** | 50.15 | 62.17 |
| P889 | 14.96 | 41.83 | 280.37 | 50.31 | 61.80 |
| P888 | 15.50 | 41.11 | 270.63 | 51.47 | 64.15 |
| C (GCC) | 32.58 | 107.32 | 128.72 | — | — |
| Go | 33.96 | 85.49 | 123.52 | 76.84 | 112.19 |
| Rust | 37.66 | 124.31 | 111.36 | — | — |

P891 finished ahead of C, Go and Rust in all 8,400 rounds. It used
9.32% less CPU time than P889 and finished 6.55% sooner. Compared with
P890 it used 0.83% less CPU. The 0.014 ms difference in elapsed time
was inconclusive. A worker now confirms its return before the collector
counts it as running. A second stop can reuse its saved stack if it
has yet to wake.

GC columns show the medians of the per-process percentiles. Each
collector sums the global stops per cycle. Every process recorded
fewer than 100 cycles, so its p99 equaled the longest cycle. C and
Rust have no tracing GC here.

The 99th percentile across process maxima was 272.98 µs for P891,
285.32 µs for P890 and 339.31 µs for Go. Six P891 processes exceeded
1 ms against two for Go. The worst pauses were 2.86 ms and 1.45 ms
respectively. This run balanced launch positions and immediate
predecessors, including all transitions between rounds. The wiki
also reports the first run with uneven transitions between rounds.
These runs are separate from the 96 comparisons.

## Longest cycles

Each row describes 8,400 processes. Q95 and Q99 are ranks 7,980 and
8,316 of the sorted process maxima. The last five columns count
processes above each threshold. All pause values are in microseconds.

| Program | Median p95 | Median p99 | Q95 | Q99 | Worst | >150 | >200 | >300 | >500 | >1000 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| P891 | 48.411 | 59.707 | 144.474 | 272.976 | 2858.771 | 330 | 173 | 63 | 12 | 6 |
| P890 | 50.1515 | 62.1715 | 143.123 | 285.316 | 2856.481 | 332 | 179 | 72 | 16 | 7 |
| P889 | 50.306 | 61.801 | 142.124 | 290.566 | 2339.09 | 314 | 170 | 76 | 14 | 2 |
| P888 | 51.4715 | 64.1515 | 167.373 | 303.067 | 2779.331 | 576 | 250 | 89 | 7 | 3 |
| Go | 76.837 | 112.1925 | 223.215 | 339.307 | 1453.491 | 3234 | 583 | 137 | 15 | 2 |

The largest single pause was lower in Go. The timed runs did not
record scheduling events. No individual cause is known for these
peaks. Reported pause times include the sum of stops in a completed
cycle. Every process returned 35,187,610,091,520.

## CPU time and scheduling

The parent timed one whole child at a time and sampled its user and
system CPU time outside the timer. These are medians, including the
counts of voluntary and involuntary context switches per process.

| Program | Elapsed ms | CPU ms | Voluntary | Involuntary | Million records/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| P891 | 13.97985 | 37.9285 | 680.0 | 17.0 | 300.0249 |
| P890 | 13.96569 | 38.2445 | 653.0 | 17.0 | 300.32926 |
| P889 | 14.95982 | 41.8285 | 691.0 | 17.0 | 280.37126 |
| P888 | 15.49828 | 41.112 | 850.0 | 28.0 | 270.63032 |
| C (GCC) | 32.58495 | 107.318 | 197.0 | 167.0 | 128.71906 |
| Go | 33.95698 | 85.4895 | 1349.0 | 82.0 | 123.51817 |
| Rust | 37.66362 | 124.308 | 225.0 | 174.0 | 111.36222 |

P891 used 315.86 seconds of CPU across all 8,400 processes, compared
with 318.61 for P890 and 349.09 for P889. Voluntary switches rose by
27 per process against P890 and fell by 11 against P889.

## Uncertainty

Each of 10,000 bootstrap draws resampled the same 150 complete
blocks for all programs. The table gives P891 minus the other
program, with paired 95% intervals. A negative change is faster
or uses less CPU.

| Metric | P890 | P889 | Go |
| --- | ---: | ---: | ---: |
| Elapsed ms | +0.014 [−0.008, +0.036] | −0.980 [−1.004, −0.956] | −19.977 [−20.019, −19.922] |
| CPU ms | −0.316 [−0.353, −0.278] | −3.900 [−3.933, −3.862] | −47.561 [−47.643, −47.504] |
| Median p95 µs | −1.741 [−2.090, −1.419] | −1.895 [−2.296, −1.536] | −28.426 [−29.151, −27.672] |
| Median p99 µs | −2.465 [−3.010, −1.956] | −2.094 [−2.580, −1.515] | −52.486 [−56.296, −49.285] |
| Q99 µs | −12.340 [−46.051, +15.782] | −17.590 [−52.529, +20.016] | −66.331 [−99.741, −37.481] |

## Launch order

Each round ran each program once. Positions and neighbours were
balanced within rounds in the [first run of 58,800 launches](https://raw.githubusercontent.com/wiki/garacil/paslang/p891-initial.csv).
Across round boundaries, P891 followed Go 1,500 times and P889 did
so 1,200 times. P891 ran in 13.983 ms and P890 in 13.941 ms.
Q99 was 274.325 µs for P891, 235.345 for P889 and 290.457 for Go.
Of the 68 P891 pauses over 300 µs, 59 followed Go.

The main table repeats the comparison with the same seven binaries
and balances every transition. Every pair occurred 1,200 times
except P890 followed by itself, which occurred 1,199 times because
the first process had no predecessor. Of 63 P891 peaks over 300 µs,
50 followed Go. None of the six peaks above 1 ms followed Go.
The association alone does not establish a cause.

## How workers resume

Go releases the logical processor in gcstopm, counts the stop under
the scheduler lock and calls stopm. In Paslang the worker keeps its
logical processor. The collector can reclaim its saved stack until
the worker wins a compare and swap. A new generation can arrive
before the worker returns from the kernel. Either the worker or the
collector acknowledges that stop exactly once. Workers check for
release up to 256 times. They skip polling on one CPU or when there
are more logical processors than CPUs available at startup.

Two independent sets of 600 launches per compiler cycled through all
24 orders with per-thread scheduling traces. P891 reclaimed a worker
77 times in the first set and 99 in the second. In all five P891
cycles above 150 µs the collector spent more than 25 µs off CPU.
These diagnostics are separate from the timed processes.

| Build | Young cycles | Median µs | p99 µs | Full cycles | Median µs | p99 µs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| P891 | 43,476 | 19.790 | 57.141 | 2,384 | 41.411 | 110.002 |
| P890 | 43,448 | 21.280 | 59.621 | 2,382 | 41.116 | 118.642 |
| P889 | 43,507 | 20.820 | 60.241 | 2,403 | 40.501 | 121.112 |
| P888 | 44,369 | 24.451 | 70.291 | 2,266 | 48.041 | 113.512 |

All four Paslang compilers targeted the local CPU, as did GCC and
Rust. Go used GOAMD64=v3. The four tasks per wave use pasroutines,
pthreads, goroutines or Rust threads. C and Rust release each record
as they finish reading it. Paslang and Rust sum pairs of fields, GCC
loads all four together and Go calls a size-specific allocator.
Arm64 checks used QEMU and contribute no timing samples.

[Previous P890 study and controls](https://github.com/garacil/paslang/wiki/Allocation-bursts/672efdce2928efa449fcbdc83ef049290ee8439f) · [Tree and turnover workloads](Collector-pauses)
