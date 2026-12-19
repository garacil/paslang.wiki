# 12. JSON

_[The manual](Manual) · Chapter 12 of 22 · ← [11. Maps](Maps-Trees-Heaps-and-the-Store) · [13. Sync: mutex, rwmutex, waitgroup, cond, once](Sync) →_

`json` is a word of the language (1.1.124): a value of a JSON document,
one word, the address of the value inside a document that never changes
once parsed, `nil` for `null`. The core unit `pasjson` is its runtime
and every program has it, with no `uses`. A document is read as Go's
`encoding/json/v2` reads one, strictly, and written in three forms; the
errors carry Go's reasons, offsets and JSON Pointers (RFC 6901).

## Reading

`JsonParse(s)` parses the text `s` and gives its value, or raises
`EJsonError`; `TryJsonParse(s, j, err)` gives `False` and the error in
`err` instead. Both take a `TJsonOptions` last. `JsonValid(s)` says
whether `s` is a document `JsonParse` takes, and makes nothing: the
scan's index and one pass over it, each object's names checked for a
twin in place (1.1.280); with options, their `MaxDepth` and
`MaxBytes`.

[`examples/jsonread.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonread.paslang):

```pascal
{ JSON read: a document parsed once, then read by name, by place, by
  JSON Pointer and by walking it; what is missing raises EJsonError
  with the pointer of what was asked, and TryGet asks without raising. }
program jsonread;

const
  Text = '{"store":"Corner","open":true,"rating":4.5,' +
    '"items":[{"name":"tea","price":3,"tags":["hot","green"]},' +
    '{"name":"cake","price":4.25,"tags":[]}],"owner":null}';

var
  doc, item, v: json;
  name: string;
  i: Integer;

begin
  doc := JsonParse(Text);
  Write(doc['store'].AsString, ' is ');
  if doc['open'].AsBoolean then
    Write('open')
  else
    Write('closed');
  WriteLn(', rated ', doc['rating'].AsFloat:0:1);
  WriteLn(doc['items'][0]['name'].AsString, ' costs ', doc.At('/items/0/price').AsInteger);
  Write(Length(doc['items']), ' items, ');
  if doc['owner'].IsNull then
    WriteLn('no owner');
  for item in doc['items'] do
  begin
    Write(item['name'].AsString, ':');
    for v in item['tags'] do
      Write(' ', v.AsString);
    WriteLn;
  end;
  for name, v in doc do
    if v.Kind = jkNumber then
      WriteLn(name, ' = ', v.AsNumber);
  for i, v in doc['items'] do
    WriteLn(i, ' ', v['price']);
  if TryGet(doc, 'phone', v) then
    WriteLn('phone ', v)
  else
    WriteLn('no phone');
  try
    WriteLn(doc['items'][1]['stock'].AsInteger);
  except
    on e: EJsonError do
      WriteLn(e.Message, ' | ', e.Path);
  end;
  WriteLn(doc['items'][0]);
end.
```

prints

```
Corner is open, rated 4.5
tea costs 3
2 items, no owner
tea: hot green
cake:
rating = 4.5
0 3
1 4.25
no phone
json: no member "stock" within "/items/1" | /items/1/stock
{"name":"tea","price":3,"tags":["hot","green"]}
```

| Word | What it gives |
|---|---|
| `j['k']`, `j[i]`, `j['a', 0]` | the member `k` of an object, the element `i` of an array (from 0), one after the other; a missing member, a value of another kind and a place past the end raise `EJsonError` |
| `j.At('/a/0')` | the value the JSON Pointer names (RFC 6901: `~0` is `~`, `~1` is `/`; an element's token is its place, with no 0 before it) |
| `j.Find('k')` | the member `k`, or `nil` when `j` is no object or has none |
| `'k' in j` | whether `j` is an object with a member `k`; never raises |
| `TryGet(j, 'k', v)`, `TryGet(j, i, v)` | whether the member or the element is there, into `v`; never raises |
| `Length(j)` | the elements of an array or the members of an object |
| `j.Kind` | `jkNull`, `jkBoolean`, `jkNumber`, `jkString`, `jkArray` or `jkObject` (`TJsonKind`) |
| `j.IsNull` | whether `j` is `null` (or `nil`) |
| `j.AsBoolean`, `j.AsString` | the value of a Boolean, of a string |
| `j.AsInteger` | an integer literal that fits an `Integer`: `1.0` and `1e2` are no integers, as in Go's `v2` |
| `j.AsFloat` | the `Double` nearest the number, rounded once; one past the largest `Double` (`1e400`) is an error |
| `j.AsQuad` | the `Quad` nearest the number's text, rounded once |
| `j.AsCurrency` | the number when it has at most four places and fits a `Currency`; never rounded |
| `j.AsNumber` | the number's text as the document has it |
| `j1 = j2`, `j1 <> j2` | equal as JSON values: the same kind, numbers of the same decimal value (`1 = 1.0 = 10e-1`, `-0 = 0`), strings of the same characters, arrays of equal elements in order, objects with the same names and equal values in any order |
| `Write(j)`, `Write(j:w)` | the value's compact text, padded as a string |

`for` walks a json in four forms: `for v in j` gives an array's elements
or an object's values (`v` a json), `for k in j` an object's names (`k`
a string), `for k, v in j` an object's members and `for i, v in j` an
array's elements with their places (`i` an `Integer`). A walk of another
kind of value raises; `downto` is refused. A json goes into a variable,
a field, an element of a slice, a value of a map, a channel; nothing
else goes into a json (`JsonParse` reads text) and a json goes into
nothing else (its members read it), and `j as T` sees its bytes.

A document is one block: its values in sixteen bytes each, in the
order of the text, then the characters of its strings and the text of
its numbers. `AsString` gives a string that is a view of those bytes,
with no copy ([§6](Records-Pointers-Arrays-and-Slices)), and any value of a document keeps the whole document
alive: a value kept long after its document is better copied out
(`Copy(j['name'].AsString, 1)`). An object of many members is read in
O(1) through `JsonIndex(j)`, a `TJsonIndex` with `Get`, `Find`, `Has`,
`Item`, `Count` and `Doc`, made once and never changed.

## What a parse takes

The text must be I-JSON (RFC 7493), as Go's `v2` requires it by
default, and is refused at the first byte that is not, in the order of
the text:

- bytes that are not UTF-8 (RFC 3629), and a noncharacter (U+FDD0 to
  U+FDEF and the last two of every plane, RFC 7493 2.1), in the text or
  escaped (`\uFFFE`); Go takes the noncharacters, paslang does not;
- a surrogate escape that is not a high one followed by a low one;
- an object that names a member twice, the names compared unescaped
  (RFC 7493 2.3);
- what RFC 8259 does not take: comments, a comma before a closing
  bracket, `NaN` and `Infinity`, a `+` before a number, a 0 before
  another digit, a point with no digit after it, a control character
  in a string, a byte order mark, a second value after the first;
- a nesting deeper than `MaxDepth` (10000 by default, Go's) and a text
  longer than `MaxBytes` (any up to 4 GiB less a byte when 0).

Of JSONTestSuite's 35 `i_` files, whose verdict each parser chooses,
paslang takes the ten that hold numbers beyond a `Double` or an `Integer`
(they keep their text; `AsFloat` and `AsInteger` refuse them) and
`i_structure_500_nested_arrays`, and refuses the other 24: the surrogates
alone or in a wrong order, the bytes that are not UTF-8 (Latin-1,
overlong forms, past U+10FFFF, cut), UTF-16 with or without a byte
order mark, and the UTF-8 byte order mark before an object. Of its
`y_` files it refuses the two that name a member twice and the eight
that hold a noncharacter, as I-JSON says.

## Errors

`EJsonError` has the error's `Kind` (`TJsonErrorKind`: `jeSyntax`,
`jeEncoding`, `jeDuplicate`, `jeDepth`, `jeTooLarge` for a parse,
`jeMissing`, `jeType`, `jeRange` for a read, `jeUnknown` for a
decode's member no field takes, below, `jeTest` for a `JsonPatch`
test that found another value, and `jeIO` for a stream's read or write
that failed or passed its deadline), its `Offset` (the byte
from 0), `Line` and `Column` (from 1, the column in bytes), the `Path` of
the value it is about (a JSON Pointer; for a read, of what was asked),
its `Reason` and a `Message`:

```
json: invalid character ']' at start of value at 1:4 (byte 3) within "/1"
json: duplicate object member name "a" at 1:8 (byte 7)
json: no member "stock" within "/items/1"
json: 1.5 is not an integer within "/n"
```

A parse gives Go's `jsontext.SyntacticError` for the same text: the same
offset, the same pointer (the value an error is in, or the container
an error after a value is in) and the same reason, the characters in it
quoted as Go's `strconv.QuoteRune` quotes them; a pointer longer than
100 bytes is cut in the message as Go cuts it, and kept whole in
`Path`. `make check` holds paslang to Go's `v2` on every file of
JSONTestSuite, on Go's own corpus and on 20000 texts made from them
([`scripts/check_json.py`](https://github.com/garacil/paslang/blob/main/scripts/check_json.py)). The line and the column are counted only
when there is an error.

## Writing

`JsonEncode(j)` writes `j` on one line; `JsonEncode(j, opts)` as
`TJsonOptions` says: `Indent` a value a line, `Indent` once for each
level (`JsonPretty` takes two spaces), as Go's `jsontext` with
`WithIndent`; `Canonical` RFC 8785's form (`JsonCanonical`); and
`EscapeHtml` writes `<`, `>` and `&` as `\u003c`, `\u003e` and `\u0026`.
`RejectUnknown` and `Merge` say how `JsonDecode` reads (below).
`JsonDefaults` gives the options of a parse, a write and a decode with
none, and nothing about JSON is global.

[`examples/jsonwrite.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonwrite.paslang):

