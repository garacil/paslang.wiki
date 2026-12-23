# Paslang, Go and Rust on the Ryzen 9 5950X

[Benchmark index](Benchmarks) · [Performance grid](Performance-grid) · [Reproduction guide](Benchmark-Harness)

On **23 December 2026**, Paslang had the lowest median in **96 of 96
comparisons** in each of two series on an AMD Ryzen 9 5950X.
We ran Paslang, Go 1.27.5 and Rust 1.100.1 on Linux 7.3.8. [Measured revision](https://github.com/garacil/paslang/commit/9064440ab433af5da00aec2688758b5f29fabae6).

[New dispatch measurements for active and parked workers](Parallel-dispatch)

[All 96 results](Performance-grid) · [How to reproduce them](Ryzen-9-reproduction) · [Individual rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) · [Earlier Ryzen 9 measurements](Benchmarks-Ryzen-5950X)

## Earlier measurements by compiler revision

Paslang took **53.650 ms** to write 200,000 flat JSON objects, against
86.177 ms in Rust and 265.422 ms in Go. It also had the lowest median
for all 96 short-copy layouts in two orders, and for rotations of
64 and 192 MiB. The results for floating-point loops depend on the
number of accumulators and the depth.

Paslang finished the four-worker string test in **4.062 ms** with the
host page policy and **5.819 ms** with transparent huge pages disabled.
A batch with [one oversized line](#reading-an-oversized-line) took
1.362 ms in Paslang, 1.467 ms in Rust and 1.614 ms in Go.

Replacing [eight million closures](#retained-closures)
took 33.565 ms in Paslang, 97.279 ms in Rust and 198.804 ms in Go.
Keeping 32,768 short lines in closures took 1.768 ms, 4.503 ms and
4.079 ms, respectively. Paslang also had the lowest elapsed time and
peak memory for [deep recursion and many recursive tasks](#recursive-calls)
on one and 32 CPUs. Go incurred the fewest minor faults.

Paslang read [32,768 short requests into record fields](#private-input-records)
in 1.765 ms, Rust in 3.204 ms and Go in 3.603 ms. Reading 4,096 long
lines from a file took 7.593 ms in Paslang, 15.556 ms in Rust and
29.834 ms in Go. Paslang used 1,692 KiB of peak resident memory for
both inputs, the least of the three.

In the [read and UDP tests](#short-system-calls-p830), Paslang had the lowest median
in both orders. It read 4 KiB from cache in **762.246 ns** and handled
8,192 UDP datagrams on one CPU in **34.005 ms**. Direct reads were
effectively tied with Rust at about **15.35 µs**.

With 16 active
workers, Paslang recorded the lowest median for both the last start
and the overhead through return. Rust had lower mean and 99th-percentile
overhead with a 200 µs pause and 100 µs per body.

All times below were measured on Linux amd64, December 16–22, 2026,
on the same 16-core, 32-thread AMD Ryzen 9 5950X with Go 1.27.5 and
Rust 1.100.1. Each test links to the source revision for that milestone.
The measurements span several paslang compiler builds. ARM64 under
QEMU supplied additional correctness checks. The older Ryzen 7 4800H
measurements have their own [table](Performance-grid).

Lower elapsed time is better. Unless otherwise marked, each value is
a median. A slash separates independent series in run order. Small
differences with overlapping quartiles can reverse on another run.

[December 19 medians and quartiles](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen-5950x-dec19.csv) · [All 320 JSON rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p638-json.csv)

## Retained closures

[P748 code and commands](https://github.com/garacil/paslang/blob/72c1e88a27de9ec6c9b0cfd5080e7e4054f4984d/scripts/bench/gc/README.md#retained-closures-on-the-ryzen-9-5950x-p748) · [All 1,040 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p748-closures.csv)

On December 22, each program replaced eight million closures in 64
slots. Every iteration called a different slot. In the input test,
the program called all 64 closures after reading each batch. The three
builds and the previous Paslang build printed identical checksums.
Both comparisons ran on CPU 10 with boost off, four warmups and
48 measured rounds per series. Each of the 24 orders occurred twice.
The second series reversed the rounds and the order within each round.
The times include startup and exit.

Median process times in milliseconds, forward / reverse

| Workload | Paslang | Previous (P868) | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 8 million replacements | 33.565 / 33.539 | 567.200 / 567.206 | 198.804 / 198.301 | 97.279 / 97.412 |
| 32,768 short lines in closures | 1.768 / 1.772 | 5.175 / 5.175 | 4.079 / 4.082 | 4.503 / 4.523 |

Peak resident memory in KiB / minor page faults, first series medians

| Workload | Paslang | Previous | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 8 million replacements | 1,692 / 47 | 6,184 / 2,201 | 8,298 / 737.5 | 2,288 / 83 |
| 32,768 short lines in closures | 1,692 / 49 | 3,864 / 1,084 | 7,808 / 144 | 2,268 / 85.5 |

The first-series middle halves for replacements were 33.529–33.672 ms
in Paslang, 96.795–98.201 in Rust and 198.381–199.450 in Go. For input
they were 1.763–1.793, 4.480–4.526 and 4.047–4.112 ms, respectively.
The intervals stayed separate when the run order reversed.

In the replacement loop, Go inlines the factory and allocates 40 bytes
per closure, including a code pointer. Rust increments two reference
counts and replaces a 32-byte boxed environment. It drops the old box
and calls through the table. The previous Paslang factory allocated
40 bytes and the caller used a locked block copy. The new loop keeps
the indirect call and the string sharing check. It uses 64 typed
32-byte environments and 64 code and link pairs in the caller's frame.
A copied or published closure keeps independent storage.

For the input test, Go allocates a 24-byte environment per line and
Rust boxes a three-word string. The previous Paslang loop allocates
both a cell and a scope box on every iteration. The new loop reads
into the private array and calls the consumer directly in the second
pass. It preserves the timing of the call and all input checks.

The separate heap control measured eight million stores of existing
callbacks at 34.199 / 34.201 ms against 37.538 / 37.531 ms for
pointers. Both use a 16-byte stride and the same pointer barrier.

## Recursive calls

[P870 code and commands](https://github.com/garacil/paslang/blob/a6dc9755d842ea8f3f30a04387c6e0230ea3a149/scripts/bench/stackgrow/README.md#recursive-frames-p870-21-december-2026) · [All 896 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p870-stackgrow.csv)

On December 21, `deep` descended one million calls twenty times
in a single task. In `many`, 2,000 tasks descended 20,000 calls each.
Rust used native threads and `black_box` to preserve recursion.
Go and Paslang used their own schedulers. All three kept the recursive
call. Paslang recovered the argument on return and reduced its frame
from 48 to 16 bytes. It led in elapsed time and peak resident memory
in both orders. Go had the fewest minor faults.

Each series compared four builds including the preceding Paslang
compiler (P869), with four warmups and 24 measured rounds, one per
order. The second series reversed the rounds and the order within
each round. Transparent huge pages were set to `always`, boost off.

Median elapsed time in milliseconds, forward / reverse

| Case | Previous | Paslang | Go | Rust |
|---|---:|---:|---:|---:|
| `deep`, one CPU | 200.440 / 198.119 | 78.787 / 79.621 | 184.532 / 184.946 | 185.407 / 184.227 |
| `many`, one CPU | 833.657 / 835.336 | 151.100 / 151.728 | 1790.053 / 1749.996 | 809.703 / 816.893 |
| `deep`, 32 CPUs | 201.243 / 201.564 | 80.127 / 83.600 | 176.363 / 177.794 | 198.730 / 199.169 |
| `many`, 32 CPUs | 110.322 / 110.740 | 33.085 / 30.625 | 120.397 / 121.414 | 151.171 / 152.330 |

Median peak resident memory in KiB, forward / reverse

| Case | Previous | Paslang | Go | Rust |
|---|---:|---:|---:|---:|
| `deep`, one CPU | 81008 / 81008 | 31092 / 31092 | 60972 / 61996 | 33716 / 33524 |
| `many`, one CPU | 54912 / 57600 | 7296 / 6912 | 9770 / 9764 | 52144 / 52158 |
| `deep`, 32 CPUs | 81076 / 81076 | 31160 / 31160 | 63930 / 63100 | 33364 / 33280 |
| `many`, 32 CPUs | 136192 / 136192 | 23680 / 23168 | 38486 / 38608 | 55994 / 57046 |

Median minor page faults, forward / reverse

| Case | Previous | Paslang | Go | Rust |
|---|---:|---:|---:|---:|
| `deep`, one CPU | 2904 / 2904 | 2167 / 2167 | 159 / 160 | 7897.5 / 7899.5 |
| `many`, one CPU | 13892.5 / 14575 | 1994.5 / 1915 | 130.5 / 131 | 316391 / 316398.5 |
| `deep`, 32 CPUs | 2921 / 2921 | 2184 / 2184 | 184.5 / 183.5 | 7898 / 7899 |
| `many`, 32 CPUs | 35147.5 / 35196.5 | 7199 / 6959 | 277.5 / 276 | 316372 / 316375 |

## Private input records

[P868 code and commands](https://github.com/garacil/paslang/blob/ca675c2aefdbfb722ac46ace046b0d37736fd3dc/scripts/bench/readplace/README.md#reusing-storage-for-private-input-records-p868) · [All 5,312 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p868-readplace.csv)

On December 22, the compiler reused input storage after proving that
a batch of 64 records stayed private. The reader ran on CPU 10 and
the pipe producer on CPU 12. Each main series had four warmups
and 72 measured rounds with all 24 orders three times, reversed
in the second series. Timings include process startup and exit.

| Input | Paslang | P870 | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 32,768 short lines | 1.765 / 1.767 | 3.079 / 3.080 | 3.603 / 3.535 | 3.204 / 3.182 |
| 4,096 long lines | 7.593 / 7.539 | 11.044 / 10.449 | 29.834 / 29.402 | 15.556 / 15.458 |
| Same long lines through a pipe | 8.437 / 8.376 | 11.891 / 11.601 | 31.848 / 31.395 | 16.502 / 16.352 |

First-series medians for peak resident memory in KiB / minor faults

| Input | Paslang | P870 | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Empty file | 1,692 / 41 | 1,692 / 40 | 3,572 / 97 | 2,286 / 81 |
| 64 short lines | 1,692 / 48 | 1,692 / 47 | 3,572 / 97 | 2,292 / 84 |
| 32,768 short lines | 1,692 / 49 | 2,836 / 677 | 7,788 / 136 | 2,288 / 85 |
| 4,096 long lines | 1,692 / 321 | 12,260 / 1,110 | 8,308 / 373 | 3,826 / 487 |
| Same long lines through a pipe | 1,692 / 321 | 12,256 / 1,109 | 8,308 / 376.5 | 3,826 / 488 |

The oversized control took 1.377 / 1.379 ms in Paslang. It incurred
370 minor faults in the first series, against 366 previously, 122 in
Go and 354 in Rust. Go still led the closure control at P868.
[The later closure comparison](#retained-closures) uses the same input.

## Writing JSON objects

[P638 code and commands](https://github.com/garacil/paslang/blob/5235b0c5709ad229ef149108d30ca417a9fe44bd/scripts/bench/jsonwriter/README.md)

Each program rotates twelve string values, checks for duplicate names
and invalid I-JSON strings, and produces an independent text including
the final line feed. One value contains quotes. The flat object takes
312 bytes. Grouping the same pairs under two names takes 334 bytes.
Every program produced identical bytes on all twelve rotations and
refused invalid names or values in the controls.

Paslang uses a persistent `TJsonWriter`, `Members` and `TakeText`.
Go uses `jsontext.Encoder` and Rust uses `serde_json` 1.0.157.
The two-pass Paslang control knows the shape in advance. It measures
escapes before sizing the destination and writing the text directly.
The library was faster in each case and used 36–40 KiB more than
that control. Compared with Rust, the native writer took **37.7% less
time** on flat objects and **12.6% less** on nested objects.

| 200,000 objects, ms | Paslang | Go | Rust | Two-pass |
| --- | ---: | ---: | ---: | ---: |
| Flat JSON, native | 53.650 | 265.422 | 86.177 | 136.663 |
| Nested JSON, native | 74.239 | 278.911 | 84.986 | 147.280 |
| Flat JSON, base | 55.133 | 267.464 | 85.305 | 136.244 |
| Nested JSON, base | 75.906 | 282.128 | 84.012 | 142.709 |

| Peak process RSS, KiB | Paslang | Go | Rust | Two-pass |
| --- | ---: | ---: | ---: | ---: |
| Flat JSON, native | 504 | 2184 | 2452 | 464 |
| Nested JSON, native | 504 | 2192 | 2436 | 464 |
| Flat JSON, base | 504 | 2188 | 2434 | 468 |
| Nested JSON, base | 504 | 2198 | 2438 | 468 |

CPU 10, one execution context per runtime. Each set of 40 rounds
rotated the four programs. Internal timers cover encoding, taking the
result and checking a byte and length. Separate runs measured peak
resident memory through process exit. Native uses the host CPU in
Paslang and Rust and v3 in Go. Base uses the portable amd64 target in
each language. The checksums were 77,495,995 and 82,101,552.
Escape-heavy text and longer fields spend more time on the general path.

## Scanning strings

[P860 code and commands](https://github.com/garacil/paslang/blob/fa92d0d72274447164b097bdc0b174bfd6ed3be7/scripts/bench/driver/README.md)

Each program made one million passes on CPU 4. The mixed list
contained 21 arguments, the grouped list had 24 and the odd-tail
test used 17. An empty string separates commands. A leading
dash scores one point and each additional source path scores two.
The three checksums are 9, 19 and 14 million. Timings cover the scan
of already loaded strings. Each input had 20 measured rotations.

| One million scans, ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Mixed arguments, index | 11.538 | 22.372 | 13.571 |
| Mixed arguments, cursor | 11.713 | 22.372 | 13.571 |
| Grouped arguments, index | 15.879 | 25.594 | 17.937 |
| Grouped arguments, cursor | 15.571 | 25.594 | 17.937 |
| Odd arguments, index | 10.816 | 20.081 | 13.901 |
| Odd arguments, cursor | 10.183 | 20.081 | 13.901 |

The compiler groups eight guarded first-byte tests. Both the indexed
loop and the typed cursor led on all three input sets. With the previous
compiler, the mixed case took 41.284 ms by index and 23.251 ms by cursor.

## Short disjoint copies

[P856 code and commands](https://github.com/garacil/paslang/blob/ba35938a80393b9172257ace6435f092dcb70399/scripts/bench/streamcopy/README.md)

Paslang recorded the lowest median for all 12 lengths at all eight
offset pairs in each order. The test writes a source byte, copies the
range, then reads the destination. One pair of buffers sits 18 pages
apart. Each sample has 1,048,576 passes. Each series has a warm-up and
eight measured rounds. The second series reverses the order.

| Aligned copies, ns/pass | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 1 byte | 2.141 / 2.146 | 4.279 / 4.299 | 3.905 / 3.901 |
| 33 bytes | 4.767 / 4.760 | 11.048 / 11.018 | 11.033 / 11.014 |
| 127 bytes | 4.367 / 4.730 | 11.150 / 11.130 | 10.999 / 11.022 |
| 128 bytes | 4.285 / 4.272 | 11.026 / 11.009 | 11.022 / 11.019 |
| 129 bytes | 4.764 / 4.759 | 12.336 / 12.313 | 12.238 / 12.184 |
| 256 bytes | 5.450 / 5.449 | 11.130 / 11.113 | 10.812 / 10.803 |
| 257 bytes | 5.563 / 5.573 | 12.486 / 12.405 | 11.119 / 11.095 |

A separate control used two allocations, 2,097,152 passes per sample
and 12 measured rounds. Paslang had the lowest median on all 12
layouts in each order. The first quartiles of the other programs
exceeded Paslang’s third quartile on 9 and 10 layouts respectively.
Long transfers and overlapping ranges have different costs. See
[buffer reuse and placement](#buffer-reuse-and-placement) below.

## Stack arrays and calls

[P861 code and commands](https://github.com/garacil/paslang/blob/01219bea693ad14f0fa40ce31909d6ea7c4e9c1b/scripts/bench/noinit/README.md)

One sample made 200,000 out-of-line calls with an array of 8,192
single-precision numbers. The local case clears the array. The scratch
case passes its address without reading the data. A local `{$noinit}`
array must be written before any read. The overwrite case writes the
first element, copies all 32 KiB and reads both ends. CPU 10, one warm-up
and 12 rounds in each order.

| Time per call, ns | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Forwarded global address | 1.801 / 1.765 | 3.591 / 3.616 | 1.784 / 1.766 |
| Zeroed local | 306.666 / 306.727 | 342.491 / 342.642 | 314.107 / 313.781 |
| Scratch address | 3.274 / 3.279 | 342.692 / 342.685 | 13.030 / 12.954 |
| Full overwrite | 618.483 / 618.458 | 998.137 / 998.257 | 632.158 / 632.630 |

The compiler can forward a global address with a tail jump. Paslang
and Rust exchanged places on that case and their first series had
overlapping quartiles. Paslang had the lowest median for each local
case in both orders.

## Rotating memory

[P862 code and commands](https://github.com/garacil/paslang/blob/14f9f47187ccafe04f34ef84745616dcf844a428/scripts/bench/rotation/README.md)

Two workers on CPU 10 read the same input and rotate the bit string
left by three into independent outputs. Elapsed time includes starting
both workers, allocating the two outputs and waiting for completion.
Each process then checks every output byte. The input size below is
per worker. One warm-up preceded 12 rounds in each order.

| Time per pair, ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Two 64 MiB rotations | 15.838 / 15.593 | 22.002 / 21.987 | 16.290 / 16.314 |
| Two 192 MiB rotations | 43.148 / 43.466 | 65.287 / 65.295 | 49.373 / 49.129 |

## Floating-point vector loops

[P809a code and commands](https://github.com/garacil/paslang/blob/325330ef4719d64fa07a771471acc90530321395/scripts/bench/vfma/README.md) · [P864 code and commands](https://github.com/garacil/paslang/blob/2a5490f2973e4ebb242a701be1c8c2fbe00e4e90/scripts/bench/convblock/README.md)

The six-row kernel performs 1,811,939,328 fused multiply-adds and sums
the lanes in a fixed order. The four-row kernel performs 2,415,919,104
and stores 64 outputs. The two rows for each layout keep its total
work fixed by changing the number of tiles. All three implementations
produced matching checksums. CPU 10, x86-64-v3, one warm-up and 12
measured rounds per series.

| Layout and depth, ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 6 × 8 FMA, depth 576 | 46.564 / 46.516 | 96.497 / 96.448 | 45.549 / 45.518 |
| 6 × 8 FMA, depth 2,304 | 45.320 / 45.297 | 91.481 / 91.460 | 44.991 / 44.998 |
| 4 × 16 FMA, depth 576 | 47.641 / 47.624 | 102.775 / 102.791 | 46.230 / 46.224 |
| 4 × 16 FMA, depth 2,304 | 46.181 / 46.185 | 101.647 / 101.587 | 46.593 / 46.551 |

Paslang kept all eight vector accumulators in registers in the 4 × 16
loop. It led Go on both layouts and Rust on the deeper 4 × 16 case by
less than 1%. Rust led at depth 576 and on the 6 × 8 layout.

### Application measurement

A separate ResNet34 speaker-embedding test used a fixed 300 × 80
feature matrix. On two processors, changing the compiler alone reduced
the network median from 541.110 to 380.860 ms. With the revised
convolution layout, Winograd on suitable layers and buffer reuse, the
median was **58.708 ms** against **67.008 ms** for ONNX Runtime 1.32.0.
On one processor it was 98.881 against 132.593 ms.

The final comparison alternated four sessions with six measured runs
each after warm-up. It excludes loading and audio feature extraction.
The revised algorithm changes rounding. The largest absolute difference
from the supplied reference was 5.91 × 10⁻⁷ across 256 outputs.
This is an application result with private inputs. The linked synthetic
benchmarks above are the reproducible three-language comparisons.

## Embedded text

### Repeated passes (P872)

[Programs and commands](https://github.com/garacil/paslang/blob/b46775032d4cd4e125b1f4a9071d87fd0f28f914/scripts/bench/includetext/README.md) · [All 624 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p872.csv)

On December 22, 2026, the original 125 KiB loop took **13.428 ms** in
Paslang, **38.883 ms** in Rust and **39.234 ms** in Go. The reverse order
gave 13.420, 38.872 and 39.224 ms respectively. The checksum remained
`17574021580920511269` in every run. Paslang also finished first
when the timer included process launch, output collection and exit.

The compiler recognizes repeated passes over an immutable byte range
when the counters and accumulator are private and the multiplier is
odd. XOR with a byte changes two words with the same low byte by the
same amount. After a pass over *n* bytes, their difference is multiplied
by the factor raised to *n*, with 64-bit wraparound. The low byte
repeats within 256 passes. The program learns that cycle as it runs.
It can then process four passes together and apply the high parts
of their starting values in order. All four use each byte and perform
each XOR and multiplication. Short runs can finish before a cycle
repeats. The original loop handles unproved bounds.

The Ryzen 9 5950X ran Linux 7.3.8 with boost off. All programs ran on
logical CPU 4. Paslang and Rust 1.100.1 targeted the host CPU and
Go 1.27.5 used x86-64-v3. Each series used two warm-up rounds and all
24 launch orders of the four builds once. The second series reversed
the order of rounds and the order within each round. Each entry gives
the median and the inclusive 25th and 75th percentiles in brackets.

| Input and interval, ms | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 125 KiB, loop, forward | 38.883 [38.852–38.920] | 13.428 [13.416–13.442] | 39.234 [39.217–39.253] | 38.883 [38.863–38.916] |
| 125 KiB, process, forward | 40.525 [40.481–40.617] | 15.058 [15.019–15.091] | 41.628 [41.510–41.662] | 40.990 [40.949–41.097] |
| 125 KiB, loop, reverse | 38.880 [38.849–38.905] | 13.420 [13.404–13.429] | 39.224 [39.208–39.303] | 38.872 [38.864–38.901] |
| 125 KiB, process, reverse | 40.529 [40.492–40.602] | 15.030 [15.006–15.082] | 41.571 [41.515–41.644] | 40.949 [40.917–41.007] |
| 4,093 B, loop, forward | 2.571 [2.565–2.596] | 0.657 [0.651–0.658] | 2.073 [2.063–2.099] | 1.944 [1.937–1.949] |
| 4,093 B, process, forward | 4.118 [4.103–4.163] | 2.204 [2.193–2.232] | 4.224 [4.187–4.711] | 3.831 [3.784–3.914] |
| 4,093 B, loop, reverse | 2.576 [2.570–2.588] | 0.656 [0.649–0.658] | 2.087 [2.071–2.109] | 1.948 [1.944–1.963] |
| 4,093 B, process, reverse | 4.098 [4.092–4.119] | 2.194 [2.188–2.203] | 4.215 [4.188–4.325] | 3.815 [3.804–3.829] |
| 65,537 B, loop, forward | 39.822 [39.784–39.868] | 10.946 [10.924–10.955] | 40.164 [40.146–40.195] | 39.810 [39.786–39.832] |
| 65,537 B, process, forward | 41.496 [41.407–41.585] | 12.580 [12.548–12.631] | 42.479 [42.393–42.586] | 41.899 [41.790–42.025] |
| 65,537 B, loop, reverse | 39.795 [39.777–39.811] | 10.949 [10.923–10.971] | 40.154 [40.141–40.199] | 39.804 [39.781–39.847] |
| 65,537 B, process, reverse | 41.385 [41.315–41.461] | 12.538 [12.454–12.622] | 42.468 [42.293–42.619] | 41.818 [41.667–41.992] |

The two extra inputs start at offsets 3 and 15. The first uses 521
passes and multiplier 257. The second uses 512 passes and multiplier
16,777,619. Their files include the skipped prefix. Only the original
input contributes to the grid. The loop and process times come from
the same runs.

### Earlier serial loop (P851)

[P851 programs and commands](https://github.com/garacil/paslang/blob/d0314bf4ed05106c73c78bde89cb6b6eb1da2d14/scripts/bench/includetext/README.md) · [Shift and XOR control](https://github.com/garacil/paslang/blob/d0314bf4ed05106c73c78bde89cb6b6eb1da2d14/scripts/bench/withcalls/README.md) · [All 558 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p851-loops.csv)

On December 20 each program read 125 KiB of embedded text 256 times.
All three carried the previous product across passes and returned
`17574021580920511269`. CPU 4 ran the programs in rotating order for
15 rounds after one warm-up per language. The first two series timed
the loop alone. Two more series added an external clock around the
driver's subprocess call, including launch, output and exit.

| Median ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Previous loop, first | 38.992 | 39.206 | 38.878 |
| Previous loop, repeat | 38.974 | 39.201 | 38.861 |
| Loop, first | 38.868 | 39.222 | 38.863 |
| Loop, repeat | 38.848 | 39.202 | 38.849 |
| Loop with external clock, first | 38.846 | 39.208 | 38.858 |
| Loop with external clock, repeat | 38.857 | 39.202 | 38.845 |
| Whole process, first | 40.360 | 41.327 | 40.697 |
| Whole process, repeat | 40.372 | 41.295 | 40.668 |

The [grid](Performance-grid) now uses the first P872 series for both intervals.
Compared with the previous compiler, the loop saved 124 µs and 126 µs.
Rust led by 5.3 µs in the first series and Paslang led by 1.0 µs in
the repeat. Their quartiles overlap in both series. The loop timings
with the external clock enabled also changed order.

The full process took 0.30–0.34 ms less in Paslang than in Rust and
0.92–0.97 ms less than in Go. These intervals include the Python
launcher and differences in linking. The middle halves are disjoint.

| Quartile, ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Loop, first p25 | 38.845 | 39.198 | 38.852 |
| Loop, first p75 | 38.881 | 39.237 | 38.876 |
| Loop, repeat p25 | 38.832 | 39.188 | 38.836 |
| Loop, repeat p75 | 38.866 | 39.204 | 38.863 |
| Process, first p25 | 40.350 | 41.289 | 40.661 |
| Process, first p75 | 40.367 | 41.355 | 40.707 |
| Process, repeat p25 | 40.362 | 41.266 | 40.663 |
| Process, repeat p75 | 40.389 | 41.327 | 40.685 |

Paslang now starts its monitor thread when a second routine is created.
With just the main routine, a trace of the previous executable showed
14 monitor sleeps and one preemption signal. The new trace shows neither.
Its amd64 loop uses one multiplier per run and handles 32 bytes per
back edge. Rust handles 20 and Go one. Across five separate runs,
`perf stat` counted 102.51 million user instructions per process for
Paslang, 103.54 million for Rust and 262.55 million for Go.

A control on CPU 10 ran 16 million dependent shift and XOR steps,
with two warm-ups and 24 balanced rounds per series. The checksums
matched at 1742373843. Paslang's median was 2.4 µs lower than Rust's in
the first series and 2.2 µs lower in the repeat. The quartiles overlap.

| Median ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Previous shifts, first | 28.552 | 28.772 | 28.446 |
| Previous shifts, repeat | 28.560 | 28.782 | 28.443 |
| Shifts, first | 28.448 | 28.779 | 28.450 |
| Shifts, repeat | 28.439 | 28.775 | 28.441 |

### Earlier embedded text measurement (P827)

[P827 programs and commands](https://github.com/garacil/paslang/blob/92e3e5f502a40d6cc4275d4c288d85863931a532/scripts/bench/includetext/README.md) · [Download P827 CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p827-embedded-text.csv)

The paslang program declares its input with
`const Text = {$includetext 'payload.txt'};`. The Go program uses
`//go:embed` and the Rust program uses `include_str!`.

Each executable carries one read-only copy of the same 128,000 bytes.
Each program computes one continuous FNV-1a checksum across 256 passes
and reports `17574021580920511269`. The timer covers the loop.
Compilation, loading the executable and printing the answer are outside it.
One warm-up per language preceded 15 rounds in rotating order on CPU 4.

| Elapsed ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| p25 | 38.986 | 39.223 | 38.865 |
| Median | 38.997 | 39.229 | 38.879 |
| p75 | 39.007 | 39.245 | 38.896 |

Paslang's median was 0.30% above Rust and 0.59% below Go.
A program that uses only the length of an embedded constant can omit
the payload entirely. The full checksum reads every byte.

## Reading an oversized line

[Programs and build commands for P867](https://github.com/garacil/paslang/blob/0de3e3436100ea8b62a95bdd67e59dd8f476cdea/scripts/bench/readplace/README.md#reading-a-line-larger-than-the-input-window-p867) · [Download all 4,592 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p867-readplace.csv)

Paslang took **24.2% less time** than the previous build to read a
1,048,589-byte line followed by 63 short lines from a regular file.
All programs retained the 64 fields, scored them in input order and
printed `64 320856114`. Paslang used 7.1% less time than Rust and
15.6% less than Go in the first series. The middle halves of its times
fell below both references in both orders.

| Whole process | Paslang | [Previous Paslang](https://github.com/garacil/paslang/tree/3156a17412d899f79da9966e261848a4f442625b) | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| First median, ms | **1.362** | 1.797 | 1.614 | 1.467 |
| Middle 50%, ms | 1.354–1.375 | 1.787–1.822 | 1.557–1.651 | 1.454–1.502 |
| Second median, ms | **1.386** | 1.813 | 1.618 | 1.484 |
| Middle 50%, ms | 1.373–1.424 | 1.805–1.831 | 1.541–1.662 | 1.472–1.519 |
| First series, median peak RSS in KiB | **1,692** | 2,580 | 7,760 | 3,020 |
| First series, median minor page faults | 367 | 616 | **121** | 356 |

The receiver ran on CPU 10 with boost off and one logical processor
per runtime. All four programs targeted x86-64-v3. The native parent
timed launch through exit after opening the 1,050,606-byte input.
Each series had four warmups and 72 measured runs per build and case.
All 24 orders appeared three times. The second series reversed both
the rounds and the order within each round.

Paslang previously set aside eight full 128 KiB windows and joined
them at the end. Now it appends each complete window to the result
and refills the same buffer. Both Paslang builds made 21 reads.
Separate probes showed that the result grew in place. The final
13 bytes passed through a temporary, but total allocation fell from
2,587,712 to 1,605,120 bytes. Neither build ran a collection. Rust
and Go incurred fewer minor page faults. The short and long field
cases still led in both orders. Go led the closure case, where
Paslang took about 1% longer than the previous build.

## Reading short requests

These P866 measurements precede [private input records](#private-input-records) and [retained closures](#retained-closures).

[Programs and build commands for P866](https://github.com/garacil/paslang/blob/bafe25b1bab6015d7f9e8684d77e43f817dd4df7/scripts/bench/readplace/README.md#reading-short-requests-into-record-fields-p866) · [Download all 4,592 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p866-readplace.csv)

Paslang took **3.091 ms** to read 32,768 short requests into record
fields, down from 3.575 ms. That saved **13.5%** of the previous time.
It also took 3.3% less time than Rust and 13.4% less than Go.
Reversing the launch order preserved the lead.

| Whole process | Paslang | [Previous Paslang](https://github.com/garacil/paslang/tree/bbd50139917e2c9c8e3e728fb2fc3bdc5f3d90d4) | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| First median, ms | **3.091** | 3.575 | 3.570 | 3.198 |
| Middle 50%, ms | 3.077–3.114 | 3.552–3.594 | 3.513–3.624 | 3.166–3.244 |
| Second median, ms | **3.039** | 3.521 | 3.533 | 3.186 |
| Middle 50%, ms | 3.004–3.079 | 3.484–3.562 | 3.493–3.608 | 3.152–3.221 |
| First series, median peak RSS in KiB | 2,836 | 2,836 | 5,736 | **2,280** |
| First series, median minor page faults | 678 | 678 | 135 | **87** |

Each program read the same 2,261,006 bytes of ASCII from a cached
regular file. It retained 64 strings at a time and scored the records
in order. All runs printed `32768 826288598` and exited successfully.
There were no major page faults. Rust used the least memory.

On December 21, 2026, the Ryzen 9 5950X ran Linux 7.3.8 with boost off.
The receiver ran on CPU 10. Paslang and Go used one scheduler processor.
The parent opened the file before timing each launch through process
exit. Each series included four warmups and 72 measured runs per build,
with each of the 24 orders represented three times. The second series
reversed the round sequence and the order inside each round.

Both Paslang programs, Go 1.27.5 and Rust 1.100.1 targeted x86-64-v3.
The Paslang programs linked the base SDK. A separate 24-round check
with the AVX2 SDK took 3.133 ms against 3.550 before. ARM64 ran under
QEMU for correctness only.

### What changed in the reader

Both Paslang builds and Rust made 278 reads including EOF. Go made
559. In Paslang, 32,492 lines already fit in the unread part of the
buffer. On a hit, the SSE2 search now combines four comparison masks
in byte order and finds the first set bit without reloading the data.
Separate instrumented runs put delimiter search at 1.103 ms, down
from 1.224 ms. String construction stayed near 2.29 ms. The probes add
overhead and their times do not sum to the uninstrumented result.

The Rust executable locks standard input once and unrolls the reads
within a batch. Go stores the results in a local array. Paslang keeps
the lock per line so other readers can make progress. When the compiler
proves that the destination belongs to the current stack frame, it
saves its address across the read and stores the returned pointer and
length directly. Shared destinations retain the GC write barrier.

The same runs measured the P832 file and pipe inputs. Paslang took
10.807 and 11.635 ms respectively, close to the previous 10.826 and
11.639 ms. When closures retained the short requests, Go led at
4.115 ms against 5.258 ms for Paslang. Rust led the oversized case in P866.
[P867](#reading-an-oversized-line) changed that result. The [full comparison](https://github.com/garacil/paslang/blob/bafe25b1bab6015d7f9e8684d77e43f817dd4df7/scripts/bench/readplace/README.md#reading-short-requests-into-record-fields-p866)
includes both orders and the in-memory control.

## Reading long lines

These P832 measurements precede [private input records](#private-input-records) and [retained closures](#retained-closures).

[P832 programs and commands](https://github.com/garacil/paslang/blob/9f3e4071fd308d204cb9b154da120a45570c4787/scripts/bench/readplace/README.md#reading-long-lines-on-the-ryzen-9-5950x-p832) · [Download all 4,592 observations](https://raw.githubusercontent.com/wiki/garacil/paslang/p832-readplace.csv)

Paslang took **10.800 ms** to read 4,096 lines from a file, down from
12.794 ms. The same 54,641,664 bytes through a pipe took **11.695 ms**.
The programs read into 64 independent record fields at a time, then score
each string in order. All printed `4096 1559740608` and exited successfully.

| Receiver, median ms | Paslang | [Previous Paslang](https://github.com/garacil/paslang/tree/a87c6eb9fbf95fd1cc346c0eac618ea676c53c50) | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Regular file | **10.800 / 10.815** | 12.794 / 12.792 | 30.038 / 29.802 | 15.745 / 15.730 |
| Pipe | **11.695 / 11.640** | 13.757 / 13.695 | 31.658 / 31.416 | 16.604 / 16.557 |

On December 21, Linux 7.3.8 ran the receiver on CPU 10 with boost off.
All builds targeted x86-64-v3. Go and Paslang each used one scheduler
processor. The parent opened the input first and measured from process
launch through exit. For the pipe, a separate `cat` on CPU 12 supplied
the data. Each build ran four warmups and 72 measured rounds per input,
covering every launch order three times. The second series reversed
both the sequence of rounds and the order inside each round.

| First series, interquartile range | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| File, ms | 10.781–10.825 | 29.624–30.342 | 15.712–15.794 |
| Pipe, ms | 11.627–11.890 | 31.228–31.966 | 16.494–16.744 |
| File, median peak RSS in KiB | 12,256 | 8,312 | 3,820 |

Paslang used more resident memory than either reference program. The
previous Paslang build peaked at 12,260 KiB. No run incurred a major
page fault. The file result describes cached input.

### Where the time went

Rust's linked `memchr_aligned` checks two 64-bit words before locating
a match byte by byte. The shared Paslang [IndexByte kernel](https://github.com/garacil/paslang/blob/9f3e4071fd308d204cb9b154da120a45570c4787/src/lib/passtr.paslang)
combines the comparison masks from four vectors. It skips a group only
when every mask is empty. On a hit it checks the vectors in address
order to select the first matching byte. The base SDK reader skips
64 bytes per miss. The AVX2 reader skips 128. A separate 24-round
file comparison with `-cpu v3+aes+pclmul` took 10.336 ms with the
AVX2 reader, down from 10.706 ms.

[ReadLn](https://github.com/garacil/paslang/blob/9f3e4071fd308d204cb9b154da120a45570c4787/src/lib/pasroutines.paslang)
found 3,070 lines entirely inside the current buffer. It prepared for
refills only on the remaining lines. Separate instrumented runs put
delimiter search at 1.387 ms, down from 3.427 ms. Both builds made
1,032 file reads including EOF. Rust made 6,672 and Go made 15,361.
The Go reader gathers fragments before building a string. Rust appends
to a vector and checks UTF-8. Paslang accepts arbitrary bytes. This
comparison uses ASCII with a line feed after each request.

### Controls

| Input, median ms | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 64 short requests | **0.366 / 0.363** | 0.940 / 0.938 | 0.688 / 0.680 |
| 32,768 short requests | 3.547 / 3.579 | 3.531 / 3.551 | **3.200 / 3.193** |
| 32,768 short requests retained by closures | 5.432 / 5.466 | **4.125 / 4.142** | 4.528 / 4.547 |
| One oversized line and 63 short lines | 1.784 / 1.798 | 1.596 / 1.612 | **1.450 / 1.475** |
| 4,096 in-memory copies, 64 live | **3.025 / 3.022** | 5.459 / 5.484 | 3.447 / 3.441 |

In P832, Rust led on sustained short requests and the oversized line.
[P866](#reading-short-requests) improved the short field case. The P832 ranges
for Paslang and Go overlapped on short fields. Go led on closure capture.
The in-memory control uses the P831 program. The grid retains the results
from its own run.

## Short system calls (P830)

[Read programs and commands](https://github.com/garacil/paslang/blob/5baaddd5501bc72dbcf49a1c85acbb682a953abc/scripts/bench/alignedio/README.md) · [UDP and scheduling controls](https://github.com/garacil/paslang/blob/5baaddd5501bc72dbcf49a1c85acbb682a953abc/scripts/bench/udpqueue/README.md) · [All samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p830.csv) · [Controls](https://raw.githubusercontent.com/wiki/garacil/paslang/p830-controls.csv)

On December 22, each client read the same 4 KiB blocks at 256 offsets
in a 1 MiB file on ext4 and NVMe. The programs timed 131,072 cached
reads or 4,096 direct reads. The UDP clients sent 8,192 datagrams of
4 KiB on loopback and checked the same atomic count and checksum.
UDP timing includes process startup and exit. All cases used CPU 4.
The last also allowed CPU 20 on the same physical core.

The two series ran all client orders equally often, first forward
and then in reverse. Each had 96 rounds for cached reads and each
UDP case and 192 for direct reads. The grid shows the first median.

| Workload | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Cache, ns/read | 762.246 / 764.792 | 895.755 / 900.718 | 767.108 / 770.432 |
| Direct, µs/read | 15.345 / 15.341 | 16.000 / 15.980 | 15.371 / 15.344 |
| UDP, 1 CPU, ms | 34.005 / 34.098 | 42.979 / 43.043 | 34.635 / 34.711 |
| UDP, 2 CPUs, ms | 32.431 / 34.026 | 39.940 / 42.154 | 33.166 / 34.640 |

Paslang had the lowest median in both series for all four workloads.
Direct reads were effectively tied with Rust. The differences between
the two medians were 25.9 and 2.7 ns per read. For each round we also
computed 100 × (Paslang time / Rust time − 1). The 95% bootstrap
intervals for the median paired difference were −0.18% to +0.02% and
−0.12% to +0.08% (10,000 resamples of rounds, seed 830). Both include
zero. These runs give no evidence of a repeatable direct I/O lead.

The Paslang Syscall control took 762.739 / 763.376 ns from cache
and 15.342 / 15.333 µs with direct I/O. It uses the same scheduler.

At the first-series medians Paslang processed 240,908 packets/s on
one CPU and 252,595 with its SMT sibling available. Both variants
used one scheduler processor. The two-CPU elapsed times varied
between series in all three languages.

On one CPU the separate 100,000-call getpid control took 34.975 ms
in Paslang, 35.427 ms in Go and 35.292 ms in Rust. A second routine
parked on a channel increased Paslang's UDP median from 32.323 to
33.275 ms in the control run. This comparison used a separate set
of processes from the three-language table.

| Workload | Series | Paslang | Go | Rust |
| --- | --- | ---: | ---: | ---: |
| Cache, ns/read | forward | 761.191–763.662 | 892.211–899.672 | 765.077–768.605 |
| Cache, ns/read | reverse | 763.200–781.716 | 895.380–909.717 | 765.507–772.300 |
| Direct, µs/read | forward | 15.297–15.412 | 15.916–16.081 | 15.330–15.421 |
| Direct, µs/read | reverse | 15.281–15.395 | 15.889–16.079 | 15.277–15.408 |
| UDP, 1 CPU, ms | forward | 33.935–34.147 | 42.743–43.309 | 34.555–34.805 |
| UDP, 1 CPU, ms | reverse | 34.047–34.156 | 42.797–43.413 | 34.657–34.796 |
| UDP, 2 CPUs, ms | forward | 32.334–32.592 | 39.814–40.503 | 33.106–33.263 |
| UDP, 2 CPUs, ms | reverse | 32.304–34.188 | 39.685–42.308 | 33.033–34.814 |

## File reads and memory

[P807 programs and commands](https://github.com/garacil/paslang/blob/0c1330d2c47e88d5ba050d1a561c6de6664c5024/scripts/bench/alignedio/README.md) · [Download P807 CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p807-reads.csv)

Each client read 4 KiB blocks at 256 offsets in a 1 MiB file and
accumulated a byte per read. File open, buffer allocation and close
were outside the timer. Each test discarded one warm-up and rotated
16 measured rounds on CPU 4.

| Workload | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 131,072 cached reads, ns/read | 850.366 | 899.397 | 773.729 |
| 4,096 direct reads, µs/read | 15.446 | 16.139 | 15.407 |

Paslang used `FileReadAt`, Go used `syscall.Pread` and Rust used
`FileExt::read_at`. Cached reads took paslang 9.9% longer than Rust.
With direct I/O the difference fell to 0.25% and the interquartile
ranges overlapped. Storage and filesystem choice affect direct reads.

Each memory test wrote one byte every 4 KiB across a fresh 64 MiB
mapping. The prefault test requested `MADV_POPULATE_WRITE` in four
16 MiB steps before the writes.

| Wall time, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Demand paging, first write pass | 3.177 | 3.431 | 3.166 |
| Prefault setup | 3.020 | 2.990 | 2.967 |
| Write pass after setup | 0.171 | 0.162 | 0.188 |
| Prefault setup and write pass | 3.200 | 3.154 | 3.157 |

For the total, we added setup and write time in each run, then took the median. Prefaulting moved
most of the work out of the write pass. Including setup, the two
paslang paths took almost the same time.

## Parallel work

[P859b programs and commands](https://github.com/garacil/paslang/blob/c00981a3ba48a1c2ee39141851abb94de91231b1/scripts/bench/parallelfor/README.md) · [Summary CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p859b-dispatch.csv) · [All 127,200 rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p859b-rounds.csv)

A caller and 15 helpers ran one iteration each. The helpers could spin
for 1,500 µs before parking. The caller spun between calls. After 50
warm-ups each case recorded 2,000 rounds, or 300 at pauses of 8 ms
and 30 ms. The two numbers in a cell give the first and reverse series.
We rotated the three programs after each pause in both series.

Last start measures the latest entry among the 16 bodies, including
the caller. Net time measures the entire call through the join minus
one nominal body duration. For 100 µs bodies and a 200 µs pause, the
median call lasted **100.972 µs** in Paslang and 101.332 µs
in Rust in the first series. The **27.0% reduction** applies only to
the overhead. Rust returned sooner on average and at the 99th percentile.
The Go program uses a wait group. Rust and Paslang let the caller
spin for up to 32 µs during the join.

| Body / pause in µs, metric | Paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 20 / 0, last start p50 | 0.570 / 0.570 | 0.650 / 0.620 | 1.070 / 1.040 |
| 20 / 200, last start p50 | 0.580 / 0.590 | 0.630 / 0.620 | 1.130 / 1.190 |
| 20 / 200, last start p99 | 4.240 / 2.170 | 2.880 / 1.450 | 2.280 / 7.471 |
| 100 / 200, last start p50 | 0.600 / 0.590 | 0.660 / 0.630 | 1.180 / 1.081 |
| 100 / 200, last start p99 | 4.270 / 6.600 | 1.670 / 2.690 | 1.910 / 1.750 |
| 100 / 200, net p50 | 0.972 / 0.952 | 61.143 / 61.302 | 1.332 / 1.231 |
| 100 / 200, net p99 | 21.822 / 22.452 | 76.833 / 74.923 | 2.362 / 2.802 |
| 100 / 200, net mean | 2.040 / 3.178 | 44.217 / 50.637 | 1.427 / 1.333 |
| 100 / 700, last start p50 | 0.670 / 0.680 | 0.720 / 0.790 | 1.130 / 1.110 |
| 100 / 8,000, last start p50 | 40.191 / 38.980 | 112.732 / 112.092 | 15.420 / 16.030 |
| 100 / 30,000, last start p50 | 54.251 / 52.641 | 236.474 / 232.964 | 42.031 / 229.394 |

The [P859a series](https://raw.githubusercontent.com/wiki/garacil/paslang/p859a-dispatch.csv) recorded 0.680 µs to
the last start and 1.102 µs of overhead through return in both orders.
In P859b the caller publishes the same generation to two groups of
helpers before taking the queue lock. A helper checks the generation
again after waking. The live routine count now has its own cache line,
separate from the processor count that helpers read while waiting.

These figures describe repeated calls to the same loop. A body with
captures still publishes its current environment on each call.
At an 8 ms pause, the helpers can sleep and Rust reached the last
worker sooner. The [original comparison](https://raw.githubusercontent.com/wiki/garacil/paslang/p810-dispatch.csv)
also includes a fresh set of pasroutines for each dispatch and a C
team that spins continuously. Each percentile uses sorted index
`floor(count × percentile / 100)` starting at zero.

## Tasks and deadlines

[P812 programs and commands](https://github.com/garacil/paslang/blob/ec0a8dab963d8db024af725d1293e25111da4b88/scripts/bench/futures/README.md) · [Download P812 CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p812-tasks.csv)

One caller on CPU 4 launched and joined 2,048 tasks in sequence.
Every task computed the same 32-step recurrence. The second test
performed 32 waits on an empty channel. One warm-up preceded 12
rotating rounds. The deadline time includes the requested millisecond.

| Workload | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Launch, compute and join, ns/task | 326.113 | 441.003 | 39,470.754 |
| One millisecond deadline, µs/wait | 1,059.534 | 1,058.535 | 1,053.099 |

Paslang used a future, Go a goroutine and buffered channel, and Rust
a fresh native thread with a join handle for each task. This measures
the cost of these particular APIs. The Rust client creates an OS thread
on every iteration. A paslang buffered channel measured 171.464 ns per
task when the caller needed only one answer.

## Native calls

### Full SQLite queries on the Ryzen 9 5950X (P873)

On December 22, 2026, the three original clients ran the same
256 queries on CPU 4 with boost off, one process at a time. Paslang
and Go each used one scheduler processor. The SQLite builds used x86-64-v3
on native amd64 with glibc 2.44 and the same SQLite 3.55.0 shared
library. Each batch returned 537165696. The memcmp tests used native
tuning for Paslang and Rust. Rust 1.100.1 used `-O` and Go 1.27.5
used v3 with cgo throughout. QEMU checked the arm64 results.

Medians are in series order. The memcmp control requires the import.

| Median | Paslang | Go | Rust | Control |
| --- | ---: | ---: | ---: | ---: |
| 256 SQLite queries, ms | 89.861 / 90.138 | 91.801 / 91.869 | 90.771 / 90.802 | 90.871 / 90.794 |
| Autocommit, ns/call | 9.325 / 9.317 | 42.737 / 42.750 | 9.554 / 9.554 | 10.679 / 10.680 |
| Optional memcmp, 16 bytes, ns/call | 2.836 / 2.833 | 70.409 / 70.497 | 3.022 / 3.027 | 2.838 / 2.835 |
| Optional memcmp, 64 KiB, ns/call | 1217.703 / 1217.994 | 1343.424 / 1348.979 | 1218.263 / 1218.847 | 1217.959 / 1217.913 |

Each series starts with two warm-ups. For the main query runs, shuffle
all permutations of Paslang, Rust, Go and the control once with Python's
`random.Random(873).shuffle`. Repeat this sequence four times, giving
96 rounds. Reverse each round in series 2. The SQLite control starts
and joins a Rust thread before opening the database. The paired run uses
Paslang, previous Paslang, Rust and the thread control for 48 rounds
per series. The other comparisons use 24 rounds.

Paslang used 1.00% and 0.73% less time than Rust in the main query
series and 2.11% and 1.88% less than Go. Paslang beat Rust in 80 and
67 of 96 rounds. Their middle halves overlapped in both series. In
the paired runs Paslang took 90.071 and 90.004 ms, compared with
91.099 and 91.304 ms for the previous compiler and 90.990 and
90.940 ms for Rust. Including process startup and exit, the main
series took 92.157 and 92.401 ms in Paslang, 93.043 and 93.079 ms in
Rust and 95.028 and 95.045 ms in Go.

The separate C control, compiled with GCC at `-O3`,
`-march=x86-64-v3` and `-fno-plt`, performed every prepare, bind,
step, read, second step and finalize in the shared helper. Its medians
were 90.967 and 90.738 ms for Paslang, 90.859 and 90.922 ms for Go
and 90.490 and 90.738 ms for Rust. The lead on the original clients
does not carry over to that call layout.

An initial profile attributed 94.3% of user cycle samples to SQLite
and 5.4% to libc. Moving the six calls per query to a common C loop
and entering it once still left overlapping times. Go made seven
pointer checks per query. Rust kept the statement slot on its stack
and the loop counter and sum in registers. Paslang keeps all 1,536
transitions, including the stack maps and scheduler checks.

On amd64 the compiler now positions the initial system stack at offset
3,200 within a 4 KiB page for dynamically linked programs. Two separate
sweeps of stack positions on this workload favored this offset. The
adjustment runs once, before the clock starts. It keeps the 16-byte
ABI alignment, fixes the low twelve bits of this stack pointer and uses
at most 4,080 extra bytes. The other worker stacks, static programs
and arm64 are unchanged. The effect can depend on the processor,
library build and data layout.

[All 3,056 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p873.csv) include warm-ups. Exclude negative rounds.
Group by `run`, `test`, `series` and `client`. Divide `ns` by one million
for milliseconds per batch in `bench` and its single-entry C control
`batch`. For `16`, `64k` and `short`, divide by `count` for nanoseconds
per call. The grid uses `main`, series 1. The `process_ns` column also
includes Python launching the child, reading the output and waiting
for exit. The `baseline` runs preceded tuning. The `control` run repeats
the C loop with the new compiler.

The longer startup sequence initially moved the short-call loops by
32 bytes. On amd64 the compiler now aligns the eight-call loop to
64 bytes, keeping its calls in the same positions within instruction
cache lines. This recovered about 0.04 ns per call on both short
tests. The long query binary was byte-identical before and after this
loop alignment change.

[P873 programs and commands](https://github.com/garacil/paslang/blob/3c9e7798267b5dcd4788107a2b3e6569d1c19792/scripts/bench/external/README.md)

### Fixed-signature calls on the Ryzen 9 5950X (P849)

On December 22, 2026, the same programs ran on logical CPU 4 with
boost disabled, one process at a time, and one scheduler processor in
Paslang and Go. Linux ran natively on amd64 with glibc 2.44 and
SQLite 3.55.0. The optional test used native tuning for Paslang and
Rust. SQLite used x86-64-v3. Go 1.27.5 used v3 throughout. Rust
1.100.1 used `-O`. The arm64 runs under QEMU checked the results.

Each series has two warm-ups and 24 timed rounds. All four clients
ran in each possible order once. Series 2 reverses each round's
launch order. To reproduce the order, start with Paslang, Rust, Go
and the control. Shuffle the list of permutations once with Python's
`random.Random(849).shuffle`. The table gives medians in series order.

| Workload | Paslang | Go | Rust | Control |
| --- | ---: | ---: | ---: | ---: |
| Optional memcmp, 16 bytes, ns/call | 2.835 / 2.836 | 70.722 / 70.629 | 3.026 / 3.024 | 2.875 / 2.875 |
| Optional memcmp, 64 KiB, ns/call | 1218.338 / 1217.994 | 1348.179 / 1347.439 | 1218.916 / 1218.864 | 1218.168 / 1217.928 |
| SQLite autocommit, ns/call | 9.323 / 9.328 | 43.407 / 43.658 | 9.536 / 9.544 | 10.679 / 10.674 |
| SQLite, 256 full queries, ms | 90.814 / 91.188 | 91.955 / 91.586 | 90.786 / 90.475 | 91.047 / 90.546 |

The memcmp control uses a required Paslang import. The SQLite control
starts and joins one Rust thread before opening the database. For both
short tests, the upper quartile of Paslang times fell below the lower
quartiles of Go and Rust in both series. The 64 KiB ranges overlap
Rust. For the 256 queries Rust led by 0.03% and 0.79%. The middle
halves of those times overlap in both series, including 90.483–91.340 ms
for Paslang and 90.285–91.258 ms for Rust in series 1.

With the previous compiler in the rotation, the 16-byte call fell
from 9.264 to 2.833 ns and autocommit from 15.709 to 9.318 ns in
the first series. When the arguments stay fixed and only a private
sum or sign count changes, the compiler switches to the system stack
once. It keeps the arguments, accumulator and count in registers.
Each call runs in order, eight per full group. A missing optional entry still raises on the Pascal stack
before the first call. An empty loop needs no lookup at the call site.

The 256 queries still use all 1,536 transitions and check every
return code. Each call now enters its adapter from the caller's
mapped frame. Paslang publishes the frame, switches stacks and checks
for collection or a scheduler handoff on return. Rust makes direct
calls. Go enters cgo on each iteration.

[P849 programs and commands](https://github.com/garacil/paslang/blob/64e5f97cf60f2533fca95ab2050bfb69db362339/scripts/bench/external/README.md) · [Download all 1,872 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p849.csv)

### Earlier measurements

[P823a optional imports](https://github.com/garacil/paslang/blob/0c3c5ec214b14fbb0b0ccdc9a4cd3c37c56becfa/scripts/bench/external/optional/README.md) · [Download P823a CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p823a-optional.csv)

All three clients resolved glibc `memcmp` once before the loop.
The buffers differed at the final byte. Rust invoked a resolved
function pointer and Go used cgo. On CPU 4 the clients rotated
for 16 rounds after a warm-up.

| Median ns/call | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 16 bytes, 1,000,000 calls | 9.348 | 70.913 | 3.013 |
| 64 KiB, 32,768 calls | 1,228.122 | 1,344.001 | 1,218.723 |

The required paslang import took 8.789 ns and 1,228.125 ns respectively.
At 16 bytes the optional call took 0.559 ns longer. At 64 KiB
the two medians differed by 0.003 ns.

[P846 SQLite programs and commands](https://github.com/garacil/paslang/blob/e5b16742cba4bdaf9c64ce7e60a1219a29a41fc3/scripts/bench/external/README.md)

Each timed batch made 1,536 native calls to execute 256 complete
queries against an in-memory SQLite 3.55.0 database. Each series
used two warm-ups and 24 balanced rounds on CPU 10. The final two
series also included the previous paslang build.

| Series, ms per batch | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 1 | 90.950 | 91.695 | 90.324 |
| 2 | 90.440 | 91.397 | 90.145 |
| 3 | 90.675 | 91.786 | 90.337 |
| 4 | 90.458 | 91.424 | 90.322 |

The previous compiler took 92.680 and 92.262 ms in series 3 and 4.
The updated paslang medians were 0.15–0.69% above Rust with overlapping
interquartile ranges in all four series.

## Arrays and arithmetic

[P840 array programs and commands](https://github.com/garacil/paslang/blob/ea6ed65747d0b5e4c9e10efca896373f23cd7413/scripts/bench/aggregateidentity/README.md) · [P843 four-word fills](https://github.com/garacil/paslang/blob/10e3242505623e0704f13ff768068af5a88c916d/scripts/bench/aggregateidentity/README.md)

The P840 programs process 65,536 arrays of 64 integers. Each step
uses the previous result as its seed. A record holds a typed pointer
to the array while the program checks its address. The local and global
rows include process startup and exit. The two phase rows use internal
timers. Each series on CPU 10 had two warm-ups and 24 balanced rounds.

| P840, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Fill phase | 0.9504 / 0.9534 | 5.6514 / 5.6712 | 2.3936 / 2.3951 |
| Shift and XOR phase | 0.6217 / 0.6208 | 2.3959 / 2.3976 | 0.8967 / 0.8980 |
| Pointer in a local record | 4.5939 / 4.5974 | 10.7413 / 10.7602 | 5.0883 / 5.0931 |
| Pointer in a private global record | 3.4276 / 3.4246 | 14.7103 / 14.6714 | 4.9522 / 4.9446 |

The previous compiler took 12.542 and 12.548 ms for the global case.
Paslang can reuse storage when the compiler proves the pointer serves
only as an identity check. Rust's shared field uses relaxed atomic
loads and stores. The programs check addresses in serial calls.

The P843 variant fills 65,536 arrays of four integers in batches
of 128. The table reports only the fill phase. The first two series
included the previous compiler, which took 0.389 and 0.393 ms.

| P843 series, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 1 | 0.161 | 0.325 | 0.168 |
| 2 | 0.154 | 0.328 | 0.168 |
| 3 | 0.157 | 0.325 | 0.168 |
| 4 | 0.159 | 0.327 | 0.168 |

[P850 calls in a with statement](https://github.com/garacil/paslang/blob/40faaa24e43ed5f7e54e9e75cf815c317bc9bbf8/scripts/bench/withcalls/README.md)

Two further series of 24 rounds measured 16 million dependent shift
and XOR steps. The three programs returned the same checksum,
`1742373843`. Calling the paslang routine with or without parentheses
produced identical executable code.

| P850, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Shift and XOR | 28.5633 / 28.5646 | 28.7806 / 28.7792 | 28.4590 / 28.4575 |

## Copying long strings

[P831 programs and commands](https://github.com/garacil/paslang/blob/83c000a4e40d562ea8105da9012b8100c4e07ddf/scripts/bench/readplace/copies/README.md) · [4,608 measured runs in CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p831-copies.csv)

The program copies 4,096 strings from 104 templates, keeping 64
results at a time. It checks the lengths and three bytes of every
result before replacing the batch. All four builds copied 54,637,568
payload bytes in the owned-copy test and returned `4096 1559740608`.

| Whole process, ms | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Owned copies | 7.317 / 7.374 | **3.042 / 3.051** | 5.535 / 5.523 | 3.476 / 3.490 |
| Explicit buffer reuse | 3.149 / 3.262 | 3.137 / 3.170 | **2.874 / 2.877** | 3.315 / 3.257 |
| References to templates | 1.206 / **1.202** | **1.205** / 1.206 | 1.223 / 1.217 | 1.367 / 1.377 |

For owned copies Paslang used 58.4% less time than the
[previous compiler](https://github.com/garacil/paslang/tree/a71347c446e3068290becb3d0b7d1c863ea7404b)
in the first series. The middle halves were 3.024–3.124 and
3.025–3.090 ms for Paslang, against 3.456–3.513 and 3.454–3.529 ms
for Rust. With references alone the Paslang builds traded places
within overlapping quartiles.

The old Paslang executable requested storage for every copy. The
new one requested it 64 times. Each of the next 4,032 copies reused
a private slot. A saved pointer into a string prevents this rewrite.
Median peak memory fell from 16,186 to 2,580 KiB in the first
series. Rust used 4,590 KiB and Go 10,236 KiB.

Each series ran on CPU 10, x86-64-v3, with one logical processor
per runtime. The launcher includes startup, template construction,
scoring and exit. Each combination ran twice for warm-up and 48 times
for measurement. The second series reversed the initial order. The
CSV includes short strings and four-batch controls.

## Explicit buffer reuse

[P865 programs and commands](https://github.com/garacil/paslang/blob/a6dc8b99efa2019ecc7ceaf419197e5056067285/scripts/bench/readplace/copies/README.md) · [4,608 measured runs in CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p865-copies.csv)

Go led the explicit reuse control in P831. P865 repeats that test
with the same source. The program keeps 64 buffers, resizes each
one only if the length changes and copies every byte. The 4,096-copy
run still writes 54,637,568 bytes and returns `4096 1559740608`.

| Whole process, ms | [Previous Paslang](https://github.com/garacil/paslang/tree/c25ffcc70420b95ab89f99a849a3e83a17c3c93f) | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| 256 long copies | 1.758 / 1.747 | **0.744 / 0.743** | 1.400 / 1.403 | 1.862 / 1.879 |
| 4,096 long copies | 3.086 / 3.054 | **2.054 / 2.009** | 2.851 / 2.813 | 3.163 / 3.150 |

For 4,096 copies, Paslang took 33.5% less time than the previous
build, 28.0% less than Go and 35.1% less than Rust in the first
series. The middle half of the Paslang times was 1.968–2.193 ms.
Go took 2.661–2.973 ms and Rust 3.119–3.294 ms over the same
quartiles. The second series reversed the initial order. The grid
counts only the 4,096-copy row from the first series.

The change saves time on the first writes. Once the compiler
proves that both arrays stay private, the runtime can place the
templates and buffers together. In a separate debugger run, one
2 MiB page held all 104 templates and 60 of the 64 destinations.
The other four used the ordinary heap. Median minor page faults
fell from 724 to 90 and median peak RSS from 2,580 to 2,444 KiB.
With transparent huge pages disabled for each child, a separate
24-round test took 2.858 ms in Paslang, 3.928 in Go and 3.137 in Rust.

The owned-copy control took 3.045 / 3.040 ms against 3.045 / 3.059
previously. Its peak RSS rose by 4 KiB to 2,584 KiB. The CSV includes
both this control and the reference-only and short-string cases.

The December 20 runs used CPU 10 on the Ryzen 9 5950X with boost
off, Linux 7.3.8, x86-64-v3, Go 1.27.5 and Rust 1.100.1. Each series
used two warm-ups and 48 measured processes per combination,
including startup, template construction, scoring and exit.

## Retaining the last 64 strings

[P835 programs and commands](https://github.com/garacil/paslang/blob/64d4328d60849475c5f9d7c157c90560c89e2442/scripts/bench/aggregateidentity/README.md#retaining-one-batch-of-strings) · [Raw samples, including warm-ups](https://raw.githubusercontent.com/wiki/garacil/paslang/p835-ring.csv)

The program copies 4,096 strings in batches of 64. It stores a pointer
to the row array in a global record, scores each batch and checks the
pointer after walking the retained strings. The ring keeps the last 64
copies. The other mode keeps all 4,096. A second program runs both
modes with the array private. Times include process startup and exit.

| Array and results retained, ms | [Previous Paslang](https://github.com/garacil/paslang/tree/5ed5c9bf8d390757aaafe22c8f2f58550399e62f) | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Published, last 64 | 3.608 / 3.649 | **2.612 / 2.614** | 5.506 / 5.443 | 3.693 / 3.690 |
| Private, last 64 | 3.595 / 3.594 | **2.591 / 2.629** | 5.550 / 5.550 | 3.672 / 3.677 |
| Published, all 4,096 | 13.566 / 13.451 | 13.620 / 13.511 | **9.802 / 9.802** | 30.690 / 30.249 |
| Private, all 4,096 | 13.137 / 13.113 | 13.125 / 13.117 | **9.807 / 9.781** | 30.196 / 30.011 |

In the published ring, Paslang took 27.6% less time than the previous
build, 29.3% less than Rust and 52.6% less than Go in the first series.
The middle half of the times spanned 2.577–2.794 ms for Paslang,
3.659–3.772 ms for Rust and 5.426–5.583 ms for Go. The previous
Paslang range overlapped Rust's. The grid counts only the first row
and uses the first series. Go led both full-retention tests in P835.
In those two tests the old and new Paslang ranges overlapped.

The compiler proves that the global pointer is used only to check
identity. Both Paslang builds reuse displaced buffers. The new build
places the templates and the first buffers together when the retained
array fits in one batch. In a separate debugger run, one 2 MiB page
held 104 templates and 65 of the 128 destinations. Each build copied
54,637,568 bytes and printed `4096 1389511872` in ring mode.

In 24 additional rounds, median minor page faults fell from 906 to
313 and median peak RSS from 3,608 to 3,464 KiB. With transparent huge
pages disabled for the child processes, Paslang took 3.483 ms, Rust
3.742 ms and Go 9.324 ms. ARM64 under QEMU checked correctness only.

Both series ran on December 20, 2026 on CPU 10 of the Ryzen 9 5950X
with boost off, Linux 7.3.8, x86-64-v3, Go 1.27.5 and Rust 1.100.1.
Each combination had two warm-ups and 48 measured processes. Each
series used all 24 orders twice. The second reversed both the rounds
and the order within each round.

## Retaining all string copies

[P836 programs and commands](https://github.com/garacil/paslang/blob/9fcf341c893a4282bb51529c997553e65f8e645c/scripts/bench/aggregateidentity/README.md#retaining-all-string-copies) · [Raw samples, including warm-ups](https://raw.githubusercontent.com/wiki/garacil/paslang/p836-retained.csv)

Each program copies 54,637,568 bytes from 104 templates, scores the
rows and then reads the 4,096 retained strings. The published case
also saves a pointer to the row array in a global record, checks it
after the last read and clears it. The private control omits those
steps. Both print `4096 2069217152`.

The two series ran on December 21, 2026 on CPU 10 with boost off,
one runtime processor and the host's transparent huge page policy.
Each cell gives the two medians in milliseconds from launch through
exit. Each series used two warm-ups and 48 measured processes per
build. All 24 orders occurred twice. The second series reversed
the first. The grid uses the first published result.

| Array | [Previous Paslang](https://github.com/garacil/paslang/tree/49d2e8e1a44d03da0b2e8700eed845a55db8cfbe) | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: |
| Published | 13.545 / 13.522 | **7.325 / 7.283** | 9.838 / 9.813 | 29.959 / 29.911 |
| Private | 13.148 / 12.938 | **7.035 / 6.971** | 9.817 / 9.657 | 29.948 / 29.396 |

For the published case, the first series had interquartile ranges of
7.282–7.371 ms for Paslang, 9.730–9.935 ms for Go and 29.767–30.116 ms
for Rust. With only 64 copies retained, the two Paslang builds had
overlapping middle halves.

The compiler proved that the pointer could only identify the array.
The runtime put the string data in one 54 MiB mapping and released
it on return. A debugger trace found 4,096 disjoint destinations in
each program. In a separate 24-round run, median minor faults fell
from 3,252 to 104 and peak RSS from 59,352 to 55,760 KiB. In 36
instrumented runs the median collection count during the work
went from five to zero.

With transparent huge pages disabled for the children, the published
test took 29.016 / 29.752 ms in Paslang, 33.314 / 34.230 ms in Go
and 29.110 / 29.889 ms in Rust. These two series used 24 measured
processes per build. Paslang's middle half overlapped Rust's in both.
Treat these results as parity.

## Retained strings

[P844 programs, checksums and page controls](https://github.com/garacil/paslang/blob/760e846b148f9289e0f6defc103292e5464287c3/scripts/bench/readplace/lifetime/README.md)

The test retained all 512 copies until every worker finished. The
table includes startup and exit. Each series used two warm-ups and
24 balanced rounds. One worker ran on CPU 10. Four workers used
CPUs 8, 10, 12 and 14. The host allowed 2 MiB transparent huge pages.
The off cases disabled them only in the benchmark processes.

| Bytes / workers / THP, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 65,539 / 4 / Host | 4.062 / 4.139 | 9.462 / 9.526 | 6.264 / 6.180 |
| 65,539 / 4 / Off | 5.819 / 5.878 | 10.633 / 10.225 | 6.189 / 6.130 |
| 65,539 / 1 / Host | 5.208 / 5.259 | 6.079 / 6.137 | 19.431 / 19.576 |
| 65,539 / 1 / Off | 17.919 / 17.940 | 20.997 / 20.932 | 18.659 / 18.688 |
| 65,535 / 4 / Host | 4.018 / 4.065 | 8.710 / 8.416 | 6.225 / 6.294 |
| 65,535 / 4 / Off | 5.743 / 5.752 | 9.983 / 9.863 | 6.190 / 6.094 |
| 65,535 / 1 / Host | 5.194 / 5.240 | 5.820 / 5.748 | 19.330 / 19.501 |
| 65,535 / 1 / Off | 17.815 / 17.854 | 19.982 / 19.825 | 18.708 / 18.711 |

For the four-worker 65,539-byte case, the previous paslang build
took 5.225 / 5.234 ms under the host policy and 9.362 / 9.240 ms
with huge pages off. The optimization requires a private batch
whose last read the compiler can identify.

## Buffer reuse and placement

[P842 streaming copy programs](https://github.com/garacil/paslang/blob/a44ae8eb5273258e38ab1d7500f3a01d2213ad11/scripts/bench/streamcopy/README.md) · [P848 placement tests](https://github.com/garacil/paslang/blob/fddf24bd63a0a6947803ea9d31ad1659d235eb1c/scripts/bench/streamcopy/README.md)

Both P842 cases copy 1 GiB on CPU 10. Each series ran 12 rotating
rounds after a warm-up. The large case cycles through two 128 MiB
buffers in 2 MiB blocks. The small case reuses the same 64 KiB pair.
Paslang used `MoveNT` for streaming and `Move` for reuse. Rust used AVX
streaming stores and `copy_from_slice` respectively. Go used `copy`.

| P842, ms | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| Large buffers | 53.764 / 54.043 | 53.974 / 54.071 | 57.483 / 58.048 |
| Reused buffers | 20.593 / 20.563 | 20.820 / 20.808 | 20.558 / 20.563 |

In the reused case, streaming stores took 48.230 / 48.610 ms in
paslang. Ordinary stores were faster for that access pattern.

For ordinary copies, P848 tested 57 placements. With 58 GiB available at
the start, paslang recorded the lowest median in 46 layouts and
improved on the previous build in 54. Reversing the order reproduced
both counts. These selected rows come from the first of those two
series. The 64 KiB cases shift the destination by 64 bytes and use
a page distance of 257. Cycling over 16 pairs changes the ranking.

| P848 bytes / buffer pairs, ns per pass | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 256 / 1 | 11.090 | 11.118 | 10.800 |
| 1024 / 1 | 12.972 | 18.545 | 18.139 |
| 65536 / 1 | 1241.736 | 1293.568 | 1265.132 |
| 65536 / 16 | 1529.511 | 1393.178 | 1429.693 |

## Checking the results

Use the linked sources at the indicated commits. Run one client at a
time on an idle host and verify its output before using its timing.
The December 19 summary CSV gives inclusive quartiles. For P856,
`series` and `extra` identify the placement and two-allocation tests.
The three numbers that follow give length, source offset and destination
offset in bytes. For P860, `paslang` is the cursor and `indexed` the
index loop. The `before` column value identifies a previous compiler.
For P638, group the raw rounds by profile, shape and unit before taking
each median.

For P807 and P812, divide the batch duration by the operation count
for per-operation rows. For P823a divide `nanoseconds` by `count`.
For P831 and P865 group by `series`, `shape`, `batches`, `language` and `mode`.
Both grid rows use the first series with `long` and `64`.
Select `fresh` for P831 and `reuse` for P865. Divide
`nanoseconds` by one million. Use the median and the exclusive quartiles
from Python's `statistics.quantiles`. The output column includes the
row count and checksum.

For P748, P870 and P868, discard negative rounds. Group P748 by
`series`, `case` and `program`. Group P870 by `series`, `cpus`, `case`
and `program`. Divide `ns` (P748) or `nanoseconds` (P870) by one
million for milliseconds. The grid uses the forward series.

For P832, P866, P867 and P868, discard negative rounds and group by
`series`, `input` and `variant`. Divide `ns` by one million and use
inclusive quartiles. The grid uses `series1` for `short`, `long` and
`pipe` from P868 and the first series of `huge` from P867. Compare
`candidate` with `base`, `go` and `rust`. The AVX2 control compares
`finalavx` with `prioravx` and both reference builds. Each record
includes output, exit code, minor and major faults and peak RSS.

For P835, discard rounds −2 and −1. Group by `series`, `case`, `mode`
and `variant`. Divide `ns` by one million and use inclusive quartiles.
The grid uses series 1, case `record`, mode `ring`. The two Paslang
builds are `base` and `candidate`.

For P836, use the same calculation with mode `all`. Series 1 and 2
use the host page policy. The CSV also contains the separate memory
run (`memory`) and two runs without huge pages (`off` and `off2`).

For P849, exclude rounds below zero. Group by `run`, `test`, `series` and
`client`. Divide `ns` by `count` for `16`, `64k` and `short`.
For `bench`, divide by one million to get milliseconds per batch.
The grid uses `main`, series 1. In `paired`, the previous Paslang
compiler replaces Go. In `threaded`, Rust after joining one thread
replaces the required import in the 16-byte comparison.

For P872, exclude negative rounds and group by `case`, `series` and
`client`. Divide `ns` and `process_ns` by one million. The grid uses
`original` and `forward`. The previous compiler came from
[72c1e88a](https://github.com/garacil/paslang/tree/72c1e88a27de9ec6c9b0cfd5080e7e4054f4984d).

For P851 group the CSV by `test`, `series` and `client`. Divide `ns`
by one million for milliseconds. The `text-launch` rows also have
`process_ns` for the whole process. The `-before` series used the
[previous compiler](https://github.com/garacil/paslang/tree/423bcc43fecf2df752d99527e2089aeda8edc697).
For P827 convert the entire `ns` field to milliseconds. The P810 CSV
already reports microseconds and includes p95, p99 and maxima.
For P859b, group the raw rounds by series, language, body and pause.
Subtract 1,000 times `body_us` from `whole_ns` for net nanoseconds.
Sort each metric separately and divide by 1,000 for microseconds.
The other links include the source, compiler flags and controls for
the corresponding workload.
