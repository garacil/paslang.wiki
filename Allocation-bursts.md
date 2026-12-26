# Concurrent allocation bursts on four cores

[Benchmarks](Benchmarks) · [Measured revision](https://github.com/garacil/paslang/commit/a3903d3a9bd836ba03744a160d442bb1dfd4571d) · [P888](https://github.com/garacil/paslang/commit/391b005e51bbb56f4806a3de6ea7fc3f675d8ab1) · [Reproduction commands](https://github.com/garacil/paslang/tree/a3903d3a9bd836ba03744a160d442bb1dfd4571d/scripts/bench/gc#concurrent-allocation-bursts) · [All 62,000 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p889-bursts.csv)

## Elapsed time and pauses

On 26 December 2026 each process allocated and read 4,194,304 records
in 128 waves of four tasks on four Ryzen 9 5950X cores. All programs
returned the same checksum. Each row summarizes 8,000 launches, including
process and task startup. P888 is the preceding Paslang build.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| Paslang | **15.01** | **279.45** | **51.27** | **62.86** |
| P888 | 15.44 | 271.73 | 51.31 | 64.39 |
| C (GCC) | 32.42 | 129.37 | — | — |
| Go | 33.96 | 123.50 | 77.03 | 108.32 |
| Rust | 37.51 | 111.83 | — | — |

Paslang finished ahead of C, Go and Rust in all 8,000 rounds.
Compared with P888, it finished 2.77% sooner and used 2.22% more
CPU time across all threads. Median involuntary context switches
fell from 28 to 17 per process.

Each collector sums the global stops per cycle. The table gives
the medians of the per-process percentiles. Each process recorded
fewer than 100 cycles, so its p99 equaled the longest cycle. C and
Rust have no tracing GC here.

In the 400 series of 20 launches per program, Paslang beat Go in
398 series on median p95 and 400 on median p99.
In individual rounds the counts were 6,140 and 6,671.
It beat P888 in 5,152 rounds on time, 4,274 on p95
and 4,055 on p99. All comparisons use strict inequalities.

## Longest cycles

Sort the 8,000 longest cycles for each program and take the 7,920th
value, counting from one. That gives the 99th percentile across
processes. Times and intervals are in microseconds.

| Program | p90 | p95 | p99 | 95% interval for p99 | Highest value | Where it occurred |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Paslang | 117.072 | 141.923 | 242.254 | 221.91 to 256.68 | 984.469 | 116B, round 1 |
| P888 | 127.013 | 153.752 | 246.796 | 224.15 to 267.57 | 2868.665 | 158B, round 15 |
| Go | 187.564 | 202.204 | 306.536 | 292.51 to 330.60 | 1016.240 | 155A, round 6 |

The change from P888 was -4.542 µs (−1.84%).
The 95% interval for that difference runs from -30.36 to 23.67 µs
and includes zero. Against Go, the difference was
-64.282 µs (−20.97%). Its interval runs from
-97.78 to -41.45 µs and excludes zero.
Large pauses vary from run to run. The single largest values
have no scheduling trace, so their individual causes are unknown.

These counts show how many launches exceeded each threshold.

| Program | > 150 µs | > 200 µs | > 300 µs | > 500 µs | > 1 ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paslang | 290 | 129 | 42 | 11 | 0 |
| P888 | 439 | 148 | 47 | 10 | 7 |
| Go | 2915 | 419 | 88 | 11 | 1 |

The fraction of launches above 150 µs fell from 5.49% in P888 to 3.63%
in Paslang. The 95% interval for the reduction is 1.24 to 2.49
percentage points. At 200 µs the corresponding interval includes zero.

The percentile intervals use 10,000 bootstrap resamples of 200 complete
blocks with replacement. Each resample uses the same block indices for
all programs. This retains changes in machine conditions within a block.
It assumes separate blocks are representative and does not capture drift
across days. The calculations use NumPy's default random generator with
seed 889 and the 2.5th and 97.5th percentiles of the resampled values.

## CPU cost and scheduling

| Program | CPU (ms) | User (ms) | System (ms) | Voluntary | Involuntary |
| --- | ---: | ---: | ---: | ---: | ---: |
| Paslang | 42.04 | 33.58 | 8.20 | 698 | 17 |
| P888 | 41.12 | 32.40 | 8.37 | 857 | 28 |
| C (GCC) | 107.21 | 97.37 | 9.84 | 197 | 168 |
| Go | 85.47 | 71.97 | 13.50 | 1348 | 78 |
| Rust | 124.24 | 106.80 | 17.23 | 227 | 175 |

Each column is a median across processes. CPU time sums user and system
time for every thread before taking the median. The individual medians
need not add up. Linux reports the context switches in the last two
columns. The parent reads `getrusage(RUSAGE_CHILDREN)` immediately
outside the timed interval, with only one child at a time.
Relative to P888, Paslang changed aggregate CPU time by
+2.22%, voluntary switches by −18.55% and
involuntary switches by −39.29%.

## What changed

Workers now check for a stop before repeating a search for runnable
tasks. On multiple CPUs, a worker that has acknowledged a stop can
observe release with up to 512 checks before entering the helper and
futex path. A new marking epoch interrupts the wait. The monitor
checks elapsed time during its initial series of short sleeps, since
Linux can wake it later than requested. The collector's pause clocks,
stop protocol and allocation programs are unchanged.

In a separate 600-launch diagnostic per build, the median delay from
just before publication of a new generation to the worker observing it
fell from 5.17 to 0.19 µs. Its p99 fell from 12.76 to 8.17 µs. Workers
observed release by polling on 68,649 of 115,028 acknowledgements.
The last worker's median acknowledgement took 3.15 µs against 3.30
in P888. The collector lost the CPU to preemption for more than
25 µs during a counted release in one cycle, down from 55.

Every traced launch had four worker threads and one other thread,
the monitor. Linux switched the monitor onto a CPU a median of 19
times per launch, down from 61. The median time between the first
two switches onto a CPU was about 81 µs for both builds.

P888 recorded 26 cycles over 150 µs out of 23,351. Paslang recorded
11 out of 22,871. In every one of those 11 cycles the collector spent
more than 25 µs off CPU. The longest took 236.814 µs and included
178.533 µs of preemption during release. The diagnostic p99 for full
collections alone rose from 106.982 to 131.152 µs. The p99 across
all cycles fell from 72.411 to 69.261 µs. Instrumentation changes
scheduling, so these observations are separate from the timing tables.

[Collector design](https://github.com/garacil/paslang/blob/a3903d3a9bd836ba03744a160d442bb1dfd4571d/docs/GC.md) · [Stop count test](https://github.com/garacil/paslang/blob/a3903d3a9bd836ba03744a160d442bb1dfd4571d/testdata/gclaststop.paslang) · [Generation and monitor tests](https://github.com/garacil/paslang/blob/a3903d3a9bd836ba03744a160d442bb1dfd4571d/scripts/inject_gc_stop.py)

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
Each block contains two balanced series. The second runs the 100
launches of the first in reverse order. All samples are included.

The CSV group `main` contains the 40,000 launches in the tables.
Paslang recorded 305,159 cycles (35–43 per launch). P888 recorded 306,842 cycles (36–44 per launch). Go recorded 321,674 cycles (37–44 per launch).
The `program` names `previous`, `paslang` and `go-native` mean P888,
the measured Paslang build and Go in the main group. The first and final
P889 candidates shared a version number. Their executable SHA-256
values identify the two builds.

| Group | Paslang executable SHA-256 |
| --- | --- |
| `main` | `dd518651daae55653e66087938e0c9d2d5500781d8133fa53c51621e91ea6c72` |
| `first` | `ecece92d10950fda2ed0bfd3b0d58ae38a0a3bd06e7a29517a2c740776080a3a` |

## Earlier runs

The `first` group contains all 20,000 launches of the discarded
candidate. It used 640 checks, the earlier monitor policy and a
different call sequence. Its elapsed time improved, but the 99th
percentile across maxima reached 276.935 µs against 271.566 µs for
P888 and 294.306 µs for Go. A debugger check also caught a stack
alignment error in its amd64 helper call. The published build
keeps the call aligned on both targets.

| Program | Elapsed (ms) | Million records/s | GC p95 (µs) | GC p99 (µs) |
| --- | ---: | ---: | ---: | ---: |
| First attempt | 15.09 | 277.95 | 52.04 | 64.46 |
| P888 | 15.37 | 272.94 | 51.51 | 64.04 |
| C (GCC) | 32.40 | 129.45 | — | — |
| Go | 33.89 | 123.78 | 75.76 | 107.17 |
| Rust | 37.51 | 111.81 | — | — |

The `base` group contains 2,000 earlier launches of P888 against
P887. It predates the resource counters. On that run P888 recorded
214.364 µs at the 99th percentile across maxima against 266.816 µs
for Go. In the [earlier P888 comparison](https://github.com/garacil/paslang/wiki/Allocation-bursts/cbe51368ef2affb673676044ebeec110507d127b),
the order was reversed. Those two groups used 400 launches per
program. The current comparison uses 8,000 per program.

[Earlier P888 data](https://raw.githubusercontent.com/wiki/garacil/paslang/p888-bursts.csv) · [Tree and turnover workloads](Collector-pauses)
