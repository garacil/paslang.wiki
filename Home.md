# paslang

**A new Pascal on a Go-shaped engine.** Lightweight pasroutines share OS threads,
grow their stacks on demand and park while waiting for pollable I/O. Blocking
kernel calls release scheduler capacity so other pasroutines can run. The
self-hosted compiler emits native Linux executables for amd64 and arm64,
with a garbage collector and direct system calls.

```paslang
program hello;

begin
  WriteLn('hello world');
end.
```

**[Download release 1.3.3](https://github.com/garacil/paslang/releases/tag/v1.3.3)** · **[Installation](Installation)** ·
**[The manual](Manual)** · **[Examples](Examples)** · **[Benchmarks](Benchmarks)** ·
[Source code](https://github.com/garacil/paslang)

Run `paslangc` or `paslangc -h` to see the compiler release, concise
usage summary and build example. Use `paslangc --help <topic>` for a
focused reference and `paslangc -v` for version, target and processor
metadata. Help is plain
text; errors go to standard error with a failing exit status.
[Compiler help](Compiler-Help)

## What the language has

- **Routines and channels.** `pas f(x)` starts a routine; channels, `select`, `mutex`,
  `rwmutex`, `waitgroup`, `cond` and `once` are part of the language, with
  `lock ... do` and `once ... do`. ([Concurrency](Concurrency), [Sync](Sync))
- **Collections in the language.** Maps (`map[K] of V`), ordered trees
  (`tree[K] of V`, `tree of K`, with rank and ranges), heaps (`heap of T`) and
  `store`, a key-value store on disk. ([Maps, trees, heaps and the store](Maps-Trees-Heaps-and-the-Store))
- **Strings and hashing.** Unbounded UTF-8 strings, and `Sha256`, `Sha1`, `Sha512`,
  `Sha3_256`, `Md5`, the HMACs, `Crc32`, `Crc32c`, `XxHash3` and more, each on the
  processor's own instructions where it has them. ([Strings and hashing](Strings-and-Hashing))
- **JSON.** Immutable documents, typed encoding and decoding, checked constants,
  patching and streaming. [JSON](JSON)
- **Networking and mail.** TCP, UDP, Unix-domain sockets, DNS, HTTP, TLS clients,
  SMTP, IMAP and MIME. [Core library and network](Core-Library-and-Network)
- **Public-key cryptography.** P-256/P-384 ECDH, ECDSA verification and RFC 6979
  signing with fixed-width raw ES256/ES384 components, plus private-key
  generation from the kernel CSPRNG. [Cryptography](Core-Library-and-Network)
- **SQLite and document formats.** SQLite database files, rollback journals and WAL,
  XML, ZIP, XLSX and PDF. [SQLite guide](SQLite)
- **The processor chosen at compile time.** `-cpu` picks the instructions; a word with
  a kernel has a body for the processor's extensions and a plain one, and nothing is
  tested at run time. ([Kernels](Kernels))
- **Numbers.** 64-bit `Integer`, the narrow integers at their width, `Single`,
  `Double`, `Quad` (IEEE binary128 in software) and checked exact decimal
  `Currency`, vectors, bit words.
  ([Values and types](Values-and-Types), [Quad](Quad))
- **SysUtils.** Bounded files, exact metadata, explicit-base paths,
  immutable environments, owned processes and deadlines, secure temporary
  resources, strict encodings, owned builders, UUIDs and decimal formatting.
  Every family has documented ownership and pasroutine contracts.
  ([SysUtils](SysUtils), [Examples](Examples))
- **Classes and exceptions with objects.** Every class descends from `TObject`;
  `raise` carries an object of any class, and an `except` part picks it by class with
  `on E: T do` handlers. ([Classes and interfaces](Classes-and-Interfaces), [Errors](Errors))
- **A collector** that reads compiled frames through the compiler's stack maps and
  marks in parallel. ([The heap and the collector](The-Heap-and-the-Collector))
- **A debugger inside the executable.** A program compiled with `-debug` runs into a
  console on its terminal with `--debug-mode`, stopped before its first statement:
  breaks, step, next, continue, print, backtrace, list, and Ctrl-C to stop it. Or it
  waits with `--debug-listen <socket>` for `--debug-attach <socket>` or `pasdbg`
  from another terminal. ([The console](Runtime-Model#the-console),
  [the protocol](Runtime-Model#the-debugger-inside-the-executable))
- **Inline assembly** per machine, routines put in place by measure (`-inline`), and
  only the code a program reaches linked. ([Routines](Routines), [Command reference](Command-Reference))

The examples include HTTP, DNS, FTP, NTP, WebSocket, chat, terminal and proxy servers,
each with a self-test of thousands of clients in one process. ([Examples](Examples))

## Benchmarks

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

[Where paslang is faster](Performance-grid) gives timings for strings, channels, sockets and computation, plus a grid of all 47 benchmark programs. [Earlier Go comparisons](Benchmarks) · [How to reproduce the results](Benchmark-Harness)

<!-- P548407 results navigation -->
[UInt32 hash results for 1.2.407](Benchmark-Results-P548-407) · [Exact raw JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/benchmark-results-p548-407.json).
Forty alternating pairs and five RSS samples per side; strict Go verdict: 3 PASS / 7 FAIL.
Raw SHA-256: `c178141c3dea28251fb0fed57e574ecbca12c828334db25f6668a8927a4d36d5`.
<!-- End P548407 results navigation -->

## The manual

1. [Getting started](Getting-Started)
2. [Programs and units](Programs-and-Units)
3. [Values and types](Values-and-Types)
4. [Control flow](Control-Flow)
5. [Routines](Routines)
6. [Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices)
7. [Classes and interfaces](Classes-and-Interfaces)
8. [Generics](Generics)
9. [Errors: raise, try, finally](Errors)
10. [Routines that run concurrently: pas, channels, select](Concurrency)
11. [Maps](Maps-Trees-Heaps-and-the-Store)
12. [JSON](JSON)
13. [Sync: mutex, rwmutex, waitgroup, cond, once](Sync)
14. [Strings and hashing](Strings-and-Hashing)
15. [Reals and the calculation set](Reals-and-the-Calculation-Set)
16. [The core library and pasnet](Core-Library-and-Network)
17. [The clock, chance and order](Clock-Chance-and-Order)
18. [SysUtils](SysUtils)
19. [The runtime model](Runtime-Model)
20. [Limits and differences from other Pascals](Limits-and-Differences)
21. [Reserved words](Reserved-Words)
22. [Command reference](Command-Reference)

## Design and reference

- [SQLite in paslang](SQLite)
- [Types and the ABI](Types-and-the-ABI)
- [The heap and the collector](The-Heap-and-the-Collector)
- [Quad: IEEE binary128](Quad)
- [Kernels and -cpu](Kernels)
- [Vision](Vision)
- [Constraints](Constraints)
- [paslangc --help](Compiler-Help)
- [Benchmark comparisons](Benchmarks)
- [Benchmark harness](Benchmark-Harness)
- [Release 1.3.3](Release-1.3.3)
- [License](License)

## Author

paslang is written by Germán Luis Aracil Boned.

## License

paslang is free software under the GNU General Public License, version 3 or
any later version; its runtime library carries the paslang Runtime Library
Exception, so a program compiled with paslang goes under the terms its author
chooses. The documentation is under the GNU Free Documentation License,
version 1.3 or later. See [License](License).
