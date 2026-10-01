# 21. Command reference

_[The manual](Manual) · Chapter 21 of 21 · ← [20. Reserved words](Reserved-Words)_

```
paslangc [options] file.paslang
```

| Option | Meaning |
|--------|---------|
| `-o <path>` | output file; a program defaults to `a.out`, a unit to `build/<name>` (`build/a64/<name>` with `-target arm64`) |
| `-c` | compile and assemble only, no link |
| `-checkptr` | check every pointer step and access against its object while the program runs ([§6](Records-Pointers-Arrays-and-Slices)) |
| `-inline <n>` | inline by measure ([§5](Routines)): a plain routine of the unit whose body counts `n` statements and expression nodes or fewer goes in place where it is called; a routine declared `inline` goes in whatever its size; `-inline 0` keeps one copy of every routine and every loop; 40 by default |
| `-inline-trace` | say on the error output why each routine of the unit stays a call |
| `-debug` | the debugger inside the executable ([§18](Runtime-Model)): `uses pasdebug`, a call of the debugger at every statement, the tables of the routines, variables and lines; `-inline 0` and no variable in a register; run with `PASLANG_DEBUG=<socket>` and speak to it with `pasdbg <socket>` |
| `-Fu <dir>` | a directory of compiled units, repeatable |
| `-install <dir>` | compile a package and install its units there |
| `-target amd64`, `-target intel64`, `-target arm64` | the machine to emit for; on amd64 the arm64 output is cross-assembled with `aarch64-linux-gnu-as` and `-ld`, and an arm64 machine uses its own `as` and `ld` |
| `-cpu <set>` | the processor the code is compiled for: `base` (SSE2; `fp` and `asimd` on arm64, runs anywhere), `native` (what the machine compiling has; the default when the target is this machine), `max` (every feature the target names), the x86-64 psABI levels `v2`, `v3`, `v4`, the arm64 steps `v8.1`, `v8.2`, `crypto`, or names of `CpuHas` joined by `+` (`-cpu v3+sha+pclmul`); `base` is the default when compiling across. The compiler chooses the instructions and the bodies of the words by it and the program tests nothing at run time; on a processor without them it dies with an illegal instruction. Every installed unit is built twice, for `base` and for a level (`v3` on amd64, `v8.2+crypto` on arm64, in a directory of that name beside the base build): a program whose `-cpu` has every feature of the level links the level's objects, so the words a unit uses take the program's processor too (1.1.18, P143; a unit took the base kernels whatever the program's `-cpu`). A level object older than its base object is not taken |
| `--lex` | print the first 41 tokens of the source (number, kind, text, line:column) and stop |
| `-h` | the version banner and the index of the built-in help |
| `--help`, `--help <topic>` | the banner and the built-in help: every section, or one of `flags`, `types`, `lang`, `runtime`, `lib`, `limits`, [`examples`](https://github.com/garacil/paslang/tree/main/examples); `all` is every section, `index` (or `short`) the index, and an unknown topic says so and prints the index |
| `-v`, `--version` | the version banner |

The program is linked statically, with only the routines it reaches:
every routine sits in a section of its own and the linker drops the
ones nothing names (1.1.1), so a program that uses no tree, hash or
map carries none of their code (`hello` is about 114 KB of code on
amd64 and 154 on arm64, where it was 374).

A missing file, a syntax error or a failed assemble or link prints a
message on standard error and exits with a non-zero status. A compile
error names its file, and its line and column when it has them:
`paslangc: two pointers do not add at 7:13 in src/demo.paslang`.

The whole source tree is checked with `make check`: the golden programs
in [`testdata/`](https://github.com/garacil/paslang/tree/main/testdata), the examples of this manual, the network tests, the
stage-2 rebuild of the compiler by itself, and the arm64 build under
qemu.

---

_[The manual](Manual) · Chapter 21 of 21 · ← [20. Reserved words](Reserved-Words)_
