# 10. Routines that run concurrently: pas, channels, select

_[The manual](Manual) · Chapter 10 of 22 · ← [9. Errors: raise, try, finally](Errors) · [11. Maps](Maps-Trees-Heaps-and-the-Store) →_

[`examples/concurrent.paslang`](https://github.com/garacil/paslang/blob/main/examples/concurrent.paslang):

```pascal
{ Routines: pas starts one, channels carry values between them, select
  waits on several arms, Sleep parks. A routine is a G on the scheduler,
  not an OS thread; waiting parks it and the thread stays free. }
program concurrent;

var
  c, done: chan of Integer;
  total, x, k: Integer;

procedure Producer(N: Integer);
var
  i: Integer;
begin
  for i := 1 to N do
    Send(c, i);                     { parks until the value is taken }
  Send(done, 0);
end;

begin
  c := MakeChan();
  done := MakeChan();
  pas Producer(5);                  { runs concurrently with the main routine }
  total := 0;
  k := 0;
  while k < 5 do
  begin
    x := Recv(c);                   { parks until a value arrives }
    total := total + x;
    k := k + 1;
  end;
  x := Recv(done);
  WriteLn(total);                   { 15 }
  select                            { the ready arm runs, else the else }
    Recv(c, x): WriteLn('value');
  else
    WriteLn('empty');
  end;
  Sleep(1);                         { milliseconds; parks, the thread stays free }
  WriteLn('done');
end.
```

prints

```
15
empty
done
```

`pas` starts a routine: a G, scheduled by the runtime over OS threads,
at most one running Pascal code for each CPU the program may use ([§19](Runtime-Model)). What follows `pas` is a call as a
statement writes it (1.0.135): `pas Name(a, b, c)` with any number of
arguments of any type, `pas f` or `pas f(a)` of a routine value or a
closure, `pas obj.M(a)` of a method (a class's or an interface's),
`pas m(a)` of a method value, or `pas procedure begin ... end`. As in
Go, the routine value or the object and every argument are worked out
when `pas` runs, so what the starting routine changes afterwards, or the
next pass of its loop, does not reach the new one; the body of `pas
procedure begin ... end` is a closure and shares the variables it names
([§5](Routines)). A routine with a `var` parameter is refused, since the new
routine would point into a frame that goes on changing. Up to two
arguments of one word each (an integer, a pointer, an object) go
straight into the new routine's registers; anything else goes through a
closure the compiler makes, one heap cell an argument (a string or a
record went as its first word alone before 1.0.135). A channel, `chan of T` for
any `T` (a string, a record and an array travel as a copy the receiver
owns), is created with `MakeChan()`; `Send(c, v)` parks until a receiver takes the
value and `Recv(c)` parks until one arrives, so the channel is also the
synchronisation. `MakeChan(n)` (with `n` from 0 to 67108864, 2^26;
a constant outside is a compile error and a value outside stops the
program with `channel capacity N out of range at line 9`, 1.0.136, or
is an `ERangeError` where a `try` stands, [§19](Runtime-Model)) makes a
buffered channel, as Go's
`make(chan T, n)`: it keeps up to `n` values, a send parks only when the
buffer is full and a receive takes the oldest value first. `Close(c)`
ends a channel: a receive on a closed channel gives what its buffer
still holds, then the zero value at once. `select` tries its arms, `Recv(c, x):`
or `Send(c, v):`, runs the first one that is ready, and takes the `else`
when none is; without `else` it parks until one is. `Sleep(ms)` parks
the routine for that many milliseconds. `Yield` (also `Gosched`) lets
other routines run. `Goid` (also `GId`) is the number of the current
routine, 1 for the main one, and `NumGoroutine` (also `GCount`) counts
the live ones. When the main routine reaches its `end.`, the program
waits for every other routine to end and then exits with status 0.
When every routine is asleep and nothing can wake any of them, the
program stops instead of waiting for ever (1.0.139, as Go does):

```
paslang: all routines are asleep: deadlock
```

on standard error, exit status 1. That is a `Recv` or a `Send` nobody
will serve, a `wg.Wait` whose count never reaches zero, a mutex locked
twice, a `select` without `else` whose arms can never be ready, two
routines each waiting for the other, or, after the main routine has
ended, the routines left waiting on each other. A routine counts as
able to wake while a `Sleep` timer is pending, while it waits on a
socket, standard input or any descriptor (`WaitFd`, `WaitIo`, `WaitMs`,
pasnet), while it is in a system call, while another routine runs or
is in a queue to run, or while one is parked at a `Breakpoint` and
another still runs; a program whose routines are all at `Breakpoint`s
is dead, since only a routine can call `ContinueBreak`. `Halt(n)` ends
the program at once, whatever the other routines are doing ([§4](Control-Flow)).

Standard output and standard error each have a lock of their own: a
`WriteLn` from one routine never interleaves inside a `WriteLn` from
another to the same stream, and one stuck on a full standard output
does not hold a `WriteLn(ErrOutput, ...)`. A `Write` or `WriteLn` whose
text fits in 4096 bytes goes out in one write, so lines to both streams
on one pipe (`2>&1`) stay whole too; a longer one goes out in order, in
pieces.

The standard streams keep the flags the program was given. Their open
file descriptions are shared with the shell and the programs before and
after it, so the runtime never makes them nonblocking: a `ReadLn` or a
`WriteLn` on a blocking one waits in its system call, and on one that
came nonblocking it parks until the descriptor is ready; either way the
other routines and the collector go on, on one CPU too. The message of
a runtime error waits for room on a full standard error, as it would on
a blocking one.

When an operation on a channel parks, in one line each: a `Send` on a
channel made with `MakeChan()` parks until a receiver takes the value,
and on a channel made with `MakeChan(n)` only while its `n` places are
full; a `Recv` parks while there is nothing to take, that is no value
in the buffer, no sender parked on the channel and the channel open. A
send meets a receiver already parked on the channel directly, without
passing through the buffer, and a receive takes the oldest value of
the buffer before it serves a parked sender, so a buffered channel
never reorders what went through it. `Close(c)` wakes every receiver
parked on `c`, each with the zero value, and every sender parked on it,
whose send fails; what the buffer held stays to be read. A `Send` on a
closed channel, plain or as an arm of a `select`, found closed or
closed while it waited, is a failure of the sender (`paslang: send on
closed channel at line 9`), and so is a second `Close` (`paslang: close
of closed channel at line 9`): each stops the program, or is an
`EInvalidOpException` where a `try` stands ([§19](Runtime-Model)), as Go panics on both.
Before 1.2.389 a `Close` with a sender waiting stopped the program at
the close. A channel that was never made is `nil`, and a `Send`, a
`Recv`, a `Close` or an arm of a `select` on it is `paslang: nil
channel at line 9`, an `EAccessViolation` where a `try` stands (Go
parks for ever on a nil channel and panics on its close). The zero value
is the only sign of a closed
channel a receiver gets, so a stream that ends by a `Close` must not
carry the zero value as data: `pipeline` below sends job numbers from 1.

## Fan-in with select

[`examples/fanin.paslang`](https://github.com/garacil/paslang/blob/main/examples/fanin.paslang) joins two producers into one select loop over
channels made with `MakeChan()`, which have no buffer, then
shows the non-blocking form, a send arm, and a closed channel:

```pascal
{ Channels and select: two producers, one select loop, a late consumer.

  What the program does, step by step:
  1. Creates four channels with MakeChan. odds and evens carry numbers,
     done carries one signal per finished producer, back carries the
     answer of the consumer. These channels have no buffer: Send parks the
     sender until a receiver takes the value.
  2. Starts Producer(1) and Producer(2) with pas. The first sends the
     odd numbers 1, 3, 5, 7, 9 on odds; the second sends 2, 4, 6, 8, 10
     on evens. Each one sends 1 on done after its last number.
  3. The main routine loops on a select with three receive arms until
     both producers have signalled done. The select parks until one of
     the channels has a value and runs that arm; the sums are the same
     whatever the order in which the values arrive.
  4. Prints the sum of the odd numbers, the sum of the even numbers and
     how many values arrived.
  5. Shows the non-blocking select: with an else branch, a receive on a
     channel nobody sends to, and a send on a channel nobody reads,
     both take the else at once instead of parking.
  6. Starts Consumer with pas and hands it one value through a select
     with a send arm and no else, which parks until the consumer takes
     the value. Then reads the consumer's answer from back.
  7. Closes odds. A receive on a closed channel returns the zero value
     at once, which is how a reader learns that a stream has ended.

  Routines:
  - Producer(First): sends First, First + 2, First + 4, ... up to 10 on
    odds when the number is odd and on evens when it is even, each Send
    parking until the main routine receives, then sends 1 on done.
  - Consumer: receives one number from evens, doubles it and sends the
    result on back.
  - The main routine: steps 1 to 7 above.

  The output is the same on every run: the select loop stops only after
  both done signals, and a producer sends done only after its last
  number was received. }
program fanin;

var
  odds, evens, done, back: chan of Integer;

procedure Producer(First: Integer);
var
  i: Integer;
begin
  i := First;
  while i <= 10 do
  begin
    if Odd(i) then
      Send(odds, i)                { parks until the main routine receives }
    else
      Send(evens, i);
    i := i + 2;
  end;
  Send(done, 1);                   { every number of this producer was taken }
end;

procedure Consumer;
var
  v: Integer;
begin
  v := Recv(evens);                { parks until the main routine sends }
  Send(back, v * 2);
end;

var
  x, sumOdd, sumEven, received, finished: Integer;

begin
  odds := MakeChan();
  evens := MakeChan();
  done := MakeChan();
  back := MakeChan();
  pas Producer(1);
  pas Producer(2);
  sumOdd := 0;
  sumEven := 0;
  received := 0;
  finished := 0;
  while finished < 2 do
    select                         { parks until one arm is ready }
      Recv(odds, x):
        begin
          sumOdd := sumOdd + x;
          received := received + 1;
        end;
      Recv(evens, x):
        begin
          sumEven := sumEven + x;
          received := received + 1;
        end;
      Recv(done, x): finished := finished + 1;
    end;
  WriteLn('odd sum ', sumOdd, ' even sum ', sumEven, ' values ', received);
  select                           { nobody sends on odds now: else runs at once }
    Recv(odds, x): WriteLn('unexpected value ', x);
  else
    WriteLn('nothing to receive');
  end;
  select                           { nobody receives on evens: else runs at once }
    Send(evens, 99): WriteLn('unexpected hand-off');
  else
    WriteLn('nobody receiving');
  end;
  pas Consumer;
  select                           { no else: parks until the consumer takes 21 }
    Send(evens, 21): WriteLn('handed 21');
  end;
  x := Recv(back);
  WriteLn('consumer answered ', x);
  Close(odds);
  x := Recv(odds);                 { a closed channel gives the zero value }
  WriteLn('closed channel gives ', x);
end.
```

prints

```
odd sum 25 even sum 30 values 10
nothing to receive
nobody receiving
handed 21
consumer answered 42
closed channel gives 0
```

A `select` arm is `Recv(c, x): statement` or `Send(c, v): statement`;
the statement may be a `begin ... end` block. With an `else` the select
never parks: it runs the first ready arm or the `else`. Without one it
parks with a waiter on every channel at once and wakes for the first
one that pairs, whichever arm it is; exactly one arm fires. Two
routines may select on the same channels from opposite sides and still
meet. A select has at most 16 arms. A blocking select with a single
send arm is the way to hand a value to a routine that may not be
waiting yet.

## A timeout, and two arms ready at once

There is no timer arm: a timeout is a routine that sleeps and then
sends on a channel of its own, and a `select` with that channel in one
arm and the answer in another takes whichever comes first.
[`examples/timeout.paslang`](https://github.com/garacil/paslang/blob/main/examples/timeout.paslang):

```pascal
{ select with a timer: the arm that is ready first runs. Nobody sends
  on never, so the alarm arm wins; the server answers when asked, so a
  plain Recv then parks until its answer comes. When two arms are ready
  at once, the first one written runs. }
program timeout;

var
  never, ask, reply, alarm, a, b: chan of Integer;
  x: Integer;

procedure Timer(Ms: Integer);
begin
  Sleep(Ms);                       { parks; the thread serves other routines }
  Send(alarm, Ms);
end;

procedure Server;
var
  q: Integer;
begin
  q := Recv(ask);                  { parks until somebody asks }
  Send(reply, q * 2);
end;

begin
  never := MakeChan();
  ask := MakeChan();
  reply := MakeChan();
  alarm := MakeChan();
  pas Server;
  pas Timer(20);
  select                           { parks with a waiter on both channels }
    Recv(never, x): WriteLn('answer ', x);
    Recv(alarm, x): WriteLn('no answer in ', x, ' ms');
  end;
  Send(ask, 21);                   { the server wakes and answers }
  x := Recv(reply);
  WriteLn('answer ', x);           { answer 42 }
  a := MakeChan(1);
  b := MakeChan(1);
  Send(a, 1);                      { both buffers hold a value: both arms are ready }
  Send(b, 2);
  select
    Recv(a, x): WriteLn('a first, took ', x);   { the first arm written runs }
    Recv(b, x): WriteLn('b first, took ', x);
  end;
  Send(a, 1);
  select
    Recv(b, x): WriteLn('b first, took ', x);   { b first, took 2 }
    Recv(a, x): WriteLn('a first, took ', x);
  end;
  x := Recv(a);
  WriteLn('left in a: ', x);       { left in a: 1 }
end.
```

prints

```
no answer in 20 ms
answer 42
a first, took 1
b first, took 2
left in a: 1
```

The runtime tries the arms of a `select` in the order they are written
and runs the first one that is ready, so with `a` and `b` both holding
a value the arm written first fires every time; Go draws one of the
ready arms at random instead. A loop that must not starve its second
arm puts the rarer channel first, or drains the busier one with a
non-blocking select of its own. When no arm is ready and there is no
`else`, the runtime locks every channel of the select in a fixed
order, looks at each arm again under the locks, so a value that
arrived in between is not lost, queues one waiter on each channel and
parks; the first channel to pair claims the select with one compare
and swap, the other waiters are taken off their channels when the
routine wakes, and the arm that paired runs. A receive arm on a closed
channel is ready at once, with the zero value. The timer of the
example sends on a channel nobody else reads: a second `Timer` started
after the answer came would park at its `Send` for ever, and the
program's end would then wait for it (above) and stop with the deadlock
message. A timer whose select may not be there to receive sends on a
channel with a buffer, `MakeChan(1)`, and ends whatever happened.

## A worker pool

[`examples/pipeline.paslang`](https://github.com/garacil/paslang/blob/main/examples/pipeline.paslang) is the shape of most concurrent work: a
channel of jobs, a fixed number of routines taking from it, a channel
of results and a waitgroup ([§13](Sync)) that says when the workers are done.

```pascal
{ A worker pool: three routines take jobs from one channel and put their
  results on another; a waitgroup says when all of them have finished. }
program pipeline;

const
  Workers = 3;
  NJobs = 8;

type
  TResult = record
    Job, Sum: Integer;
  end;

var
  jobs: chan of Integer;
  results: chan of TResult;
  wg: waitgroup;
  sums: array[1..NJobs] of Integer;
  r: TResult;
  i: Integer;

function Work(N: Integer): Integer;   { the job: 1 + 4 + 9 + ... + N * N }
begin
  Result := N * (N + 1) * (2 * N + 1) div 6;
end;

procedure Worker;
var
  n: Integer;
  res: TResult;
begin
  n := Recv(jobs);                 { parks while the channel is empty }
  while n <> 0 do                  { 0: the channel was closed and drained }
  begin
    res.Job := n;
    res.Sum := Work(n);
    Send(results, res);            { a record travels as a copy }
    n := Recv(jobs);
  end;
  wg.Done;                         { one worker less to wait for }
end;

begin
  jobs := MakeChan(NJobs);         { room for every job: no Send below parks }
  results := MakeChan(NJobs);
  wg.Add(Workers);                 { three Done calls are expected }
  for i := 1 to Workers do
    pas Worker;
  for i := 1 to NJobs do
    Send(jobs, i);                 { into the buffer; the workers take them }
  Close(jobs);                     { drained, the channel then gives 0 }
  wg.Wait;                         { parks until the three workers called Done }
  for i := 1 to NJobs do           { every result is in the buffer now }
  begin
    r := Recv(results);
    sums[r.Job] := r.Sum;
  end;
  for i := 1 to NJobs do
    WriteLn(i, ' -> ', sums[i]);   { 1 -> 1, 2 -> 5, ... 8 -> 204 }
end.
```

prints

```
1 -> 1
2 -> 5
3 -> 14
4 -> 30
5 -> 55
6 -> 91
7 -> 140
8 -> 204
```

The jobs channel has room for every job, so the main routine hands out
all of them without parking, and closing it is the signal that there
is no more work: a receive on a closed channel gives what the buffer
still holds and then the zero value, which is why the loop of `Worker`
stops at 0 and why a job is never numbered 0. A worker sends its last
result before it calls `Done`, so when `wg.Wait` returns every result
is in the buffer of `results`, and the main routine takes them out
without parking. They come out in the order the workers finished,
which is not the order of the jobs and differs from run to run; the
array indexed by job number puts them back in order, which is what
makes the output the same on every machine. The buffer of `results`
is not decoration: with `MakeChan()` the first worker to finish a job
would park at `Send` until the main routine received, the main routine
is parked at `wg.Wait`, and the program stops with `paslang: all
routines are asleep: deadlock`. A results channel without a buffer
needs a routine that receives while the workers run.

---

_[The manual](Manual) · Chapter 10 of 22 · ← [9. Errors: raise, try, finally](Errors) · [11. Maps](Maps-Trees-Heaps-and-the-Store) →_
