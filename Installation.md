# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). A program it compiles is a static executable that needs no libc and
nothing else at run time.

## From a binary package

The [release 1.1.1](https://github.com/garacil/paslang/releases/tag/v1.1.1) has, for
amd64 and arm64, a package for each family of distributions and a relocatable
archive:

| Distribution | amd64 (x86-64) | arm64 (AArch64) |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.1-1_amd64.deb` (1.4 MB) | `paslang_1.1.1-1_arm64.deb` (1.1 MB) |
| Fedora, RHEL, openSUSE | `paslang-1.1.1-1.x86_64.rpm` (1.6 MB) | `paslang-1.1.1-1.aarch64.rpm` (1.3 MB) |
| Arch | `paslang-1.1.1-1-x86_64.pkg.tar.zst` (2.1 MB) | `paslang-1.1.1-1-aarch64.pkg.tar.zst` (1.7 MB) |
| Slackware | `paslang-1.1.1-x86_64-1.tgz` (2.3 MB) | `paslang-1.1.1-aarch64-1.tgz` (1.9 MB) |
| Any, unpacked anywhere | `paslang-1.1.1-linux-amd64.tar.gz` (2.3 MB) | `paslang-1.1.1-linux-arm64.tar.gz` (1.9 MB) |

Check what you downloaded against `SHA256SUMS`, published with them:

```
3824274b7b8172215363a55f279a82c440fe3084f2e0f470ccacf925972fbffd  paslang-1.1.1-1-aarch64.pkg.tar.zst
f7254864ebd1e6743334ff3a0baa605df7082ba10569fc02edec6ade8619b1c4  paslang-1.1.1-1.aarch64.rpm
bad326694ab7a08bc256af68ba0348d02ed3814400964c739ae4a60085f394b3  paslang_1.1.1-1_amd64.deb
3bc6d476823f29fe7b1f29f8175f9d8c5c1156328dced07c920cb99f7af289eb  paslang_1.1.1-1_arm64.deb
21cf49be830a4b7d3e873cd6f0e090fc3172dbc4900f6228d4243a5d14f5fedd  paslang-1.1.1-1-x86_64.pkg.tar.zst
40fb352d9d6da83313705109825b3cb8bd6a2ab248948798cec9878c56a41baf  paslang-1.1.1-1.x86_64.rpm
edb222bf1e79767975ec37d5bf7940c219785a4864027f49204022b7a79b2ce6  paslang-1.1.1-aarch64-1.tgz
cbc99bc0ad06c5c6250d96f3538191f945a93bed095cd905365a4ed7c77b872d  paslang-1.1.1-linux-amd64.tar.gz
2ce8253e2f742f8483071e8289f3e44c3aa6f36c71521272df222c061af150f1  paslang-1.1.1-linux-arm64.tar.gz
375c9d959902ad71ec48851860e981291cfbbb51c492fe4d2fa0d1d8764afcc0  paslang-1.1.1-x86_64-1.tgz
```

```
sha256sum -c SHA256SUMS --ignore-missing
```

### Debian, Ubuntu, Fedora, RHEL, openSUSE, Arch, Slackware

```
sudo apt install ./paslang_1.1.1-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.1.1-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.1.1-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.1.1-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.1.1-x86_64-1.tgz                # Slackware
paslangc -v
```

On arm64, take the `arm64`, `aarch64` file of the same row. Each package pulls in
GNU binutils (`as` and `ld`, which the compiler needs) and installs:

| Path | What |
|---|---|
| `/usr/bin/paslangc` | the compiler |
| `/usr/bin/pasdbg` | the terminal of the debugger built into programs compiled with `-debug` |
| `/usr/lib/paslang/` | the core units and the library units (`.pi` interface, `.o` code) |
| `/usr/lib/paslang/aarch64/` | the same units for the arm64 target |
| `/usr/share/doc/paslang/` | the README, the manual, the design chapters and the manual as one HTML page |
| `/usr/share/paslang/examples/` | the example programs with their expected output |

The package managers remove it the usual way: `sudo apt remove paslang`,
`sudo dnf remove paslang`, `sudo pacman -R paslang`, `sudo removepkg paslang`.

### The archive, anywhere

```
tar xzf paslang-1.1.1-linux-amd64.tar.gz
export PATH=$PWD/paslang-1.1.1-linux-amd64/bin:$PATH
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
| `make distpkg` | writes the Debian, RPM, Arch and Slackware packages for both machines under `build/pkg/dist` (needs `dpkg-deb`, `rpmbuild` and `makepkg`) |
| `make release-assets` | gathers the archives and the packages, with `SHA256SUMS`, in `build/pkg/release`: what a release uploads |
| `make manual` | writes `docs/manual/index.html`, the manual and the design chapters as one page |
| `make bench`, `make bench-rounds`, `make bench-servers` | the [benchmarks against Go](Benchmarks) |
| `make hello` | builds and runs the first program |
| `make clean`, `make distclean` | removes what the build made |

`paslangc` is written in paslang: the first build compiles it with Free Pascal from
the same sources, then paslang compiles itself, and the compiler that is installed
is the one paslang built.
