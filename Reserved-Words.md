# 21. Reserved words

_[The manual](Manual) · Chapter 21 of 22 · ← [20. Limits and differences from other Pascals](Limits-and-Differences) · [22. Command reference](Command-Reference) →_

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
lock once mutex rwmutex waitgroup cond sleep safe tree heap store json`,
and `package contains` (Delphi's, [§2](Programs-and-Units)).

Every predefined name is reserved as well (1.0.138; from 1.0.131 to
1.0.137 only the words added since 1.0.131 were, and the older ones could
be declared and hid the builtin, at times in silence and wrongly: a
`function Length` was ignored). Each still means what it means only in
its place:

- the bit operators `nand nor xnor andnot sar rol ror`;
- the declaration words `forward overload override abstract public
  private published protected strict operator inline cdecl nostackframe`,
  and `packed`, which has no place at all: it is refused everywhere ([§20](Limits-and-Differences));
- the slice words `Append` and `Cap`;
- the ordinal, string, slice, map and memory words `Ord Chr Succ Pred Low
  High Odd SizeOf Length Copy Delete Clear TryGet Default Assigned
  SetLength Inc Dec GetMem FreeMem Move FillChar CompareByte IndexByte
  View MemBase MemSize MemEnd`, and Pascal's string words `Pos Insert Concat UpCase LowerCase
  StringOfChar Str Val` (1.1.10), `JsonOf` (§12, 1.1.131),
  `JsonDecode` and `TryJsonDecode` ([§12](JSON), 1.1.133), and `JsonObject` and
  `JsonArray` ([§12](JSON), 1.1.235); the options
  of a `json` directive, `omitzero` … `rfc3339`, are words only after
  `json` and stay names;
- the tree, heap and store words (§11): `Rank KeyAt PopLow PopHigh Split
  Join Include Exclude Push Pop StoreOpen StorePut StoreGet StoreDelete
  StoreSync StoreClose StoreAbandon`, and the types `tree`, `heap` and
  `store` are keywords;
- the hash words (§14): `Hex Md5 Sha1 Sha224 Sha256 Sha384 Sha512
  Sha3_224 Sha3_256 Sha3_384 Sha3_512 HmacMd5 HmacSha1 HmacSha224
  HmacSha256 HmacSha384 HmacSha512 Crc32 Crc32c Adler32 Fnv1a32 Fnv1a64
  Murmur3 SipHash MerkleRoot MerkleProof MerkleCheck` (the table in §14,
  The algorithms, says what each computes and what it is for), and the
  pieces of a digest (1.1.259): `Md5Begin Md5Update Md5Final` and the
  same for `Sha1 Sha224 Sha256 Sha384 Sha512`, with the type
  `THashState`, and in pieces too (1.2.302): `HmacMd5Begin HmacMd5Update
  HmacMd5Final` and the same for the other five HMACs, `Sha3_224Begin
  Sha3_224Update Sha3_224Final` and the same for the other three sizes,
  with the types `THmacState` and `TSha3State`;
- the calculation set (§15): `Abs Sqr Sqrt Trunc Round Int Frac Floor
  Ceil Min Max Pi Exp Ln LnXP1 Log10 Log2 LogN Power Hypot Fma Ldexp Poly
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
- what the core units export ([§16](Core-Library-and-Network)), predefined in every program and
  unit: `Goid NumGoroutine Yield PasReadLn PasIoRetry PasIoDeadline
  PasIoRead PasIoWrite PasNetRead PasNetWrite`, the sync types `TPasMutex
  TPasRWMutex TPasWaitGroup TPasCond TPasOnce` with their `PasMutexLock`
  … `PasOnceDone` routines, pasfmt's `PasFmtReal` … `PasFmtQuad`,
  pashash's `PasHex PasMd5 PasSha1Cpu` … `PasMerkleCheckBase` and
  pastree's `PasTreeNew` … `PasStoreAbandon`, pasjson's JSON words
  (§12) `JsonParse TryJsonParse JsonEncode JsonIndex JsonDefaults
  JsonPretty JsonCanonical JsonClone JsonSet JsonRemove JsonPatch
  JsonMergePatch` (1.1.235) and `JsonReader JsonWriter JsonRead
  TryJsonRead JsonWrite` (1.1.237), its types `TJsonKind` (`jkNull` …
  `jkObject`), `TJsonErrorKind` (`jeSyntax` … `jeIO`), `TJsonOptions`,
  `EJsonError`, `TJsonIter`, `TJsonIndex`, `TJsonHelper`, `TJsonBuild`,
  `TJsonVarItem` and `TJsonBuilder` (1.1.235), `TJsonSource`, `TJsonSink`,
  `TJsonToken` (`jtkEnd` … `jtkEndArray`), `TJsonLevel`, `PJsonOut`,
  `TJsonPlaces`, `TJsonReader` and `TJsonWriter` (1.1.237), the
  writer's `TJsonOut`, `TJsonOutLevel`, `TJsonOutMark`, `TJsonOutPair` and
  `TJsonOutPairs` and the reader's `TJsonIn` and `TJsonKeep`, and its
  `PasJsonIndex` … `PasJsonImage`, `PasJsonOutInit` … `PasJsonOutIntName`
  and `PasJsonInText` … `PasJsonInNameBool` routines, `PasJsonOfConsts`
  (1.1.235) and `PasJsonReadBegin` … `PasJsonWriteUndo` (1.1.237), and pasobject's `TObject`
  with `PasClassName` … `PasUncaught`, and the compiler's `TClass`
  (`class of TObject`), `TVarRec` and its kinds `vtInteger` …
  `vtJson`. A core unit declares its
  own exports; nothing else may, and a unit's implementation types are
  its own (an importer cannot name them, and they are not reserved).

