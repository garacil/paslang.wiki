# 20. Reserved words

_[The manual](Manual) · Chapter 20 of 21 · ← [19. Limits and differences from other Pascals](Limits-and-Differences) · [21. Command reference](Command-Reference) →_

The lexer reserves these words, in any case of letters; none can name
a variable, a type or a routine, and one where a name goes says so:
`sleep is a reserved word, not a name at 5:3`.

The Pascal set: `and array as asm assembler begin case class const
constructor destructor div do downto else end except exit false
finally for function generic halt if implementation in inherited
initialization finalization interface is mod nil not object of or out
procedure program property raise read record repeat set shl shr
specialize string then to true try type unit until uses var virtual
while with xor`, and `break continue`.

Names that other Pascals predeclare and paslang reserves: `integer
boolean new write writeln readln`.

The paslang additions: `pas chan makechan send recv close select map
lock once mutex rwmutex waitgroup cond sleep safe tree heap store`, and
`package contains` (Delphi's, [§2](Programs-and-Units)).

Every predefined name is reserved as well (1.0.138; from 1.0.131 to
1.0.137 only the words added since 1.0.131 were, and the older ones could
be declared and hid the builtin, at times in silence and wrongly: a
`function Length` was ignored). Each still means what it means only in
its place:

- the bit operators `nand nor xnor andnot sar rol ror`;
- the declaration words `forward overload override abstract public
  private published protected strict operator inline cdecl nostackframe`,
  and `packed`, which has no place at all: it is refused everywhere ([§19](Limits-and-Differences));
- the slice words `Append` and `Cap`;
- the ordinal, string, slice, map and memory words `Ord Chr Succ Pred Low
  High Odd SizeOf Length Copy Delete Clear TryGet Default Assigned
  SetLength Inc Dec GetMem FreeMem Move FillChar CompareByte IndexByte
  View MemBase MemSize MemEnd`, and Pascal's string words `Pos Insert Concat UpCase LowerCase
  StringOfChar Str Val` (1.1.10);
- the tree, heap and store words (§11): `Rank KeyAt PopLow PopHigh Split
  Join Include Exclude Push Pop StoreOpen StorePut StoreGet StoreDelete
  StoreSync StoreClose StoreAbandon`, and the types `tree`, `heap` and
  `store` are keywords;
- the hash words (§13): `Hex Md5 Sha1 Sha224 Sha256 Sha384 Sha512
  Sha3_224 Sha3_256 Sha3_384 Sha3_512 HmacMd5 HmacSha1 HmacSha224
  HmacSha256 HmacSha384 HmacSha512 Crc32 Crc32c Adler32 Fnv1a32 Fnv1a64
  Murmur3 SipHash MerkleRoot MerkleProof MerkleCheck` (the table in §13,
  The algorithms, says what each computes and what it is for);
- the calculation set (§14): `Abs Sqr Sqrt Trunc Round Int Frac Floor
  Ceil Min Max Pi Exp Ln LnXP1 Log10 Log2 LogN Power Hypot Ldexp Poly
  Sin Cos Tan Cot Sec Csc ArcSin ArcCos ArcTan ArcTan2 ArcCot ArcSec
  ArcCsc Sinh Cosh Tanh ArcSinh ArcCosh ArcTanh IsNan IsInfinite`;
- the program's, the debugger's and the runtime's words `ParamStr
  ParamCount SrcLine ErrOutput Syscall Amd64 GcCollect HeapStat HeapCheck
  HeapMaskOf DumpLocals Breakpoint BreakCount BreakPC ContinueBreak
  XxHash32 XxHash64 XxHash3 Nanotime Pause GId GCount Gosched Goyield
  ReadyG CanSpin SpinLock SpinUnlock ParkMarked ParkUnlock QSplice QWait
  QWaitBack QWaitFront QWake1 QWakeFirst WaitFd WaitIo WaitMs WaitFront
  WaitPush WaitTake`;
- the network words `NetListen NetAccept NetConnect NetClose NetRead
  NetWrite NetPort` and the RTTI words `PropKind GetPropInt GetPropStr
  SetPropInt SetPropStr SetPropMeth CallProp`;
- Carry's: `Carry CarryOn CarryOff CarryFlip`;
- the rotations and shifts: `RotateLeft RotateRight RotateLeftToCarry
  RotateRightToCarry RotateLeftThroughCarry RotateRightThroughCarry
  ShiftLeft ShiftRight ShiftRightSigned ShiftLeftToCarry
  ShiftRightToCarry ShiftRightSignedToCarry FunnelLeft FunnelRight`;
- the bit words: `IsBitSet SetBit ToggleBit GetBits SetBits PopCount
  LeadingZeros TrailingZeros ReverseBits ByteSwap AtomicSetBit
  AtomicClearBit`;
- the wide arithmetic: `MulHi MulHiS Mul128 DivMod128 AddCarry SubBorrow
  AddOverflow SubOverflow MulOverflow AddSat SubSat`;
- the memory words: `LoadFence StoreFence FullFence Prefetch
  PrefetchWrite CacheLine StoreNT AtomicLoad AtomicStore AtomicExchange
  AtomicAnd AtomicOr AtomicXor AtomicAdd AtomicCas LoadBE16 LoadBE32
  LoadBE64 LoadLE16 LoadLE32 LoadLE64 StoreBE16 StoreBE32 StoreBE64
  StoreLE16 StoreLE32 StoreLE64`;
- the processor's: `CycleCount CycleFreq CpuHas CpuFeatures`;
- the vectors: `V128`, `V256` and every vector word of [§3](Values-and-Types) (`VAdd8` to
  `VSum64`, `VShrS64` included);
- the predefined types and their pointers: `Byte UInt8 Int8 ShortInt
  Word UInt16 Int16 SmallInt UInt32 LongWord DWord Int32 Int64 LongInt
  SizeInt NativeInt PtrInt Cardinal QWord UInt64 Rune Char AnsiChar Real
  Double Extended Single Quad Currency Pointer PChar` and `PByte PUInt8 PInt8 PShortInt
  PWord PUInt16 PInt16 PSmallInt PDWord PLongWord PUInt32 PInt32
  PInteger PInt64 PSingle PDouble PQuad PBoolean PPointer`;
- what the core units export ([§15](Core-Library-and-Network)), predefined in every program and
  unit: `Goid NumGoroutine Yield PasReadLn`, the sync types `TPasMutex
  TPasRWMutex TPasWaitGroup TPasCond TPasOnce` with their `PasMutexLock`
  … `PasOnceDone` routines, pasfmt's `PasFmtReal` … `PasFmtQuad`,
  pashash's `PasHex PasMd5 PasSha1Cpu` … `PasMerkleCheckBase` and
  pastree's `PasTreeNew` … `PasStoreAbandon`, and pasobject's `TObject`
  with `PasClassName` … `PasUncaught`, and the compiler's `TClass`
  (`class of TObject`), `TVarRec` and its kinds `vtInteger` …
  `vtQuad`. A core unit declares its
  own exports; nothing else may, and a unit's implementation types are
  its own (an importer cannot name them, and they are not reserved).

A variable, a constant, a type, a routine, a parameter, a field, a
method, a property or an enumeration member of one of these names is a
compile error that names it, at the name: `Length is a reserved word,
not a name at 5:3`. A unit's `.pi` is not checked for these names when
it loads. The compiler loads only a `.pi` of the format it writes,
`PASLANGI25`, and refuses an older one with the minimum compiler needed to
rebuild it. Currency adds builtin type id 17; scoped members, generic
origin/argument identity and every exported alias remain recorded. All
installed libraries must be rebuilt when this format changes.

`safe` before `program`, `unit`, `procedure`, `function`,
`constructor` or `destructor` (a method's declaration in its class
too) forbids raw pointer work in that code: pointer arithmetic, `Inc`
and `Dec` of a pointer, `p[i]`, views (`PT(q)` of another pointer
type, `^T(q)`, `T(q^)`, `TRec(q)`), `View(p, n)`, `Pointer(n)` and `p^`
of an untyped `Pointer`. `New`, `p^` of a typed pointer, `@x`, `nil`, comparisons,
arrays, strings, classes and slices stay. A routine declared inside a
safe one is safe too; a safe unit's `.pi` says so. It costs nothing at
run time.

`WriteLn`, `Write`, `ReadLn`, `New`, `Sleep`, `MakeChan`, `Send`,
`Recv` and `Close` are keywords (above) and are never names.

---

_[The manual](Manual) · Chapter 20 of 21 · ← [19. Limits and differences from other Pascals](Limits-and-Differences) · [21. Command reference](Command-Reference) →_
