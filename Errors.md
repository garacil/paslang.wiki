# 9. Errors: raise, try, finally

_[The manual](Manual) · Chapter 9 of 20 · ← [8. Generics](Generics) · [10. Routines that run concurrently: pas, channels, select](Concurrency) →_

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
routine that raised it; in the main routine that ends the program. There
are no exception objects: `raise` carries no value. The idiom is to
record the reason in a field or a variable before raising and read it
in the handler.

[`examples/cleanup.paslang`](https://github.com/garacil/paslang/blob/main/examples/cleanup.paslang) releases what each frame holds as a raise
goes up through three frames:

```pascal
{ finally across frames: each frame releases what it holds, innermost
  first, as a raise goes up to its handler; a raise in an except part
  goes on to the next handler up; a store the raise cut short is not made. }
program cleanup;

var
  open: Integer;                    { resources held right now }
  reason: string;                   { why the last raise happened }
  n: Integer;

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
    begin
      reason := 'empty input';
      raise;                        { up through both finally parts }
    end;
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
    WriteLn('failed: ', reason, ', n still ', n);   { third: the handler }
  end;
  try
    try
      Load('');
    except
      WriteLn('inner handler');
      raise;                        { again: to the next handler up }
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
parts between. A `raise` that finds no handler in any frame of its
routine (a `pas` routine, or the main one) still runs the `finally`
parts of the frames it leaves, then ends the routine where it is
(`rt_raise` goes to `rt_goexit`), so a `wg.Done` in plain code after
the call is never reached, and one in a `finally` is. In the main
routine an uncaught `raise` ends the program: `paslang: uncaught raise
in the main routine` on the error output and exit status 1 (1.0.147;
before, the scheduler was left with nothing to run and said
`deadlock`). [`testdata/fatal/mainraise`](https://github.com/garacil/paslang/blob/main/testdata/fatal/mainraise.paslang) shows both.

## Classes and exceptions together

[`examples/bank.paslang`](https://github.com/garacil/paslang/blob/main/examples/bank.paslang) puts both to work: methods that raise, a
descendant that adds a rule before deferring to the inherited method,
a class that catches and counts, and a routine whose uncaught raise
ends only itself. In the main routine an uncaught `raise` ends the
program instead, with `paslang: uncaught raise in the main routine` on
the error output and exit status 1 (1.0.147):

```pascal
{ Classes and exceptions: a small bank.

  What the program does, step by step:
  1. Declares TAccount: an owner, a balance, and LastError, the reason
     of the last refused operation. raise carries no value in paslang,
     so a class records why it raised in a field before raising; the
     handler reads it.
  2. Declares TSavings, a TAccount that must keep a minimum balance. It
     overrides Withdraw and calls the inherited one when the rule holds.
  3. Declares TAudit, which applies operations to any account through
     the parent type and counts them: every attempt in a try/finally,
     every failure in a try/except.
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
  - TAccount.Create(AOwner, Start): sets the owner and the opening
    balance.
  - TAccount.Deposit(Amount): adds Amount; an amount below 1 sets
    LastError to bad amount and raises.
  - TAccount.Withdraw(Amount): virtual; takes Amount; more than the
    balance sets LastError to insufficient funds and raises.
  - TAccount.Balance: a property that reads the private balance.
  - TSavings.Create(AOwner, Start, AMinimum): the parent constructor,
    then the minimum.
  - TSavings.Withdraw(Amount): override; sets LastError to below
    minimum and raises when the balance would drop under the minimum,
    otherwise defers to the inherited Withdraw.
  - TAudit.Apply(Acc, Op, Amount): runs Deposit or Withdraw by Op, d
    or w, inside try/except; returns True when it went through. The
    finally part counts the attempt whether it raised or not.
  - Risky: raises with no except part; its finally calls wg.Done.
  - The main routine: steps 4 to 7. }
program bank;

type
  TAccount = class
    FOwner: string;
    FBalance: Integer;
    LastError: string;               { why the last operation raised }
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
    function Apply(Acc: TAccount; const Op: string; Amount: Integer): Boolean;
  end;

constructor TAccount.Create(const AOwner: string; Start: Integer);
begin
  FOwner := AOwner;
  FBalance := Start;
end;

procedure TAccount.Deposit(Amount: Integer);
begin
  if Amount < 1 then
  begin
    LastError := 'bad amount';
    raise;                           { unwinds to the nearest except }
  end;
  FBalance := FBalance + Amount;
end;

procedure TAccount.Withdraw(Amount: Integer);
begin
  if Amount > FBalance then
  begin
    LastError := 'insufficient funds';
    raise;
  end;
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
  begin
    LastError := 'below minimum';
    raise;
  end;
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
      Failures := Failures + 1;      { the raise from inside the method lands here }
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
    raise;                           { no except part in this routine }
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
      WriteLn(acc.FOwner, ' ', ops[i], ' ', amounts[i], ' refused: ', acc.LastError);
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

_[The manual](Manual) · Chapter 9 of 20 · ← [8. Generics](Generics) · [10. Routines that run concurrently: pas, channels, select](Concurrency) →_
