# 7. Classes and interfaces

_[The manual](Manual) · Chapter 7 of 20 · ← [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) · [8. Generics](Generics) →_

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

A class value is one pointer to an instance whose first word points to
the method table. `class`, `class(Parent)` and `class(Parent, IFace)`
declare one; a class with no parent may list interfaces directly.
`TName.Create(...)` allocates and runs the constructor chosen by the
argument count and types, most derived first, so a descendant may give
`Create` another signature than its parent. A class without a
constructor still has `Create`. `virtual` and `override` dispatch through
the table; `virtual; abstract;` leaves the body to a descendant, and
creating a class that still has an abstract method is an error.
`inherited Name(args)` calls the parent's version. A `property` reads
and writes a field or a method and may be indexed. `is` tests and `as`
casts. A method value, `procedure of object` or `function ... of
object`, carries the code and `Self` (§5). A call through an interface
takes its arguments as every other call does: a string, a record, a
slice, a real, and more than five of them (1.0.135; it passed one word
an argument, so a string lost its length, and at most five). An
interface's method takes `const`, `var` and `out` parameters as a
class's does (1.0.136; `const` was a syntax error there, and a `var`
argument went as its value).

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
points to it any more ([§17](Runtime-Model)), destructor or not; there is no reference
counting.

## TObject, the root of every class

A class declared with no parent descends from `TObject`, which the
core unit `pasobject` declares ([§15](Core-Library-and-Network)): every object has what it has.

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

_[The manual](Manual) · Chapter 7 of 20 · ← [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) · [8. Generics](Generics) →_
