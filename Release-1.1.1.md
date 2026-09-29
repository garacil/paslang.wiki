# Release 1.1.1

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.1.1)_

The first public release of paslang: a new Pascal on a Go-shaped engine,
for GNU/Linux on amd64 and arm64.

## The packages

| Package | Machine |
|---|---|
| `paslang-1.1.1-linux-amd64.tar.gz` | x86-64; also compiles for arm64 with the cross binutils |
| `paslang-1.1.1-linux-arm64.tar.gz` | AArch64 |

Unpack one anywhere and use `bin/paslangc`: the compiler finds its units
in `lib/paslang` beside its `bin`. Each package carries `pasdbg`, the
manual in `share/doc/paslang` and the examples in `share/paslang/examples`.

```
tar xzf paslang-1.1.1-linux-amd64.tar.gz
paslang-1.1.1-linux-amd64/bin/paslangc -o hello hello.paslang
./hello
```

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


## Checksums

```
1e024fbaf8317ace700c26bfdb2d6b54f038924936f01bfaff65ae690754e10a  paslang-1.1.1-linux-amd64.tar.gz
5a3ab43bfd1ebfc8a6718ca09be742600aea5b2c92a3790fdba7b66ad6b3486f  paslang-1.1.1-linux-arm64.tar.gz
```
