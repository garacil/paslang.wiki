# Concurrent recursion on Ryzen 9

[Measured revision](https://github.com/garacil/paslang/commit/ed1c750aa672c78f38322e903751cf1c2ff00757) · [Programs and commands](https://github.com/garacil/paslang/tree/ed1c750aa672c78f38322e903751cf1c2ff00757/scripts/bench/gc) · [Measured rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p752-recursion.csv) · [Performance grid](Performance-grid)

## Concurrent recursion on Ryzen 9 (P752, 23 December 2026)

Sixteen independent routines start from cold stacks. Each keeps one
cell alive through every call and checks it on return. Narrow uses
30,000 calls to one function. Alternating uses the same depth through
two functions. Wide uses 6,000 calls with 48 extra integers apiece.
The three sources are unchanged. Rust reserves 256 MiB per thread,
or 4 GiB for these sixteen, and keeps the array materialized using
`black_box`. Go and Rust keep recursive calls out of line.

The table reports median `dive_ns` in milliseconds. It includes starting
the routines and reaching the barrier. Unwinding and collection happen
afterwards. Every process had to return 120 and report the expected
collection count. Each series has four sets of five rotations of the
five binaries. The second series reverses the rounds and launch order.
The pooled medians use 40 processes per cell after two warm-ups.
The [historical compiler](https://github.com/garacil/paslang/commit/1528948110d7b719b089c768fd8eae095b8f3422)
was rebuilt for this host and used `-cpu v3`. The
[previous compiler](https://github.com/garacil/paslang/commit/f104fd67c4ad3b71dc4377c845e733fec8181450)
and the current one used native tuning.

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 24.505 | 7.434 | **3.544** | 40.261 | 11.663 |
| 1 | Alternating | 24.163 | 7.631 | **3.332** | 39.885 | 11.453 |
| 1 | Wide | 17.588 | 11.030 | **8.823** | 15.263 | 20.204 |
| 16 | Narrow | 7.323 | 3.123 | **1.576** | 7.493 | 1.725 |
| 16 | Alternating | 7.609 | 3.195 | **1.516** | 7.207 | 1.870 |
| 16 | Wide | 11.087 | 7.936 | **2.495** | 8.954 | 2.674 |

Go grows its stacks by copying them and uses the average scanned
stack size to set the starting size after collection. None of these
routines benefits from that estimate before the first collection.
Rust keeps the stack at one address. Paslang now skips three copies
for a routine that goes from a 32 KiB stack to more than 2 MiB.
It shares a reservation across sixteen ranges and installs one guard
per stack. Small initial stacks and the compact recursive frames of
`b28stack` keep their previous policy.

The 16-CPU descent improved in all three cases. Rust still used less
resident memory and incurred fewer minor faults in those processes.
Go's parallel collector finished the later forced collection sooner
on 16 CPUs. Rust has no corresponding collection.

## Forward series in milliseconds

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 24.550 | 7.441 | **3.562** | 40.548 | 11.714 |
| 1 | Alternating | 24.186 | 7.723 | **3.304** | 40.031 | 11.468 |
| 1 | Wide | 17.537 | 11.023 | **8.799** | 15.299 | 20.266 |
| 16 | Narrow | 7.259 | 3.108 | **1.569** | 7.849 | 1.725 |
| 16 | Alternating | 7.944 | 3.209 | **1.543** | 7.362 | 1.848 |
| 16 | Wide | 11.401 | 8.169 | **2.536** | 8.908 | 2.683 |

## Reverse series in milliseconds

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 24.468 | 7.423 | **3.506** | 40.069 | 11.583 |
| 1 | Alternating | 24.159 | 7.553 | **3.399** | 39.885 | 11.423 |
| 1 | Wide | 17.798 | 11.039 | **8.847** | 15.190 | 20.173 |
| 16 | Narrow | 7.457 | 3.148 | **1.602** | 7.370 | 1.731 |
| 16 | Alternating | 7.452 | 3.152 | **1.510** | 7.003 | 1.893 |
| 16 | Wide | 10.472 | 7.794 | **2.450** | 9.189 | 2.668 |

## Peak resident memory in KiB

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 40,366.0 | 39,876.0 | 37,888.0 | 38,514.0 | **25,340.0** |
| 1 | Alternating | 40,364.0 | 39,876.0 | 37,888.0 | 38,512.0 | **25,340.0** |
| 1 | Wide | 62,442.0 | 107,456.0 | 47,034.0 | 73,364.0 | **44,792.0** |
| 16 | Narrow | 66,814.0 | 45,922.0 | 27,934.0 | 54,870.0 | **23,130.0** |
| 16 | Alternating | 63,852.0 | 43,602.0 | 27,830.0 | 48,108.0 | **23,166.0** |
| 16 | Wide | 118,090.0 | 95,616.0 | 47,670.0 | 87,010.0 | **43,074.0** |

## Minor page faults

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 6,485.0 | 2,308.0 | 2,305.0 | **349.0** | 5,753.0 |
| 1 | Alternating | 6,485.0 | 2,308.0 | 2,305.0 | **349.0** | 5,753.0 |
| 1 | Wide | 3,828.0 | 2,342.0 | 4,625.0 | **329.5** | 10,633.0 |
| 16 | Narrow | 13,674.5 | 2,403.0 | 8,010.0 | **428.0** | 5,753.5 |
| 16 | Alternating | 13,932.5 | **3,108.5** | 8,010.0 | 5,352.5 | 5,754.0 |
| 16 | Wide | 25,429.5 | 14,864.5 | 12,897.0 | 12,321.5 | **10,633.5** |

## Forced collection in milliseconds

| CPUs | Recursion | Historical | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Narrow | 8.416 | **8.016** | 8.169 | 26.354 | — |
| 1 | Alternating | 8.469 | **8.070** | 8.247 | 26.719 | — |
| 1 | Wide | 3.177 | 3.035 | **3.004** | 5.945 | — |
| 16 | Narrow | 8.973 | 8.322 | 8.540 | **4.139** | — |
| 16 | Alternating | 8.941 | 8.379 | 8.585 | **4.174** | — |
| 16 | Wide | 3.264 | 3.078 | 3.023 | **1.254** | — |

Memory and faults cover the whole process, including the forced
collections and the unwind. The collection time is the elapsed time
of the second forced collection. It includes concurrent marking in
Paslang. Rust has no collector.

## Controls

Each cell gives a median over 48 launches. Socket echoes and
routine creation ran on CPUs 0, 2, 4 and 6. The parked test holds
100,000 routines and wakes 30,000. The last two tests repeat the
stack growth programs with compact frames. The last four rows
compare the two Paslang builds only.

| Test | CPUs | Metric | Previous | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| spawnargs | 4 | ms | 3.229 | 3.224 | 4.237 | 142.986 |
| echo | 4 | ms | 244.365 | 244.840 | 287.837 | 364.431 |
| changedstacks | 1 | Peak KiB | 140,574 | 140,534 | — | — |
| changedstacks | 4 | Peak KiB | 142,360 | 142,368 | — | — |
| grow-many | 32 | ms | 20.230 | 19.971 | — | — |
| grow-deep | 1 | ms | 77.340 | 77.156 | — | — |

[Control rounds, including warm-ups](https://raw.githubusercontent.com/wiki/garacil/paslang/p752-controls.csv)

We also sampled [resident and anonymous memory](https://raw.githubusercontent.com/wiki/garacil/paslang/p752-parked.csv)
from Linux `smaps_rollup` at the first line printed by
`changedstacks`, after two collections with 100,000 parked routines.
The table reports median KiB over 64 processes per build and CPU
count. This measure and the launcher’s `ru_maxrss` peak above come
from different runs and different Linux counters. Compare builds
within each table. With four CPUs the reported peak rose 8 KiB.
The parked medians were equal on both masks.

| CPUs | Previous resident | Current resident | Previous anonymous | Current anonymous |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 141,692 | 141,692 | 141,416 | 141,416 |
| 4 | 141,792 | 141,792 | 141,516 | 141,516 |

A separate [160 pairs of socket runs](https://raw.githubusercontent.com/wiki/garacil/paslang/p752-echo.csv)
alternated which Paslang build ran first. The two medians were
246.488 ms before and 246.887 ms after. The median of
the paired changes was -0.058 ms. A percentile interval from
10,000 bootstrap resamples of the pairs ran from -0.772 to
2.703 ms at 95%. These pairs did not resolve a change in echo time.

## Where the descent spends its time

We sampled user cycles every 45,001 cycles across threads, stopping at
the gap before collection. Each row describes one separate diagnostic
run on one CPU. Kernel time, including page faults, falls outside these
samples. A zero means the sampler saw no cycles in that category.
The walk includes map lookup and pointer adjustment. The body counts
samples in the recursive functions up to the barrier.

| Recursion | Build | Recursive body | Copies | Walk | Growth and other |
| --- | --- | ---: | ---: | ---: | ---: |
| Narrow | Historical | 8.8% | 5.2% | 85.7% | 0.2% |
| Narrow | Previous | 27.9% | 8.4% | 63.5% | 0.3% |
| Narrow | Current | 88.7% | 0.8% | 10.5% | 0.0% |
| Alternating | Historical | 5.8% | 3.3% | 90.7% | 0.2% |
| Alternating | Previous | 23.9% | 8.9% | 67.0% | 0.2% |
| Alternating | Current | 81.9% | 0.9% | 17.2% | 0.0% |
| Wide | Historical | 32.6% | 32.9% | 34.4% | 0.2% |
| Wide | Previous | 35.7% | 37.1% | 26.7% | 0.4% |
| Wide | Current | 98.3% | 0.6% | 0.6% | 0.6% |

On amd64 the narrow Paslang frame still occupies 48 bytes, including
the return address. Go needs 40. Rust can keep the narrow frame at a
fixed address and writes the wide array with vector stores. The main
saving in Paslang comes from avoiding intermediate moves. The scheduler
also reserves signal stacks for its initial workers together. Its
syscall return path reads a GC generation on a separate cache line
from the allocation counter. The system monitor note also has its
own cache line, away from the socket wait count.
