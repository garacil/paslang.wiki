# License

_[Home](Home) · [Installation](Installation) · [Source code](https://github.com/garacil/paslang)_

paslang is free software. Copyright (C) 2026 Germán Luis Aracil Boned.

| Part | License | Text |
|---|---|---|
| The compiler (`src/compiler`, `cmd/paslangc`), `pasdbg`, the scripts, the tests and the examples | GNU General Public License, version 3 or (at your option) any later version | [COPYING](https://github.com/garacil/paslang/blob/main/COPYING) |
| The runtime library: the units of `src/lib`, and the runtime `paslangc` writes into every program it compiles | GPL version 3 or later, with the paslang Runtime Library Exception, version 1.0 | [COPYING.RUNTIME](https://github.com/garacil/paslang/blob/main/COPYING.RUNTIME) |
| The manual, the design chapters and this wiki | GNU Free Documentation License, version 1.3 or any later version, with no Invariant Sections, no Front-Cover Texts and no Back-Cover Texts | [COPYING.DOC](https://github.com/garacil/paslang/blob/main/COPYING.DOC) |
| The SHA-1, SHA-256, SHA-512 and CRC kernels of `src/lib/pashash.paslang`, which follow the assembly of Go 1.23 | also under Go's BSD license, Copyright 2009 The Go Authors | [LICENSE-GO](https://github.com/garacil/paslang/blob/main/LICENSE-GO) |

## Programs compiled with paslang

`paslangc` puts part of paslang into every program it compiles: the runtime it
writes into its output (the scheduler of the routines, the collector, the
channels, the maps) and the units it links with the program. Under the GPL alone,
that would make every compiled program a work based on paslang. The paslang
Runtime Library Exception, an additional permission under section 7 of the GPL
version 3, lifts that: a program compiled with paslang, combined with the runtime
and the units, may be conveyed under terms of its author's choice, free or not.

The exception covers the compiled program only. The compiler and the runtime
library themselves, in source or modified, stay under the GPL: whoever changes
and conveys them conveys the source under the GPL too. GCC does the same with its
GCC Runtime Library Exception.

## The notices in the sources

Every source file carries its notice: the compiler, the tools and the scripts
the GPL's notice, the units of `src/lib` and `src/compiler/pasemit.paslang` the
GPL's notice with the exception's paragraph. The test programs of `testdata/`
carry a short notice at their end, after `end.`, so the line numbers the tests
check stay where they are. `paslangc --version` prints the copyright and the
license, as the GNU coding standards ask.

The packages of the distributions install `COPYING`, `COPYING.RUNTIME`,
`COPYING.DOC`, `LICENSE-GO` and `AUTHORS` in `/usr/share/doc/paslang`; the Debian
package's `copyright` file follows the machine-readable format.
