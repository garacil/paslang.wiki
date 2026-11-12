# 7. Classes and interfaces

_[The manual](Manual) · Chapter 7 of 22 · ← [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) · [8. Generics](Generics) →_

[`examples/classes.paslang`](https://github.com/garacil/paslang/blob/main/examples/classes.paslang):

```pascal
{ Classes: fields, constructors, methods, virtual and override, inherited,
  a property, is and as, and an interface. }
program classes;

type
  IShape = interface
    function Area: Integer;
  end;

  TShape = class(IShape)
    FName: string;
    constructor Create(const AName: string);
    function Area: Integer; virtual;
    function Describe: string;
    property Name: string read FName write FName;
  end;

  TSquare = class(TShape)
    FSide: Integer;
    constructor Create(ASide: Integer);
    function Area: Integer; override;
  end;

constructor TShape.Create(const AName: string);
begin
  FName := AName;
end;

function TShape.Area: Integer;
begin
  Result := 0;
end;

function TShape.Describe: string;
begin
  Result := FName;
end;

constructor TSquare.Create(ASide: Integer);
begin
  inherited Create('square');        { the parent constructor first }
  FSide := ASide;
end;

function TSquare.Area: Integer;
begin
  Result := FSide * FSide;
end;

var
  s: TShape;
  q, back: TSquare;
  a: IShape;

begin
  q := TSquare.Create(5);
  s := q;                            { a descendant fits the parent type }
  WriteLn(s.Describe, ' ', s.Area);  { the override runs: square 25 }
  s.Name := 'box';                   { the property writes the field }
  WriteLn(s.Name);
  if s is TSquare then               { is asks the class at run time }
  begin
    back := s as TSquare;            { as casts, checked }
    WriteLn(back.FSide);             { 5 }
  end;
  a := q;                            { through the interface }
  WriteLn(a.Area);                   { 25 }
end.
```

prints

```
square 25
box
5
25
```

An implicit class value conversion accepts `nil`, the same class (including
an alias), or a descendant where an ancestor is required. This applies to
assignments, fields, collection elements, value and `const` arguments,
and function results. Unrelated classes, implicit narrowing from an
ancestor to a descendant, and implicit object/scalar conversions are
compile errors. `var` and `out` retain their exact variable type contract.
A forward class is checked after its complete declaration supplies its
ancestry, retaining the original conversion's source position.

`x as TChild` performs a checked class cast. Explicit byte views and
casts follow their existing rules ([§6](Records-Pointers-Arrays-and-Slices)); an object can still be passed
or assigned to untyped `Pointer`. Declared implicit operators and
implemented interfaces retain their conversion rules. Valid upcasts
add no runtime check. Recompile earlier application and library sources
to apply these static checks; existing compiled bodies are not checked
again when imported. [`testdata/classvalues/`](https://github.com/garacil/paslang/tree/main/testdata/classvalues) covers these contexts on
both targets, with GC stress and one scheduler CPU.

A class value is one pointer to an instance whose first word points to
the method table. `class`, `class(Parent)` and `class(Parent, IFace)`
declare one; a class with no parent may list interfaces directly.
`TName.Create(...)` allocates and runs the constructor chosen by the
argument count and types, most derived first, so a descendant may give
`Create` another signature than its parent. A class without a
constructor still has `Create`. `virtual` and `override` dispatch through
the table; `virtual; abstract;` leaves the body to a descendant, and
creating a class that still has an abstract method is an error. So is
`inherited` of a method that is abstract in the parent, which has no
body to call (1.2.380, [`testdata/classbad/inhabstract`](https://github.com/garacil/paslang/blob/main/testdata/classbad/inhabstract.paslang)).
`inherited Name(args)` calls the parent's version. A `property` reads
and writes a field or a method and may be indexed. The two accessors
are independent: `property Pair: TPair read FPair write SetPair;` reads
the whole field and calls `SetPair` only for an assignment. A record,
static array or 32-byte set keeps every byte when copied, passed by
value or passed as `const`; a following field or array index reads that
value. `box.Values[2]` may index an array-valued plain property. A
bracket-parameter property such as `Items[I: Integer]` instead uses
accessor methods. [`testdata/propfield.paslang`](https://github.com/garacil/paslang/blob/main/testdata/propfield.paslang) covers the mixed field
reader and method writer, including one-word records on both targets.
`is` tests and `as` casts. A method value, `procedure of object` or
`function ... of
object`, carries the code and `Self` (§5). A call through an interface
takes its arguments as every other call does: a string, a record, a
slice, a real, and more than five of them (1.0.135; it passed one word
an argument, so a string lost its length, and at most five). An
interface's method takes `const`, `var` and `out` parameters as a
class's does (1.0.136; `const` was a syntax error there, and a `var`
argument went as its value).

An object goes wherever its interface goes: into a variable, as an
argument (`Show(sq)` for `procedure Show(S: IShape)`), as a function's
result or `Exit(obj)`, into an element or a field. The interface value
is the object and its class's table for that interface. A call through
it runs the object's own method, and a virtual one is looked up in the
object's table, so a descendant's override runs as it does through the
class. A class goes only into an interface that it or an ancestor
lists; an interface goes where its parent interface goes, but an object
whose class lists `IMore` does not go into an `IBase` variable, as in
Free Pascal (`TA does not implement IBase at 24:17`) (1.1.15, P140; only
an assignment bound an object, an argument went as the object alone
and a call through it died, and the class's method ran, not the
override).

`TFoo = class(TParent);` declares a class with nothing of its own, the
parent's members and nothing else, as Object Pascal does; a family of
exception classes is written so (`EConvertError = class(Exception);`).
`TFoo = class;` and `IFoo = interface;` declare a class or an
interface forward, so that types can name each other: a later type
declaration in the same declarations (a program's, a routine's, or a
unit's interface part) declares it whole, and it is the same type.
Until then it can be named, as a field's, a parameter's or a result's
type, in `class of TFoo` and in `^TFoo`, but it is no parent and no
interface a class implements; declarations that end with one still
forward, a class declared forward and completed as an interface or as
a record, and a class that names itself as its parent are errors
(`forward type TFoo not resolved at 3:3`). The whole declaration may
come after a `var` or a routine, as Free Pascal allows (1.1.14, P139;
the short form was `class member`, and nothing could be declared
forward).

```pascal
type
  TNode = class;                  { forward: TList names it }
  TList = class
    First: TNode;
  end;
  TNode = class                   { the same type, whole }
    Next: TNode;
    Owner: TList;
  end;
  TMark = class(TNode);           { nothing of its own }
```

`is` never stops: of `nil` it is False for every class. `as` stops the
program when the object is not of the class named (`a` holding a `TC`,
`a as TB`), with `paslang: as failed` on standard error and exit
status 1, and no line is named; `nil as T` is `nil` and goes on. So a
cast that may fail asks `is` first, and a bare `as` says the object is
expected to be of that class.

Inside a method, `Self` is the object the method was called on: a field
is `FSide` or `Self.FSide`, and `Result := Self` gives the object back.
It is a hidden local of every method, so a local of that name is a
`duplicate identifier Self`.

`public`, `published`, `protected`, `private`, `strict protected` and
`strict private` begin sections of a class, and the compiler holds to
them (1.0.137; they restricted nothing before). A member before any
section is public. A `private` member is reached anywhere in the unit
(or program) that declares the class; a `strict private` one only
inside the methods of that class. A `protected` member is reached in
the declaring unit and inside the methods of the class's descendants,
in any unit; a `strict protected` one only inside those methods. The
rules hold for fields, methods, constructors, properties and method
values, through `Self` written or left out, through another instance of
the class, in nested routines and closures of a method, and in `with`.
A member out of reach is an error that names it: `FBalance is private
to TAccount at 12:9`. As before, a property declared after `private` or
`protected` has no run-time type information, and every other property
is published (below). A unit's `.pi` carries each member's section, and
a descendant declared in another unit keeps its parent's virtual
methods, interfaces and properties (1.0.137; they were lost, and a
descendant in another unit reused the parent's virtual slots).

A destructor is a method like the others: `destructor Destroy` runs
when it is called, `obj.Destroy`, and never on its own. `obj.Free`
calls `Destroy` when `obj` is not `nil` (1.0.137; it did nothing): the
class's own or an ancestor's, through the table when it is virtual;
`obj` is worked out once, so `List[Next].Free` reads the index once. A
class with no `Destroy` makes `Free` do nothing, and a class that
declares its own method named `Free` calls that. `pas obj.Free` runs the
destructor as a routine. `inherited Destroy`, `inherited Create` or a
bare `inherited` with no ancestor that has the method does nothing
(1.0.137; it was an error). An object's memory goes back when nothing
points to it any more ([§19](Runtime-Model)), destructor or not; there is no reference
counting.

## TObject, the root of every class

A class declared with no parent descends from `TObject`, which the
core unit `pasobject` declares ([§16](Core-Library-and-Network)): every object has what it has.

| Member | What it does |
|---|---|
| `constructor Create` | makes the object; a class without a constructor of its own still has it |
| `destructor Destroy; virtual` | does nothing; a class overrides it, and `Free` calls it |
| `procedure AfterConstruction; virtual` | called on a new object when its constructor has run, when the class overrides it |
| `procedure BeforeDestruction; virtual` | called before `Destroy` when `Free` or an outermost `x.Destroy` ends the object; an `inherited Destroy` does not call it |
| `function Equals(Obj: TObject): Boolean; virtual` | `Obj` is the same object |
| `function GetHashCode: Int64; virtual` | the object's address |
| `function ToString: string; virtual` | the class's name |
| `ClassName` | the name of the object's class, as declared |
| `ClassNameIs(name)` | the name compared with ASCII letters in either case |
| `InstanceSize` | the bytes an object of the class takes |

The class words (`ClassName`, `ClassNameIs`, `InstanceSize`) read the
object's method table, which carries the class's name, as a string
literal lies (so `ClassName` gives it back without a copy), and the
size of an instance; inside a method they are `Self`'s. `TObject`'s own
`Create` and `AfterConstruction` do nothing, so no call is written for
them: a constructor costs what its own body costs. A method declared
again with the signature of an inherited virtual one overrides it, with
`override` written or not, so `destructor Destroy;` in any class is the
one `Free` runs. The memory of an object goes back to the collector
when nothing points to it, whatever the destructor does. An object of
any class can be raised ([§9](Errors)).

## Class methods, class references and class variables

A class can be worked with before any object exists (1.1.4):

[`examples/registry.paslang`](https://github.com/garacil/paslang/blob/main/examples/registry.paslang):

```pascal
{ Class methods and class references: a registry of shape classes
  that makes an object of whichever class a name picks, through a
  virtual constructor, and counts them in a class variable. }
program registry;

type
  TShape = class
  private
    class var FMade: Int64;           { one for the class and its descendants }
  public
    Size: Int64;
    constructor Create(ASize: Int64); virtual;
    class function Kind: string; virtual;   { Self is the class }
    class function Describe: string;
    class property Made: Int64 read FMade;
    function Area: Int64; virtual;
  end;

  TSquare = class(TShape)
    class function Kind: string; override;
    function Area: Int64; override;
  end;

  TTriangle = class(TShape)
    class function Kind: string; override;
    function Area: Int64; override;
  end;

  TShapeClass = class of TShape;      { holds TShape or a descendant }

constructor TShape.Create(ASize: Int64);
begin
  Size := ASize;
  FMade := FMade + 1;
end;

class function TShape.Kind: string;
begin
  Result := 'shape';
end;

class function TShape.Describe: string;
begin
  Result := ClassName + ' draws a ' + Kind;   { the class it was called for }
end;

function TShape.Area: Int64;
begin
  Result := 0;
end;

class function TSquare.Kind: string;
begin
  Result := 'square';
end;

function TSquare.Area: Int64;
begin
  Result := Size * Size;
end;

class function TTriangle.Kind: string;
begin
  Result := 'triangle';
end;

function TTriangle.Area: Int64;
begin
  Result := Size * Size div 2;
end;

var
  classes: array[0..2] of TShapeClass;

function Find(const Name: string): TShapeClass;
var
  i: Int64;
begin
  Result := nil;
  for i := 0 to 2 do
    if classes[i].Kind = Name then
      Result := classes[i];
end;

var
  c: TShapeClass;
  s: TShape;

begin
  classes[0] := TShape;               { a class is a value }
  classes[1] := TSquare;
  classes[2] := TTriangle;
  WriteLn(TSquare.Describe);
  c := Find('triangle');
  s := c.Create(6);                   { an object of the class c holds }
  WriteLn(s.ClassName, ' ', s.Area);
  s := Find('square').Create(5);
  WriteLn(s.ClassName, ' ', s.Area, ' ', Ord(s.InheritsFrom(TShape)));
  WriteLn(TShape.Made, ' made');
end.
```

prints

```
TSquare draws a square
TTriangle 18
TSquare 25 1
2 made
```

- `class function` and `class procedure` declare a class method; its
  body says `class` too (`class function TShape.Kind`). Inside it `Self`
  is the class, not an object: the class it was called for, so
  `ClassName` and a virtual class method answer for a descendant when a
  descendant's name, a descendant's object or a reference holding a
  descendant calls it. It reaches the class's class variables, class
  properties and other class methods, and makes objects with a
  constructor, of `Self`'s class; a field or an object's method is a
  compile error there. A class method can be `virtual`, overridden and
  `abstract`, and it takes a slot in the method table as an object's
  method does. `static` after one makes a routine in the class's name
  space with no `Self` at all.
- `class of T` is a class reference: one word, the address of a class's
  method table, that holds `T` or a class that descends from it (a
  compile error otherwise). A class's name where a value goes is the
  class; `TClass` is `class of TObject` and holds any class. Through a
  reference: its class methods, `ClassName`, `ClassNameIs`,
  `InstanceSize`, `ClassParent` and `InheritsFrom(C)`, and a
  constructor, which makes an object of the class it holds, of that
  class's size: a `virtual` constructor, overridden, runs the held
  class's own. `x.ClassType` is the class of object `x`; `=` and `<>`
  compare two references.
- `class var` starts class variables, and `x: T; static;` declares one:
  one variable for the class and all its descendants, a global the
  program or unit holds (the debugger shows it as `TShape.FMade`).
- `class property` reads and writes a class variable, or goes through a
  `static` class method.
- `class constructor` and `class destructor` (no parameters, one of
  each per class) run before the unit's `initialization` part, or the
  program's first statement, and after its `finalization`, or its last
  statement, last first.

A class method call costs what a method call costs: `Self` is the table
the class or the object already has, and a virtual one reads one slot.

## Helpers

A helper adds methods to a type that is already declared, a builtin one
too, without a descendant and without touching the type (1.1.9):
`type helper for T` for a simple type (a string, an integer, a real, a
Char, a Boolean, an enumeration, a set), `record helper for R` for a
record and `class helper for C` for a class.

[`examples/helpers.paslang`](https://github.com/garacil/paslang/blob/main/examples/helpers.paslang):

```pascal
{ Helpers: methods added to string, to Integer and to a record without
  touching them. Self is the value, and a method may change it. }
program helpers;

type
  TTextHelper = type helper for string
    function Reversed: string;
    function Count(C: Char): Int64;
    procedure Surround(const L, R: string);
    function GetWide: Boolean;
    property Wide: Boolean read GetWide;
  end;

  TNumHelper = type helper for Int64
    function Digits: Int64;
    class function Biggest(A, B: Int64): Int64; static;
  end;

  TSpan = record
    First, Last: Int64;
  end;

  TSpanHelper = record helper for TSpan
    function Len: Int64;
    procedure Widen(By: Int64 = 1);
  end;

function TTextHelper.Reversed: string;
var
  i: Int64;
begin
  Result := '';
  for i := Length(Self) downto 1 do
    Result := Result + Self[i];
end;

function TTextHelper.Count(C: Char): Int64;
var
  i: Int64;
begin
  Result := 0;
  for i := 1 to Length(Self) do
    if Self[i] = C then
      Result := Result + 1;
end;

procedure TTextHelper.Surround(const L, R: string);
begin
  Self := L + Self + R;               { changes the caller's string }
end;

function TTextHelper.GetWide: Boolean;
begin
  Result := Length(Self) > 8;
end;

function TNumHelper.Digits: Int64;
var
  n: Int64;
begin
  Result := 1;
  n := Self;
  while n >= 10 do
  begin
    n := n div 10;
    Result := Result + 1;
  end;
end;

class function TNumHelper.Biggest(A, B: Int64): Int64;
begin
  if A > B then
    Result := A
  else
    Result := B;
end;

function TSpanHelper.Len: Int64;
begin
  Result := Last - First + 1;         { the record's fields, as Self's }
end;

procedure TSpanHelper.Widen(By: Int64);
begin
  First := First - By;
  Last := Last + By;
end;

var
  s: string;
  n: Int64;
  sp: TSpan;

begin
  s := 'paslang';
  WriteLn(s.Reversed, ' ', s.Count('a'), ' ', Ord(s.Wide));
  s.Surround('<', '>');
  WriteLn(s, ' ', Ord(s.Wide), ' ', 'level'.Reversed);
  n := 40961;
  WriteLn(n.Digits, ' ', Int64.Biggest(n, 7), ' ', n.Biggest(3, 9));
  sp.First := 10;
  sp.Last := 14;
  sp.Widen;
  sp.Widen(3);
  WriteLn(sp.First, '..', sp.Last, ' ', sp.Len);
end.
```

prints

```
gnalsap 2 0
<paslang> 1 level
5 40961 9
6..18 13
```

- A helper's methods are called on a value of the type, `s.Reversed`, a
  literal or a constant too (`'level'.Reversed`), and read one another
  and a record's fields without `Self.`. Inside one, `Self` is the
  value, by reference: a method that assigns `Self` or a field changes
  the caller's variable. On a value that is no variable (a literal, a
  result, a `const` parameter) it works on a copy.
- A `class function ... static;` is called through a value or through
  the type's name, `Int64.Biggest`, `string.Join`. A helper's class
  method is always static, and a helper has no fields and no virtual
  method.
- A type or record helper may declare a constructor. `T.Create(...)`
  returns a new zero-initialized value of the helped type;
  `v.Create(...)` runs it on `v`. Inside it, `Self` is that value by
  reference, just as in a record's constructor.
- A class helper may declare a constructor too (1.1.231), a
  constructor of the class: `TFoo.Make(5)` runs it on a new `TFoo` and
  then its `AfterConstruction`, `TBar.Make(5)` on a new `TBar`, a class
  reference's `c.Make(5)` on a new object of the class it holds, and
  `f.Make(5)` on `f`, as a method, with no new object. A static method
  of a class helper is called through the class's name too,
  `TFoo.Helped`; the helper's member of the name hides the class's, as
  on an object ([`testdata/helpctor`](https://github.com/garacil/paslang/blob/main/testdata/helpctor.paslang), [`testdata/units/helpctoruse`](https://github.com/garacil/paslang/blob/main/testdata/units/helpctoruse.paslang)). A
  helper has no class constructor and no destructor.
- `property P: T read GetP write SetP;` reads and writes through the
  helper's methods, with an index in brackets as a class's does.
- `type helper(TBase) for string` descends from another helper for the
  same type and has its methods too. The helper in scope for a type is
  the last one declared or brought by `uses`, as in Free Pascal: a
  second helper for `Int64` hides the first unless it descends from it.
  `private` and `strict private` hold as in a class.
- A class's member is looked up from the value's class to its parents,
  at each class the helper for that class first and then the class's
  own members, as Free Pascal's compiler does (1.1.232): a helper for
  `TFoo` hides `TFoo`'s method of its name, but not a `TBar`'s own
  method, its override or its field of that name, and a helper for
  `TBar` leaves `TFoo`'s helper in reach for the names it does not
  have. A `TBar` held in a `TFoo` variable reaches `TFoo`'s helper; the
  class's name and a `with` look the same way ([`testdata/helplevel`](https://github.com/garacil/paslang/blob/main/testdata/helplevel.paslang)).
- A helper's method is a routine whose first parameter is `Self`; a call
  costs what a routine's call costs.

## Published properties

A published property that reads or writes a field can be reached by its
name while the program runs. The name is compared without regard to
case, and an object finds its parents' properties too. `o` is an object
and `name` a string:

| Word | What it does |
|---|---|
| `PropKind(o, name)` | the kind of the property, an `Integer`: 0 when `o` has no published property of that name, 1 an integer or another ordinal, 2 a `string`, 3 a method value |
| `GetPropInt(o, name)` | a kind-1 property's value as an `Integer`, read at its field's width and sign; 0 when there is none |
| `SetPropInt(o, name, v)` | writes `v` into a kind-1 property's field at its width (a `Word` keeps the low 16 bits); nothing for another kind |
| `GetPropStr(o, name)` | a kind-2 property's string; `''` when there is none |
| `SetPropStr(o, name, s)` | writes a kind-2 property |
| `SetPropMeth(o, name, m)` | stores the method value `m` in a kind-3 property |
| `CallProp(o, name)` | calls the method value a kind-3 property holds, with no arguments, and gives what it returns as an `Integer` |

```
type
  TBox = class
    FW: Word;
    FName: string;
    FOn: procedure of object;
    procedure Ping;
    property Width: Word read FW write FW;
    property Name: string read FName write FName;
    property OnPing: procedure of object read FOn write FOn;
  end;
...
SetPropInt(b, 'width', 70000);
WriteLn(GetPropInt(b, 'Width'));         { 4464: the Word's 16 bits }
SetPropStr(b, 'Name', 'crate');
SetPropMeth(b, 'OnPing', b.Ping);
CallProp(b, 'OnPing');                   { runs b.Ping }
WriteLn(PropKind(b, 'Name'), PropKind(b, 'Nope'));   { 20 }
```

The table is the class's: one entry per published property with a
field behind it (its name, kind, width and the field's offset), found
through the word before the method table. A property read or written
through methods has no entry.

[`examples/properties.paslang`](https://github.com/garacil/paslang/blob/main/examples/properties.paslang) reads settings into an object by name:

```pascal
{ Published properties by name while the program runs: settings
  applied to an object, a method property called, a descendant's
  property found through a parent variable, and what has no entry. }
program properties;

type
  TDevice = class
    FName: string;
    FBaud: Word;
    FHits: Integer;
    FOnPoll: function: Integer of object;
    FSecret: Integer;
    function Poll: Integer;
    property Name: string read FName write FName;
    property Baud: Word read FBaud write FBaud;
    property Sample: Integer read Poll;         { through a method: no entry }
    property OnPoll: function: Integer of object read FOnPoll write FOnPoll;
  private
    property Secret: Integer read FSecret write FSecret;   { no entry either }
  end;

  TLamp = class(TDevice)
    FWatts: Integer;
    property Watts: Integer read FWatts write FWatts;
  end;

function TDevice.Poll: Integer;
begin
  FHits := FHits + 1;
  Result := FHits * 100;
end;

var
  lamp: TLamp;
  dev: TDevice;
  keys: array of string;
  vals: array of Integer;
  i: Integer;

begin
  lamp := TLamp.Create;
  dev := lamp;                            { the object's class is asked, not the variable's }
  keys := ['baud', 'watts', 'secret', 'sample', 'volts'];
  vals := [70000, 60, 7, 9, 12];
  for i := 0 to High(keys) do
    case PropKind(dev, keys[i]) of        { 1 integer, 2 string, 3 method, 0 none }
      1: SetPropInt(dev, keys[i], vals[i]);
      0: WriteLn('no property ', keys[i]);
    end;
  SetPropStr(dev, 'NAME', 'desk');        { the case of the name does not matter }
  WriteLn(GetPropStr(dev, 'name'), ' ', GetPropInt(dev, 'baud'), ' ', lamp.Watts);   { desk 4464 60 }
  SetPropMeth(dev, 'onpoll', @lamp.Poll);
  WriteLn(CallProp(dev, 'OnPoll'), ' ', CallProp(dev, 'OnPoll'), ' ', dev.FHits);   { 100 200 2 }
  WriteLn(PropKind(dev, 'sample'), PropKind(dev, 'secret'), PropKind(dev, 'watts'), PropKind(dev, 'onpoll'));   { 0013 }
end.
```

prints

```
no property secret
no property sample
no property volts
desk 4464 60
100 200 2
0013
```

The words ask the object's class, not the variable's: `dev` is a
`TDevice` that holds a `TLamp`, and `watts` is found. `PropKind` first:
a set word does nothing for a name that has no entry or holds another
kind (`SetPropStr` of a kind-1 property changes nothing), `GetPropInt`
and `GetPropStr` of such a name give 0 and `''`, `CallProp` gives 0,
and `GetPropInt` of a string property is not its string. The value
goes through the field's own width and sign: an `Int8` written -5
reads -5, a `Boolean` written 1 reads 1, and `Baud` above kept the low
16 bits of 70000. A property without a field behind it, `Sample` read
through `Poll`, and one declared after `private` or `protected`,
`Secret`, have no entry: for the words they are not there.

---

_[The manual](Manual) · Chapter 7 of 22 · ← [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) · [8. Generics](Generics) →_
