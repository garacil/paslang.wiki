# Release 1.2.403

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.403)_

# paslang 1.2.403

P-256 and P-384 generator multiples are compiled constants. Key derivation,
signing and verification no longer build those tables on first use.
P-384 stores affine X/Y and reconstructs Z with a mask, retaining full-table
selection while reducing its table from 207,360 to 138,240 bytes. The runtime
remains pure paslang and gains no cryptographic provider dependency.

The development generator follows SEC 1's group law and SEC 2's curve
parameters. All 88,064 P-256 table bytes match the pinned official Go table.
A 169-command matrix independently recomputes all 2,816 points and exercises
every P-384 selector across eight CPU/inlining profiles. Four actual library
defects must fail after independent valid-point controls pass.

A 216-command controlled comparison preserves the public interface byte for
byte across all eight profiles and checks literal keys normally and under
GC stress on both architectures. On this machine, base first-call medians
decrease from about 26.002 to 0.126 ms for P-256 and 5.980 to 0.496 ms for
P-384. Three alternating whole-cold-process instruction medians decrease
from 476,614,400 to 1,960,063 and 92,761,438 to 6,956,337 respectively.
The base test executable decreases from 1,174,640 to 1,089,272 bytes, with
79,768 fewer allocated section bytes and unchanged BSS.

The `b45nist` pair checks one public-key derivation in a fresh process.
Against Go 1.27.3, 21 alternating rounds and five peak-memory measurements
per case pass the ordinary 0.99 time/memory budgets on native and base
profiles. Time ratios are 0.442/0.431 for P-256 and 0.314/0.313 for P-384;
peak-memory ratios are approximately 0.174/0.180 and 0.188/0.188.
These process measurements include runtime startup. Direct P-256 calls
and sustained derivation remain slower than Go; no general cryptographic
or Rust speed advantage is claimed.

Both official assembly seeds pass 190 commands, reproduce all 22
compiler/core/program assembly inputs in subsequent self stages, and
compile/run constant-table clients with the actual native and ARM compilers.
The compiled-interface format remains PASLANGI36.

Full build, the complete AMD64/ARM64 regression suite and the separate
self check pass with 3,607 source inputs unchanged. Installation and
installcheck pass; all 327 installed files match. Installed and relocated
SDKs each pass 428 parent commands plus 268 nested cycle commands using
the actual native and ARM compilers, including literal NIST keys normally
and under GC stress. All ten release formats and both relocated baseline
debugger protocols pass. Native/base runtime and debugger artifacts
reproduce byte for byte.


## Checksums

```
05a6c1ad564ed2b8e0227457489a6fbfc1c746bc86a52fedbde8857ced469f97  paslang-1.2.403-1-aarch64.pkg.tar.zst
d5c037ed866e4c5f65672dc39c2c8f3cce80c4682f95a68d42e35adc70035316  paslang-1.2.403-1-x86_64.pkg.tar.zst
4f44edb9456c523d3faaf4a9001dcc6aa7f4d9b781f4f0665049ffaa0b711e9d  paslang-1.2.403-1.aarch64.rpm
e0879d6d602f0d104624c4bc16010c4311a80dc21da3403beb129fe282a8bfb3  paslang-1.2.403-1.x86_64.rpm
00399fa573ce7c6cc05d362253a7397c6a426817579ec146e6c07d6ea9773725  paslang-1.2.403-aarch64-1.tgz
b5610a97b2831e39bdc68cb1c918d7a595483cf613d28241d97123e31af18f86  paslang-1.2.403-linux-amd64.tar.gz
fc190c2acab9dec854b65bc414fcbb1f2fbd39bde2c1a75ddc1922bc1ce56ebf  paslang-1.2.403-linux-arm64.tar.gz
904bf4a4e63b0a2d033d7cf380e54b6f0bbf6f0d6288c89be1ba4e6c29231f4b  paslang-1.2.403-x86_64-1.tgz
8ef313bc51dbe7d11863e8246865ad8c55469fb07a7efd2ee3a5fedd48558991  paslang_1.2.403-1_amd64.deb
8614c581bd2f0266b837300aa6fb7ac3b036316e4f091aca4a1851ad2be0a359  paslang_1.2.403-1_arm64.deb
```
