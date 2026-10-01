# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). A program it compiles is a static executable that needs no libc and
nothing else at run time.

## From a binary package

The [release 1.1.90](https://github.com/garacil/paslang/releases/tag/v1.1.90) has, for amd64 and arm64, a package for each family of
distributions and a relocatable archive:

| Distribution | amd64 (x86-64) | arm64 (AArch64) |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.90-1_amd64.deb` (2.0 MB) | `paslang_1.1.90-1_arm64.deb` (1.5 MB) |
| Fedora, RHEL, openSUSE | `paslang-1.1.90-1.x86_64.rpm` (2.2 MB) | `paslang-1.1.90-1.aarch64.rpm` (1.8 MB) |
| Arch | `paslang-1.1.90-1-x86_64.pkg.tar.zst` (4.2 MB) | `paslang-1.1.90-1-aarch64.pkg.tar.zst` (3.0 MB) |
| Slackware | `paslang-1.1.90-x86_64-1.tgz` (4.6 MB) | `paslang-1.1.90-aarch64-1.tgz` (3.2 MB) |
| Any, unpacked anywhere | `paslang-1.1.90-linux-amd64.tar.gz` (4.6 MB) | `paslang-1.1.90-linux-arm64.tar.gz` (3.3 MB) |

Check what you downloaded against `SHA256SUMS`, published with them:

```
be2c6865a0cb71297b4aa900364c42563d7e55f978b7b82a85b0b0f3efab2798  paslang-1.1.90-1-aarch64.pkg.tar.zst
8fba7314ad5cad7b0afd3d6ac4d0c340ddfd2219cb22440282c1a5d9141fe0c5  paslang-1.1.90-1-x86_64.pkg.tar.zst
66235e0c66b36a808763738c185976e48e6d9b204360fe613aa6da5162b1413f  paslang-1.1.90-1.aarch64.rpm
5e1cc983786c81a6c9341f9806d32f8d64b47aff9f1a0647bb2e041900adaedd  paslang-1.1.90-1.x86_64.rpm
bd7e684f450c8470e204b2464254e2a6c2dc35e74a53e38e4055722f59e18331  paslang-1.1.90-aarch64-1.tgz
33a38abf1b5deed74be24288777e1ea491714b65303e666bdcc86ac477b70dae  paslang-1.1.90-linux-amd64.tar.gz
bf8a4bd6446ff48d12aa417989571bfcae6b0a6db654d7a4587f5dbfc14bfa12  paslang-1.1.90-linux-arm64.tar.gz
7041ad37d4836e0b1f6284ea0f33a700dd44b962118b2dfca230b8b2dd3be2ca  paslang-1.1.90-x86_64-1.tgz
89eaed87a67c41a19b0605875394ecf441c7e605cecd893d70e578a269626531  paslang_1.1.90-1_amd64.deb
4bca84e7a967e640e875fc1936450bd10e7d5e6e8a7a647f9df928c1e745f078  paslang_1.1.90-1_arm64.deb
```

```
sha256sum -c SHA256SUMS --ignore-missing
```

### Debian, Ubuntu, Fedora, RHEL, openSUSE, Arch, Slackware

```
sudo apt install ./paslang_1.1.90-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.1.90-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.1.90-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.1.90-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.1.90-x86_64-1.tgz                # Slackware
paslangc -v
```

On arm64, take the `arm64`, `aarch64` file of the same row. Each package pulls in
GNU binutils (`as` and `ld`, which the compiler needs) and installs:

| Path | What |
|---|---|
| `/usr/bin/paslangc` | the compiler |
| `/usr/bin/pasdbg` | the console of the debugger built into programs compiled with `-debug` |
| `/usr/lib/paslang/` | the core units and the library units (`.pi` interface, `.o` code) |
| `/usr/lib/paslang/aarch64/` | the same units for the arm64 target |
| `/usr/share/doc/paslang/` | the README, AUTHORS, the licenses, the manual, the design chapters and the manual as one HTML page |
| `/usr/share/paslang/examples/` | the example programs with their expected output |

The package managers remove it the usual way: `sudo apt remove paslang`,
`sudo dnf remove paslang`, `sudo pacman -R paslang`, `sudo removepkg paslang`.

### The archive, anywhere

```
tar xzf paslang-1.1.90-linux-amd64.tar.gz
export PATH=$PWD/paslang-1.1.90-linux-amd64/bin:$PATH
paslangc -v
```

An archive is an installation laid out as it would be under a prefix (`bin`,
`lib/paslang`, `share`), and it works wherever it is unpacked: the compiler finds its
units in `lib/paslang` beside its `bin` (`lib/paslang/aarch64` for the arm64 target).
It needs GNU `as` and `ld` on the machine (`binutils`).

### Compiling for arm64 on amd64

`paslangc -target arm64` uses `aarch64-linux-gnu-as` and `aarch64-linux-gnu-ld`:
install `binutils-aarch64-linux-gnu` (Debian, Ubuntu, Fedora) or
`aarch64-linux-gnu-binutils` (Arch). On an arm64 machine the compiler uses the
machine's own binutils.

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

To debug it, compile with `-debug` and run it into the debugger's console:

```
paslangc -debug -o hello hello.paslang
./hello --debug-mode
```

([The console](Runtime-Model#the-console))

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
| `make installcheck` | compiles and runs programs with the installed compiler |
| `make uninstall` | removes them |
| `make package` | writes the two release archives under `build/pkg` |
| `make distpkg` | writes the Debian, RPM, Arch and Slackware packages for both machines under `build/pkg/dist` (needs `dpkg-deb`, `rpmbuild` and `makepkg`) |
| `make release-assets` | gathers the archives and the packages, with `SHA256SUMS`, in `build/pkg/release`: what a release uploads |
| `make check-release` | builds the assets, checks all ten package formats and exact compiler/debugger/manual contents, then runs the examples and actual debugger protocol with both relocated baseline tools, including Cortex-A53 without LSE (needs `bsdtar` and `rpm2cpio` as well as the packaging tools) |
| `make manual` | writes `docs/manual/index.html`, the manual and the design chapters as one page |
| `make bench`, `make bench-rounds`, `make bench-servers` | the [benchmarks against Go](Benchmarks) |
| `make hello` | builds and runs the first program |
| `make clean`, `make distclean` | removes what the build made |

`paslangc` is written in paslang: the first build compiles it with Free Pascal from
the same sources, then paslang compiles itself, and the compiler that is installed
is the one paslang built.
