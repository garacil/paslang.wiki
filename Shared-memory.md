# Shared memory between Linux processes

[Anonymous memory and mapping costs](#anonymous-memory-with-two-views) · [Round-trip latency](#round-trip-latency)

On 24 December 2026 we ran 36 rounds in balanced language order on
a Ryzen 9 5950X with Linux 7.3.8, Go 1.27.5 and Rust 1.100.1.
Paslang had the lowest median time per operation in **44 of 44** cases.
Of the 15 round-trip latency percentiles, paslang won **11** outright
and tied for first in **4**.
These 4,752 measurements are separate from the earlier 96 comparisons.
Times are in nanoseconds. **Bold** marks the lowest unrounded median.

The elapsed time per operation includes all participating workers.
Each snapshot operation is one publication or a successful consistent
read. Readers can accept the same version more than once. Each round
trip requires the receiver to sum the entire record and acknowledge it
before the next write. Percentiles use individual round trips within
each run. Saving a sample contributes to the elapsed time but lies
outside the individual sample.

The first eight workers run on logical CPUs 8 through 15, one per
physical core on the second L3 cache. Larger cases use both caches
and both hardware threads per core. Two readers share CPU 23 with
33 workers. Background activity can affect the measurements.
For sequential and random writes of 256 bytes or more, paslang asks Linux to
populate writable page tables after starting the timer. Go and Rust
fault pages on demand. The raw CSV includes start skew, retries, CPU time, the sum of peak
resident sizes, minor and major faults and payload throughput. Shared
pages may contribute to several resident sizes.

The six execution orders reduce order effects. A small difference in
medians does not imply a repeatable advantage in every run.
For elapsed time, paslang beat Go in all 36 rounds of every case.
Against Rust it won every round in 29 cases and at least
20 of 36 rounds in each of the others.

## Elapsed time per operation

For snapshots, W and R indicate the number of writers and readers.

| Operation | Bytes | Processes | Paslang | Go | Rust |
|---|---:|---:|---:|---:|---:|
| Sequential read | 8 | 1 | **0.310** | 2.110 | 2.287 |
| Sequential write | 8 | 1 | **0.388** | 2.187 | 2.507 |
| Random read | 8 | 1 | **2.024** | 3.866 | 3.244 |
| Random write | 8 | 1 | **1.583** | 2.515 | 2.562 |
| Round trip | 8 | 2 | **129.06** | 222.87 | 142.97 |
| Snapshot (1 W, 1 R) | 8 | 2 | **1.503** | 6.809 | 3.237 |
| Snapshot (1 W, 32 R) | 8 | 33 | **1.258** | 3.057 | 2.691 |
| Snapshot (8 W, 24 R) | 8 | 32 | **0.504** | 1.147 | 1.001 |
| Sequential read | 64 | 1 | **0.962** | 6.539 | 4.855 |
| Sequential write | 64 | 1 | **1.769** | 5.048 | 3.406 |
| Random read | 64 | 1 | **1.964** | 9.342 | 4.885 |
| Random write | 64 | 1 | **2.453** | 5.337 | 3.481 |
| Round trip | 64 | 2 | **131.22** | 195.41 | 142.23 |
| Snapshot (1 W, 1 R) | 64 | 2 | **2.952** | 45.029 | 6.135 |
| Snapshot (1 W, 32 R) | 64 | 33 | **0.582** | 24.830 | 6.164 |
| Snapshot (8 W, 24 R) | 64 | 32 | **0.384** | 4.330 | 2.166 |
| Sequential read | 256 | 1 | **3.801** | 22.650 | 6.107 |
| Sequential write | 256 | 1 | **5.633** | 15.474 | 6.920 |
| Random read | 256 | 1 | **6.183** | 29.196 | 7.202 |
| Random write | 256 | 1 | **6.890** | 15.533 | 8.233 |
| Round trip | 256 | 2 | **167.21** | 236.88 | 182.72 |
| Snapshot (1 W, 1 R) | 256 | 2 | **6.874** | 91.339 | 15.565 |
| Snapshot (1 W, 32 R) | 256 | 33 | **1.989** | 27.518 | 11.940 |
| Snapshot (8 W, 24 R) | 256 | 32 | **6.665** | 10.508 | 9.226 |
| Sequential read | 4096 | 1 | **61.12** | 330.13 | 63.21 |
| Sequential write | 4096 | 1 | **88.59** | 211.85 | 97.82 |
| Random read | 4096 | 1 | **66.36** | 335.16 | 75.41 |
| Random write | 4096 | 1 | **96.55** | 222.20 | 110.63 |
| Round trip | 4096 | 2 | **344.00** | 1,063.12 | 372.80 |
| Snapshot (1 W, 1 R) | 4096 | 2 | **126.09** | 1,194.69 | 131.27 |
| Snapshot (1 W, 32 R) | 4096 | 33 | **43.36** | 148.35 | 49.85 |
| Snapshot (8 W, 24 R) | 4096 | 32 | **99.14** | 116.88 | 104.75 |
| Sequential read | 65536 | 1 | **948.37** | 5,186.06 | 998.43 |
| Sequential write | 65536 | 1 | **1,419.30** | 3,272.47 | 1,582.61 |
| Random read | 65536 | 1 | **947.64** | 5,175.83 | 961.29 |
| Random write | 65536 | 1 | **1,410.48** | 3,283.02 | 1,604.53 |
| Round trip | 65536 | 2 | **3,196.79** | 9,139.18 | 3,271.81 |
| Snapshot (1 W, 1 R) | 65536 | 2 | **1,463.32** | 11,650.85 | 1,837.64 |
| Snapshot (1 W, 32 R) | 65536 | 33 | **583.94** | 1,590.84 | 626.43 |
| Snapshot (8 W, 24 R) | 65536 | 32 | **1,400.19** | 1,788.19 | 1,432.88 |
| Atomic addition | 8 | 1 | **2.241** | 2.333 | 2.261 |
| Atomic addition | 8 | 8 | **4.479** | 12.470 | 12.756 |
| Compare and swap | 8 | 1 | **2.681** | 2.740 | 2.719 |
| Compare and swap | 8 | 8 | **3.613** | 47.293 | 59.309 |

## Round-trip latency

Each entry is the median of 36 within-run percentiles. The p99.9
for a 65,536-byte record uses 4,096 exchanges per run, so a few
interruptions can move it appreciably.

| Operation | Bytes | Processes | Paslang | Go | Rust |
|---|---:|---:|---:|---:|---:|
| p50 | 8 | 2 | **100.00** | 170.00 | **100.00** |
| p99 | 8 | 2 | **110.00** | 180.00 | 150.00 |
| p99.9 | 8 | 2 | **225.00** | 635.00 | 270.00 |
| p50 | 64 | 2 | **100.00** | 140.00 | **100.00** |
| p99 | 64 | 2 | **101.00** | 140.00 | 120.00 |
| p99.9 | 64 | 2 | **220.00** | 575.00 | 225.00 |
| p50 | 256 | 2 | **120.00** | 180.00 | 140.00 |
| p99 | 256 | 2 | **180.00** | **180.00** | 190.00 |
| p99.9 | 256 | 2 | **235.00** | 860.00 | **235.00** |
| p50 | 4096 | 2 | **310.00** | 980.00 | 330.00 |
| p99 | 4096 | 2 | **360.00** | 1,041.00 | 380.00 |
| p99.9 | 4096 | 2 | **390.00** | 7,305.50 | 510.00 |
| p50 | 65536 | 2 | **3,130.00** | 8,880.00 | 3,180.00 |
| p99 | 65536 | 2 | **3,320.00** | 14,875.00 | 3,515.00 |
| p99.9 | 65536 | 2 | **8,026.00** | 24,815.50 | 8,850.00 |

[Source and reproduction](https://github.com/garacil/paslang/tree/main/scripts/bench/shm) · [Raw samples](https://raw.githubusercontent.com/wiki/garacil/paslang/shm-ryzen9.csv)

## Variation between rounds

Pairing the same case in the same round gives 1,584 comparisons of
time per operation against each peer. Paslang was faster in 1,584
against Go and 1,491 against Rust. Rust was faster in the remaining
93. The closest split was the sequential 4 KiB read, with 20 rounds
for paslang and 16 for Rust. For the 64 KiB round trip the split
was 35 to 1. These counts describe the individual rounds behind the
medians above.

[Measured revision](https://github.com/garacil/paslang/commit/acde1db98b2afd6f3168faabe9d53b08f3b07615) · [Benchmark sources at this revision](https://github.com/garacil/paslang/tree/acde1db98b2afd6f3168faabe9d53b08f3b07615/scripts/bench/shm)

## Anonymous memory with two views

On 25 December 2026, the Ryzen 9 5950X ran 36 balanced rounds with Go
1.27.5 and Rust 1.100.1. Each cycle creates a fixed-size memfd, checks
and maps it twice, closes the descriptor, writes and sums the entire
buffer in each direction and unmaps both views. All three request
page population on the first view only. Both views belong to one
process. Times are **median microseconds per complete cycle**.

| Buffer | Paslang | Go | Rust |
|---|---:|---:|---:|
| 4 KiB | **24.41** | 26.17 | 26.61 |
| 64 KiB | **77.98** | 92.13 | 79.96 |
| 1 MiB | **919.19** | 1,079.65 | 922.82 |

Paslang led all three medians. At 1 MiB the margin over Rust was
0.39%, with a lower time in 30 of 36 rounds.

Each of the six execution orders ran six times on CPU 8. The 324
measurements used 4,096 cycles per run at 4 KiB, 1,024 at 64 KiB
and 64 at 1 MiB. Every run had to return the expected sum over both
directions. The following counts compare the times in each round.

| Buffer | Paslang faster than Go | Paslang faster than Rust |
|---|---:|---:|
| 4 KiB | 35/36 | 35/36 |
| 64 KiB | 36/36 | 32/36 |
| 1 MiB | 36/36 | 30/36 |

Use `SharedCreate(bytes)` in `passhm` to obtain a close-on-exec
descriptor. `SharedMap(fd, bytes)` borrows it and returns a pointer.
Call `paslinux.OsClose(fd)` once per owned descriptor. The view stays
valid until `SharedUnmap(p, bytes)` succeeds. Coordinate ownership and
exchange byte offsets because another process can map the buffer at
a different address. The functional checks exercise two independent
processes, including a peer that exits while the other still has a view.

[Manual](https://github.com/garacil/paslang/blob/main/docs/MANUAL.md#shared-memory-with-passhm) · [Measured revision](https://github.com/garacil/paslang/commit/80561925bd8085c44c19cfe7c18e2571e9b86093) · [Reproduction](https://github.com/garacil/paslang/tree/80561925bd8085c44c19cfe7c18e2571e9b86093/scripts/bench/memfd) · [Raw samples](https://raw.githubusercontent.com/wiki/garacil/paslang/memfd-ryzen9.csv)
