# 4. Control flow

_[The manual](Manual) · Chapter 4 of 22 · ← [3. Values and types](Values-and-Types) · [5. Routines](Routines) →_

[`examples/control.paslang`](https://github.com/garacil/paslang/blob/main/examples/control.paslang):

```pascal
{ Every structured statement: if, case, while, repeat, for, for in,
  break and continue. }
program control;

type
  TDay = (Mon, Tue, Wed, Thu, Fri, Sat, Sun);   { an enumeration }
  TDays = set of TDay;

var
  i, n: Integer;
  d: TDay;
  s: string;
  r: Rune;
  weekend: TDays;

begin
  n := 0;
  for i := 1 to 10 do            { 1..10, inclusive }
    n := n + i;
  WriteLn(n);                    { 55 }
  for i := 3 downto 1 do
    Write(' ', i);               { Write stays on the line }
  WriteLn('');                   {  3 2 1 }
  i := 0;
  while i < 3 do                 { tested before each turn }
    i := i + 1;
  repeat                         { tested after each turn }
    i := i - 1;
  until i = 0;
  WriteLn(i);                    { 0 }
  d := Sat;
  case d of                      { case on an ordinal; else is allowed }
    Mon, Tue, Wed, Thu, Fri: WriteLn('work');
    Sat, Sun: WriteLn('rest');
  end;
  weekend := [Sat, Sun];         { a set of enumeration values }
  if d in weekend then           { in tests a set }
    WriteLn('weekend')
  else
    WriteLn('weekday');
  s := 'año';
  n := 0;
  for r in s do                  { for in over a string walks Unicode scalars }
    n := n + 1;
  WriteLn(n);                    { 3 }
  for i := 1 to 10 do
  begin
    if i = 2 then
      Continue;                  { skip the rest of this turn }
    if i = 5 then
      Break;                     { leave the loop }
    Write(' ', i);
  end;
  WriteLn('');                   {  1 3 4 }
end.
```

prints

```
55
 3 2 1
0
rest
weekend
3
 1 3 4
```

The statements are: assignment, `begin ... end`, `if ... then ... else`,
`case ... of ... else ... end`, `while ... do`, `repeat ... until`,
`for i := a to b do`, `for i := b downto a do`, `for x in s do` over a
string (Unicode scalars, into a `Rune` or an `Integer`), a slice or a
static array (its elements in order, 1.0.134), a set (its members), a
map (its keys, or `for k, v in m do` for keys and values) or a tree
(its keys in order, `for k, v in t do` too; [§11](Maps-Trees-Heaps-and-the-Store)), `with r do`, `break`,
`continue`, `exit`, `Halt(n)`, `try`, `raise`, `pas`, `send`, `recv`,
`close`, `select`, `lock` and `once`, and the empty statement
(`if done then ;`). A `for` works out its limit once, before the first
pass: a body that changes the variables of the limit does not change
the loop. The counter stops on the limit and never passes it, so
`for i := 1 to High(Integer)` ends; after a loop that ran to its end
the counter holds the limit, and a loop that does not run leaves it as
it was, as in FPC. The counter may be a `var` parameter or a variable
a closure shares, and so may the variable of `for x in` (1.0.135; the
loop wrote over the address it holds). In ordinary compiled code the
scheduler can interrupt the routine by signal ([§19](Runtime-Model)).
A simple counted loop compares the counter directly
with the saved limit before stepping. This allows either endpoint to be
the extreme value of its type.

The compiler recognizes an integer reduction when the only statement in
the loop combines an accumulator with the counter or one array
element. For example, `for i := a to b do x := x xor i` can use just the
two endpoints. The XOR from zero through `n` repeats the pattern `n`,
`1`, `n + 1`, `0` according to the low two bits of `n`. Combining two
such results cancels the values outside the interval. Integer addition,
`and` and `or` also have exact formulas. In a routine that the scheduler
can interrupt by signal, the cost of these reductions is independent
of the number of counter values.

For these endpoint formulas, the counter and accumulator can be
distinct globals of a program or a unit. The compiler evaluates the
limit first and the starting value second. It writes the final values
only if the range is nonempty. If the body calls a routine, that
routine sees the current counter and the loop respects any change it
makes. Use synchronization to share a global with another pasroutine.
An unsynchronized reader cannot rely on seeing intermediate values.

For `for i := a to b do x := x + data[i]`, the compiler can read several
integers at once after proving the range safe. It combines four independent
vectors, then any remaining complete vectors and finally the individual
elements left over. The same applies to `xor`, `and` and `or`. The target
selected by `-cpu` determines the vector width. On amd64 the compiler
uses SSE2 or AVX2, and on arm64 it uses NEON. Integer sums wrap at the
accumulator's width. A sum that widens each element or adds floating-point
values keeps its original order.

Both forms support `to` and `downto`. An empty range leaves the counter
and accumulator unchanged. A completed loop leaves the counter at the
limit. If the range check fails, the scalar loop reports the first invalid
index in traversal order. The compiler skips these transformations with
`-debug` or `-checkptr`, or when an alias could observe intermediate writes.

The compiler can split an innermost `for` into groups of up to 1,024
iterations to check array bounds at both ends or to process a safe
range of a pointer walk together. Routines that require cooperative
preemption, including those with inline assembly, keep their scheduler
checks. A counted `while` or `repeat` can also use groups to evaluate
an invariant expression less often. A simple variable or a constant
that fits in the comparison needs no such calculation. The remaining
conditions still run in source order with the usual short circuit.

For general loops, the compiler can keep a local variable in a
register. It can do the same for a program global in the main block
when no routine names it and nobody takes its address. A variable in
a callee-saved register (`rbx`, `r12`, `r13` and `r15` on amd64, `x19`
to `x26` on arm64) can stay there across a call unless the statement
assigns it. The compiler saves other modified values before a call
and reloads them afterwards.
A `try` keeps those registers too, so a routine that catches a raise
from one of the routines it calls still returns them as its caller
left them. A loop of integer arithmetic alone lends one more register, `r8`,
and one whose expressions need the pool's first register alone (an
operation takes a variable or a constant as its right side) lends `rdi`
too (1.2.344, P230): the mixer of [`scripts/bench/b10rot`](https://github.com/garacil/paslang/blob/main/scripts/bench/b10rot.paslang), eight live
values, keeps all of them in registers. A routine's straight code keeps
its variables in registers
the same way (1.1.285, P396), its statements that call left as they
are: a variable takes a register where its uses outweigh what the
register costs the run of statements, its load at the start where a
path may read it first and its stores where a call or what comes after
reads it, and an arm of an `if` or a `case` that calls, raises or
halts counts as less likely to run, as Go's `likelyadjust` ranks a
branch. A `Move` is no call there: its copy keeps every register a
loop or a run keeps a variable in. A local that every path writes
before anything reads it, a `try`'s handler and its `finally` part
among the readers, is not zeroed at the routine's start, and two such
locals whose lives do not meet share one slot, so one register: the
hidden variables of the bodies put in place (P378) and, in a routine
with no call and more than eight variables of its own, those (1.2.343,
P510). A word field
of an object a register holds, of a record in such an object too, and
`Pointer(S)` of a string field of one are one load at an offset from
that register (1.1.287, P397): on amd64 `+`, `*`, `and`, `or` and `xor`
take it as their operand where it lies and a comparison as its right
side, and nothing is pushed to keep the other side while it is
loaded; a constant shifted by a count, `Int64(1) shl n`, is loaded
after the count. An element of a dynamic array or a string such a field
holds, or a global or a local on amd64, indexed by a constant or a
variable, is reached with nothing pushed (1.1.295, P398): the index is
compared with the length where it lies and the pointer is loaded after
it; only a `var` parameter's descriptor, which may be nil, is tested.
`Move(a, b, n)` whose arguments call nothing puts each straight into the
register its copy takes it in (1.1.296, P399): a variable, a fixed
place's address, `p^`, `p[i]` of a pointer and an index in registers, a
field of an object, each in one or two loads, and one argument that is
none of these worked out first, so nothing is pushed. A statement whose
expression calls a function that returns a word keeps the rest of it in
the region too (1.1.298, P400): the call goes first into a hidden
variable, `c := Twice(a) + b` as `h := Twice(a); c := h + b`, when it is
a call of a routine of the program's whose arguments are variables,
constants and addresses but one, the operands before it are ones no
call can change and nothing in them can stop the program (constants,
the routine's own variables whose address is not taken and that no
nested routine names, arithmetic with no division but by a constant),
and what is left calls nothing else; the rest is a statement of the
region. A call alone of a routine of the program's, its arguments variables,
constants, addresses of variables and one other worked out with no
call, takes them straight from the registers that hold them (four at
most on amd64, eight on arm64) and leaves its value in its variable's
register: only what the call takes is stored before it and loaded
after it. A division by a variable that comes before a call keeps the
call after it, in a body put in place too.
A `for` of a constant count of four passes or fewer with a small body
that neither changes its counter nor takes its address is written out
once per pass with the pass's value in the counter's place, then the
counter is set to the limit as the loop would leave it (1.1.1, [§5](Routines) on
`-inline`; `-inline 0` keeps the loop).
An `if` whose arms only assign an integer, a pointer or a class
reference of 64 bits is a compare and a conditional select, `cmov` on
amd64 and `csel`, `csinc` or `cinc` on arm64, with no branch for the
data to mispredict, as Go's branchelim makes it (1.1.159, P307): the
arm of an `if` without `else` at most two adds, subs, ands, ors or
xors of variables and constants, each arm of one with `else` one, or
the value the condition compares, so `if x < lo then lo := x`, `if x
= k then Inc(n)` and `if a[i] > m then m := a[i]` take no branch. The
branch stays for a variable kept in memory that another routine or
thread could see (a global, one whose address is taken, one a nested
routine reads) and for a pointer or an index that a load then uses,
whose load a branch lets start before the compare.

A `case` label is a constant, a range `'a'..'z'` or a list of them
(`1, 3, 10..19:`); on a string the labels are strings and the whole
string is compared. Two labels that meet are a compile error.

`Write` prints without a newline, `WriteLn` with one, and
`WriteLn(ErrOutput, ...)` writes to standard error. `x:w` pads any value
to `w` columns on the left, and `x:w:d` prints a real with exactly `d`
decimals: `WriteLn(i:5, ' ', x:10:3, ' ', s:8)`; `w` and `d` are any
integer expressions, `x:0:0` rounds to a whole number. `ReadLn(s)` reads a
line into a string. `Inc(v)`, `Inc(v, n)`, `Dec(v)`, `Dec(v, n)` count;
on a real they add or take away the step, `1.0` unless one is given.
On `Currency` they use checked decimal arithmetic ([§18](SysUtils)). Their destination
is bound once as for compound assignment, including a calling index.

`Exit` leaves the current routine, running the `finally` parts on the
way; in a function `Exit(v)` is `Result := v` and then `Exit`. `Halt(n)`
ends the whole program at once with exit status `n`, from any routine,
and plain `Halt` is `Halt(0)`: the other routines are not waited for,
and no `finally` part and no unit's `finalization` runs (what `Write`
printed is already out). A program whose main routine reaches its `end.`
waits for its other routines and exits with 0 ([§10](Concurrency)).

`ParamCount` is the number of arguments the program was started with,
and `ParamStr(i)` the `i`-th of them as a string, `ParamStr(0)` the
program as it was named on the command line. An `i` outside
`0..ParamCount` gives the empty string (1.0.136; the program stopped
with `nil pointer dereference`).

---

_[The manual](Manual) · Chapter 4 of 22 · ← [3. Values and types](Values-and-Types) · [5. Routines](Routines) →_
