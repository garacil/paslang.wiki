# Release 1.2.400

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.400)_

# paslang 1.2.400

Scoped declarations keep distinct assembler identities even when their
underscores previously joined into the same name. A program's `a_b`
can coexist with unit `a`'s `b`, and separate units, class members,
helpers, nested routines, operators and value/reference overloads keep
their defining scopes. Pascal name lookup remains case insensitive.

The compiler owns a tagged, length-framed encoding. Compiled interfaces
retain opaque declaration identities; aliases, reexports and generic
origins retain their contracts. Runtime core calls, line/debug tables,
stack maps and assembly checks use the same identities. Programs gain
no name registry, runtime lookup or execution dependency.

Compiled units now use PASLANGI35. Rebuild earlier `.pi` and `.o` files,
including every CPU variant; the compiler identifies the stale unit.
Direct inline-assembly references to generated linker symbols also need
the scoped spelling; literal assembler labels retain their spelling.
Both published bootstrap seeds still build the compiler. On amd64 and
actual ARM compiler execution under QEMU, subsequent self stages produce
identical assembly for all 22 compiler/core/program inputs.

The namespace matrix checks separate imports, reversed import order,
case-only duplicates, exact framing, old/future interface rejection,
implementation-only stability, and normal/GC-stress execution across
both architectures, CPU profiles and inline levels. Five actual compiler
defect controls are detected. Controlled matching-CPU core/library
instruction streams are unchanged; no Go or Rust speed win is claimed.

The full build, amd64/arm64 test suite and separate self-compilation check
pass. A 248-command controlled comparison preserves all 16 application
instruction streams, allocated section bytes and ELF load sizes. Complete
ELF files grow by 624–1,832 bytes. The recorded SysUtils compiler profile
uses 0.064% more instructions; the compiler grows by 23,208 bytes.

Installed and relocated SDKs each pass 266 client checks with both actual
compilers, including signing, namespace separation and exact fatal lines.
All ten package formats and both baseline debugger protocols pass. Native
and base artifact variants reproduce exactly.


## Checksums

```
1cf8ce458b9f3f1684bcf8efedba7c659b86d9203780f8fd4f3d484b6a782ce7  paslang-1.2.400-1-aarch64.pkg.tar.zst
060c39318e7bb60b6bfce7d70861c70983d1ff7db8b4842aef0c36e02b3daf51  paslang-1.2.400-1-x86_64.pkg.tar.zst
357e0a5e40d694a3521cccf25d7194ffeab54fff1beb2b273704358d22abc1b9  paslang-1.2.400-1.aarch64.rpm
59833468e5c5f909f239b96eeadd8c1a31ecc3735ea72831311fa8a256dda3d4  paslang-1.2.400-1.x86_64.rpm
a7a4a812d7b2c36d5c092492bdf1aaf73f690ec0968429143715c189e4e09866  paslang-1.2.400-aarch64-1.tgz
ef14c2a961e816aad17c341d54694f809ffca081ca5d6bbd1320ab3f7bdeb9ab  paslang-1.2.400-linux-amd64.tar.gz
709a8e7e2abf82fba8651aaeb9a6ee376495bceef50bfff55598dcae46bd0a58  paslang-1.2.400-linux-arm64.tar.gz
28b64f9b5bebed1e090846ebf66b5b246a200dff47633c0f82dbeece1a436377  paslang-1.2.400-x86_64-1.tgz
74e59936f3469f0055a4dcfb3fa0e82efbc46dee47b58716d17273034fdbd0ee  paslang_1.2.400-1_amd64.deb
cfceed50c4f641af3ae07568dbbe82a00a5f0958f6ec3827d8f4b013cc826fe0  paslang_1.2.400-1_arm64.deb
```
