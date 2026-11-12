# Release 1.2.405

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.405)_

# paslang 1.2.405

Import diagnostics now explain declaration ownership. An unknown identifier,
procedure or type exported by an already linked private unit names that unit
and suggests adding it to `uses`. The compiler still refuses inaccessible
names. Ambiguous suggestions list the possible units.

The optional `-warn-import-shadow` flag reports unqualified routine calls
that select an indirect import over a name from a directly imported unit.
Messages name the selected declaration, the source import through which it
arrived and the direct alternative. Qualifying the call selects it explicitly.
Default successful compilation stays quiet. Wrong-arity errors provide the
same ownership information where a single imported routine was selected.

`pasx509` keeps its `paslib` dependency private, so using X.509 or TLS
does not expose compiler file/string helpers. Rebuild affected units and
their dependants, including CPU variants; the format remains PASLANGI36.
Documentation includes searchable NowUnix/Monotonic migration guidance.
Private-name isolation first appeared in 1.2.402. Later-unit precedence is
preserved. There are nine shared global SysUtils/paslib routines; SysUtils'
ToLower declarations are helper methods, a distinct form from paslib's global.

The final regression matrix passes 744 commands using native/cross and actual
ARM compilers at eight CPU/inlining profiles plus four actual-ARM profiles.
It covers GC stress, qualification, local/direct/reversed/cached imports,
private-to-public upgrades, public types, error positions and quiet defaults.
Warning on/off builds produce identical complete ELFs. All 1,067 golden
targets compile. Three deliberate compiler mutants and the original public-paslib
library defect are detected after valid-program controls.

Four library profiles preserve executable section bytes and ordinary call
targets. The expected paslib initialization call moves behind public imports;
paslib has no initialization/finalization body. Imported-type origins and IDs
change, so no entire-interface identity is claimed. Route metadata uses one
8-byte source-import index per loaded unit. A 70-command comparison preserves
16 complete application ELFs across eight CPU/inlining profiles, with
SysUtils assembly and objects also unchanged in controlled compiler trials. The compiler grows by 13,216 bytes. Instruction medians
differ by about -0.0008%; no general speed or Go/Rust advantage is claimed.

Both official seeds pass 190 commands and reproduce 22 assembly inputs per
architecture. The CLI matrix passes 84 commands on the release compiler
variants. All ten packages and relocated debugger protocols pass.

Full build, check and self-build pass with 3,620 unchanged source inputs.
Installation and installcheck pass; all 327 installed files match the build.
Installed and relocated SDKs each pass 430 parent commands, 268 nested
cycle checks, 496 import checks and 56 CLI commands using the actual
compilers and default SDK paths. All ten package formats, both relocated
debugger protocols and exact native/baseline artifact reproduction pass.


## Checksums

```
037214afb4c075b7f88ea5c1bf17322357d01b1f01e1f3f2f67a67cceb888343  paslang-1.2.405-1-aarch64.pkg.tar.zst
29c633ec657af9d119fea0bde153d637dfb9d63e1ffe2a9d1587a040abc5e7cc  paslang-1.2.405-1-x86_64.pkg.tar.zst
0106b2e476787a84bb8d9423afc5ceeca183e1a58a54a9bd2269bc8e50ab3dd4  paslang-1.2.405-1.aarch64.rpm
75ab1d48f938f635544d00381eec7145fc0a3dc54843a2f4eb83c9a084f5dccc  paslang-1.2.405-1.x86_64.rpm
10179b219d49229b1e6ae8d15dbe052d3a18421f32b8b2674821ccdacaeca85b  paslang-1.2.405-aarch64-1.tgz
2750fa569afd120178298e00a59b2cd96994c1f31a71c0c6e9170b18e5870429  paslang-1.2.405-linux-amd64.tar.gz
2cb8135d12cbda5c9dd41a67cc5399e967460f8ed50c106288428fd90d420cb3  paslang-1.2.405-linux-arm64.tar.gz
702543d7e1f39df3c3f6819b5174febfcd65c9c2f3681ee49f4459e6a695ba5d  paslang-1.2.405-x86_64-1.tgz
b6cb0b25ee1932bb3f4c9f21f7a49b9bce74bf31edcce44c02cb21bc792cdae3  paslang_1.2.405-1_amd64.deb
bee0a1306716b86c0396f81d90b1943d68b494b793b5936daf68c448a8c6ab96  paslang_1.2.405-1_arm64.deb
```
