# 6. Records, pointers, arrays and slices

_[The manual](Manual) · Chapter 6 of 22 · ← [5. Routines](Routines) · [7. Classes and interfaces](Classes-and-Interfaces) →_

[`examples/records.paslang`](https://github.com/garacil/paslang/blob/main/examples/records.paslang):

```pascal
{ Records, pointers, fixed arrays and slices. }
program records;

type
  TPoint = record
    X, Y: Integer;
  end;
  PNode = ^TNode;                    { a pointer type may name a type later in the same section }
  TNode = record
    Value: Integer;
    Next: PNode;
  end;

var
  p: TPoint;
  head, n: PNode;
  fixed: array[1..3] of Integer;     { fixed bounds, no header }
  xs: array of Integer;              { a slice: pointer, length, capacity }
  i, sum: Integer;

begin
  p.X := 3;
  p.Y := 4;
  with p do                          { fields without the prefix }
    WriteLn(X * X + Y * Y);          { 25 }
  head := nil;
  for i := 1 to 3 do                 { build a list on the heap }
  begin
    New(n);                          { New allocates the pointed-to record }
    n^.Value := i * 10;
    n^.Next := head;
    head := n;
  end;
  sum := 0;
  n := head;
  while n <> nil do
  begin
    sum := sum + n^.Value;
    n := n^.Next;
  end;
  WriteLn(sum);                      { 60 }
  fixed[1] := 1;
  fixed[2] := 2;
  fixed[3] := 3;
  WriteLn(fixed[1] + fixed[2] + fixed[3], ' ', Length(fixed));   { 6 3 }
  SetLength(xs, 2);                  { slices are 0-based and grow with SetLength }
  xs[0] := 5;
  xs[1] := 6;
  SetLength(xs, 3);                  { the old elements stay }
  xs[2] := 7;
  sum := 0;
  for i := 0 to High(xs) do
    sum := sum + xs[i];
  WriteLn(sum, ' ', Length(xs), ' ', High(xs));   { 18 3 2 }
end.
```

prints

```
25
60
6 3
18 3 2
```

Record fields lie in source order, each at its natural alignment (a
`Word` on 2, an `Int32` on 4, an `Integer` on 8; a field that holds a
pointer always on 8, where the collector's maps look for it), and the
record's size rounds up to its most aligned field: `B: Byte; W: Word;
I: Int32` puts `W` at 2 and `I` at 4 and is 8 bytes. A trailing
`case Kind: Integer of` overlays variants. `New(p)` allocates the
pointed-to type and `GetMem(p, n)` allocates `n` bytes (`GetMem(p, n, 0)`
for bytes that hold no pointer). As a function, `GetMem(n)` and
`GetMem(n, 0)` give the new block as a `^Integer`, to be seen through
any view: `q := PByte(GetMem(64, 0))`. `FreeMem(p)` does nothing, the
collector gives back what nothing reaches. `safe` code refuses `GetMem`
and `FreeMem`: use typed `New`, whose size and pointer map come from the
pointed-to type. `Move(a, b, n)` copies `n` bytes
between two variables; to copy through pointers write `Move(p^, q^, n)`.
`FillChar(x, n, v)` writes the byte (or `Char`) `v` `n` times from `x`
on, by `rep stosb` on amd64 and 32 bytes a store on arm64 (1.1.122,
P272), zeros by DC ZVA when `-cpu` names an Arm core (1.1.123, P273).
A constant `n` up to 128 is stores in line, and so is `Move` of a
constant count up to 128, which reads every byte before it writes one,
so an overlap still copies right (1.1.155, P304); with AVX (`-cpu v3`,
or a processor that has it) up to 256, in 32-byte words and a
`vzeroupper` after a copy, and on arm64 two 16-byte words side by side
are one `ldp` or `stp` of Q registers (1.1.224). A record, a static
array or a set of 32 bytes assigned, `a := b`, is that `Move` of its
size, the strings it holds marked shared after it, and `x :=
Default(T)` is that `FillChar` of zeros, in line up to 256 bytes into a
variable, into any place with AVX (1.1.219, P370; 1.1.224): `b := a` of 40 bytes is six moves
(four and a `vzeroupper` with AVX), where it
tested the source's address for a zero value and called `rt_memcpy`. A
block read or written through `nil` stops with `nil pointer
dereference` and its line, as a word does (it gave zeros). `CompareByte(a, b, n)` is the difference of the first bytes of `a`
and `b` that differ, 0 when their `n` bytes are equal, and `IndexByte(x,
n, v)` the place from 0 of the byte `v` among the first `n` of `x`, -1
when it is not there: Free Pascal's System words, on the processor's
vectors (AVX2, SSE2, NEON; [Kernels and -cpu](Kernels)), at most 64 KiB a call to
the kernel, so a routine comparing or searching a long run can be
stopped between two (1.1.120, P270). A count not above 0 reads nothing,
where Free Pascal reads without an end (1.1.22, P147).
`Low`, `High` and `Length` work on static arrays, slices and
strings (of a variable, a field or an element, the length's word is
read alone, and `(i < 0) or (i > High(a))`, its kin with `>=
Length(a)` and their negations, for a slice `a` and an `Integer` `i`,
are one compare without sign and one branch, 1.1.226; an element of
such a slice is worked out from its pointer and length alone, its
capacity not read, 1.1.279): a string's `Low` is 1, its first index, and its `High` its
length (1.0.136; `Low` gave 0). `Length` also counts the entries of a
map, a tree or a heap and is 1 for a `Char`, and `Low(h)` of a heap is
its least element ([§11](Maps-Trees-Heaps-and-the-Store)). `High(x)` and `Low(x)` of an ordinal value are its
type's bounds, as `High(Byte)` is 255. Anything else is a compile error
(1.0.136; `Length(5)` gave an address, `Length` of a real 1, and `High`
of a map nonsense). A slice grows
with `SetLength` and keeps its old elements; the new ones are zero, even
when the block had room, and growing one slice never shows through
another that shares its block.

The variant part is written as in FPC and closes the record: `case
Kind: TKind of kInt: (I: Integer); kStr: (S: string); kPair: (A, B:
Int32);`. The tag, when it has a name, is a field like the others, and
every variant's fields start right after it, one variant over another:
with `A := 1` and `B := 2`, `I` reads both at once, 8589934593. The
record is as long as its longest variant needs, and nothing checks the
tag: `A` after `I := 5` is 5.

A record may also declare methods, constructors and properties. They
add no hidden field and do not change its layout. An instance method
receives the record as `Self`, by reference; its fields and other
members are visible without a prefix:

```pascal
type
  TVector = record
    X, Y: Integer;
    constructor Create(AX, AY: Integer);
    function GetLengthSquared: Integer;
    procedure Scale(K: Integer);
    class function Zero: TVector; static;
    property LengthSquared: Integer read GetLengthSquared;
  end;

constructor TVector.Create(AX, AY: Integer);
begin
  X := AX;
  Y := AY;
end;

function TVector.GetLengthSquared: Integer;
begin
  Result := X * X + Y * Y;
end;

procedure TVector.Scale(K: Integer);
begin
  X := X * K;
  Y := Y * K;
end;

class function TVector.Zero: TVector;
begin
  Result := TVector.Create(0, 0);
end;
```

`v := TVector.Create(3, 4)` constructs a new, initially zero record;
`v.LengthSquared` is 25. `v.Create(6, 8)` instead runs the constructor
on `v` itself, keeping any field it does not assign. Calling another
constructor from a constructor also uses that same `Self`, including
its string fields ([§20](Limits-and-Differences)). A method on a function result works on that
value; on a variable it changes the variable. A `class` method in a
record must be `static`, has no `Self`, and can be called as
`TVector.Zero` or `v.Zero`. A property reads or writes a field, or goes
through its declared accessor methods, with indexes as in a class.

Members are public until a visibility section says otherwise.
`private` is visible within the declaring unit; `strict private` only
inside the record's own methods. Fields precede the methods and
properties. A record has no inheritance, protected section, virtual
method or instance destructor. A record helper can add more methods
without hiding the record's own members. `with v do` finds the
record's fields, methods and properties before names around it.
[`testdata/recmeth.paslang`](https://github.com/garacil/paslang/blob/main/testdata/recmeth.paslang) and [`testdata/units/recuse.paslang`](https://github.com/garacil/paslang/blob/main/testdata/units/recuse.paslang) exercise
these operations, including records exported by a compiled unit.

`with E do` evaluates `E` exactly once, even for an empty body. For a
variable, indexed element or dereference it saves that place's address;
for a function result it saves a record of its own. Thus `with a[Next]
do begin X := 7; Y := 8 end` calls `Next` once and changes one element,
and `with Make(5) do WriteLn(X, Y)` calls `Make` once. Changing a pointer
inside `with p^ do` does not change the saved record. `with A, B do`
is `with A do with B do`: the operands are evaluated left to right,
and the last record's members take precedence. A value parameter is
still the routine's own copy when changed through a `with`; a `const`
record may be read but not assigned through it. The hidden addresses
are tracked across collection and stack growth
([`testdata/withonce.paslang`](https://github.com/garacil/paslang/blob/main/testdata/withonce.paslang)). A closure created inside keeps the
binding it saw, not a later `with`'s address. A captured local record
lives in its routine's heap box; a captured function result has a
distinct heap cell at each entry. Both remain valid after the routine
returns ([`testdata/withcapture.paslang`](https://github.com/garacil/paslang/blob/main/testdata/withcapture.paslang)).

A map or tree entry is a logical place, not a permanent table-slot
address. `with m[NextKey] do` saves the container and key once (and
any indexes into a record's static arrays, in order); its members
resolve that same entry even after insertions grow the table or split
a leaf. Reassigning `m` does not change the saved container. A missing
entry reads as a zero record without inserting it; writing a member
inserts it. A closure keeps the saved container, key and indexes
([`testdata/withmap.paslang`](https://github.com/garacil/paslang/blob/main/testdata/withmap.paslang)).

`with o do`, `o` an object, reaches what `o.Name` reaches: its fields,
properties and methods, its class's and its ancestors', its class
variables and class methods, `ClassName` and `Free`. A method with
parameters named without `(` is its method value, and `@Get` is a
function's. The reference is worked out once, into a hidden variable:
changing `o` inside does not change the object reached, and `with
TBox.Create do try ... finally Free end` frees the object it made. The
object's names hide a local's, a global's and, in a method, `Self`'s; a
member the code there may not use (strict private, or private to
another unit) is refused, not passed over. `with` takes a record or an
object, and on another type it is refused where the reference starts
([`testdata/withobj.paslang`](https://github.com/garacil/paslang/blob/main/testdata/withobj.paslang)).

Every concrete method declared here needs an implementation in the
program or the unit's implementation section, even if never called.
The compiler reports a missing body at its declaration, before linking.
Abstract class methods do not need bodies.

Records may also declare `class var` and `class property`. A class
variable is shared storage, not an instance field, and does not add to
`SizeOf` or alter the value's layout. A class property reads or writes
such a variable or a static accessor method, with the record's normal
visibility rules. Both are usable as `T.Name`, `v.Name` and plainly
inside its methods. `class constructor` and `class destructor` take
no parameters and have no `Self`: one of each per record, run once in
declaration order at startup and in reverse order at teardown. In a
unit the constructors precede `initialization` and the destructors
follow `finalization`. These lifetimes do not construct or destroy
individual record values ([`testdata/recstatic.paslang`](https://github.com/garacil/paslang/blob/main/testdata/recstatic.paslang) and
[`testdata/units/recsuse.paslang`](https://github.com/garacil/paslang/blob/main/testdata/units/recsuse.paslang)).

Records, classes and helpers can contain ordinary `const` and `type`
sections. The names belong to the enclosing type: `TInfo.Mark`,
`TInfo.TNested` or `nestedu.TInfo.TNested`, not global `Mark` or
`TNested`. Typed constants retain their own global storage; an alias
retains the denoted type's identity. Fields resume after `var` or a
visibility section. Constants, nested types, fields, methods,
properties and class variables share one namespace: duplicate names
are errors in either declaration order. The usual visibility rules
apply to constants and types too, including across compiled units.

A method sees its own type's names, inherited names for a class, then
its enclosing types. Its local declarations take precedence. A nested
record's method is implemented as `TInfo.TNested.Compute`; its header
and body see that lexical scope. The compiler's lexical scope chain
is separate from class inheritance. A helper adds its visible names
to its target without leaking them into the global scope. Constants
can also be read through a value, class reference or `with` binding;
a type-owned constant does not evaluate a value qualifier, which may
be nil. `TInfo.TMode.M1` is an explicit enumeration member, and
`Str`/`Val` use its leaf name `M1`.

Nested declarations may include forward classes and generic records.
The parameter of a generic takes precedence over an enclosing alias
of the same spelling. Qualified specialization is supported, for
example `specialize nestedgu.TContainer.TSlot<string>`. These lexical
scope rules and qualified forms are part of paslang's modern contract,
not limited by what an older Free Pascal accepts. Tests are
`nestednames`, `nestedmore`, `nestedgeneric`, their rejection cases,
and the `nestedu`/`nestedwrap`/`nestedgu` unit clients.

[`examples/scopedtypes.paslang`](https://github.com/garacil/paslang/blob/main/examples/scopedtypes.paslang)
combines nested declarations, record construction, shared class storage
and one generic identity through two aliases. It prints `packet 42 4 1`
and `ready Ready`. The shared counter is deliberately used only by main;
concurrent callers would need an atomic counter or a mutex.

`Append(s, a, b)` is `s` with `a` and `b` after its elements, a slice of
`s`'s type, as Go's `append` (1.0.132); `Append(s, u)` with `u` of `s`'s
type adds `u`'s elements, `s`'s own too. `Cap(s)` is its capacity: a
`SetLength` to a new length takes exactly that many, a grow with room to
spare as many as the block it takes holds, as Go's, and a shrink leaves
the capacity at the new length (1.1.141). `SetLength(s, 0)` leaves `s`
`nil` and lets its block go, as Pascal's `SetLength` and Go's `s = nil`
do (1.1.249: the slice kept its data pointer, so the whole block lived
until the variable died); `[]` and an `Append` of nothing to an empty
slice are `nil` too, and an `Append` of nothing gives the slice as it
was, as Go's `append(s)`. A
list in brackets where a slice goes is a new slice of it: `u := [10,
20, 30]`, `Total([1, 2, 3])`, `g := Append(g, [1, 2])`; `[]` is empty.
So `Append(s, [a, b])` adds `a` and `b` (1.0.136; the list went in as
one set bitmask, and the example below printed `1 2 3 9 1049600`), and
to a slice of slices `[a, b]` is one new element, a slice of its own.

```pascal
s := Append(s, 1, 2, 3);      { 3: 1 2 3 }
t := s;
t := Append(t, 4);            { t: 1 2 3 4 }
s := Append(s, 9);            { s: 1 2 3 9, t keeps its 4 }
s := Append(s, [10, 20]);     { a literal, then all its elements }
```

`Append` grows as `SetLength` does: in place only from the end its block
reached, its frontier, with twice the length as capacity, so a loop of
`s := Append(s, x)` costs a copy now and then, not each time; any other
slice of the block keeps what it saw (`t` above), where Go's `append`
would have written over its `t[3]`. The elements are evaluated first, in
order, and stored as `:=` stores them (a string is shared, a record
copied); `Append`'s result is a value like any other, for an argument
or an element too.

[`examples/slices.paslang`](https://github.com/garacil/paslang/blob/main/examples/slices.paslang) shows what a slice shares and what it does
not:

```pascal
{ Slices: a function that gives one back, Append in a loop, for in,
  two headers on one block, a slice of a slice, a value parameter and
  a var one, and a copy with a block of its own. }
program slices;

function Range(A, B: Integer): array of Integer;
var
  i: Integer;
begin
  Result := nil;                          { Length 0, High -1 }
  for i := A to B do
    Result := Append(Result, i);
end;

procedure Twice(A: array of Integer);     { a copy of the header }
begin
  A[0] := A[0] * 2;                       { the elements are the caller's }
  A := Append(A, 99);                     { the caller's header does not see it }
end;

procedure Grow(var A: array of Integer; X: Integer);   { var: the header too }
begin
  A := Append(A, X);
end;

var
  s, t, u: array of Integer;
  x, n: Integer;

begin
  s := Range(1, 5);
  WriteLn(Length(s), ' ', High(s), ' ', s[High(s)]);   { 5 4 5 }
  t := s;                                 { one block, two headers }
  t[0] := 10;
  u := s[1..3];
  u := u[1..2];                           { a slice of a slice: s[2..3] }
  u[0] := 30;
  WriteLn(s[0], ' ', s[2], ' ', Length(u), ' ', u[1]);  { 10 30 2 4 }
  Twice(s);
  WriteLn(s[0], ' ', Length(s));          { 20 5 }
  Grow(s, 9);
  WriteLn(Length(s), ' ', s[High(s)]);    { 6 9 }
  n := 0;
  for x in s do
    n := n + x;
  WriteLn(n);                             { 20 + 2 + 30 + 4 + 5 + 9 = 70 }
  t := nil;
  WriteLn(Length(t), ' ', High(t), ' ', t = nil);      { 0 -1 1 }
  t := Append(t, s);                      { a copy: a block of its own }
  t[0] := 0;
  WriteLn(s[0], ' ', Length(t), ' ', High(t));         { 20 6 5 }
end.
```

prints

```
5 4 5
10 30 2 4
20 5
6 9
70
0 -1 1
20 6 5
```

`t := s` copies the header, not the block: `t[0] := 10` shows in `s`.
So does a write through a value parameter (`Twice`), while the `Append`
inside it moves only the callee's own header; a routine that must grow
the caller's slice takes it as `var` (`Grow`). Growth in place keeps
the shared elements shared: after `t := s`, `SetLength(t, 8)` when
`s`'s block had room, then `t[1] := 20`, `s[1]` is 20 too; the length
is `t`'s own, the elements up to `s`'s length are still one. A copy
with a block of its own is `t := nil; t := Append(t, s)`: `Append` to a
nil slice allocates, and so does `Copy(xs, i, n)` (and `Copy(xs, i)`,
to the end), whose elements are a new slice's, as Free Pascal's
(1.1.11): 0-based, a start below 0 shortening the count, a count cut
to what is left. `Insert(x, xs, i)` (an element, a slice or a list in
brackets, before `xs[i]`) and `Delete(xs, i, n)` make a new slice for
`xs`, so one that shared its elements keeps them; `s[i..j]` shares
(below); it can be taken again
of what it gave, so `u := s[1..3]; u := u[1..2]` is `s[2..3]`. A nil
slice is a slice: `Length` 0, `High` -1, `= nil` true, `for x in` over
it does nothing, and `Append` or `SetLength` gives it a block; a
function that builds one starts with `Result := nil` or `Result := []`.

## Pointers and views

A pointer is an address; what it points at has the type of the view it
is seen through where it is used. `Pointer` is untyped: its target has a
type only through a view, and `p^` alone goes only to `Move`,
`FillChar` and the bit words ([§3](Values-and-Types)). These pointer types are predefined, each `^` of its type:
`PByte`, `PWord`, `PDWord`, `PInt8`, `PInt16`, `PInt32`, `PUInt8`,
`PUInt16`, `PUInt32`, `PShortInt`, `PSmallInt`, `PLongWord`,
`PInteger`, `PInt64`, `PSingle`, `PDouble`, `PQuad`, `PBoolean`,
`PPointer` and `PChar`; a program that declares one of these names
itself uses its own.

- `PT(q)` sees any pointer (or an address held in an `Integer`) as a
  pointer to `T`; `^T(q)` does the same in line for any type:
  `^TRec(p)^.W`.
- `T(q^)` is the `T` at that address, a variable (`Word(p^) := 7` writes
  two bytes), and `TRec(q)` of a `Pointer` is `TRec(q^)`. Through a
  typed pointer the conversion converts, as in FPC: with `pb: PByte`,
  `Integer(pb^)` is the byte widened, `PInteger(pb)^` the 8 bytes there.
- Arithmetic counts elements of the view: `PDWord(p) + 1` is 4 bytes
  on, `p + 1` of a `Pointer` 1 byte, `p[i]` the element `i` on. As a
  result only (`q := PDWord(p) + 1`) or for good (`Inc(PDWord(p))`,
  `Inc(PWord(p), 3)`, `p := PByte(p) + 1`). `q - r` of two pointers of
  one type is the elements between them (two types need one view);
  `=`, `<>`, `<` and `>` compare addresses. `@p[i]` is that element's
  address, one instruction from the registers that hold `p` and `i`
  in a loop, a `lea` on amd64 and an `add` of the shifted register on
  arm64, and a load or a store through it, `PInt64(@p[i])^`, takes
  them itself (1.1.242, P385); the value stored goes from the register
  it was worked out in, with no push while the place is named
  (1.1.243, P386).

[`examples/pointers.paslang`](https://github.com/garacil/paslang/blob/main/examples/pointers.paslang):

```pascal
{ A pointer is an address, seen as any type where it is used: views,
  arithmetic in elements of the view, View over raw memory, slices that
  share elements, and the object an address is in. }
program pointers;

type
  TPair = record
    B: Byte;
    W: Word;
    I: Int32;
  end;

var
  x: Integer;
  p, q: Pointer;
  pb: PByte;
  d, part: array of Integer;
  v: array of Byte;
  i, n: Integer;

begin
  x := $0807060504030201;
  p := @x;                                    { an untyped address }
  WriteLn(PByte(p)^, ' ', PWord(p)^, ' ', PDWord(p)^);
  WriteLn((PByte(p) + 1)^, ' ', (PWord(p) + 1)^, ' ', PWord(p)[3]);
  WriteLn(TPair(p^).W, ' ', ^TPair(p)^.I);    { a record seen at that address }
  pb := PByte(p);
  WriteLn(Integer(pb^), ' ', PInteger(pb)^ = x);   { the byte converted; 8 bytes seen }
  q := p;
  Inc(PDWord(q));                             { for good: 4 bytes on }
  WriteLn(PByte(q) - PByte(p), ' ', PDWord(q) - PDWord(p));
  v := View(PByte(p), 8);                     { the 8 bytes of x, index checked }
  n := 0;
  for i := 0 to High(v) do
    n := n + v[i];
  WriteLn(Length(v), ' ', n);
  SetLength(d, 6);
  for i := 0 to 5 do
    d[i] := i * 10;
  part := d[2..4];                            { elements 2 to 4, shared }
  part[0] := 99;
  WriteLn(Length(part), ' ', d[2], ' ', part[2]);
  WriteLn(MemSize(@d[0]) >= 48, ' ', MemBase(@d[3]) = MemBase(@d[0]));
end.
```

prints

```
1 513 67305985
2 1027 2055
1027 134678021
1 1
4 1
8 36
3 99 40
1 1
```

`View(p, n)` is the `n` elements `p` points at as a slice (`array of T`,
bytes for a `Pointer`), Go's `unsafe.Slice`; its index is checked like
any slice's, and a length below 0 stops the program. `d[i..j]` is
elements `i` to `j` of a slice or a static array as a slice that shares
them, checked where it is made (`index 9 out of range [0..4]`); it has
capacity 0, so `SetLength` gives it a block of its own. `s[i..j]` of a
string is a copy, `Copy(s, i, j - i + 1)`. `MemBase(p)`, `MemSize(p)`
and `MemEnd(p)` are the object an address is in (a heap block, the
routine's stack, the globals; 0 when none), to check by hand.

`PasStrView(p, n)` is the `n` bytes at `p` as a string, with no copy,
Go's `unsafe.String`: a view, for text that lies in a block the program
has filled and never writes again (a file read whole, a parsed
document). The byte before `p` must be in the same block and have bit 0
set, the mark of characters another string shares: no store writes it,
any number of routines read the view at once, a write through the view
copies the characters first, and the view keeps its whole block alive.
`n = 0` gives `''`; a length below 0, a nil `p` with a length, a range
past the end of the address space, and a byte before `p` without the mark
stop the program
(`paslang: string view over bytes not marked shared`). A range whose
last byte is the address space's last address passes the range check; the
bytes and their preceding shared mark must still lie in the promised
block. Nothing checks
that the bytes are not changed later through a pointer; that is the
program's promise, as in Go.

```pascal
b := PByte(GetMem(6, 0));
b[0] := 1;                                   { the shared mark }
b[1] := Byte('h'); b[2] := Byte('e'); b[3] := Byte('l'); b[4] := Byte('l'); b[5] := Byte('o');
s := PasStrView(b + 1, 5);                   { 'hello', no copy }
t := s;                                      { shared, the mark already set }
s[1] := 'j';                                 { s is 'jello', t 'hello', b unchanged }
```

A pointer one past the end of a heap block is allowed (a walk may end
there), but it points where the next block starts, so it does not keep
its own block alive: while such a pointer is in use, keep a pointer to
the block itself, as a walk that also holds its start does.

## Checking pointers

By default a pointer step or access is the instruction and nothing more.
Two checks are there when wanted.

Where the code itself names the object and the offset is a constant
(`@x`, a field or a constant element of one, a constant step on from
it), an access outside the object is an error when compiling, with or
without `-checkptr`:

```
paslangc: pointer outside its object: x has 8 bytes and this reaches bytes 8 to 8 at 6:27 in reach.paslang
```

That covers `(PByte(@x) + 8)^` of an 8-byte `x`, `PInteger(@b)^` of a
`Byte`, `^TRec(@x)^` of a smaller `x`, and `FillChar(r, 100, 0)` or
`Move(x, a, 16)` past `r` or `x`. A step alone never is
(`PByte(@x) + 8` is a fine end pointer), and a var parameter is never the
whole object: it may be one element of a bigger array.

`paslangc -checkptr` checks every step and access while the program
runs: `p + n`, `Inc`, `Dec`, `p^`, `p[i]` and every view must stay in
the object the pointer came from (a heap block, the routine's stack, the
globals), or the program stops with `pointer outside its object at line
N`. A step may reach one past the end, as in C, so a walk can end there
and come back; an access there is outside, and `p[i]` and `(p + n)^`
are held to `p`'s own object even when another block follows it. One
case is left to chance: a pointer stepped to the very end of a block and
then read with `p^` is checked against the block that follows, when one
does. The option is chosen per unit (its `.pi` says `CHECKPTR`). The
last object found is kept in the routine's record, so a loop that only
walks a pointer takes about 11 times its time, a list walk about 5 and
code without pointers the same (`make bench` measures it on `b8ptr`);
without the option no check is emitted at all. `safe` code ([§21](Reserved-Words)) has no
raw pointer work to check.

---

_[The manual](Manual) · Chapter 6 of 22 · ← [5. Routines](Routines) · [7. Classes and interfaces](Classes-and-Interfaces) →_
