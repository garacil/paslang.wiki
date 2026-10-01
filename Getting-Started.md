# 1. Getting started

_[The manual](Manual) · Chapter 1 of 21 · [2. Programs and units](Programs-and-Units) →_

Build the compiler once from the source tree:

```
make            # builds bin/paslangc, bin/pasdbg and the units for both machines
make install    # optional: puts paslangc, pasdbg and lib/paslang under /usr/local
```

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

_[The manual](Manual) · Chapter 1 of 21 · [2. Programs and units](Programs-and-Units) →_
