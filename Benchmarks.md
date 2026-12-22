# Benchmark comparisons

_[Home](Home) · [Installation](Installation) · [Harness](Benchmark-Harness) · [Frozen 1.2.405 results](Benchmark-Results-P525-405)_

The [Ryzen 9 5950X comparisons](Benchmarks-Ryzen-5950X) cover measurements
from December 16–22, 2026. Paslang wrote 200,000 flat JSON objects in
53.65 ms, Rust in 86.18 ms and Go in 265.42 ms. The tables include
peak memory, all 96 short-copy layouts in CSV, vector loops, rotations,
file reads and parallel dispatch. Paslang recorded the lowest median in
[59 of 59 selected rows](Performance-grid), including 0.972 µs of
overhead for a [16-worker loop](Benchmarks-Ryzen-5950X#parallel-work).
In the [read and UDP tests](Benchmarks-Ryzen-5950X#short-system-calls-p830), Paslang had the lowest median
in both orders. It read 4 KiB from cache in **762.246 ns** and handled
8,192 UDP datagrams on one CPU in **34.005 ms**. Direct reads were
effectively tied with Rust at about **15.35 µs**.
The [16-byte optional C call](Benchmarks-Ryzen-5950X#full-sqlite-queries-on-the-ryzen-9-5950x-p873)
took 2.836 ns in Paslang, 3.022 ns in Rust and 70.409 ns in Go.
The [256 SQLite queries](Benchmarks-Ryzen-5950X#full-sqlite-queries-on-the-ryzen-9-5950x-p873)
took 89.861 ms in Paslang, 90.771 ms in Rust and 91.801 ms in Go.
For [one line over 1 MiB and 63 short lines](Benchmarks-Ryzen-5950X#reading-an-oversized-line),
Paslang took 1.362 ms, Rust 1.467 ms and Go 1.614 ms. Paslang also
had the lowest median peak resident memory at 1,692 KiB.

Replacing [eight million closures](Benchmarks-Ryzen-5950X#retained-closures)
took 33.565 ms in Paslang, 97.279 ms in Rust and 198.804 ms in Go.
Keeping 32,768 short lines in closures took 1.768 ms, 4.503 ms and
4.079 ms, respectively. Paslang also had the lowest elapsed time and
peak memory for [deep recursion and many recursive tasks](Benchmarks-Ryzen-5950X#recursive-calls)
on one and 32 CPUs. Go incurred the fewest minor faults.

Paslang read [32,768 short requests into record fields](Benchmarks-Ryzen-5950X#private-input-records)
in 1.765 ms, Rust in 3.204 ms and Go in 3.603 ms. Reading 4,096 long
lines from a file took 7.593 ms in Paslang, 15.556 ms in Rust and
29.834 ms in Go. Paslang used 1,692 KiB of peak resident memory for
both inputs, the least of the three.

For [4,096 owned string copies](Benchmarks-Ryzen-5950X#copying-long-strings),
Paslang took 3.042 ms, Rust 3.476 ms and Go 5.535 ms.
With [explicit buffer reuse](Benchmarks-Ryzen-5950X#explicit-buffer-reuse),
the times were 2.054 ms for Paslang, 2.851 ms for Go and 3.163 ms for Rust.
[Keeping the last 64 copies](Benchmarks-Ryzen-5950X#retaining-the-last-64-strings)
took 2.612 ms in Paslang, 3.693 ms in Rust and 5.506 ms in Go.
[Keeping all 4,096 copies](Benchmarks-Ryzen-5950X#retaining-all-string-copies)
took 7.325 ms in Paslang, 9.838 ms in Go and 29.959 ms in Rust with
the host page policy.
The [embedded text program](Benchmarks-Ryzen-5950X#embedded-text)
finished in 15.058 ms, compared with 40.990 ms for Rust and 41.628 ms
for Go. The loop took 13.428 ms against 38.883 ms and 39.234 ms respectively.
[Measurement data](Benchmarks-Ryzen-5950X#checking-the-results)

[Where paslang is faster](Performance-grid) compares paslang, Go and Rust by workload, CPU count and ownership mode. The grid includes the December 2026 measurements and a coverage table for all 47 benchmark programs. [Harness and reproduction instructions](Benchmark-Harness)

[Integer reductions](Performance-grid#integer-reductions) compares XOR loops and array sums in paslang, Go and Rust. A separate Rust formula shows what changes when the programmer calculates XOR directly from the endpoints. [20 rounds in CSV](https://github.com/garacil/paslang/blob/8db8ae263b16f71c2d04251cf61398965bbaf560/scripts/bench/reductions/samples.csv) · [Verify the medians and quartiles](https://github.com/garacil/paslang/blob/8db8ae263b16f71c2d04251cf61398965bbaf560/scripts/bench/reductions/README.md#check-the-published-numbers)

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
