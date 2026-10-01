# Release 1.1.90

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.1.90)_

SysUtils is now a modern utility library for Pascal programs on GNU/Linux,
with checked decimal arithmetic, bounded memory access and APIs designed
to run from every pasroutine. Free Pascal supplies useful names and
compatibility references; it does not dictate unsafe legacy contracts.

## SysUtils

- `Currency` is an exact four-place decimal language type, not a floating
  alias. Arithmetic checks the full scaled Int64 range; conversion and
  formatting round once, with ties to even. Binary and decimal arithmetic
  meet only through explicit conversions. `StrToCurr`, `CurrToStr`,
  `FormatCurr`, the Try forms, scaled conversions and helpers share the
  same checked kernels. Both debuggers retain the decimal type.
- Files use sized buffers, checked descriptors and atomic close-on-exec.
  Positional IO, explicit directory bases, statx metadata with nanosecond
  times, owned directory cursors and atomic no-replace renames avoid
  historical buffer, layout and path-limit assumptions. Whole-file reads
  require a budget rather than trusting the file size.
- Environments are immutable values copied from the exec ABI. Processes
  receive separate argument arrays, explicit environments and directories;
  owned results distinguish spawn errors, exit codes and signals. Deadlines
  kill and reap the direct child. Temporary files and directories use
  kernel randomness and exclusive creation. Configuration paths follow
  explicit XDG roots.
- `TStringBuilder` has an exclusive owner, checked byte edits and independent
  snapshots. Immutable encodings validate UTF-8, UTF-16LE, UTF-16BE and ASCII
  strictly, with indexed errors and no silent replacement. C-string APIs
  use sized buffers; a `PChar` converted from a string owns its terminator.
- String and scalar helpers reuse the conversion and search kernels.
  GUIDs have explicit network byte order, strict canonical parsing, secure
  UUIDv4 creation and RFC 9562 UUIDv7 creation. ASCII byte classification
  never pretends to provide Unicode collation.
- System errors carry operation and path context in `TSysError`. The
  compatibility last-error slot belongs to the G, not to an OS thread.
  Format settings and mutable resources have explicit ownership contracts.

The manual's SysUtils inventory records each retained reference family,
the replacement for obsolete contracts and its executable examples and
tests. It explicitly omits unbounded pointer scans, silent truncation,
platform code-page guesses, Windows-only attributes and mutable global
environment or generator hooks.

## Runtime and compiler

Blocking kernel calls release scheduler capacity centrally, including
when every original M is occupied. Syscall handoff publication accounts for
pending workers before deadlock detection. Arm64 park/wake transitions
acquire/release transferred values and saved stack contexts, with LSE chosen
at compile time. Fork signal masking belongs to
the original M; the private child performs only raw setup until exec,
preserving ignored signals and resetting caught handlers. Failed poll
registrations return an error rather than parking forever.

Records have methods, constructors, properties and static members;
classes, records and helpers have scoped constants and types. `with` binds
its expression once, and compound assignments bind their destination before
a calling right-hand side can change indexes or grow a map. Imported
generic identities, exported aliases and core variadic kinds remain stable.
Anonymous arrays do not acquire a matching imported named type.
Concrete methods without bodies and non-string `ReadLn` destinations are
compiler errors. Control-flow exits from arm64 select arms preserve stack
maps, including in the internal debugger under GC stress.
The debugger stores stack-relative frames and next targets, so inspecting
locals remains valid after the hooked routine grows or relocates its stack.

## Examples and verification

The complete isolated `make check`, `make self`, `make check-arm64` chain
and the final `make check-release` have passed. Arm64 execution is tested
under QEMU, including its baseline and advanced CPU paths.

The new examples cover contextual errors, blocking IO, bounded files,
metadata, directories, paths, environments, processes, temporary resources,
system paths, builders, encodings, bounded text buffers, helpers, identifiers
and decimal calculations. They run from `make check` on both targets.

The gate includes clean strict FPC bootstrap and two actual native stages,
compiler self-reproduction, both CPU kernel paths, independent Linux and
Unicode oracles, injected syscall interruptions, handoffs and debugger
stack relocation, and the
11,005-case exact rational and IEEE Currency oracle. Family tests vary
inlining, CPU affinity and GC mode; stress tests verify GC roots, stack
growth, per-G errors, concurrent progress and resource cleanup.

## Migration

Recompile every unit: the interface format is `PASLANGI25`, including the
new Currency identity. Previous `.pi` files are rejected with the minimum
compiler required to rebuild them.

`Clear`, `Ln` and `Val` are reserved language words. Existing lazlang code
using `Clear`, `ln` or `val` as names must rename those declarations and
their uses before rebuilding. Builder methods use explicit Pascal names
such as `Reset` rather than taking a reserved word.

Raw pointer and untyped file-buffer callers must migrate to sized buffers.
Binary floats require explicit conversion to or from Currency. Shared
mutable objects still require ownership or synchronization: pasroutine
compatibility is not automatic race freedom.

## Packages

The release provides compiler and debugger binaries, rebuilt core and
library units, the manual and examples for amd64 and arm64. Each target
has a relocatable archive and Debian, RPM, Arch and Slackware packages.
`SHA256SUMS` accompanies every asset.
`make check-release` validates all ten package formats, exact binary/manual
contents and both relocated compilers running the new executable examples.
Both debuggers are independently rebuilt for the baseline CPU and compared
byte for byte. The packaged compiler/program/debugger protocol is tested on
both targets, including Cortex-A53 without LSE for arm64.

## License

Copyright (C) 2026 Germán Luis Aracil Boned. GPL-3.0-or-later; the runtime
library with the paslang Runtime Library Exception; documentation under
GFDL-1.3-or-later. The packages include the complete license texts.


## Checksums

```
be2c6865a0cb71297b4aa900364c42563d7e55f978b7b82a85b0b0f3efab2798  paslang-1.1.90-1-aarch64.pkg.tar.zst
8fba7314ad5cad7b0afd3d6ac4d0c340ddfd2219cb22440282c1a5d9141fe0c5  paslang-1.1.90-1-x86_64.pkg.tar.zst
66235e0c66b36a808763738c185976e48e6d9b204360fe613aa6da5162b1413f  paslang-1.1.90-1.aarch64.rpm
5e1cc983786c81a6c9341f9806d32f8d64b47aff9f1a0647bb2e041900adaedd  paslang-1.1.90-1.x86_64.rpm
bd7e684f450c8470e204b2464254e2a6c2dc35e74a53e38e4055722f59e18331  paslang-1.1.90-aarch64-1.tgz
33a38abf1b5deed74be24288777e1ea491714b65303e666bdcc86ac477b70dae  paslang-1.1.90-linux-amd64.tar.gz
bf8a4bd6446ff48d12aa417989571bfcae6b0a6db654d7a4587f5dbfc14bfa12  paslang-1.1.90-linux-arm64.tar.gz
7041ad37d4836e0b1f6284ea0f33a700dd44b962118b2dfca230b8b2dd3be2ca  paslang-1.1.90-x86_64-1.tgz
89eaed87a67c41a19b0605875394ecf441c7e605cecd893d70e578a269626531  paslang_1.1.90-1_amd64.deb
4bca84e7a967e640e875fc1936450bd10e7d5e6e8a7a647f9df928c1e745f078  paslang_1.1.90-1_arm64.deb
```
