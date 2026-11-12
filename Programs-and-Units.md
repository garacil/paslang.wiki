# 2. Programs and units

_[The manual](Manual) · Chapter 2 of 22 · ← [1. Getting started](Getting-Started) · [3. Values and types](Values-and-Types) →_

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
and a later unit in `uses` hides an earlier one's the same way ([§20](Limits-and-Differences)).

A unit is how a program of your own is split into parts. What the
language itself provides (strings, maps, trees, heaps, the store, the
hash words, the rotations, the sync types, the calculation set, the
collector, `TObject`) is in the language and needs no `uses`: it is
written as ten core units that every program links without naming
them ([§16](Core-Library-and-Network)).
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

Separate declarations retain their scopes: a program's `a_b`, unit `a`'s
`b`, and a nested `a.b` are independent routines. The same applies to
unit, type, helper and method names with underscores. Case remains
insignificant within a Pascal scope, so `Same` and `sAME` cannot declare
two routines with the same parameters there.

The compiled interface format is `PASLANGI36`. Its symbol identities keep
length-framed scope components and separate namespaces for ordinary,
member, nested, anonymous and operator routines. These names are resolved
when compiling and linking; programs need no name registry or decoder.
Aliases and generic instances retain their existing declaration identity.
Direct assembler references to generated symbols must use the scoped names:
for example, a program routine `Bait` is `p_f.0_4_bait`. Literal labels written
inside an `asm` block keep exactly the spelling in that block.
Rebuild every application and library `.pi` and `.o` from older formats,
including the matching CPU variants. The loader rejects older interfaces
and names the unit to compile again; dependency checksums also reject a
unit built against another interface. Rebuilding an unchanged interface
with different implementation code keeps its interface checksum stable.

A cycle between units is permitted when at least one dependency is in an
`implementation uses` clause. A cycle consisting entirely of interface imports
is a compile error. Interfaces record public `USE` edges and private `LINK`
edges separately. The loader completes public bindings before following private
links, which contribute objects and initialization without importing names.
Every unit initializer runs once; finalizers retain reverse completion order.
The emitted public type graph omits private imports and body types that
exported declarations do not reference. Private dependency changes preserve
the public interface checksum when the exported types stay unchanged.
Dependency checksums record direct source imports and implicit core units,
excluding the compiling unit itself. Each imported unit checks its own
dependencies, including private and transitive ones used by the body.
Mutually dependent sources need existing compatible compiled interfaces;
the loader reads `.pi` files and never includes another unit's source.

## Import migration and call ownership

P462 introduced private import isolation in 1.2.402. If an upgrade reports
`unknown identifier NowUnix`, add `pastime` to the affected source's
`uses` clause. Importing `sqlite` does not expose its private time
dependency. The same rule applies to `Monotonic` from `pastime` and to
application helpers: import their declaring unit directly.
When an unknown identifier, procedure or type is exported by an already
linked private unit, the error names that unit and suggests adding it to
`uses`. It still refuses the inaccessible name. More than one possible
unit is listed without choosing one automatically.

Later units in `uses` retain priority, including names exposed through a
public interface import. Earlier compilers applied this inconsistently to
SysUtils and paslib routines. Their shared names are `FileClose`,
`FileCreate`, `FileExists`, `FileOpen`, `FileRead`, `FileSeek`,
`FileWrite`, `IntToStr` and `StrToInt64`. `ToLower` is a SysUtils
string/character helper method and a paslib global, rather than a shared
global routine.
Their contracts can differ: `sysutils.FileExists` excludes directories
and accepts the optional link-following argument, while `paslib.FileExists`
also accepts directories. Use `sysutils.FileExists(path, False)` or
`sysutils.IntToStr(value)` when those are the intended declarations.

The compiler's optional `-warn-import-shadow` flag reports an unqualified
routine call that selects a unit imported through another unit while the
source directly imports another unit exporting the same routine name. It
names the selected declaration, the source import through which it arrived
and the directly imported alternative; qualify the call to choose explicitly.
Warnings use standard error and successful compilation still exits 0.
Default compilation, explicitly qualified calls and deliberate direct imports
of both units remain quiet. Wrong-arity errors name the selected imported
routine and relevant alternative even without the warning flag.

`pasx509` keeps its `paslib` dependency in implementation imports, so
using `pasx509` or `pastls` does not expose compiler file/string helpers.
Rebuild the affected units and their dependants after this dependency change,
including CPU variants; the interface format remains `PASLANGI36`.

Units may use units that use others, to any depth, and a program may
name them in any order: a record of a unit, `TSysError` of `SysUtils`
or one of your own with methods, is one type however many units' `.pi`
bring it in, and a routine of any unit of the chain takes it by `var`
or `out` (1.1.273; the `.pi` of a unit whose interface used a unit that
used a record with methods named the record's own helper by the
record's name, and the record became that helper where the next unit
read it: `var parameter of type TSysError given a TSysError`).

