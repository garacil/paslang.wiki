# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). A program it compiles is a static executable that needs no libc and
nothing else at run time.

## From a binary package

The [release 1.1.1](https://github.com/garacil/paslang/releases/tag/v1.1.1) has, for amd64 and arm64, a package for each family of
distributions and a relocatable archive:

| Distribution | amd64 (x86-64) | arm64 (AArch64) |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.1-1_amd64.deb` (1.5 MB) | `paslang_1.1.1-1_arm64.deb` (1.2 MB) |
| Fedora, RHEL, openSUSE | `paslang-1.1.1-1.x86_64.rpm` (1.6 MB) | `paslang-1.1.1-1.aarch64.rpm` (1.3 MB) |
| Arch | `paslang-1.1.1-1-x86_64.pkg.tar.zst` (2.2 MB) | `paslang-1.1.1-1-aarch64.pkg.tar.zst` (1.8 MB) |
| Slackware | `paslang-1.1.1-x86_64-1.tgz` (2.4 MB) | `paslang-1.1.1-aarch64-1.tgz` (2.0 MB) |
| Any, unpacked anywhere | `paslang-1.1.1-linux-amd64.tar.gz` (2.4 MB) | `paslang-1.1.1-linux-arm64.tar.gz` (2.0 MB) |

Check what you downloaded against `SHA256SUMS`, published with them:

```
3d510d826099a78410927f919af18c4aebd6d985708bd1c65abaa7dd66c06a34  paslang-1.1.1-1-aarch64.pkg.tar.zst
0f49355f8e458e06c73c2f30efe18e34a4a112416cf4a3e4d464636192fb2c2b  paslang-1.1.1-1.aarch64.rpm
a95cfb987bab53bb7cc2cdeaa0e2fa40f3bf9a685c9d17b19410cbcd05e70c2c  paslang_1.1.1-1_amd64.deb
633bf5979e6b7b5bdb9b1990267f6b9287533c66ad70c8b11035836357c4c083  paslang_1.1.1-1_arm64.deb
2c2260722aede23b13d3a73bc7b4d60bcd7b2fb2d01e57584db559e56f4a18d8  paslang-1.1.1-1-x86_64.pkg.tar.zst
f199c8b239cab338085a5b7b9a5cb4161ddc75a25b681b22245325c08f23c472  paslang-1.1.1-1.x86_64.rpm
c0e2b8212ffe79abfdafb4a99569b904324e965189c77f7aba1231aa0defec5f  paslang-1.1.1-aarch64-1.tgz
f23a795ead8d94ece8d73490e3ca3d1b4d8be3b8e2bbcfc0d4dd0fa0fe2994d2  paslang-1.1.1-linux-amd64.tar.gz
317e21ad047e44855dcd4c6f76570f00fe34d502221abc0669243ea0054789a9  paslang-1.1.1-linux-arm64.tar.gz
879de7a9a259451ede549747883e1c70ee4dc7100cdc84398713b8df033d1821  paslang-1.1.1-x86_64-1.tgz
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
| `/usr/bin/pasdbg` | the console of the debugger built into programs compiled with `-debug` |
| `/usr/lib/paslang/` | the core units and the library units (`.pi` interface, `.o` code) |
| `/usr/lib/paslang/aarch64/` | the same units for the arm64 target |
| `/usr/share/doc/paslang/` | the README, AUTHORS, the licenses, the manual, the design chapters and the manual as one HTML page |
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
