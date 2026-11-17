# 13. Sync: mutex, rwmutex, waitgroup, cond, once

_[The manual](Manual) · Chapter 13 of 22 · ← [12. JSON](JSON) · [14. Strings and hashing](Strings-and-Hashing) →_

[`examples/sync.paslang`](https://github.com/garacil/paslang/blob/main/examples/sync.paslang):

```pascal
{ Sync: a mutex with lock, a waitgroup, once, an rwmutex and a cond.
  These types belong to the language and start ready; no uses, no Create. }
program sync;

var
  mu: mutex;
  wg: waitgroup;
  rw: rwmutex;
  init: once;
  ready: cond;
  counter, shared, hits, go, i: Integer;

procedure Worker(K: Integer);
var
  j: Integer;
begin
  for j := 1 to 100 do
    lock mu do                       { held for the statement, then released }
      counter := counter + 1;
  wg.Done;                           { one less routine to wait for }
end;

procedure Setup;
begin
  hits := hits + 1;
end;

procedure Starter(K: Integer);
begin
  once init do                       { one routine runs Setup; the rest wait }
    Setup;
  wg.Done;
end;

procedure Reader(K: Integer);
var
  v: Integer;
begin
  lock rw read do                    { readers share the lock }
    v := shared;
  lock mu do
    counter := counter + v;
  wg.Done;
end;

procedure Waiter(K: Integer);
begin
  mu.Lock;                           { the explicit form of lock }
  while go = 0 do
    ready.Wait(mu);                  { releases mu while parked }
  counter := counter + 1;
  mu.Unlock;
  wg.Done;
end;

begin
  wg.Add(4);
  for i := 1 to 4 do
    pas Worker(i);
  wg.Wait;                           { parks until the four called Done }
  WriteLn(counter);                  { 400 }
  wg.Add(3);
  for i := 1 to 3 do
    pas Starter(i);
  wg.Wait;
  WriteLn(hits, ' ', init.Done);     { 1 1 }
  lock rw do                         { the writer holds it alone }
    shared := 10;
  counter := 0;
  wg.Add(3);
  for i := 1 to 3 do
    pas Reader(i);
  wg.Wait;
  WriteLn(counter);                  { 30 }
  counter := 0;
  wg.Add(2);
  pas Waiter(1);
  pas Waiter(2);
  Sleep(10);
  lock mu do
  begin
    go := 1;
    ready.Broadcast;                 { wake every waiter }
  end;
  wg.Wait;
  WriteLn(counter);                  { 2 }
end.
```

prints

```
400
1 1
30
2
```

The five sync types are reserved words. Their zero value is ready to
use: declare one where you need it, global, local or in a record, and
never create it.

| Type | Size | Methods | Statement |
|------|------|---------|-----------|
| `mutex` | 32 | `Lock`, `Unlock`, `TryLock` | `lock mu do stmt` |
| `rwmutex` | 48 | `Lock`, `Unlock`, `BeginRead`, `EndRead` | `lock rw do stmt`, `lock rw read do stmt` |
| `waitgroup` | 24 | `Add(n)`, `Done`, `Wait` | |
| `cond` | 16 | `Wait(mu)`, `Signal`, `Broadcast` | |
| `once` | 32 | `Done` | `once o do stmt` |

`lock mu do stmt` takes the mutex, runs the statement and releases it on
every way out: the end, `exit`, `break`, `continue` or a `raise`. A
locked routine that must wait parks; the thread goes on running other
routines. `rwmutex` lets any number of readers in together and one
writer alone, and a waiting writer stops new readers. `waitgroup`
counts routines: `Add` before starting them, `Done` in each, `Wait`
parks until the count is zero. A `Done` that takes the count below
zero stops the program with a `paslang:` message and exit status 1, or
is an `ERangeError` where a `try` stands ([§19](Runtime-Model)); an `Unlock` of a mutex
nobody holds always stops it, as in Go. `cond.Wait(mu)` releases the mutex,
parks until `Signal` wakes one waiter or `Broadcast` wakes all, and
takes the mutex again before returning, so always test the condition in
a loop. `Wait` queues the routine and lets the mutex go under the cond's own
lock, and never leaves the processor before it parks (1.3.2, P672:
with the mutex starving it once did, and a collection could then wait
for ever for a thread asleep on that lock; [`testdata/condstarve`](https://github.com/garacil/paslang/blob/main/testdata/condstarve.paslang)). `once o do stmt` runs the statement the first time and never
again; routines that arrive while it runs wait for it to finish, and
`o.Done` tells whether it has run.

What a `waitgroup` counts is one `Integer`, moved by an atomic add:
`Add(n)` adds `n`, from any routine, before the routines it counts are
started (an `Add` inside the routine could run after the `Wait`);
`Done` is `Add(-1)`; `Wait` returns at once when the count is zero and
parks otherwise. The call that brings the count to zero wakes every
routine parked in `Wait`, so several may wait on one waitgroup, and a
waitgroup whose count came back to zero is reused with a new `Add`,
once every `Wait` of the use before has come back, as Go's. Before
1.2.388 a `Wait` of the new use could come back early, woken by the
last `Done` of the use before (P585).
The count going below zero, one `Done` too many, stops the program
with `paslang: negative waitgroup counter at line 9` (an `ERangeError`
where a `try` stands); the same for a mutex is `paslang: unlock of an
unlocked mutex at line 9`, which no `try` takes. A `mutex` is not reentrant:
`lock mu do` inside `lock mu do` parks the routine on itself, and with
nothing else to run the program stops with the deadlock message
([§10](Concurrency)). `TryLock` never parks: it takes the mutex when it is free and
says whether it did. [`examples/pipeline.paslang`](https://github.com/garacil/paslang/blob/main/examples/pipeline.paslang) ([§10](Concurrency)) counts the
workers of a pool with a waitgroup.

## A map and routines together

[`examples/wordcount.paslang`](https://github.com/garacil/paslang/blob/main/examples/wordcount.paslang) counts the words of a text with four
routines writing into one shared map. The mutex keeps the writers
apart, the waitgroup ends the wait, and the keys are sorted before
printing because a map walk has no fixed order:

```pascal
{ Word frequencies: a map and pasroutines working together.

  What the program does, step by step:
  1. Fills a slice of six lines of text.
  2. Creates the map freq with New(freq, 64): word -> count, with room
     for 64 words before the table first grows.
  3. Tells the waitgroup wg to expect four Done calls, then starts four
     Worker routines with pas. Each worker takes every fourth line
     (worker K takes the lines K, K + 4, K + 8, ...).
  4. Every worker splits its lines into words and adds one to the count
     of each word in the shared map. The mutex mu lets one writer in at
     a time; a map is not safe for two routines writing at once.
  5. wg.Wait parks the main routine until the four workers have called
     Done. The thread is not blocked: it runs the workers meanwhile.
  6. Prints the number of distinct words, copies the keys into a slice,
     sorts them (a map walks its entries in no fixed order) and prints
     each word with its count.
  7. Reads one count with TryGet and tests one missing word with in.

  Routines:
  - Less(A, B): True when A sorts before B, comparing byte by byte and,
    on a common prefix, by length. Used by the sort; it gives the same
    order as < on strings.
  - CountLine(Line): walks the bytes of Line, cuts each run of non-space
    bytes with Copy, and under lock mu adds one to freq[word]. A missing
    key reads as 0, so the first occurrence needs no special case.
  - Worker(K): calls CountLine on the lines K, K + Workers, K + 2 *
    Workers, ... and then calls wg.Done to say it has finished.
  - The main routine: steps 1 to 7 above, including the insertion sort
    over the key slice.

  The output is the same on every run: the sums do not depend on which
  worker counted which line, and the printing order is the sorted one. }
program wordcount;

const
  Workers = 4;

var
  text: array of string;         { the lines to count }
  freq: map[string] of Integer;  { word -> count, shared by every worker }
  mu: mutex;                     { guards freq; ready without Create }
  wg: waitgroup;                 { counts the running workers }

{ True when A sorts before B, byte by byte. }
function Less(const A, B: string): Boolean;
var
  i, n: Integer;
begin
  n := Length(A);
  if Length(B) < n then
    n := Length(B);
  for i := 1 to n do
    if A[i] <> B[i] then
    begin
      Result := A[i] < B[i];
      Exit;
    end;
  Result := Length(A) < Length(B);
end;

{ Splits a line on spaces and counts each word in the shared map. }
procedure CountLine(const Line: string);
var
  i, start: Integer;
  w: string;
begin
  start := 1;
  for i := 1 to Length(Line) + 1 do
    if (i > Length(Line)) or (Line[i] = ' ') then
    begin
      if i > start then
      begin
        w := Copy(Line, start, i - start);
        lock mu do                { one writer at a time; released after the statement }
          freq[w] := freq[w] + 1; { a missing key reads as 0, so no test is needed }
      end;
      start := i + 1;
    end;
end;

{ Worker K takes the lines K, K + Workers, K + 2 * Workers, ... }
procedure Worker(K: Integer);
var
  i: Integer;
begin
  i := K;
  while i <= High(text) do
  begin
    CountLine(text[i]);
    i := i + Workers;
  end;
  wg.Done;                       { one worker less to wait for }
end;

var
  keys: array of string;
  k, tmp: string;
  i, j, n: Integer;

begin
  SetLength(text, 6);
  text[0] := 'the quick brown fox';
  text[1] := 'jumps over the lazy dog';
  text[2] := 'the dog sleeps';
  text[3] := 'the fox runs';
  text[4] := 'quick quick quick';
  text[5] := 'lazy dog lazy fox';
  New(freq, 64);                 { room for 64 words before the table grows }
  wg.Add(Workers);               { four Done calls are expected }
  for i := 0 to Workers - 1 do
    pas Worker(i);               { each worker is a routine on the scheduler }
  wg.Wait;                       { parks until the count is back to zero }
  WriteLn(Length(freq), ' distinct words');
  SetLength(keys, Length(freq)); { collect the keys, then sort them }
  n := 0;
  for k in freq do
  begin
    keys[n] := k;
    n := n + 1;
  end;
  for i := 1 to n - 1 do         { insertion sort on the key array }
  begin
    tmp := keys[i];
    j := i - 1;
    while (j >= 0) and Less(tmp, keys[j]) do
    begin
      keys[j + 1] := keys[j];
      j := j - 1;
    end;
    keys[j + 1] := tmp;
  end;
  for i := 0 to n - 1 do
    WriteLn(keys[i], ' ', freq[keys[i]]);
  if TryGet(freq, 'the', i) then { read and test in one step }
    WriteLn('the appears ', i, ' times');
  if not ('cat' in freq) then    { in tests membership without inserting }
    WriteLn('no cat');
end.
```

prints

```
10 distinct words
brown 1
dog 3
fox 3
jumps 1
lazy 3
over 1
quick 4
runs 1
sleeps 1
the 4
the appears 4 times
no cat
```

The hint in `New(freq, 64)` is the number of entries the map holds
before its first growth, not a raw slot count. A hint of up to 896
makes one table, which starts at 8 slots (7 entries) and doubles until
seven eighths of it hold the hint; a larger one makes as many tables of
1024 slots as hold it at half load. There is no way to fix a size in
the declaration, as in Go; `New` is the only place, and the map never
shrinks. `Less` in this example compares the bytes by hand; since
strings take `<` ([§14](Strings-and-Hashing)), `A < B` gives the same order.

---

_[The manual](Manual) · Chapter 13 of 22 · ← [12. JSON](JSON) · [14. Strings and hashing](Strings-and-Hashing) →_
