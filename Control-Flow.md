# 4. Control flow

_[The manual](Manual) · Chapter 4 of 21 · ← [3. Values and types](Values-and-Types) · [5. Routines](Routines) →_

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
loop wrote over the address it holds). A `for` whose body calls nothing and holds no other
loop checks for preemption once every 1024 passes, not at each one.
A `for` of a constant count of four passes or fewer with a small body
that neither changes its counter nor takes its address is written out
once per pass with the pass's value in the counter's place, then the
counter is set to the limit as the loop would leave it (1.1.1, [§5](Routines) on
`-inline`; `-inline 0` keeps the loop).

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
On `Currency` they use checked decimal arithmetic ([§17](SysUtils)). Their destination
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

_[The manual](Manual) · Chapter 4 of 21 · ← [3. Values and types](Values-and-Types) · [5. Routines](Routines) →_
