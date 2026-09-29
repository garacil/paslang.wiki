# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). A program it compiles is a static executable that needs no libc and
nothing else at run time.

## From a binary package

The [release 1.1.1](https://github.com/garacil/paslang/releases/tag/v1.1.1) has one archive for each machine:

| Archive | Machine | Size |
|---|---|---|
| `paslang-1.1.1-linux-amd64.tar.gz` | x86-64; its compiler also compiles for arm64 when the cross binutils are installed | 2.3 MB |
| `paslang-1.1.1-linux-arm64.tar.gz` | AArch64 | 1.9 MB |

Check what you downloaded against `SHA256SUMS`, published with them:

```
1e024fbaf8317ace700c26bfdb2d6b54f038924936f01bfaff65ae690754e10a  paslang-1.1.1-linux-amd64.tar.gz
5a3ab43bfd1ebfc8a6718ca09be742600aea5b2c92a3790fdba7b66ad6b3486f  paslang-1.1.1-linux-arm64.tar.gz
```

```
sha256sum -c SHA256SUMS
tar xzf paslang-1.1.1-linux-amd64.tar.gz
export PATH=$PWD/paslang-1.1.1-linux-amd64/bin:$PATH
paslangc -v
```

An archive is an installation laid out as it would be under a prefix, and it works
wherever it is unpacked: the compiler finds its units in `lib/paslang` beside its
`bin` (`lib/paslang/aarch64` for the arm64 target).

| Path | What |
|---|---|
| `bin/paslangc` | the compiler |
| `bin/pasdbg` | the terminal of the debugger built into programs compiled with `-debug` |
| `lib/paslang/` | the core units and the library units (`.pi` interface, `.o` code) |
| `lib/paslang/aarch64/` | the same units for the arm64 target |
| `share/doc/paslang/` | the README, the manual, the design chapters and the manual as one HTML page |
| `share/paslang/examples/` | the example programs with their expected output |

The compiler needs GNU `as` and `ld` to assemble and link (`binutils`). To compile
for arm64 on an amd64 machine it uses `aarch64-linux-gnu-as` and
`aarch64-linux-gnu-ld`; on an arm64 machine, the machine's own.

## A first program

```
cat > hello.paslang <<'EOF'
program hello;

begin
  WriteLn('hello world');
end.
EOF
paslangc -o hello hello.paslang
./hello
```

## From the sources

Building paslang from source needs:

- the Free Pascal compiler (`fpc`), which builds the first compiler once; paslang
  then compiles itself,
- GNU binutils (`as`, `ld`) and, on an amd64 machine, `aarch64-linux-gnu-as` and
  `aarch64-linux-gnu-ld` (`make` builds the arm64 units too),
- Python 3,
- for `make check`: `gdb`, and `qemu-aarch64-static` 11.1 in `/usr/bin` (the arm64
  tests run under a copy that `scripts/patch-qemu-madv102.py` patches so
  `MADV_GUARD_INSTALL` succeeds), and `Xvfb` if present for the X11 tests,
- for the benchmarks, Go.

```
git clone https://github.com/garacil/paslang.git
cd paslang
./configure            # --prefix=/usr/local by default
make
make check
sudo make install
```

| Target | What it does |
|---|---|
| `make` | builds `bin/paslangc`, `bin/pasdbg`, and the core and library units for both machines |
| `make check` | every test program, every example of the manual, the servers' self-tests, the compiler rebuilding itself, and the arm64 build under qemu |
| `make install` | puts `paslangc` and `pasdbg` in `$(prefix)/bin` and the units in `$(prefix)/lib/paslang` |
| `make uninstall` | removes them |
| `make package` | writes the two release archives under `build/pkg` |
| `make manual` | writes `docs/manual/index.html`, the manual and the design chapters as one page |
| `make bench`, `make bench-rounds`, `make bench-servers` | the [benchmarks against Go](Benchmarks) |
| `make hello` | builds and runs the first program |
| `make clean`, `make distclean` | removes what the build made |

`paslangc` is written in paslang: the first build compiles it with Free Pascal from
the same sources, then paslang compiles itself, and the compiler that is installed
is the one paslang built.
