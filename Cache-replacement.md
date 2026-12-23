# Cache replacement on four cores

[Measured revision](https://github.com/garacil/paslang/commit/f104fd67c4ad3b71dc4377c845e733fec8181450) · [Programs and commands](https://github.com/garacil/paslang/tree/f104fd67c4ad3b71dc4377c845e733fec8181450/scripts/bench/gc) · [Measured rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p768-cache.csv) · [Performance grid](Performance-grid)

## Replacing a cache on Ryzen 9 (P768, 23 December 2026)

The three programs build and discard a cache of 3,072 entries twenty
times. Each entry is 16 KiB, with three short-lived buffers of the same
size. The program writes one byte per buffer and reads a byte chosen
by a second index. It reads all the retained entries before dropping
the cache. A run must return the sum 61,460. A 48 MiB logical cache can occupy
less resident memory when some of its pages have never been written.

The Paslang source is unchanged. Go may now inline `fresh`, and Rust
may optimize through the vector constructor. The earlier comparison
used `//go:noinline` and `black_box`. Those restrictions made the Go
time especially sensitive to the benchmark source. The earlier
programs and the previous Paslang compiler are available at
[f1ec3474](https://github.com/garacil/paslang/tree/f1ec34742474b6d4877bc5a2c39f480e08a2c257).

All four binaries ran on CPUs 0, 2, 4 and 6 of a Ryzen 9 5950X with
boost off, Linux 7.3.8 and transparent huge pages set to `always`.
We used native tuning for Paslang and Rust 1.100.1, and
`GOAMD64=v3` for Go 1.27.5. Paslang and Go used four processors.
The busy case adds four workers that compute until the cache work
finishes. Each series starts with an unmeasured round for each case,
then runs all 24 orders. The second series reverses the cases,
rounds and launch order. These medians cover 48 runs per cell.
The timed loop excludes startup and shutdown. Linux `wait4` reports
peak resident memory and minor faults over the entire process.

| Other workers | Metric | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | Time (ms) | 665.0 | **129.0** | 149.0 | 568.5 |
| 0 | Peak MiB | 210.5 | **45.7** | 97.6 | 50.2 |
| 0 | Minor faults | 192,508.0 | 40,763.0 | **17,324.5** | 248,913.0 |
| 4 | Time (ms) | 1,253.5 | **180.0** | 309.0 | 774.5 |
| 4 | Peak MiB | 212.0 | **45.5** | 99.2 | 50.4 |
| 4 | Minor faults | 227,056.5 | 40,779.0 | **13,642.0** | 248,851.0 |

Go puts the three temporary arrays on the stack and clears them.
Rust allocates zeroed vectors and drops each after the read.
Paslang can use a stack array for private, constant-length integer
buffers up to 32 KiB in simple leaf routines. For one store followed
by one read, when both indices are known to be in range, the read
returns the stored constant if the indices agree and zero otherwise.
This removes the three temporary buffers in this loop. It leaves all
cache allocations and the final pass over their contents intact.

With automatic pacing, the collector detects when at least 4 MiB
and half the surviving bytes are in pointer-free single-object spans
of two or more heap pages in the ordinary small size classes. It checks
for turnover after a quarter of the growth allowance. After at least
4 MiB of growth since the last full collection, the next trace can
reclaim old entries. It keeps a bounded range at the low end available
for reuse for up to four sweeps and coalesces cold spans for release.
This trades some page faults for a smaller resident set. The result
depends on how much of each buffer the program writes.

## Forward series

| Other workers | Metric | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | Time (ms) | 662.5 | **129.0** | 150.0 | 569.0 |
| 0 | Peak MiB | 211.0 | **45.7** | 97.4 | 50.2 |
| 0 | Minor faults | 187,091.5 | 40,763.0 | **16,696.5** | 248,912.5 |
| 4 | Time (ms) | 1,292.0 | **180.0** | 321.0 | 725.5 |
| 4 | Peak MiB | 204.6 | **45.5** | 99.6 | 50.4 |
| 4 | Minor faults | 226,466.0 | 40,779.0 | **13,642.0** | 248,851.0 |

## Reverse series

| Other workers | Metric | Previous | Paslang | Go | Rust |
| ---: | --- | ---: | ---: | ---: | ---: |
| 0 | Time (ms) | 674.0 | **129.0** | 149.0 | 566.5 |
| 0 | Peak MiB | 207.4 | **45.7** | 97.6 | 50.2 |
| 0 | Minor faults | 197,290.0 | 40,763.0 | **17,854.5** | 248,913.0 |
| 4 | Time (ms) | 1,229.0 | **180.0** | 300.5 | 780.5 |
| 4 | Peak MiB | 215.7 | **45.6** | 97.6 | 50.5 |
| 4 | Minor faults | 230,124.0 | 40,779.5 | **13,238.5** | 248,851.5 |

## Collector checks

Each cell gives a median across processes. The previous and current
Paslang binaries used the same sources for every control. With both
versions we read the collector statistics after the timed part of
`latefull` and printed the maximum pause in `nodes` as well. These
additional runs are separate from the cache timing series above.

| Workload | Measurement | Previous | Paslang | Go | Rust |
| --- | --- | ---: | ---: | ---: | ---: |
| Cache alone | Longest stop (ms) | 0.490 | 0.408 | — | — |
| Cache with workers | Longest stop (ms) | 1.249 | 1.582 | — | — |
| Node replacement | Time (ms) | 28.459 | 28.491 | 47.543 | 19.658 |
| Node replacement | Peak MiB | 5.523 | 5.516 | 10.043 | 5.873 |
| Node replacement | Longest stop (ms) | 0.907 | 0.834 | — | — |
| 100,000 parked | Time (ms) | 145.416 | 143.084 | 171.165 | — |
| 100,000 parked | Peak MiB | 138.299 | 138.295 | 270.562 | — |
| 100,000 parked | Longest stop (ms) | 0.059 | 0.059 | 0.015 | — |
| 16 deep handlers | Time (ms) | 359.477 | 361.809 | 372.982 | 3078.775 |
| 16 deep handlers | Peak MiB | 56.854 | 56.828 | 72.277 | 97.479 |
| 16 deep handlers | Longest stop (ms) | 1.608 | 1.599 | 0.115 | — |
| 64-bit writes | Time (ms) | 290.779 | 290.784 | 292.153 | 291.117 |
| 64-bit writes | Peak MiB | 1.652 | 1.652 | 5.521 | 2.191 |
| Byte writes | Time (ms) | 464.955 | 464.913 | 466.581 | 465.241 |
| Byte writes | Peak MiB | 1.619 | 1.652 | 5.527 | 2.223 |

The cache controls and parked case have 12 samples per program.
The others have eight. Each test also has a warm-up round. Nodes
uses the sum of 256 batches. The parked time covers seven forced
collections, which have no Rust equivalent. The deep case uses
16 handlers, 30,000 frames and 400,000 requests rounded to whole
batches. The two store cases measure whole processes on CPU 2.
Other cases use the four cores from the cache comparison.
A dash indicates an unavailable or inapplicable measurement.
The longest stop is the median of process maxima. For Paslang this
counts all stopped intervals of a cycle together. The deep case uses
only cycles seen in the timed loop. The other Paslang maxima include
startup except for the seven forced cycles in the parked case.

The first 12 busy runs showed a higher median maximum. We repeated
the measurement with 48 more processes per build. Here are all
60 runs per build together, with the original 12 retained above.

| Busy cache, median over 60 processes | Previous | Paslang |
| --- | ---: | ---: |
| Longest stop per process (ms) | 1.416 | 0.905 |
| Mean stop per cycle in each process (ms) | 0.303 | 0.274 |
| Total time stopped per process (ms) | 28.780 | 35.095 |

Shorter stops came with more collections and more cumulative stopped
time. Go had shorter pauses in the deep and parked controls. Rust
replaced small nodes faster. The cache results depend on the workload.

[Additional 48 pairs and warm-up](https://raw.githubusercontent.com/wiki/garacil/paslang/p768-pauses.csv)

[All controls, including warm-ups](https://raw.githubusercontent.com/wiki/garacil/paslang/p768-controls.csv)
