# Collector pauses on Ryzen 9

[Measured revision](https://github.com/garacil/paslang/commit/a251fec62a177c418d10ec9ad8b13dfbf8a8535d) · [Programs and commands](https://github.com/garacil/paslang/tree/a251fec62a177c418d10ec9ad8b13dfbf8a8535d/scripts/bench/gc#cycle-pauses) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p260-pauses.csv) · [Performance grid](Performance-grid)

## Time stopped per completed cycle

Values are microseconds. Each process contributes the sum of its
pauses divided by the completed cycle count, and its longest cycle
pause. Here and below each cell is the median of 24 processes.
The maximum column summarizes those 24 maxima. Individual runs
can exceed it.

| CPUs | Workload | Previous mean | Previous max | Paslang mean | Go mean | Paslang max | Go max |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 4 | Depth-18 trees | 75.47 | 2984.96 | **7.71** | 19.18 | **28.47** | 69.79 |
| 4 | 256 MiB turnover | 652.55 | 3437.14 | **15.62** | 24.48 | **25.36** | 36.56 |
| 32 | Depth-18 trees | 78.57 | 3642.02 | **9.33** | 44.63 | **45.17** | 345.77 |
| 32 | 256 MiB turnover | 701.06 | 3613.15 | **22.80** | 80.13 | **38.13** | 289.51 |

The previous Paslang build was [the parent](https://github.com/garacil/paslang/commit/ed1c750aa672c78f38322e903751cf1c2ff00757).
The new collector can mark beside the application from the first
cycle. It visits active allocation caches, clears only the occupied
hint slots on small cuts and joins the new spans at a saved tail.
Sweeping materializes their live prefixes after restart. Checks that
need the bits earlier still get them before they run.

## Process time and memory

| CPUs | Workload | Metric | Previous | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: | ---: |
| 4 | Depth-18 trees | Cycles | 103.0 | 103.0 | 126.0 | — |
| 4 | Depth-18 trees | Total pause (ms) | 7.735 | 0.794 | 2.401 | — |
| 4 | Depth-18 trees | p50 (µs) | — | 5.160 | 18.511 | — |
| 4 | Depth-18 trees | p95 (µs) | — | 19.145 | 21.855 | — |
| 4 | Depth-18 trees | p99 (µs) | — | 24.415 | 30.180 | — |
| 4 | Depth-18 trees | Elapsed (ms) | 1,236.329 | 1,248.301 | 1,312.979 | 2,414.563 |
| 4 | Depth-18 trees | Peak MiB | 61.023 | 60.012 | 39.289 | 33.955 |
| 4 | Depth-18 trees | Minor faults | 30,849.0 | 30,269.5 | 6,840.5 | 229,632.0 |
| 4 | 256 MiB turnover | Cycles | 7.0 | 7.0 | 8.0 | — |
| 4 | 256 MiB turnover | Total pause (ms) | 4.568 | 0.109 | 0.196 | — |
| 4 | 256 MiB turnover | p50 (µs) | — | 15.775 | 24.706 | — |
| 4 | 256 MiB turnover | p95 (µs) | — | 25.356 | 36.560 | — |
| 4 | 256 MiB turnover | p99 (µs) | — | 25.356 | 36.560 | — |
| 4 | 256 MiB turnover | Elapsed (ms) | 1,384.800 | 1,382.249 | 691.782 | 1,344.170 |
| 4 | 256 MiB turnover | Peak MiB | 538.385 | 538.020 | 544.477 | 529.926 |
| 4 | 256 MiB turnover | Minor faults | 273,211.0 | 273,052.0 | 10,237.0 | 135,248.0 |
| 32 | Depth-18 trees | Cycles | 104.0 | 103.0 | 115.0 | — |
| 32 | Depth-18 trees | Total pause (ms) | 8.207 | 0.967 | 5.142 | — |
| 32 | Depth-18 trees | p50 (µs) | — | 6.790 | 41.647 | — |
| 32 | Depth-18 trees | p95 (µs) | — | 23.255 | 52.946 | — |
| 32 | Depth-18 trees | p99 (µs) | — | 38.586 | 66.031 | — |
| 32 | Depth-18 trees | Elapsed (ms) | 1,221.841 | 1,247.957 | 1,336.548 | 2,417.479 |
| 32 | Depth-18 trees | Peak MiB | 58.375 | 65.262 | 41.668 | 33.824 |
| 32 | Depth-18 trees | Minor faults | 29,845.0 | 33,908.0 | 10,847.0 | 229,632.0 |
| 32 | 256 MiB turnover | Cycles | 7.0 | 7.0 | 8.0 | — |
| 32 | 256 MiB turnover | Total pause (ms) | 4.907 | 0.160 | 0.641 | — |
| 32 | 256 MiB turnover | p50 (µs) | — | 21.336 | 48.491 | — |
| 32 | 256 MiB turnover | p95 (µs) | — | 38.126 | 289.515 | — |
| 32 | 256 MiB turnover | p99 (µs) | — | 38.126 | 289.515 | — |
| 32 | 256 MiB turnover | Elapsed (ms) | 1,455.905 | 1,458.418 | 590.832 | 1,344.579 |
| 32 | 256 MiB turnover | Peak MiB | 537.635 | 536.770 | 454.084 | 529.715 |
| 32 | 256 MiB turnover | Minor faults | 273,308.0 | 273,084.5 | 9,354.0 | 135,247.0 |

Go completed the large heap workload sooner. These two workloads
exercise allocation, tracing and replacement together. The timer
runs from process launch through exit, including Rust dropping the
last trees. Rust has no tracing GC. The previous binary reported the
total and maximum through GcReadStats but did not expose percentiles.
Minor faults and peak resident memory come from wait4.

## Reproduction

On 23 December 2026 we ran Linux 7.3.8 on an AMD Ryzen 9 5950X
with boost off and transparent huge pages set to always. We used
Paslang with native tuning, Go 1.27.5 with GOAMD64=v3 and Rust
1.100.1 with target-cpu=native and optimization enabled. The four
processes ran sequentially in all 24 orders, on CPUs 0,2,4,6 and
on CPUs 0–31. Both runtimes used as many processors as their
affinity allowed. No other test suite ran beside them.

The trees workload builds the stretch tree and the long-lived
tree and counts every node at every depth in b30gc. The heap
holds 32 depth-18 trees of two pointers per node through one
complete replacement. The checksums were 68,332,206 and 33,554,368.
Pauses include waiting for threads to stop. A cycle can stop the
world several times. Both programs report at most 256 completed
cycles and check that the entire pause history fits.

## Separate pause budget

The table gives median paired ratios, Paslang divided by Go.
Both these ratios and the ratios of the medians must stay at
or below 0.99. We alternated the order over eight pairs per
row, using the same optimized Go executable for both Paslang
targets. This check is independent of the four-program series.

| CPUs | Paslang target | Workload | Mean ratio | Maximum ratio |
| ---: | --- | --- | ---: | ---: |
| 4 | native | Depth-18 trees | 0.410 | 0.654 |
| 4 | native | 256 MiB turnover | 0.635 | 0.767 |
| 4 | base | Depth-18 trees | 0.411 | 0.484 |
| 4 | base | 256 MiB turnover | 0.628 | 0.708 |
| 32 | native | Depth-18 trees | 0.200 | 0.141 |
| 32 | native | 256 MiB turnover | 0.285 | 0.125 |
| 32 | base | Depth-18 trees | 0.208 | 0.102 |
| 32 | base | 256 MiB turnover | 0.307 | 0.142 |

[Four-CPU samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p260-pair-4.json) · [32-CPU samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p260-pair-32.json)