Eleven units are part of the language and need no `uses`; every program
links them. `pasobject` (`TObject`, the root of every class),
`pasroutines` (the sync types), `pasfmt` (what `Write`
prints), `passtr` (the string words), `pashash` (the hash words) and
`pastree` (the ordered tree, the heap and the store) also put their
names in every program; `pasnum` (numbers as text), `pasmap` (the hash
map), `pasheap` (the heap and the collector), `pasquad` (`Quad`) and
`pasjson` (JSON's scans) are only linked. Of each unit only the routines
the program reaches stay in it ([§22](Command-Reference)). Section 16 describes them.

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
`CPUAARCH64` on arm64, so one source builds on either machine:

```
{$ifdef CPUX86_64}
  WriteLn('amd64');
{$else}
  WriteLn('arm64');
{$endif}
```

The processor the code is compiled for (`-cpu`, [§22](Command-Reference)) names its
features too: `CPU_AVX2`, `CPU_SSE42`, `CPU_BMI1`, `CPU_SHA2` on amd64,
`CPU_CRC32`, `CPU_AES`, `CPU_PMULL`, `CPU_SHA2` on arm64, one for every
feature name `-cpu` takes, each defined when that processor has it. A
unit or a program chooses its bodies with them when it is compiled, as
the language's own words choose their kernels, and nothing is tested at
run time; a unit's build for a level ([§22](Command-Reference)) takes that level's (1.1.23,
P148):

```
{$ifdef CPU_AVX2}
  r := PasCaseCmpCpu(p, q, n);   { vpcmpeqb, 32 bytes a step }
{$else}
  r := PasCaseCmpBase(p, q, n);  { the SSE2 or NEON body }
{$endif}
```

The code says its processor itself with `{$CPU spec}` and `{$TUNE
name}` (1.1.114, P261), which take the place of `-cpu` and `-tune`
([§22](Command-Reference)) from where they stand: `spec` is what `-cpu` takes (a processor
by name, a level, features joined by `+`, `native`, `base`, `max`), and
`name` a processor of the target, `native` or `generic`. A routine is
compiled for the processor in force where its body begins, and the
main block, and a unit's initialization and finalization, for the one
in force where they begin; `CPU_<NAME>` follows `{$CPU}` at once.
`{$CPU DEFAULT}` and `{$TUNE DEFAULT}` give the command line's back.
The directives stand between routines: one inside a body is an error,
since a body's code is one processor's. So the code says what the
command line cannot, and it prevails over it (Regla 14):

```
{$CPU zen4}
function Sum(p: PByte; n: Integer): Integer;   { AVX-512 allowed here }
...
{$CPU DEFAULT}
```

A routine compiled for one processor is not put in place in the code
of another ([§5](Routines)): its instructions are its own.

`{$if expr}` and `{$elseif expr}` keep the code after them when the
expression is true, as Free Pascal's compile-time expressions do. It
takes numbers, `defined(NAME)`, the comparisons `=`, `<>`, `<`, `<=`,
`>` and `>=`, `not`, `and`, `or` and `xor`, bound as paslang's
operators bind (a comparison before `and`, [§3](Values-and-Types)), and parentheses; a
value is true when it is not 0, and a name that is not a number is an
error. `{$ifend}` ends one as `{$endif}` does, and a branch not taken
is not read. The version of the paslangc compiling is four numbers:
`PASLANG_VERSION`, `PASLANG_RELEASE`, `PASLANG_PATCH` and
`PASLANG_FULLVERSION`, the three in one, major times a million plus
release times a thousand plus patch (1.1.108 is 1001108). So a source
uses what a version brought and keeps another body for an older
compiler (1.1.108, P263):

```
{$if PASLANG_FULLVERSION >= 1001108}
  r := NewWay(x);                { what 1.1.108 brought }
{$else}
  r := OldWay(x);
{$endif}
```

`{$info msg}`, `{$note msg}`, `{$hint msg}`, `{$warning msg}` and
`{$message msg}` print `msg` on the standard error with the line and
the file, and the compilation goes on; `{$error msg}` and `{$fatal
msg}` stop it there, so a source says which paslangc it needs:

```
{$if PASLANG_FULLVERSION < 1001108}
  {$error this program needs paslangc 1.1.108 or later}
{$endif}
```

Any other directive (`{$mode objfpc}`, `{$H+}`) is read as a comment.
A brace comment ends at the first `}`, so a comment that names a
directive writes it without braces (`$CPU`).

---

_[The manual](Manual) · Chapter 2 of 22 · ← [1. Getting started](Getting-Started) · [3. Values and types](Values-and-Types) →_
