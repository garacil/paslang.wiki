# Release 1.1.1

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.1.1)_

The first public release of paslang: a new Pascal on a Go-shaped engine,
for GNU/Linux on amd64 and arm64.

## The packages

For amd64 and arm64, a package for each family of distributions and a
relocatable archive. Each installs `paslangc` and `pasdbg` in `/usr/bin`,
the units in `/usr/lib/paslang`, the manual in `/usr/share/doc/paslang`
and the examples in `/usr/share/paslang/examples`, and pulls in GNU
binutils, which the compiler needs for `as` and `ld`.

| Distribution | amd64 | arm64 |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.1-1_amd64.deb` | `paslang_1.1.1-1_arm64.deb` |
| Fedora, RHEL, openSUSE | `paslang-1.1.1-1.x86_64.rpm` | `paslang-1.1.1-1.aarch64.rpm` |
| Arch | `paslang-1.1.1-1-x86_64.pkg.tar.zst` | `paslang-1.1.1-1-aarch64.pkg.tar.zst` |
| Slackware | `paslang-1.1.1-x86_64-1.tgz` | `paslang-1.1.1-aarch64-1.tgz` |
| Any (unpack anywhere) | `paslang-1.1.1-linux-amd64.tar.gz` | `paslang-1.1.1-linux-arm64.tar.gz` |

```
sudo apt install ./paslang_1.1.1-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.1.1-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.1.1-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.1.1-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.1.1-x86_64-1.tgz                # Slackware

paslangc -o hello hello.paslang
./hello
```

The archive needs no installation: unpack it anywhere and use its
`bin/paslangc`, which finds its units in `lib/paslang` beside its `bin`.

```
tar xzf paslang-1.1.1-linux-amd64.tar.gz
paslang-1.1.1-linux-amd64/bin/paslangc -o hello hello.paslang
```

On amd64, `paslangc -target arm64` compiles for arm64 once the cross
binutils are in (`binutils-aarch64-linux-gnu` on Debian and Fedora,
`aarch64-linux-gnu-binutils` on Arch). `SHA256SUMS` lists the checksums
of every file: `sha256sum -c SHA256SUMS --ignore-missing`.

## In this release

- Routines, channels and `select`, the sync types, maps, ordered trees,
  heaps and an on-disk store as part of the language.
- The network on parked routines: TCP and UDP over both address families,
  Unix-domain sockets, a resolver and DNS messages. HTTP, DNS, FTP, NTP,
  WebSocket, chat, terminal and proxy servers in `examples/`.
- A debugger inside the executable (`-debug`, `pasdbg`).
- Routines put in place by measure (`-inline`), and only the code a
  program reaches linked.
- The processor chosen at compile time (`-cpu`), with kernels for SHA,
  CRC, XXH3 and the vectors.

## Speed against Go

paslang's time over Go's for the same program on the same machine, the
median of forty alternating rounds: channels 0.31, a hash map 0.79,
narrow integers 0.80, pointers 0.89, starting routines 0.90, a map of
strings 0.92, strings 0.94, an ordered tree 0.95, an arithmetic loop
1.00, rotations 1.01, SHA-256 and CRC-32C 1.01. HTTP and terminal
servers with 10,000 clients take 0.57 and 0.55 of Go's time.
