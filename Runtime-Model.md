# 18. The runtime model

_[The manual](Manual) · Chapter 18 of 21 · ← [17. SysUtils](SysUtils) · [19. Limits and differences from other Pascals](Limits-and-Differences) →_

A running program is a set of routines, Gs, on OS threads, Ms. A P is
the right to execute Pascal code, its run queue and allocation cache.
The number of Ps follows the affinity mask, with a floor of two and
a ceiling of 32; each P belongs to at most one M. Only the first M
starts with the program; others start as work requires them. The current
G is in a register (`r14` on amd64, `x28` on arm64) and every routine
has its own stack that grows on demand: each routine entry checks the
stack and calls the runtime when it needs more. A system monitor thread
marks a long-running routine every 10 ms, and the scheduler takes it
off its M at its next routine entry or loop head; a `for` whose body
calls nothing and holds no other loop asks once every 1024 passes.

A routine that waits, on a channel, a mutex, a condition, `Sleep`, a
socket or standard input, parks: its registers and stack pointer are
saved in the G and the thread picks the next runnable routine. A
routine that another one readies goes first in line on the thread that
readied it, so a send and the receive it wakes cost no thread switch.
When nothing is runnable a thread looks for work for a short while and
then sleeps: one thread waits in `epoll_wait` for events and timers,
the others on a futex until they are needed; an idle program uses no
CPU. The timers are one heap of routines by wake time, as Go's: `Sleep`
and a wait with a deadline (`WaitMs`, `TcpReadDeadline`,
`UdpRecvFromMs`) go in and out of it in O(log n) and cost no system
call, whichever of the descriptor and the deadline comes first; ten
thousand routines asleep at once are ten thousand entries and nothing
else (1.1.1). The last thread to go to sleep checks whether anything can still
happen: with no timer pending, no routine waiting on a descriptor, no
thread in a system call or looking for work, and a routine still alive,
it stops the program with `paslang: all routines are asleep: deadlock`
([§10](Concurrency), 1.0.139).

This model applies to every unit, including user-written units. A
pollable wait parks its G. An unavoidable blocking system call keeps
its P on the short-call path; sysmon retakes that P if the call is still
blocked and hands it to another M. A returned G whose P was retaken
rejoins the same scheduler and may resume on a different M. Its stack,
GC roots, exception and per-G state move with it. Returned no-P Ms are
reused, so the thread count follows simultaneous blocking demand, not
the number of completed calls. The runtime limits allocated Ms to
10,000 and stops with `paslang: thread limit exceeded (10000 Ms)` if
that limit is reached; it does not create them in advance. The P budget
does not increase when more Ms are needed. These transitions work with
the collector disabled too. A mutable object still needs its documented
ownership or synchronization; scheduling compatibility is not permission
for concurrent unsynchronized writes.

