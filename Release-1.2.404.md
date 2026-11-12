# Release 1.2.404

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.404)_

# paslang 1.2.404

The compiler now opens with concise plain-text usage: a build/run example,
output defaults, common options, help topics and the documentation link.
`-h` shows that summary; focused help prints its own section.
`-v` and `--version` begin with a parseable version line followed by
target, processor, copyright and license metadata.

Unknown help topics report an error on standard error and exit 1.
Build options without a source file also fail. Successful help writes to
standard output and exits 0. README, help guide and generated manual agree.

The final CLI matrix passes 84 commands on native, baseline amd64 and actual
ARM compilers, including real executable/object/unit examples. Both official
assembly seeds pass 190 commands and reproduce 22 assembly inputs per
architecture. A controlled 64-command comparison preserves 16 complete
application ELFs across eight CPU/inlining profiles. Default help decreases
from 2,123 to 935 bytes; the compiler decreases by 1,048 native or 1,056
baseline bytes. These observations establish no application or Go/Rust
speed advantage. Compiled interfaces remain PASLANGI36.

Full build, check and self-build pass with 3,608 unchanged source inputs.
Installation and installcheck pass; all 327 installed files match the build.
Installed and relocated SDKs each pass 428 client commands, 268 nested
cycle checks and 56 CLI commands using the actual compilers and default
unit paths. All ten package formats, both relocated debugger protocols
and exact native/baseline artifact reproduction pass.


## Checksums

```
b20edc5b6e8a0a2d667e5d1018f96e9f029a738aa9582931d6d69d4325fb10e8  paslang-1.2.404-1-aarch64.pkg.tar.zst
6ed5e5eaed3b78cb8a3667a308528900c161e220f4fe2f65fa87e21a4fb07664  paslang-1.2.404-1-x86_64.pkg.tar.zst
f261c04ba21d6fc2f82168a765ab84884acf28db87684a09d90b11f83ce58e53  paslang-1.2.404-1.aarch64.rpm
a9ef4b400e20f832bf05db364ba69ffedd70a7d6cf4e70084cff2dd26cc7ff3f  paslang-1.2.404-1.x86_64.rpm
7b5b3e34af66dd3354992695beaeb36887b2d68bbb0566c56bfb5ab743d849a9  paslang-1.2.404-aarch64-1.tgz
7e6d66f287cc1f36a9c21c2f8e84694269ec6558846b7155df9a9cc752845be5  paslang-1.2.404-linux-amd64.tar.gz
4609859c867553c68522b8ea8400caa187875e99ccc513904a61cbacace7275e  paslang-1.2.404-linux-arm64.tar.gz
5a2bf6ab2d3af2e8f9f65ea9cd4f855d1f92f5608122d3e51d432b5d0b1fa960  paslang-1.2.404-x86_64-1.tgz
7452f67d52a463b03fba7dd34d803fcc97793c914ee5ed413a278aec3f2ac786  paslang_1.2.404-1_amd64.deb
85fb00913afb1b30a9e65523974bc6beac841a50aac68f37836f2e4570066df6  paslang_1.2.404-1_arm64.deb
```