```pascal
{ JSON written: compact, a value a line, and in RFC 8785's canonical
  form, where names go in order and numbers in their shortest form, so
  two equal documents give the same bytes; = compares documents as JSON
  values, numbers by their value and objects as sets of members. }
program jsonwrite;

var
  a, b: json;
  o: TJsonOptions;

begin
  a := JsonParse('{"b": [1.50, 2e1, "x<y"], "a": {"z": null, "k": true}}');
  b := JsonParse('{"a":{"k":true,"z":null},"b":[1.5,20,"x<y"]}');
  WriteLn(JsonEncode(a));
  WriteLn(JsonEncode(a, JsonPretty));
  WriteLn(JsonEncode(a, JsonCanonical));
  WriteLn(JsonEncode(b, JsonCanonical));
  if a = b then
    WriteLn('equal as JSON values');
  o := JsonDefaults;
  o.EscapeHtml := True;
  WriteLn(JsonEncode(a['b'], o));
  WriteLn(a['a']:30, '|');
end.
```

prints

```
{"b":[1.50,2e1,"x<y"],"a":{"z":null,"k":true}}
{
  "b": [
    1.50,
    2e1,
    "x<y"
  ],
  "a": {
    "z": null,
    "k": true
  }
}
{"a":{"k":true,"z":null},"b":[1.5,20,"x<y"]}
{"a":{"k":true,"z":null},"b":[1.5,20,"x<y"]}
equal as JSON values
[1.50,2e1,"x\u003cy"]
           {"z":null,"k":true}|
```

A string is written with the fewest escapes (RFC 8785 3.2.2.2): `"`, `\`
and the control characters, `\b`, `\f`, `\n`, `\r`, `\t` where they have one and
`\u00xx` the others. A number is written as its text, but in the
canonical form as ECMAScript writes its `Double` (RFC 8785 3.2.2.3), as
Go's `jsonwire` does: an integer of fewer than 16 digits as it is, `-0`
as `0`, one past the largest `Double` as the largest; the names of an
object in the order of their UTF-16 code units (3.2.3). The examples of
RFC 8785, its sample, its names and Appendix B's numbers, are
[`testdata/jsoncanon`](https://github.com/garacil/paslang/blob/main/testdata/jsoncanon.paslang).

## Sharing

A document never changes, so any number of routines read one at once
with no lock, and its `TJsonIndex` too; an error belongs to the routine
that raised it ([§9](Errors)). A parse works the text in windows of 64 KiB, and
the routine can be stopped between two and at its loop heads, so a long
parse holds no processor from the others ([§19](Runtime-Model)). [`testdata/jsonshare`](https://github.com/garacil/paslang/blob/main/testdata/jsonshare.paslang)
reads one document from 64 routines, parses failing texts in 32 and
large ones in 8 while a ninth answers every millisecond.

## With the rest of the language

A `json` is one word, the address of a value in a document that never
changes, so whatever holds a value holds that word and nothing else: a
channel and a `select`, a `map` or a `tree` value, a field of a record
or a class, an element of an array, a generic's parameter, what a
closure keeps, an argument of a routine `pas` starts and a unit's
interface (its `.pi` names the type, kind 26). A `json` in a
`map[json]`, a `tree[json]` or a `heap of json` is refused with a
message: values have no order, and the text of the canonical form is
the key. `case j.Kind of` takes the kinds; a helper of the program's
own, `type helper(TJsonHelper) for json`, adds members and keeps the
core's, and one a used unit declares is in scope where the unit is
(1.1.130). An `array of const` takes a `json` as `vtJson` (20, its word
in `VJson`, paslang's as `vtQuad` is) and `Format`'s `%s` writes it as
`Write` does, with its width and precision; `Write(j:w)` pads it. A
`safe` routine walks one: it is no pointer to the program. The
debugger's `print` writes a `json` as `Write` does, the first 200 bytes
of a long one and its length ([§19](Runtime-Model)). [`testdata/jsonlang`](https://github.com/garacil/paslang/blob/main/testdata/jsonlang.paslang),
[`testdata/units/jsonu`](https://github.com/garacil/paslang/blob/main/testdata/units/jsonu.paslang) and [`testdata/jsondbg`](https://github.com/garacil/paslang/blob/main/testdata/jsondbg.paslang) hold all of it on both
machines.

[`examples/jsonlang.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonlang.paslang):

```pascal
{ JSON with the rest of the language: a json is one word, so a channel,
  a map, a record, a closure and a routine pas starts carry it and
  nothing else; a helper of the program's own adds to TJsonHelper, an
  array of const takes it and Format's %s writes it. }
program jsonlang;

uses
  sysutils;

type
  TOrder = record
    Id: Integer;
    Lines: json;
  end;

  TShop = type helper(TJsonHelper) for json
    function Cents: Integer;
  end;

function TShop.Cents: Integer;
var
  line: json;
begin
  Result := 0;
  for line in Self do
    Result := Result + line['price'].AsInteger * line['qty'].AsInteger;
end;

procedure Total(Order: TOrder; Into: chan of string);
begin
  Send(Into, Format('order %d: %d lines, %d cents', [Order.Id, Length(Order.Lines),
    Order.Lines.Cents]));
end;

var
  doc: json;
  orders: map[Integer] of TOrder;
  o: TOrder;
  done: chan of string;
  named: function(const Key: string): json;
  i: Integer;

begin
  doc := JsonParse('{"shop":"corner","orders":[' +
    '{"id":7,"lines":[{"item":"tea","price":250,"qty":2}]},' +
    '{"id":9,"lines":[{"item":"jam","price":420,"qty":1},{"item":"bread","price":180,"qty":3}]}]}');
  New(orders);
  for i := 0 to Length(doc['orders']) - 1 do
  begin
    o.Id := doc['orders'][i]['id'].AsInteger;
    o.Lines := doc['orders'][i]['lines'];
    orders[o.Id] := o;
  end;
  done := MakeChan();
  pas Total(orders[7], done);
  WriteLn(Recv(done));
  pas Total(orders[9], done);
  WriteLn(Recv(done));
  named := function(const Key: string): json begin Result := doc[Key]; end;
  WriteLn(Format('%s has %d orders; the first line: %s',
    [named('shop'), Length(named('orders')), orders[9].Lines[0]]));
  WriteLn('[', named('shop'):10, ']');
end.
```

