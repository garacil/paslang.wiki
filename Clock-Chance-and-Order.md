# 17. The clock, chance and order

_[The manual](Manual) · Chapter 17 of 22 · ← [16. The core library and pasnet](Core-Library-and-Network) · [18. SysUtils](SysUtils) →_

Four more units are installed beside the compiler. They are ordinary
paslang over `Syscall`, not part of the language: name them in `uses`.

`pastime` has two clocks, and they are not the same one. `NowUnix` and
`NowNanos` read the wall clock, which says what time it is and can jump
when somebody sets it. `Monotonic` and `Since` read the clock that only
goes forward, which is the one to measure with. `UnixToDate` takes a
moment apart into a `TDate` (year, month, day, hour, minute, second,
weekday, day of the year), `UnixToYMD(t, y, m, d)` gives the year, month
and day alone (Go's `Date`, in about two thirds of the time) and `DateToUnix(y, m, d, hh, mm, ss)` gives
the moment of a date; `DateStr`, `TimeStr` and `StampStr` write a
moment, and `DateOf`, `TimeOf` and `StampOf` a `TDate`, the way an ISO
date is written, `WeekdayName` and `MonthName` name its day and month,
and `Duration` says a length of time the way a person would.
Those dates are UTC. The local clock is Go's `time.Local` (P131): the
zone `TZ` names (a name under `/usr/share/zoneinfo`, `:Europe/Madrid`
too, or a TZif file's path), `/etc/localtime` when `TZ` is not set, UTC
when it is set and empty; read once, the first time a routine asks.
`LocalZoneAt(t, out abbrev, out offset, out isDST)` gives a moment's
zone (`CEST`, 7200 seconds east of UTC, daylight saving time),
`LocalOffset(t)` its offset alone and `LocalZoneName` the zone's name;
`UnixToLocalDate(t)` is the local date of a moment, and
`LocalDateToUnix(y, m, d, hh, mm, ss)` the moment the local clock shows
as that date, a time the clock skipped or showed twice taking one of
its two offsets as Go's `time.Date` does. Past the file's last
transition the POSIX rule at its end goes on, in 2080 as in 2026.
`LoadZone(name)` gives any other zone by name beside it (below).

`NowUnix` is seconds and `NowNanos` nanoseconds of the wall clock,
`Monotonic` nanoseconds of `CLOCK_MONOTONIC` and `Since(t0)` is
`Monotonic - t0`; `Millis`, `Micros` and `SecsOf` divide a count of
nanoseconds, and `NsPerMs`, `NsPerUs` and `NsPerSec` are the constants
to multiply by. `Duration(ns)` writes `ns` as `999ns` below a
microsecond, `12.3us`, `12.3ms` and `12.3s` with one decimal below a
millisecond, a second and a minute, and `2m05s` from a minute on, with
a `-` in front of a negative one.

`pasrand` draws numbers. `RandInit(R, Seed)` gives you a generator of
your own, and `RandNext`, `RandBelow`, `RandRange`, `RandReal` and
`RandBool` draw from it; the same seed gives the same sequence, which
is what a test needs. `RandSeed`, `Randomize`, `RandInt`, `RandN`,
`RandRangeN` and `RandFloat` use one global generator behind a mutex,
so two routines may call them at once. The stream is xoshiro256**,
seeded through splitmix64. It is not for secrets.

`RandNext(g)` is the whole word, sign included, so it prints negative
half the time. `RandBelow(g, n)` is from 0 to `n - 1`: the top of the
range that does not divide evenly by `n` is thrown away and drawn
again, so every value is as likely as every other, and an `n` of 1 or
less gives 0. `RandRange(g, lo, hi)` includes both ends and gives `lo`
when `hi` is below it. `RandReal(g)` is from 0 up to but not including
1, built from the top 53 bits, and `RandBool(g)` is the top bit.
`RandInit(g, seed)` makes the four words of state from the seed with
splitmix64, so nearby seeds give unrelated streams, and the one state
the generator cannot leave, all zero, is turned into another; a
`TRand` is a record of four `Int64` and assigning one copies the
stream, both copies then drawing the same numbers. The same seed draws
the same numbers on amd64 and on arm64. The global generator seeds
itself from the kernel (`getrandom`) the first time it is used, unless
`RandSeed` came first; `Randomize` seeds it from the kernel again.

`passort` puts things in order. `SortInts`, `SortReals` and
`SortStrings` sort a slice in place with quicksort (a `var` parameter
of `array of Int64`, `Real` or `string`: a static array goes as
`a[Low(a)..High(a)]`, which shares its elements), and
`SortIntsBy`, `SortRealsBy` and `SortStringsBy` take the order as a
routine value (`function(A, B: Int64): Boolean`), which is what Go's
`sort.Slice` takes. They use quicksort too, with the middle of three
for the pivot, so an array that is already sorted is not the slow
case; they have no insertion-sort cutoff, since each comparison is a
call of the routine value either way. `IntsSorted` and
its kin say whether an array is in order. `FindInt` and `FindStr` look
a value up in a sorted array and `PlaceInt` and `PlaceStr` say where
one would go.

[`examples/sorting.paslang`](https://github.com/garacil/paslang/blob/main/examples/sorting.paslang):

```pascal
{ passort puts a slice in order, by < or by an order handed in as a
  routine value; a heap of T gives its least element first, so it is a
  priority queue, and a heap kept at k elements holds the k largest. }
program sorting;

uses
  passort;

var
  nums: array of Int64;
  names: array of string;
  queue: heap of string;
  top: heap of Int64;
  i: Integer;
  s: string;

function Descending(A, B: Int64): Boolean;
begin
  Result := A > B;
end;

procedure ShowInts;
begin
  for i := 0 to High(nums) do
    Write(nums[i], ' ');
  WriteLn;
end;

begin
  SetLength(nums, 8);
  nums[0] := 42; nums[1] := -7; nums[2] := 19; nums[3] := 0;
  nums[4] := 19; nums[5] := 100; nums[6] := -70; nums[7] := 3;
  SortInts(nums);
  ShowInts;                                   { -70 -7 0 3 19 19 42 100 }
  WriteLn(FindInt(nums, 19), ' ', FindInt(nums, 20), ' ', PlaceInt(nums, 20));   { 4 -1 6 }
  SortIntsBy(nums, @Descending);              { @ takes the routine as a value }
  ShowInts;                                   { 100 42 19 19 3 0 -7 -70 }
  SetLength(names, 5);
  names[0] := 'pear'; names[1] := 'Fig'; names[2] := 'apple'; names[3] := 'fig'; names[4] := 'kiwi';
  SortStrings(names);
  for i := 0 to High(names) do
    Write(names[i], ' ');
  WriteLn;                                    { Fig apple fig kiwi pear: by bytes, F before a }
  New(queue);                                 { the least string first: the priority, then the text }
  Push(queue, '2 write the report');
  Push(queue, '1 call back');
  Push(queue, '3 lunch');
  Push(queue, '1 answer the door');
  while Pop(queue, s) do
    WriteLn(s);
  New(top);                                   { the three largest of nums }
  for i := 0 to High(nums) do
  begin
    Push(top, nums[i]);
    if Length(top) > 3 then
      Pop(top);                               { the least of the four goes }
  end;
  WriteLn(Low(top), ' ', Pop(top), ' ', Pop(top), ' ', Pop(top));   { 19 19 42 100 }
end.
```

prints

```
-70 -7 0 3 19 19 42 100 
4 -1 6
100 42 19 19 3 0 -7 -70 
Fig apple fig kiwi pear 
1 answer the door
1 call back
2 write the report
3 lunch
19 19 42 100
```

`@Descending` is the routine as a value ([§5](Routines)); `SortIntsBy(a, nil)`
sorts nothing. The `By` forms partition down to two elements and never
switch to insertion sort, so their cost is the compares of quicksort
alone, one call of the routine each; the routine must answer the same
way about the same two values every time, and must not say both `A`
before `B` and `B` before `A`. `FindInt`, `FindStr`, `PlaceInt` and
`PlaceStr` are binary searches and ask for a sorted array: `PlaceInt`
is the first index whose value is not below the one sought, `Length`
when it goes at the end, and `FindInt` is that index when the value is
there, so of two equal values it names the first, and `-1` otherwise.
`SortStrings` orders bytes, `'Fig'` before `'apple'`; an order that
folds case, or sorts by length as `ByLength` might, is a `TStrLess`
handed to `SortStringsBy`. The heap of strings orders the same way,
which is why a priority written as a leading digit sorts the queue.

`pasx11` (`uses pasx11`) is raw X11 over the display's Unix socket, no
Xlib: a `TX11` object with `Connect`, `CreateWin`, `CreateGc`,
`MapWin`, `SetTitle`, `SetClass`, `SetProtocols` and `IsCloseEvent`
(the window manager's close), `FillRect`, `DrawLine`, `DrawText` (with
`LoadFont` and `TextWidth`), `SetFg`, `SetBg`, `SetClip`, `Sync`,
`NextEvent`, `Queued` and `CanRead` (what the server sent within 300
ms), `Atom`, `TakeProp`,
`AnswerSel` and `ClipRound` for the clipboard, `Keysym` and
`KeysymShift` for the keyboard, `SendClick` and `SendKey` to drive a
window from a test, and `PixelAt` to read one back. Its socket is
`pasnet`'s, not blocking and closed on exec, and the routine that draws
parks while it reads, writes or waits for an event, on amd64 and on
arm64 alike (1.1.129). `make check` opens its windows on an `Xvfb`
display when `Xvfb` is installed, and on the current display
otherwise, from both machines.

[`examples/clock.paslang`](https://github.com/garacil/paslang/blob/main/examples/clock.paslang):

```pascal
{ The clock, chance and order: three units of the installed library.
  pastime reads the two clocks and turns a moment into a date, pasrand
  draws numbers from a seed you choose, and passort puts them in order.
  Everything printed here is the same on every run: the date comes from
  a moment written down, the numbers from a seed written down, and the
  measured sleep is only asked whether it lasted. }
program clock;

uses
  paslib, pastime, pasrand, passort;

var
  start, took: Int64;
  d: TDate;
  g: TRand;
  a: array of Int64;
  i: Integer;
  line: string;

begin
  { The monotonic clock measures; it never goes back, whatever anybody
    does to the wall clock while we are counting. }
  start := Monotonic;
  Sleep(30);
  took := Since(start);
  WriteLn('slept at least 30ms: ', took >= 30 * NsPerMs);

  { The wall clock says what time it is. This one is written down so
    the example prints the same thing for everybody. }
  d := UnixToDate(1234567890);
  WriteLn(StampOf(d), ' ', WeekdayName(d.Wday));
  WriteLn(d.Year, ' ', MonthName(d.Month), ' ', d.Day, ' day ', d.Yday);
  WriteLn(DateToUnix(2009, 2, 13, 23, 31, 30) = 1234567890);

  { Ten numbers from a seed, and the same ten in order. }
  RandInit(g, 2026);
  SetLength(a, 10);
  line := '';
  for i := 0 to 9 do
  begin
    a[i] := RandBelow(g, 100);
    line := line + IntToStr(a[i]) + ' ';
  end;
  WriteLn(line);
  SortInts(a);
  line := '';
  for i := 0 to 9 do
    line := line + IntToStr(a[i]) + ' ';
  WriteLn(line, IntsSorted(a));
  WriteLn('50 would go at ', PlaceInt(a, 50));
end.
```

prints

```
slept at least 30ms: 1
2009-02-13 23:31:30 Friday
2009 February 13 day 44
1
54 56 9 93 97 68 86 19 65 66 
9 19 54 56 65 66 68 86 93 97 1
50 would go at 2
```

---

_[The manual](Manual) · Chapter 17 of 22 · ← [16. The core library and pasnet](Core-Library-and-Network) · [18. SysUtils](SysUtils) →_
