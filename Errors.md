# 9. Errors: raise, try, finally

_[The manual](Manual) · Chapter 9 of 22 · ← [8. Generics](Generics) · [10. Routines that run concurrently: pas, channels, select](Concurrency) →_

[`examples/errors.paslang`](https://github.com/garacil/paslang/blob/main/examples/errors.paslang):

```pascal
{ Errors: raise, try except, try finally. A finally part runs on every
  way out of its block, including exit and an exception on its way up. }
program errors;

procedure Risky(Fail: Boolean);
begin
  try
    WriteLn('start');
    if Fail then
      raise;                      { unwinds to the nearest except }
    WriteLn('no failure');
  finally
    WriteLn('cleanup');           { runs either way }
  end;
  WriteLn('after');
end;

procedure Early;
begin
  try
    Exit;                         { leaves the routine }
  finally
    WriteLn('finally on exit');   { still runs }
  end;
end;

begin
  try
    Risky(True);
  except
    WriteLn('caught');
  end;
  Risky(False);
  Early;
end.
```

prints

```
start
cleanup
caught
start
no failure
cleanup
after
finally on exit
```

`raise` unwinds the current routine to the nearest `except` part, running
every `finally` on the way. A `finally` also runs when its block is left
with `exit`, `break` or `continue`. An exception with no handler ends the
routine that raised it; in the main routine that ends the program.
`raise` alone, as here, raises no object; `raise X` raises an object of
a class, which the handler reads (below).

[`examples/cleanup.paslang`](https://github.com/garacil/paslang/blob/main/examples/cleanup.paslang) releases what each frame holds as a raise
goes up through three frames:

```pascal
{ finally across frames: each frame releases what it holds, innermost
  first, as a raise goes up to its handler; raise; in an except part
  hands the object on to the next handler up; a store the raise cut
  short is not made. }
program cleanup;

type
  ELoad = class                     { what a failed load raises }
    Reason: string;
    constructor Create(const AReason: string);
  end;

var
  open: Integer;                    { resources held right now }
  n: Integer;

constructor ELoad.Create(const AReason: string);
begin
  Reason := AReason;
end;

procedure Track(const What: string; Delta: Integer);
begin
  open := open + Delta;
  WriteLn(What, ', ', open, ' open');
end;

function Parse(const S: string): Integer;
begin
  Track('open parser', 1);
  try
    if S = '' then
      raise ELoad.Create('empty input');   { up through both finally parts }
    Result := Length(S);
  finally
    Track('close parser', -1);      { first }
  end;
end;

function Load(const S: string): Integer;
begin
  Track('open file', 1);
  try
    Result := Parse(S) * 10;        { when Parse raises: no * 10, no store }
  finally
    Track('close file', -1);        { second }
  end;
end;

begin
  try
    n := Load('abc');
    WriteLn('loaded ', n);          { 30 }
    n := Load('');                  { raises two frames down: n is not stored }
  except
    on E: ELoad do
      WriteLn('failed: ', E.Reason, ', n still ', n);   { third: the handler }
  end;
  try
    try
      Load('');
    except
      WriteLn('inner handler');
      raise;                        { the same object: to the next handler up }
    end;
  except
    WriteLn('outer handler');
  end;
end.
```

prints

```
open file, 1 open
open parser, 2 open
close parser, 1 open
close file, 0 open
loaded 30
open file, 1 open
open parser, 2 open
close parser, 1 open
close file, 0 open
failed: empty input, n still 30
open file, 1 open
open parser, 2 open
close parser, 1 open
close file, 0 open
inner handler
outer handler
```

The order is fixed: each `finally` runs as its frame is left, innermost
first, and the `except` part runs last, in the frame that has it; a
`raise` crosses any number of frames without a handler. What the
`raise` cut short stays undone: `Load('')` was to store `Parse(S) * 10`
in `Result` and the main routine `n := Load('')`, and neither store was
made, so `n` keeps its 30; a function that raises gives no value back.
A `raise` in an `except` part is a raise like any other: it leaves that
handler and goes on to the next `except` up, running the `finally`
parts between; `raise;` there hands on the object the handler took. A
`raise` that finds no handler in any frame of its
routine (a `pas` routine, or the main one) still runs the `finally`
parts of the frames it leaves, then ends the routine where it is
(`rt_raise` goes to `rt_goexit`), so a `wg.Done` in plain code after
the call is never reached, and one in a `finally` is. In the main
routine an uncaught `raise` ends the program: `paslang: uncaught raise
in the main routine` on the error output and exit status 1 (1.0.147;
before, the scheduler was left with nothing to run and said
`deadlock`). [`testdata/fatal/mainraise`](https://github.com/garacil/paslang/blob/main/testdata/fatal/mainraise.paslang) shows both. When the raise
carried an object, the line goes on with what the object's `ToString`
says, its class's name unless the class says more:
`paslang: uncaught raise in the main routine: EOops`
([`testdata/fatal/raiseobj`](https://github.com/garacil/paslang/blob/main/testdata/fatal/raiseobj.paslang), 1.1.3). The line ends with where the raise
was (1.2.382, P578), as a failure of the runtime says its place:
`paslang: uncaught raise in the main routine: EOops, raised at line 30`,
and `raised at line 43 of unit RaiseU` when the raise is in a unit's
code. The place is the one the routine keeps for `ExceptAddr`: a
`raise;` in a handler, a handler of another class that lets the object
by and the `finally` parts on the way leave it the first raise's, and
`raise X at A` sets it to `A` ([`testdata/units/raiseun`](https://github.com/garacil/paslang/blob/main/testdata/units/raiseun.paslang)).

Then come the calls that led to the raise, a line each (1.2.383, P579):

```
paslang: uncaught raise in the main routine: EDeep, raised at line 33 of unit CallV
  called at line 29 of unit CallU
  called at line 49
```

They are the calls still on the stack when the program ends. With no
`try` on the way that is every call down to the raise. Where `finally`
parts, or a handler that let the object by, have run, the frames below
the outermost of them are gone, and the calls are those of its routine
upward: in a program with no `try` of its own, the program's call into
the library that raised and the calls above it. Sixteen are said at
most, then `  ...`; the runtime's own code is passed by, and so is a
routine put in line, which has no call. Nothing is kept when an object
is raised, so a raise that is taken costs what it did
([`testdata/units/callun`](https://github.com/garacil/paslang/blob/main/testdata/units/callun.paslang), and `callbad` for a frame that is none).

A failure of the runtime (an index out of range, a division by zero and
the others of [§19](Runtime-Model)) is raised the same way when SysUtils is in the program
and a `try` is on the routine's way (1.2.378), as an object of
`ERangeError`, `EDivByZero` and their kin; unlike a `raise` of the
program's, one that no handler takes ends the program from any routine,
with the runtime's line ([`testdata/fatal/faultpas`](https://github.com/garacil/paslang/blob/main/testdata/fatal/faultpas.paslang)).

## Exception objects

`raise X` raises the object `X`, of any class (1.1.3). An `except`
part with `on` handlers runs the first one whose class the object is
or descends from:

[`examples/excobjects.paslang`](https://github.com/garacil/paslang/blob/main/examples/excobjects.paslang):

```pascal
{ Exception objects: raise carries an object of any class; an except
  part runs the first on handler whose class the object is or descends
  from, with a name for the object in that handler alone; raise; in a
  handler hands the same object on to the next handler out. }
program excobjects;

type
  EParse = class                        { any class can be raised }
    Line: Integer;
    Text: string;
    constructor Create(ALine: Integer; const AText: string);
  end;

  EEmpty = class(EParse)                { a kind of EParse }
  end;

var
  total: Integer;

constructor EParse.Create(ALine: Integer; const AText: string);
begin
  Line := ALine;
  Text := AText;
end;

function Digits(const S: string; Line: Integer): Integer;
var
  i: Integer;
begin
  if S = '' then
    raise EEmpty.Create(Line, 'empty line');
  Result := 0;
  for i := 1 to Length(S) do
  begin
    if (S[i] < '0') or (S[i] > '9') then
      raise EParse.Create(Line, 'not a digit: ' + S[i]);
    Result := Result * 10 + Ord(S[i]) - Ord('0');
  end;
end;

procedure Add(const S: string; Line: Integer);
begin
  try
    total := total + Digits(S, Line);   { no store when Digits raises }
  except
    on E: EEmpty do                     { the first handler that fits runs }
      WriteLn('line ', E.Line, ' skipped: ', E.Text);
    on E: EParse do
    begin
      WriteLn('line ', E.Line, ' refused: ', E.Text);
      if E.Line > 4 then
        raise;                          { the same object, to the handler out }
    end;
  end;
end;

begin
  total := 0;
  try
    Add('12', 1);
    Add('', 2);
    Add('7x', 3);
    Add('30', 4);
    Add('9z', 5);
    Add('100', 6);                      { not reached }
  except
    on E: EParse do
      WriteLn('stopped at line ', E.Line, ' by ', E.ClassName);
  else
    WriteLn('not an EParse');           { any other object, or none }
  end;
  WriteLn('total ', total);
end.
```

prints

```
line 2 skipped: empty line
line 3 refused: not a digit: x
line 5 refused: not a digit: z
stopped at line 5 by EParse
total 42
```

- `on E: T do statement` takes an object of class `T` or of a class
  that descends from it; `E` is a variable of type `T` that holds the
  object, seen by that handler's statement alone (it hides a variable
  of the routine with that name). `on T do statement` takes it without
  a name. Handlers are separated by `;` and tried in order, so a
  descendant's handler goes before its parent's.
- `else` and statements after the last handler run when none takes the
  object, and when the raise carried none. With no `else`, the raise
  goes on to the next `except` out, running the `finally` parts
  between: the handlers of an `except` part choose what they take.
- An `except` part with no `on` takes every raise, object or not.
- `raise;` anywhere inside an `except` part raises the object that
  part took again (outside one, it raises no object). `raise E` raises
  the object itself again too: the object is not freed when a handler
  ends, and a handler may keep it; the collector takes it back when
  nothing points to it.
- `raise X at A` says where the object was raised, `A` a pointer; with
  no `at`, it is the address the raising call returns to.
- The object belongs to the routine that raised it: a routine started
  with `pas` raises and handles its own, whatever the others do. It is
  held in the routine's record while a handler runs; when an `except`
  part ends, by its end, `exit`, `break` or `continue`, the routine
  holds again the object it held before the `try`, so `raise;` in an
  outer handler hands on that handler's object, and a `finally` part
  that handled a raise of its own lets the first one go on.

What it costs: `raise` is two stores and a jump to the handler; a
handler's test is `is`, a walk up the object's parents to the class
named; nothing is copied and nothing is allocated but the object.

## Classes and exceptions together

[`examples/bank.paslang`](https://github.com/garacil/paslang/blob/main/examples/bank.paslang) puts both to work: methods that raise an
exception object, a descendant that adds a rule before deferring to
the inherited method,
a class that catches and counts, and a routine whose uncaught raise
ends only itself. In the main routine an uncaught `raise` ends the
program instead, with `paslang: uncaught raise in the main routine` on
the error output and exit status 1 (1.0.147):

```pascal
{ Classes and exceptions: a small bank.

  What the program does, step by step:
  1. Declares EBank, the object a refused operation raises: its Reason
     says why, and the handler that takes it reads it.
  2. Declares TAccount, an owner and a balance, and TSavings, a
     TAccount that must keep a minimum balance. TSavings overrides
     Withdraw and calls the inherited one when the rule holds.
  3. Declares TAudit, which applies operations to any account through
     the parent type and counts them: every attempt in a try/finally,
     every failure in a try/except, whose handler keeps the reason.
  4. Creates one account of each class through their constructors,
     applies six operations (deposits, withdrawals, one bad amount, one
     that breaks the minimum, one with no funds) and prints, for each,
     whether it went through and, if not, why.
  5. Shows is and as: the audit asks whether an account is a TSavings
     to print its minimum.
  6. Starts a routine with pas that raises with no handler: the raise
     runs the routine's finally part and ends only that routine; the
     main routine goes on. The waitgroup shows the finally ran.
  7. Prints the audit totals and the final balances.

  Routines:
  - EBank.Create(AReason): the reason.
  - TAccount.Create(AOwner, Start): sets the owner and the opening
    balance.
  - TAccount.Deposit(Amount): adds Amount; an amount below 1 raises an
    EBank that says bad amount.
  - TAccount.Withdraw(Amount): virtual; takes Amount; more than the
    balance raises an EBank that says insufficient funds.
  - TAccount.Balance: a property that reads the private balance.
  - TSavings.Create(AOwner, Start, AMinimum): the parent constructor,
    then the minimum.
  - TSavings.Withdraw(Amount): override; raises an EBank that says
    below minimum when the balance would drop under the minimum,
    otherwise defers to the inherited Withdraw.
  - TAudit.Apply(Acc, Op, Amount): runs Deposit or Withdraw by Op, d
    or w, inside try/except; returns True when it went through, else
    keeps the EBank's reason in LastReason. The finally part counts
    the attempt whether it raised or not.
  - Risky: raises with no except part; its finally calls wg.Done.
  - The main routine: steps 4 to 7. }
program bank;

type
  EBank = class                      { what a refused operation raises }
    Reason: string;
    constructor Create(const AReason: string);
  end;

  TAccount = class
    FOwner: string;
    FBalance: Integer;
    constructor Create(const AOwner: string; Start: Integer);
    procedure Deposit(Amount: Integer);
    procedure Withdraw(Amount: Integer); virtual;
    property Balance: Integer read FBalance;
  end;

  TSavings = class(TAccount)
    FMinimum: Integer;
    constructor Create(const AOwner: string; Start, AMinimum: Integer);
    procedure Withdraw(Amount: Integer); override;
  end;

  TAudit = class
    Attempts: Integer;
    Failures: Integer;
    LastReason: string;              { why the last refused operation was }
    function Apply(Acc: TAccount; const Op: string; Amount: Integer): Boolean;
  end;

constructor EBank.Create(const AReason: string);
begin
  Reason := AReason;
end;

constructor TAccount.Create(const AOwner: string; Start: Integer);
begin
  FOwner := AOwner;
  FBalance := Start;
end;

procedure TAccount.Deposit(Amount: Integer);
begin
  if Amount < 1 then
    raise EBank.Create('bad amount'); { unwinds to the nearest except }
  FBalance := FBalance + Amount;
end;

procedure TAccount.Withdraw(Amount: Integer);
begin
  if Amount > FBalance then
    raise EBank.Create('insufficient funds');
  FBalance := FBalance - Amount;
end;

constructor TSavings.Create(const AOwner: string; Start, AMinimum: Integer);
begin
  inherited Create(AOwner, Start);   { the parent constructor first }
  FMinimum := AMinimum;
end;

procedure TSavings.Withdraw(Amount: Integer);
begin
  if FBalance - Amount < FMinimum then
    raise EBank.Create('below minimum');
  inherited Withdraw(Amount);        { the parent's checks and the update }
end;

function TAudit.Apply(Acc: TAccount; const Op: string; Amount: Integer): Boolean;
begin
  Result := False;
  try
    try
      if Op = 'd' then
        Acc.Deposit(Amount)
      else
        Acc.Withdraw(Amount);        { the override runs for a TSavings }
      Result := True;
    except
      on E: EBank do                 { the raise from inside the method lands here }
      begin
        Failures := Failures + 1;
        LastReason := E.Reason;
      end;
    end;
  finally
    Attempts := Attempts + 1;        { counted either way }
  end;
end;

var
  wg: waitgroup;

procedure Risky;
begin
  try
    raise EBank.Create('risky');     { no except part in this routine }
  finally
    wg.Done;                         { still runs on the way out }
  end;
  WriteLn('never printed');          { the routine ended at the raise }
end;

var
  plain: TAccount;
  saving: TSavings;
  audit: TAudit;
  acc: TAccount;
  ops: array[0..5] of string;
  amounts: array[0..5] of Integer;
  i: Integer;

begin
  plain := TAccount.Create('ana', 100);
  saving := TSavings.Create('bo', 500, 200);
  audit := TAudit.Create;            { a class with no constructor of its own }
  ops[0] := 'd'; amounts[0] := 50;   { ana: 150 }
  ops[1] := 'w'; amounts[1] := 120;  { ana: 30 }
  ops[2] := 'w'; amounts[2] := 40;   { ana: insufficient funds }
  ops[3] := 'd'; amounts[3] := 0;    { ana: bad amount }
  ops[4] := 'w'; amounts[4] := 250;  { bo: 250 }
  ops[5] := 'w'; amounts[5] := 100;  { bo: below minimum }
  for i := 0 to 5 do
  begin
    if i < 4 then
      acc := plain
    else
      acc := saving;                 { a TSavings fits the parent type }
    if audit.Apply(acc, ops[i], amounts[i]) then
      WriteLn(acc.FOwner, ' ', ops[i], ' ', amounts[i], ' ok, balance ', acc.Balance)
    else
      WriteLn(acc.FOwner, ' ', ops[i], ' ', amounts[i], ' refused: ', audit.LastReason);
  end;
  if saving is TSavings then         { is asks the class at run time }
    WriteLn('minimum of ', saving.FOwner, ' is ', (saving as TSavings).FMinimum);
  wg.Add(1);
  pas Risky;                         { its raise ends only that routine }
  wg.Wait;
  WriteLn('risky ended, main goes on');
  WriteLn(audit.Attempts, ' attempts, ', audit.Failures, ' failures');
  WriteLn(plain.Balance, ' ', saving.Balance);
end.
```

prints

```
ana d 50 ok, balance 150
ana w 120 ok, balance 30
ana w 40 refused: insufficient funds
ana d 0 refused: bad amount
bo w 250 ok, balance 250
bo w 100 refused: below minimum
minimum of bo is 200
risky ended, main goes on
6 attempts, 3 failures
30 250
```

---

_[The manual](Manual) · Chapter 9 of 22 · ← [8. Generics](Generics) · [10. Routines that run concurrently: pas, channels, select](Concurrency) →_
