# paslang

**A new Pascal on a Go-shaped engine.** The syntax and the essence stay Pascal;
underneath, thousands of lightweight routines run on a few operating-system threads,
stacks grow on demand, and I/O parks a routine instead of blocking a thread. The
compiler, the runtime and the library are written in paslang itself and emit native
code for GNU/Linux on amd64 and arm64, with no libc and no C runtime.

```paslang
program hello;

begin
  WriteLn('hello world');
end.
```

**[Download release 1.1.90](https://github.com/garacil/paslang/releases/tag/v1.1.90)** · **[Installation](Installation)** ·
**[The manual](Manual)** · **[Examples](Examples)** · **[Benchmarks](Benchmarks)** ·
[Source code](https://github.com/garacil/paslang)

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
- **The network.** TCP and UDP over both address families, Unix-domain sockets, a
  resolver and DNS messages, all on parked routines: a server of tens of thousands of
  connections is that many small stacks. ([Core library and network](Core-Library-and-Network))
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

## Speed

paslang's time over Go's for the same program on the same machine, the median of
forty alternating rounds ([details](Benchmarks)):

| Channels | Hash map | Narrow integers | Pointers | Routines | String map | Strings | Ordered tree | Loop | Rotations | SHA and CRC |
|---|---|---|---|---|---|---|---|---|---|---|
| 0.31 | 0.79 | 0.80 | 0.89 | 0.90 | 0.92 | 0.94 | 0.95 | 1.00 | 1.01 | 1.01 |

HTTP and terminal servers with 10,000 clients take 0.57 and 0.55 of Go's time.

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
12. [Sync: mutex, rwmutex, waitgroup, cond, once](Sync)
13. [Strings and hashing](Strings-and-Hashing)
14. [Reals and the calculation set](Reals-and-the-Calculation-Set)
15. [The core library and pasnet](Core-Library-and-Network)
16. [The clock, chance and order](Clock-Chance-and-Order)
17. [SysUtils](SysUtils)
18. [The runtime model](Runtime-Model)
19. [Limits and differences from other Pascals](Limits-and-Differences)
20. [Reserved words](Reserved-Words)
21. [Command reference](Command-Reference)

## Design and reference

- [Types and the ABI](Types-and-the-ABI)
- [The heap and the collector](The-Heap-and-the-Collector)
- [Quad: IEEE binary128](Quad)
- [Kernels and -cpu](Kernels)
- [Vision](Vision)
- [Constraints](Constraints)
- [paslangc --help](Compiler-Help)
- [Benchmarks against Go](Benchmarks)
- [Release 1.1.90](Release-1.1.90)
- [License](License)

## Author

paslang is written by Germán Luis Aracil Boned.

## License

paslang is free software under the GNU General Public License, version 3 or
any later version; its runtime library carries the paslang Runtime Library
Exception, so a program compiled with paslang goes under the terms its author
chooses. The documentation is under the GNU Free Documentation License,
version 1.3 or later. See [License](License).
