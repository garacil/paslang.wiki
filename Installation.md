# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). A program it compiles is a static executable that needs no libc and
nothing else at run time.

## From a binary package

The [release 1.1.3](https://github.com/garacil/paslang/releases/tag/v1.1.3) has, for amd64 and arm64, a package for each family of
distributions and a relocatable archive:

| Distribution | amd64 (x86-64) | arm64 (AArch64) |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.3-1_amd64.deb` (1.5 MB) | `paslang_1.1.3-1_arm64.deb` (1.2 MB) |
| Fedora, RHEL, openSUSE | `paslang-1.1.3-1.x86_64.rpm` (1.7 MB) | `paslang-1.1.3-1.aarch64.rpm` (1.3 MB) |
| Arch | `paslang-1.1.3-1-x86_64.pkg.tar.zst` (2.2 MB) | `paslang-1.1.3-1-aarch64.pkg.tar.zst` (1.8 MB) |
| Slackware | `paslang-1.1.3-x86_64-1.tgz` (2.4 MB) | `paslang-1.1.3-aarch64-1.tgz` (2.0 MB) |
| Any, unpacked anywhere | `paslang-1.1.3-linux-amd64.tar.gz` (2.4 MB) | `paslang-1.1.3-linux-arm64.tar.gz` (2.0 MB) |

Check what you downloaded against `SHA256SUMS`, published with them:

```
23c39b2e111cd826ae318196ed3ac9eb3bad4bd3d3fc4bbfbda98c1919058e3b  paslang-1.1.3-1-aarch64.pkg.tar.zst
9217e516a89b9c1b8bc84e7f73a0b1aadef76099382ae920d27a0081d45dfadc  paslang-1.1.3-1.aarch64.rpm
09519205704546d5d573160150f25adb03310add203a1afac0b552920ac92dbe  paslang_1.1.3-1_amd64.deb
6692792a8295cf751972462df902ff05e0f7aeec305ec83034988486c74cf1d3  paslang_1.1.3-1_arm64.deb
2e46f1acc61c808b068fb5b1220a7b5d4c3ac06a2696ab12f31c00a3b7ea382c  paslang-1.1.3-1-x86_64.pkg.tar.zst
cead8d273c15e6b4bafc43800248c45eb43da49f81b7f955b3b6c411717a2eae  paslang-1.1.3-1.x86_64.rpm
328883dbdc279a5be8048ec0b0118b5334643101b27871a858be1ea478c219f2  paslang-1.1.3-aarch64-1.tgz
c8209c837a75a026fe21e6c4bc773749d820e69e08992db4a547e0f6a57754e2  paslang-1.1.3-linux-amd64.tar.gz
21b9f0adb8f48081e2088a433504c8d4078aa53cef8455b52810ce995f25a263  paslang-1.1.3-linux-arm64.tar.gz
c8fd802da1d4e91850b8c0a16c2700ea93c046d17f21604eec41e1d5298cdcb2  paslang-1.1.3-x86_64-1.tgz
```

```
sha256sum -c SHA256SUMS --ignore-missing
```

### Debian, Ubuntu, Fedora, RHEL, openSUSE, Arch, Slackware

```
sudo apt install ./paslang_1.1.3-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.1.3-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.1.3-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.1.3-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.1.3-x86_64-1.tgz                # Slackware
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
tar xzf paslang-1.1.3-linux-amd64.tar.gz
export PATH=$PWD/paslang-1.1.3-linux-amd64/bin:$PATH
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
| `make manual` | writes `docs/manual/index.html`, the manual and the design chapters as one page |
| `make bench`, `make bench-rounds`, `make bench-servers` | the [benchmarks against Go](Benchmarks) |
| `make hello` | builds and runs the first program |
| `make clean`, `make distclean` | removes what the build made |

`paslangc` is written in paslang: the first build compiles it with Free Pascal from
the same sources, then paslang compiles itself, and the compiler that is installed
is the one paslang built.
