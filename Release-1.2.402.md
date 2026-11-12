# Release 1.2.402

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.402)_

# paslang 1.2.402

Compiled units can use each other through an implementation dependency.
Public imports finish before private links are traversed; a cycle made
entirely of interface imports remains an error, including a source cycle
concealed by an older compiled interface. Initialization and finalization
retain their source order, with each object linked once.

PASLANGI36 separates public USE records from private LINK records and
serializes the reachable public type graph with stable identifiers.
Unused implementation types stay private and do not change the public
checksum. Each unit records its direct and implicit core dependencies;
transitive dependency checks remain recursive. Missing or stale units
are diagnosed before a client can run.

Rebuild earlier `.pi` and `.o` files together, including CPU variants.
Source that used a routine through another unit's private implementation
import must name its defining unit directly. The examples, SQLite guide
and affected fixtures use explicit imports.

The permanent cycle matrix passes 536 commands across eight CPU/inlining
profiles. The 577-command namespace and 297-command class-value gates pass.
Eight actual compiler defects are caught in 148 proof commands with valid
unit/runtime controls. A further 234-command chain matrix checks unique
public types/origins, private-type exclusion, bounded metadata growth,
literal runtime clients and ten corrupted-metadata controls.

Both official assembly seeds pass 182 transition commands and reproduce
all 22 compiler/core/program assembly inputs in subsequent self stages.
A 356-command controlled comparison preserves 16 complete application
executables byte for byte. SDK interface bytes decrease by 18.7–18.9%;
dependency rows decrease from 688 to 608 per architecture. Three alternating
SysUtils profiles use about 2.03% fewer compiler instructions; the native
compiler grows by 17,536 bytes. These results establish no general Go/Rust,
wall-time or RSS advantage.

Full build, the complete AMD64/ARM64 regression suite and the separate
self check pass with 3,602 source inputs unchanged. Installation and
installcheck pass; all 327 installed files match. Installed and relocated
SDKs each pass 408 parent commands plus 268 nested cycle commands using
the actual native and ARM compilers. All ten release formats and both
relocated baseline debugger protocols pass. Native/base runtime and
debugger artifacts reproduce byte for byte.


## Checksums

```
be00fa9236d64ebbeab040156cbb31344b3bd37087ef5bdda53da3c9c54f7029  paslang-1.2.402-1-aarch64.pkg.tar.zst
57c9f057cf4b3dd187856a7038a844c589acedd8fd5bbfe4b4975db0a5e601af  paslang-1.2.402-1-x86_64.pkg.tar.zst
dc20c54172c7cfd8d6b08569005b01c3e22619ba14068d7895e6f33fbec0254b  paslang-1.2.402-1.aarch64.rpm
ef899288464fa769f4942fe9ce7b762523d448eba809c4f77cce42e5c898ba02  paslang-1.2.402-1.x86_64.rpm
63b01e683d4d745fe8af4d0b459244108fcf35231dce5c538e5f78b85d8694b7  paslang-1.2.402-aarch64-1.tgz
93112ffd36dabc5e7aee36b590807815842bb7cc1678e7662102bc761bbd507f  paslang-1.2.402-linux-amd64.tar.gz
7bf79d10f7315e5d17c0585fc325744a59037cdda1343e4f22b9a23a36dbf8af  paslang-1.2.402-linux-arm64.tar.gz
017335b8c4fefc4622b54068f24d81f82656afd2132cc3b7da2f75dc3037a778  paslang-1.2.402-x86_64-1.tgz
7b86b24db9dea26e4bf569bf8bb224afd87060a8717670ca833c573fd7c92157  paslang_1.2.402-1_amd64.deb
9332fc39cd499214e26a1bb69cabdfe84614fe312994bc88e590dd458b7c7528  paslang_1.2.402-1_arm64.deb
```
