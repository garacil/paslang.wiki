# 15. Reals and the calculation set

_[The manual](Manual) · Chapter 15 of 22 · ← [14. Strings and hashing](Strings-and-Hashing) · [16. The core library and pasnet](Core-Library-and-Network) →_

[`examples/maths.paslang`](https://github.com/garacil/paslang/blob/main/examples/maths.paslang):

```pascal
{ Reals and the calculation set. WriteLn prints a real with up to six
  decimals and always at least one. }
program maths;

var
  x: Real;

begin
  x := 2;
  WriteLn(Sqrt(x));                  { 1.414214 }
  WriteLn(Sin(0), ' ', Cos(0));      { 0.0 1.0 }
  WriteLn(Exp(0), ' ', Ln(1));       { 1.0 0.0 }
  WriteLn(Exp(1));                   { 2.718282 }
  WriteLn(Power(2, 10));             { 1024.0 }
  WriteLn(Floor(2.7), ' ', Ceil(2.1), ' ', Round(2.5), ' ', Trunc(2.7));   { 2 3 2 2 }
  WriteLn(Min(3, 9), ' ', Max(3, 9));   { 3 9 }
  WriteLn(Pi);                       { 3.141593 }
  WriteLn(Hypot(3, 4));              { 5.0 }
  WriteLn(10 / 4, ' ', 10 div 4, ' ', 10 mod 4);   { 2.5 2 2 }
end.
```

prints

```
1.414214
0.0 1.0
1.0 0.0
2.718282
1024.0
2 3 2 2
3 9
3.141593
5.0
2.5 2 2
```

The calculation set is the FPC Math family. Each routine takes an
integer or a real where a real goes (the integer becomes that real) and
gives a `Double`, unless the table says otherwise; angles are radians.
A value outside a routine's domain stops the program with a message and
its line, `paslang: sqrt domain at line 4`, rather than returning NaN;
the last column names the message. A result too big for a `Double` is
an infinity (`Exp(1000)` is `+Inf`), not a stop. There is no `Random`;
`pasrand` has random numbers ([§17](Clock-Chance-and-Order)).

`Sin`, `Cos`, `Exp`, `Ln` and `ArcTan` are computed as Go's `math` package
computes them (the core unit `pasmath`, P538): `Exp`, `Ln` and `ArcTan`
come within one unit in the last place of the correctly rounded value on
every argument tried (50,000 to 60,000 of each, against Python's `math`),
and so do `Sin` and `Cos` for an argument of magnitude below 2^29, about
5.4e8 (90,000 sines and 70,000 cosines tried below it). Past 2^29 the
reduction is
Go's Payne and Hanek, and a result near a zero of the function can be some
hundreds of units off (the worst seen is 1813). The series these
replaced were off by sixteen units or more for half of the sines and
cosines tried, by 701 units for `Exp(-689)`, by fifteen million for
`Ln(0.99994)`, and `Ln` of a number below 2.2e-308 stopped with
`ln domain`.

`Tan`, `Sinh`, `Cosh`, `Tanh`, `ArcSinh`, `ArcCosh`, `ArcTanh`, `LnXP1` and `Power` are Go's
algorithms too (P539: `tan.go`, `sinh.go`, `tanh.go`, `asinh.go`, `acosh.go`, `atanh.go`,
`log1p.go` and `pow.go`). `Tan`, `ArcSinh`, `ArcCosh`, `ArcTanh` and `LnXP1` give Go's bits; `Sinh`,
`Cosh`, `Tanh` and `Power` call `Exp`, and Go's `Exp` on amd64 is assembly, so they are within
a unit in the last place of Go's, and the bits of Go's on arm64. Each is within one unit of the
correctly rounded value on every argument tried (`Power`: within seven, as Go's is; `Tan` near
a pole of the tangent is off by what Go's is). What they replaced lost the digits of a small
argument: `Sinh(1e-10)` and `LnXP1(1e-10)` had eight digits right, `ArcTanh(1e-5)` ten, and
`Power(2, 0.5)` and its kin were off by up to 149 units. The arguments for which these stop
(`ArcCosh` below 1, `ArcTanh` of magnitude 1 or more, `LnXP1` of -1 or less, `Power` of a
base not above zero with an exponent that is not an integer) are the same, and
`Power(-0.0, 3)` is `-0.0`, as in Go.

| Routine | Gives | Stops on (message) |
|---|---|---|
| `Abs(x)`, `Sqr(x)` | the absolute value, the square: of an integer an `Integer`, which wraps (`Abs` of the lowest `Integer` is itself), of a real a real of its type | |
| `Sqrt(x)` | the square root; `Sqrt(-0)` is -0, of a NaN a NaN | below 0 (`sqrt domain`) |
| `Sin(x)`, `Cos(x)`, `Tan(x)` | sine, cosine, tangent; of an infinity or a NaN, a NaN (1.0.136; they gave 0.0) | |
| `Cot(x)`, `Sec(x)`, `Csc(x)` | 1/tan, 1/cos, 1/sin; an infinity where the divisor is 0 (`Cot(0)`, `Csc(0)`) | |
| `ArcSin(x)`, `ArcCos(x)` | in -π/2..π/2, in 0..π | outside -1..1 (`arcsin domain`, `arccos domain`) |
| `ArcTan(x)` | in -π/2..π/2 | |
| `ArcTan2(y, x)` | the angle of the point (x, y), in -π..π, in every quadrant; `ArcTan2(0, 0)` is 0 | |
| `ArcCot(x)` | π/2 - `ArcTan(x)` | |
| `ArcSec(x)`, `ArcCsc(x)` | `ArcCos(1/x)`, `ArcSin(1/x)` | \|x\| below 1 (`arcsec domain`, `arccsc domain`) |
| `Sinh(x)`, `Cosh(x)`, `Tanh(x)` | the hyperbolic functions; `Tanh` is ±1 from \|x\| ≥ 20 | |
| `ArcSinh(x)` | the inverse of `Sinh`, odd | |
| `ArcCosh(x)` | the inverse of `Cosh`, 0 or more | below 1 (`arccosh domain`) |
| `ArcTanh(x)` | the inverse of `Tanh` | outside -1 < x < 1 (`arctanh domain`) |
| `Ln(x)`, `Log10(x)`, `Log2(x)` | the logarithm to base e, 10, 2 | 0 or below (`ln domain`, `log domain`) |
| `LogN(base, x)` | the logarithm of `x` to `base` | a base or an `x` of 0 or below, a base of 1 (`log domain`) |
| `LnXP1(x)` | ln(1 + x), accurate for a small `x` | `1 + x` of 0 or below (`lnxp1 domain`) |
| `Exp(x)` | e to the `x` | |
| `Power(base, e)` | `base` to the `e`; `Power(x, 0)` is 1, `Power(0, -1)` +Inf, and a negative base with a whole exponent works (`Power(-2, 3)` is -8) | a negative base with an exponent that is not whole (`power domain`) |
| `Hypot(x, y)` | √(x² + y²) | |
| `Fma(a, b, c)` | `a * b + c` rounded once (IEEE 754-2008's fusedMultiplyAdd), where `a * b + c` rounds the product and then the sum: `Fma(0.1, 10, -1)` is 2⁻⁵⁴ and `0.1 * 10 - 1` is 0. Three `Single`s give a `Single`, anything else a `Double` (an integer converts). One instruction (`VFMADD213SD`, `FMADD`) where the processor has it, which is every arm64 and `-cpu v3` or more; under `-cpu base` the processor is tested at each call and Go's `math.FMA` arithmetic on integers stands in where it has no such instruction: the same bits | |
| `Ldexp(x, p)` | x × 2^p; `p` is an `Integer`, a real is a compile error | |
| `Poly(x, a)` | a[0] + a[1]·x + a[2]·x² + …, by Horner; `a` is an `array of Real` | |
| `Int(x)`, `Frac(x)` | the whole part toward zero, and the rest with x's sign: `Int(-2.75)` is -2.0, `Frac(-2.75)` -0.75 | |
| `Trunc(x)`, `Round(x)`, `Floor(x)`, `Ceil(x)` | an `Integer`: toward zero, to the nearest with a tie to even, toward -∞, toward +∞ | a NaN, an infinity or a value no `Integer` holds (`real out of integer range`, [§3](Values-and-Types)) |
| `Min(a, b)`, `Max(a, b)` | the smaller, the larger: of two integers an `Integer`, of two reals a real; an integer with a real is a compile error | |
| `Odd(n)` | a `Boolean`, the low bit of an integer; a real is a compile error | |
| `IsNan(x)`, `IsInfinite(x)` | a `Boolean`: x is a NaN; x is +Inf or -Inf | |
| `Pi` | π, written `Pi` or `Pi()`; a constant that takes the real type it meets, all 113 bits in a `Quad` | |

`Single` is IEEE binary32, 4 bytes, worked out in 32 bits like Go's
`float32`. A `Single` with a `Single` stays `Single`; with a `Double` it
widens, exactly, and the work is in `Double`. The type that is asked for
decides, as for integers: a `Single` variable, parameter or result wants
a `Single`. A `Double` becomes a `Single` only through `Single(x)`,
rounded to the nearest (a tie to even); `s := d` does not compile. A
constant rounds once, from its digits, and one out of `Single`'s range
is a compile error. `Abs`, `Sqr`, `Sqrt`, `Min` and `Max` of `Single`s
are `Single`s; the rest of the calculation set works in `Double`.

[`examples/single.paslang`](https://github.com/garacil/paslang/blob/main/examples/single.paslang):

```pascal
{ Single is IEEE binary32: worked out in 32 bits, widened exactly with a
  Double, and made from a Double only through Single(x). }
program single;

var
  s, t: Single;
  d: Double;

begin
  s := 0.1;                         { the nearest binary32 to 0.1 }
  d := 0.1;                         { the nearest binary64 }
  WriteLn(s:0:10, ' ', d:0:10);
  t := s * 3;                       { Single work, rounded to 32 bits }
  WriteLn(t:0:10);
  d := s;                           { widening is exact }
  WriteLn(d:0:12);
  s := Single(1 / 3);               { a Double becomes a Single only when written }
  WriteLn(s:0:10, ' ', SizeOf(s), ' ', SizeOf(d));
  WriteLn(Sqrt(s):0:8, ' ', Abs(-s):0:8);
end.
```

prints

```
0.1000000015 0.1000000000
0.3000000119
0.100000001490
0.3333333433 4 8
0.57735026 0.33333334
```

`Quad` is IEEE binary128: 16 bytes, a 113-bit significand (about 34
decimal digits) and an exponent from about 6.5e-4966 to 1.19e4932. No
machine paslang runs on has it in hardware, so it is worked out in
software, with integer instructions only: a `Quad` gives the same bits
on amd64 and arm64, and costs a call for each operation. A `Quad` meets
any number: an `Integer`, a `Double` and a `Single` widen to it exactly,
and the work is in `Quad`; a context that wants a `Quad` works its
expression out in `Quad` (`q := d * d` multiplies the two doubles as
Quads). A literal is read from its digits, rounded once, and `Pi` gives
all 113 bits. A `Quad` becomes a `Double` or a `Single` only through
`Double(q)` or `Single(q)`, rounded once, and an `Integer` only through
`Trunc`, `Round`, `Floor` or `Ceil`, which stop the program on a value no
`Integer` holds. `+`, `-`, `*`, `/`, the comparisons (a NaN is ordered
with nothing), `Abs`, `Sqr`, `Sqrt` (below 0 it stops), `Int`, `Frac`,
`Min`, `Max`, `Inc` and `Dec` take a `Quad`; the rest of the calculation
set does not, and says so: write `Double(q)` for it. `WriteLn`
prints a `Quad` exactly, with `q:w:d` for more decimals than six. A
named constant is worked out in `Quad` too, so `const Third = 1 / 3`
has all 113 bits when a `Quad` takes it, in its unit or in another; a
typed constant and a default value can be `Quad`; a `Quad` field lies on
16 bytes, as C's `_Float128` does, and gdb shows a `Quad` local by its
value. An operation is a call into `pasquad`: about 70 cycles for a
sum, 60 for a product, 200 for a quotient and 1,300 for a square root on
the machine they were measured on (1.0.122), where a `Double` takes a
few (docs/QUAD.md).

[`examples/quad.paslang`](https://github.com/garacil/paslang/blob/main/examples/quad.paslang):

```pascal
{ Quad is IEEE binary128: 113 bits of significand, about 34 digits, the
  same bits on every machine. A literal is read from its digits, a
  Double or an integer widens exactly, and a Quad becomes a Double only
  through Double(x). }
program quad;

var
  q, third: Quad;
  d: Double;

begin
  q := 0.1;                          { the nearest binary128 to 0.1 }
  d := 0.1;                          { the nearest binary64 }
  WriteLn(q:0:40);
  WriteLn(d:0:40);
  third := Quad(1) / 3;
  WriteLn(third:0:36);
  WriteLn(Sqrt(Quad(2)):0:34);
  WriteLn(Quad(Pi):0:34);            { Pi to all 113 bits }
  q := 9223372036854775807;
  WriteLn(q + 1:0:0);                { past Integer, still exact }
  d := Double(third);                { rounded once, to 53 bits }
  WriteLn(d:0:20);
  WriteLn(Trunc(third * 100), ' ', Round(Quad(2.5)), ' ', third < 0.34);
  WriteLn(SizeOf(Quad));
end.
```

prints

```
0.1000000000000000000000000000000000048148
0.1000000000000000055511151231257827021182
0.333333333333333333333333333333333317
1.4142135623730950488016887242096980
3.1415926535897932384626433832795028
9223372036854775808
0.33333333333333331483
33 2 1
16
```

---

_[The manual](Manual) · Chapter 15 of 22 · ← [14. Strings and hashing](Strings-and-Hashing) · [16. The core library and pasnet](Core-Library-and-Network) →_
