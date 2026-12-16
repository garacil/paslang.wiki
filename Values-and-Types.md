# 3. Values and types

_[The manual](Manual) · Chapter 3 of 22 · ← [2. Programs and units](Programs-and-Units) · [4. Control flow](Control-Flow) →_

A `const` section names a value of any of these kinds: `N = 3`,
`Ratio = -1.5`, `Name = 'paslang'`, `Nl = #10` (a `Char`), `Yes = True`,
and `Alias = Name` for another constant. A unit exports the constants of
its interface and keeps those of its implementation. A constant is any
expression of constants: `Size = N * 4 + 1`, `Mask = not 0 shr 1`,
`Greeting = Name + '!'`, `Half = 1 / 2`, `Last = Chr(Ord('A') + 25)`,
`Words = SizeOf(Integer) * 8`, with `Ord`, `Chr`, `Succ`, `Pred`, `Abs`,
`Sqr`, `Odd`, the `Length` of a string, and `Int`, `Trunc`, `Round` and
`Frac` of a real, which give what the program would (`Round` a tie to
even; `UnixDateDelta = Trunc(UnixEpoch)`, 1.1.33, P163). The compiler
works it out; an integer that leaves the 64-bit range (a `Trunc` or a
`Round` too), a division by zero and a `Chr` beyond 255 are compile
errors. An array bound, a subrange, a `case`
label and a default value take the same expressions:
`array[0..N - 1] of Integer`.

An array's index is a range or an ordinal type, as in Free Pascal:
`array[Boolean] of TDayTable`, `array[TColor] of string`,
`array[Char] of Byte`, `array['a'..'z'] of Integer`; `Low` and `High`
of such an array are of that type, so `for c := Low(a) to High(a)` runs
over the colours. Several indexes declare an array of arrays, the first
the outermost, and `m[i, j]` is `m[i][j]`: `const Grid: array[1..2,
1..2] of Integer = ((1, 2), (3, 4))` has `Grid[2, 1] = 3` (1.1.31, P161;
a type name as an index said unknown identifier, a comma a syntax
error). An array fits in 2^31 - 1 bytes: `array[Integer] of Byte` and
a range that runs backwards are compile errors (a backward range made a
dynamic array in silence).

A typed constant, `Limit: Integer = 10`, is a variable that starts with
its value, as in every Pascal: the program may change it. An array
takes `(a, b, c)`, an `array of Char` a string of its length, a record
`(X: 1; Y: 2)` (a field left out is zero), a set `[1, 3..5]`, and a
pointer, class or routine `nil`. One declared in a routine is a static
variable: it keeps its value from call to call.

A variable may be declared with its value too, `var Count: Integer =
40;`, with the values a typed constant takes: a global starts with it,
and a routine's variable takes it again every time the routine is
called, as in Free Pascal. `var Current: TSettings absolute Settings;`
is another name for the variable `Settings`, of the same type: a
global, a routine's variable or a parameter; a unit exports it as that
variable. To see a variable as another type, a view does it:
`PByte(@x)^` (1.1.19, P144; both were syntax errors). `var Window: Word
absolute Settings.Window;` is another name for that field of a global
record, and of a record inside it, `Settings.Inner.Hi`, as SysUtils'
`TwoDigitYearCenturyWindow` is `DefaultFormatSettings`' field of that
name (1.1.32, P162).

