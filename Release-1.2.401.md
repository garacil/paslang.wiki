# Release 1.2.401

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.401)_

# paslang 1.2.401

Implicit class values accept nil, aliases of the same class, and
conversions from a descendant to an ancestor. Unrelated classes,
implicit narrowing and implicit object/scalar mismatches are compile
errors in assignments, value/const arguments, results, fields and
collection elements. Diagnostics retain the conversion's source line.
Forward classes are checked once their ancestry is complete.

Interfaces, declared implicit operators, explicit views, checked `as`,
class-to-Pointer conversions and exact var/out parameter types retain
their contracts. SQLite's connection entry declares its actual b-tree
handle through a forward declaration. Valid class conversions add no
application runtime check. Recompile earlier source bodies to apply the
static checks; importing old compiled bodies does not recheck them.
The compiled-interface format remains PASLANGI35.

The permanent matrix passes 297 commands across both architectures,
CPU profiles and inline levels, including GC stress and a single
scheduler CPU. Seven actual compiler defect controls are caught in
170 commands. Across eight profiles, 32 complete assembly files and
16 complete executables match the preceding compiler byte for byte.
A controlled SysUtils comparison with three alternating runs per compiler
uses about 0.14% fewer compiler instructions; timing and small RSS differences establish no
speed or memory win. No Go/Rust comparison is claimed.

The full build, amd64/arm64 test suite and separate self-compilation check
pass against all 3,574 frozen source inputs.

Installed and relocated SDKs each pass 406 client checks with both actual
compilers, including 27 rejected class-conversion contexts per target and
inline level. All 327 installed files match. All ten package formats and
both baseline debugger protocols pass; native/base artifacts reproduce
exactly.


## Checksums

```
ad1cd2863347b6b3fb66283048320628a4bf1727d1dd5366b65c47c2646d2127  paslang-1.2.401-1-aarch64.pkg.tar.zst
3206fe1789d6d1a335447988b7bc0ae16884c320e413d4f11b61c4b6c0747988  paslang-1.2.401-1-x86_64.pkg.tar.zst
5500d98dd2397ffaa9de4167ececbdeeb57d3978cee6e1c0c8c9b8145d361bfe  paslang-1.2.401-1.aarch64.rpm
f0c690e5ee0ae5f49aea631a3896092a8c91961e94f174eafee241c7733f35ae  paslang-1.2.401-1.x86_64.rpm
0eac2bf46b9803333efa4581b5b1a4df0ff17f372954171d488ab0d993c968df  paslang-1.2.401-aarch64-1.tgz
26176a4c1e7aa6e86ef6936759b51ac953fc496266ee22eec28b37f869ab37f1  paslang-1.2.401-linux-amd64.tar.gz
cdc1aa17aaded90a6b02e1f194c837ddb771e2802161474d43f0e72c07f95731  paslang-1.2.401-linux-arm64.tar.gz
da3531df1af385419b766a05f80a1039fc04c63e55d7cf764529df597d557829  paslang-1.2.401-x86_64-1.tgz
4c91cc70713f10766365c3a7419f188ff23851cbdc4d2f0328caddd7d038be73  paslang_1.2.401-1_amd64.deb
8a5c635a6106798c79366c4be6da3ccfcd7303ec5ed9d4cd9caa7ab0dfd44345  paslang_1.2.401-1_arm64.deb
```