[`examples/blockedio.paslang`](https://github.com/garacil/paslang/blob/main/examples/blockedio.paslang) uses
deliberately blocking pipe reads. Even with one-CPU affinity (two Ps),
main must run to release four readers; the output is `completed 4`.
Higher-level units use the same runtime, not a private pool.

The program does not link libc. Every operation is a system call from
the runtime or from a Pascal unit: `Syscall(nr, a, b, ...)` takes 1 to 7
arguments and gives the kernel's answer, a negative error number when
the call failed: `n := Syscall(...)`. As a statement it makes the call
and drops the answer (1.0.136; the statement put the number in the
wrong register and ran whatever call that register held).
The constant `Amd64` is 1 on an amd64 compile and 0 on arm64, the way to
pick a system call number. The child of a fork may run only raw system
calls until it calls `execve`; `paslib`'s `Run` shows the pattern.

`Remove` in [`examples/kvstore.paslang`](https://github.com/garacil/paslang/blob/main/examples/kvstore.paslang) ([§11](Maps-Trees-Heaps-and-the-Store)) is the pattern at its
smallest: the path gets a `#0` on the end and goes as `Integer(@z[1])`,
the number is picked by `Amd64` since arm64 has no `unlink` (87 on
amd64) but only `unlinkat` (35, with `-100` for `AT_FDCWD` in front of
the path), and the call is a statement because nobody reads the
answer. A kernel error comes back as a negative number and does not
stop the program: a `Syscall` that must succeed is assigned and tested.

Memory is collected. A cycle of the collector stops the routines at
their next safe point, marks every block the globals, the routines'
records and their stacks reach, and frees the rest; pages that stay
free go back to the kernel. Compiled code carries a map of its frame at
every call, so a stack is read by the types of what it holds. The next
cycle comes when what was handed out since the last one reaches twice
what it left alive: `PASLANG_GC=100` is the default, a larger number
trades memory for fewer cycles, and `PASLANG_GC=off` never collects.
`GcCollect` runs a cycle at once and answers 1 (0 when it cannot, under
a runtime lock). `HeapStat(k)` reads the heap's figures: 0 cycles, 1
bytes alive after the last one, 2 the next goal, 3 bytes mapped, 4 given
back to the kernel, 5 in use, 6 free, 7 handed out, 8 and 9 the total
and the last pause in nanoseconds, 14 the workers that marked the last
cycle, 15 how many may mark one, and 16, 17 and 18 the last cycle's
stop, mark and sweep in nanoseconds. Scheduler observations 20, 21 and
22 report allocated M slots (including initial not-yet-started slots),
syscall Ms whose P was retaken, and Ps. They work with GC off and are
live observations, not one atomic snapshot. The marking is shared: the threads
the cycle stopped and the idle ones take the roots in turn and give
each other what they still have to scan, at most 16 of them, since
past that waking them costs more than they mark; `PASLANG_GCWORKERS=n`
sets another limit, 0 every thread, 1 the cycle's thread alone.
`FreeMem` does nothing: a block goes
when nothing points to it any more. An `Integer` holding an address
does not keep a block alive, as in Go; keep the pointer too.

Three switches test the runtime itself. `PASLANG_GCSTRESS=n` runs a
cycle every n-th time an allocation takes a new run of slots;
`PASLANG_GCPOISON=1` fills every freed block with $de, so a pointer the
collector did not see reads nonsense at once; `PASLANG_GCVERIFY=1`
reads every stack a second time word by word after the maps and fills
with $de, without freeing it, whatever only that reading keeps, so a
pointer a map left out shows the same way; it also moves every stack
after each cycle and fills the old one with $de. `HeapStat(11)` counts
those blocks, `HeapStat(12)` the frames whose map did not fit and
`HeapStat(13)` the stacks moved, grown or asked to.

Some words look at the program from inside, for tests and debuggers,
and DWARF line numbers are always emitted:

| Word | What it does |
|---|---|
| `DumpLocals` | a statement: prints the integer locals of the current routine, `name=value` a line, on both machines |
| `SrcLine` | the line of the source where it is written, an `Integer` |
| `Breakpoint` | parks the current routine and records it and the address its call returns to; one routine is recorded, the last |
| `BreakCount`, `BreakPC` | how many `Breakpoint`s have run, and that address of the last one |
| `ContinueBreak` | from another routine: readies the routine the last `Breakpoint` parked; nothing when none has |
| `HeapCheck` | walks the heap and counts what does not hold (a span, a page's entry, a block's class or bits, the collector's lists): 0 is a sound heap |
| `HeapMaskOf(p)` | the pointer bits the heap keeps for the block that holds `p`, bit i for word i of its first 64: what the collector scans; -1 when `p` is in no heap block |

```
pas Worker;                    { Worker calls Breakpoint }
while BreakCount = 0 do
  Yield;
WriteLn(BreakPC <> 0);         { 1 }
ContinueBreak;                 { Worker goes on }
```

A fatal runtime error prints one line on standard error and exits 1,
the way `paslang: nil map` does. The line names the statement in the
program file when the fault is in it:

```
paslang: nil pointer dereference at line 16
paslang: integer divide by zero at line 11
paslang: index 10 out of range [0..4] at line 12
paslang: stack overflow at line 12
paslang: out of memory: 4 MiB mapped
paslang: send on closed channel at line 11
paslang: real out of integer range at line 11
paslang: sqrt domain at line 4
paslang: pointer outside its object at line 35
paslang: all routines are asleep: deadlock
```

The last one names no line: every routine is asleep and none is at
fault ([§10](Concurrency)).

Every index is checked, on every read and write, as in Go: a static
array's against its bounds, a slice's against `0..Length - 1`, a
string's against `1..Length`, a `View`'s against its `n`; a pointer's
(`PChar`, `p[i]` of a `^T`) is not, unless the unit is built with
`-checkptr`, which holds `p[i]` to `p`'s own object ([§6](Records-Pointers-Arrays-and-Slices)). There is no
switch to turn it off, and a constant index of a
static array is checked when the program is compiled, so it costs
nothing when it is in range. A `for` whose body calls nothing checks
`a[i]`, `a[i + 1]` or `a[i - 1]` (a static array's, or a slice's the
loop does not assign) once for every 1024 passes: when the whole run is
in range it runs without the checks, as Go's compiler leaves out the
ones it can prove, and otherwise with them, so the program still stops
at the first index out of range, at its line. A `for` from a constant
of at least 1 to `Length(s)` of a string variable whose body only
stores `s[i]` from values that call nothing checks `s` once before the
loop, making its characters its own, and its stores check nothing: the
loop can neither change the length nor share the string (1.1.1).

The domain errors of the calculation set (`ln`, `log`, `power`,
`arcsin`, `arccos`, `arcsec`, `arccsc`, `arccosh`, `arctanh`, `lnxp1`)
read like `sqrt domain`. The others include `invalid memory address
0x...`, `bus error`, `integer overflow`, `close of closed channel`,
`close of a channel with a waiting sender`, `channel capacity N out of
range`, `concurrent map writes` (and `concurrent map read and map
write`, `concurrent map iteration and map write`), `bit N out of
range`, `128-bit division overflow`, `out of stack memory`,
`allocation too large` and `mmap failed`. A fault inside a unit or
inside the runtime names no line but the address instead, as Go's
signal report does: `paslang: nil pointer dereference at pc 0x4086e7`. There is no core dump to read first
and no signal to catch: the program has said what happened.

## Runtime words

`pasroutines` is Pascal over a few words of the scheduler, which any
program may use to build a waiting structure of its own. A queue here
is one word (the first routine) or two (the first and the last), and
the routines in it are linked through a word of each routine's record,
so a routine is in one queue at a time. `@q` and `@w` are the addresses
of those words; a routine is an `Integer`, 0 for none.

| Word | What it does |
|---|---|
| `AtomicAdd(@v, d)` | adds `d` to the `Integer` `v` at once for every routine (`lock xadd`; `ldaxr`/`stlxr`) and gives the new value |
| `AtomicCas(@v, old, new)` | puts `new` in `v` when it holds `old`, at once for every routine, and says whether it did: a `Boolean` |
| `Pause` | the spin hint, `pause` (`yield` on arm64) |
| `SpinLock(@w)`, `SpinUnlock(@w)` | the runtime's lock on the word `w` (0 free, 1 held, 2 held with sleepers), Go's: a waiter spins a little, yields the thread, then sleeps on a futex. A routine that holds one is not preempted |
| `QWait(@q)` | puts the current routine in the one-word queue `q`, first; it does not park |
| `ParkUnlock(@w)` | marks the current routine waiting, releases the lock `w` and parks until something readies it; a wake that comes before the park is kept |
| `QWake1(@q)` | takes the first routine off the one-word queue `q` (the one queued last), or 0 |
| `ReadyG(g)` | makes `g` runnable: it runs next on this thread, when the current routine parks or yields |
| `QWaitBack(@q)`, `QWaitFront(@q)` | put the current routine at the end, or at the front, of the two-word queue `q` |
| `QWakeFirst(@q)` | takes the first routine off the two-word queue `q`, or 0 |
| `QSplice(@dst, @src)` | moves all of the two-word queue [`src`](https://github.com/garacil/paslang/tree/main/src) to the end of `dst` |
| `WaitPush(@st, old, new, @stack)` | puts `new` in the word `st` when it holds `old`, and then pushes the current routine, marked about to park, on the one-word `stack`: `True`; `False`, and nothing done, when `st` had changed |
| `WaitFront(@st, old, new, @q)` | the same, with the current routine put first in the two-word queue `q` |
| `WaitTake(@stack, @q)` | the first routine of `q`; when `q` is empty it first moves the whole `stack` into it, in the order the routines came; 0 when both are empty |
| `ParkMarked` | parks a routine that `WaitPush` or `WaitFront` marked; returns at once when it was readied meanwhile |
| `Goyield` | puts the current routine at the end of its thread's own queue and runs the next one |
| `CanSpin` | whether a lock's waiter should spin rather than park: other threads are running and this one has nothing else queued (Go's `canSpin`) |
| `Nanotime` | the monotonic clock in nanoseconds, an `Integer` |

A gate that routines wait at until another opens it; `cond` is built
this way, and `mutex` on `WaitPush`, `WaitTake`, `WaitFront` and
`ParkMarked`:

```
type
  TGate = record
    Spin: Integer;            { the lock word }
    Head: Integer;            { the routines waiting: a one-word queue }
    Open: Integer;
  end;

procedure Pass(var G: TGate);
begin
  SpinLock(@G.Spin);
  while G.Open = 0 do
  begin
    QWait(@G.Head);           { queue this routine, }
    ParkUnlock(@G.Spin);      { release the lock and park }
    SpinLock(@G.Spin);
  end;
  SpinUnlock(@G.Spin);
end;

procedure OpenGate(var G: TGate);
var
  w: Integer;
begin
  SpinLock(@G.Spin);
  G.Open := 1;
  w := QWake1(@G.Head);
  while w <> 0 do
  begin
    ReadyG(w);
    w := QWake1(@G.Head);
  end;
  SpinUnlock(@G.Spin);
end;
```

## The debugger inside the executable

`paslangc -debug` builds a program that carries its own debugger. The
compiler adds `uses pasdebug` as if the program had written it, calls
the debugger at the start of every statement with the line, the routine
and the frame, and writes tables of the routines, their variables (name,
place, type) and the lines into the executable; a routine is never put
in place and no variable is kept in a register under the flag, so every
line is where it was written and every variable is in its slot. The
program runs as it is until the environment names a socket:

```
$ paslangc -debug prog.paslang
$ PASLANG_DEBUG=/tmp/prog.sock ./a.out args...      # a path
$ PASLANG_DEBUG=@prog ./a.out args...               # an abstract name
$ pasdbg /tmp/prog.sock                             # the console
```

or the program's first argument asks for the console (below):
`./a.out --debug-mode args...` runs it with a console on its own
terminal.

Then it listens there, one client at a time, and answers a text
protocol: one request a line, a reply of lines that ends in `ok` or
`error: ...`. `pasdbg <socket>` is the console for it (`bin/pasdbg`,
built from [`cmd/pasdbg`](https://github.com/garacil/paslang/tree/main/cmd/pasdbg) by `make` and installed with the compiler); `pasdbg <socket> <request>` sends one request and prints
the reply; and any program that opens the socket (an editor, a script,
another paslang program) speaks the same lines. Without `-debug` a
program carries none of it, and without the variable the hooks cost a
call each and nothing listens.

| Request | Reply |
|---|---|
| `routines` | every live routine: `g<n> <state>`, the state `running`, `ready`, `waiting` or `parked`, followed by `at <routine> <file>:<line>` for one the debugger has seen a statement of, or `stopped at <routine> <file>:<line>` for one it stopped |
| `stopped` | the routines stopped by the debugger and where each is |
| `wait [ms]` | waits until a routine stops (5000 ms by default) and says which and where; `error: nothing stopped in <ms> ms` otherwise; a stop already seen through `stopped` and let go on is not reported |
| `where g<n>` | the frames of a stopped routine, its own first: `<depth> <routine> <file>:<line>`, up the frame pointers while the return address is in a routine the tables know |
| `vars g<n> [frame]` | the variables of a frame (0, its own, by default): `name = value`, an integer as a number, a string quoted the Pascal way (`'it''s'#10`), a real with six decimals, a Boolean, a Char, a pointer as `nil` or `$hex`, anything else as `<n bytes>`; a variable a closure holds is read through its box |
| `globals` | the program's global variables the same way |
| `functions` | every routine with its source and first line, and `main` |
| `list <file>:<line> [n]` | n lines (10 by default) of a source of the program from that line, each `<line><tab><text>`; the file by its name in the tables or its base name, read where the program runs |
| `break <line>`, `break <file>:<line>`, `break <routine>` | a break at a line of the program (or of that file) or at every entry of a routine; the reply numbers it |
| `breaks` | the breaks set |
| `delete <n>` | removes one |
| `step g<n>` | lets a stopped routine run to its next statement, in any routine |
| `next g<n>` | to its next statement in the same frame or an outer one (a call runs through) |
| `continue g<n>` | lets it run |
| `stop [g<n>]` | stops one routine, or every routine, at its next statement |
| `run [args...]` | starts the program again from the beginning with those words as its command line, the environment (and the socket) the same, and closes the session |
| `help` | the commands |
| `quit` | ends the session; its breaks go and every stopped routine runs on |

A routine that stops parks on a channel of its own and the others run
on; the socket is served by a routine of the program, so the program
must be scheduling for the debugger to answer: a program spinning in a
loop that calls nothing is reached at its next routine entry or loop
head, as the monitor reaches it ([§18](Runtime-Model)). A stopped routine holds whatever
locks it holds. The serving routine is not one the program waits for
when its main routine ends.

Frame inspection and `next` remain valid when a pasroutine's stack grows
or moves under GC verification. Saved frames are stack-relative, and the
server waits for the routine to park before reading its variables. The
same debugger guard excludes resume while inspecting caller frames.

[`testdata/debug1.paslang`](https://github.com/garacil/paslang/blob/main/testdata/debug1.paslang) debugs itself under `make check`, on both
machines: its main routine connects to its own socket and drives the
session. Its heart:

```pascal
function Twice(V: Integer): Integer;
begin
  Result := V * 2;
end;

procedure Work(Fin: chan of Integer);
var
  i, x, y: Integer;
  name: string;
  half: Real;
  flag: Boolean;
begin
  name := 'worker';
  flag := False;
  for i := 1 to 3 do
  begin
    x := Twice(i * 5);
    y := x + 1;
    half := x / 4;
    flag := y > 20;
    total := total + y;
  end;
  Send(Fin, 1);
end;

{ The session: its state is local here, so the globals the debugger
  lists are total and greeting alone, the same on every machine. }
procedure Session;
var
  c, v: Integer;
  buf, line: string;
  fin: chan of Integer;

  procedure Ask(const Cmd: string);
  var
    l: string;
  begin
    WriteLn('> ', Cmd);
    TcpWrite(c, Cmd + #10);
    while TcpReadLine(c, buf, l) do
    begin
      WriteLn(l);
      if (l = 'ok') or (Copy(l, 1, 7) = 'error: ') then
        Break;
    end;
  end;

begin
  fin := MakeChan(1);
  c := UnixConnect(ParamStr(1));
  if c < 0 then
  begin
    WriteLn('debug1: no debugger at ', ParamStr(1));
    Halt(1);
  end;
  buf := '';
  TcpReadLine(c, buf, line);
  WriteLn(line);
  Ask('functions');
  Ask('break 29');
  Ask('breaks');
  pas Work(fin);
  Ask('wait');
  Ask('vars g3');
  Ask('where g3');
  Ask('step g3');
  Ask('wait');
  Ask('vars g3');
  Ask('next g3');
  Ask('wait');
  Ask('vars g3');
  Ask('delete 1');
  Ask('break Twice');
  Ask('continue g3');
  Ask('wait');
  Ask('where g3');
  Ask('vars g3 1');
  Ask('delete 2');
  Ask('continue g3');
  v := Recv(fin);
  Ask('globals');
  Ask('quit');
  TcpClose(c);
end;
```

prints

```
paslang debugger: help for the commands
> functions
Twice debug1.paslang:17
Work debug1.paslang:27
Session debug1.paslang:63
Ask debug1.paslang:52
main debug1.paslang:101
ok
> break 29
break 1 at 29
ok
> breaks
break 1 at 29
ok
> wait
stopped g3 at Work debug1.paslang:29
ok
> vars g3
Fin = <8 bytes>
i = 0
x = 0
y = 0
name = 'worker'
half = 0.000000
flag = False
ok
> where g3
0 Work debug1.paslang:29
ok
> step g3
ok
> wait
stopped g3 at Work debug1.paslang:31
ok
> vars g3
Fin = <8 bytes>
i = 1
x = 0
y = 0
name = 'worker'
half = 0.000000
flag = False
ok
> next g3
ok
> wait
stopped g3 at Work debug1.paslang:32
ok
> vars g3
Fin = <8 bytes>
i = 1
x = 10
y = 0
name = 'worker'
half = 0.000000
flag = False
ok
> delete 1
ok
> break Twice
break 2 at Twice
ok
> continue g3
ok
> wait
stopped g3 at Twice debug1.paslang:17
ok
> where g3
0 Twice debug1.paslang:17
1 Work debug1.paslang:31
ok
> vars g3 1
Fin = <8 bytes>
i = 2
x = 10
y = 11
name = 'worker'
half = 2.500000
flag = False
ok
> delete 2
ok
> continue g3
ok
> globals
total = 63
greeting = 'hello'
ok
> quit
ok
total 63
```

## The console

A program compiled with `-debug` takes one of three words as its first
argument, and the words leave its command line before it starts:
`ParamCount` and `ParamStr` see the rest, and the environment is as it
was.

| Word | What the program does |
|---|---|
| `--debug-mode args...` | runs with a console on its terminal, stopped before its first statement |
| `--debug-listen <socket> args...` | serves the socket and waits there, stopped before its first statement, for a console or any client |
| `--debug-attach <socket>` | does not run: it is a console for the program that listens at the socket (waiting up to five seconds for it) |

`pasdbg <socket>` is the same console, for a program started with
`PASLANG_DEBUG` (which runs at once) or `--debug-listen`. The console
speaks the protocol above; the routine that stopped last is the one its
commands act on, so `step` needs no `g<n>`:

```
$ paslangc -debug -o debug2 testdata/debug2.paslang
$ ./debug2 --debug-mode one two
paslang debugger: help for the commands
g1 stopped at main debug2.paslang:26
=>   26    name := 'debug2';
(pasdbg) b Square
break 1 at Square
(pasdbg) c
args 2 one two
env 
g1 stopped at Square debug2.paslang:19
=>   19    r := X * X;
(pasdbg) bt
#0 Square debug2.paslang:19
#1 main debug2.paslang:31
(pasdbg) p X
X = 1
(pasdbg) n
g1 stopped at Square debug2.paslang:20
=>   20    Result := r;
(pasdbg) d 1
break 1 deleted
(pasdbg) c
total 14 of debug2
the program ended
```

| Command | Short | What it does |
|---|---|---|
| `break [line \| file:line \| routine]` | `b` | a break; alone, at the line the routine stopped at |
| `breaks`, `info b` | | the breaks |
| `delete n` | `d` | removes one |
| `continue` | `c` | lets the current routine run until a routine stops or the program ends |
| `step` | `s` | to its next statement, in any routine |
| `next` | `n` | to its next statement in this frame or an outer one |
| `stop` | | every routine at its next statement (waits a second for one) |
| `wait` | | waits for a routine to stop |
| `where` | `bt` | the frames, `#0` its own |
| `frame n` | `f` | the frame `vars` and `print` read |
| `vars`, `locals` | | the frame's variables |
| `globals` | | the program's global variables |
| `print name` | `p` | one variable, of the frame or global |
| `list [line \| file:line \| routine]` | `l` | ten lines around the stop, or around there; again, the next ten |
| `routines` | | every routine and where it is |
| `routine n` | `g` | makes a stopped routine the current one |
| `functions` | | the routines of the program |
| `run [args]` | `r` | starts the program again with those arguments, the breaks kept |
| `quit` | `q` | leaves: under `--debug-mode` the program ends; otherwise it runs on without its breaks |
| `help` | `h` | the commands |

An empty line repeats `continue`, `step`, `next` or `list`. Any other
line, or `raw` and a request, goes to the program's debugger as it is.
While the program runs, Ctrl-C stops every routine at its next
statement; a second Ctrl-C gives the prompt back and the program runs
on, since a routine waiting for input or a lock reaches no statement.
The end of the input (Ctrl-D) is `quit`. Under `--debug-mode` the
program and the console share the terminal, and the console reads it
only while something is stopped: a program that reads its standard
input is debugged with `--debug-listen` in one terminal and
`--debug-attach` (or `pasdbg`) in another. `run` starts the program
again in the same process with the same words, the breaks passed in
`PASLANG_DEBUG_BREAKS`; the console of `--debug-attach` connects again
to the new one. [`testdata/debug2.paslang`](https://github.com/garacil/paslang/blob/main/testdata/debug2.paslang) runs under `make check` with
the commands on standard input, under `--debug-mode` and under
`--debug-listen` with `--debug-attach`, on both machines.

---

_[The manual](Manual) · Chapter 18 of 21 · ← [17. SysUtils](SysUtils) · [19. Limits and differences from other Pascals](Limits-and-Differences) →_
