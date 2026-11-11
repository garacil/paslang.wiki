# 5. Routines

_[The manual](Manual) · Chapter 5 of 22 · ← [4. Control flow](Control-Flow) · [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) →_

[`examples/routines.paslang`](https://github.com/garacil/paslang/blob/main/examples/routines.paslang):

```pascal
{ Procedures and functions: value, var and out parameters, defaults,
  overloads, forward declarations and nested routines. }
program routines;

function Square(X: Integer): Integer;
begin
  Result := X * X;                      { Result is the function value }
end;

procedure Swap(var A, B: Integer);      { var: the caller's own variables }
var
  t: Integer;
begin
  t := A;
  A := B;
  B := t;
end;

procedure Digits(N: Integer; out Tens, Units: Integer);  { out: results only }
begin
  Tens := N div 10;
  Units := N mod 10;
end;

procedure Greet(const Name: string; Times: Integer = 1);   { a default value }
var
  i: Integer;
begin
  for i := 1 to Times do
    WriteLn('hello ', Name);
end;

procedure Show(N: Integer); overload;   { two routines, one name }
begin
  WriteLn('integer ', N);
end;

procedure Show(S: string); overload;
begin
  WriteLn('string ', S);
end;

procedure Later(N: Integer); forward;   { declared now, written below }

procedure First;
begin
  Later(1);
end;

procedure Later(N: Integer);
begin
  WriteLn('later ', N);
end;

procedure Outer;                        { a nested routine sees the outer locals }
var
  total: Integer;

  procedure Add(K: Integer);
  begin
    total := total + K;
  end;

begin
  total := 0;
  Add(2);
  Add(3);
  WriteLn(total);                       { 5 }
end;

var
  a, b, t, u: Integer;

begin
  WriteLn(Square(7));                   { 49 }
  a := 1;
  b := 2;
  Swap(a, b);
  WriteLn(a, ' ', b);                   { 2 1 }
  Digits(47, t, u);
  WriteLn(t, ' ', u);                   { 4 7 }
  Greet('ana');
  Greet('bo', 2);
  Show(3);
  Show('x');
  First;
  Outer;
end.
```

prints

```
49
2 1
4 7
hello ana
hello bo
hello bo
integer 3
string x
later 1
5
```

A routine's constants, types and nested routines are its own, as in
every Pascal (1.1.12): seen in it and in the routines it nests, gone
after it, so two routines may each have a nested `Sub` or a constant
`K`, and a name declared inside hides the ones of the routines around
it and the program's, whatever the kinds of the two, as in Free Pascal:
a nested function `X` is called where a global variable `X` is around
it, and a constant or a type of a routine hides a routine, a variable
or a constant around it (1.1.36, P159; the global variable was read in
silence, and the other kinds were refused). Inside one routine a
variable, a parameter, a constant, a type and a nested routine may not
share a name, and a variable or a parameter may not take the name of a
routine around it ([§20](Limits-and-Differences)).

A routine takes up to 32 parameters. `var` passes the caller's variable,
`out` the same but for results only, `const` promises not to change it.
A `var` or `out` parameter takes a variable of its own type alone, as
Pascal's reference says: a `Single` for a `var Double`, a `TDer`
variable for a `var TBase`, another record or another enumeration is
refused (`var parameter of type TBase given a TDer`), and an open
array parameter, `var A: array of T`, takes any array of `T`, a named
one too, and no array of another element (1.1.252, P422: they were
taken, and the routine wrote one type's bytes into a variable of
another).
A parameter without them is a copy: a routine that changes its string,
record or array parameter changes its own copy, and the caller's
variable keeps its value. A routine may avoid the copy only when
neither its body nor a routine it calls can change that caller storage;
the spelling of a routine's name changes no value-parameter guarantee
(P589). The elements of a dynamic array are shared, as the array is
a reference. A `const` parameter is the caller's value itself (1.1.1):
nothing is copied or marked on the way in, so a hash of a megabyte
passed as `const` costs the hash alone, and the caller's next write to
that string copies nothing; a routine that assigns to a `const`
parameter, passes it as `var` or `out`, or changes it in any other way
is refused (`S is a const parameter: the routine may not change it or
pass it as var; copy it into a variable first`).
Its address may be taken and it may be viewed (`q as array[0..1] of
Integer`, `Move(S[1], ...)`, a kernel's pointer): the bytes are the
caller's, so a write through that pointer is the caller's too.

**Routines put in place.** A small plain routine of the same unit
costs no call (1.1.1): the compiler copies its body where it is
called. Plain means no nested routine, closure or constructor, and of
the methods only an object's method of a class called with the
dispatch the compiler fixes, one no override can change or one reached
through `inherited`: its `Self` is the object the call gives, the
caller's own variable when the body never writes `Self`, else a hidden
one (1.1.221), and a virtual call keeps its dispatch; parameters,
locals and result of an integer, Boolean,
enumeration, subrange or pointer type, `var` or `out` parameters
of a record too (1.1.126), and a result that is a record, a static
array or a set of 32 bytes (1.1.220); a body of assignments, ifs,
cases, `while`, `repeat` and `for` loops (a `for x in` only over a
static array), calls, `Write`, `Inc`, `Dec`, `Halt`, `Sleep`, `Send`,
`Close`, and `Break` or `Continue` in loops of its own, and nothing
else (no `Exit`, `try`, `raise`, `with`, `lock`, `once`, `pas`,
`select`, `ReadLn`, `New`, `asm`, and no `for x in` over a slice, a
string, a set, a map or a tree); a routine
never goes into itself. Small means the body counts `-inline n`
statements and expression nodes or fewer, 40 unless the flag says
otherwise; `inline` after the head puts the routine in whatever its
size, and `-inline 0` is the size level, where every routine exists
once and is called from everywhere. The places taken are a call
statement, an assignment whose right side is the call, and a call
evaluated first in an `if`, a `case`, an assignment's value or place,
the arguments of a call or of `Write`, and the condition of a `while`
or a `repeat`. The routine's parameters become hidden variables of
the caller assigned from the arguments in order (a `var` parameter is
the place given, its fields the fields of the caller's record; a value
parameter the routine never changes, given a constant or a variable of
the caller's own, is that itself), its
locals hidden variables that start at zero as in the routine, `Result`
the variable the assignment takes; a stop inside reports the routine's
own line, and `DumpLocals` in a routine keeps it a routine. A call
stays a call where the place given for a `var` parameter is found
through a variable another `var` parameter is given, such as
`Bump(b[j], j)`: the routine may change `j` before it writes the place,
and the call reached the place by the address it took first. A
function whose result is a block takes the variable its value goes to
as `Result`, or a hidden one copied there, which starts at zero unless
every path writes it, whole or field by field, before reading it; one
whose body ends with `Result :=` a place, `Result` named nowhere else,
gives that place: `F(x).Field` where the call was reads the field from
where `Result` came, `G[k].Field`, one load, and `r := F(x)` copies it
once (1.1.220). A
function with no locals whose body is `Result :=` one expression that
makes no call goes in as that expression wherever it is used (1.1.112),
in a condition or an operand as well, each argument standing for its
parameter when it is a constant or cannot fail, and a `var` parameter
given a variable being that variable (1.1.126), and a method's object
being its `Self` when it is a variable (1.1.221). A failure inside the
copied expression names the operation's own source line, including
constant and variable indexes, a division or a nil object's field, with
the same line at
`-inline 0`. An argument that fails names its own line at the call.
The
output of a program is the same at every level: [`testdata/inline1`](https://github.com/garacil/paslang/blob/main/testdata/inline1.paslang)
runs under `make check` both ways. `-inline-trace` says on the error
output why a routine called in one of those places stays a call; a
routine called only elsewhere stays a call without a line. To debug a routine that goes in
place, compile with `-inline 0`: a debugger then finds the routine and
its variables where the source has them (`-debug`, [§19](Runtime-Model), does so by
itself).

```
$ paslangc -inline-trace prog.paslang
inline: Count stays a call: its body has a statement that stays in its own frame (Exit, try, raise, with, pas, select, ReadLn, New, asm), or names a routine as a value, or calls itself
inline: Big stays a call: measures 88 against -inline 40
```

**Routines that call nothing.** A routine whose body makes no call and
no `asm`, with a frame of 1 KiB or less, starts with no stack check
(1.1.142; one with a loop too since 1.1.147, its loops tested since
then by nothing): its
caller's check left 2 KiB below the caller's frame, as Go makes such a
function NOSPLIT. A function of that kind with no locals whose body is
`Result :=` one expression is a leaf when the expression is made of
constants, its parameters, and fields of an object parameter (`Self`
too), joined by `+`, `-`, `*`, `and`, `or`, `xor`, `shl`, `shr`, `not`
and unary `-`, its parameters and result are integers, enumerations,
subranges, pointers or objects of a word passed by value, and they are
at most three with `Self` on amd64 and eight on arm64: it has no frame
either, its parameters stay in the registers they arrive in, and its
value is worked out in registers and returned. `Twice`, `Result := K *
2`, runs four instructions where it ran thirteen. A debugger finds a
leaf's parameters in those registers; a nil object read in a leaf stops
the program with the leaf's line, as anywhere; under `-debug` every
routine keeps its frame and its check.

A default value is a constant expression of the parameter's type (an
integer one converts for a real parameter), `nil` for a pointer, an
object, a class, a routine value, an interface or a slice, and a
constant set in brackets for a set (1.1.6); once a parameter has a
default every later parameter needs one. A method, a constructor, a
class method and an interface's method take defaults as a routine does
(1.1.6); a method's body may repeat its declaration's defaults or leave
them out. A call gives every argument that has no default, and no more. Routines of one name
declared together, in one routine, the program or a unit, are overloads
with or without `overload`; the routines of a name inside a routine,
the program's own and a later unit's hide the ones around them and an
earlier unit's, whatever their parameters, unless they are declared
`overload`, as in Free Pascal: a program's `Half(X: Double)` beside a
unit's `Half(X: Integer)` makes `Half(3)` the program's, and declared
`overload` the unit's (1.1.37, P160). The call picks the one whose argument types fit best: the
same types first, then an integer that widens without losing a value
(the nearer width first, the same sign before the other: a `Byte` goes
to `Word` before `Int16`, an `Int8` never to `Word`), then an integer
for a real, a `Double` before a `Single`. A constant with no type of its own is an `Integer`, so
`Put(5)` takes `Put(x: Word)` before `Put(x: Byte)`, and `Int8` before
`Byte`; `Put(300)` takes `Word`. A `var` parameter takes its own type
alone. Two routines that fit equally well are an ambiguous call.
Beyond those, an argument fits every parameter a call converts it into:
a subrange for its host, a list in brackets for a set of its kind, then
for a slice, then for an `array of const`, `nil` for a reference, a
pointer for `Pointer`, an object for an ancestor and a class reference
for another (the nearest first), a `Char` for a string, an object for
an interface it implements, then for `Pointer`. `F('x')` takes `F(C:
Char)` before `F(const S: string)`; `F(k)` with a `TGrand` takes `F(X:
TKid)` before `F(X: TBase)`, and `H(TGrand)` `H(K: TKidClass)` before
`H(K: TBaseClass)`; `F([1, 2])` takes `array of Int64` before `array of
const`, `F(5)` `F(X: Double)` before `F(X: Single)`. Where Free Pascal
3.2.2 ties those pairs, paslang takes the more specific one (1.1.212,
P150); a true tie, two routines that fit at the same price, stays an
ambiguous call. A list of elements of more than one kind, `[n, 'x']`,
is a list: an `array of const` takes it, a set does not (1.1.16, P141;
only the exact types, the integers and the reals matched, so `F(c)`
with a Char for `F(const S: string)` found no overload). `forward` declares a routine before its
body; the later header must repeat the same signature.

A routine is also a value. The type is written the way the header is:

```pascal
type
  TLess = function(A, B: Int64): Boolean;
  TAct = procedure(N: Integer);

var
  f: TLess;
begin
  f := @Up;              { @ takes the routine }
  if f(3, 7) then ...    { the call goes through the value }
  f := nil;              { and nil is a value of it }
```

It is sixteen bytes (1.0.133): the address of the code and an
environment, nil for a routine taken with `@`; a closure keeps its
captured variables there. The signature belongs to the type, so the call
knows what to pass and what comes back. `Assigned(f)` is `f <> nil`, as
for a pointer, an object or a slice. `@` of a nested routine is a
closure (1.0.134): the value carries the link to its parent's
variables. Such a
value can be a parameter, a field of a record, an element of an array,
and what a function gives back, and a call can be written on any of
them, including on what another call returned. A call through one
passes every argument as a direct call does, past the sixth on amd64
and the eighth on arm64 on the stack (1.1.251, P421: such a call was
refused), as Go calls a closure with the ABI of any function.
`passort` takes one as
the order to sort by, which is what Go's `sort.Slice` does.

`procedure(x: Integer) of object` and `function(x: Integer): T of
object` are method values: sixteen bytes, the code and `Self`. The type
keeps its signature, as a routine value's does (1.0.135; it was untyped
and a function of object was refused): a call through one counts its
arguments, converts them as a routine's call does and gives back the
function's answer, in an expression too, and a call can be written on a
field or an element that holds one, `b.OnJoin('x', 1)`. `obj.M` of a
method that takes parameters is its method value, and `@obj.F` that of
a function with none, which `obj.F` alone calls. Any method value still
goes into any other. A call written without `(` through a routine
value, a method value or `obj.M` whose type takes parameters is an
error (1.0.135; it ran on whatever the registers held). A call through one passes a string, a record or a
slice as every other call does (on amd64 it passed a string's first
word alone until 1.0.133).

## array of const

A parameter of type `array of const` takes a list in brackets of values
of any simple kind, as `Format` does (1.1.5):

[`examples/varargs.paslang`](https://github.com/garacil/paslang/blob/main/examples/varargs.paslang):

```pascal
{ array of const: a routine that takes a list of values of any simple
  kind, each with its kind, and prints them as a log line. }
program varargs;

procedure Log(const Level: string; const Args: array of const);
var
  i: Int64;
begin
  Write('[', Level, ']');
  for i := 0 to High(Args) do
    case Args[i].VType of
      vtInteger: Write(' ', Args[i].VInteger);
      vtBoolean: Write(' ', Args[i].VBoolean);
      vtChar: Write(' ', Args[i].VChar);
      vtExtended: Write(' ', Args[i].VExtended:0:2);
      vtAnsiString: Write(' ', Args[i].VAnsiString);
      vtObject: Write(' <', Args[i].VObject.ClassName, '>');
      vtClass: Write(' class ', Args[i].VClass.ClassName);
      vtPointer: Write(' pointer');
    else
      Write(' kind ', Args[i].VType);
    end;
  WriteLn;
end;

procedure Warn(const Args: array of const);
begin
  Log('warn', Args);                  { passed on as it came }
end;

type
  TJob = class
  end;

var
  job: TJob;
  n: Int64;

begin
  job := TJob.Create;
  n := 42;
  Log('info', ['started', n, 'jobs,', 0.75, 'load']);
  Log('info', [job, TJob, 'x', True, nil]);
  Warn(['disk at', 91, '%']);
  Log('empty', []);
end.
```

prints

```
[info] started 42 jobs, 0.75 load
[info] <TJob> class TJob x 1 pointer
[warn] disk at 91 %
[empty]
```

The routine sees an array of `TVarRec`, indexed from 0: `VType` says the
kind of each value and the field of that kind holds it.

| Kind | Values | Field |
|---|---|---|
| `vtInteger` | every integer, of any width, an enumeration | `VInteger: Int64` |
| `vtBoolean` | a Boolean | `VBoolean` |
| `vtChar` | a `Char`, a one-character literal | `VChar` |
| `vtExtended` | a `Double`, a `Single` (widened) | `VExtended: Double` |
| `vtQuad` | a `Quad` | `VQuad` |
| `vtJson` | a `json` (1.1.130) | `VJson: json` |
| `vtCurrency` | a `Currency` | `VCurrency: Currency` |
| `vtAnsiString` | a string | `VAnsiString: string` |
| `vtPChar` | a `PChar` | `VPChar` |
| `vtPointer` | a pointer, `nil`, a routine value (its code) | `VPointer` |
| `vtObject` | an object | `VObject: TObject` |
| `vtClass` | a class, a class reference | `VClass: TClass` |
| `vtInterface` | an interface (its object) | `VInterface: Pointer` |

`TVarRec`, the kinds and their Free Pascal numbers are words of the
language; the kinds paslang does not make (`vtInt64`, `vtWideString`,
…) are there with their numbers for code that names them. The value is
in the record itself, a string's two words and a `Quad` too, where Free
Pascal keeps a pointer to a copy.

The list is built in the caller's frame, not on the heap, and lives for
the call: the routine reads it, indexes it, measures it (`Length`,
`High`), walks it (`for x in`) and passes it on to another `array of
const`, and nothing else. Keeping it (`x := Args`), taking its address,
a closure that holds it, `pas` with one, and a `var` one are compile
errors. A slice of `TVarRec` of the program's goes where an `array of
const` goes too. `array of const` is only a parameter's type.

## Closures

An anonymous routine is a value, in Delphi's syntax (1.0.134):
`function(x: Integer): Integer begin ... end` or `procedure ... begin
... end`, with a `var` section before its `begin` when it needs one. It
keeps the variables of the routines around it by reference: the routine
and its closures share them, and a closure outlives the routine that
made it.

```pascal
type
  TGen = function: Integer;

function Counter(Start: Integer): TGen;
var
  n: Integer;
begin
  n := Start;
  Result := function: Integer
  begin
    n := n + 1;
    Result := n;
  end;
end;

g := Counter(10);
WriteLn(g(), ' ', g());          { 11 12: n lives on after Counter }
```

- A nested routine is a value too, `@Bump`, and `pas Work(a)` runs one
  as a routine of its own; both keep their parent's variables as a
  closure does. `pas procedure begin ... end` runs a closure ([§10](Concurrency)).
- A counter a closure made in the loop uses is that pass's own, as in
  Go 1.22: `for i := 0 to 3 do fs[i] := function: Integer begin Result
  := i end` gives 0, 1, 2, 3, not four times 3. A change the body makes
  to it still steers the loop. It holds for `for x in` too.
- A routine nested two deep reaches its grandparent's variables (it said
  unknown identifier before 1.0.134).
- A `var` parameter cannot be kept (a closure may outlive the variable
  it points at): copy it to a local. `Result` is not shared with the
  routines inside a routine that has a closure, and a counter a closure
  keeps cannot count another loop inside it.

What it costs: a routine with a closure anywhere inside keeps the
variables its nested routines use in a heap block of its own, made once
per call (one allocation); it reaches them through their field, as a
`var` parameter, and gives the block to its nested routines as their
link. A closure's value is its code and that block. A routine with no
closure inside is compiled as before. A closure made in a loop whose
counter it keeps allocates a small cell each pass.

[`examples/closures.paslang`](https://github.com/garacil/paslang/blob/main/examples/closures.paslang) puts them to work: a closure returned, one
passed, two that share a variable, and one run with `pas`:

```pascal
{ Closures: an anonymous routine keeps the variables around it by
  reference, for as long as the value lives. One returned from a
  function, one passed to a routine, two that share a variable, and
  one started with pas. }
program closures;

type
  TFn = function(X: Integer): Integer;
  TAct = procedure(X: Integer);

function Adder(N: Integer): TFn;          { N, a value parameter, is kept }
begin
  Result := function(X: Integer): Integer begin Result := X + N end;
end;

function Compose(F, G: TFn): TFn;         { kept: two routine values }
begin
  Result := function(X: Integer): Integer begin Result := G(F(X)) end;
end;

procedure Each(const A: array of Integer; Act: TAct);
var
  i: Integer;
begin
  for i := 0 to High(A) do
    Act(A[i]);                            { the call goes through the value }
end;

procedure Tally(out Add: TAct; out Total: TFn);
var
  sum: Integer;                           { one variable, two closures }
begin
  sum := 0;
  Add := procedure(X: Integer) begin sum := sum + X end;
  Total := function(X: Integer): Integer begin Result := sum end;
end;

var
  add5, both, total: TFn;
  add: TAct;
  n: Integer;
  wg: waitgroup;

begin
  add5 := Adder(5);
  both := Compose(add5, function(X: Integer): Integer begin Result := X * 2 end);
  WriteLn(add5(1), ' ', both(1));         { 6 12 }
  n := 0;
  Each([1, 2, 3], procedure(X: Integer) begin n := n + X end);
  WriteLn(n);                             { 6 }
  Tally(add, total);                      { Tally returned; sum lives on }
  add(10);
  add(5);
  WriteLn(total(0));                      { 15 }
  wg.Add(1);
  pas procedure begin n := n * 10; wg.Done end;   { a closure as a routine }
  wg.Wait;
  WriteLn(n);                             { 60 }
end.
```

prints

```
6 12
6
15
60
```

What a closure keeps is the variable, not its value at the time:
`Tally`'s `sum` is written through `add` and read through `total` after
`Tally` has returned, and `Adder`'s `N`, a value parameter, is kept the
same way, and so is a `const` one, a string, a record or an array that
arrives as an address, whose value the block takes (1.1.262: until then
a closure over a const string read it empty) (a `var` or `out` parameter cannot be: `X is a var parameter
of Make, which has a closure inside: a closure may outlive the variable
it points at; copy it to a local`). The variables live as long as a
value that keeps them does: their block is on the heap, and the
collector takes it back when the last closure over it is gone ([§19](Runtime-Model)).
One call, one block: the two closures one call of `Tally` makes share
`sum`, and two calls of `Adder` keep two `N`s. An anonymous routine
written where no routine encloses it, as `Each`'s argument is, keeps
nothing of its own: it names the globals as every routine does. A
routine value made of an anonymous routine goes wherever `@Name` goes:
`Compose` keeps two in its closure and calls through them, `Each` takes
one as a parameter, and `Tally` gives two back through `out`
parameters.

---

_[The manual](Manual) · Chapter 5 of 22 · ← [4. Control flow](Control-Flow) · [6. Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices) →_
