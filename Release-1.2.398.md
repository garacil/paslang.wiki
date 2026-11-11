# Release 1.2.398

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.398)_

# paslang 1.2.398

Runtime failures inside an inlined expression now report the line of the
operation that failed, matching a build with inlining disabled. This
covers constant and variable index checks, integer division, checked
conversions and nil-pointer reads in programs and units. Arguments
retain their own source positions.

The inliner keeps the callee's expression positions. Constant indexes
that fail in place also retain the operation's line. The existing
nil-method regression uses ordinary expression inlining without its
former recursive-call workaround. The README, manual and generated HTML
describe the corrected behavior.

Validation includes program/unit failures in the main routine and
pasroutines, eight CPU/inlining variants under normal, disabled and
stressed collection, source tables checked against the assembler, and
actual GDB and built-in debugger break/next checks on amd64 and arm64.
Five actual compiler defect controls are detected on their affected
targets. The separate development golden run passed 552 amd64 and 515
arm64 tests. All ten package formats passed validation, and 42 additional
commands exercised the actual relocated compilers, default SDK units,
constant-index failures and ECDSA signing on both architectures.

The full build, regression suite and compiler self-build passed on both
architectures. All 3,524 frozen source files stayed unchanged. Installation
and installcheck passed, all 327 installed artifacts match the validated
build, and 42 installed-SDK client commands passed on both architectures.
The native and baseline release artifact variants were reproduced exactly.

No Go or Rust speed advantage is claimed by this source-line correction.


## Checksums

```
06020850f0322d2d4d463d15b516f0b3309abff55e851ee9b83d8e76973f9fff  paslang-1.2.398-1-aarch64.pkg.tar.zst
343b9f5c53a2817ec8e699659e9ddb83c01bcb255dc1108c4fe1687a4cfc7eb9  paslang-1.2.398-1-x86_64.pkg.tar.zst
81410277f7febc0daccc0a5088ffc06c05383ce97b37b454e3d131920ecb2d80  paslang-1.2.398-1.aarch64.rpm
02e7933ab21e598354f22a991faab94e66b16183f9a1655d02f665e84fe8cf69  paslang-1.2.398-1.x86_64.rpm
145b28a64bc7be157d36d31f7572930501f147c3a84e15157e855e6b6f3817ca  paslang-1.2.398-aarch64-1.tgz
5fa2b23e4c6ac625fcae6a5d6fc9908faf466ce4977a6215f67715db904328a3  paslang-1.2.398-linux-amd64.tar.gz
559b8651291f80a77a93d46790e2abd4598851707cd8f9aa331d0b0bd143fae1  paslang-1.2.398-linux-arm64.tar.gz
928c59d3e3ed3d684a0a2e85eb681311ab8d572af4ce11a1d4f5eb9cd23c032a  paslang-1.2.398-x86_64-1.tgz
6343cd765e0f6c32fd12cba04e956f034544251924039558b6e877c2f2e8731a  paslang_1.2.398-1_amd64.deb
114a107ffe9a71b72cc079b68d998d2d27a53d98b5af5f4f1bf3a3f0ccd96f77  paslang_1.2.398-1_arm64.deb
```
