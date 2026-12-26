# Benchmark comparisons

_[Home](Home) · [Installation](Installation) · [Harness](Benchmark-Harness) · [Frozen 1.2.405 results](Benchmark-Results-P525-405)_

On **23 December 2026**, Paslang had the lowest median in **96 of 96
comparisons** in each of two series on an AMD Ryzen 9 5950X.
We ran Paslang, Go 1.27.5 and Rust 1.100.1 on Linux 7.3.8. [Measured revision](https://github.com/garacil/paslang/commit/9064440ab433af5da00aec2688758b5f29fabae6).

[Concurrent allocation bursts with C, Go and Rust](Allocation-bursts) · [14.00 ms on four Ryzen 9 cores](Allocation-bursts#elapsed-time-and-pauses)

[Shared memory timings and round-trip latency](Shared-memory) · [Anonymous memory and mapping costs](Shared-memory#anonymous-memory-with-two-views)

[New dispatch measurements for active and parked workers](Parallel-dispatch)

[All 96 results](Performance-grid) · [How to reproduce them](Ryzen-9-reproduction) · [Individual rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) · [Earlier Ryzen 9 measurements](Benchmarks-Ryzen-5950X)

## Numeric benchmarks on the Ryzen 9 5950X

On 25 December 2026, Paslang had the lowest median in all four tests
in both series with **scalar source in every language**. The compiler
generated vector instructions for the original Paslang loops.
We used one calculation thread on CPU 14. The table gives elapsed
**milliseconds** over 24 runs per cell, including process startup and
output. We verified all four outputs byte for byte before timing.

| Workload and input | Paslang (scalar source) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **194.12** | 405.45 | 252.25 | 322.47 |
| Mandelbrot, 3,200 × 3,200 | **193.20** | 686.41 | 706.77 | 681.97 |
| Spectral norm, n = 2,200 | **172.55** | 263.16 | 258.93 | 258.78 |
| FASTA, n = 2,500,000 | **205.12** | 358.04 | 329.66 | 355.76 |

[Programs and runner](https://github.com/garacil/paslang/tree/main/scripts/bench/numeric) · [Both series and checks](https://github.com/garacil/paslang/wiki/Numeric-benchmarks) · [384 individual timings](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-final-ryzen9.csv)

**Earlier compiler with explicit SIMD**

The following comparison used the same inputs and a different Paslang
program on the [earlier compiler](https://github.com/garacil/paslang/commit/80561925bd8085c44c19cfe7c18e2571e9b86093).
It used hand-written AVX2 assembly for N-body and `V256` operations for
the other tests. The other three languages used scalar source.

| Workload and input | Paslang (explicit SIMD) | Go | Rust | C (GCC) |
|---|---:|---:|---:|---:|
| N-body, 5,000,000 steps | **168.44** | 406.98 | 253.70 | 328.08 |
| Mandelbrot, 3,200 × 3,200 | **256.16** | 692.70 | 717.98 | 689.21 |
| Spectral norm, n = 2,200 | **67.44** | 265.94 | 261.47 | 261.21 |
| FASTA, n = 2,500,000 | **132.60** | 359.64 | 331.42 | 359.39 |

[384 timings with explicit SIMD](https://raw.githubusercontent.com/wiki/garacil/paslang/numeric-ryzen9.csv) · [Earlier scalar control](https://github.com/garacil/paslang/wiki/Numeric-benchmarks#scalar-control)

Both comparisons are separate from the 96 results above.

## Earlier hash measurements

<!-- P548407 results navigation -->
[UInt32 hash results for 1.2.407](Benchmark-Results-P548-407) · [Exact raw JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/benchmark-results-p548-407.json).
Forty alternating pairs and five RSS samples per side; strict Go verdict: 3 PASS / 7 FAIL.
Raw SHA-256: `c178141c3dea28251fb0fed57e574ecbca12c828334db25f6668a8927a4d36d5`.
<!-- End P548407 results navigation -->

## Historical Go measurements

These are September 2026 results for pairs that did the same work and printed the same result. The run records list paslangc 1.0.147 and Go 1.27.1 on an AMD Ryzen 9 5950X (16 cores, 32 threads, 32 GB), Arch Linux with kernel 7.2.6. They describe that toolchain and machine.

## Method

The median of a few runs of each program moves by up to ten per cent from one batch to the next on a machine that runs anything else (a desktop, a clock the governor scales), more than the gaps it has to judge. So each pair is run in forty rounds, the two programs alternating which runs first, and the ratio of each round is taken (paslang's time over Go's). The table gives the median of those ratios and the middle half of them: below 1.00 paslang is faster. Memory is the peak resident set of the median of five runs.

## The language's words

| Benchmark | What it does | Go s | paslang s | paslang over Go | Middle half | Go MB | paslang MB |
|---|---|---|---|---|---|---|---|
| [`b4chan`](https://github.com/garacil/paslang/blob/main/scripts/bench/b4chan.paslang) | a million round trips between two routines over two channels | 0.2355 | 0.0744 | **0.312** | 0.288 to 0.337 | 12 | 12 |
| [`b5map`](https://github.com/garacil/paslang/blob/main/scripts/bench/b5map.paslang) | a million integer keys put into a map and read back | 0.1162 | 0.0886 | **0.793** | 0.708 to 0.882 | 54 | 50 |
| [`b7narrow`](https://github.com/garacil/paslang/blob/main/scripts/bench/b7narrow.paslang) | 64 MiB of `Byte` filled and summed through narrow integer types | 0.2672 | 0.2122 | **0.796** | 0.781 to 0.802 | 72 | 68 |
| [`b8ptr`](https://github.com/garacil/paslang/blob/main/scripts/bench/b8ptr.paslang) | 32 MiB written byte by byte through pointers, then walked | 0.0766 | 0.0673 | **0.886** | 0.874 to 0.906 | 54 | 51 |
| [`b3spawn`](https://github.com/garacil/paslang/blob/main/scripts/bench/b3spawn.paslang) | 100,000 routines started, each taking a mutex once, joined by a waitgroup | 0.0294 | 0.0267 | **0.903** | 0.826 to 1.024 | 25 | 18 |
| [`b6smap`](https://github.com/garacil/paslang/blob/main/scripts/bench/b6smap.paslang) | a million string keys put into a map and read back | 0.2693 | 0.2477 | **0.915** | 0.879 to 0.978 | 124 | 115 |
| [`b2str`](https://github.com/garacil/paslang/blob/main/scripts/bench/b2str.paslang) | three million strings built with `+` and `IntToStr` | 0.0830 | 0.0777 | **0.937** | 0.919 to 0.955 | 14 | 12 |
| [`b11tree`](https://github.com/garacil/paslang/blob/main/scripts/bench/b11tree.paslang) | an ordered tree of a million keys in scrambled order, looked up, then walked in order | 0.2393 | 0.2237 | **0.945** | 0.852 to 0.987 | 47 | 29 |
| [`b1loop`](https://github.com/garacil/paslang/blob/main/scripts/bench/b1loop.paslang) | a billion passes of integer arithmetic in a `while` loop | 0.6517 | 0.6483 | **0.998** | 0.985 to 1.004 | 12 | 12 |
| [`b10rot`](https://github.com/garacil/paslang/blob/main/scripts/bench/b10rot.paslang) | 100 million numbers of xoshiro256** summed: rotations, shifts and xors | 0.0676 | 0.0681 | **1.006** | 0.998 to 1.019 | 12 | 13 |
| [`b9hash`](https://github.com/garacil/paslang/blob/main/scripts/bench/b9hash.paslang) | SHA-256 of 1 MiB 64 times and CRC-32C of it 256 times, on the processor's instructions | 0.0407 | 0.0412 | **1.014** | 0.991 to 1.045 | 12 | 12 |

Nine pairs are under Go's time. `b9hash` and `b10rot` are at it: the middle half of their rounds lies on both sides of 1.00 (b9hash's SHA-256 alone is at 0.98 of Go's time and its CRC-32C at 1.04). The ordered tree has no counterpart in Go's library; its twin is the same B+ tree written in Go.

## The servers

Each server (`examples/`) against its Go twin (`scripts/bench/servers/`, on `net/http` and `net`), both run as `-selftest n`: `n` clients inside the same process, every answer checked. Wall time and peak memory, the median of five runs.

| Server | Clients | Go s | paslang s | paslang over Go | Go MB | paslang MB |
|---|---|---|---|---|---|---|
| `httpd` | 2000 | 0.114 | 0.099 | **0.87** | 58 | 21 |
| `httpd` | 10000 | 2.194 | 1.240 | **0.57** | 163 | 110 |
| `dnsd` | 2000 | 0.086 | 0.071 | **0.82** | 29 | 18 |
| `dnsd` | 5000 | 0.106 | 0.107 | **1.01** | 43 | 29 |
| `termd` | 2000 | 0.110 | 0.111 | **1.01** | 54 | 25 |
| `termd` | 10000 | 2.197 | 1.210 | **0.55** | 149 | 107 |

- **httpd**: HTTP/1.1 with keep-alive, a routine per connection; each client makes three `GET /hello` on one connection. Go: `net/http`.
- **dnsd**: A records over UDP from a table; each client asks for its own name. Go: `net` with the same messages.
- **termd**: a line protocol over TCP, a session routine and a writer routine per connection; each client reads the greeting, runs four commands and quits. Go: `net` with `bufio`.

With 10,000 clients at once the kernel's SYN backlog (2048 by default) fills; a server that speaks first then needs clients that read its greeting with a deadline and connect again, as both twins' clients do.

## Running them

```
make bench BENCH_GO_NATIVE_LEVEL=v3        # after host/OS ISA review
make bench-rounds BENCH_GO_NATIVE_LEVEL=v3 # forty alternating rounds
make bench-servers   # the server pairs
```

Use the highest reviewed Go level for your host instead of assuming v3. Rust uses make bench-rust and make bench-rust-rounds with the explicit target/sysroot/provider configuration in [the harness instructions](Benchmark-Harness). Results go to `build/bench/` as JSON.
