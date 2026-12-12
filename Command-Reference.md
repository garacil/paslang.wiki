# 22. Command reference

_[The manual](Manual) · Chapter 22 of 22 · ← [21. Reserved words](Reserved-Words)_

```
paslangc [options] file.paslang
```

| Option | Meaning |
|--------|---------|
| `-o <path>` | output file; a program defaults to `a.out`, a unit to `build/<name>` (`build/a64/<name>` with `-target arm64`) |
| `-c` | compile and assemble only, no link |
| `-trimpath <dir>` | record source names relative to this directory in debug information and runtime diagnostic tables |
| `-build-inputs` | print a SHA-256 checksum list for the build inputs on standard output after a successful build |
| `-warn-import-shadow` | warn when an unqualified routine call selects an indirect import over a name from a directly imported unit; names declaration ownership and qualification. Default and explicitly qualified compilation stay quiet; warnings go to standard error with successful exit status |
| `-checkptr` | check every pointer step and access against its object while the program runs ([§6](Records-Pointers-Arrays-and-Slices)) |
| `-inline <n>` | inline by measure ([§5](Routines)): a plain routine of the unit whose body counts `n` statements and expression nodes or fewer goes in place where it is called; a routine declared `inline` goes in whatever its size; `-inline 0` keeps one copy of every routine and every loop; 40 by default |
| `-inline-trace` | say on the error output why each routine of the unit stays a call |
| `-debug` | the debugger inside the executable ([§19](Runtime-Model)): `uses pasdebug`, a call of the debugger at every statement, the tables of the routines, variables and lines; `-inline 0` and no variable in a register; run with `PASLANG_DEBUG=<socket>` and speak to it with `pasdbg <socket>` |
| `-Fu <dir>` | a directory of compiled units, repeatable; units are looked for in these, then in the installed library (`lib/paslang` beside `bin`, `$PASLANG_LIB` first), `build` (`build/a64` before it for arm64), the current directory and the source's; a core unit found in none stops the compile with its name and where it was looked for, and a place that cannot be looked at (`access` failing for another reason than absence) stops it too (1.1.132) |
| `-install <dir>` | compile a package and install its units there |
| `-target amd64`, `-target intel64`, `-target arm64` | the machine to emit for; on amd64 the arm64 output is cross-assembled with `aarch64-linux-gnu-as` and `-ld`, and an arm64 machine uses its own `as` and `ld` |
| `-cpu <set>` | the processor the code is compiled for: `base` (SSE2; `fp` and `asimd` on arm64, runs anywhere), `native` (what the machine compiling has; the default when the target is this machine; an error when it is not the target), `max` (every feature the target names), the x86-64 psABI levels `v2`, `v3`, `v4`, the arm64 steps `v8.1`, `v8.2`, `crypto`, a processor by name (1.1.114, P261) with the features its manufacturer's tables give it, `zen1` to `zen5`, `haswell`, `broadwell`, `skylake`, `skylake-avx512`, `cascadelake`, `cannonlake`, `icelake`, `tigerlake`, `sapphirerapids`, `alderlake`, `cortex-a72`, `cortex-a76`, `neoverse-n1`, `neoverse-v1`, `neoverse-n2`, `neoverse-v2`, `neoverse-n3`, `neoverse-v3` (on Arm's cores the Cryptographic Extension is the chip's choice: `crypto` after the name adds that core's, `-cpu neoverse-v2+crypto`), or names of `CpuHas` joined by `+` (`-cpu v3+sha+pclmul`); `base` is the default when compiling across. The compiler chooses the instructions and the bodies of the words by it and the program tests nothing at run time; on a processor without them it dies with an illegal instruction. On arm64 a program for one of Arm's cores named here zeroes memory by DC ZVA, whose block is the core's (64 bytes, DCZID_EL0), and reads DCZID_EL0 when it starts: on a processor with another block it stops with `paslang: compiled for neoverse-n1, whose DC ZVA zeroes 64 bytes; this processor reads DCZID_EL0 6` instead of clearing past what it was asked to (1.1.123, P273). Every installed unit is built twice, for `base` and for a level (`v3+aes+pclmul` on amd64, x86-64-v3 with AES-NI and PCLMULQDQ since 1.1.291, in the directory `v3`; `v8.2+crypto` on arm64, in a directory of that name; each beside the base build): a program whose `-cpu` has every feature of the level links the level's objects, so the words a unit uses take the program's processor too (1.1.18, P143; a unit took the base kernels whatever the program's `-cpu`). A level object older than its base object is not taken |
| `-tune <name>` | the processor whose costs choose between forms that do the same (1.1.114, P261), read in its manufacturer's latency tables (`docs/ref/asm`): the highest bit set of a word is `63 - lzcnt` on Zen to Zen 3, where `bsr` is 6 operations of latency 4, and `bsr` where it costs no more; a product by a constant is shifts and adds where they cost less than the multiply (1.1.157, P295); a `lea` of a base, an index and a displacement is two `lea`s of two on Intel's Haswell to Cascade Lake, where it takes 3 cycles on one port, and stays whole on AMD's and on Ice Lake and later (1.1.160, P298); on arm64 the address of an element whose size is not a power of two is shifted adds where they cost less than a `madd` (1.1.161, P310); the instructions stay those `-cpu` allows. `-cpu <processor>` and `native` imply their own; `generic` is none; `{$TUNE}` in the code prevails ([§2](Programs-and-Units)) |
| `--lex` | print the first 41 tokens of the source (number, kind, text, line:column) and stop |
| `-h` | compiler release, concise usage summary, build example, common options and help topics |
| `--help`, `--help <topic>` | complete built-in reference, or one focused section: `flags`, `types`, `lang`, `runtime`, `lib`, `limits`, [`examples`](https://github.com/garacil/paslang/tree/main/examples); `all` is every section, `index` (or `short`) the summary. An unknown topic reports an error on standard error and exits 1 |
| `-v`, `--version` | version, default target, detected host processor, copyright and license; the first line is `paslangc x.y.z`, followed by `target:` and `processor:` metadata |

With no arguments the compiler prints the same concise summary as `-h`,
starting with `paslangc x.y.z - modern Pascal compiler`, and exits 0.
The release identifier comes from the same version as `-v`. Help and version output is plain text on standard output;
build options without a source file report an error and exit 1.
See the [help guide](Compiler-Help) for the output and topic contract.

The compiler appends each suffix to the **whole executable name**.
For example, `-o bin/app-1.2` writes `bin/app-1.2.s` (assembly),
`bin/app-1.2.o` (object), `bin/app-1.2.ld` (linker script) and
`bin/app-1.2.link` (linker arguments). A concurrent build of
`bin/app-1.3` has its own files. The compiler rejects executable names
ending in `.s`, `.o`, `.ld` or `.link` to protect those files.

For a bare name or a name prefixed with `./`, the executable stays in
the current directory and its four files go under `build/`. The default
`a.out` therefore has `build/a.out.s`, `build/a.out.o`, `build/a.out.ld`
and `build/a.out.link`. With any other directory the files are beside
the executable.

A unit or a program built with `-c` writes assembly and an object.
A unit also writes its interface. A final `.o`, `.s`, `.paslang` or,
for a unit, `.pi` in the output path is replaced with each of these
suffixes. Other dots stay in the name. For example, `-c -o obj/math.2.o`
on a unit produces `obj/math.2.s`, `obj/math.2.o` and `obj/math.2.pi`.

The program is linked statically, with only the routines it reaches:
every routine sits in a section of its own and the linker drops the
ones nothing names (1.1.1), and so does every global variable and typed
constant, with its entry in the collector's roots (1.1.250, P420), so a
program that uses no tree, hash or map carries none of their code or
data (`hello` is about 114 KB of code on
amd64 and 154 on arm64, where it was 374).

A missing file, a syntax error or a failed assemble or link prints a
message on standard error and exits with a non-zero status. A compile
error names its file and its line and column: `paslangc: two pointers do
not add at 7:13 in src/demo.paslang`; where a name or a token goes, what
it met as well (`tree is a reserved word, not a field's name at 5:5
[tree]`, `a parameter's name expected at 2:13 [1]`), and one the
code generator gives, the line it was compiling (`at line 7`, 1.1.283).

The whole source tree is checked with `make check`: the golden programs
in [`testdata/`](https://github.com/garacil/paslang/tree/main/testdata), the examples of this manual, the network tests, the
stage-2 rebuild of the compiler by itself, and the arm64 build under
qemu.

### Reproducible builds

Use `-trimpath <dir>` when compiling a program and each unit from source.
With identical inputs, the same relative source layout and the same
compiler, GNU assembler, linker, target and code-generation options, the
assembly, compiled interfaces, objects and executable are byte-identical
across build directories, times, user IDs and hosts of the same target
architecture. This includes builds with `-debug`. Use a fixed `-cpu`
such as `base` and a fixed tune. `-cpu native` and `-tune native` select
features or costs from the compiling host. Fix the compiled SDK and
other units, including CPU variants. A change in the selected interface
or object, or in a file read by inline assembly, changes the build inputs.

The compiler resolves symlinks before computing the source name and
requires each Pascal source it compiles to be inside the root. Runtime
diagnostics and debug information record the relative name. For
interactive debugging, start from the source root or configure the
debugger's source lookup there. Compile errors still report the input
path passed to the compiler. The generated `.link` recipe records the
actual linker arguments for a local rebuild, one per line. Keep the
object, script and linked units in place. From the original working
directory, use the target linker and preserve each argument as written.
The following Bash commands relink the amd64 example above.

```bash
mapfile -t args < bin/app-1.2.link
ld "${args[@]}"
```

For an arm64 cross-build on amd64 use `aarch64-linux-gnu-ld`.

```bash
paslangc -target amd64 -cpu base -tune generic -trimpath . -build-inputs -o app src/main.paslang > app.sha256
sha256sum --check --strict app.sha256
```

The checksum list names the compiler and tools used by the invocation,
the Pascal source and interfaces it read, the objects passed to the
linker and the assembler's tracked `.include` and `.incbin` files. Keep
these files stable throughout the build. The list uses absolute paths
to let `sha256sum` find the same files from any directory. File names
that contain a newline in the assembler dependency rule cannot be
reported, because GNU as writes those names without escaping the
newline. The file names in a checksum list can differ across builds.

**Auditing a unit (1.2.376, P561).** Two scripts measure a unit from the
tree, never from memory. `python3 -I scripts/unit_audit.py --gaps` prints,
for every unit of `CORE_UNITS` and `LIB_UNITS`, its lines, the words of its
interface and how many the manual names (`--missing` lists the rest), the
golden programs that use it directly and through other units and on which
machines `make check` runs them, the recipe blocks that exercise it, the
oracle, corpus and model scripts written for it, its bench pairs against
Go, whether a golden program runs it from several routines, its fuzzers
and (with `--registry docs/seed_milestones.py`) its open milestones, then
the units worst first with what each lacks. `python3 -I scripts/mutunit.py
UNIT` is mutation testing of any unit: each mutant (a relation turned, an
operator swapped, a constant off by one, a condition negated, a statement
deleted, a loop bound shortened, a `not` dropped, a Boolean flipped) is
compiled as a unit of its own with the units that depend on it, the golden
programs that use the unit are compiled against them and run, and the
first whose output differs, or that does not compile or end in time,
catches the mutant; the survivors are written with their lines in
`build/mut/UNIT/survivors.txt`, each a hole in the tests or an equivalent
change, which `--live FILE` names with its reason. `--sample N --seed S`
takes that many mutants evenly over the operators, `--routine A,B` the
lines of those routines, `--tests a,b` the programs to run, `--arm64` each
mutant on arm64 too, `--jobs K` that many at once. Run them in the tree as
its owner; every compile runs capped at 4 GB and 120 s. The opening
stores of `Result` and of locals are not mutated (the language clears
them); those of `out` and `var` parameters are, since the caller sees them.

---

_[The manual](Manual) · Chapter 22 of 22 · ← [21. Reserved words](Reserved-Words)_
