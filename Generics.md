# 8. Generics

_[The manual](Manual) · Chapter 8 of 21 · ← [7. Classes and interfaces](Classes-and-Interfaces) · [9. Errors: raise, try, finally](Errors) →_

[`examples/generics.paslang`](https://github.com/garacil/paslang/blob/main/examples/generics.paslang):

```pascal
{ A generic record and two specializations of it. }
program generics;

type
  generic TPair<T> = record
    First, Second: T;
  end;
  TIntPair = specialize TPair<Integer>;
  TStrPair = specialize TPair<string>;

var
  ip: TIntPair;
  sp: TStrPair;

begin
  ip.First := 1;
  ip.Second := 2;
  sp.First := 'a';
  sp.Second := 'b';
  WriteLn(ip.First + ip.Second);     { 3 }
  WriteLn(sp.First + sp.Second);     { ab }
end.
```

prints

```
3
ab
```

`generic Name<T> = ...` declares a template and `specialize Name<Type>`
makes a concrete type from it. Its identity is the template declaration
and argument type, not a generated name. Repeating an instantiation,
using an alias for its argument, or importing it through another unit
still gives the same type. Different declarations remain different
even when their names and layouts match. Synthetic instance spellings
are not source declarations and cannot hide a user's names. Compiled
interfaces preserve every exported type alias, not just the first
spelling of a type (`genericlocal`, `units/genericuse`, `aliasuse`).

A generic is a record with one type parameter (1.0.146): `generic
TStack<T> = class` is refused, `generic record`, and `<K, V>` is a
syntax error at the comma. `T` goes wherever a type goes in the fields,
`Items: array of T` too, and the argument of `specialize` is any type:
`specialize TPair<array of Integer>`, or another specialization,
`specialize TPair<TIntPair>`, whose `First.First` is then a field of a
field.

---

_[The manual](Manual) · Chapter 8 of 21 · ← [7. Classes and interfaces](Classes-and-Interfaces) · [9. Errors: raise, try, finally](Errors) →_
