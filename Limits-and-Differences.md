# 20. Limits and differences from other Pascals

_[The manual](Manual) · Chapter 20 of 22 · ← [19. The runtime model](Runtime-Model) · [21. Reserved words](Reserved-Words) →_

- `Byte`, `Word`, `Int32` and the rest keep their width in their values
  and in memory, and a record's fields lie at their natural alignment:
  a binary layout is declared as a record (a field that holds a pointer
  still starts on a word).
- `/` is never integer division.
- A comparison binds before `and`, `or` and `xor`, as in C and Go:
  `(j > 3) and (s <> '')` needs no parentheses, and `x and 4 = 4`, which
  would mix a Boolean with an integer, is a compile error ([§3](Values-and-Types)).
- `{$if}` reads numbers, `defined(NAME)` and the numeric names
  (`PASLANG_FULLVERSION` and its parts); a name that is not a number is
  an error, where Free Pascal reads an expression it cannot take as
  numbers as strings and goes on. `PASLANG_FULLVERSION` gives the
  release and the patch three digits each (1.1.108 is 1001108), where
  `FPC_FULLVERSION` gives them two: paslang's patch is past 100 ([§2](Programs-and-Units)).
- A routine's `var`, `const` and `type` sections and its nested routines
  come in any order, as in FPC; a nested routine sees what is declared
  before it. So do the sections and the routines of a unit's
  implementation: a `const` after a routine is seen by the routines
  below it.
