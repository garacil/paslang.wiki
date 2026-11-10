# 11. Maps

_[The manual](Manual) · Chapter 11 of 22 · ← [10. Routines that run concurrently: pas, channels, select](Concurrency) · [12. JSON](JSON) →_

[`examples/maps.paslang`](https://github.com/garacil/paslang/blob/main/examples/maps.paslang):

```pascal
{ map[K] of V: an associative array. The key is an ordinal, a string, a
  pointer or a class; the value is any type. }
program maps;

type
  TPoint = record
    X, Y: Integer;
  end;

var
  age: map[string] of Integer;
  where: map[string] of TPoint;
  name, k: string;
  years, total: Integer;
  p: TPoint;

begin
  New(age);                          { a map starts nil; New creates it }
  age['ana'] := 41;
  age['bo'] := 7;
  age['ana'] := 42;                  { writing again replaces the value }
  WriteLn(Length(age));              { 2 }
  WriteLn(age['ana']);               { 42 }
  WriteLn(age['nadie']);             { a missing key reads as zero }
  if 'bo' in age then                { in tests membership }
    WriteLn('bo is here');
  if TryGet(age, 'ana', years) then  { read and test in one step }
    WriteLn(years);
  Delete(age, 'bo');
  WriteLn(Length(age), ' ', 'bo' in age);   { 1 0 }
  age['cy'] := 30;
  age['di'] := 20;
  total := 0;
  for name, years in age do          { key and value; the order is not specified }
    total := total + years;
  WriteLn(total);                    { 92 }
  for k in age do
    if age[k] < 25 then
      Delete(age, k);                { deleting inside the loop is allowed }
  WriteLn(Length(age));              { 2 }
  age['ana'] += 1;                   { m[k] op= e reads and writes the entry }
  Inc(age['ana']);
  WriteLn(age['ana']);               { 44 }
  Clear(age);
  WriteLn(Length(age));              { 0 }
  New(where);
  p.X := 1;
  p.Y := 2;
  where['home'] := p;                { a record value is copied in }
  p := where['home'];
  WriteLn(p.X, ' ', p.Y);            { 1 2 }
  p := where['office'];              { missing: all zero }
  WriteLn(p.X, ' ', p.Y);            { 0 0 }
  where['work'].X := 5;              { a field of a missing key: the entry is inserted }
  WriteLn(where['work'].X, ' ', where['nowhere'].Y, ' ', Length(where));   { 5 0 2 }
end.
```

prints

```
2
42
0
bo is here
42
1 0
92
2
44
0
1 2
0 0
5 0 2
```

`map[K] of V` is one pointer, `nil` until `New(m)` or `New(m, hint)`
creates the map; the hint is the number of entries to make room for.
The key is an ordinal, a string, a pointer or a class, and the value is
any type, records included. A read of a missing key, or of a `nil` map,
gives the zero value; a write to a `nil` map is a failure of the
runtime, `paslang: nil map at line 12` on standard error and exit status
1, or an `EAccessViolation` where a `try` stands ([§19](Runtime-Model)). `k in m` tests, `TryGet(m, k, v)` reads with a
Boolean into a `v` of type `V`, `Delete(m, k)` removes, `Clear(m)`
empties, `Length(m)` counts. `for k in m do` and `for k, v in m do` walk
the entries in no particular order; deleting the current key or
inserting during the walk is allowed, and an entry inserted during the
walk may or may not be visited.

The key of `m[k]`, `k in m`, `Delete(m, k)` and `TryGet(m, k, v)` is
converted as an argument of a call is (1.0.140): a `Char` where a
`string` key goes becomes a string, `'x'` where a `Char` key goes a
Char, a constant into a `Byte` key must fit, a wider integer variable
needs a conversion (`m[Byte(i)]`, as `b := i` does), and a key of
another kind is refused (`Integer does not go into string, the key of
map[string] of Integer`). In `for k in m` and `for k, v in m`, `k` is of
type `K`, or an `Integer` when `K` is an ordinal, or a wider integer type
when `K` is one; `v` is of type `V`. The map of a `for` loop is worked
out once, before the first pass, so `for k in Maps() do` calls `Maps`
once.

An entry is written through its place as a variable is: `m[k] += e` and
every `op=` form, `Inc(m[k])`, `Dec(m[k], n)`, `m[k].X := e` and
`m[k][i] := e` for a record or a static array held in the map, `with
m[k] do X := 1`, `SetLength(m[k], n)` for a slice held in the map, and
`m[k]` or `m[k].X` as a `var` argument. The key is inserted with a zero
value when it was missing, so `m[k] += 1` counts from zero and
`where['work'].X := 5` holds a record whose other fields are zero; the
map and the key are worked out once, so `Maps()[Key()] += 1` calls each
once. `m[k].X` of a missing key reads zero, as `m[k]` does. `@m[k]` is
refused: the slot moves when the map grows (a `var` argument holds it
for the call alone, so the routine called must not insert into the same
map). `Delete` and `Clear` zero the slots they empty, so a value or a
key that held a string, a slice or an object is freed by the collector
once nothing else holds it. A map goes only where its own map type goes,
`map[string] of Integer` into `map[string] of Integer` written anywhere,
in another unit too; a `nil` goes into any map.

The map is the Swiss table of Go's runtime: groups of eight slots with
a control byte per slot, quadratic probing and a load of 7/8, in a
directory of tables of at most 1024 slots each (1.0.59). A map of up to
eight keys is one group and nothing else, as Go's small map (1.1.139):
its group comes with its first key, its eight control bytes are read at
once with no probe, and its ninth key moves it into a table of sixteen
slots; a `map[string] of Integer` takes 32 bytes empty and 240 with one
to eight keys, where Go takes 48 and 256. A table doubles
until it has 1024 slots and then splits in two, so a growing map never
holds an old and a new copy of all of itself at once. Keys hash with
XXH3 (1.0.64): a string's bytes as `XxHash3` hashes them, an eight-byte
key through XXH3's path for 4 to 8 bytes, in line. Every map has a seed
of its own, mixed from one `getrandom` key per process and a count taken
atomically, so the order differs between runs and between two maps, even
two that two routines make at the same moment. A map is not safe for
two routines writing at once; the runtime stops the program with
`paslang: concurrent map writes` when it catches that. Use a mutex.

## Trees: the ordered map and set

`tree[K] of V` is a map whose keys are kept in order, and `tree of K`
a set: a B+ tree in memory (nodes of up to 32 keys, the values in the
leaves, the leaves linked), the core unit `pastree`. `K` is an ordinal,
a `string`, a pointer or a class, in the order `<` gives; `V` is any
type. Every word of the map works (`New`, `t[k]`, `t[k] := v`, `k in t`,
`TryGet`, `Delete`, `Clear`, `Length`, `for k in t`, `for k, v in t`),
and a walk goes in key order: `downto` walks it backwards and
`for k, v in t[a..b] do` walks the keys from `a` to `b`, both included.
The plain walk steps from slot to slot and leaf to leaf without a
call (1.1.1: a million keys walk in 4 ms). A walk that meets another
routine's write in progress stops the program (`paslang: tree walk
during a write`). The walking routine's own writes are not caught: a
walk that inserts or deletes may skip keys or see one twice, so collect
the keys first and change the tree after the walk.

[`examples/trees.paslang`](https://github.com/garacil/paslang/blob/main/examples/trees.paslang):

```pascal
{ An ordered map, a set, a heap, the hash words and the store. }
program trees;

var
  ages: tree[string] of Integer;
  seen: tree of Integer;
  todo: heap of Integer;
  name: string;
  age: Integer;
  db: store;

begin
  New(ages);
  ages['ana'] := 31;
  ages['luis'] := 27;
  ages['maria'] := 44;
  ages['jon'] := 27;
  for name, age in ages do
    WriteLn(name, ' ', age);                 { in key order: ana, jon, luis, maria }
  WriteLn(Low(ages), ' ', High(ages), ' ', Length(ages));   { ana maria 4 }
  WriteLn(Succ(ages, 'jon'), ' ', Pred(ages, 'jon'));       { luis ana }
  WriteLn(Floor(ages, 'k'), ' ', Ceil(ages, 'k'));          { jon luis }
  WriteLn(Rank(ages, 'luis'), ' ', KeyAt(ages, 0));         { 2 ana }
  for name, age in ages['b'..'m'] do
    Write(name, ' ');                        { jon luis }
  WriteLn;
  for name in ages downto do
    Write(name, ' ');                        { maria luis jon ana }
  WriteLn;
  if PopLow(ages, name, age) then
    WriteLn(name, ' ', age, ' ', Length(ages));   { ana 31 3 }

  New(seen);
  Include(seen, 7);
  seen[3] := True;
  Include(seen, 7);
  WriteLn(seen[3], ' ', seen[5], ' ', 7 in seen, ' ', Length(seen));   { 1 0 1 2 }

  New(todo);
  Push(todo, 30);
  Push(todo, 10);
  Push(todo, 20);
  WriteLn(Low(todo), ' ', Pop(todo), ' ', Pop(todo), ' ', Length(todo));   { 10 10 20 1 }

  WriteLn(Hex(Sha256('abc')));
  WriteLn(Hex(Md5('abc')), ' ', Crc32('abc'), ' ', Crc32c('abc'));
  WriteLn(Hex(HmacSha256('key', 'The quick brown fox jumps over the lazy dog')));

  db := StoreOpen(ParamStr(0) + '.store');   { beside the program }
  StorePut(db, 'greeting', 'hello');
  StorePut(db, 'count', '3');
  StoreDelete(db, 'count');
  WriteLn(StoreGet(db, 'greeting'), ' ', 'count' in db, ' ', 'greeting' in db);   { hello 0 1 }
  StoreClose(db);
end.
```

prints

```
ana 31
jon 27
luis 27
maria 44
ana maria 4
luis ana
jon luis
2 ana
jon luis 
maria luis jon ana 
ana 31 3
1 0 1 2
10 10 20 1
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
900150983cd24fb0d6963f7d28e17f72 891568578 910901175
f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
hello 0 1
```

The order words: `Low(t)` and `High(t)` are the first and the last
key; `Succ(t, k)` and `Pred(t, k)` the key after and before `k`
(`k` need not be in the tree); `Floor(t, k)` the greatest key not above
`k` and `Ceil(t, k)` the least not below. When there is none the
program stops (`paslang: empty tree at line 9`, `paslang: tree succ at
line 9`, …) or, where a `try` stands, takes an `ERangeError` (§19); ask
`Length`, `in` or `Rank` first. `Rank(t, k)` is how many keys lie
below `k`, `KeyAt(t, i)` the key of rank `i` (from 0), both counted
from the nodes, not walked. `PopLow(t, k, v)` and `PopHigh(t, k, v)`
take the least or the greatest entry out into `k` and `v` and say
whether there was one; a `tree of K` takes `PopLow(t, k)`.
`u := Split(t, k)` moves the keys from `k` up into a new tree `u`;
`Join(t, u)` moves every entry of `u` into `t`, `u`'s value winning
where both have a key, and leaves `u` empty.

A `tree of K` is a set: `t[k]` reads `True` or `False` (`k in t` too),
`Include(t, k)` and `t[k] := True` put `k` in, `Exclude(t, k)`,
`Delete(t, k)` and `t[k] := False` take it out; `t[k] += 1` and
`TryGet` are refused, since there is no value. `Include` and `Exclude`
on a `set` are refused with the spelling that works there,
`s := s + [x]`. A tree goes only into its own tree type; `nil` reads as
empty and writing to a `nil` tree stops the program. Two routines
writing at once, or a walk during a write, stop it too.

## Heaps

`heap of T` is a binary min-heap (Go's `container/heap` on an array):
`New(h)`, `Push(h, x)`, `Pop(h, x)` takes the least element into `x`
and says whether there was one, `Pop(h)` gives it and `Low(h)` shows it
(an empty heap stops the program with `paslang: empty heap at line 9`,
an `ERangeError` where a `try` stands, [§19](Runtime-Model)), and
`Length(h)` counts. `T` is an ordinal, a `string`, a `Double` or a
`Single` (a `Quad` is refused).

The order of the heap is the `<` of `T`: an ordinal as a signed number,
a `string` byte by byte as [§14](Strings-and-Hashing) has it, so `''` comes first and `'B'`
before `'a'`, and a real by value, `-0.0` and `0.0` being equal. A
push or a pop moves one element up or down the tree of the array,
about `Log2(n)` compares; the array starts with room for 16 elements
and doubles when it is full. `Length(h)` of a `nil` heap is 0 and
`Pop(h, x)` of one is `False`, but `Push` on a `nil` heap stops the
program with `paslang: nil heap at line 9` (an `EAccessViolation` where
a `try` stands): `New(h)` first. A heap kept at `k`
elements, one `Pop` after every `Push` past `k`, holds the `k` largest
seen so far, the least of them at `Low(h)`; [`examples/sorting.paslang`](https://github.com/garacil/paslang/blob/main/examples/sorting.paslang)
([§17](Clock-Chance-and-Order)) uses one as a priority queue of strings and one as a top three.

## The store

`store` is a key-value store on disk: `db := StoreOpen(path)` makes or
opens `path` and `path.wal`; `StorePut(db, k, v)`, `StoreGet(db, k)`
(`''` when the key is absent), `k in db`, `StoreDelete(db, k)`,
`StoreSync(db)` (the log written to the disk), `StoreClose(db)` (what
is in memory written as a run of the table, the files closed) and
`StoreAbandon(db)` (the files closed as a crash would leave them: the
log brings the writes back on the next open). Keys and values are
strings of any length. It is a log-structured merge store on the tree,
after LevelDB: every write goes to the log first, in a record with its
CRC32C, and a log torn by a crash is cut at its last whole record; past
a megabyte of log the memory table becomes a run of sorted blocks with
an index the store keeps in memory; past four runs they are merged into
one, written beside the table and renamed over it, so the space of the
old runs comes back. A read looks at memory, then at the runs, newest
first.

[`examples/kvstore.paslang`](https://github.com/garacil/paslang/blob/main/examples/kvstore.paslang):

```pascal
{ The store: a key-value database in two files, the table and its log.
  A put or a delete goes to the log first; StoreAbandon closes the files
  as a crash would leave them, and the next open replays the log. A
  json document is stored as its text, and the SHA-256 of its canonical
  form names it, whatever its spaces and the order of its members. }
program kvstore;

var
  Path: string;
  db: store;
  i: Integer;
  doc: json;

{ unlink(2) is 87 on amd64; arm64 has only unlinkat(2), 35. }
procedure Remove(const Name: string);
var
  z: string;
begin
  z := Name + #0;
  if Amd64 = 1 then
    Syscall(87, Integer(@z[1]))
  else
    Syscall(35, -100, Integer(@z[1]), 0);
end;

begin
  Path := ParamStr(0) + '.kv';           { beside the program: two runs apart }
  Remove(Path);                          { start clean }
  Remove(Path + '.wal');
  db := StoreOpen(Path);                 { makes the table and the log }
  for i := 1 to 5 do
    StorePut(db, 'key' + Chr(Ord('0') + i), 'value ' + Chr(Ord('0') + i));
  StorePut(db, 'key3', 'three');         { the newest value wins }
  StorePut(db, 'empty', '');
  StoreDelete(db, 'key2');
  WriteLn(StoreGet(db, 'key3'), ' ', StoreGet(db, 'key2') = '', ' ', 'key2' in db);   { three 1 0 }
  WriteLn(StoreGet(db, 'empty') = '', ' ', 'empty' in db);   { 1 1: in tells an empty value from a missing key }
  StoreSync(db);                         { the log reaches the disk }
  StoreAbandon(db);                      { a crash: what was in memory is gone }
  db := StoreOpen(Path);                 { the log is replayed }
  WriteLn(StoreGet(db, 'key1'), ' ', StoreGet(db, 'key3'), ' ', 'key2' in db);   { value 1 three 0 }
  StorePut(db, 'key6', 'value 6');
  StoreClose(db);                        { memory becomes a run of the table; the log is emptied }
  db := StoreOpen(Path);
  WriteLn(StoreGet(db, 'key6'), ' ', 'key5' in db, ' ', 'key2' in db);   { value 6 1 0 }
  StoreDelete(db, 'key1');               { a delete of a key that lives in a run }
  StoreClose(db);
  db := StoreOpen(Path);
  WriteLn('key1' in db, ' ', StoreGet(db, 'key4'));   { 0 value 4 }
  StorePut(db, 'doc1', '{"b": [1, 2.50], "a": "x", "c": {"z": null, "y": true}}');
  StorePut(db, 'doc2', JsonEncode(JsonParse('{"a":"x","c":{"y":true,"z":null},"b":[1,2.5]}')));
  StoreClose(db);
  db := StoreOpen(Path);
  for i := 1 to 2 do
  begin
    doc := JsonParse(StoreGet(db, 'doc' + Chr(Ord('0') + i)));   { the text read back, a document again }
    WriteLn(Hex(Sha256(JsonEncode(doc, JsonCanonical))));      { RFC 8785: the same for both }
  end;
  WriteLn(JsonEncode(doc, JsonCanonical));   { its members in order, 2.50 as 2.5 }
  StoreClose(db);
  Remove(Path);                          { so the next run starts clean too }
  Remove(Path + '.wal');
end.
```

prints

```
three 1 0
1 1
value 1 three 0
value 6 1 0
0 value 4
27cb2199c3cb261001e8560a8d7b4c4d25daf66481fd0271c60c618aadd57bc4
27cb2199c3cb261001e8560a8d7b4c4d25daf66481fd0271c60c618aadd57bc4
{"a":"x","b":[1,2.5],"c":{"y":true,"z":null}}
```

The two files: `path` is the table, which begins with a header page of
4096 bytes (the magic `PLST`, the version, the bytes in use and the
list of runs, each one's place, length, index and number of keys) and
goes on with the runs; `path.wal` is the log. A new store is a table of
one header page and an empty log. Every `StorePut` and `StoreDelete`
appends one record to the log, eight bytes of head (the length and the
CRC32C) and a body of the operation, the key's and the value's lengths
as four bytes each, the key and the value, so a put of a one-byte key
and a one-byte value adds 19 bytes; the write goes to the kernel at
once and `StoreSync` (`fsync` of the log alone) makes it reach the
disk. So what survives: after the process dies, every put and delete
before it, `StoreSync` or not, since the kernel holds them; after a
power cut, those before the last `StoreSync` for sure and later ones
as far as the disk got. A record cut in the middle fails its length
or its CRC, the replay stops there and the log is cut back to the last
whole record; the runs are never in doubt, since the header that
names a run is written after the run's blocks were synced, and a
merge writes `path.new` whole and renames it over `path`. `StoreClose`
writes the memory table as a run, syncs, and empties the log: after
it, the log is 0 bytes and every entry is in the table, a data block
being 4 bytes of count and the entries, each with its two lengths,
one byte that marks a deleted key, the key and the value. The same
flush happens on its own once the log passes 1048576 bytes, so the
memory table holds at most about a megabyte of writes, and past four
runs the fifth flush merges them into one. Lengths are four bytes in
every record, so a key or a value goes up to 4 GiB; the memory table
is a `tree[string] of string` and holds copies of the strings given.
An empty value is a value: `'empty' in db` is `True` while `StoreGet`
gives `''` for it and for a missing key alike. The store takes no lock
of its own; two routines that use one at once must hold a mutex
([§13](Sync)). `StorePut` and `StoreDelete` on a `store` that was never
opened stop the program with `paslang: nil store at line 9`, an
`EAccessViolation` where a `try` stands (a `StoreGet` gives
`''` and `k in db` `False`); a path that cannot be made stops it with
`paslang: store open <path>`, and a file that is not a table with
`paslang: store magic <path>`, leaving it as it was (an empty file is
a new store). `StoreAbandon` is for tests of the
recovery, as in the example; a program that is done with a store
closes it.

---

_[The manual](Manual) · Chapter 11 of 22 · ← [10. Routines that run concurrently: pas, channels, select](Concurrency) · [12. JSON](JSON) →_