[`examples/values.paslang`](https://github.com/garacil/paslang/blob/main/examples/values.paslang):

```pascal
{ The basic values: 64-bit integers, UTF-8 strings, characters,
  booleans and binary64 reals, with the operators that belong to each. }
program values;

var
  i, j: Integer;          { 64-bit, signed; LongInt and Int64 are the same }
  s: string;              { UTF-8 bytes, any length }
  c: Char;                { one byte }
  b: Boolean;
  r: Real;                { IEEE binary64, as Double; Single is binary32 }

begin
  i := 9223372036854775807;         { the largest Integer }
  WriteLn(i);
  j := 7;
  WriteLn(j div 2, ' ', j mod 2);   { integer quotient and remainder: 3 1 }
  WriteLn(j / 2);                   { / is always real division: 3.5 }
  WriteLn(j shl 3, ' ', j shr 1, ' ', j and 3, ' ', j or 8, ' ', j xor 1);
  s := 'año';                       { three characters, four bytes }
  WriteLn(Length(s));               { 4: Length counts bytes }
  c := s[1];                        { s[i] is a byte, 1-based }
  WriteLn(c);                       { a Char prints as the character: a }
  WriteLn(Ord(c));                  { 97, the code of a }
  s := s + ' nuevo';                { + concatenates }
  WriteLn(s);
  WriteLn(Copy(s, 6, 5));           { Copy(s, from, count), 1-based: nuevo }
  b := (j > 3) and (s <> '');       { and, or, not on booleans short-circuit }
  WriteLn(b);                       { booleans print as 1 or 0 }
  r := 1.5 + j;                     { an integer promotes to real }
  WriteLn(r);                       { 8.5 }
  WriteLn(Round(2.5), ' ', Trunc(-2.7), ' ', Sqrt(16));   { 2 -2 4.0 }
end.
```

prints

```
9223372036854775807
3 1
3.5
56 3 3 15 6
4
a
97
año nuevo
nuevo
1
8.5
2 -2 4.0
```

The sizes are fixed and the same on both targets:

| Type | Size | Notes |
|------|------|-------|
| `Integer`, `LongInt`, `Int64`, `SizeInt`, `NativeInt`, `PtrInt`, `Cardinal`, `QWord`, `UInt64`, `Rune` | 8 | one signed 64-bit integer under every name |
| `Byte` `UInt8` · `Int8` `ShortInt` · `Word` `UInt16` · `Int16` `SmallInt` · `UInt32` `LongWord` `DWord` · `Int32` | 1, 1, 2, 2, 4, 4 | six types (the names between dots are one), whose values keep their width: `Byte` 0..255, `Int8` −128..127, `Word` 0..65535, `Int16` −32768..32767, `UInt32` 0..4294967295, `Int32` −2147483648..2147483647; 1, 2 or 4 bytes in memory (a local or a global keeps a word's slot); `High(T)` and `Low(T)` are constants of the type; the names are reserved words ([§21](Reserved-Words)) |
| `Boolean` | 8 | `False` is 0, `True` is 1; only a Boolean goes into one, `Boolean(x)` turns a number or a pointer into one ([§3](Values-and-Types)) |
| an enumeration, a subrange | 8 | an integer; a subrange's values are its host's: `1..10` integers, `'0'..'9'` characters, `Mon..Fri` the enumeration's members |
| `Char`, `AnsiChar` | 1 | a byte, its own type: `Ord(c)` is its code |
| `string` | 16 | pointer and byte length; no 255 cap, no trailing zero; the characters are copied on the first write after they are shared |
| `Real`, `Double` | 8 | one IEEE binary64 |
| `Single` | 4 | IEEE binary32, worked out in 32 bits; with a Double it widens, and a Double becomes a Single only through `Single(x)` |
| `Quad` | 16 | IEEE binary128 in software, the same bits on both machines; everything widens to it, and it becomes a Double only through `Double(x)` ([§15](Reals-and-the-Calculation-Set)) |
| `Currency` | 8 | signed integer ten-thousandths, −922337203685477.5808..922337203685477.5807; checked arithmetic and once-rounded decimal input; binary-float conversions are explicit ([§18](SysUtils)) |
| `^T`, a class, a map, a chan | 8 | one machine word; `nil` is zero; two pointer types to one type are one type, whichever unit declares them, `PChar` too (1.1.34, P164) |
| `array of T` | 24 | a slice: pointer, length, capacity |
| `array[a..b] of T`, `array[I] of T` | (b-a+1) × SizeOf(T) | fixed, no header; the index a range or an ordinal type `I` (`Boolean`, `Char`, `Byte`, an enumeration, a subrange), and `array[1..3, 1..4] of T` is `array[1..3] of array[1..4] of T` |
| `set of T` | 8 or 32 | a bitset: one word for elements 0..63, 32 bytes up to 255 |
| `procedure of object`, `function ... of object` | 16 | code pointer and Self |
| a routine value, `procedure(...)`, `function(...): T` | 16 | code pointer and environment ([§5](Routines)) |
| an interface value | 16 | object and method table |

The type that is asked for decides the width of integer work: the
variable assigned, a value parameter, `Result`, a `for` counter, a
conversion `T(e)`. With `b: Byte = 255`, `i := b + 1` and `Integer(b + 1)`
are 256 while `b := b + 1` is 0. With no such context an integer
expression works in its widest operand's type (a constant with no type
adapts to the other operand), so `WriteLn(b + 1)` prints 0 and
`WriteLn(b + 1 + i)` works in `Integer`. A signed and an unsigned type
join in the signed type that holds both: `Byte` and `Int8` in `Int16`,
`Word` and `Int16` in `Int32`, `UInt32` and `Int32` in `Integer`.
Widening is implicit; narrowing needs a conversion, which keeps the low
bits (`Byte(300)` of a variable is 44), so `b := i` and `b := b + i` do
not compile, and an `Int8` into a `Word` needs `Word(x)`, since -1
is no `Word`. A constant that does not fit is a compile error:
`b := 300`, `Byte(300)`, `Byte(-1)`, a case label, a typed constant, a
default value, an argument, `WriteLn(b + 300)`. `shr` keeps the sign in
`Int8`, `Int16` and `Int32`; `div` and `mod` wrap like the rest; `Inc`
and `Dec` wrap; a `for` with a narrow counter stops on its limit, so
`for b := 0 to 255` ends. A `var` parameter takes its own type.
`Inc` and `Dec` of a variable in memory, a field or an element, by a
constant, a variable or a field of an object a register holds, are on
amd64 one `add` or `sub` at the place's width with the place as its
operand (`addq $1, v_g(%rip)`, `addb $100, 18(%rdi)`), whose stored
bits are those the wrap leaves, and on arm64 its load, add and store
(1.1.288, P402).

Arithmetic whose result is `UInt32` uses 32-bit add, subtract, multiply,
bitwise and negation instructions on amd64 and arm64. Their register
results are zero-extended directly. Constant products use the selected
processor's costs at that width. A wider result context still computes
at its wider width, and a pointer read keeps its declared memory width
even when an explicit conversion keeps only its low 32 bits. Shift counts
keep the language's modulo-64 rule; rotations use the operand width.

[`examples/narrow.paslang`](https://github.com/garacil/paslang/blob/main/examples/narrow.paslang):

```pascal
{ Integers of every width: the type that is asked for decides the width
  of the work, a narrow value wraps at its width, widening is free and
  narrowing is written. }
program narrow;

type
  TPacked = record
    B: Byte;
    W: Word;
    I: Int32;
  end;

var
  b: Byte;
  s8: Int8;
  w: Word;
  i: Integer;

begin
  b := 255;
  i := b + 1;                       { the target is an Integer: 256 }
  WriteLn(i, ' ', Integer(b + 1));  { 256 256 }
  b := b + 1;                       { the target is a Byte: it wraps to 0 }
  WriteLn(b);                       { 0 }
  b := 200;
  WriteLn(b + 100);                 { no target: Byte work, 44 }
  s8 := -128;
  WriteLn(s8 - 1, ' ', s8 shr 1);   { Int8 wraps to 127; shr keeps the sign: -64 }
  w := Word(s8);                    { an Int8 into a Word needs Word(x) }
  WriteLn(w);                       { 65408 }
  WriteLn(b + s8);                  { a Byte and an Int8 join in Int16: 72 }
  i := 300;
  b := Byte(i);                     { narrowing keeps the low bits: 44 }
  WriteLn(b, ' ', High(Byte), ' ', Low(Int8), ' ', High(Word));
  WriteLn(SizeOf(Byte), ' ', SizeOf(Word), ' ', SizeOf(Int32), ' ', SizeOf(TPacked));
  i := 0;
  for b := 250 to 255 do            { a narrow counter stops on its limit }
    i := i + b;
  WriteLn(i, ' ', b);               { 1515 255 }
end.
```

prints

```
256 256
0
44
127 -64
65408
72
44 255 -128 65535
1 2 4 8
1515 255
```

A string is a value, as an integer is: `t := s` then `s[1] := 'j'`
leaves `t` as it was. Assigning a string, passing it or storing it in a
record, an array or a map shares its characters, and the first write
through any holder copies them (copy on write); writing into a literal
writes into a copy. A pointer taken with `@s[i]` points into characters
of `s` alone.

`WriteLn` and `Write` print integers, reals, strings, booleans (as 1
or 0) and characters. A `Char` prints as the character, its byte;
`Ord(c)` prints the code. A `Rune` is an integer and prints as one.

`/` always divides as reals, even `10 / 4`. `div` and `mod` stay integer.
`+ - *` are real when either side is real, and a comparison promotes an
integer side. An integer where a real is expected becomes that real: in
an assignment, an argument for a real parameter, `Result`, `Exit(n)` and
`Send` on a channel of reals. A `var` parameter takes a variable of its
own type. `Round` is round-to-nearest, ties to even. `WriteLn` of a
real prints up to six decimals, always at least one: `4.0`, `2.5`. It is
the exact value rounded once at the sixth decimal, a tie to the even
digit, at any size: `1e20` is `100000000000000000000.0`, `2/3` is
`0.666667`, `1/0` is `+Inf`, `-1/0` is `-Inf`, `0/0` is `NaN`. A real
literal is the nearest double to what it says, subnormals too.
A real where an integer, a `Boolean` or an enumeration goes is a compile
error that says to write `Trunc` or `Round`, and `Ord` of a real is one
too, as is a conversion like `Int64(d)` or `Byte(d)`; `d as UInt64` sees
its bits ([§3](Values-and-Types), views). `Trunc`, `Round`, `Floor` and `Ceil` of a NaN, an infinity or a
real out of `Integer`'s range stop the program with
`real out of integer range at line N`, the same on both machines
(-2^63 itself converts). `Single` and `Quad` are in [§15](Reals-and-the-Calculation-Set).

An enumeration and a subrange are integers. A subrange is of a host
type, the type of its bounds, and its values are the host's: `TDigit =
'0'..'9'` is a subrange of `Char`, so a `TDigit` prints as a character,
joins a string, compares with a `Char` and takes a `'7'`; `TWork =
Mon..Fri` is a subrange of the enumeration, whose members it takes and
into which it goes, and `set of TWork` is a set of that enumeration's
kind (`[Red]` of another is refused). A constant out of the subrange is
a compile error (`constant #120 does not fit TDigit`).
`Ord(x)` reads any ordinal;
`Succ(x)` and `Pred(x)` are the next and the previous value, of the same
type. `Chr(n)` is the `Char` whose code is `n`: a constant past 255 is a
compile error, and a value that varies keeps its low byte (`Chr(i)` of
an `i` of 300 is `Chr(44)`). `not` of a Boolean negates it and `not` of
an integer flips its bits: `not 5` is -6.
`Integer(p)` reads a pointer, class, map, chan or ordinal as a number;
`Pointer(n)` is the way back. `@x` is the address of `x`, and `%x` is
the same, a second spelling. Pointers, views over memory and how they
are checked are in [§6](Records-Pointers-Arrays-and-Slices).
`Default(T)` is the zero value of any type `T`; `Default(Integer)`,
`Default(string)` and `Default(Boolean)` too since 1.0.136 (the compile
stopped on them with `Default type`). A record's, a static array's or a
set's `Default(T)` is a value wherever one stands, an argument by value or
`const` among them (1.1.272: until then the routine read it through nil).
`SizeOf(T)` and `SizeOf(expr)` give sizes.

A set, `set of T`, is a bitset for a `T` whose values lie in 0..255:
`Char`, `Byte`, a `Boolean`, an enumeration or a subrange. Up to
element 63 it is one word; past it, 32 bytes (`set of Char`, `set of
Byte`). `[1, 3..5]` is a set and `[]` the empty one; `+` is the union,
`*` the intersection, `-` the difference, `=` and `<>` compare, `<=`
and `>=` test a subset and a superset, `x in s` tests (a value of
0..255 against a set of constants is one test of the bit in the set's
word, nothing pushed, 1.1.281), `Include(s, x)` and `Exclude(s, x)`
change the variable, and `for x in s do` walks the members from the
lowest:

```pascal
type
  TChars = set of Char;
const
  Blanks: TChars = [' ', #9];
var
  ident: TChars;
  c: Char;
begin
  ident := ['a'..'z', 'A'..'Z', '0'..'9', '_'];
  Include(ident, '$');
  if not ('-' in ident) and (Blanks * ident = []) then
    for c in ident - ['a'..'z', 'A'..'Z'] do
      Write(c);                     { $0123456789_ }
  WriteLn;
end.
```

A list takes its type from its elements and from where it goes; sets
of one kind and other ranges meet in the set that holds both, and a
set goes into another of its kind keeping what that one can hold, as
Free Pascal does. An element out of the set's range is in no set (`x
in s` is false); a list's element known only at run time outside the
set's range stops the program. A list of strings or reals is a list,
not a set: it goes where a slice or an open array goes, and `for s in
['ab', 'cd'] do` walks it in its order. A set goes only where a set
goes: `i := [1, 2]` is a compile error (1.0.136; it stored the
bitmask), and `Write` does not print one. On a processor with AVX2 an
operation on two sets of 32 bytes is one instruction (TYPES.md, Sets).

Every local variable starts as zero: an `Integer` is 0, a `string` is
empty, a slice and a map are `nil`, a record has zero fields. A local,
or a `Result`, that every path of the routine writes before reading it
is not cleared at all, since nothing could tell (1.1.138).

## Operators, bits and compound assignment

The operators bind in six levels, the tightest first:

| Level | Operators |
|---|---|
| 1 | unary `+`, `-`, `not`, `@` (also written `%`) |
| 2 | `*` `/` `div` `mod` `shl` `shr` `sar` `rol` `ror` |
| 3 | `+` `-` |
| 4 | `=` `<>` `<` `<=` `>` `>=` `in` `is` `as` |
| 5 | `and` `nand` `andnot` |
| 6 | `or` `xor` `nor` `xnor` |

A comparison binds before `and` and `or`, as in C and Go (in other
Pascals it binds after them): `(j > 3) and (s <> '')` needs no
parentheses, and `x and 4 = 4` reads `x and (4 = 4)`. That mixes a
Boolean with an integer, so it is a compile error that says to write
`(x and 4) = 4`.

The operands of an expression are worked out left to right, and so are
the arguments of a call and the calls among them: in `v + Bump(v)`,
where `Bump` changes its `var` parameter, `v` is read before the call,
and `F(1) + G(2) * H(3)` calls `F`, `G` and `H` in that order. An operand
no call can change, a constant or a variable of the routine whose
address nobody takes, that no nested routine or closure names and that
is no `var` parameter, may be read after a call to its right, which
gives the same value (P326); so may `Result`, when no nested routine
names it and its address is not taken, and a global of the program
that no routine names and whose address nobody takes, read in the main
block (1.1.223); every `-inline` gives
the same answer.

`and`, `or`, `xor` and `not` work on two Booleans (a Boolean `and` and
`or` short-circuit) or on the bits of two integers. A test of one value
against both ends of a constant range, `(c >= '0') and (c <= '9')` or
`(b < 48) or (b > 57)`, constants on either side and `<` or `<=` alike,
is worked out as one subtraction and one compare without sign
(1.1.146), as Go's compiler does; the value is read once, which is all
the two tests would read, since neither side may call. A comparison of
integers as a condition, of an `if`, a `while` or an `until`, is one
compare and one branch however deep its sides, never a Boolean made and
tested (1.1.277, P390), and the left side of an operation deeper than
the registers left to work it out waits in a register while the right
one is worked out, not on the stack (1.1.278, P391). The logic family
adds four words, on Booleans and integers alike:

| Operator | Is | `12 op 10` |
|---|---|---|
| `a nand b` | `not (a and b)` | -9 |
| `a nor b` | `not (a or b)` | -15 |
| `a xnor b` | `not (a xor b)` | -7 |
| `a andnot b` | `a and not b`: the bits of `a` that `b` clears | 4 |

`sar`, `rol` and `ror` complete the shifts:

- `a shl n` moves the bits left; zeros come in.
- `a shr n` moves them right: zeros come in, except in `Int8`, `Int16`
  and `Int32`, where copies of the sign do.
- `a sar n` moves them right with copies of the top bit of `a`'s width
  coming in, whatever its sign: for `b: Byte = $C8`, `b sar 1` is `$E4`
  (228).
- `a rol n` and `a ror n` rotate within the width: for `b = $C8`,
  `b rol 1` is `$91` (145) and `b ror 1` is `$64` (100).

The count is taken as the machines take it, the same on both: `shl`,
`shr` and `sar` count modulo 64, so `b sar 9` of a `Byte` is all sign
(255) and `i sar 64` is `i`; `rol` and `ror` count modulo the width, so
`b rol 9` is `b rol 1` and `i rol -1` is `i ror 1`. The width is the
indicated type's, as for `+` ([§3](Values-and-Types)): `i := b rol 1` rotates in `Integer`
(400), `Byte(b rol 1)` rotates the byte (145).

These seven words are reserved (1.0.131): no variable, field or routine
takes their names ([§21](Reserved-Words)).
Each instruction is one machine instruction on a register (`rolb`,
`rorw`, `sarq`; `ror`, `asr` on arm64); a byte or a halfword rotation
on arm64 is two shifts and an `orr`.

An assignment needs a writable destination. If `F` returns an integer,
`F(1) := 2` and `(F(1)) += 2` both try to change a temporary value.
The compiler reports `cannot assign to the result of a call` at the
line and column where the destination starts. To keep the result and
change it, write `x := F(1)` and then update `x`.

A pointer returned by a function can still point to a variable.
`Ptr()^ := 2` writes to that variable. Likewise, `Values()[0] += 1`
updates the first element when `Values` returns a dynamic array.
A record or fixed array returned by value is a copy. Store it in a
variable before changing its fields or elements.

Every binary operator has a compound assignment, `x op= e`, which is
`x := x op e` with the same rules: `i += 5`, `s += 'lang'`, `d /= 4`,
`q *= 3`, `m xor= k`, `x rol= 3`, `mask andnot= bit`, `i div= 2`. So
`b += i` for a `Byte` `b` and an `Integer` `i` is refused as
`b := b + i` is. The destination is bound once, before evaluating the
right-hand side: `a[F] += 1` calls `F` once, and `a[i] += ChangeIndex`
still writes the original element if that call changes `i`. Logical map
entries retain their original map and key across growth or rebinding.
The whole is a statement, never an expression.

The rotations are the tool for anything circular: a byte swap (`w rol
8` on a `Word`, `u rol 16` swaps the halves of a `UInt32`), a pattern
that walks round a register, and the mixing step of every hash of the
last twenty years (MurmurHash3, xxHash, SipHash and SHA-2 are built on
`rol`, `ror` and `xor`). `sar` is the division by a power of two that
rounds down, where `div` rounds towards zero: `-41 sar 3` is -6 and
`-41 div 8` is -5.

[`examples/rotations.paslang`](https://github.com/garacil/paslang/blob/main/examples/rotations.paslang):

```pascal
{ Rotations in a register: rol, ror and sar on each width, the count
  rules, the width by context, a byte swap, a pattern that walks round,
  and a hash mixed by rotation: MurmurHash3 written by hand equals the
  word Murmur3. }
program rotations;

var
  b: Byte;
  w: Word;
  u, h: UInt32;
  i, k: Integer;
  t: string;

function Bits8(x: Byte): string;   { the byte as eight characters, bit 7 first }
var
  j: Integer;
begin
  Result := '';
  for j := 7 downto 0 do
    if IsBitSet(x, j) then
      Result += '#'
    else
      Result += '.';
end;

begin
  b := $C8;                                                     { 1100 1000 }
  WriteLn(b rol 1, ' ', b ror 1, ' ', b sar 1, ' ', b shr 1);   { 145 100 228 100 }
  WriteLn(b rol 9, ' ', b rol -1, ' ', RotateLeft(b), ' ', RotateRight(b, 12));   { 145 100 145 140 }
  i := b rol 1;                                                 { turned as an Integer }
  WriteLn(i, ' ', Byte(b rol 1), ' ', Integer(b) rol 1);        { 400 145 400 }
  w := $1234;
  WriteLn(w rol 8, ' ', ByteSwap(w), ' ', w rol 8 = ByteSwap(w));   { 13330 13330 1 }
  u := $80000001;
  WriteLn(u rol 1, ' ', u ror 1, ' ', u sar 1, ' ', u shr 1);   { 3 3221225472 3221225472 1073741824 }
  WriteLn(-41 sar 3, ' ', -41 div 8, ' ', -41 shr 61);          { -6 -5 7: sar rounds down, div towards 0 }
  b := 3;                                                       { two lit bits walk round the byte }
  for k := 1 to 8 do
  begin
    WriteLn(Bits8(b));
    b rol= 1;
  end;
  { MurmurHash3 (x86, 32 bits) of a text of whole 4-byte blocks, by hand }
  t := 'The quick brown fox jumps over the lazy dog!';
  h := 0;
  i := 1;
  while i + 3 <= Length(t) do
  begin
    u := UInt32(Ord(t[i])) or (UInt32(Ord(t[i + 1])) shl 8) or
      (UInt32(Ord(t[i + 2])) shl 16) or (UInt32(Ord(t[i + 3])) shl 24);
    u *= $cc9e2d51;
    u rol= 15;
    u *= $1b873593;
    h := h xor u;
    h rol= 13;
    h := h * 5 + $e6546b64;
    i += 4;
  end;
  h := h xor UInt32(Length(t));
  h := h xor (h shr 16);
  h *= $85ebca6b;
  h := h xor (h shr 13);
  h *= $c2b2ae35;
  h := h xor (h shr 16);
  WriteLn(h, ' ', Murmur3(t));                                  { 2991849531 2991849531 }
end.
```

prints

```
145 100 228 100
145 100 145 140
400 145 400
13330 13330 1
3 3221225472 3221225472 1073741824
-6 -5 7
......##
.....##.
....##..
...##...
..##....
.##.....
##......
#......#
2991849531 2991849531
```

Every line of that program gives the same on arm64: a rotation is the
same instruction, or on a byte two shifts and an `orr`, and the count
rules are the language's, not the machine's. The Murmur loop is the
reference algorithm line for line, `k rol= 15` and `h rol= 13` being
its two rotations; `Murmur3` ([§14](Strings-and-Hashing)) is the same code in the core unit,
so the two numbers agree.

A `Boolean` in integer arithmetic is its `Ord`, as a `Char` is its
code: `t + 1` is 2 for a true `t`, `-t` is -1. Only a Boolean goes
into a Boolean: `t := i` and `t := t + t` are compile errors.
`Boolean(x)` turns an integer, a `Char`, an enumeration or a pointer
into one: it is `x <> 0` (`x <> nil`), and `Boolean(5)` is a constant
`True`. `if`, `while` and `until` take an integer as that test
directly: `while n do` runs while `n` is not zero. `Ord(b)`,
`Integer(b)` and `Byte(b)` give 0 or 1 for any Boolean expression.

A `string` takes `+`, which joins it with a string or a `Char`, the
comparisons, and the logic words byte by byte with a string of its
length (logic on whole blocks, below). Any other operator on a string,
any arithmetic operator on an array, an object, a map, a channel or a
routine value, or on a record that does not declare it (below), and
any logic operator on a slice, an object, a map, a channel or a
routine value, is a compile error at its line and column: they compiled before and worked
on the hidden address (`s + 1` dropped the 1, `-s` stopped the program,
`a + a` added two addresses).

A record takes the operators declared for it at the top level of a
program or a unit: `+ - * / div mod` and `= <> < <= > >=`, each a
function of two operands with a body:

```
operator + (A, B: TPoint): TPoint;
begin
  Result.X := A.X + B.X;
  Result.Y := A.Y + B.Y;
end;
```

Then `c := a + b` calls it; the operands may be of two types
(`operator * (A: TPoint; K: Integer): TPoint`), and a comparison
returns a Boolean ([`testdata/opadd`](https://github.com/garacil/paslang/blob/main/testdata/opadd.paslang), `opmore`).

A unit's interface may declare an operator's head alone,
`operator + (A, B: TVec): TVec;`, as Free Pascal's does, and its
implementation gives the body, where an operator may call one whose
body comes later. The unit's `.pi` carries it, and a program or a unit
that uses the unit finds it (1.1.230): a later unit's operator on the
same types hides an earlier one's, and the program's own hides a
unit's, as routines do, while inside each unit its own stays in force
([`testdata/units/opvecuse`](https://github.com/garacil/paslang/blob/main/testdata/units/opvecuse.paslang)). An operator only the implementation
declares stays the unit's. One operator on the same types declared
twice in one program or unit, two heads or two bodies, is a compile
error at the second, where the assembler saw one symbol twice; so is
an interface's operator with no body, or whose body returns another
type. Operators on two types with no name, `array of Integer` and
`array of Byte`, are two routines ([`testdata/opanon`](https://github.com/garacil/paslang/blob/main/testdata/opanon.paslang)), where they were
one symbol.

A record declares its operators as well (1.1.233), as Free Pascal's
extended records do, by symbol or by Delphi's name (table 9.1 of Free
Pascal's reference): `class operator +(a, b: TComplex): TComplex;` or
`class operator Add(const a, b: TComplex): TComplex;` in the record, and
the body after the declarations, `class operator TComplex.+ (...)` or
`class operator TComplex.Add(...)`. `Add`, `Subtract`, `Multiply`,
`Divide`, `IntDivide`, `Modulus`, `Equal`, `NotEqual`, `LessThan`,
`LessThanOrEqual`, `GreaterThan` and `GreaterThanOrEqual` are the binary
operators, found for the record's values as a top-level one is; a
comparison gives a Boolean, and one of the operands is the record.
`Implicit` (or `:=`) makes a value of one type another, the record one
of the two: wherever the value is assigned, passed or returned
(`m := 250`, `Cents(300)`, `i := m`), and in a cast; `Explicit` in a
cast alone (`Double(c)`, `TMoney(125)`). A value passes through one
such operator at most, the one whose parameter takes it nearest. An
operator's operands, a top-level one's too, take what a call's
arguments take: `a * 3` finds `Multiply(a: TComplex; k: Double)`. A
unit's interface record exports them ([`testdata/recops`](https://github.com/garacil/paslang/blob/main/testdata/recops.paslang),
[`testdata/units/recopsuse`](https://github.com/garacil/paslang/blob/main/testdata/units/recopsuse.paslang)). Another type cast to a record or a static
array with no such operator is refused, where `TR(5)` relabelled the
integer as the record; `x as T` sees the bytes.

The rest of Free Pascal's operators are declared too (1.1.234): at the
top level `operator := (n: Integer): TVec;` and `operator explicit`,
the conversions; `-` and `+` of one operand, `not`, `inc` and `dec`
(whose result is its operand's type; `Inc(v)` is then `v := inc(v)`,
with no step); and the binary `and`, `or`, `xor`, `shl`, `shr` and
`in`. A record's class operator takes, besides those symbols, the rest
of Delphi's names: `Negative`, `Positive`, `LogicalNot`, `BitwiseAnd`,
`LogicalAnd`, `BitwiseOr`, `LogicalOr`, `BitwiseXor`, `LeftShift`,
`RightShift`, `In`, `Inc`, `Dec`, `Trunc` and `Round`. A declared
operator comes before the language's meaning of the operator on its
values, the logic of a record's bytes among them ([`testdata/opunary`](https://github.com/garacil/paslang/blob/main/testdata/opunary.paslang),
[`testdata/recops2`](https://github.com/garacil/paslang/blob/main/testdata/recops2.paslang), [`testdata/units/opunuse`](https://github.com/garacil/paslang/blob/main/testdata/units/opunuse.paslang)).

[`examples/bits.paslang`](https://github.com/garacil/paslang/blob/main/examples/bits.paslang):

```pascal
{ The logic family, the shifts and rotations, and compound assignment:
  flags packed in a byte, a hash mixed by rotation, a mask cleared. }
program bits;

const
  FRead = 1;
  FWrite = 2;
  FExec = 4;

var
  flags: Byte;
  h: Integer;
  w: Word;
  i: Integer;
  on: Boolean;

begin
  flags := FRead or FWrite or FExec;
  flags andnot= FWrite;                     { clear one flag }
  WriteLn(flags, ' ', flags and FWrite, ' ', flags nand FRead);   { 5 0 254 }
  on := (flags and FExec) <> 0;             { a test is a comparison }
  WriteLn(on, ' ', Boolean(flags and FRead), ' ', Ord(on) + 1);   { 1 1 2 }
  h := 0;
  for i := 1 to 4 do
  begin
    h := h xor i;
    h rol= 13;                              { mix: a rotation, no loss }
    h *= 31;
  end;
  WriteLn(h);
  w := $8421;
  WriteLn(w rol 4, ' ', w ror 4, ' ', w sar 4, ' ', Integer(w) sar 4);   { 16920 6210 63554 2114 }
  WriteLn(-40 sar 3, ' ', 5 xnor 3, ' ', 12 nor 10);                { -5 -7 -15 }
end.
```

prints

```
5 0 254
1 1 2
8684170628557668569
16920 6210 63554 2114
-5 -7 -15
```

A record type needs no name where a type goes: `var pt: record X, Y:
Int32 end;` declares a variable of a record of its own, and a field,
an array element or a unit's variable can be one too.

## Bit words

The bit words work on any variable. Bit `n` is bit `n mod 8` of byte
`n div 8`, in memory's order, which on both machines is the value's
own: bit 0 of an integer is its lowest, and bit 63 of a `Double` its
sign.

| First argument | Its bits |
|---|---|
| an integer or a `Char` | its width's: 8 for a `Byte`, an `Int8` or a `Char`, then 16, 32 and 64; a signed type's are its two's complement (`PopCount(Int8(-1))` is 8) |
| a `Single`, a `Double`, a `Boolean`, an enumeration, a pointer, a set | its own 32 or 64, in a register: `IsBitSet(d, 63)` is the sign, `SetBit(p, 0, 1)` tags a pointer, `PopCount(st)` counts a set |
| a record, a static array, a `Quad`, an object | its bytes, padding included; an object's instance, its method table too |
| a `string` | its characters, as many as it has now; a write makes them its own first, as `s[i] :=` does |
| a slice (`array of T`) | its elements, as many as it has now |
| `p^` of an untyped `Pointer` | the memory there, with no end the compiler knows (`safe` code refuses it) |

| Word | What it does |
|---|---|
| `IsBitSet(x, n)` | the `Integer` 0 or 1; `if IsBitSet(x, 3) then` works, since `if` takes an integer |
| `SetBit(x, n, v)` | sets bit `n` of the variable `x` when `v` is not 0 (or is `True`), clears it when it is |
| `ToggleBit(x, n)` | flips bit `n` of the variable `x` |
| `GetBits(x, pos, width)` | the `width` bits from `pos` up, an `Integer` from 0; `width` is a constant |
| `SetBits(x, pos, width, v)` | puts the low `width` bits of `v` there in the variable `x` |
| `PopCount(x)` | how many bits are 1 |
| `LeadingZeros(x)`, `TrailingZeros(x)` | the zeros above the highest 1 and below the lowest, the width when `x` is 0 |
| `ReverseBits(x)`, `ByteSwap(x)` | the bits and the bytes in the other order, of `x`'s type |
| `RotateLeft(x, n)`, `RotateRight(x, n)` | `x rol n` and `x ror n` in `x`'s own width, whatever the context; a bigger value, a string or a slice turns whole, `n` is 1 when left out (1.0.130), and a negative `n` turns the other way |

A routine value (16 bytes, [§5](Routines)) is refused by every bit word:
`PopCount(f)` says `PopCount takes an integer`.

`AtomicSetBit(x, n)` and `AtomicClearBit(x, n)` change one bit for
every routine at once, on its byte alone, and give the `Integer` 0 or 1
the bit was, so a test-and-set is one call; they take any variable but
a string, whose characters may be shared.

A constant bit number or field outside the value is a compile error
(`bit 8 out of range [0..7]`, `bits 6..9 out of range [0..7]`); one
that varies is checked with one compare and a jump, against the length
a string or a slice has at that moment, and stops the program with
`bit N out of range [0..M] at line L`. Raw memory is not checked,
unless the unit is compiled with `-checkptr`. `ReverseBits` and
`ByteSwap` take a value of up to 8 bytes (a `Double` comes back a
`Double`), the rotations any value (see Carry, rotations and shifts); `PopCount`, `LeadingZeros` and `TrailingZeros` count a
record, an array, a string or a slice whole, the highest bit being bit
7 of its last byte. `SetBits` takes the
low `width` bits of a value that varies, and a constant must fit the
field. The counts are `Integer`s. The bit words' names are reserved
(1.0.131, [§21](Reserved-Words)).

The code is the machine's own: `SetBit(b, 3, 1)` is `orb $8` on `b`'s
byte, or `orq $8` on the register a loop keeps it in; `IsBitSet` a
shift and an `and`; `TrailingZeros` `tzcnt` and `LeadingZeros`
`lzcnt` when the processor has BMI1 and LZCNT (`-cpu`, [§22](Command-Reference); 1.1.114),
each giving the width for 0 by itself, and else `bsf` over a sentinel
bit and `bsr` with a `cmov` for 0 (`rbit` + `clz` and `clz` on arm64),
or `bsf` and `bsr` alone for a variable an `if x <> 0` proved not zero
(1.1.282);
`ByteSwap`
`bswap` or `rev`; `ReverseBits` `rbit` on arm64 and a `bswap` with three
swaps on amd64, which has no bit reversal; `PopCount` `popcnt` when the
processor the program is compiled for has it (`-cpu`, [§22](Command-Reference)) and twelve
instructions when it does not, `cnt` on arm64. On memory a constant bit is one instruction
on its byte, and a count over a record or a string a loop in the
runtime, eight bytes a step.

[`examples/bitfields.paslang`](https://github.com/garacil/paslang/blob/main/examples/bitfields.paslang):

```pascal
{ Bit words: a packed status register decoded with GetBits and changed
  with SetBits and SetBit, a Unix mode printed as ls shows it, a bitmap
  of slots searched with TrailingZeros and counted with PopCount, and
  the next power of two from LeadingZeros. }
program bitfields;

const
  Status = $002A1C85;      { bits 0..3 channel, 4..11 level, 12 enabled, 16..31 count }

var
  reg: UInt32;
  mode, w: Word;
  used: Byte;
  n, slot: Integer;

function Rwx(M: Word): string;      { the nine permission bits, as ls prints them }
const
  Letters = 'rwx';
var
  k: Integer;
begin
  Result := '';
  for k := 8 downto 0 do
    if IsBitSet(M, k) then
      Result := Result + Letters[3 - k mod 3]
    else
      Result := Result + '-';
end;

begin
  reg := Status;
  WriteLn(GetBits(reg, 0, 4), ' ', GetBits(reg, 4, 8), ' ', IsBitSet(reg, 12), ' ',
    GetBits(reg, 16, 16));                                    { 5 200 1 42 }
  SetBits(reg, 4, 8, 15);                                     { level := 15 }
  SetBit(reg, 12, 0);                                         { enabled := off }
  SetBits(reg, 16, 16, GetBits(reg, 16, 16) + 1);             { count += 1 }
  WriteLn(reg, ' ', GetBits(reg, 4, 8), ' ', GetBits(reg, 16, 16));   { 2818293 15 43 }
  mode := $41E8;                                              { a directory, mode 0750 }
  WriteLn(GetBits(mode, 12, 4), ' ', GetBits(mode, 6, 3), GetBits(mode, 3, 3),
    GetBits(mode, 0, 3), ' ', Rwx(mode));                     { 4 750 rwxr-x--- }
  used := $B7;                                                { slots 3 and 6 are free }
  n := 8 - PopCount(used);
  slot := TrailingZeros(Byte(not used));                      { the lowest free slot }
  WriteLn(n, ' ', slot);                                      { 2 3 }
  SetBit(used, slot, 1);                                      { take it }
  WriteLn(TrailingZeros(Byte(not used)), ' ', PopCount(used));   { 6 7 }
  used := $FF;
  WriteLn(TrailingZeros(Byte(not used)));                     { 8: no slot is free }
  n := 100;
  WriteLn(64 - LeadingZeros(n), ' ', 1 shl (64 - LeadingZeros(n - 1)));   { 7 128: bits, next power of two }
  w := $1234;                                                 { a big-endian field }
  WriteLn(ByteSwap(w), ' ', ReverseBits(Byte(1)));            { 13330 128 }
end.
```

prints

```
5 200 1 42
2818293 15 43
4 750 rwxr-x---
2 3
6 7
8
7 128
13330 128
```

`GetBits` and `SetBits` are the way to a field of a packed word, with
no mask or shift written by hand: the count in bits 16..31 is read,
added to and put back in one line, and the level in 4..11 is replaced
whole. `Rwx` takes the permission bits from 8 down to 0 with a bit
number that varies. A bitmap of taken slots is searched through its
complement: `not used` keeps the `Byte`'s eight bits, so
`TrailingZeros` of it is the lowest free slot, and 8, the width, when
none is; `8 - PopCount(used)` is how many are free. `64 -
LeadingZeros(n)` is the number of bits `n` takes, and `1 shl (64 -
LeadingZeros(n - 1))` the power of two at or above `n` (128 for 100, 64
for 64). `ByteSwap` of a `Word` turns a big-endian field into the
machine's order and back.

## Carry, rotations and shifts

Carry is one bit of the running routine, as a processor's carry flag is
one per thread: each routine has its own, 0 when it starts, kept across
the calls it makes, and only the words here change it. The operators
`rol`, `ror`, `shl`, `shr` and `sar` never touch it.

| Word | What it does |
|---|---|
| `Carry` | the routine's Carry, a `Boolean`; `Carry := b` sets it |
| `CarryOn`, `CarryOff`, `CarryFlip` | set it to 1, to 0, flip it |

The rotation and shift words take a value and a count `n`, 1 when it is
left out (`RotateLeftToCarry(x)`). The value is an integer or a `Char`
in its width, or a real, a `Boolean`, an enumeration or a pointer as
its bits; since 1.0.130 anything else too, whole: a record, a static
array, a `Quad`, a `V128` or a `V256` as its bytes, a string as its
characters and a slice as its elements, as many as it has, one number
whose bit i is bit i mod 8 of byte i div 8, as for the bit words. The
word gives a value of the same type (a new string or slice; the
operand is left as it was), turned or shifted in that whole width. Being functions, they work on variables
(`x := RotateLeftThroughCarry(x)`) and on constants: a constant with no
type takes the width of where it goes (`b := RotateLeftToCarry($81)`
turns a `Byte`'s 8 bits and gives 3; alone, 64 bits).

| Word | The bits | Carry | amd64 · Z80 |
|---|---|---|---|
| `RotateLeft`, `RotateRight` | circular | untouched | `rol`, `ror` |
| `RotateLeftToCarry`, `RotateRightToCarry` | circular | gets the last bit that came round | `rol`, `ror` · RLC, RRC |
| `RotateLeftThroughCarry`, `RotateRightThroughCarry` | circular through Carry: a ring of the width + 1 bits | is the ring's extra bit | `rcl`, `rcr` · RL, RR |
| `ShiftLeft`, `ShiftRight` | zeros come in | untouched | `shl`, `shr` |
| `ShiftRightSigned` | copies of the top bit come in | untouched | `sar` |
| `ShiftLeftToCarry`, `ShiftRightToCarry` | zeros come in | gets the last bit out | `shl`, `shr` · SLA, SRL |
| `ShiftRightSignedToCarry` | copies of the top bit come in | gets the last bit out | `sar` · SRA |
| `FunnelLeft(hi, lo, n)` | the top half of `hi:lo` shifted left | untouched | `shld` (arm64 `extr`) |
| `FunnelRight(hi, lo, n)` | the low half of `hi:lo` shifted right | untouched | `shrd` (arm64 `extr`) |

- A count of 0 or less changes nothing, the value or Carry, except in
  `RotateLeft` and `RotateRight`, which are `rol` and `ror`: a negative
  count turns the other way, `RotateLeft(x, -3)` being `RotateRight(x,
  3)`, in a register and on a whole value alike (1.0.147).
- A count past the width is exact, never the processor's count modulo
  32 or 64: a rotation turns `n mod` the width, `n mod` (the width + 1)
  through Carry; a shift of the width or more gives 0, or copies of the
  sign; a `ToCarry` shift past the width leaves 0 in Carry (a signed
  one, the sign), and exactly the width leaves the last bit there.
- A funnel's two values join in one width as the two sides of `hi + lo`
  do (a `Byte` and a `Word` in a `Word`, a constant in the other's); a
  count of twice the width or more gives 0. `hi` comes back for a count
  of 0 or less on the left, `lo` on the right.
- A word as a statement keeps only its Carry: `ShiftRightToCarry(i, 5);`
  puts bit 4 of `i` in Carry and leaves `i` alone.
- `AddCarry` and `SubBorrow` keep their carry in the variables they are
  given, not in Carry: `s := AddCarry(a, b, Ord(Carry), c); Carry := c
  <> 0` chains one through it.
- A record or an array that holds strings, pointers or objects is
  refused, since a turn would make addresses up, and so is an object;
  `p^` of an untyped `Pointer` needs its type first. A funnel's two
  values have one type, and two strings or slices one length, or the
  program stops: `a funnel of 3 and 4 bytes at line L`. An empty string
  or slice has no bits: it comes back empty, and a shift to Carry leaves
  0 there.
- Their names are reserved (1.0.131, [§21](Reserved-Words)): no variable, routine, field
  or type takes one.

```
{ a 256-bit number one place to the left, a word at a time }
CarryOff;
for i := 0 to 3 do
  a[i] := RotateLeftThroughCarry(a[i]);

{ a 264-bit number, an array of 33 bytes, turned in one word }
big := RotateLeftThroughCarry(big);

{ CRC-8, polynomial 7 }
crc := crc xor b;
for k := 0 to 7 do
begin
  crc := ShiftLeftToCarry(crc);
  if Carry then
    crc := crc xor $07;
end;
```

The code is the machine's. Carry is a byte in the routine's record,
which a register always holds (r14, x28): `CarryOn` is one `movb`,
`Carry` one `movzbl` (`ldrb`). With a constant count, `x :=
RotateLeftThroughCarry(x)` is `btl` (Carry into the flag), `rclb $1` on
`x`'s byte or on the register a loop keeps it in, and `setc`; a count of
the width is one turn the other way (`rcrq $1`); `ShiftLeftToCarry(x,
3)` is two shifts and a `setc`; `FunnelLeft(hi, lo, 5)` one `shldq` or
one `extr`. A count that varies adds a compare for 0 or less and one for
past the width, unless the compiler can show that it lies in 0 to 63
(`n and 63`, `(n and 255) mod 64`, `n shr 58`, the counter of a `for` from
0 to 63, a `Byte` masked by 63): `FunnelLeft(hi, lo, n and 63)` is then
one `shldq %cl` (on arm64 two shifts, the complement of the count and an
`orr`). The values of a funnel that are variables, constants or sums of
them go to its registers from where they are, none pushed (1.2.342);
through Carry, a division by the width + 1 only when the
count is larger than the width. arm64 has no rotation through a flag: a
ring of up to 33 bits is two shifts and an `orr` in one register, one of
65 bits five instructions. An element, a field or `p^` turns in place
too, its address worked out once (`rclq $1` on `a[i]`). A loop that uses
Carry keeps it in a register, as it keeps a variable, loaded when the
loop starts and stored when it ends: a 256-bit number shifted a word at
a time through Carry is `btl $0, %r10d`, `rclq $1, -32(%rbp,%r9,8)` and
`setc %r10b` a word. A bigger value goes to the runtime (pasheap's
`PasRotMem`) into a block of its own, which an assignment then copies:
inside the value each 8 bytes of the result are two loads and a `shrdq`
(an `ldp` and three shifts on arm64), its ends a word at a time.

Measured on amd64 (ticks of the cycle counter): a CRC-8 about 100 a
byte, bound by the `if Carry` branch the processor mispredicts; a
carry chain over 128 words about 330 a KB (2.6 a word; 2800 with Carry
in memory); a whole 1 KB array turned through Carry about 680 a KB,
the copy back included.

[`examples/carry.paslang`](https://github.com/garacil/paslang/blob/main/examples/carry.paslang) shows the Carry words at work: the ring a byte
and Carry make, a 256-bit number doubled a word at a time, ones counted
by turning them into Carry one by one, the CRC-8 of the standard check
text, a 128-bit shift with the funnels, and a word run as a statement
for its Carry alone.

[`examples/carry.paslang`](https://github.com/garacil/paslang/blob/main/examples/carry.paslang):

```pascal
{ Carry: a ring of nine bits through the flag, a 256-bit number
  doubled a word at a time, ones counted by rotating them into Carry,
  CRC-8 with ShiftLeftToCarry, a 128-bit shift with the funnels, and a
  word used as a statement for its Carry alone. }
program carry;

var
  b, crc: Byte;
  k, n, ones, hi, lo: Integer;
  big: array[0..3] of Integer;
  text: string;

function HexInt(x: Integer): string;   { the 16 hex digits of a word }
const
  Digits = '0123456789abcdef';
var
  j: Integer;
begin
  Result := '';
  for j := 15 downto 0 do
    Result += Digits[GetBits(x, j * 4, 4) + 1];
end;

begin
  b := 1;                             { the byte and Carry make a ring of 9 bits }
  CarryOff;
  for k := 1 to 9 do
  begin
    b := RotateLeftThroughCarry(b);
    Write(b, '/', Ord(Carry), ' ');
  end;
  WriteLn;                            { 2/0 4/0 8/0 16/0 32/0 64/0 128/0 0/1 1/0 }
  big[0] := -1;                       { a 256-bit number: all ones, 0, 3, 0 }
  big[1] := 0;
  big[2] := 3;
  big[3] := 0;
  CarryOff;                           { doubled: each word takes the bit the one below it lost }
  for k := 0 to 3 do
    big[k] := RotateLeftThroughCarry(big[k]);
  WriteLn(HexInt(big[3]), ' ', HexInt(big[2]), ' ', HexInt(big[1]), ' ', HexInt(big[0]), ' ', Ord(Carry));
  b := $B5;                           { 1011 0101: five ones, counted through Carry }
  ones := 0;
  for k := 1 to 8 do
  begin
    b := RotateLeftToCarry(b);
    ones += Ord(Carry);
  end;
  WriteLn(ones, ' ', PopCount(b), ' ', b);        { 5 5 181: eight turns bring the byte back }
  text := '123456789';                { CRC-8, polynomial 7: the check value is $F4 }
  crc := 0;
  for n := 1 to Length(text) do
  begin
    crc := crc xor Byte(Ord(text[n]));
    for k := 1 to 8 do
    begin
      crc := ShiftLeftToCarry(crc);
      if Carry then
        crc := crc xor $07;
    end;
  end;
  WriteLn(crc, ' ', Hex(Char(crc)));              { 244 f4 }
  hi := $0123456789ABCDEF;            { hi:lo, a 128-bit value, shifted 4 left, then 4 right }
  lo := $F000000000000001;
  WriteLn(HexInt(FunnelLeft(hi, lo, 4)), ' ', HexInt(lo shl 4));      { the top nibble of lo enters hi }
  WriteLn(HexInt(hi shr 4), ' ', HexInt(FunnelRight(hi, lo, 4)));     { the low nibble of hi enters lo }
  ShiftRightToCarry(hi, 1);           { a statement: only Carry changes }
  WriteLn(Ord(Carry), ' ', hi = $0123456789ABCDEF);   { 1 1 }
end.
```

prints

```
2/0 4/0 8/0 16/0 32/0 64/0 128/0 0/1 1/0 
0000000000000000 0000000000000006 0000000000000001 fffffffffffffffe 0
5 5 181
244 f4
123456789abcdeff 0000000000000010
00123456789abcde ff00000000000000
1 1
```

`HexInt` there is `GetBits` four bits at a time; `$F4` is the check
value every CRC-8 (polynomial 7) implementation must give for
`'123456789'`. The doubling loop is what `RotateLeftThroughCarry` is
for: one instruction a word, and the bit that leaves one word enters
the next through Carry, with no mask and no test.

[`examples/bigrot.paslang`](https://github.com/garacil/paslang/blob/main/examples/bigrot.paslang) turns whole values, where the bits of the
bytes are one number, bit i being bit i mod 8 of byte i div 8: a bitmap
of four bytes, a string, a slice of words and a record.

[`examples/bigrot.paslang`](https://github.com/garacil/paslang/blob/main/examples/bigrot.paslang):

```pascal
{ Rotations of whole values: a bitmap of 32 bits in four bytes, a string
  turned by whole characters, a slice, a record of four channels, and
  the count rules on them. }
program bigrot;

type
  TColor = record
    R, G, B, A: Byte;
  end;

var
  bits: array[0..3] of Byte;
  s: string;
  ws: array of Word;
  c: TColor;
  i: Integer;

begin
  bits[0] := 1;                       { bit 31 of the four bytes, as one number, comes round to bit 0 }
  bits[1] := 2;
  bits[2] := 4;
  bits[3] := $80;
  bits := RotateLeft(bits, 1);
  WriteLn(bits[0], ' ', bits[1], ' ', bits[2], ' ', bits[3]);   { 3 4 8 0 }
  bits := RotateRight(bits, 1);
  WriteLn(bits[0], ' ', bits[1], ' ', bits[2], ' ', bits[3]);   { 1 2 4 128 }
  bits := ShiftLeft(bits, 8);         { a byte up; the top one is lost }
  WriteLn(bits[0], ' ', bits[1], ' ', bits[2], ' ', bits[3]);   { 0 1 2 4 }
  s := 'paslang';                     { 8 bits move every character up one place, the last to the front }
  WriteLn(RotateLeft(s, 8), ' ', RotateLeft(s, 16), ' ', RotateRight(s, 8), ' ', s);   { gpaslan ngpasla aslangp paslang }
  WriteLn(RotateLeft(s, -8) = RotateRight(s, 8), ' ', RotateLeft(s, 56) = s, ' ', RotateLeft(s, 0) = s);   { 1 1 1 }
  SetLength(ws, 4);                   { a slice of words, one element up }
  for i := 0 to 3 do
    ws[i] := Word(10 * (i + 1));
  ws := RotateLeft(ws, 16);
  WriteLn(ws[0], ' ', ws[1], ' ', ws[2], ' ', ws[3]);   { 40 10 20 30 }
  c.R := 1;                           { a record of four bytes: each field takes the one before it }
  c.G := 2;
  c.B := 3;
  c.A := 4;
  c := RotateLeft(c, 8);
  WriteLn(c.R, ' ', c.G, ' ', c.B, ' ', c.A);     { 4 1 2 3 }
  c := RotateRight(c, 16);
  WriteLn(c.R, ' ', c.G, ' ', c.B, ' ', c.A);     { 2 3 4 1 }
  c.A := $80;                         { a shift to Carry over the whole record: A's top bit leaves }
  c := ShiftLeftToCarry(c, 1);
  WriteLn(Ord(Carry), ' ', c.R, ' ', c.G, ' ', c.B, ' ', c.A);   { 1 4 6 8 0 }
end.
```

prints

```
3 4 8 0
1 2 4 128
0 1 2 4
gpaslan ngpasla aslangp paslang
1 1 1
40 10 20 30
4 1 2 3
2 3 4 1
1 4 6 8 0
```

A string or a slice turned by a multiple of 8 bits (or of its element's
width) moves whole elements: 8 bits move every character up one place
and bring the last to the front, so `RotateRight(s, 8)` is the rotation
of a text by one character to the left. The result is a new string or
slice; `s` is left as it was. A record turns as its bytes, padding
included, so a record of four bytes is a 32-bit ring and its fields
take each other's values in memory order; one that holds a string, a
pointer or an object is refused, since a turn would make an address
up.

## Views: x as T

`x as T` sees the bytes of `x` as a `T`, as they are: nothing is
converted, and the view can be written. `T(x)` stays the conversion of
the value (`Integer(2.5)` is refused, `UInt64(d)` asks for `Trunc`),
and `obj as TClass` stays the checked cast of an object.

```
(d as UInt64) xor= $8000000000000000;     { flips a Double's sign }
(r as TPair).Hi := 7;                     { the second 4 bytes of a record }
(s as array[0..3] of Char)[0] := 'Z';     { a string's first character }
Inc(i as Byte, 10);                       { the low byte of i wraps alone }
```

- A value of one register seen as another (`d as UInt64`, `i as
  Double`, `w as Byte`, `s8 as Byte`) is its bits in the register: no
  code, and `x` keeps its register. A write puts the view's bits into
  the low bytes of `x` and keeps the others, as memory would.
- Anything else is a `T` at `x`'s address: a record, an array, a
  `Quad`, an object's instance, a string's characters (made its own
  first, as any write does), a slice's elements, and `p^` of an untyped
  `Pointer`. The view is a variable: it takes `:=`, compound
  assignment, `Inc`, `SetBit` and a field or an index after it.
- A view bigger than its variable is a compile error (`a view of 2 bytes
  on Byte of 1`); on a string or a slice it is checked at run time
  against the length it has (`bit 31 out of range [0..15]` for four
  bytes of a two-byte string); raw memory has no end the compiler knows,
  and `safe` code refuses it.
- `as` binds as a comparison does: `d as UInt64 xor m` needs no
  parentheses, and a field, an index or `+` after a view does: `(r as
  TPair).Hi`, `(d as UInt64) + 1`. A statement may begin with the
  parenthesis: `(d as UInt64) := 0`.

## Logic on whole blocks

`and`, `or`, `xor`, `not`, `nand`, `nor`, `xnor` and `andnot` take whole
records, static arrays and strings, byte by byte:

```
r3 := r1 xor r2;                 { two records of one size }
key xor= pad;                    { in place }
mask := not mask;                { every bit of an array }
a := a and $FF00FF00;            { one integer over every element }
s := s xor '      ';             { flips the case of six letters }
```

- Two records or static arrays of one size, or a static array of
  integers and one integer, which is repeated over its elements. The
  result goes into a variable (`r := a xor b`, `r xor= b`); in any other
  place it is a compile error, since a record is not a number. Nested
  forms (`(a xor b) and c`) and a record a routine gives back work.
- Two strings of one length give a new string, anywhere a string goes;
  of two lengths they stop the program with `logic on 3 and 4 bytes at
  line L`.
- A record or an array that holds strings, slices, pointers or objects
  is refused: its logic would make addresses up.
- The runtime works eight bytes a step, then one.

A record, a static array, a string and a slice go only where their own
type goes: `i := r`, `s := r` and `r := r2` of another record are compile
errors (they compiled, and moved words that did not belong). `x as T`
(views, above) sees one as another.

[`examples/views.paslang`](https://github.com/garacil/paslang/blob/main/examples/views.paslang):

```pascal
{ Views and logic on whole blocks: a Double taken apart through its bits
  as a UInt64 and stepped to the next value by Inc of the view, a record
  seen as its bytes, a header put on the wire big-endian with StoreBE
  and read back with LoadBE, two records xor-ed whole, and a string's
  case flipped by a mask. }
program views;

type
  THeader = record
    Magic: UInt32;
    Len: Word;
    Kind, Flags: Byte;
  end;

var
  d: Double;
  bits: UInt64;
  h, k, m: THeader;
  wire: array[0..7] of Byte;
  i, sum: Integer;

begin
  d := -6.5;
  bits := d as UInt64;                                { the same 64 bits }
  WriteLn(bits shr 63, ' ', GetBits(bits, 52, 11) - 1023, ' ', GetBits(bits, 0, 52));
  { 1 2 2814749767106560: sign, exponent, fraction }
  (d as UInt64) xor= $8000000000000000;               { the sign alone }
  WriteLn(d);                                         { 6.5 }
  d := 1.0;
  bits := d as UInt64;
  Inc(d as UInt64);                                   { the next Double above 1.0 }
  WriteLn(d > 1.0, ' ', (d as UInt64) - bits, ' ', (d - 1.0) * 4503599627370496);   { 1 1 1.0 }
  bits := $3FF8000000000000;
  WriteLn(bits as Double);                            { 1.5 }
  i := 250;
  Inc(i as Byte, 10);                                 { the low byte wraps alone }
  WriteLn(i);                                         { 4 }
  h.Magic := $50415321;
  h.Len := 300;
  h.Kind := 7;
  h.Flags := $81;
  sum := 0;
  for i := 0 to SizeOf(h) - 1 do
    sum := sum + (h as array[0..7] of Byte)[i];       { a checksum over its bytes }
  WriteLn(SizeOf(h), ' ', (h as array[0..7] of Byte)[0], ' ', sum);   { 8 33 442 }
  StoreBE32(@wire[0], h.Magic);                       { on the wire, big-endian }
  StoreBE16(@wire[4], h.Len);
  wire[6] := h.Kind;
  wire[7] := h.Flags;
  WriteLn(wire[0], ' ', wire[3], ' ', wire[4], ' ', wire[5]);   { 80 33 1 44 }
  k.Magic := LoadBE32(@wire[0]);                      { and back }
  k.Len := LoadBE16(@wire[4]);
  k.Kind := wire[6];
  k.Flags := wire[7];
  m := h xor k;                                       { the same: every byte 0 }
  WriteLn(m as UInt64, ' ', k.Len, ' ', k.Magic = h.Magic);   { 0 300 1 }
  WriteLn('paslang' xor '       ', ' ', 'Ab' xor '  ');   { PASLANG aB }
end.
```

prints

```
1 2 2814749767106560
6.5
1 1 1.0
1.5
4
8 33 442
80 33 1 44
0 300 1
PASLANG aB
```

`d as UInt64` is the `Double`'s own 64 bits, so `GetBits` on the view
takes it apart: bit 63 the sign, 52..62 the exponent with its bias of
1023, 0..51 the fraction (-6.5 is -1.625 × 2², and 0.625 × 2⁵² is
2814749767106560). `Inc` of the view steps to the next `Double` above,
one unit in the last place, 2⁻⁵² at 1.0, which is why `d - 1.0` is
printed times 2⁵². `bits as Double` goes the other way. A record seen
as `array[0..7] of Byte` walks its bytes in memory's order: `Magic`
lies first and little-endian, so byte 0 is $21, and the checksum is the
sum of all eight. `StoreBE32` and `StoreBE16` (memory words, below)
put the header on the wire big-endian, `LoadBE32` and
`LoadBE16` read it back, and `h xor k` of the two records is 0 in every
byte when they agree, which `m as UInt64` reads as one integer. Two
string constants of one length go through `xor` as well: a mask of
spaces flips the case of the letters under it.

## Wide arithmetic

Words that reach what both machines do on 64-bit words in one or two
instructions (P106):

| Word | Gives | amd64 | arm64 |
|---|---|---|---|
| `MulHi(a, b)`, `MulHiS(a, b)` | the high 64 bits of the 128-bit product, unsigned or signed | `mulq`/`imulq` (rdx) | `umulh`/`smulh` |
| `Mul128(a, b, hi, lo)` | the whole unsigned product into two `Integer`s | the same and `imulq` | the same and `mul` |
| `DivMod128(hi, lo, d, q, r)` | `hi:lo` divided by `d`, unsigned, quotient and remainder | `divq` | 64 shifts and subtractions (it has no such division) |
| `AddCarry(a, b, cin, cout)` | `a + b + cin`, the carry out in `cout` (0 or 1) | `adcq` | `adcs` |
| `SubBorrow(a, b, bin, bout)` | `a - b - bin`, the borrow out in `bout` | `sbbq` | `sbcs` |
| `AddOverflow(a, b, r)`, `SubOverflow`, `MulOverflow` | `r` gets the result in its type; `True` when it did not fit | `seto` | `cset vs`, `smulh` |
| `AddSat(a, b)`, `SubSat(a, b)` | the sum or difference held at the ends of the operands' type | `cmov` | `csel` |

A carry and a borrow are 0 or 1, and any other value in `cin` counts as
1, so a chain of words adds numbers of any length:

```
lo := AddCarry(a0, b0, 0, c);
hi := AddCarry(a1, b1, c, c);            { a1:a0 + b1:b0 }
```

`MulHi` and `MulHiS` are operators the register pool keeps a loop's
values in; the others are a few instructions in line. `DivMod128` stops
the program with `128-bit division overflow at line L` when the
quotient does not fit 64 bits (`hi` not below `d`), and with `integer
divide by zero` for `d = 0`. The operands are `Integer`s: narrower ones
widen, and `cout`, `bout` and `r` may be of any integer width.

[`examples/wide.paslang`](https://github.com/garacil/paslang/blob/main/examples/wide.paslang):

```pascal
{ Wide arithmetic: a 128-bit product printed in decimal through DivMod128,
  a modular multiply that never overflows, MulHi as a division-free range
  reduction, a factorial that stops where MulOverflow says, and pixel
  arithmetic held at the ends by AddSat and SubSat. }
program wide;

var
  hi, lo, h2, l2, c, n, f, t: Integer;
  px: Byte;

function Decimal(Hi, Lo: Integer): string;   { the unsigned hi:lo in decimal }
var
  q, r: Integer;
begin
  Result := '';
  repeat
    DivMod128(0, Hi, 10, q, r);              { hi div 10, and its rest r }
    Hi := q;
    DivMod128(r, Lo, 10, q, r);              { r:lo div 10, and the digit }
    Lo := q;
    Result := Chr(Ord('0') + r) + Result;
  until (Hi = 0) and (Lo = 0);
end;

function MulMod(A, B, M: Integer): Integer;  { a * b mod m, for a, b < m }
var
  h, l, q: Integer;
begin
  Mul128(A, B, h, l);
  DivMod128(h, l, M, q, Result);
end;

begin
  Mul128(10000000000, 10000000000, hi, lo);  { 10^20 does not fit 64 bits }
  WriteLn(hi, ' ', lo, ' ', Decimal(hi, lo));   { 5 7766279631452241920 100000000000000000000 }
  l2 := AddCarry(lo, lo, 0, c);
  h2 := AddCarry(hi, hi, c, c);              { hi:lo + hi:lo }
  WriteLn(Decimal(h2, l2), ' ', c);          { 200000000000000000000 0 }
  n := 9223372036854775783;                  { the largest prime below 2^63 }
  WriteLn(MulMod(n - 1, n - 1, n), ' ', MulMod(n - 2, n - 3, n));   { 1 6: (-1)(-1) and (-2)(-3) }
  WriteLn(MulHi($DEADBEEFCAFEBABE, 100), ' ', MulHi(-1, 100));      { 86 99: x / 2^64 * 100, a bucket of 0..99 }
  f := 1;
  n := 0;
  while not MulOverflow(f, n + 1, t) do      { the last n! that fits }
  begin
    n := n + 1;
    f := t;
  end;
  WriteLn(n, ' ', f);                        { 20 2432902008176640000 }
  WriteLn(AddOverflow(f, 3 * f, t), ' ', t, ' ', AddSat(f, 3 * f));   { 1 -8715136041002991616 9223372036854775807 }
  px := 200;
  WriteLn(AddSat(px, 100), ' ', SubSat(px, 250), ' ', Byte(px + 100), ' ', Byte(px - 250));   { 255 0 44 206 }
end.
```

prints

```
5 7766279631452241920 100000000000000000000
200000000000000000000 0
1 6
86 99
20 2432902008176640000
1 -8715136041002991616 9223372036854775807
255 0 44 206
```

`Decimal` prints a 128-bit number with a quotient that only fits 64
bits: `0:hi` by 10 first, then that remainder over `lo`, and the second
remainder is the digit; the two quotients are the next `hi:lo`. `MulMod`
is `a * b mod m` with no overflow at all: for `a` and `b` below `m` the
product is below `m²`, so its high word is below `m` and `DivMod128`
cannot overflow; `Result` stands where the remainder goes. `MulHi(x, n)`
is `x * n div 2⁶⁴`, which for an `x` spread over its 64 bits (a hash, a
random word) is a number in `0..n-1`: the range reduction that costs
one multiply and no division. The factorial loop keeps in `f` the last
product that fit; `t` takes the one that did not, wrapped, and is
thrown away. `AddSat` and `SubSat` are the one exception to the
widening: they work in the type their two operands join to, so with a
`Byte` `px` the literal joins to `Byte` and the sum holds at 255, where
`Byte(px + 100)` is the same sum done in `Integer` and cut to eight
bits, 44.

## Memory words

| Word | What it does | amd64 | arm64 |
|---|---|---|---|
| `LoadFence`, `StoreFence`, `FullFence` | order the loads, the stores, or both, before against after | `lfence`, `sfence`, `mfence` | `dmb ishld`, `ishst`, `ish` |
| `Prefetch(p)`, `PrefetchWrite(p)` | ask for the cache line at `p` early, to read or to write | `prefetcht0`, `prefetchw` | `prfm pldl1keep`, `pstl1keep` |
| `PrefetchNTA(p)` | hint that the next read has little reuse | `prefetchnta` | `prfm pldl1strm` |
| `VStoreNT(p, v)` | write 16 or 32 bytes from a vector | `movntdq` or `vmovntdq` when aligned | `stnp` |
| `MoveNT(a, b, n)` | copy a byte range to a cold destination | SSE2 or AVX streaming stores | `stnp` |
| `CacheLine` | the cache line of both machines, 64 bytes, a constant | | |
| `StoreNT(x, v)` | a store past the cache | `movnti` | `str` (it has no single one) |
| `AtomicLoad(x)`, `AtomicStore(x, v)` | a load that acquires, a store that releases | `mov` (x86 orders them) | `ldar`, `stlr` |
| `AtomicExchange(x, v)` | puts `v` and gives what `x` held | `xchg` | `ldaxr`/`stlxr` |
| `AtomicAnd(x, v)`, `AtomicOr`, `AtomicXor` | change `x` for every routine at once and give what it held | `lock cmpxchg` loop | `ldaxr`/`stlxr` loop |
| `LoadBE16(p)`, `LoadBE32`, `LoadBE64`, `LoadLE16`… | the bytes at `p`, aligned or not, in big- or little-endian order | `mov` + `bswap` | `ldr` + `rev` |
| `StoreBE16(p, v)`, …, `StoreLE64(p, v)` | the low bytes of `v` there in that order | `bswap` + `mov` | `rev` + `str` |

The atomic words take an integer variable of any width (`Byte` to
`Integer`) and work at its width; the loads and stores in an order take
any pointer and give a `Word`, a `UInt32` or an `Integer`. A fence, a
prefetch and any word called for its effect end a run of the register
pool, as a call does. `safe` code refuses a load or a store at a
pointer, which sees memory as another type.

[`examples/atomics.paslang`](https://github.com/garacil/paslang/blob/main/examples/atomics.paslang):

```pascal
{ Memory words from many routines: a counter kept by AtomicAdd, a flag
  claimed once with AtomicSetBit, a maximum kept by AtomicCas, a bit for
  each routine that finished, and a value published with AtomicStore and
  read with AtomicLoad. Sixteen routines, and a result that is always
  the same, with no lock. }
program atomics;

const
  N = 16;

var
  hits, claimed, best, ready, data, i: Integer;
  flag: Byte;
  done: Word;                              { one bit for each routine }
  wg: waitgroup;

procedure Worker(K: Integer);
var
  j, old, v: Integer;
begin
  for j := 1 to 1000 do
    AtomicAdd(@hits, 1);                   { one instruction, no lock }
  if AtomicSetBit(flag, 0) = 0 then        { the first to get here }
    AtomicAdd(@claimed, 1);
  v := (K * 7919) mod 1000;
  repeat                                   { best := max(best, v) }
    old := AtomicLoad(best);
  until (v <= old) or AtomicCas(@best, old, v);
  AtomicSetBit(done, K);
  wg.Done;
end;

procedure Publish;
begin
  data := 42;                              { written before the flag; }
  AtomicStore(ready, 1);                   { the store releases it }
end;

begin
  wg.Add(N);
  for i := 0 to N - 1 do
    pas Worker(i);
  wg.Wait;
  WriteLn(hits, ' ', claimed, ' ', best);  { 16000 1 947 }
  WriteLn(done, ' ', PopCount(done));      { 65535 16 }
  WriteLn(AtomicExchange(hits, 0), ' ', hits);   { 16000 0: read and reset in one step }
  pas Publish;
  while AtomicLoad(ready) = 0 do           { the load acquires: data is seen after ready }
    Sleep(1);
  WriteLn(data);                           { 42 }
end.
```

prints

```
16000 1 947
65535 16
16000 0
42
```

`AtomicAdd(@v, d)` and `AtomicCas(@v, old, new)` are the runtime's
words ([§19](Runtime-Model)): unlike the words above they take the address of an
`Integer`, and a narrower one is refused (`AtomicAdd needs an 8-byte
integer, not a Byte`), as is the variable itself where its address
goes (`AtomicAdd takes the address of an Integer, as AtomicAdd(@v,
...)`, 1.0.147).
`AtomicSetBit(flag, 0)` is the test-and-set: sixteen routines call it
and exactly one gets the 0 back. The `AtomicCas` loop is a maximum
without a lock: read, compare, and put the larger value only when
nobody changed the word meanwhile; a routine that lost the race reads
again. `done` gathers one bit per routine and `PopCount` counts them.
`AtomicStore` and `AtomicLoad` publish a value: what `Publish` wrote
before the store is seen by whoever loaded the 1 (a release and an
acquire), so `data` is 42 once the loop ends, and the loop parks in
`Sleep` rather than spin. `AtomicExchange(hits, 0)` reads a counter and
resets it in one step, so no count is lost between the two. A spin lock
is the same words in a loop:

```
while AtomicExchange(lock, 1) <> 0 do   { a spin lock }
  Pause;
Inc(total);
AtomicStore(lock, 0);
```

## Streaming copies and vector stores

Use `MoveNT(src, dst, n)` for a large block that the program will
write once and leave alone for a while. For example, copy an input
buffer into a much larger table with `MoveNT(input[0], table[i], n)`.
Keep using `Move` for small buffers or data you read again immediately.
Streaming stores can avoid fetching the old contents of a cold cache
line. They can also evict data you wanted to keep.

The first two arguments name variables, as in `Move`. For two
`PByte` values use `MoveNT(p^, q^, n)`. The count is in bytes.
A nonpositive count copies nothing. Arguments are still evaluated.
For a positive count keep the full source readable and the destination
writable, with exclusive access to the destination until completion.
Overlapping ranges behave as if copied through a temporary buffer.
No alignment is required. The compiler retains the ordinary collector
barrier for a destination that can contain managed references.

The streaming path handles disjoint ranges of at least 512 bytes.
It first reaches a 64-byte destination boundary with ordinary stores.
It streams complete 128-byte groups on amd64 and 64-byte groups on
arm64. The remaining bytes use the ordinary copy. Each streaming
piece ends with a store fence before the routine can yield or return.
Long copies let the scheduler run other routines at least as often
as `Move`, with at most 256 KiB between checks.

`VStoreNT(p, v)` writes the bytes of a `V128` or `V256` value to
a pointer to 16 or 32 writable bytes of ordinary, pointer-free memory.
Use `StoreFence` after a batch, before reading those bytes, publishing
them or yielding. For example, write two `V256` values with
`VStoreNT(p, a)`, `VStoreNT(p + 32, b)` and `StoreFence` for a
`PByte` pointing to 64 bytes. A copy or vector store is not atomic.
Use a channel, lock or release/acquire protocol to hand off the data.
A store fence alone does not coordinate two routines.

On amd64, align the destination to the vector width for streaming.
An unaligned vector uses ordinary stores. The base processor uses
SSE2, splitting a 32-byte value in two. With `-cpu avx` or `v3`
it uses one 256-bit AVX store. Arm64 uses a pair of 64-bit or
128-bit registers. The compiler selects instructions at compile time.

`PrefetchNTA(p)` asks the processor to fetch the line at `p` for
a single use. It has no ordering effect. Keep the pointer within the
buffer. Processors may ignore cache hints, and no hint guarantees a
particular cache state. Like other raw memory operations, the two
pointer words are unavailable in `safe` code.

## Vectors: V128 and V256

Ordinary `for` loops that combine integers from an array with `+`, `xor`,
`and` or `or` can use vectors automatically. [Counted loops](Control-Flow)
explains when this is safe. You can also use vector types directly.

`V128` and `V256` are 16 and 32 bytes that the vector words work on lane
by lane, in the machine's vector registers: lanes of 8, 16, 32 or 64
bits, as the word's name says. Everything a record can do they do: a
variable, a field, an element of an array, a parameter, a function's
result, `p^` through `^V128`; `:=` copies them. A lane is read and
written through a view, and memory is read as vectors through a typed
pointer:

```
type
  PV = ^V128;
var
  v, w: V128;
  p: PV;
...
(v as array[0..15] of Byte)[3] := 200;        { lane 3 of the bytes }
w := VAddSatU8(v, VSplat8(100));              { 16 saturating adds }
p := PV(@buf[0]);
p[i] := VMaxU8(p[i], w);                      { 16 bytes at a time }
```

| Words | Lanes | What each lane gets |
|---|---|---|
| `VAdd8` `VAdd16` `VAdd32` `VAdd64`, `VSub8`…`VSub64` | all | the sum or difference, wrapping |
| `VAddSatU8` `VAddSatS8` `VAddSatU16` `VAddSatS16`, `VSubSatU8`…`VSubSatS16` | 8, 16 | the sum or difference held to the lane's range, unsigned (U) or signed (S) |
| `VMul16`, `VMul32` | 16, 32 | the low half of the product |
| `VAvgU8`, `VAvgU16` | 8, 16 | (a + b + 1) div 2, unsigned |
| `VMinU8` `VMaxU8` `VMinS8` `VMaxS8`, the same for 16 and 32 | 8, 16, 32 | the smaller or larger, unsigned or signed |
| `VCmpEq8`…`VCmpEq64`, `VCmpGtS8`…`VCmpGtS32`, `VCmpGtU8`…`VCmpGtU32` | all; 8, 16, 32 | all ones where the lanes are equal (a is greater), else zero: a mask |
| `VAnd`, `VOr`, `VXor`, `VAndNot(a, b)` (a and not b), `VNot` | bits | the logic of the bits; `and`, `or`, `xor`, `not`, `andnot`, `nand`, `nor`, `xnor` and `x op= y` on vectors are these words |
| `VSelect(m, a, b)` | bits | a where m's bits are 1, b where they are 0 |
| `VShl16` `VShl32` `VShl64`, `VShrU16`…`VShrU64`, `VShrS16` `VShrS32` `VShrS64` | 16, 32, 64 | every lane shifted by one count, a constant or a variable: left, right with zeros (U) or with the sign (S); a count past the lane, or negative, leaves 0 (or the sign). `VShrS64` (1.0.136) is `sshr` (`sshl` for a count that varies) on arm64 and six instructions on amd64, which has no such shift before AVX-512 |
| `VSplat8(x)`…`VSplat64(x)` | all | x's low bits in every lane; a V128 or a V256 as the other operand or the variable it goes into says |
| `VShuffle8(a, idx)` | 8 | a's byte number idx, 0 where idx is past 15: a table of 16 bytes looked up 16 times at once (pshufb, tbl) |
| `VZipLo8`…`VZipLo64`, `VZipHi8`…`VZipHi64` | all | the low (high) lanes of a and b one after the other: a0 b0 a1 b1…; with `VSplat8(0)` as b, bytes widened to words |
| `VPackU16`, `VPackS16`, `VPackS32` | 16, 32 | a's lanes then b's, each held to the half-width lane: Word to Byte unsigned, to Int8, Int32 to Int16 |
| `VAddF32` `VSubF32` `VMulF32` `VDivF32`, the same for `F64` | Single, Double | IEEE arithmetic, rounded to nearest |
| `VMinF32` `VMaxF32` (and `F64`) | Single, Double | a < b ? a : b and a > b ? a : b: b when either is a NaN, as x86 has it, on both machines |
| `VCmpEqF32` `VCmpLtF32` `VCmpLeF32` (and `F64`) | Single, Double | a mask; false where a NaN is |
| `VSqrtF32`, `VSqrtF64`, `VCvtS32F32` | Single, Double | the square root; Int32 lanes to Single |
| `VSplatF32(x)`, `VSplatF64(x)` | Single, Double | x in every lane |
| `VMoveMask8(v)` | 8 | an `Integer`: bit i the top bit of byte i (16 bits, 32 for a V256) |
| `VSumU8(v)`, `VSumS32(v)`, `VSum64(v)` | 8, 32, 64 | an `Integer`: the sum of the lanes, unsigned bytes, signed Int32 (exact), 64 bits (wrapping) |

The two operands of a word are vectors of one width; a V256 is two
halves of 128 bits to every word, as AVX2's instructions are:
`VShuffle8`, the zips and the packs work in each half. A new NaN's
sign and bits are the machine's (amd64 makes a negative one); the rest
is the same on both. A comparison's mask goes on into `VSelect`, `VAnd`,
a view or `VMoveMask8`:

```
m := VCmpGtU8(v, limit);          { 255 where v > limit }
v := VSelect(m, limit, v);        { v held to limit }
k := VMoveMask8(VCmpEq8(p[i], VSplat8(Ord(','))));   { where the commas are }
if k <> 0 then
  pos := 16 * i + TrailingZeros(k);
```

A statement is worked out whole in registers: the vectors are loaded,
the words run, and the result is stored, with no call between; an
operand whose address needs a call (`F(x)[i]`) is computed first, the
others where they are loaded (`p[i]` is one `movdqu (%r10,%rax)`). The
tree may be as deep as the 14 registers allow on its right side; a
left-leaning one (`VAdd8(VAdd8(VAdd8(a, b), c), d)`) costs no more than
one word.

A loop, or any run of statements that calls no routine, keeps its
vector variables in vector registers from one statement to the next, as
it keeps integers (P107): `acc` below is loaded once before the loop,
added to in its register and stored once after it.

```
acc := VSplat32(0);
for i := 0 to n - 1 do
begin
  x := p[i];                           { a load: the copy is x's register }
  acc := VAdd32(acc, VMul32(x, x));    { vpmulld, vpaddd on acc itself }
end;
s := VSumS32(acc);
```

A variable goes into a register when every use of it in the run is an
operand of a vector word, the variable a vector word or a copy assigns,
or a copy's source, and nobody takes its address in its routine (`@v`,
a view `v as T`, which read its memory, keep it there). A local of the
routine or a program's global can; a unit's global, a `var` parameter
and the function's result stay in memory. amd64 gives up to eight
registers (xmm15 down, fewer when a statement's tree is deep: the
tree's registers come first), arm64 v8 to v15; a V256 takes two on
arm64 and in SSE2. On amd64 such a run is compiled once, for the
processor `-cpu` names ([§22](Command-Reference)): for AVX2 when it has AVX2 (a V256 in one
ymm register, every instruction VEX, `vpmulld` and the other SSE4.1
instructions SSE2 lacks), for SSE2 otherwise; nothing is tested at run
time. A constant `VSplat16(255)` is one load of 32 bytes the
object file holds.

On amd64 a V128 is SSE2 and a V256 is AVX2 when the program is
compiled for a processor with it (`-cpu`, [§22](Command-Reference); the default is the
machine compiling), or two SSE2 halves otherwise; nothing is decided at
run time. `-cpu base` compiles the SSE2 paths, to test them on one
machine. `VShuffle8` is SSSE3's `pshufb` when the set has it and a loop
over the bytes when not. On arm64 a V128 is NEON and a V256 two NEON
halves. The words
SSE2 lacks (`VMul32`, `VMinS8`, `VMinU16`, `VMaxU32`, `VCmpEq64`, the
unsigned compares) are a few of its instructions. `Write` refuses a
vector (and a record or an array): it prints values, and a vector's are
its lanes.

Measured on an AMD Ryzen 9 5950X, the time-stamp counter's ticks per
1000 bytes:

| Loop | 1.0.127 | 1.0.128 |
|---|---|---|
| `c[i] := a[i] + b[i]` over 16 MiB, bytes | 1702 | 1696 |
| the same, `p[i] := VAdd8(q[i], r[i])`, V128 | 503 | 203 |
| the same, V256 (AVX2; SSE2) | 292 | 195; 199 |
| `acc := VAdd32(acc, VMul32(x, x))` and an xor, 1 MiB, V128 (AVX2; SSE2) | 1862; 1895 | 99; 169 |
| `m := VMaxU8(m, q[i])` and an add, 1 MiB, V256 (AVX2; SSE2) | 301; 383 | 50; 95 |

[`examples/vectors.paslang`](https://github.com/garacil/paslang/blob/main/examples/vectors.paslang):

```pascal
{ Sixteen or thirty-two lanes at once: a buffer summed a vector at a
  time, its smallest and largest byte, the bytes over a limit found by
  a mask, a saturating add beside a wrapping one, and a V256 doing the
  same on 32 lanes; a lane is read through a view. }
program vectors;

type
  PV = ^V128;
  PW = ^V256;

var
  buf: array[0..63] of Byte;
  i, s, k, least, most: Integer;
  v, lo, hi, m, limit: V128;
  w: V256;
  p: PV;
  q: PW;

function Lane(const x: V128; i: Integer): Integer;
begin
  Result := (x as array[0..15] of Byte)[i];   { a view reads the lane }
end;

begin
  for i := 0 to 63 do
    buf[i] := Byte((i * 37) mod 101);         { 0 37 74 10 47 84 20 57 94 30 ... }
  p := PV(@buf[0]);
  s := 0;
  lo := VSplat8(255);
  hi := VSplat8(0);
  for i := 0 to 3 do                          { the 64 bytes, four vectors }
  begin
    s := s + VSumU8(p[i]);                    { 16 lanes added into an Integer }
    lo := VMinU8(lo, p[i]);                   { 16 running minimums }
    hi := VMaxU8(hi, p[i]);
  end;
  least := 255;
  most := 0;
  for i := 0 to 15 do                         { then the 16 lanes folded to one }
  begin
    if Lane(lo, i) < least then least := Lane(lo, i);
    if Lane(hi, i) > most then most := Lane(hi, i);
  end;
  WriteLn(s, ' ', least, ' ', most);          { 3185 0 100 }
  limit := VSplat8(50);
  m := VCmpGtU8(p[0], limit);                 { 255 in the lanes over 50 }
  k := VMoveMask8(m);                         { those lanes as bits }
  WriteLn(k, ' ', PopCount(k), ' ', TrailingZeros(k));   { 9636 6 2 }
  v := VSelect(m, limit, p[0]);               { the bytes held to 50 }
  WriteLn(Lane(p[0], 2), ' ', Lane(v, 2), ' ', Lane(v, 3));   { 74 50 10 }
  v := VAdd8(p[0], VSplat8(200));
  WriteLn(Lane(v, 8), ' ', Lane(VAddSatU8(p[0], VSplat8(200)), 8));   { 38 255: 94 + 200 wraps, or is held }
  q := PW(@buf[0]);
  w := VMaxU8(q[0], q[1]);                    { 32 lanes: the larger of byte i and byte 32 + i }
  k := VMoveMask8(VCmpGtU8(w, VSplat8(50)));  { 32 bits }
  WriteLn(VSumU8(w), ' ', PopCount(k), ' ', (w as array[0..31] of Byte)[31]);   { 2243 24 36 }
end.
```

prints

```
3185 0 100
9636 6 2
74 50 10
38 255
2243 24 36
```

A typed pointer over a byte array (`PV(@buf[0])`) reads the vectors
where they lie, an unaligned load (`movdqu`), so the array needs no
alignment. A running minimum or maximum is sixteen lanes wide
(`VMinU8`, `VMaxU8`); no word folds them to one, so the last step reads
the lanes through a view. The three sums and the mask are the
reductions there are, and on a V256 each takes every lane: `VSumU8`
adds its 32 bytes, `VMoveMask8` gives 32 bits. A mask goes on to the
integer words: `PopCount` of it counts the lanes that passed,
`TrailingZeros` finds the first. What goes into the buffer is narrowed
as any Integer is (`Byte(...)`).

## The machine's words

| Word | What it gives | amd64 | arm64 |
|---|---|---|---|
| `CycleCount` | the time-stamp counter, an `Integer` that only goes forward | `rdtsc` | `mrs cntvct_el0` |
| `CycleFreq` | the counter's ticks per second | worked out once, against the clock | `mrs cntfrq_el0` |
| `CpuHas('avx2')` | whether the processor has that feature, a `Boolean` | one bit of a word read at start | the same |
| `CpuFeatures` | that whole word, an `Integer` | cpuid and xgetbv | `AT_HWCAP`, `AT_HWCAP2` |

`CycleCount` and `CycleFreq` take no argument; the parentheses may be
written or not. On amd64 the counter runs at a constant rate (the
processor's base frequency), not with the core's clock; on arm64 it is
the generic timer (1 GHz from Armv8.6 on, often 24 MHz to a few hundred
MHz before).
So `(CycleCount - c0) / CycleFreq` is seconds on both. The first
`CycleFreq` of amd64 compares the counter and the monotonic clock with
their values at start: it waits only in a program younger than 10 ms,
and it is kept for every later call.

```
c0 := CycleCount;
Work;
WriteLn('took ', (CycleCount - c0) / CycleFreq:0:6, ' s');
```

`CpuHas` takes the name of a feature in quotes, in any case, and is
decided with the program: a feature the target machine never has is
the constant `False`, one it always has (`sse2` on amd64, `lzcnt` on
arm64) the constant `True`, and the branch that cannot run is not in
the program at all. A name neither machine knows is a compile error, so
a typo does not quietly pick the slow path. The kernel's say counts:
the AVX features are there only when it saves the `ymm` registers, the
AVX-512 ones only when it saves the `zmm` ones.

```
if CpuHas('avx2') then
  SumAvx2(a)            { amd64 with AVX2 }
else if CpuHas('neon') then
  SumNeon(a)            { every arm64 }
else
  SumPlain(a);
```

| Names | amd64 | arm64 |
|---|---|---|
| `simd128` | always (SSE2) | `asimd` |
| `simd256` | `avx2` | never |
| `aes`, `crc32`, `sha1`, `sha2`, `rng` | AES-NI, `sse42`, `sha`, `sha`, `rdrand` | the feature of that name |
| `pclmul` = `pmull` | PCLMULQDQ | PMULL |
| `popcnt`, `fma`, `lzcnt`, `cx16` | the feature | `asimd`, always, always, always |
| `sse2`, `sse3`, `ssse3`, `sse41`, `sse42`, `avx`, `avx2`, `f16c`, `movbe`, `rdrand`, `rdseed`, `bmi1`, `bmi2`, `adx`, `sha`, `erms`, `gfni`, `vaes`, `vpclmulqdq`, `avx512f`, `avx512bw`, `avx512vl`, `avx512dq`, `avx512vbmi`, `avx512vnni` | the feature | never |
| `fp`, `neon` = `asimd`, `atomics` = `lse`, `fphp`, `asimdhp`, `rdm`, `jscvt`, `fcma`, `lrcpc`, `ilrcpc`, `dcpop`, `dcpodp`, `sha3`, `sha512`, `sm3`, `sm4`, `dotprod`, `fhm`, `i8mm`, `bf16`, `frint`, `flagm`, `flagm2`, `sve`, `sve2`, `sveaes`, `svepmull`, `svebitperm`, `svesha3`, `svesm4`, `svei8mm`, `svef32mm`, `svef64mm`, `svebf16`, `dit`, `uscat`, `ssbs`, `sb`, `paca`, `pacg`, `dgh`, `bti`, `mte` | never | the feature (its `HWCAP_` or `HWCAP2_` bit) |

`PASLANG_CPU=base` in the environment makes `CpuHas` and `CpuFeatures`
see the baseline processor, SSE2 on amd64 and NEON on arm64 and nothing
more. The language's own words do not ask them: the vectors, `PopCount`,
the maps' hash and the hash words are chosen when the program is
compiled (`-cpu`, [§22](Command-Reference)), and `-cpu base` compiles their base paths.

`CpuFeatures` holds, on amd64, bit 0 `sse2`, 1 `sse3`, 2 `ssse3`, 3
`sse41`, 4 `sse42`, 5 `popcnt`, 6 `aes`, 7 `pclmul`, 8 `avx`, 9 `fma`, 10
`f16c`, 11 `movbe`, 12 `rdrand`, 13 `avx2`, 14 `bmi1`, 15 `bmi2`, 16
`adx`, 17 `rdseed`, 18 `sha`, 19 `erms`, 20 `avx512f`, 21 `avx512bw`, 22
`avx512vl`, 23 `avx512dq`, 24 `vaes`, 25 `vpclmulqdq`, 26 `gfni`, 27
`lzcnt`, 28 `avx512vbmi`, 29 `avx512vnni` and 30 `cx16`, and, on arm64, `AT_HWCAP`'s low 32 bits with
`AT_HWCAP2`'s low 32 above them: `IsBitSet(CpuFeatures, 22)` is SVE
there.

[`examples/machine.paslang`](https://github.com/garacil/paslang/blob/main/examples/machine.paslang):

```pascal
{ The machine's words, printed so that both machines agree: a feature
  every target has, one that only one has, the features word, the
  cycle counter against its rate, and Amd64 choosing a system call
  number. }
program machine;

var
  c0, c1, n, nr: Integer;
  s: string;

begin
  WriteLn(CpuHas('simd128'), ' ', CpuHas('sse2') <> CpuHas('neon'));   { 1 1: 16-byte vectors everywhere, one machine or the other }
  WriteLn((not CpuHas('simd256')) or CpuHas('avx2'));   { 1: 32-byte vectors are AVX2 }
  if CpuHas('sse2') then
    s := 'sse2'                    { on arm64 this branch is not in the program }
  else if CpuHas('neon') then
    s := 'neon';                   { on amd64 this one is not }
  WriteLn(Length(s));              { 4 }
  WriteLn(IsBitSet(CpuFeatures, 0), ' ', CpuFeatures <> 0);   { 1 1: bit 0 is sse2, or fp on arm64 }
  c0 := CycleCount;
  c1 := CycleCount;
  WriteLn(c1 >= c0, ' ', CycleFreq > 0, ' ', (c1 - c0) / CycleFreq < 1.0);   { 1 1 1 }
  nr := 64;                        { write on arm64 }
  if Amd64 = 1 then
    nr := 1;                       { write on amd64 }
  s := 'written by a system call' + #10;
  n := Syscall(nr, 1, @s[1], Length(s));
  WriteLn(n);                      { 25: the bytes written }
end.
```

prints

```
1 1
1
4
1 1
1 1 1
written by a system call
25
```

`CpuHas` is decided when the program is compiled, so the string `neon`
is nowhere in the amd64 program and `sse2` nowhere in the arm64 one:
what a machine can never run is not in its program. The constant
`Amd64` ([§19](Runtime-Model)) says which machine the program is compiled for, as
`CpuHas` says what that machine has; the first picks a system call
number (`write` is 1 on amd64 and 64 on arm64), the second the code for
a feature. Bit 0 of `CpuFeatures` is 1 on both machines because it is
`sse2` on amd64 and `fp` on arm64, each part of the base. Two reads of
`CycleCount` in a row go forward, and their difference divided by
`CycleFreq` (`/`, so a real) is seconds on both.

## Inline assembly

A routine can say what the machine does in its own instructions, one
block for each machine side by side; the one of the machine the program
is compiled for runs, and a block with no partner for that machine is a
compile error:

```
function AddMul(p, q: Integer): Integer;
begin
  asm amd64 (p: in rbx; q: in rcx; Result: out rax)
    movq %rbx, %rax
    imulq %rcx, %rax
    addq %rbx, %rax
  end;
  asm arm64 (p: in x19; q: in x1; Result: out x0)
    mul x0, x19, x1
    add x0, x0, x19
  end;
end;
```

`assembler` is a second spelling of `asm` at the head of a block
(`assembler amd64 (...)`). The partner block is found by the word `asm`
alone, so the block beside it is written `asm arm64 (...)`: two
`assembler` blocks in a row are read as one block with no partner.

The lines go to the assembler as they are written, GNU as syntax (AT&T
on amd64), one instruction or label a line, from the line after the
header to the line that starts with `end`; local labels are numbers
(`1:` and `jnz 1b`). A binding puts a value in a register before the
block (`in`, any expression), a register into a variable after it
(`out`), or both (`inout`):

| Machine | Registers | Take |
|---|---|---|
| amd64 | `rax` `rbx` `rcx` `rdx` `rsi` `rdi` `r8`…`r13` `r15` | an integer, a Boolean, a Char, a pointer, an object, the bits of a real |
| amd64 | `xmm0`…`xmm15`; `ymm0`…`ymm15` | a Single, a Double or a V128; a V256 |
| arm64 | `x0`…`x15`, `x19`…`x27` | as amd64's |
| arm64 | `d0`…`d31`, `s0`…`s31`, `q0`…`q31` (or `v`) | a Double, a Single, a V128 |

`rsp`, `rbp` and `r14` (the running routine) are never bound, nor
`x16`, `x17`, `x18`, `x28`, `x29`, `x30` and `sp`; a block may still use
them if it gives them back. To the rest of the program the block is a
call: nothing stays in a register across it, a narrow variable bound
`out` takes the low bits, and the callee-saved registers the block names
(`rbx`, `r12`-`r15`; `x19`-`x28`, `d8`-`d15`) are saved around it, so it
may use any register. The stack may move by pushes and pops and by
constant adds and subtracts (the collector's maps follow them); a block
that aligns it otherwise is refused. After a block that names a `ymm`
register comes a `vzeroupper`. `safe` code takes no asm.

[`examples/assembly.paslang`](https://github.com/garacil/paslang/blob/main/examples/assembly.paslang):

```pascal
{ Inline assembly, one block per machine: the bytes of a word reversed,
  a 128-bit add through the carry into a var parameter, and a loop with
  a local label over the bytes of a string, beside the language's own
  words. }
program assembly;

var
  hi, lo: Integer;

function Swap(x: Integer): Integer;
begin
  asm amd64 (x: in rax; Result: out rax)
    bswapq %rax
  end;
  asm arm64 (x: in x0; Result: out x0)
    rev x0, x0
  end;
end;

function Add128(alo, ahi, blo, bhi: Integer; var sumhi: Integer): Integer;
begin
  asm amd64 (alo: in rax; ahi: in rdx; blo: in rcx; bhi: in rsi; Result: out rax; sumhi: out rdx)
    addq %rcx, %rax
    adcq %rsi, %rdx
  end;
  asm arm64 (alo: in x0; ahi: in x1; blo: in x2; bhi: in x3; Result: out x0; sumhi: out x1)
    adds x0, x0, x2
    adc x1, x1, x3
  end;
end;

function SumBytes(const s: string): Integer;
begin
  asm amd64 (@s[1]: in rsi; Length(s): in rcx; Result: out rax)
    xorl %eax, %eax
  1:
    movzbq (%rsi), %rdx
    addq %rdx, %rax
    incq %rsi
    decq %rcx
    jnz 1b
  end;
  asm arm64 (@s[1]: in x1; Length(s): in x2; Result: out x0)
    mov x0, #0
  1:
    ldrb w3, [x1], #1
    add x0, x0, x3
    subs x2, x2, #1
    b.ne 1b
  end;
end;

begin
  WriteLn(Swap($0102030405060708), ' ', Swap($0102030405060708) = ByteSwap($0102030405060708));   { 578437695752307201 1 }
  lo := Add128(-1, 0, 1, 0, hi);              { all ones plus one: the carry goes up }
  WriteLn(lo, ' ', hi);                       { 0 1 }
  lo := Add128(-1, -1, 1, 0, hi);             { 2^128 - 1 plus one wraps to 0 }
  WriteLn(lo, ' ', hi);                       { 0 0 }
  WriteLn(SumBytes('inline assembly'), ' ', SumBytes('x'));   { 1535 120 }
end.
```

prints

```
578437695752307201 1
0 1
0 0
1535 120
```

An `in` binding is any expression, worked out before the block as any
expression is, its checks included (`@s[1]` of an empty string stops
the program with `index 1 out of range`); an `out` or `inout` binding
is a place: a variable, a field, an element, `p^`, `Result` or a `var`
parameter (`sumhi` above, written back after the block). One register
may serve two bindings, `in` under one name and `out` under another
(`ahi: in rdx; sumhi: out rdx`), and a result comes out of whatever
register the instruction leaves it in. A local label is a number on a
line of its own, `1:`, and a jump names it with a direction, `1b` back
or `2f` forward. A directive goes through too: `.p2align 5` on the line
before the label a loop jumps back to starts the loop on 32 bytes, as
paslangc starts the loops it compiles, so a change of the code before it
does not move it (every kernel of the core units does, 1.1.151). The
lines between the bindings and `end` go to the
assembler untouched, so an amd64 block is AT&T (`%rax`, `$10`, source
first) and an arm64 block is the Arm syntax (`#0`, destination first).

[`examples/bitmap.paslang`](https://github.com/garacil/paslang/blob/main/examples/bitmap.paslang):

```pascal
{ The bit words on any variable: a map of 256 slots in 32 bytes, taken
  and given back a bit at a time, and the fields of a Double read from
  its own bits. }
program bitmap;

var
  used: array[0..31] of Byte;       { bit n is slot n }
  i, slot: Integer;
  d: Double;

function Take: Integer;
var
  n: Integer;
begin
  for n := 0 to 255 do
    if IsBitSet(used, n) = 0 then
    begin
      SetBit(used, n, 1);
      Exit(n);
    end;
  Result := -1;
end;

begin
  for i := 1 to 10 do
    slot := Take;
  WriteLn(slot, ' ', PopCount(used));             { 9 10: slots 0 to 9 }
  SetBit(used, 3, 0);                             { give slot 3 back }
  SetBit(used, 7, 0);
  WriteLn(Take, ' ', PopCount(used), ' ', LeadingZeros(used));   { 3 9 246 }
  d := -6.25;
  WriteLn(IsBitSet(d, 63), ' ', GetBits(d, 52, 11) - 1023, ' ', GetBits(d, 0, 52));
  SetBit(d, 63, 0);                               { the sign, as a bit }
  WriteLn(d);
end.
```

prints

```
9 10
3 9 246
1 2 2533274790395904
6.25
```

---

_[The manual](Manual) · Chapter 3 of 22 · ← [2. Programs and units](Programs-and-Units) · [4. Control flow](Control-Flow) →_