prints

```
order 7: 1 lines, 500 cents
order 9: 2 lines, 960 cents
"corner" has 2 orders; the first line: {"item":"jam","price":420,"qty":1}
[  "corner"]
```

## Records, classes and any value: JsonEncode

`JsonEncode(x)` and `JsonEncode(x, opts)` write a value of any type
that has a JSON form, and `JsonOf(x)` makes it a `json` (1.1.131). The
compiler writes an encoder for each type it is given, Pascal it reads at
the end of the unit and links like any routine: no reflection, no table
read at run time. A member says how it is written with a `json`
directive after its type, the name first and the options after, as Go's
struct tags do (`encoding/json/v2`):

```pascal
Name: string json 'full_name' omitempty;
Count: Integer json quoted;
Base: TBase json embed;
Rest: json json unknown;
Secret: string json ignore;
property Title: string read FTitle write FTitle json 'title';
```

| Option | What it does | Go's tag |
|---|---|---|
| `'name'` | the member's name in JSON, any UTF-8 text | the name |
| `omitzero` | left out when it is its type's zero: 0, `''`, `False`, `nil`, an empty array, a record of zeros (a real is zero when its bits are, so `-0` is written) | `omitzero` |
| `omitempty` | left out when it is written as `null`, `""`, `{}` or `[]` | `omitempty` |
| `quoted` | a number written inside a string, `"12"` | `string` |
| `required` | when read, a member that must be in the text (`JsonDecode`) | |
| `ignore` | never written | `-` |
| `embed` | a record's members, or a pointer's to one, in place of its own | `embed` |
| `unknown` | a `json` object whose members are written after the others | `embed` on a `jsontext.Value` |
| `rfc3339` | a `TDateTime` written as RFC 3339 text in UTC, to the millisecond | |

A record writes its fields; a class its public fields and properties,
its ancestors' first, a property through what it reads; a member of any
visibility with a directive is written, and `json ignore` leaves any
out. The members go in the order they are declared, an embedded record's
in its place, the members `unknown` keeps last. A class is written by
its static type, `nil` as `null`. A type with no JSON form (a channel, a
mutex, a heap, a store, an untyped `Pointer`, a routine, an interface,
a field of a variant part) is a compile error that names the member and
says that `json ignore` leaves it out; a directive that does not fit its
member is one too.

| Type | JSON |
|---|---|
| integers, integer subranges | a number |
| `Boolean` | `true`, `false` |
| `Char` | a string of one byte (past 127 an error: alone it is no UTF-8) |
| `string` | a string, the fewest escapes; not UTF-8 or a noncharacter is an error |
| `Double`, `Single`, `Quad` | the shortest number that reads back as it; NaN and the infinities are errors |
| `Currency` | the number it is exactly, `12.34` |
| an enumeration | the member's name, `"Admin"` |
| a set | an array of its members in order |
| a record | an object |
| a static array | an array |
| `array of Byte`, `array[...] of Byte` | a string in base64 (RFC 4648), as Go writes `[]byte` |
| a dynamic array | an array, `[]` when empty |
| `map[K] of V` (K a string, an integer, a `Char`, a `Boolean` or an enumeration) | an object, its names in order, as Go's with `Deterministic`; `{}` when `nil` |
| `tree[K] of V` | an object in the tree's order |
| a class | an object, or `null` |
| `^T` | `T`, or `null` |
| `json` | the value as it is |