A variable, a constant, a type, a routine, a parameter, a field, a
method, a property or an enumeration member of one of these names is a
compile error that names it, at the name: `Length is a reserved word,
not a name at 5:3`. A unit's `.pi` is not checked for these names when
it loads. The compiler loads only a `.pi` of the format it writes,
`PASLANGI35`, and refuses an older one with the minimum compiler needed to
rebuild it. A type is once in a compilation and in the `.pi` it writes,
however many units' `.pi` bring it in: a type another unit made says that
unit and its number there (1.1.274; a unit's `.pi` held a copy of every
table its unit had read, the core's again in each, and was twice the size
of the one it used, 19 MB for the tenth of a chain of ten units). A routine whose result is a record, a static array or a set
of 32 bytes writes it where its caller says (1.1.213), and one of one to
three words gives it back in registers (1.1.217), which a unit compiled
before did not; the interface carries the operators it declares
(1.1.230), its records' conversions (1.1.233) and its operators of one
operand (1.1.234); the object file beside it keeps the stack maps of its
plain code in a section linked to that code, which the link lays in the
order of the code (1.1.244); a field or a property carries its `json`
directive (1.1.131); a type may be `json`, kind 26 (1.1.124); Currency adds builtin type id 17; scoped members, generic
origin/argument identity and every exported alias remain recorded. All
installed libraries must be rebuilt when this format changes.

`safe` before `program`, `unit`, `procedure`, `function`,
`constructor` or `destructor` (a method's declaration in its class
too) forbids raw pointer work in that code: pointer arithmetic, `Inc`
and `Dec` of a pointer, `p[i]`, views (`PT(q)` of another pointer
type, `^T(q)`, `T(q^)`, `TRec(q)`), `View(p, n)`, `Pointer(n)` and `p^`
of an untyped `Pointer`. It also refuses every form of `GetMem` and
`FreeMem`: raw allocation lets its caller choose a byte count and whether
the collector scans the block. `New` derives both from the pointed-to
type and stays available. `FreeMem` remains a no-op outside `safe` code;
the collector owns the memory. Typed `p^`, `@x`, `nil`, comparisons,
arrays, strings, classes and slices stay. A routine declared inside a
safe one is safe too; a safe unit's `.pi` says so. It costs nothing at
run time.

`WriteLn`, `Write`, `ReadLn`, `New`, `Sleep`, `MakeChan`, `Send`,
`Recv` and `Close` are keywords (above) and are never names.

---

_[The manual](Manual) · Chapter 21 of 22 · ← [20. Limits and differences from other Pascals](Limits-and-Differences) · [22. Command reference](Command-Reference) →_
