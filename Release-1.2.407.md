# Release 1.2.407

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.407)_

# paslang 1.2.407

UInt32 addition, subtraction, multiplication, bitwise operations and negation
produce canonical 32-bit register results directly on amd64 and arm64.
Wider result contexts, signed values, modulo-64 shift counts, operand
evaluation order and the original memory-read widths retain their contracts.
Constant products share width-aware recipes with separate width/tune caches.

ARM bitfield extraction uses UBFX when its source and mask prove it valid.
Portable CRC accumulation uses UInt32 with four-byte table XOR forms on amd64
and shifted-register EOR on arm64. MD5, SHA-1, SHA-256 and both CRC loop bodies
contain fewer instructions on both architectures. Hardware hash kernels and
compile-time CPU selection retain their existing contracts.

Forty alternating paired rounds and five memory samples per side on a
Ryzen 7 4800H show about 16% less elapsed time for base SHA-1, 8% less for
the combined SHA-256/CRC-32C workload, and 5% less for MD5 than 1.2.406.
The base IEEE CRC workload is about 0.34% slower despite fewer instructions;
base combined-hash peak RSS is about 0.3% higher. The full tables retain
these observations. Three of ten Go comparisons pass the unchanged strict
budgets; seven fail and remain tracked by P232 and P248. These hash programs
have no audited Rust twins yet.

Focused validation passed 136 builds and 272 normal/GC-stress executions,
then 32 integrated builds, 120 executions and 12 ELF selection checks.
Twenty intended compiler regression controls were detected through 21
successfully built compiler variants and 51 targeted program builds/runs.
Original failed/unselected attempts and corrected checker evidence remain
retained; exact source, SDK, linked objects and artifact identities were checked.

[Full measurements](https://github.com/garacil/paslang/wiki/Benchmark-Results-P548-407)
include every paired round, quartile, complete output and memory sample.

Full native and arm64 checks passed, including GC verification, stress and
memory poisoning. Native and arm64 self-builds passed. Both official
1.1.157 assembly seeds built successfully; the amd64 seed also built the
current compiler. ARM execution was validated under QEMU.

All ten release formats passed relocation and debugger checks. Independent
package audits verified 2,430 SDK bindings across fifteen profiles. The
327-file installation matched its verified stage, and six base/optimized
profiles passed using the actual installed compilers from an external
directory with SDK overrides removed.


## Checksums

```
300359fb5da2b227f291f139b4c47ed4f44438441ad231df7a2abc45852cf78c  paslang-1.2.407-1-aarch64.pkg.tar.zst
4624fa825e7d094564e9404881a0a78560063dff9d5568a00e8074b5745e5bcf  paslang-1.2.407-1-x86_64.pkg.tar.zst
db7ac47b372d35759ce8cf32c2dbeece28532ef82ba03f4b0daae1069b574d47  paslang-1.2.407-1.aarch64.rpm
aab78f6f57fc948cbe159a48af29449a46df8b23bf614d589bf2ca5492b45953  paslang-1.2.407-1.x86_64.rpm
e6245c3bd7bf9d6cb92655638af81b1e2e7301e1a487555cbc4ee3d5b3d59ee6  paslang-1.2.407-aarch64-1.tgz
6c51ebe291e3aa86140f4eeb371840d4a67c2218f3f337e57f00daf484cd3fda  paslang-1.2.407-linux-amd64.tar.gz
29f58142849a3c0c62cc778ccb88cf9ad538254b20abf7d87ccd0b049bfc44a8  paslang-1.2.407-linux-arm64.tar.gz
d69784fd807ac899fa6321455b42abf04d2ce1812396d705d0058abfe0c4af1e  paslang-1.2.407-x86_64-1.tgz
682445e753a662b114c0a9bb41e61528fdf7404c7b5d1e8c228b09fa56364fa6  paslang_1.2.407-1_amd64.deb
e2ab620199717bf89859ee9ab98d7aebf0d8960d8d876bc684b705b0ec1c480a  paslang_1.2.407-1_arm64.deb
```