An error at run time raises `EJsonError` with the JSON Pointer of the
value: a string that is not UTF-8, NaN, a `Char` past 127, a value no
member of its enumeration, a `TDateTime` outside the years 1 to 9999,
`unknown` that holds no object, a level past `MaxDepth` (a cycle of
pointers ends there). `JsonPretty` writes a value a line, as a document
is written; `JsonCanonical` writes RFC 8785's form; `EscapeHtml` escapes
`<`, `>` and `&` in the names too. [`scripts/jsonmodel.py`](https://github.com/garacil/paslang/blob/main/scripts/jsonmodel.py) writes 150
random record types and values in what paslang and Go share and holds
every line, on one line and a value a line, to what Go's `v2` writes,
on both machines; [`testdata/jsonbind1`](https://github.com/garacil/paslang/blob/main/testdata/jsonbind1.paslang) holds the rest.

[`examples/jsonbind.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonbind.paslang):

```pascal
{ JSON written from records and classes: a json directive after a
  member's type gives its name and options, json ignore leaves it out;
  JsonEncode writes a value of any type with a JSON form, JsonOf makes
  it a json. }
program jsonbind;

uses
  sysutils;

type
  TRole = (Reader, Writer, Admin);

  TAddress = record
    Street: string json 'street';
    Zip: Integer json 'zip' quoted;
  end;

  TUser = class
  private
    FName: string;
    FPassword: string;
  public
    Id: Integer json 'id';
    Roles: set of TRole json 'roles';
    Home: TAddress json embed;
    Phones: array of string json 'phones' omitempty;
    Joined: TDateTime json 'joined' rfc3339;
    Balance: Currency json 'balance';
    Note: string json 'note' omitzero;
    property Name: string read FName write FName json 'name';
    property Password: string read FPassword write FPassword json ignore;
  end;

var
  u: TUser;
  doc: json;

begin
  u := TUser.Create;
  u.Id := 7;
  u.Name := 'Ana';
  u.Password := 'secret';
  u.Roles := [Reader, Admin];
  u.Home.Street := 'Calle Mayor 1';
  u.Home.Zip := 3001;
  u.Joined := EncodeDate(2026, 10, 14) + EncodeTime(9, 30, 0, 0);
  u.Balance := 1234.5;
  WriteLn(JsonEncode(u));
  SetLength(u.Phones, 1);
  u.Phones[0] := '+34 600 000 000';
  WriteLn(JsonEncode(u, JsonPretty));
  doc := JsonOf(u);
  WriteLn(doc['roles'][1], ' ', doc['zip'].AsString, ' ', JsonEncode(u.Roles));
  u.Free;
end.
```

prints

```
{"id":7,"roles":["Reader","Admin"],"street":"Calle Mayor 1","zip":"3001","joined":"2026-10-14T09:30:00Z","balance":1234.5,"name":"Ana"}
{
  "id": 7,
  "roles": [
    "Reader",
    "Admin"
  ],
  "street": "Calle Mayor 1",
  "zip": "3001",
  "phones": [
    "+34 600 000 000"
  ],
  "joined": "2026-10-14T09:30:00Z",
  "balance": 1234.5,
  "name": "Ana"
}
"Admin" 3001 ["Reader","Admin"]
```

Writing typed values is as fast as the documents: 20000 records of an
integer, a string, an array of strings, a real, a Boolean, an array of
records and a map, written twenty times, take 0.79 of the time of Go's
`v2` with `Deterministic` and 0.80 of `v1` on one line, 0.74 and 0.70 a
value a line, with less memory ([`scripts/bench/b35bind`](https://github.com/garacil/paslang/blob/main/scripts/bench/b35bind.paslang)).

## Reading records, classes and any value: JsonDecode

`JsonDecode(src, x)` and `JsonDecode(src, x, opts)` read JSON into a
variable of any type with a JSON form (1.1.133): [`src`](https://github.com/garacil/paslang/tree/main/src) is the text, a
string, or a `json`; the compiler writes a decoder for `x`'s type as it
writes an encoder, so the directives above say how each member is read
too. `TryJsonDecode(src, x, err[, opts])` is its twin that gives the
error in `err` (`nil` when there is none) and returns whether it read.
Whatever fails, `x` is left as it was: the decode reads into a variable
of its own and puts it in `x` once, at the end, where Go's `v2` leaves
what it wrote before the error.

A member is matched by its name exactly, the next one in the order of
the fields first. What is read follows Go's `v2` (`Unmarshal`):

| Type | Reads |
|---|---|
| integers, integer subranges | a number with no point and no exponent (`1.0` and `1e2` are no integers), within the type's range; `-0` is 0 |
| `quoted` | the number inside a string, the whole string a JSON number |
| `Double`, `Single` | a number, rounded once to the type (`Single` from the text, never through a `Double`); past the largest finite one an error, below the smallest 0 |
| `Quad` | a number, rounded once from its text |
| `Currency` | a number that is exactly four places or fewer, within its range: never rounded |
| `Boolean` | `true` or `false` |
| `Char` | a string of one byte of seven bits |
| `string` | a string, copied, so the value keeps nothing of the text |
| an enumeration | the name of a member |
| a set | an array of its members, each once |
| a record | an object; a member it does not take is left out, or an error with `RejectUnknown`, or kept by its `unknown` member |
| a static array | an array of exactly its length |
| a dynamic array | an array, new |
| `array of Byte`, `array[...] of Byte` | base64 (RFC 4648 4, padded, no line breaks), the static one exactly its size |
| `map[K] of V`, `tree[K] of V` | an object; each name its key: a string as it is, a `Char` of one byte, an integer in its decimal digits (no `-0`, no `0` before a digit), an enumeration's member, `true` or `false` |
| a class | an object, into an object made with its `Create`, or `null` for `nil` |
| `^T` | `T` into a new one, or `null` for `nil` |
| `json` | any value, its own document (the root of one is shared) |
| `TDateTime` with `rfc3339` | RFC 3339 text (5.6, `T` and `Z` in capitals, seconds below 60, a fraction of any length, `Z` or `+hh:mm`), taken to UTC, years 1 to 9999 |

`null` is the type's zero (`Default(T)`), for every type; a member that
is not there stays zero, an object made by `Create` keeps what `Create`
gave it, and `required` makes its absence an error. A class is made
with the `Create` of the nearest class that declares one, `TObject`'s
at the root: one that takes arguments, or an abstract class, is a
compile error. A property is written through its `write`; one with none
is read and dropped.

With `opts.Merge`, the text is read into what `x` holds, as Go's `v2`
always reads: an object's members merge into a record or an object that
is there member by member, a map keeps its entries and reads a value
into the one it has, a pointer or an object that is there is read into;
strings, numbers, arrays and `json` are replaced. The whole text is
checked against the type first, writing nothing, so even then nothing
changes unless all of it reads. `opts.RejectUnknown` makes a member that
no field takes an error (`jeUnknown`).

Each error is an `EJsonError` with the JSON Pointer of the value and,
when it came from text, its line, column and byte: `jeType` for a kind
or a form the type does not take (`cannot decode "x" into Integer`),
`jeRange` past a range (`cannot decode 300 into Byte: out of range at
1:7 (byte 6) within "/B"`), `jeMissing`, `jeUnknown`, `jeDuplicate` for
a set's member twice; the text's own errors are a parse's ([§12](JSON), Errors).

`for v in j` and `for k, v in j` decode each value into `v` when `v` is
no `json` (a `string` alone is still an object's names; `for i, s in j`
reads strings), and `TryGet(j, k, v)` and `TryGet(j, i, v)` say whether
the member or the element is there and reads into `v`, which changes
only then.

[`examples/jsonunbind.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonunbind.paslang):

```pascal
{ JSON read into records and classes: JsonDecode reads text or a json
  into a variable of any type with a JSON form, through what the json
  directives say; the variable changes only when all of it reads, and
  TryJsonDecode gives the error instead of raising it. }
program jsonunbind;

uses
  sysutils;

type
  TRole = (Reader, Writer, Admin);

  TAddress = record
    Street: string json 'street';
    Zip: Integer json 'zip' quoted;
  end;

  TUser = class
  public
    Id: Integer json 'id' required;
    Name: string json 'name';
    Roles: set of TRole json 'roles';
    Home: TAddress json embed;
    Joined: TDateTime json 'joined' rfc3339;
    Balance: Currency json 'balance';
    Extra: json json unknown;
  end;

const
  Text = '{"id": 7, "name": "Ana", "roles": ["Reader", "Admin"], ' +
    '"street": "Calle Mayor 1", "zip": "3001", "joined": "2026-10-14T11:30:00+02:00", ' +
    '"balance": 1234.5, "team": "blue"}';

var
  u: TUser;
  e: EJsonError;
  ports: array of Integer;
  opts: TJsonOptions;
  port: Integer;

begin
  JsonDecode(Text, u);
  WriteLn(u.Id, ' ', u.Name, ' ', Admin in u.Roles, ' ', u.Home.Zip, ' ',
    FormatDateTime('yyyy-mm-dd hh:nn', u.Joined), ' ', u.Balance, ' ', u.Extra);
  if not TryJsonDecode('{"id": 8, "roles": ["Owner"]}', u, e) then
    WriteLn(e.Message);
  WriteLn(u.Id);
  opts := JsonDefaults;
  opts.Merge := True;
  JsonDecode('{"id": 8, "balance": 99.99}', u, opts);
  WriteLn(u.Id, ' ', u.Name, ' ', u.Balance);
  JsonDecode('[8080, 8443]', ports);
  for port in JsonParse('{"http": 80, "https": 443}') do
    Write(port, ' ');
  WriteLn(Length(ports), ' ', ports[1]);
end.
```

prints

```
7 Ana 1 3001 2026-10-14 09:30 1234.5 {"team":"blue"}
json: cannot decode "Owner" into TRole: no such member at 1:21 (byte 20) within "/roles/0"
7
8 Ana 99.99
80 443 2 8443
```

[`scripts/jsonmodel.py`](https://github.com/garacil/paslang/blob/main/scripts/jsonmodel.py) reads back each of its 150 types' text, reads a
second text into each value with `Merge` and refuses a text with a
member of another kind, as Go's `v2` does, line for line on both
machines; [`testdata/jsonbind2`](https://github.com/garacil/paslang/blob/main/testdata/jsonbind2.paslang) and `jsonbind3` hold the rest, among it a
list 5000 deep read in a new routine and one document read by 16 at
once.

Text is read a token at a time, as Go's `jsontext.Decoder` reads it,
with no document made (1.1.134): the same index as a parse, a window at
a time, the names of the open objects kept to tell a name twice, a
string with no escape taken where it lies in the text, an array
reserved at its length, counted on the index before it is read. Its
errors are a parse's, the first one in the text's order: `check_json`
reads each of its 20421 documents both ways and wants the same error,
place and pointer, or the same value. Reading 20000 records twenty times
takes 0.77 of the time of Go's `v2` and 0.70 of `v1`, 0.80 and 0.73
with `-cpu base` ([`scripts/bench/b36unbind`](https://github.com/garacil/paslang/blob/main/scripts/bench/b36unbind.paslang)); its peak is 55 MB against
Go's 40, from the size of the data itself (a map of three entries 400
bytes against 265, a short string a block of its own, a slice's
frontier), which P285 to P287 take on.

## Building and transforming

`JsonObject([name, value, ...])` and `JsonArray([value, ...])` make a
document of a list in brackets, an array of const as a call builds it
(1.1.235): an integer, a Boolean, a `Char`, a real, a string, a `Quad`,
a `Currency`, `nil` (null) and a `json` go in as they are, and any other
value with a JSON form (a record, an array, an enumeration, a set, an
object) as `JsonOf` writes it; a member's name is a string or a `Char`.
A list in brackets of strings or reals is no set, and has no type until
something takes it: `JsonEncode(['a', 'b'])` and `JsonOf(['a', 'b'])` are
refused when the program is compiled (1.1.297, P474; they used to stop at
run time, writing the list as a set), and a variable of an array type, or
`JsonEncode(JsonArray(['a', 'b']))`, is the way. A list of `Char`, `Byte` or
enumeration values is a set and is written as one.
`TJsonBuilder` writes one value by value:

```pascal
b := TJsonBuilder.Create;
b.BeginObject;
b.Name('list');
b.BeginArray;
b.Add(10); b.Add('x'); b.AddNull; b.AddNumber('1e3'); b.Add(j);
b.EndArray;
b.EndObject;
doc := b.Done;
```

`Add` takes a string, an integer, a `Double`, a `Boolean` or a `json`,
`AddNumber` a number's text, which is kept as written; `Done` reserves
the document once, at its size, and leaves the builder empty to start
again. A misuse raises `EJsonError`: a member's value with no name, a
name outside an object or after a name, a container closed by the other
kind, `Done` with one open or with no value, two values at the top
level, a name twice in an object (one by one up to 64 members, sorted
past them), a number's text that is no JSON number, a NaN or an
infinity, a string that is not UTF-8 or holds a noncharacter. A builder
is one routine's at a time: a call that finds another running in it
ends the program with `paslang: concurrent json builder use`, as a map
written by two does.

A document never changes, so these make a new one, and the old one is
still there for whoever reads it:

| Word | What it gives |
|---|---|
| `JsonSet(j, path, v)` | `j` with the value at the RFC 6901 pointer `path` made `v`, a `json`, a string, an integer, a `Double` or a `Boolean`: an object's member replaced, or added at its end when it has none; an array's element replaced, `-` appending; `''` the whole value |
| `JsonRemove(j, path)` | `j` without that member or element; the root is none |
| `JsonPatch(j, patch)` | `j` with the operations of the RFC 6902 patch done in turn (`add`, `remove`, `replace`, `move`, `copy`, `test`); one that fails raises `EJsonError` with its number and its place in the patch, `jeTest` for a test |
| `JsonMergePatch(j, patch)` | RFC 7396's merge of `patch` into `j`: a null takes a member out, an object merges, anything else replaces |
| `JsonClone(j)` | `j`'s value as a document of its own, which keeps the one it came from alive no longer |

An edit is one copy of the document with the change spliced in, its
containers' counts and spans made again; a merge writes its result
through a builder with a stack of its own, so nothing recurses however
deep the documents are ([`testdata/jsonbuild`](https://github.com/garacil/paslang/blob/main/testdata/jsonbuild.paslang), [`testdata/jsonmod`](https://github.com/garacil/paslang/blob/main/testdata/jsonmod.paslang), which
holds RFC 6902's and RFC 7396's examples).

## Streams

A reader takes a stream's values one by one, and a writer writes them,
as Go's `jsontext.Decoder` and `Encoder` do (1.1.237):

```pascal
r := JsonReader(fd);          { or JsonReader(text), JsonReader(source) }
r.Lines := True;              { NDJSON: a value a line }
while JsonRead(r, rec) do     { rec of any type with a JSON form, or a json }
  Handle(rec);

w := JsonWriter(fd);          { or JsonWriter, of memory; JsonWriter(sink) }
JsonWrite(w, rec);            { the value and a line feed, out at once }
```

| Word | What it does |
|---|---|
| `JsonReader(text)`, `JsonReader(fd)`, `JsonReader(source)` | a reader of a string, of a descriptor, or of a routine value `function: string` that gives the next bytes, `''` at the end |
| `JsonRead(r, x)` | the next value into `x`, a `json` or a variable of any type with a JSON form (decoded as `JsonDecode` decodes); `False` after the last |
| `TryJsonRead(r, x, err)` | the same, its error in `err` instead of raised: `False` with `err` `nil` at the end |
| `r.Lines`, `r.Seq` | NDJSON, a value a line; an RFC 7464 sequence, a value after each RS |
| `r.Ms` | each read's deadline in milliseconds, 0 none: `jeIO` when it passes, and the read can be made again |
| `r.MaxValue` | the longest value a reader of a descriptor or a source keeps, 64 MiB by default: `jeTooLarge` past it |
| `r.Options` | the parse's options; `MaxBytes` is the most the whole stream gives |
| `r.Peek`, `r.Next` | the next token's kind (`jtkEnd`, `jtkNull` … `jtkBeginObject`, `jtkEndArray`), only looked at or read |
| `r.Token`, `r.AsString`, `r.AsNumber` | the scalar last read, as a `json`, a string (a name too), a number's text |
| `r.Value`, `r.Skip` | the next value whole, as a document, or read past |
| `r.Depth`, `r.Offset`, `r.Line`, `r.Column`, `r.Path` | where the reader is: the open containers, the next byte's place, its line and column, the JSON Pointer of the last member or element |
| `JsonWriter`, `JsonWriter(fd)`, `JsonWriter(sink)` | a writer of memory (`w.Text` takes what it wrote), of a descriptor, or of a routine value `function(const S: string): Boolean` that takes the bytes, `False` to stop |
| `JsonWrite(w, x)` | `x`, a `json` or a value of any type with a JSON form, written by its type's encoder straight into the writer's buffer: at the top level a value and a line feed, in a sequence (`w.Seq`) RS before it; inside an array the next element, inside an object the value of the name just written |
| `w.Token(r)` | the token `r` read last, written as it was read, as Go's `Encoder.WriteToken` writes a `Decoder`'s token (1.1.280): `while r.Next <> jtkEnd do w.Token(r)` writes a text again a token at a time; a token `r` read in place goes out as its bytes, and a name twice in an object raises `jeDuplicate` |
| `w.BeginObject`, `w.Name`, `w.Add`, `w.AddNull`, `w.AddNumber`, `w.EndArray`… | a value a token at a time, as `TJsonBuilder`'s words; a name twice in an object, a value with no name, a container closed by the other kind raise `EJsonError` and leave the writer as it was |
| `w.Members(keys, values)` | write pairs from two arrays of strings in order, as successive calls to `w.Name(keys[i])` and `w.Add(values[i])` |
| `w.TakeText(s)` | take the same bytes as `w.Text` into a string variable, reusing its storage when possible |
| `w.Buffered`, `w.Flush`, `w.Ms`, `w.Options` | the bytes out at `Flush` or when the buffer is three quarters full, instead of after each value; a deadline for each write; the indent, `EscapeHtml` and `Canonical` of what comes next |

A memory writer can produce many independent messages. Create it once,
then repeat the following steps for each message.

```pascal
w.BeginObject;
w.Members(['caller', 'callee'], [caller, callee]);
w.Name('duration');
w.Add(seconds);
w.EndObject;
w.TakeText(message);
```

`Members` requires equal lengths. A mismatch raises `jeSyntax` before
writing anything. Two empty arrays do nothing. The writer checks each
name against the whole current object, including names written through
`Name` and `Token`. On error it keeps every successful token. After
a duplicate name you can give another name. After an invalid string
value the name still stands, so use `Add` to supply a corrected value.
The same UTF-8 and I-JSON checks apply as for individual calls.

`TakeText` requires a memory writer with all containers closed. It
includes the final line feed and empties the buffer. A copy of the
previous message keeps its bytes even if the new message has the same
length. A failed call leaves the destination unchanged.

A read that waits parks its routine and leaves the thread to the others,
as any read of paslang's does; a reader of a regular file reads it
straight. Memory is what one value needs: the buffer grows only while a
value does not fit, never past `MaxValue`, and goes back to 64 KiB after
it. A value is given as soon as its last byte comes, so a request and its
answer go back and forth over one connection. The parser reads each
value where it lies, and an error carries its place in the stream: its
`Offset` from the stream's first byte, its line and column, and the
pointer inside the value; among tokens, in Go's Decoder's words, at
its offsets (`[tru]` is invalid character ']' in literal true
(expecting 'e'), `[1,2,]` the comma at the start of a value, 1.1.284).
In NDJSON an error leaves the reader at the
next line, and in a sequence at the next RS, so one bad line costs that
line; in a plain stream, or among tokens, the error stays and every read
raises it again, as Go's `Decoder` keeps its first. A typed read whose
value does not fit the type raises `jeType` (or `jeRange`, `jeMissing`)
at the value's place and goes on after it.

A writer flushes after each value at the top level, as Go's `Encoder`
does, or, `Buffered`, when its 64 KiB are three quarters full and at
`Flush`: one system call for many small values, as a Go `Encoder` over a
`bufio.Writer`. A write that fails raises `EJsonError` of kind `jeIO`,
and what was not written stays; a pipe or a socket whose reader has gone
is `write: broken pipe`, an error the program handles (1.1.236). Neither
a reader nor a writer closes its descriptor. Each is one routine's at a
time, and one that finds another inside it ends the program with
`paslang: concurrent json reader use` (or `writer`). [`testdata/jsonstream`](https://github.com/garacil/paslang/blob/main/testdata/jsonstream.paslang)
reads texts, pipes and a source that gives a byte at a time, NDJSON and
sequences with their errors, tokens and typed elements, and writes in
every way; [`testdata/jsonpark`](https://github.com/garacil/paslang/blob/main/testdata/jsonpark.paslang) reads while 32 routines parse, a byte at
a time from pipes and sockets, 2000 requests and answers over Unix
socket pairs and over TCP, a regular file, a reader handed through a
channel and one parked while the collector runs.

[`examples/jsonstream.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonstream.paslang), a small NDJSON service:

```pascal
{ JSON streams: a service that answers requests over a connection, a
  request and its answer an NDJSON line each. The server reads each
  request into a record as it comes and writes its answer at once; the
  client writes a request and reads its answer; both park while they
  wait. A request that does not fit the record is answered with its
  error, and the server goes on at the next line. }
program jsonstream;

uses
  pasnet;

type
  TRequest = record
    Id: Integer json 'id';
    Op: string json 'op';
    Args: array of Double json 'args';
  end;

  TAnswer = record
    Id: Integer json 'id';
    Value: Double json 'value' omitzero;
    Error: string json 'error' omitempty;
  end;

var
  done: waitgroup;

procedure Serve(Fd: Integer);
var
  r: TJsonReader;
  w: TJsonWriter;
  q: TRequest;
  a: TAnswer;
  e: EJsonError;
  i: Integer;
begin
  r := JsonReader(Fd);
  r.Lines := True;
  w := JsonWriter(Fd);
  while True do
  begin
    q := Default(TRequest);
    a := Default(TAnswer);
    if TryJsonRead(r, q, e) then
    begin
      a.Id := q.Id;
      if q.Op = 'sum' then
        for i := 0 to High(q.Args) do
          a.Value := a.Value + q.Args[i]
      else if (q.Op = 'div') and (Length(q.Args) = 2) and (q.Args[1] <> 0) then
        a.Value := q.Args[0] / q.Args[1]
      else
        a.Error := 'cannot ' + q.Op;
    end
    else if e <> nil then
      a.Error := e.Message
    else
      Break;
    JsonWrite(w, a);
  end;
  TcpClose(Fd);
  done.Done;
end;

var
  client, server: Integer;
  r: TJsonReader;
  w: TJsonWriter;
  a: TAnswer;

procedure Ask(const Request: string);
begin
  JsonWrite(w, JsonParse(Request));
  if JsonRead(r, a) then
    WriteLn(Request, ' -> ', JsonEncode(a));
end;

begin
  if not UnixPair(client, server) then
    Halt(1);
  done.Add(1);
  pas Serve(server);
  w := JsonWriter(client);
  r := JsonReader(client);
  r.Lines := True;
  Ask('{"id":1,"op":"sum","args":[1,2,3.5]}');
  Ask('{"id":2,"op":"div","args":[1,8]}');
  Ask('{"id":3,"op":"div","args":[1,0]}');
  Ask('{"id":"four","op":"sum"}');
  Ask('{"id":5,"op":"sum","args":[]}');
  TcpClose(client);
  done.Wait;
end.
```

prints

```
{"id":1,"op":"sum","args":[1,2,3.5]} -> {"id":1,"value":6.5}
{"id":2,"op":"div","args":[1,8]} -> {"id":2,"value":0.125}
{"id":3,"op":"div","args":[1,0]} -> {"id":3,"error":"cannot div"}
{"id":"four","op":"sum"} -> {"id":0,"error":"json: cannot decode \"four\" into Integer at 4:7 (byte 109) within \"/id\""}
{"id":5,"op":"sum","args":[]} -> {"id":5}
```

## A JSON-RPC service

[`examples/jsonrpc.paslang`](https://github.com/garacil/paslang/blob/main/examples/jsonrpc.paslang) serves JSON-RPC 2.0 over NDJSON on TCP, a
request and its answer a line each, as the specification says
(jsonrpc.org/specification, `docs/ref/json/jsonrpc-2.0-specification.html`):
one routine a connection reads each request into a record, calls the
method and writes the answer, a record too; a batch gets an array of
answers, a notification none, and the four errors the specification
names come where it says. Its self-test sends the specification's
examples of section 7 from 2000 connections at once and holds every
answer to the one the specification gives (both machines, in make
check):

```pascal
{ JSON-RPC 2.0 over NDJSON on TCP (P210), as its specification says
  (jsonrpc.org/specification): a request and its answer a line each.
  One routine a connection reads each line as it comes (a TJsonReader
  of the socket, Lines), decodes a request into a record, calls the
  method and writes the answer, a record too (a TJsonWriter of the
  socket); a batch, an array of requests, gets an array of answers in
  their order; a notification, a request with no id, none. The methods
  of the specification's examples: subtract, its params by position or
  by name, sum and get_data; its errors: -32700 for a line that is no
  JSON, -32600 for a request that is none, -32601 for a method that is
  not there, -32602 for params that do not fit.

    jsonrpc [port]          serve (4000 by default) until killed
    jsonrpc -selftest [n]   n client routines (2000 by default), each on
                            its own connection sending the examples of
                            the specification's section 7 and checking
                            every answer; prints the totals

  make check runs the self-test on both machines. }
program jsonrpc;

uses pasnet, paslib;

type
  TRequest = record
    Version: string json 'jsonrpc';
    Method: string json 'method';
    Params: json json 'params';
    Id: json json 'id';
  end;

  TNamed = record                 { subtract's params by name }
    Minuend: Double json 'minuend';
    Subtrahend: Double json 'subtrahend';
  end;

  TAnswer = record
    Version: string json 'jsonrpc';
    Value: json json 'result';
    Id: json json 'id';
  end;

  TError = record
    Code: Integer json 'code';
    Message: string json 'message';
  end;

  TFailure = record
    Version: string json 'jsonrpc';
    Error: TError json 'error';
    Id: json json 'id';
  end;

var
  calls, answers, bad: Integer;   { the counters, AtomicAdd from every routine }
  done: WaitGroup;

procedure Fail(var F: TFailure; Code: Integer; const Message: string; Id: json);
begin
  F.Version := '2.0';
  F.Error.Code := Code;
  F.Error.Message := Message;
  F.Id := Id;
end;

{ The answer to the request J: 0 none (a notification), 1 A, 2 F. }
function Respond(J: json; var A: TAnswer; var F: TFailure): Integer;
var
  q: TRequest;
  named: TNamed;
  nums: array of Double;
  e: EJsonError;
  v: json;
  x: Double;
  i: Integer;
  known, fits, notify: Boolean;
begin
  AtomicAdd(@calls, 1);
  if (J.Kind <> jkObject) or not TryJsonDecode(J, q, e) or (q.Version <> '2.0') or
    (q.Method = '') or not (('method' in J) and (J['method'].Kind = jkString)) then
  begin
    Fail(F, -32600, 'Invalid Request', nil);
    Result := 2;
    Exit;
  end;
  notify := not ('id' in J);
  known := True;
  fits := False;
  v := nil;
  if q.Method = 'subtract' then
  begin
    if (q.Params <> nil) and (q.Params.Kind = jkArray) and TryJsonDecode(q.Params, nums, e) and
      (Length(nums) = 2) then
    begin
      v := JsonOf(nums[0] - nums[1]);
      fits := True;
    end
    else if (q.Params <> nil) and (q.Params.Kind = jkObject) and ('minuend' in q.Params) and
      ('subtrahend' in q.Params) and TryJsonDecode(q.Params, named, e) then
    begin
      v := JsonOf(named.Minuend - named.Subtrahend);
      fits := True;
    end;
  end
  else if q.Method = 'sum' then
  begin
    if (q.Params <> nil) and (q.Params.Kind = jkArray) and TryJsonDecode(q.Params, nums, e) then
    begin
      x := 0;
      for i := 0 to High(nums) do
        x := x + nums[i];
      v := JsonOf(x);
      fits := True;
    end;
  end
  else if q.Method = 'get_data' then
  begin
    v := JsonArray(['hello', 5]);
    fits := True;
  end
  else
    known := False;
  if notify then
  begin
    Result := 0;
    Exit;
  end;
  if not known then
  begin
    Fail(F, -32601, 'Method not found', q.Id);
    Result := 2;
  end
  else if not fits then
  begin
    Fail(F, -32602, 'Invalid params', q.Id);
    Result := 2;
  end
  else
  begin
    A.Version := '2.0';
    A.Value := v;
    A.Id := q.Id;
    Result := 1;
  end;
end;

{ One connection: a line read, its answer written, until the peer
  closes. An answer is counted before it is written: its client reads
  it, ends and the self-test prints the totals, and a count after the
  write could come after the print. }
procedure Serve(C: Integer);
var
  r: TJsonReader;
  w: TJsonWriter;
  j: json;
  e: EJsonError;
  a: TAnswer;
  f: TFailure;
  replies: array of json;
  i, n: Integer;
begin
  r := JsonReader(C);
  r.Lines := True;
  w := JsonWriter(C);
  while True do
  begin
    if not TryJsonRead(r, j, e) then
    begin
      if (e = nil) or (e.Kind = jeIO) then
        Break;
      AtomicAdd(@calls, 1);
      Fail(f, -32700, 'Parse error', nil);
      AtomicAdd(@answers, 1);
      JsonWrite(w, f);
      Continue;
    end;
    if (j <> nil) and (j.Kind = jkArray) and (Length(j) > 0) then
    begin
      { a batch: its answers in an array, nothing when every one is a
        notification }
      replies := nil;
      n := 0;
      for i := 0 to Length(j) - 1 do
        case Respond(j[i], a, f) of
          1: begin SetLength(replies, n + 1); replies[n] := JsonOf(a); n := n + 1; end;
          2: begin SetLength(replies, n + 1); replies[n] := JsonOf(f); n := n + 1; end;
        end;
      if n > 0 then
      begin
        AtomicAdd(@answers, 1);
        w.BeginArray;
        for i := 0 to n - 1 do
          w.Add(replies[i]);
        w.EndArray;
      end;
    end
    else
      case Respond(j, a, f) of
        1: begin AtomicAdd(@answers, 1); JsonWrite(w, a); end;
        2: begin AtomicAdd(@answers, 1); JsonWrite(w, f); end;
      end;
  end;
  TcpClose(C);
end;

procedure Listen(L: Integer);
var
  c: Integer;
begin
  while True do
  begin
    c := TcpAccept(L);
    if c < 0 then
      Break;
    pas Serve(c);
  end;
end;

const
  { The specification's section 7, each line a request and the answer
    it gets, '' for none; a batch of several lines there is one line
    here, as NDJSON has it. }
  Script: array[0..15, 0..1] of string = (
    ('{"jsonrpc": "2.0", "method": "subtract", "params": [42, 23], "id": 1}',
     '{"jsonrpc": "2.0", "result": 19, "id": 1}'),
    ('{"jsonrpc": "2.0", "method": "subtract", "params": [23, 42], "id": 2}',
     '{"jsonrpc": "2.0", "result": -19, "id": 2}'),
    ('{"jsonrpc": "2.0", "method": "subtract", "params": {"subtrahend": 23, "minuend": 42}, "id": 3}',
     '{"jsonrpc": "2.0", "result": 19, "id": 3}'),
    ('{"jsonrpc": "2.0", "method": "subtract", "params": {"minuend": 42, "subtrahend": 23}, "id": 4}',
     '{"jsonrpc": "2.0", "result": 19, "id": 4}'),
    ('{"jsonrpc": "2.0", "method": "update", "params": [1,2,3,4,5]}', ''),
    ('{"jsonrpc": "2.0", "method": "foobar"}', ''),
    ('{"jsonrpc": "2.0", "method": "foobar", "id": "1"}',
     '{"jsonrpc": "2.0", "error": {"code": -32601, "message": "Method not found"}, "id": "1"}'),
    ('{"jsonrpc": "2.0", "method": "foobar, "params": "bar", "baz]',
     '{"jsonrpc": "2.0", "error": {"code": -32700, "message": "Parse error"}, "id": null}'),
    ('{"jsonrpc": "2.0", "method": 1, "params": "bar"}',
     '{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}'),
    ('[{"jsonrpc": "2.0", "method": "sum", "params": [1,2,4], "id": "1"}, {"jsonrpc": "2.0", "method"]',
     '{"jsonrpc": "2.0", "error": {"code": -32700, "message": "Parse error"}, "id": null}'),
    ('[]', '{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}'),
    ('[1]', '[{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}]'),
    ('[1,2,3]', '[{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null},' +
     '{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null},' +
     '{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}]'),
    ('[{"jsonrpc": "2.0", "method": "sum", "params": [1,2,4], "id": "1"}, ' +
     '{"jsonrpc": "2.0", "method": "notify_hello", "params": [7]}, ' +
     '{"jsonrpc": "2.0", "method": "subtract", "params": [42,23], "id": "2"}, {"foo": "boo"}, ' +
     '{"jsonrpc": "2.0", "method": "foo.get", "params": {"name": "myself"}, "id": "5"}, ' +
     '{"jsonrpc": "2.0", "method": "get_data", "id": "9"}]',
     '[{"jsonrpc": "2.0", "result": 7, "id": "1"}, {"jsonrpc": "2.0", "result": 19, "id": "2"}, ' +
     '{"jsonrpc": "2.0", "error": {"code": -32600, "message": "Invalid Request"}, "id": null}, ' +
     '{"jsonrpc": "2.0", "error": {"code": -32601, "message": "Method not found"}, "id": "5"}, ' +
     '{"jsonrpc": "2.0", "result": ["hello", 5], "id": "9"}]'),
    ('[{"jsonrpc": "2.0", "method": "notify_sum", "params": [1,2,4]}, ' +
     '{"jsonrpc": "2.0", "method": "notify_hello", "params": [7]}]', ''),
    ('{"jsonrpc": "2.0", "method": "sum", "params": [1.5, 2.5], "id": "last"}',
     '{"jsonrpc": "2.0", "result": 4, "id": "last"}'));

function StrToIntDef(const S: string; Def: Integer): Integer;
var
  v, i: Integer;
begin
  v := 0;
  if S = '' then
  begin
    Result := Def;
    Exit;
  end;
  for i := 1 to Length(S) do
  begin
    if (S[i] < '0') or (S[i] > '9') then
    begin
      Result := Def;
      Exit;
    end;
    v := v * 10 + Ord(S[i]) - 48;
  end;
  Result := v;
end;

{ A client of the self-test: the script on one connection, each answer
  read and held to the one the specification gives, as a value. }
procedure Client(Port: Integer);
var
  c, k: Integer;
  r: TJsonReader;
  got: json;
begin
  c := TcpConnectTo('127.0.0.1', Port);
  if c < 0 then
  begin
    AtomicAdd(@bad, 1);
    done.Done;
    Exit;
  end;
  r := JsonReader(c);
  r.Lines := True;
  for k := 0 to High(Script) do
  begin
    if TcpWrite(c, Script[k, 0] + #10) < 0 then
    begin
      AtomicAdd(@bad, 1);
      Break;
    end;
    if Script[k, 1] = '' then
      Continue;
    if not JsonRead(r, got) or (got <> JsonParse(Script[k, 1])) then
    begin
      AtomicAdd(@bad, 1);
      Break;
    end;
  end;
  TcpClose(c);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  l, i, lim: Integer;
begin
  lim := RaiseFdLimit;
  if lim < 2 * N + 64 then
    N := (lim - 64) div 2;
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('jsonrpc: cannot listen');
    Halt(1);
  end;
  pas Listen(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(TcpPort(l));
  done.Wait;
  WriteLn(N, ' clients, ', calls, ' calls, ', answers, ' answers, ', bad, ' bad');
  if bad <> 0 then
    Halt(1);
  Halt(0);                { the server routine parks for ever: end without waiting for it }
end;

var
  port, l: Integer;
begin
  if (ParamCount >= 1) and (ParamStr(1) = '-selftest') then
  begin
    if ParamCount >= 2 then
      SelfTest(StrToIntDef(ParamStr(2), 2000))
    else
      SelfTest(2000);
    Exit;
  end;
  port := 4000;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 4000);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('jsonrpc: cannot listen on port ', port);
    Halt(1);
  end;
  WriteLn('jsonrpc: listening on port ', TcpPort(l), ' (JSON-RPC 2.0, a request a line)');
  Listen(l);
end.
```

prints

```
2000 clients, 48000 calls, 26000 answers, 0 bad
```

[`examples/httpd`](https://github.com/garacil/paslang/blob/main/examples/httpd.paslang) answers `GET /stats.json` with its counters, `JsonOf`
of a record, and its self-test reads them back into the record;
[`examples/kvstore`](https://github.com/garacil/paslang/blob/main/examples/kvstore.paslang) stores json documents as their text and names each
by the SHA-256 of its canonical form ([§11](Maps-Trees-Heaps-and-the-Store)).

## Constants

A typed constant of `json` is the text of its value, and the compiler
parses it when it compiles (1.1.238), with the parser `JsonParse` runs:
a constant the program can hold is one `JsonParse` takes, and one it
cannot is an error of the compile, with the parser's words, at its
line and column inside the literal:

```pascal
const
  Defaults: json = '{"retries":3,"hosts":["a","b"]}';
  Nothing: json = nil;                  { null }
```

```
paslangc: json constant: invalid character '}' at start of value within "/a" at 3:19 in prog.paslang
```

The value is made once, before the main block and its class
constructors run (in a unit, its initialization), and read as a
variable; a routine's constant is made once too. A text made of pieces
(`'a' + #10 + 'b'`) is one text, its error placed at the byte of it
when the pieces are not side by side. `JsonParse('...')` of a constant
string is the same: parsed when compiling, made once, the same document
each time it is read, one for each text in a unit; with options, or of
a text that varies, it is the call it was, and its error the program's
(`TryJsonParse` too). A unit's constant in its interface is a program's
through the unit, made by the unit. The compiler links `pasjson` for
this (Regla 15 took Free Pascal out of its build, so the core parser is
the compiler's too): [`scripts/check_jsonconst.py`](https://github.com/garacil/paslang/blob/main/scripts/check_jsonconst.py) writes every document
of JSONTestSuite, of Go's corpus and of `check_json.py`'s cases as a
constant and holds what the compile takes, makes and refuses, and
where, to `JsonParse` ([`testdata/jsonconst`](https://github.com/garacil/paslang/blob/main/testdata/jsonconst.paslang), [`testdata/jsonconstbad`](https://github.com/garacil/paslang/tree/main/testdata/jsonconstbad),
[`testdata/units/jsonconstu`](https://github.com/garacil/paslang/blob/main/testdata/units/jsonconstu.paslang)).

## Speed

The text is scanned 64 bytes at a time by the kernel of the processor
(`PasJsonIndex`, P202: AVX2, SSE2 or NEON, [§14](Strings-and-Hashing) and [Kernels and -cpu](Kernels)), the
document reserved once at the size the scan counts, and filled a token
at a time, the common strings, integers and literals with no call.
`JsonValid` checks a text in the scan's pass and one more over its
index, with no document; a reader of a text reads a token where it lies
and a writer's `Token` copies such a token as its bytes; a typed decode
undoes a string's escapes in place (P211). A document is written in one
pass into a string that grows. RFC 8785's form sorts an object's names
only when they are not in order already and remembers the order of the
last eight shapes of object it sorted.

On an AMD Ryzen 7 4800H (Zen 2), [`scripts/bench/b37json`](https://github.com/garacil/paslang/blob/main/scripts/bench/b37json.paslang) does each
operation ten times on each file of Go's corpus, against Go 1.27's
`encoding/json/v2`, `jsontext` and `v1`; the median of fifteen
alternating rounds, paslang's time over Go's, from the file where
paslang does best to the one where it does least well (`make bench`
holds each file to its budget, and `scripts/bench/rounds.py b37json`
shows them all):

| Operation | Go's side | -cpu native | -cpu base |
|---|---|---|---|
| parse | v2's `Unmarshal` into `any`, walked | 0.28 to 0.61 | 0.30 to 0.66 |
| parse1 | v1's | 0.15 to 0.49 | 0.17 to 0.41 |
| valid | `jsontext.Value.IsValid` | 0.50 to 0.89 | 0.61 to 0.92 |
| valid1 | v1's `Valid` | 0.66 to 0.87 | 0.72 to 0.94 |
| decode | v2's `Unmarshal` into the file's types | 0.52 to 0.86 | 0.53 to 0.88 |
| decode1 | v1's | 0.42 to 0.73 | 0.42 to 0.74 |
| encode | v2's `Marshal` of them | 0.51 to 0.89 | 0.52 to 0.90 |
| encode1 | v1's | 0.49 to 0.87 | 0.53 to 0.89 |
| compact | v2's `Marshal` of the `any` | 0.24 to 0.50 | 0.24 to 0.54 |
| compact1 | v1's | 0.20 to 0.51 | 0.21 to 0.53 |
| pretty | v2's with `WithIndent` | 0.24 to 0.51 | 0.30 to 0.53 |
| pretty1 | v1's `MarshalIndent` | 0.21 to 0.44 | 0.23 to 0.43 |
| canonical | `jsontext.Value.Canonicalize` | 0.46 to 0.82 | 0.44 to 0.88 |
| build | `jsontext` `Decoder` tokens into an `Encoder` | 0.49 to 0.94 | 0.51 to 0.93 |

---

_[The manual](Manual) · Chapter 12 of 22 · ← [11. Maps](Maps-Trees-Heaps-and-the-Store) · [13. Sync: mutex, rwmutex, waitgroup, cond, once](Sync) →_
