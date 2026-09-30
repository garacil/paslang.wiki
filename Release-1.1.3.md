# Release 1.1.3

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.1.3)_

paslang 1.1.3: every class has a root, and an exception carries an
object.

## In this release

- **Exceptions with objects** (1.1.3). `raise X` raises an object of any
  class, and `raise X at A` says where. An `except` part picks it with
  `on E: T do` handlers: the first whose class the object is or descends
  from runs, with `E` holding the object for that handler alone; then an
  `else` part, or the object goes on to the handler out. `raise;` in an
  `except` part hands on the same object.

  ```pascal
  try
    total := total + Digits(S, Line);
  except
    on E: EEmpty do
      WriteLn('line ', E.Line, ' skipped: ', E.Text);
    on E: EParse do
    begin
      WriteLn('line ', E.Line, ' refused: ', E.Text);
      raise;                          { the same object, to the handler out }
    end;
  end;
  ```

  The object belongs to the routine that raised it: a routine started
  with `pas` raises and handles its own. When an `except` part ends, by
  its end, `exit`, `break` or `continue`, the routine holds again the
  object it held before the `try`, so `raise;` in an outer handler hands
  on that handler's object. A handled object is not freed, as Free
  Pascal frees it: the collector takes it back when nothing points to
  it, so a handler may keep it or raise it again. An object nobody
  handles ends a `pas` routine alone, and ends the program in the main
  routine with `paslang: uncaught raise in the main routine: EOops` on
  the error output (what the object's `ToString` says) and status 1.
  The handler's name is a variable a closure can keep, and the debugger
  shows it by its name.
- **`TObject`, the root of every class** (1.1.2). A class declared with
  no parent descends from `TObject`, in the new core unit `pasobject`.
  Its virtual methods `Destroy`, `AfterConstruction`,
  `BeforeDestruction`, `Equals`, `GetHashCode` and `ToString` come
  first in every class's method table; `ClassName` (without a copy),
  `ClassNameIs` and `InstanceSize` read what the table carries.
  `AfterConstruction` runs after a constructor and `BeforeDestruction`
  before `Free`'s `Destroy`, as Object Pascal runs them.
- The manual's chapter 9 has a new section, *Exception objects*, and its
  `bank` and `cleanup` examples raise objects now.

## Moving from 1.1.1

- A unit compiled by 1.1.1 is refused (`was compiled by a paslang older
  than 1.1.2`): compile it again. The interface format is `PASLANGI14`.
- `destructor Destroy;` in any class overrides `TObject`'s, written with
  `override` or not, so `Free` and `x.Destroy` run the object's own.
- `raise;` alone still raises no object outside an `except` part; inside
  one it hands on the object that part took.

## The packages

For amd64 and arm64, a package for each family of distributions and a
relocatable archive. Each installs `paslangc` and `pasdbg` in `/usr/bin`,
the units in `/usr/lib/paslang`, the manual and the licenses in
`/usr/share/doc/paslang` and the examples in `/usr/share/paslang/examples`,
and pulls in GNU binutils, which the compiler needs for `as` and `ld`.

| Distribution | amd64 | arm64 |
|---|---|---|
| Debian, Ubuntu | `paslang_1.1.3-1_amd64.deb` | `paslang_1.1.3-1_arm64.deb` |
| Fedora, RHEL, openSUSE | `paslang-1.1.3-1.x86_64.rpm` | `paslang-1.1.3-1.aarch64.rpm` |
| Arch | `paslang-1.1.3-1-x86_64.pkg.tar.zst` | `paslang-1.1.3-1-aarch64.pkg.tar.zst` |
| Slackware | `paslang-1.1.3-x86_64-1.tgz` | `paslang-1.1.3-aarch64-1.tgz` |
| Any (unpack anywhere) | `paslang-1.1.3-linux-amd64.tar.gz` | `paslang-1.1.3-linux-arm64.tar.gz` |

```
sudo apt install ./paslang_1.1.3-1_amd64.deb              # Debian, Ubuntu
sudo dnf install ./paslang-1.1.3-1.x86_64.rpm             # Fedora, RHEL
sudo zypper install ./paslang-1.1.3-1.x86_64.rpm          # openSUSE
sudo pacman -U paslang-1.1.3-1-x86_64.pkg.tar.zst         # Arch
sudo installpkg paslang-1.1.3-x86_64-1.tgz                # Slackware

paslangc -o hello hello.paslang
./hello
```

The archive needs no installation: unpack it anywhere and use its
`bin/paslangc`, which finds its units in `lib/paslang` beside its `bin`.
On amd64, `paslangc -target arm64` compiles for arm64 once the cross
binutils are in (`binutils-aarch64-linux-gnu` on Debian and Fedora,
`aarch64-linux-gnu-binutils` on Arch). `SHA256SUMS` lists the checksums
of every file: `sha256sum -c SHA256SUMS --ignore-missing`.

## License

Copyright (C) 2026 Germán Luis Aracil Boned. GPL-3.0-or-later; the
runtime library with the paslang Runtime Library Exception; the
documentation under GFDL-1.3-or-later. Every package installs `COPYING`,
`COPYING.RUNTIME`, `COPYING.DOC` and `AUTHORS` in `/usr/share/doc/paslang`.


## Checksums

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
