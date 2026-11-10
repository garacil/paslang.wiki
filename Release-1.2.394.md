# Release 1.2.394

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.394)_

This release brings self-hosted builds, SQLite and networking libraries to
amd64 and arm64 on GNU/Linux. Packages include baseline compilers,
debuggers, units, documentation and executable examples.

## Build and install

- The compiler builds with a compatible paslangc. On a fresh machine,
  the source tree's architecture-specific assembly seed supplies the
  first compiler through GNU `as` and `ld`. The new compiler then rebuilds
  itself.
- Four distribution packages and one relocatable archive are available
  for each architecture. Both compilers and debuggers use `-cpu base`.
  The amd64 packages include the arm64 units for cross-compilation with
  GNU cross binutils.
- GNU/Linux kernel 6.13 or newer is required. Download the package for
  your architecture and verify it with the accompanying `SHA256SUMS`.

## Libraries

- `uses sqlite` adds a paslang implementation of SQLite 3.54.1 with
  `TSqlite`, prepared statements and the low-level `sqlite3_*` API. It
  shares database files with SQLite using rollback journals, WAL and
  POSIX locks. The guide covers transactions, callbacks, concurrent
  access and the build's extension coverage.
  [SQLite guide](https://github.com/garacil/paslang/blob/v1.2.394/docs/SQLITE_GUIDE.md)
- Networking includes an HTTP/1.1 client with cookies, an HTTP server
  with graceful shutdown, TLS 1.2 and 1.3 clients, SMTP submission, IMAP
  and MIME handling.
- The library adds XML and HTML readers, DEFLATE, ZIP, XLSX and PDF
  tools, plus UTF-8 and Windows-1252 codecs.
  [Core library and network](https://github.com/garacil/paslang/blob/v1.2.394/docs/MANUAL.md#16-the-core-library-and-pasnet)

## Compiler and runtime

- `safe` code uses typed `New` for allocation. The pointed-to type
  determines the allocation size and collector pointer map.
- With SysUtils in a program, handlers can catch supported checked
  failures and memory faults. Uncaught raises include source locations
  and a backtrace. Internal runtime units retain cooperative stack checks.
- On amd64, a property that reads an aggregate field and writes through
  a method preserves the full record, static array or wide set through
  copies, arguments and subsequent field or index access.
- The collector's stack maps remain ordered when cooperative call code
  is emitted out of line. SQL oracle checks report subprocess failures
  with their diagnostics.

## Upgrading

Rebuild your units and their importers with the new compiler. The current
interface format is `PASLANGI34`, which records imported type origins.
Replace old `.pi` and `.o` files together. Use typed `New` in `safe`
code that previously called `GetMem` or `FreeMem`.

## Verification

The full build, `make check`, `make self`, installation and
`make installcheck` passed. The arm64 checks ran under the project's
patched QEMU. All ten packages and archives passed `make check-release`.
It verified the compiler, debugger and manual contents and ran relocated
examples and debugger sessions for both targets, including Cortex-A53.

[Changes since v1.1.90](https://github.com/garacil/paslang/compare/v1.1.90...v1.2.394)


## Checksums

```
f0be0918f4789822e5f20b98d0b2eba4beff4d4400c6ea090bac394fd825c8d3  paslang-1.2.394-1-aarch64.pkg.tar.zst
330e9ca2f99a32ca81505b885055980f943e98f60e448a650e9b0a78da65b4bf  paslang-1.2.394-1-x86_64.pkg.tar.zst
ec78c8457a73cc537b286d5f7fd0b1cbc6666a429b9527a438cc5a6d34435070  paslang-1.2.394-1.aarch64.rpm
853c9923c714eb73b3fbbff9f9418828ee2b5ccafb9c73f37a10e416672f6dc7  paslang-1.2.394-1.x86_64.rpm
27b46fe09ac4d8387708f91a54d4ff151250b88e24cd1c96852a4a6739a54d46  paslang-1.2.394-aarch64-1.tgz
06384b59cd93afcf137397b068024d9db3e28f836810dc9c5ae54085471ad1fc  paslang-1.2.394-linux-amd64.tar.gz
1b8910b6f84ac9ae3f7ff5167b7c0e1621d19b4cbf8cf905597af98cb514548e  paslang-1.2.394-linux-arm64.tar.gz
9bcabd583915496f46e27f5a5a6623cce3e0711c8c70548b1986df9743a486fa  paslang-1.2.394-x86_64-1.tgz
31494618b837c57abadedd8f988759e477c13c7f02f9a3f4075bdaf7bb343bd2  paslang_1.2.394-1_amd64.deb
51208a77640c4a365e625d4d3ab8bcee655ef9a85b05476c8e4a48af1a1f89b2  paslang_1.2.394-1_arm64.deb
```
