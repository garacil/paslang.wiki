# 2. Programs and units

_[The manual](Manual) · Chapter 2 of 21 · ← [1. Getting started](Getting-Started) · [3. Values and types](Values-and-Types) →_

A program is `program Name;` then declarations, then `begin ... end.`.
A unit has an `interface` that programs see, an `implementation`, and
optional `initialization` and `finalization` parts. `uses` names the
units a program or unit needs. The compiler reads the unit's compiled
interface, a `.pi` file, and links its `.o`; it never reparses the unit
source. The constants, types, routines and variables of the interface
are the user's; a variable there is the unit's one copy, which the
program reads and writes. A global of the program with the name of one
in a unit's implementation is another variable. A name the program
declares hides the one of that name a unit it uses declares, whatever
the kind of either, and a variable or a parameter of a routine hides it
inside the routine; the unit's name still reaches it (`geometry.Area`),
and a later unit in `uses` hides an earlier one's the same way ([§19](Limits-and-Differences)).

A unit is how a program of your own is split into parts. What the
language itself provides (strings, maps, trees, heaps, the store, the
hash words, the rotations, the sync types, the calculation set, the
collector, `TObject`) is in the language and needs no `uses`: it is
written as eight core units that every program links without naming
them ([§15](Core-Library-and-Network)).
The unit below is a programmer's own:

[`examples/units/geometry.paslang`](https://github.com/garacil/paslang/blob/main/examples/units/geometry.paslang):

```pascal
{ A unit: an interface that programs use, an implementation, and an
  initialization part that runs once before the program body. }
unit geometry;

interface

type
  TPoint = record
    X, Y: Integer;
  end;

function MakePoint(X, Y: Integer): TPoint;
function Manhattan(const A, B: TPoint): Integer;

implementation

function MakePoint(X, Y: Integer): TPoint;
var
  p: TPoint;
begin
  p.X := X;
  p.Y := Y;
  Result := p;
end;

function Manhattan(const A, B: TPoint): Integer;
begin
  Result := Abs(A.X - B.X) + Abs(A.Y - B.Y);
end;

initialization
  WriteLn('geometry ready');
end.
```

[`examples/units/usegeom.paslang`](https://github.com/garacil/paslang/blob/main/examples/units/usegeom.paslang):

```pascal
{ Uses the geometry unit. The compiler reads geometry.pi, the compiled
  interface, and links geometry.o; it never reparses the unit source.
  Build: paslangc examples/units/geometry.paslang    (writes build/geometry.pi and .o)
         paslangc -Fu build -o usegeom examples/units/usegeom.paslang }
program usegeom;

uses geometry;

var
  a, b: TPoint;

begin
  a := MakePoint(1, 2);
  b := MakePoint(4, 6);
  WriteLn(Manhattan(a, b));          { 7 }
end.
```

prints

```
geometry ready
7
```

A unit compiled without `-o` goes to `build/<name>.pi` and
`build/<name>.o`, or under `build/a64/` when the target is arm64.
`-Fu <dir>` adds a directory of compiled units. The compiler looks for
a unit's `.pi` in each `-Fu` directory in the order given, then in
`PASLANG_LIB`, in `lib/paslang` beside the directory of the compiler's
`bin` (`/usr/local/lib/paslang` for `/usr/local/bin/paslangc`;
`lib/paslang/aarch64` when the target is arm64), in `build/a64` (arm64
only), in `build`, in
`.`, and beside the source file, and reads the first one it finds.

Eight units are part of the language and need no `uses`; every program
links them. `pasobject` (`TObject`, the root of every class),
`pasroutines` (the sync types), `pasfmt` (what `Write`
prints), `pashash` (the hash words) and `pastree` (the ordered tree,
the heap and the store) also put their names in every program;
`pasmap` (the hash map), `pasheap` (the heap and the collector) and
`pasquad` (`Quad`) are only linked. Of each unit only the routines the
program reaches stay in it ([§21](Command-Reference)). Section 15 describes them.

## Packages

A package compiles several units in one go and installs them. Its file
names the package and the units it contains, and nothing else:

```pascal
package shapes;

contains
  geom, draw;

end.
```

`paslangc -install lib shapes.paslang` compiles each unit listed from
its source beside the package file (`geom.paslang`, `draw.paslang`), in
the order given, into `build/` (`build/a64/` for arm64), copies its `.pi`
and `.o` into `lib`, and writes `lib/shapes.pkg`, a few lines of text
naming the package and its units. A unit may use one listed before it.
A program then uses them as any other units: `paslangc -Fu lib -o app
app.paslang`. A package compiled without `-install` stops with `package
requires -install dir`, and a listed unit without its source with
`missing package unit ...`.

## Conditional compilation

`{$ifdef NAME}`, `{$ifndef NAME}`, `{$else}` and `{$endif}` keep or drop
the code between them, nested as deep as needed, and `{$define NAME}`
and `{$undef NAME}` set a name for the rest of the file. paslang
defines `PASLANG`, `LINUX`, `UNIX` and `CPU64`, and the processor under
the names Free Pascal uses: `CPUX86_64` and `CPUAMD64` on amd64,
`CPUAARCH64` on arm64. So one source builds with either compiler and on
either machine:

```
{$ifdef PASLANG}
  hi := MulHi(a, b);             { one instruction }
{$else}
  hi := MulHiPortable(a, b);     { what FPC builds }
{$endif}
```

The processor the code is compiled for (`-cpu`, [§21](Command-Reference)) names its
features too: `CPU_AVX2`, `CPU_SSE42`, `CPU_BMI1`, `CPU_SHA2` on amd64,
`CPU_CRC32`, `CPU_AES`, `CPU_PMULL`, `CPU_SHA2` on arm64, one for every
feature name `-cpu` takes, each defined when that processor has it. A
unit or a program chooses its bodies with them when it is compiled, as
the language's own words choose their kernels, and nothing is tested at
run time; a unit's build for a level ([§21](Command-Reference)) takes that level's (1.1.23,
P148):

```
{$ifdef CPU_AVX2}
  r := PasCaseCmpCpu(p, q, n);   { vpcmpeqb, 32 bytes a step }
{$else}
  r := PasCaseCmpBase(p, q, n);  { the SSE2 or NEON body }
{$endif}
```

Any other directive (`{$mode objfpc}`, `{$H+}`) is read as a comment.

---

_[The manual](Manual) · Chapter 2 of 21 · ← [1. Getting started](Getting-Started) · [3. Values and types](Values-and-Types) →_
