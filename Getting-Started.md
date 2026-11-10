# 1. Getting started

_[The manual](Manual) · Chapter 1 of 22 · [2. Programs and units](Programs-and-Units) →_

Install a binary package or unpack a release archive to get `paslangc`
and its units. [Latest release](https://github.com/garacil/paslang/releases/latest)

To build from source, run these commands from the checkout. See the
[build requirements](https://github.com/garacil/paslang/blob/main/README.md#building) for the bootstrap and tools.

```sh
./configure
make all
sudo make -o all install    # optional, for the default prefix /usr/local
```

The build produces `bin/paslangc`, `bin/pasdbg` and the host's core
and library units. On amd64, configure with `--enable-arm64` to build
the arm64 units as well. Use `bin/paslangc` from the checkout if you
skip installation.

By default, `make` builds paslangc for the processor of the machine
that builds it. Use `make SELF_CPU=base` in a clean build to make a
compiler that runs on the architecture's baseline CPU. Release packages
carry compilers built for `base`. See `-cpu` in [§22](Command-Reference).

The smallest program is a name, a body and one line of output
([`examples/hello.paslang`](https://github.com/garacil/paslang/blob/main/examples/hello.paslang)):

```pascal
{ The smallest program: a name, a body, one line of output.
  Compile and run:  paslangc -o hello examples/hello.paslang && ./hello }
program hello;

begin
  WriteLn('hello world');
end.
```

```
paslangc -o hello examples/hello.paslang
./hello
```

prints

```
hello world
```

A source file ends in `.paslang` and is one program, one unit, or one
package. Comments are `{ braces }` and `// to the end of the line`.
Identifiers and keywords are case-insensitive, as in every Pascal.

---

_[The manual](Manual) · Chapter 1 of 22 · [2. Programs and units](Programs-and-Units) →_
