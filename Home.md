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

On **23 December 2026**, Paslang had the lowest median in **96 of 96
comparisons** in each of two series on an AMD Ryzen 9 5950X.
We ran Paslang, Go 1.27.5 and Rust 1.100.1 on Linux 7.3.8. [Measured revision](https://github.com/garacil/paslang/commit/9064440ab433af5da00aec2688758b5f29fabae6).

[Terminal session timings and peak memory](Terminal-sessions)

[Plain HTTP timings and peak memory](Plain-HTTP)

[JSON API timings and peak memory](Json-API)

[Collector pauses and elapsed time](Collector-pauses)

[Concurrent allocation bursts with C, Go and Rust](Allocation-bursts) · [14.00 ms on four Ryzen 9 cores](Allocation-bursts#elapsed-time-and-pauses)

[Concurrent recursion timings](Concurrent-recursion)

[Cache replacement timings and peak memory](Cache-replacement)

[Stack growth, page faults and peak memory](Stack-growth)

[N-body, Mandelbrot, spectral norm and FASTA with C, Rust and Go](Numeric-benchmarks)

[Shared memory timings and round-trip latency](Shared-memory) · [Anonymous memory and mapping costs](Shared-memory#anonymous-memory-with-two-views)

[New dispatch measurements for active and parked workers](Parallel-dispatch)

[All 96 results](Performance-grid) · [How to reproduce them](Ryzen-9-reproduction) · [Individual rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) · [Earlier Ryzen 9 measurements](Benchmarks-Ryzen-5950X)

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
