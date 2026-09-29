# Release 1.1.1

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.1.1)_

The first public release of paslang: a new Pascal on a Go-shaped
engine, for GNU/Linux on amd64 and arm64, free software under the GNU
GPL.

## In this release

- Routines, channels and `select`, the sync types, maps, ordered trees,
  heaps and an on-disk store as part of the language.
- The network on parked routines: TCP and UDP over both address families,
  Unix-domain sockets, a resolver and DNS messages. HTTP, DNS, FTP, NTP,
  WebSocket, chat, terminal and proxy servers in `examples/`.
- A debugger inside the executable. A program compiled with `-debug`
  runs into a console on its own terminal, stopped before its first
  statement:

  ```
  paslangc -debug -o prog prog.paslang
  ./prog --debug-mode args...
  ```

  with gdb's short commands: `b` (a line, `file:line` or a routine),
  `c`, `s`, `n`, `bt`, `f`, `p`, `l`, `vars`, `globals`, `routines`,
  `stop`, `run [args]` (the breaks kept) and `q`; an empty line repeats
  a step, and Ctrl-C stops every routine. `./prog --debug-listen
  <socket>` waits for a console, which `./prog --debug-attach <socket>`
  or `pasdbg <socket>` opens from another terminal. The words leave the
  program's command line, and its environment stays as it was.
- Routines put in place by measure (`-inline`), and only the code a
  program reaches linked.
- The processor chosen at compile time (`-cpu`), with kernels for SHA,
  CRC, XXH3 and the vectors.
- Free software: the GNU General Public License, version 3 or any
  later version; the runtime library, the units and the runtime
  `paslangc` writes into every program, with the paslang Runtime
  Library Exception, so a program compiled with paslang goes under the
  terms its author chooses; the documentation under the GNU Free
  Documentation License, version 1.3 or later.
- Builds from source with Free Pascal from a clean clone
  (`./configure && make && make check && make install`); the compiler
  Free Pascal builds then builds itself.

## The packages

For amd64 and arm64, a package for each family of distributions and a
relocatable archive. Each installs `paslangc` and `pasdbg` in `/usr/bin`,
the units in `/usr/lib/paslang`, the manual and the licenses in
`/usr/share/doc/paslang` and the examples in `/usr/share/paslang/examples`,
and pulls in GNU binutils, which the compiler needs for `as` and `ld`.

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
On amd64, `paslangc -target arm64` compiles for arm64 once the cross
binutils are in (`binutils-aarch64-linux-gnu` on Debian and Fedora,
`aarch64-linux-gnu-binutils` on Arch). `SHA256SUMS` lists the checksums
of every file: `sha256sum -c SHA256SUMS --ignore-missing`.

## Speed against Go

paslang's time over Go's for the same program on the same machine, the
median of forty alternating rounds: channels 0.31, a hash map 0.79,
narrow integers 0.80, pointers 0.89, starting routines 0.90, a map of
strings 0.92, strings 0.94, an ordered tree 0.95, an arithmetic loop
1.00, rotations 1.01, SHA-256 and CRC-32C 1.01. HTTP and terminal
servers with 10,000 clients take 0.57 and 0.55 of Go's time.

## License

Copyright (C) 2026 Germán Luis Aracil Boned. GPL-3.0-or-later; the
runtime library with the paslang Runtime Library Exception; the
documentation under GFDL-1.3-or-later. Every package installs `COPYING`,
`COPYING.RUNTIME`, `COPYING.DOC` and `AUTHORS` in `/usr/share/doc/paslang`.


## Checksums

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
