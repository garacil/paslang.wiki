# Paslang, Go and Rust on the Ryzen 9 5950X

[Benchmark index](Benchmarks) · [Earlier performance grid](Performance-grid) · [Reproduction guide](Benchmark-Harness)

Paslang finished the four-worker string test in **4.062 ms** with the
host page policy and **5.819 ms** with transparent huge pages disabled.
Rust had the lowest median for cached and direct reads. The 16-worker
test had two different leaders. Go started the last worker earliest and
Rust returned to the caller with the least overhead at a 200 µs pause
and 100 µs per body.

All times below were measured on Linux amd64, December 16–18, 2026,
on the same 16-core, 32-thread AMD Ryzen 9 5950X with Go 1.27.5 and
Rust 1.100.1. Each test links to the source revision for that milestone.
The measurements span several paslang compiler builds. ARM64 under
QEMU supplied correctness checks only. The older Ryzen 7 4800H
measurements have their own [table](Performance-grid).

Lower elapsed time is better. Unless otherwise marked, each value is
a median. A slash separates independent series in run order. Small
differences with overlapping quartiles can reverse on another run.

## Embedded text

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

[P810 programs and commands](https://github.com/garacil/paslang/blob/4bd5d4db170246ff6da7c267ab9a08617d60b17d/scripts/bench/parallelfor/README.md) · [Download P810 CSV](https://raw.githubusercontent.com/wiki/garacil/paslang/p810-dispatch.csv)

One caller ran slot zero alongside 15 helpers. Persistent workers could
spin for 1,500 µs before parking. The caller spun between calls.
Each case discarded 50 warm-ups and recorded 2,000 rounds, or 300 for
pauses of 8 ms or more. The table shows microseconds. The last start
is the latest entry among all 16 bodies, including the caller's. Net time runs through the join and return, less
one nominal body duration.

| Body / pause in µs, metric | paslang | Go | Rust |
| --- | ---: | ---: | ---: |
| 20 / 0, last start p50 | 0.900 | 0.660 | 1.070 |
| 20 / 200, last start p50 | 0.920 | 0.630 | 1.160 |
| 20 / 200, last start p99 | 18.580 | 1.810 | 2.340 |
| 100 / 200, last start p50 | 0.920 | 0.630 | 1.120 |
| 100 / 200, last start p99 | 2.151 | 2.080 | 1.880 |
| 100 / 200, net p50 | 1.332 | 61.283 | 1.272 |
| 100 / 700, last start p50 | 0.920 | 0.700 | 1.110 |
| 100 / 8,000, last start p50 | 39.710 | 110.812 | 15.340 |

For a 100 µs body after a 200 µs pause, launching fresh pasroutines
and joining a wait group took 101.182 µs to reach the last start.
The reusable team took 0.920 µs. The Go implementation joins with a
wait group. Rust and paslang let the caller spin for up to 32 µs
during the join. The CSV also records the manual paslang control
and a C team that spins continuously. Its CPU use differs from the
teams that park. Each percentile uses sorted index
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
For P807 and P812, divide the batch duration by the operation count
for per-operation rows. For P823a divide `nanoseconds` by `count`.
For P827 convert the entire `ns` field to milliseconds. The P810 CSV
already reports microseconds and includes p95, p99 and maxima.
The other links include the source, compiler flags and controls for
the corresponding workload.