- No `Text`, no `file`, no `file of`. No C foreign function interface.
- JSON ([§12](JSON)) is a word of the language, not a library of objects to
  build and free (Free Pascal's fcl-json, `TJSONData`): a `json` is one
  word of a document that never changes, and the parse is strict I-JSON
  (RFC 7493) as Go's `encoding/json/v2`, where fcl-json takes comments,
  a comma before a closing bracket and a name twice. paslang refuses a
  noncharacter (U+FDD0 to U+FDEF and the last two of every plane), in
  the text or escaped (`\uFFFE`), which Go takes: RFC 7493 2.1 says an
  I-JSON message must not hold one. `AsInteger` takes an integer literal
  that fits and nothing else (`1.0` is no integer); `AsFloat` refuses
  a number past the largest `Double` instead of giving an infinity.
  `JsonDecode` (1.1.133) changes its variable only when the whole text
  reads, where Go's `v2` leaves what it wrote before the error; without
  `Merge` it replaces the variable, a member that is not there zero,
  where Go's `v2` always merges into what is there. An empty array or
  `""` for bytes reads as `nil`, since an empty dynamic array is `nil`
  in paslang, so `omitzero` then leaves it out where Go keeps a slice
  that is not `nil`; an integer key of a map is read only from the
  digits JsonEncode writes for it (no `-0`, which Go takes as 0).
  A stream's reader (1.1.237) reads NDJSON a line at a time and an RFC
  7464 sequence a record at a time, an error costing that line or
  record, where Go's `Decoder` reads values only and keeps its first
  error, as paslang's does in a plain stream; a writer can hold its
  values for `Flush` (`Buffered`) where Go writes each at once. A json
  constant (1.1.238) is parsed when compiling, which neither Go nor
  Free Pascal does: a constant text that is no JSON is no program.
- SysUtils file buffers are typed, bounded `TBytes`, not untyped memory
  whose extent cannot be checked. Whole-file reads require a byte budget;
  excess is an explicit error, never silent truncation. DOS file-sharing
  flags and Windows attribute mutation are omitted; use owned handles,
  explicit synchronization and Linux permissions. Positional writes on
  append handles are rejected to avoid Linux's ignored offset.
- Linux paths have only `/` as separator, unlike FPC's Unix backslash
  convention. `followLink=False` queries the link itself: a dangling
  symlink is not a directory, unlike FPC's fallback. Search cursors omit
  dot/parent entries; explicit directory-path walking has no inherited
  depth/string limit. Lexical expansion/cleaning is not symlink resolution.
- SysUtils system errors are explicit values; compatibility last-error
  storage belongs to a G, not Linux thread-local errno. Descriptions are
  deterministic English, not a global C locale. Raw system calls return
  negative errno without changing that slot. `RaiseLastOSError(0)` still
  raises, with the explicit `success` description; conditional raising
  uses `TSysError.RaiseError`, whose zero code does nothing.
- SysUtils process arguments are arrays, not an ambiguously parsed
  command-line string. Spawn errors are not confused with exit 127.
  No implicit PATH search, arbitrary handle inheritance or mutable
  global environment callbacks/setters are offered; use explicit
  `TProcessOptions` and immutable `TEnvironment` values.
- Temporary names use exclusive kernel-backed creation, not historical
  predictable name counters. There is no obsolete `/dev/urandom`
  fallback on the supported modern Linux floor. User paths use XDG's
  relative-root fallback (unlike Go's error for a relative XDG root),
  without FPC's silent temporary-HOME fallback or mutable vendor hooks.
  OS identity is the Linux kernel/compiled target, not obsolete Windows
  release/service-pack enumerations or a guessed distribution version.
- No `Random`.
- SysUtils never scans sentinel-only text pointers. Typed, bounded byte
  slices replace the historical PChar functions; implicit truncation,
  `StrAlloc`/`StrNew`/`StrDispose` and duplicate raw allocation APIs are
  omitted. `PChar(string)` owns its complete NUL-terminated snapshot;
  `%s` accepts strings/Char, not raw pointers. Encodings are immutable,
  strict and explicit, not mutable process-locale singleton objects.
  Boolean default text reads are pure; mutable compatibility tables and
  default settings are process-wide, not local to a pasroutine.
- A static array does not go into an `array of T` parameter, `var`,
  `const` or plain: pass `a[Low(a)..High(a)]`, a slice that shares its
  elements. `var a: array of T` passes a slice by reference, so a
  `SetLength` inside changes the caller's.
- No default value on `var` or `out`, or in a record.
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
- An integer of any width goes into an `array of const` as a
  `vtInteger` of 64 bits (Free Pascal makes an `Int64` a `vtInt64` and a
  `QWord` a `vtQWord`), and a string or a real lies in the `TVarRec`
  itself.
- `TClass` is the compiler's own name for `class of TObject`, a word
  of the language as `TObject` is. A program's class destructors run
  after its last statement, where Free Pascal runs them after the
  output is closed.
- `Close`, like `Send`, is a keyword (a channel's), so no method or
  routine takes the name.
- `Str(x, s)` of a real without a width writes what `Write(x)` writes
  (`2.5`), where Free Pascal writes ` 2.500000000E+00`; `Integer` is 64
  bits, so `Val` into one reads 64 bits, where Free Pascal's `Integer`
  is 32. `Val` of a number past its variable's type is an error, as in
  Free Pascal 3.3.1, where 3.2.2 kept the low bits: a value lost without
  a word; a subrange is held to its own bounds, where Free Pascal holds
  it to the bytes it takes. `Insert` and `Delete` of a slice read it more than once: one
  a call reaches is put in a variable first.
- A one-character literal is a string where a helper's method is called
  on it (`'x'.Twice` is string's helper), where Free Pascal takes it for
  a `Char`.
- A record constructor called on a variable, or from another
  constructor, changes that same record and keeps the string fields
  it assigns. Free Pascal 3.2.2 loses those strings when the call
  returns, although its numeric fields survive. paslang does not
  reproduce that defect: `r.Create('name')` keeps `r`'s new name, and
  a constructor called from another receives the same `Self`.
  [`testdata/recmeth.paslang`](https://github.com/garacil/paslang/blob/main/testdata/recmeth.paslang) checks both forms and the type and record
  helper constructors too.
- Record class destructors run at normal program or unit teardown,
  in reverse declaration order, so a dependency initialized first
  remains available until its dependants have finished. Free Pascal
  3.2.2 runs these record destructors in declaration order instead.
  `recstatic` tests paslang's explicit reverse-order contract;
  `recsuse` also checks their position after unit finalization.
- `Write` prints no set, as Free Pascal; it prints a `Boolean` as 1 or
  0, where Free Pascal writes TRUE and FALSE.
- SysUtils writes a real with the digits of the value itself, rounded
  once, a tie to even, and with no precision asked the fewest that read
  back, as Go's `strconv` does (P129). Free Pascal rounds an
  approximation of 17 or 18 digits (Grisu) and then rounds that again,
  stops at 15, 17 or 18 digits and writes zeros after them:
  `FloatToStr(0.1 + 0.2)` is `0.3` there, `2.5` with no decimals `3`,
  `1.005` with two `1.01`, and `1e100` in full
  `99999999999999999996700...`. A `Single`, an `Int64` and a `Quad` are
  written as their own values (Free Pascal writes a `Single` through its
  `Extended`: `0.1000000015`). Every digit asked for is written (Free
  Pascal: 18 at most); a precision of 1 is one digit (Free Pascal writes
  two, whatever it is asked); NaN, +Inf and -Inf are spelled as paslang
  and Go spell them (Free Pascal: `Nan`, and its `FormatFloat` of a NaN
  stops with `EInvalidOp`). `FormatFloat` takes the first section for an
  empty one (Free Pascal writes the general form, as its test of an
  empty section is never true) and writes a value that rounds to 0 with
  no sign and no digit for `#`, as `FloatToDecimal` gives it the exponent
  0 (Free Pascal keeps the exponent and the sign from before rounding and
  writes `-0` and `.00`). `Format`'s integers are 64 bits (`%x` of -1 is
  `FFFFFFFFFFFFFFFF`, `%.20x` twenty digits), and a letter that is no
  directive is an `EConvertError`, where Free Pascal writes nothing for
  it, or the text of the directive before it again. A set's bit n is element
  n whatever its range, so `set of 60..140` takes 32 bytes; a list in
  brackets may mix a constant and an integer variable (`[60, n]`),
  which Free Pascal refuses as a type conflict.
- Currency preserves Pascal's useful signed ten-thousandths representation,
  not historical unchecked overflow or binary intermediates. Decimal input
  and wide multiplication/division round once, nearest with ties to even;
  overflow and division by zero raise typed per-G core faults. Typed binary
  floats require explicit conversion. `CurrToStr` preserves all four places
  where needed, including both signed endpoints. Independent rational/IEEE
  oracles specify these results, not FPC's floating-point approximation or
  overflow behavior. The bounded `TFloatRec` retains its explicit 18-digit
  compatibility capacity; exact Currency string formatters have no such cap.
- SysUtils' dates and times (P131) follow Free Pascal 3.3.1's sources
  where they differ from its 3.2.2: 23:59:60, a leap second, is a time
  (the next midnight); an interval before 0 is written with its sign,
  `[hh]` and `[nn]` with two digits; a `#0` separator is none (3.2.2
  ends the text there); a number too long for its field is a bad date
  format, as 3.3.1's `Val` says; `TSystemTime` has the Windows names
  (`wYear` ...); `UniversalToFileDate`, `FileDateToUniversal`,
  `UniversalTimeToLocal`, `LocalTimeToUniversal` and the forms of
  `GetLocalTimeOffset` with a date are 3.3.1's. A year, a month, an
  hour Free Pascal takes as a `Word` value is an `Integer`: a year of
  70000 is no date, where the `Word` made it 4464-1-1 without a word.
  The counts of an interval are 64 bits (3.2.2 wraps them at 2^31 into
  negative numbers); a text has no 255-character limit (3.2.2 cuts it
  there); a letter that is no directive is written as it is (3.2.2
  writes it in capitals, `x` as `X`). The local clock is Go's
  `time.Local`: `TZ` is read, and every date has its own offset and
  daylight saving time (3.2.2 reads `/etc/localtime` alone and applies
  the offset of the day the program started to every date, so a January
  file date in Madrid is an hour off in summer), a moment before 1970 is
  its own day and second (3.2.2 mirrors it about midnight, `-1` as
  1970-01-01 00:00:01), a moment past 2038 is itself (3.2.2 wraps it to
  1902), `UniversalTimeToLocal` and `LocalTimeToUniversal` of one
  argument add the zone's offset to the second (Kolkata's +5:21:10
  before 1942; Free Pascal counts whole minutes), `LocalTimeToUniversal`
  of a time the clock showed twice (the hour a change of summer time
  repeats) is the later moment and of a time it skipped the moment Go's
  `time.Date` gives, 02:30 of the night the clock goes from 02:00 to
  03:00 being the moment the clock then shows 03:30 (1.1.275; it was the
  moment 01:30 showed, an hour earlier), and `GetUniversalTime` fills the
  day of the week too, where 3.2.2 leaves it as it was.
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
- A name is declared once where it is, whatever its kinds (a variable
  and a routine, a type and a constant), and the message says where
  the second one is and what the first is: `duplicate identifier Half
  (a routine with the same parameters) at 8:10` (1.1.26, P151),
  `duplicate identifier Count (a variable of the name) at 7:3` (1.1.30,
  P158; a type, a variable and a routine of one name compiled in
  silence). A parameter or a local may not take the name of a routine
  of its unit, its program or a routine around it either (`duplicate
  identifier Format (a routine of the name) at 8:16`), where Free
  Pascal lets it hide the routine
  (its SysUtils calls a parameter of `FloatToStrF` `format`): inside, a
  call of the routine would find the parameter, and paslang says so
  where it is written.
- A name a program declares hides a used unit's of that name, whatever
  the kind of either, as in Free Pascal: a program with SysUtils in its
  `uses` may have a variable `Date`, a constant `EmptyStr`, a type
  `TBytes` or a routine `Trim` of its own, and a routine's variable or
  parameter hides a unit's routine, constant or type inside the routine
  (1.1.30, P158; they were duplicates of the unit's, which made every
  name of a unit a reserved word for its users, and from 1.0.136 a
  program's variable of a unit variable's name was refused). A
  program's routine hides the unit's routines of its name whatever
  their parameters unless it is declared `overload` (1.1.37, P160; one
  of other parameters was always an overload, so `Half(3)` called the
  unit's `Half(Integer)` beside the program's `Half(Double)`).
- When two units a program uses have a name in common, the later one in
  `uses` hides the earlier one's, as in Free Pascal, whatever the kind
  of either (a constant, a variable, a type; of another kind from 1.1.30,
  P158; a routine every routine of its name unless it is declared
  `overload`, from 1.1.37, P160, the same parameters before); a unit's names hide the ones
  of a unit its implementation uses. A unit's name reaches its own
  names, hidden or not: `ua.Twice`, `ua.Count`, `var b: ua.TBox`
  (1.1.13), `x is ua.TSquare`, `x as ua.TShape`, and a type wherever a
  type goes: `SizeOf(ua.TBox)`, `High(ua.TColor)`, `class(ua.TBase)`,
  `class of ua.TShape`, `^ua.TBox`, `on E: ua.EFail` (1.1.30, P158). Two units may each declare a class, an interface,
  a helper or a record of one name: each is the unit's own, in the
  object code too (its table is `vmt_ua_tshape`, its methods
  `p_ua_tshape_name`), and `ua.TShape` and `ub.TShape` are two classes
  (1.1.28, P154; the program did not link, and the two were taken for
  one when their sizes matched). A type is declared once where it is,
  whatever its kind, an alias `T = Integer` and a class reference too;
  a program's own type of a name a unit it uses declares hides the
  unit's, which stays `ua.TPoint` (1.1.29, P155; an alias took the name
  in silence, and a record of the unit's name was refused).
- A map key cannot be a record, a real, a slice, a map or a method value.
- A map is not safe for concurrent writers; the runtime stops the
  program when it catches that (`concurrent map writes`, `concurrent
  map read and map write`, `concurrent map iteration and map write`).
  Any number of routines may read, walk and test a map at once while
  none writes it, as in Go: a read changes nothing in the map (1.1.257).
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

_[The manual](Manual) · Chapter 20 of 22 · ← [19. The runtime model](Runtime-Model) · [21. Reserved words](Reserved-Words) →_
