# The paslang programmer's manual

paslang is Pascal with the good parts of Go underneath: 64-bit integers,
UTF-8 strings, routines that park instead of blocking a thread, channels,
a hash map in the language, and the sync types of a modern runtime. The
compiler, `paslangc`, emits native code for GNU/Linux on amd64 and arm64.
A program does not link libc, and a garbage collector gives back the
memory it no longer reaches.

Every program in this manual lives in [`examples/`](https://github.com/garacil/paslang/tree/main/examples) with the output it must
print beside it. `make check` compiles and runs them all, so what you read
here is what the compiler does today. Where a section says "prints", the
text that follows is the exact output.

## Chapters

1. **[Getting started](Getting-Started)**
2. **[Programs and units](Programs-and-Units)**
   - [Packages](Programs-and-Units#packages)
   - [Conditional compilation](Programs-and-Units#conditional-compilation)
3. **[Values and types](Values-and-Types)**
   - [Operators, bits and compound assignment](Values-and-Types#operators-bits-and-compound-assignment)
   - [Bit words](Values-and-Types#bit-words)
   - [Carry, rotations and shifts](Values-and-Types#carry-rotations-and-shifts)
   - [Views: x as T](Values-and-Types#views-x-as-t)
   - [Logic on whole blocks](Values-and-Types#logic-on-whole-blocks)
   - [Wide arithmetic](Values-and-Types#wide-arithmetic)
   - [Memory words](Values-and-Types#memory-words)
   - [Vectors: V128 and V256](Values-and-Types#vectors-v128-and-v256)
   - [The machine's words](Values-and-Types#the-machines-words)
   - [Inline assembly](Values-and-Types#inline-assembly)
4. **[Control flow](Control-Flow)**
5. **[Routines](Routines)**
   - [array of const](Routines#array-of-const)
   - [Closures](Routines#closures)
6. **[Records, pointers, arrays and slices](Records-Pointers-Arrays-and-Slices)**
   - [Pointers and views](Records-Pointers-Arrays-and-Slices#pointers-and-views)
   - [Checking pointers](Records-Pointers-Arrays-and-Slices#checking-pointers)
7. **[Classes and interfaces](Classes-and-Interfaces)**
   - [TObject, the root of every class](Classes-and-Interfaces#tobject-the-root-of-every-class)
   - [Class methods, class references and class variables](Classes-and-Interfaces#class-methods-class-references-and-class-variables)
   - [Helpers](Classes-and-Interfaces#helpers)
   - [Published properties](Classes-and-Interfaces#published-properties)
8. **[Generics](Generics)**
9. **[Errors: raise, try, finally](Errors)**
   - [Exception objects](Errors#exception-objects)
   - [Classes and exceptions together](Errors#classes-and-exceptions-together)
10. **[Routines that run concurrently: pas, channels, select](Concurrency)**
   - [Fan-in with select](Concurrency#fan-in-with-select)
   - [A timeout, and two arms ready at once](Concurrency#a-timeout-and-two-arms-ready-at-once)
   - [A worker pool](Concurrency#a-worker-pool)
11. **[Maps](Maps-Trees-Heaps-and-the-Store)**
   - [Trees: the ordered map and set](Maps-Trees-Heaps-and-the-Store#trees-the-ordered-map-and-set)
   - [Heaps](Maps-Trees-Heaps-and-the-Store#heaps)
   - [The store](Maps-Trees-Heaps-and-the-Store#the-store)
12. **[Sync: mutex, rwmutex, waitgroup, cond, once](Sync)**
   - [A map and routines together](Sync#a-map-and-routines-together)
13. **[Strings and hashing](Strings-and-Hashing)**
   - [The algorithms](Strings-and-Hashing#the-algorithms)
   - [Hashing anything](Strings-and-Hashing#hashing-anything)
   - [How the words are made](Strings-and-Hashing#how-the-words-are-made)
14. **[Reals and the calculation set](Reals-and-the-Calculation-Set)**
15. **[The core library and pasnet](Core-Library-and-Network)**
16. **[The clock, chance and order](Clock-Chance-and-Order)**
17. **[SysUtils](SysUtils)**
   - [API design inventory](SysUtils#api-design-inventory)
   - [Exact decimal Currency](SysUtils#exact-decimal-currency)
18. **[The runtime model](Runtime-Model)**
   - [Runtime words](Runtime-Model#runtime-words)
   - [The debugger inside the executable](Runtime-Model#the-debugger-inside-the-executable)
   - [The console](Runtime-Model#the-console)
19. **[Limits and differences from other Pascals](Limits-and-Differences)**
20. **[Reserved words](Reserved-Words)**
21. **[Command reference](Command-Reference)**

The same manual, with the design chapters, is one HTML page in the repository: [`docs/manual/index.html`](https://github.com/garacil/paslang/blob/main/docs/manual/index.html) (download it and open it in a browser; `make manual` writes it).
