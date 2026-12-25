# N-body, Mandelbrot, spectral norm and FASTA

[All benchmarks](Benchmarks) · [Performance grid](Performance-grid) · [Measured compiler](https://github.com/garacil/paslang/commit/80561925bd8085c44c19cfe7c18e2571e9b86093)

On 25 December 2026, Paslang with explicit SIMD had the lowest median
in all four workloads in both series. The table shows median elapsed
time in **milliseconds** over 24 runs per cell on one logical CPU.
All four programs produced identical output byte for byte.

| Workload and input | Paslang (explicit SIMD) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **168.44** | 406.98 | 253.70 | 328.08 |
| Mandelbrot, 3,200 × 3,200 | **256.16** | 692.70 | 717.98 | 689.21 |
| Spectral norm, n = 2,200 | **67.44** | 265.94 | 261.47 | 261.21 |
| FASTA, n = 2,500,000 | **132.60** | 359.64 | 331.42 | 359.39 |

The Paslang program uses hand-written AVX2 assembly for N-body and
`V256` operations for the other three workloads. C, Rust and Go use
scalar source. Rust generated packed instructions for N-body. The
original scalar Paslang program won none of the four workloads.

[All 384 timings with explicit SIMD in Paslang](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-ryzen9.csv) · [All 192 scalar control timings](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-scalar-ryzen9.csv)

## First series

Each cell gives the median of 12 runs in milliseconds. Lower is better.

| Workload and input | Paslang (explicit SIMD) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **166.93** | 425.99 | 253.06 | 325.98 |
| Mandelbrot, 3,200 × 3,200 | **256.16** | 695.43 | 730.74 | 683.63 |
| Spectral norm, n = 2,200 | **66.49** | 265.07 | 264.82 | 261.70 |
| FASTA, n = 2,500,000 | **142.70** | 365.64 | 330.83 | 356.36 |

## Reverse series

We ran the same four binaries again with the sequence of rounds reversed.

| Workload and input | Paslang (explicit SIMD) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **168.45** | 406.13 | 257.87 | 328.23 |
| Mandelbrot, 3,200 × 3,200 | **257.01** | 692.70 | 712.83 | 702.23 |
| Spectral norm, n = 2,200 | **71.23** | 267.79 | 261.08 | 259.22 |
| FASTA, n = 2,500,000 | **127.94** | 359.21 | 338.08 | 362.14 |

## Scalar control

We kept the same compiler, inputs and timing method and replaced the
Paslang SIMD program with the original scalar source. The other three
binaries were identical. Each cell gives the median of a fresh 12 runs
in milliseconds. We kept these results separate from the two SIMD series.

| Workload and input | Paslang (scalar) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | 958.75 | 426.18 | **257.94** | 326.26 |
| Mandelbrot, 3,200 × 3,200 | 1,971.70 | 704.28 | 712.56 | **696.39** |
| Spectral norm, n = 2,200 | 360.08 | 266.04 | 261.41 | **259.33** |
| FASTA, n = 2,500,000 | 482.25 | 360.44 | **331.49** | 360.59 |

## Variation

The middle half of Paslang timings is shown below in milliseconds.
We calculated the quartiles for each series separately using Python's
`statistics.quantiles` with its default exclusive method. All runs
contribute to the medians, including slow runs.

| Workload | SIMD first | SIMD reverse | Scalar |
|---|---:|---:|---:|
| N-body | 166.35–168.48 | 168.15–168.55 | 880.17–1064.47 |
| Mandelbrot | 250.97–264.12 | 249.79–262.93 | 1968.97–1977.03 |
| Spectral norm | 66.26–93.91 | 66.37–97.44 | 309.23–506.68 |
| FASTA | 109.45–158.92 | 110.65–158.88 | 472.38–515.27 |

## Method

The host was an AMD Ryzen 9 5950X running Linux 7.3.8. We ran one program
at a time on logical CPU 14 with one computation thread. The desktop
remained active. We set `GOMAXPROCS=1` for Go. Each timing starts immediately
before launching a new process and ends when it exits. It includes
startup and output to `/dev/null`. We checked the output before timing.

| Compiler | Options |
|---|---|
| Paslang [80561925](https://github.com/garacil/paslang/commit/80561925bd8085c44c19cfe7c18e2571e9b86093) | `-cpu native -tune native` |
| Go 1.27.5 | `GOAMD64=v3`, `GOEXPERIMENT=nodwarf5` |
| Rust 1.100.1 | `-C opt-level=3 -C target-cpu=native` |
| GCC 16.2.1 | `-O3 -march=native -ffp-contract=off -fno-math-errno` |

In each round we ran all four programs for each workload in table
order. We repeated this cycle of program orders three times per series.
Each language occupied each position three times. The scalar control
used the first sequence.

| Cycle step | First series | Reverse series |
|---:|---|---|
| 1 | C, Rust, Paslang, Go | Paslang, C, Go, Rust |
| 2 | Rust, Go, C, Paslang | Go, Paslang, Rust, C |
| 3 | Go, Paslang, Rust, C | Rust, Go, C, Paslang |
| 4 | Paslang, C, Go, Rust | C, Rust, Paslang, Go |

To reproduce the first table from the CSV, group the 384 rows by
`case` and `language`. Sort each group by `ms` and average the 12th
and 13th values. Round only the final result. For a single series,
filter on `series` first and average the 6th and 7th values.

## What the Paslang program does

* **N-body** computes the distances between five bodies in groups of
  four, four and two pairs. It applies the velocity updates in their
  original order and advances positions after all ten pairs.
* **Mandelbrot** processes four pixels at a time for up to 50 iterations.
  A mask remembers which pixels have escaped.
* **Spectral norm** computes four rows at a time. Each row accumulates
  terms from left to right. At this input size, the integer values in
  the denominator are exactly representable in binary64.
* **FASTA** starts at seed 42, draws the same sequence of random values,
  compares each draw with several cumulative thresholds at once and
  buffers the output in lines of up to 60 bases.

## Output verification

We checked the small inputs against the reference hashes in the test
harness. We compared the complete output of all four languages byte
for byte at both sizes. All three series produced the values below.

| Workload | Input | Bytes | SHA-256 of standard output |
|---|---:|---:|---|
| nbody | 1,000 | 26 | `76de83d6d51a74f82828547423f516e7815cfe8cfea6290a2831aa173f806de7` |
| nbody | 5,000,000 | 26 | `a209785651d3f855b56ffcac6bce1eda49dff67124f34418aedd4ddb91c384c8` |
| mandelbrot | 200 | 5,011 | `97610473750700638fc63d13cfa49d339b67c18e7f26b3f9c9acb61e746472d5` |
| mandelbrot | 3,200 | 1,280,013 | `049a08049366e0431db31d02d18bda889e1ae2c8d5527b9e24efefa54e58f5f0` |
| spectralnorm | 100 | 12 | `a95e11fa07f7b196ef488e73f67afbbbc16cf6a2c6de5f8d54ea49821fe604e6` |
| spectralnorm | 2,200 | 12 | `a1c719a1eb113f34314469d275635aa2dbdc6aa02020cd8a6aa4503813e8528f` |
| fasta | 1,000 | 10,245 | `62d1e8d0df7938d2aefda9a37887e0389231ea72c099c29a51afb6edca1bdc73` |
| fasta | 2,500,000 | 25,416,745 | `e3600e481ef68b6cd9ac155f93f40ff06a4094128f62895eb37b28ebad7cab72` |

## Program identity

| Program | SHA-256 of source |
|---|---|
| C | `9eb899df673761f982eb6dfbdb9fe7829bf8c0145677f2c0aaa9bf42b268dc3d` |
| Rust | `daad12bc6112bdf98c4b3ea508f34ea91acc24310d4a602865fac6690737a97e` |
| Go | `da08f67a65fbc7a2d77b56802ecc6c782af5f069228360feeb55d67bed6ed350` |
| Paslang SIMD | `3a2f718950922991885a566aac20eb0fb6a89b3c4f15333f8f09d16fb0c3fe57` |
| Paslang scalar | `72857ae0d72ef54d2dc0795096b92ec875348979ba1e4f3bf856889bac317315` |

| Program | SHA-256 of executable |
|---|---|
| C | `6fbb5ba45d75a28278e564def54eacdd84051fcc11a40ed0a24bcaa46fdbabbd` |
| Rust | `ad80161322103b206ab3b487d00f74ab9884e46908ad885a840a1e6c292380b3` |
| Go | `feb5c32a6407e01cff291184a0d081eca3497c0683f136c2d8077530759dbb88` |
| Paslang SIMD | `a010fe9e1110e4b8341d99548ca16457cb853dd8f567e10de9a31a85fb131565` |
| Paslang scalar | `fc16c743979c2861b937081fcd6e4805680ca15030835226d98b35b325f79bd1` |
