# 18. Limits and differences from other Pascals

_[The manual](Manual) · Chapter 18 of 20 · ← [17. The runtime model](Runtime-Model) · [19. Reserved words](Reserved-Words) →_

- `Byte`, `Word`, `Int32` and the rest keep their width in their values
  and in memory, and a record's fields lie at their natural alignment:
  a binary layout is declared as a record (a field that holds a pointer
  still starts on a word).
- `/` is never integer division.
- A comparison binds before `and`, `or` and `xor`, as in C and Go:
  `(j > 3) and (s <> '')` needs no parentheses, and `x and 4 = 4`, which
  would mix a Boolean with an integer, is a compile error ([§3](Values-and-Types)).
- A routine's `var`, `const` and `type` sections and its nested routines
  come in any order, as in FPC; a nested routine sees what is declared
  before it. So do the sections and the routines of a unit's
  implementation: a `const` after a routine is seen by the routines
  below it.
- No `Text`, no `file`, no `file of`. No C foreign function interface.
- No `Random`.
- A static array does not go into an `array of T` parameter, `var`,
  `const` or plain: pass `a[Low(a)..High(a)]`, a slice that shares its
  elements. `var a: array of T` passes a slice by reference, so a
  `SetLength` inside changes the caller's.
- No default value on a method, on `var` or `out`, or in a record.
- `cdecl` and `nostackframe` are skipped; `inline` after a routine's
  head puts it in place wherever it is called, whatever its size ([§5](Routines);
  under `-inline 0` it stays a call). A routine whose body
  is `assembler` or `asm ... end` has that body discarded; the statement
  `asm amd64 (...) ... end` beside `asm arm64 (...) ... end` is assembled
  (inline assembly, [§3](Values-and-Types)).
- `packed` is a reserved word that nothing takes: `packed record` is
  `unknown type packed`. A record lies at its fields' natural alignment;
  there is no packed layout.
- `private`, `strict private`, `protected` and `strict protected` are
  held to (1.0.137); `Free` calls `Destroy` when there is one ([§7](Classes-and-Interfaces)).
- An exception object is not freed when its handler ends, as Free
  Pascal frees it: the collector takes it back when nothing points to
  it, so a handler may keep it or raise it again with `raise E`.
  `raise;` outside an `except` part raises no object, where Free
  Pascal refuses it ([§9](Errors)).
- A value parameter is the routine's own copy: a change the routine
  makes to the caller's variable some other way (a global passed in,
  through a pointer, through a call) never shows in it (1.0.136; a
  parameter the routine only read followed such a change).
- A real goes into an integer only through `Trunc` or `Round`, also as
  an index, a `for` limit, an `Inc` step of an integer, a `SetLength`
  length, a `case` selector or a condition (1.0.136; its bits were
  taken).
- A hexadecimal literal is the word's bit pattern, so `$8000000000000000`
  and above are negative; a decimal literal above 2^63 - 1 is a compile
  error, and `-9223372036854775808` is written as such.
- A program's variable or routine may not take the name of a variable of
  a unit it uses: `duplicate identifier Counter (a variable of unit uv)`.
- A map key cannot be a record, a real, a slice, a map or a method value.
- A map is not safe for concurrent writers; the runtime stops the
  program when it catches that.
- A bare `Syscall(...)` statement makes the call and drops its answer
  (1.0.136; it ran whatever call a register happened to hold).
- A routine takes at most 32 parameters. `pas` passes values, so it
  does not start a routine with a `var` parameter.
- `Move(a, b, n)` copies between the two variables named; write
  `Move(p^, q^, n)` to copy through pointers.
- `send` is a keyword, so a routine cannot be named `Send`; the builtin
  `Send(c, v)` is the channel send.
- When the main routine ends, the program waits for every routine it
  started; when all of them are asleep and nothing can wake one, it
  stops with `paslang: all routines are asleep: deadlock` ([§10](Concurrency)).
- The target is GNU/Linux only, kernel 6.13 or newer, amd64 and arm64.

---

_[The manual](Manual) · Chapter 18 of 20 · ← [17. The runtime model](Runtime-Model) · [19. Reserved words](Reserved-Words) →_
