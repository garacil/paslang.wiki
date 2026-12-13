# Installation

_[Home](Home) · [Getting started](Getting-Started) · [Command reference](Command-Reference)_

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 (x86-64) or arm64
(AArch64). It produces statically linked Linux executables with direct system
calls.

<!-- P548407 results navigation -->
[UInt32 hash results for 1.2.407](Benchmark-Results-P548-407) · [Exact raw JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/benchmark-results-p548-407.json).
Forty alternating pairs and five RSS samples per side; strict Go verdict: 3 PASS / 7 FAIL.
Raw SHA-256: `c178141c3dea28251fb0fed57e574ecbca12c828334db25f6668a8927a4d36d5`.
<!-- End P548407 results navigation -->

## From a binary package

The release carries a baseline compiler and debugger for each architecture.
[Release 1.3.3](https://github.com/garacil/paslang/releases/tag/v1.3.3)

| Distribution | amd64 (x86-64) | arm64 (AArch64) |
|---|---|---|
| Debian, Ubuntu | [`paslang_1.3.3-1_amd64.deb`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang_1.3.3-1_amd64.deb) (15.5 MB) | [`paslang_1.3.3-1_arm64.deb`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang_1.3.3-1_arm64.deb) (8.4 MB) |
| Fedora, RHEL, openSUSE | [`paslang-1.3.3-1.x86_64.rpm`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-1.x86_64.rpm) (17.6 MB) | [`paslang-1.3.3-1.aarch64.rpm`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-1.aarch64.rpm) (9.7 MB) |
| Arch | [`paslang-1.3.3-1-x86_64.pkg.tar.zst`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-1-x86_64.pkg.tar.zst) (22.8 MB) | [`paslang-1.3.3-1-aarch64.pkg.tar.zst`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-1-aarch64.pkg.tar.zst) (12.7 MB) |
| Slackware | [`paslang-1.3.3-x86_64-1.tgz`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-x86_64-1.tgz) (25.3 MB) | [`paslang-1.3.3-aarch64-1.tgz`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-aarch64-1.tgz) (14.1 MB) |
| Any, unpacked anywhere | [`paslang-1.3.3-linux-amd64.tar.gz`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-linux-amd64.tar.gz) (25.7 MB) | [`paslang-1.3.3-linux-arm64.tar.gz`](https://github.com/garacil/paslang/releases/download/v1.3.3/paslang-1.3.3-linux-arm64.tar.gz) (14.3 MB) |

Download [SHA256SUMS](https://github.com/garacil/paslang/releases/download/v1.3.3/SHA256SUMS) into the same directory as the
packages to verify.

```
sha256sum -c SHA256SUMS --ignore-missing
```

### Debian, Ubuntu, Fedora, RHEL, openSUSE, Arch, Slackware

```
sudo apt install ./paslang_1.3.3-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.3.3-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.3.3-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.3.3-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.3.3-x86_64-1.tgz                # Slackware
paslangc -v
```

On arm64, take the `arm64` or `aarch64` file of the same row. The
compiler needs GNU binutils for `as` and `ld`. On Slackware, install
binutils separately if needed.

| Path | What |
|---|---|
| `/usr/bin/paslangc` | the compiler |
| `/usr/bin/pasdbg` | the console of the debugger built into programs compiled with `-debug` |
| `/usr/lib/paslang/` | the core units and the library units (`.pi` interface, `.o` code) |
| `/usr/lib/paslang/aarch64/` | the same units for the arm64 target |
| `/usr/share/doc/paslang/` | the README, AUTHORS, the licenses, the manual, the design chapters and the manual as one HTML page |
| `/usr/share/paslang/examples/` | the example programs with their expected output |

To uninstall, use `sudo apt remove paslang`,
`sudo dnf remove paslang`, `sudo pacman -R paslang`, `sudo removepkg paslang`.

### The archive, anywhere

```
tar xzf paslang-1.3.3-linux-amd64.tar.gz
export PATH=$PWD/paslang-1.3.3-linux-amd64/bin:$PATH
paslangc -v
```

An archive is an installation laid out as it would be under a prefix (`bin`,
`lib/paslang`, `share`), and it works wherever it is unpacked: the compiler finds its
units in `lib/paslang` beside its `bin` (`lib/paslang/aarch64` for the arm64 target).
It needs GNU `as` and `ld` on the machine (`binutils`).

### Compiling for arm64 on amd64

`paslangc -target arm64` uses `aarch64-linux-gnu-as` and `aarch64-linux-gnu-ld`.
Install `binutils-aarch64-linux-gnu` (Debian, Ubuntu) or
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

Compile with `-debug` to use the debugger's console.

```
paslangc -debug -o hello hello.paslang
./hello --debug-mode
```

([The console](Runtime-Model#the-console))

## From the sources

```sh
git clone https://github.com/garacil/paslang.git
cd paslang
```

paslang runs on GNU/Linux, kernel 6.13 or newer, on amd64 or arm64.
Build with GNU Make and GNU binutils (`/usr/bin/as` and `/usr/bin/ld`).
`make` starts with a compatible paslangc in the configured `bindir` or
`bin/`. The Makefile's `BOOT_MIN` currently requires 1.1.156 or later.
On a fresh machine, Python 3 unpacks the assembly seed for that
architecture from `bootstrap/`. GNU `as` and `ld` turn it into a
bootstrap compiler. That compiler builds the current sources, then the
result rebuilds itself.

`./configure` selects the host's units. On amd64,
`./configure --enable-arm64` adds the arm64 units for
`paslangc -target arm64`. Cross-compilation needs
`aarch64-linux-gnu-as` and `aarch64-linux-gnu-ld` in `/usr/bin`
(`binutils-aarch64-linux-gnu` on Debian, `aarch64-linux-gnu-binutils` on
Arch).

```sh
./configure
make all
sudo make -o all install
make installcheck
```

`make all` builds `bin/paslangc`, `bin/pasdbg` and the selected units.
After that build, `-o all` lets the install step reuse its outputs.
The default prefix is `/usr/local`. Use `./configure --prefix=...`
to choose another prefix. A prefix you can write to needs no `sudo`.

For the full two-target checks on amd64, install the cross binutils,
Python 3, `gdb`, `cc` and Go for the test helpers and oracles.
QEMU's build also uses `meson`, `ninja` and GLib development headers.
`make check` fetches the pinned QEMU source archive, verifies its
SHA-256 and applies the patches in [`scripts/qemu/`](https://github.com/garacil/paslang/tree/main/scripts/qemu). It uses `Xvfb`
for X11 tests when available.

The power-of-ten oracle needs Go's source Git checkout at `golang/`.
The hash-template check also reads three pinned Go ARM assembly sources.
Fetch and verify these test references before starting the full checks:

```sh
git init golang
git -C golang fetch --depth 1 https://go.googlesource.com/go f043823a99a4118989a34afec015d23b5d54d01e
git -C golang checkout --detach FETCH_HEAD
python3 scripts/pow10gen.py --check
for ref_hash in sha1 sha256 sha512; do
  mkdir -p "docs/ref/go1.23/crypto/$ref_hash"
  curl --fail --location \
    "https://raw.githubusercontent.com/golang/go/go1.23.0/src/crypto/$ref_hash/${ref_hash}block_arm64.s" \
    --output "docs/ref/go1.23/crypto/$ref_hash/${ref_hash}block_arm64.s"
done
sha256sum -c <<'SHA256'
4d91b79721d14d956c8a9b0fe0b343d8edde2ff955f00b38dd91d4df46d95010  docs/ref/go1.23/crypto/sha1/sha1block_arm64.s
93fbac4fdcd22cf318637337aca6b139da43b4037b10ae6c81d8f7946abb63b1  docs/ref/go1.23/crypto/sha256/sha256block_arm64.s
9d9198a1ca957bc8dea48655d0711d6f829e9c21cc0082c153d8b45a5842f6e3  docs/ref/go1.23/crypto/sha512/sha512block_arm64.s
SHA256
python3 -I scripts/hashgen.py --check
./configure --enable-arm64
make all
make check
```

An isolated maintainer checkout can link `golang/` and `docs/ref/` to
existing verified reference trees. Preserve any existing QEMU archive
before replacing a partial reference directory. These files are test
inputs; building and installing the compiler does not require them.

`make check` runs the golden programs, manual examples, server self-tests,
compiler self-reproduction and arm64 checks under QEMU. The check targets
preserve the prepared SDK's base objects and optimized CPU-level variants;
they verify their contents and variant freshness before returning.
The HTTP shutdown and socket activation tests remove their temporary
socket directories even when a server fails to start. A socket left by a
server that should have removed it still fails the test.

`make installcheck` also compiles a base-target client outside the source
tree and checks long environment-variable names through the installed SDK.
It clears inherited `PASLANG_LIB` overrides and verifies the linked unit
paths. Release checks apply the same test to every packaged SDK.
The environment check removes its temporary directory on success. On
failure it prints the directory containing the diagnostic files. To keep
the files from a successful run, pass `--json PATH` to
[`check_environment_names.py`](https://github.com/garacil/paslang/blob/main/scripts/check_environment_names.py).
The named report includes the location of the retained files.

Compiled units use `PASLANGI36`. Rebuild application and library `.pi`/`.o`
files made with an earlier format; the compiler names the unit to rebuild.
Update direct inline-assembly references to generated linker names as well.
Scoped routine, class and helper names remain distinct even where their
underscores would otherwise join, with no additional runtime dependency.

Compiled interfaces distinguish interface imports from private implementation
dependencies. A unit cycle is permitted when it includes an implementation
edge; a cycle made entirely of interface imports is a compile error. Private
dependencies are linked and initialized without importing their names.
Each unit records its direct and implicit core dependency checksums;
transitive dependencies remain checked through their defining units.

When upgrading, `unknown identifier NowUnix` means the affected source needs
`pastime` in its own `uses` clause. Qualify shared names such as
`sysutils.FileExists` and `sysutils.IntToStr` to select their contracts
explicitly. `-warn-import-shadow` can reveal routine calls bound through an
indirect public import; default successful compilation stays quiet.
[Import migration and call ownership](Programs-and-Units#import-migration-and-call-ownership)

| Target | What it does |
|---|---|
| `make self` | compares assembly from successive self-hosted compilers |
| `make uninstall` | removes them |
| `make package` | writes the two release archives under `build/pkg` |
| `make distpkg` | writes the Debian, RPM, Arch and Slackware packages for both machines under `build/pkg/dist` (needs `dpkg-deb`, `rpmbuild` and `makepkg`) |
| `make check-release` | builds and checks all ten assets and `SHA256SUMS` in `build/pkg/release`, using the patched QEMU from `make check` |
| `make manual` | writes the manual, SQLite guide and design chapters as one HTML page |
| `make bench`, `make bench-rounds`, `make bench-rust`, `make bench-rust-rounds` | [Go/Rust harness configuration](Benchmark-Harness) and [measurements](Benchmarks) |
| `make hello` | builds and runs the first program |
| `make clean`, `make distclean` | removes what the build made |

Run the packaging targets on amd64 with `--enable-arm64`. See the
[README](https://github.com/garacil/paslang/blob/main/README.md#binary-packages)
for the packaging tools and validation details.
