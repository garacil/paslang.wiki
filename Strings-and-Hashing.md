# 14. Strings and hashing

_[The manual](Manual) · Chapter 14 of 22 · ← [13. Sync: mutex, rwmutex, waitgroup, cond, once](Sync) · [15. Reals and the calculation set](Reals-and-the-Calculation-Set) →_

[`examples/strings.paslang`](https://github.com/garacil/paslang/blob/main/examples/strings.paslang):

```pascal
{ Strings are UTF-8 bytes with a 64-bit length: index by byte, walk by
  Unicode scalar, cut with Copy, hash with xxHash. }
program strings;

var
  s, t: string;
  i, n: Integer;
  r: Rune;

begin
  s := 'Pascal';
  WriteLn(Length(s), ' ', Ord(s[1]));            { 6 80: s[1] is the byte P }
  t := '';
  for i := Length(s) downto 1 do
    t := t + Copy(s, i, 1);                       { Copy(s, from, count) }
  WriteLn(t);                                     { lacsaP }
  WriteLn(Copy(s, 1, 3) + '-' + Copy(s, 4, 3));   { Pas-cal }
  s := 'niño';
  WriteLn(Length(s));                             { 5 bytes }
  n := 0;
  for r in s do                                   { 4 Unicode scalars }
    n := n + 1;
  WriteLn(n);
  WriteLn(XxHash32('abc'), ' ', XxHash64('abc', 7) <> 0);   { the reference vector, a seeded hash }
  s := '';
  SetLength(s, 3);                                { size a string, then write bytes }
  s[1] := 'a';
  s[2] := 'b';
  s[3] := 'c';
  WriteLn(s, ' ', s = 'abc');                     { abc 1 }
end.
```

prints

```
6 80
lacsaP
Pas-cal
5
4
852579327 1
abc 1
```

A string is a pointer and a 64-bit byte length: no 255 limit, no length
byte in front, no required trailing zero. Assignment copies the pointer
and the length; concatenation allocates a new buffer, except that
`s := s + x` and `s += x` grow `s` where it is when no other variable
holds it: its block keeps room past its length, growing as Go's
`append` grows a slice, and a block past 32 KiB takes the free pages
right after it, so a string built a piece at a time copies itself now
and then, not at every piece (1.1.107; Go's `s += x` copies both every
time, and `strings.Builder` is its way to build one). A loop that adds
a character at a time keeps its counters and its other variables in
registers: the call that grows the block sits after the routine's
body, with the variables stored before it and loaded after it, and a
loop that clears with `FillChar` keeps them there too (1.1.152,
P301). The answer is
always the concatenation's, also when the routines `x` calls change
`s` first. `'ab'#10'c'` is one
string with a newline inside. `s[i]` is a byte, 1-based. `Length` counts
bytes and `for r in s do` walks Unicode scalars. `Copy(s, from, count)`
cuts, `SetLength(s, n)` sizes: a string no other variable holds keeps
its block when it gets shorter or keeps its length, as Go's `s[:n]`
does, while it fills more than half of the block, as FPC's
`SetLength` does: shorter, it moves to a block of its own, so a string
holds less than twice its size or 32 bytes (1.1.100). A longer one
gets a new block whose new bytes are zero; a string another variable
holds, a literal or a view is copied first, so the program may write
the result through a pointer (1.1.99). A string of one character made
from a character, by `Copy`, by `+`, by `IntToStr` of a digit or from
JSON takes no memory: it is the runtime's own string of that
character, shared as a literal is, so a write through it copies it first
(1.1.140, as Go's). Strings of fewer than 15 characters share blocks of
16 bytes, as Go's small objects do. `=` and
`<>` compare bytes, 64 at a
time on AVX2 or SSE2 (or NEON) as Go's `memequal` does. `<`, `<=`,
`>` and `>=` compare them byte by byte as well: the first byte that
differs decides, and when one string is a prefix of the other the
shorter one comes first, so a list of names sorts the way you expect.
`IntToStr` and `StrToInt64` of `uses paslib` convert ([§16](Core-Library-and-Network)).

Pascal's string words are there, as Free Pascal has them (1.1.10):
`Pos(sub, s)` and `Pos(sub, s, from)` give the place from 1 of `sub`
in `s`, 0 when it is not there (a `Char` too); `Insert(src, s, i)` puts
[`src`](https://github.com/garacil/paslang/tree/main/src) before `s[i]`; `Delete(s, i, n)` takes `n` characters out from
`s[i]`; `Copy(s, i)` is the rest from `s[i]`; `Concat(a, b, ...)` is
`a + b + ...`; `UpCase` and `LowerCase` of a `Char` or of a string
change its ASCII letters; `StringOfChar(c, n)` is `n` times `c`;
`Str(x:w:d, s)` puts in `s` what `Write` would write (an
enumeration's member by its name, padded on the right); and `Val(s, v,
code)` reads a number into `v` (decimal, `$` or `0x` hexadecimal, `%`
binary, `&` octal, blanks first), a real or an enumeration's member,
`code` 0 or the place of the first character it could not read. An
integer is read into its own type: a number past it is an error at the
digit that goes past (`'300'` into a `Byte` is code 3), a minus into an
unsigned type is an error at its place, and a hexadecimal, octal or
binary number may fill the width's pattern (`'$FF'` into an `Int8` is
-1), as Free Pascal 3.3.1's `Val` reads; a subrange's bounds hold in
every base, and a number below a positive one's lowest value is an
error at its last digit. On an error the variable is 0, or its type's
lowest value when 0 is not one of them (Free Pascal leaves it
undefined). Free Pascal 3.2.2 kept the low bits, `'300'` into a `Byte`
44 with code 0, and so did paslang until 1.1.27 (P149). Into a `Single` it reads the nearest `Single`,
rounded once from the digits as Go's `ParseFloat` and paslang's
literals do (Free Pascal reads an `Extended` and rounds that again, so
a number just below the midpoint of two `Single`s can come out one
above); into a `Quad` all its 113 bits (1.1.21, P146; into a `Single` it
was refused, into a `Quad` it went through a `Double`). An
index out of the string does what Free Pascal does: `Insert` at 0
puts in front, `Delete` past the end does nothing, `Copy` from 0
starts at 1. `Pos` searches with the processor's vectors (AVX2, SSE2 or
NEON) for the first byte and compares the rest 64 bytes at a time, as
Go's `strings.Index` does ([Kernels and -cpu](Kernels)).

The hash words take a string and give its digest as a string of bytes
(`Hex(s)` writes any string as lowercase hex): `Md5`, `Sha1`, `Sha224`,
`Sha256`, `Sha384`, `Sha512`, `Sha3_224`, `Sha3_256`, `Sha3_384` and
`Sha3_512`, and `HmacMd5(key, msg)`, `HmacSha1`, `HmacSha224`,
`HmacSha256`, `HmacSha384` and `HmacSha512` (RFC 2104). The checksums
give an `Integer`: `Crc32(s)` (Ethernet's and zlib's polynomial),
`Crc32c(s)` (Castagnoli), `Adler32(s)`, each with an optional second
argument, the value so far, to go on from (`Crc32(b, Crc32(a))` is
`Crc32(a + b)`; Adler-32 starts from 1); `Fnv1a32(s)` and `Fnv1a64(s)`;
`Murmur3(s)` and `Murmur3(s, seed)` (MurmurHash3, 32 bits); and
`SipHash(s, k0, k1)` (SipHash-2-4 under a 128-bit key in two words).
The 64-bit words print negative when their top bit is set, as `XxHash64`
does. `MerkleRoot(leaves)`, `MerkleProof(leaves, i)` and
`MerkleCheck(leaf, i, n, proof, root)` are the Merkle tree of RFC 9162
on `Sha256`. Each algorithm is written as its standard writes it, in
the core unit `pashash`, and SHA-1, SHA-256, SHA-512 and the CRCs also
have a body on the processor's own instructions (SHA-NI, SSE4.2's
`crc32`, PCLMULQDQ on amd64; FEAT_SHA1, FEAT_SHA256, FEAT_SHA512,
FEAT_CRC32 on arm64) that the program calls when it is compiled for a
processor that has them (`-cpu`, [§22](Command-Reference), and [Kernels and -cpu](Kernels)).

[`examples/hashes.paslang`](https://github.com/garacil/paslang/blob/main/examples/hashes.paslang):

```pascal
{ The hash words on one text: digests as strings of bytes that Hex
  writes out, an HMAC under a key, the checksums in one piece and in
  two, a keyed SipHash, and a Merkle tree of five leaves with an
  inclusion proof that is checked, then refused for a changed leaf. }
program hashes;

var
  text, key, root, proof: string;
  leaves, one: array of string;
  i: Integer;

begin
  text := 'The quick brown fox jumps over the lazy dog';
  WriteLn(Hex(Sha256(text)));
  WriteLn(Hex(Sha1(text)), ' ', Length(Sha1(text)));      { 20 bytes, 40 hex digits }
  WriteLn(Hex(Md5(text)), ' ', Length(Md5(text)));        { 16 }
  WriteLn(Length(Sha512(text)), ' ', Length(Sha3_512(text)), ' ', Length(Hex(Sha384(text))));   { 64 64 96 }
  key := 'secret';
  WriteLn(Hex(HmacSha256(key, text)));
  WriteLn(Crc32(text), ' ', Crc32c(text), ' ', Adler32(text));
  WriteLn(Crc32(Copy(text, 21, 23), Crc32(Copy(text, 1, 20))) = Crc32(text), ' ',
    Adler32(Copy(text, 21, 23), Adler32(Copy(text, 1, 20))) = Adler32(text));   { 1 1: in two pieces }
  WriteLn(SipHash(text, $0706050403020100, $0f0e0d0c0b0a0908));   { under a 128-bit key }
  WriteLn(Fnv1a32(text), ' ', Murmur3(text, 42));
  SetLength(leaves, 5);
  for i := 0 to 4 do
    leaves[i] := 'entry ' + Chr(Ord('0') + i);
  root := MerkleRoot(leaves);
  WriteLn(Hex(root));
  proof := MerkleProof(leaves, 2);                          { the siblings from the leaf up }
  WriteLn(Length(proof) div 32);                            { 3 }
  WriteLn(MerkleCheck(leaves[2], 2, 5, proof, root), ' ',
    MerkleCheck('entry x', 2, 5, proof, root), ' ',
    MerkleCheck(leaves[2], 3, 5, proof, root));             { 1 0 0 }
  SetLength(one, 1);
  one[0] := leaves[0];
  WriteLn(Hex(MerkleRoot(one)) = Hex(Sha256(Char(0) + 'entry 0')));   { 1: a leaf is SHA-256 of 0x00 and the entry }
end.
```

prints

```
d7a8fbb307d7809469ca9abcb0082e4f8d5651e46d3cdb762d02d0bf37c9e592
2fd4e1c67a2d28fced849ee1bb76e7391b93eb12 20
9e107d9d372bb6826bd81d3542a419d6 16
64 64 96
54cd5b827c0ec938fa072a29b177469c843317b095591dc846767aa338bac600
1095738169 576848900 1541148634
1 1
5919806912997584868
76545936 880582914
7caa345dbd892a66454d6c6512ea3c3ea3f0d3ec21be3fc2e2375705fd38f672
3
1 0 0
1
```

A digest is as long as its standard says: `Md5` 16 bytes, `Sha1` 20,
`Sha224` and `Sha3_224` 28, `Sha256` and `Sha3_256` 32, `Sha384` and
`Sha3_384` 48, `Sha512` and `Sha3_512` 64, and an HMAC as long as its
hash. `Hex` gives two lowercase digits per byte, so a `Sha256` prints
as 64 characters, and `Hex('')` is `''`.

Which body a word calls is fixed by `-cpu` through these features:
`Sha1` and `HmacSha1` by `sha1`; `Sha224`, `Sha256`, `HmacSha224`,
`HmacSha256` and the three Merkle words by `sha2` (on amd64 both are
SHA-NI's `sha`, and the SHA-NI rounds also use SSSE3 and SSE4.1, so
there they need `ssse3` and `sse41` too, as Go's gates say: `-cpu sha`
alone keeps the Pascal rounds); `Sha384`, `Sha512`, `HmacSha384` and `HmacSha512` by
`sha512`, which amd64 never has, so there the Pascal rounds serve;
`Crc32c` by `sse42` on amd64 and `crc32` on arm64; `Crc32` by `pclmul`
and `sse41` together on amd64 (the folding takes a message of 64 bytes
or more, sixteen at a time, and the table finishes the tail) and by
`crc32` on arm64. `Md5`, `HmacMd5`, the SHA-3 words, `Adler32`,
`Fnv1a32`, `Fnv1a64`, `Murmur3`, `SipHash` and `Hex` have one body.
`-cpu base`, and a program compiled across (arm64 from an amd64
machine) with no `-cpu`, call the Pascal bodies everywhere; the bytes are the same
either way (`make check` runs [`testdata/hash1`](https://github.com/garacil/paslang/blob/main/testdata/hash1.paslang) both ways, on both
machines).

`SipHash`'s key is its 16 bytes as two little-endian words, so the
paper's key `00 01 … 0f` is `SipHash(s, $0706050403020100,
$0f0e0d0c0b0a0908)`.

The Merkle words are RFC 9162, 2.1, on `Sha256`: a leaf's hash is
`Sha256` of the byte 0 and the entry, a node's `Sha256` of the byte 1
and its two children, the left child covering the largest power of two
of leaves below the count, and the tree of no leaves is `Sha256('')`.
The leaves are a slice of strings. `MerkleProof(leaves, i)` is the
proof of leaf `i`: the hashes of the siblings from the leaf up, 32
bytes each, in one string (the proof of the only leaf is `''`); an `i`
outside the leaves stops the program with `paslang: merkle index at
line 9` (an `ERangeError` where a `try` stands, §19).
`MerkleCheck(leaf, i, n, proof, root)` walks the proof up from the leaf
(RFC 9162, 2.1.3.2) and is `False` for an `i` outside `0..n-1`, a proof
whose length is not a multiple of 32, or one that does not reach
`root`: the wrong entry and the wrong index both fail.

`XxHash32(s)`, `XxHash64(s)` and `XxHash3(s)` hash the bytes of a
string with xxHash; an optional second argument is the seed.
`XxHash32('abc')` is 852579327, the reference vector of the algorithm.
`XxHash3` is XXH3 with 64 bits, the reference's `XXH3_64bits_withSeed`
and the fastest of the three: a string of up to 16 bytes costs a read
or two and a multiply, a long one goes 64 bytes at a time through vector
registers (AVX2 when the program is compiled for it, SSE2 otherwise;
NEON on arm64), about 2.3 ns for 16 bytes and 75 GB/s for a megabyte on the
machine it was measured on. `XxHash64` and `XxHash3` return all 64 bits
in an `Integer`, so a hash with the top bit set prints negative.

## Hashing a byte range

Use `Crc32c(p, n [, crc])`, `XxHash3(p, n [, seed])` or
`XxHash64(p, n [, seed])` to read a buffer in place. These calls take
a `Pointer` or a typed pointer and an `Integer` count **in bytes**.
The optional initial value defaults to zero. Each result is the same
`Integer` as for a string containing exactly those bytes, including
embedded zeros. Only CRC-32C can continue a previous checksum. The
xxHash seed selects a new hash.

```pascal
program blockcheck;
var
  b: array[0..8] of Byte;
  i, crc: Integer;
begin
  for i := 0 to 8 do b[i] := Byte(49 + i);
  crc := Crc32c(@b[0], 4);
  crc := Crc32c(@b[4], 5, crc);
  WriteLn(crc, ' ', Crc32c(@b, 9));  { 3808858755 3808858755 }
  WriteLn(XxHash3(@b, 9, 7) = XxHash3('123456789', 7));
end.
```

The functions borrow the range only during the call. They require
no alignment, string header, preceding byte, terminator or input copy.
Read-only mappings are valid. Keep all `n` bytes readable and unchanged
until the call returns, including while another routine runs. Keep the
mapping open or the backing object alive. The caller must know its size.
A pointer alone cannot establish that an address is mapped.

A zero count reads nothing and permits `nil`. A negative count or a
range past the last machine address raises `ERangeError`. A positive
count with `nil` raises `EArgumentNilException`. Use `SysUtils` and
`try ... except` to catch these errors. The compiler rejects raw ranges
in `safe` code and constant reads beyond an object of known extent.

## The algorithms

All the words here accept string data. The three range forms above
use the same algorithms and processor selection. A digest
comes back as a string of raw bytes, a checksum or a fast hash as an
`Integer`. The words are reserved ([§21](Reserved-Words)): no routine or variable of a
program takes their names.

| Word | Algorithm | Gives | Takes | On the processor (`-cpu`) | Use it for |
|---|---|---|---|---|---|
| `Md5(s)` | MD5, RFC 1321: 64-byte blocks, 64 steps of 32-bit words | 16 bytes | a string | the Pascal rounds | fingerprints in old formats; never for security, collisions are cheap |
| `Sha1(s)` | SHA-1, FIPS 180-4: 64-byte blocks, 80 rounds | 20 bytes | a string | SHA-NI with SSSE3 and SSE4.1 (`sha1 ssse3 sse41`); FEAT_SHA1 | identifiers in the style of git; not for signatures, collisions have been made |
| `Sha224(s)`, `Sha256(s)` | SHA-2, FIPS 180-4: 64-byte blocks, 64 rounds | 28, 32 bytes | a string | SHA-NI with SSSE3 and SSE4.1 (`sha2 ssse3 sse41`); FEAT_SHA256 | the standard choice for integrity and signatures |
| `Sha384(s)`, `Sha512(s)` | SHA-2, FIPS 180-4: 128-byte blocks, 80 rounds of 64-bit words | 48, 64 bytes | a string | FEAT_SHA512 (`sha512`, arm64); Pascal on amd64 | the same, faster on long messages in software |
| `Sha3_224(s)` … `Sha3_512(s)` | SHA-3, FIPS 202: Keccak-f[1600], 24 rounds of a 200-byte sponge | 28 to 64 bytes | a string | the Pascal rounds | when a second family beside SHA-2 is wanted |
| `HmacMd5(key, msg)`, `HmacSha1`, `HmacSha224`, `HmacSha256`, `HmacSha384`, `HmacSha512` | HMAC, RFC 2104, over that hash | as long as its hash | two strings | as its hash | authenticating a message with a shared secret |
| `Crc32(s)`, `Crc32(s, sofar)` | CRC-32 of IEEE 802.3, polynomial `$EDB88320` reflected; zlib, gzip, PNG | 0 to 2³²-1 | a string, the value so far | PCLMULQDQ folding from 64 bytes (`pclmul` and `sse41`); FEAT_CRC32 | detecting errors; the formats that use it |
| `Crc32c(s)`, `Crc32c(s, sofar)` | CRC-32C of Castagnoli, RFC 3720, polynomial `$82F63B78` reflected; iSCSI, ext4, the store's log | 0 to 2³²-1 | the same | SSE4.2 `crc32`, three chains at once (`sse42`); FEAT_CRC32 | detecting errors, fastest of the checksums (33 GB/s on a Ryzen 9 5950X) |
| `Adler32(s)`, `Adler32(s, sofar)` | Adler-32, RFC 1950 | 0 to 2³²-1 | the same, from 1 | eight bytes a step in 64-bit lanes, no instruction set (1.2.347) | zlib streams |
| `Fnv1a32(s)`, `Fnv1a64(s)` | FNV-1a, 32 and 64 bits | an `Integer`, all its bits | a string | the Pascal loop | small tables, short keys, no seed |
| `Murmur3(s)`, `Murmur3(s, seed)` | MurmurHash3, x86 variant, 32 bits | 0 to 2³²-1 | a string, a seed | the Pascal rounds | hashing that other systems must reproduce |
| `SipHash(s, k0, k1)` | SipHash-2-4, a 128-bit key in two words | 64 bits in an `Integer` | a string, the key | the Pascal rounds | hash tables that an attacker must not flood |
| `XxHash32(s)`, `XxHash64(s)`, `XxHash3(s)`, each with an optional seed | xxHash: XXH32, XXH64 and XXH3 with 64 bits | 32 or 64 bits in an `Integer` | a string, a seed | XXH3's long path in AVX2 or SSE2, NEON on arm64 (`avx2`) | the map's own hash; the fastest here |
| `MerkleRoot(leaves)`, `MerkleProof(leaves, i)`, `MerkleCheck(leaf, i, n, proof, root)` | the Merkle tree of RFC 9162 on SHA-256 | 32 bytes; the siblings, 32 bytes each; a `Boolean` | a slice of strings; an index | `sha2` | the integrity of a list and a proof that an entry is in it |
| `Hex(s)` | | two lowercase digits per byte | any string | | printing a digest or any bytes |

SHA-2, SHA-3 and an HMAC over them are cryptographic: nobody makes two
texts with one digest. MD5 and SHA-1 were, and are not any more; keep
them for the formats that need them. The checksums and the fast hashes
(CRC, Adler-32, FNV, MurmurHash3, xxHash) are for speed and error
detection alone: a single byte changed changes them, but a text with a
chosen value is easy to make. SipHash sits between: fast, and safe as a
table's hash while its key is secret. A word with a body on the
processor's instructions and one in Pascal gives the same bytes from
both (`make check` runs [`testdata/hash1`](https://github.com/garacil/paslang/blob/main/testdata/hash1.paslang) both ways on both machines);
the choice is made when the program is compiled (`-cpu`, [§22](Command-Reference)).

## Hashing anything

The words take a string because a string is any bytes with a length.
The ways to get one:

- A text is one already, and `Char(65)` where a string goes is the
  one-byte string `'A'`, so `Sha1(Char(65))` is `Sha1('A')`.
- The bytes of a static array: `SetLength(s, n); Move(a, s[1], n)`; of
  a slice of bytes, `Move(sl[0], s[1], Length(sl))`.
- The bytes of a record: `SetLength(s, SizeOf(r))` and a loop over
  `PByte(@r)` into `s[i]`, padding included; the padding is zero, a
  local's as a global's, since every variable starts as zero ([§3](Values-and-Types)).
- A file: `ReadFile(path, data)` of `uses paslib` gives its whole
  content, `Sha256(data)` its digest; a file of hundreds of megabytes
  is one string, since a string is only bounded by memory.
- A stream in pieces: `Crc32`, `Crc32c` and `Adler32` go on from the
  value so far (`Crc32(part, crc)`), so a file read a block at a time
  gets the checksum of the whole. A digest goes in pieces too
  (1.1.259, P440): `Sha256Begin(st)` on a `THashState` variable,
  `Sha256Update(st, part)` for each piece of any size, `Sha256Final(st)`
  for the digest, which is the one `Sha256` gives the pieces joined; the
  same words for `Md5`, `Sha1`, `Sha224`, `Sha384` and `Sha512` (`Begin`,
  `Update`, `Final` after the name). A piece is held up to a block and
  the whole blocks go straight to the digest's kernel, so a file read
  4 KiB at a time is hashed in the memory of one block and costs what
  the whole-message word costs; `Begin` again starts another digest on
  the same variable. The state is a record of 216 bytes: copy it to
  fork a digest. HMAC and SHA-3 go in pieces the same way (1.2.302,
  P443): `HmacSha256Begin(st, key)` on a `THmacState` variable,
  `HmacSha256Update(st, part)` and `HmacSha256Final(st)` for the MAC,
  which is the one `HmacSha256(key, msg)` gives the pieces joined, and
  the same for `HmacMd5`, `HmacSha1`, `HmacSha224`, `HmacSha384` and
  `HmacSha512`; `Sha3_256Begin(st)` on a `TSha3State` variable,
  `Sha3_256Update` and `Sha3_256Final`, and the same for `Sha3_224`,
  `Sha3_384` and `Sha3_512`. `Final` leaves the state as it was, as Go's
  `Sum` does, so more can be fed after it; `Begin` again starts another.
  The key is read once, at `Begin`, and the state holds the key's two
  pads, a record of 352 bytes; the SHA-3 state is 360 bytes.
- A key: `HmacSha256(key, msg)` for authentication, `SipHash(s, k0,
  k1)` for a table; a seed: `Murmur3(s, seed)`, `XxHash3(s, seed)`.

Compare two digests with `=`, keep one as the string it is, print it
with `Hex`. A digest of the same bytes is the same on both machines,
compiled for any processor.

[`examples/digest.paslang`](https://github.com/garacil/paslang/blob/main/examples/digest.paslang):

```pascal
{ Hashing anything: a text and one character, the bytes of an array
  and of a record, a file, a checksum carried on in pieces, a keyed
  hash, the seeded fast hashes, and digests compared with published
  vectors. }
program digest;

uses paslib;

type
  THeader = record
    Magic: Int32;
    Kind: Byte;
  end;

var
  a: array[0..3] of Byte;
  h: THeader;                        { a global: its padding bytes are zero }
  s, part, data: string;
  i, crc: Integer;
  p: PByte;

begin
  WriteLn(Hex(Sha256('abc')));       { the FIPS 180-4 vector }
  WriteLn(Hex(Md5('')), ' ', Sha1(Char(65)) = Sha1('A'));
  a[0] := 1;
  a[1] := 2;
  a[2] := 3;
  a[3] := 4;
  SetLength(s, 4);
  Move(a, s[1], 4);                  { the array's bytes as a string }
  WriteLn(Hex(s), ' ', Crc32(s) = Crc32(#1#2#3#4));
  h.Magic := $50534C50;
  h.Kind := 6;
  SetLength(s, SizeOf(h));
  p := PByte(@h);
  for i := 1 to SizeOf(h) do
    s[i] := Char(p[i - 1]);          { a record's bytes, padding included }
  WriteLn(SizeOf(h), ' ', Hex(s), ' ', Hex(Sha256(s)));
  WriteFile(ParamStr(0) + '.txt', 'The quick brown fox jumps over the lazy dog');
  if ReadFile(ParamStr(0) + '.txt', data) then
    WriteLn(Length(data), ' ', Hex(Sha1(data)));   { the classic SHA-1 vector }
  crc := 0;                          { a stream in pieces: the value so far goes on }
  for i := 1 to 4 do
  begin
    part := Copy(data, (i - 1) * 11 + 1, 11);
    crc := Crc32(part, crc);
  end;
  WriteLn(crc = Crc32(data), ' ', Adler32('dog', Adler32(Copy(data, 1, 40))) = Adler32(data));
  WriteLn(Hex(HmacSha256('key', data)));            { the RFC 2104 example everyone quotes }
  WriteLn(XxHash3(data), ' ', XxHash3(data, 42), ' ', Murmur3(data, 42), ' ', Fnv1a32(data));
  WriteLn(Sha256(data) = Sha256(Copy(data, 1, 20) + Copy(data, 21, 100)), ' ', Length(Sha3_512(data)));
end.
```

prints

```
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
d41d8cd98f00b204e9800998ecf8427e 1
01020304 1
8 504c535006000000 ac351f88495f7ba75c401072992ff57efcad618790b0a30ac0a0e788bc2fa3af
43 2fd4e1c67a2d28fced849ee1bb76e7391b93eb12
1 1
f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
-3567667132247329947 -5430228705035387610 880582914 76545936
1 64
```

The numbers printed are the published vectors: `Sha256('abc')` and
`Md5('')` of FIPS 180-4 and RFC 1321, the SHA-1 of the fox and the
HMAC-SHA256 under `key` of RFC 2104's examples.

## How the words are made

The algorithms live in the core unit `pashash` (the xxHash words are
the runtime's own, in assembly, since the map hashes with XXH3), which
every program links without `uses` ([§16](Core-Library-and-Network)). [`scripts/hashgen.py`](https://github.com/garacil/paslang/blob/main/scripts/hashgen.py) writes that unit from
one template: each algorithm in Pascal with its rounds written out (the
only loop is over the blocks), and for SHA-1, SHA-256, SHA-512 and the
CRCs a second body in `asm amd64` and `asm arm64` after Go's assembly
and the processor manuals. A word with a kernel is exported twice,
`XxxCpu` and `XxxBase`; the compiler calls one of them by the processor
the program is compiled for, and the program tests nothing at run time
([Kernels and -cpu](Kernels)). The reserved names are the parser's
(`InitReserved` in [`src/compiler/pasparse.paslang`](https://github.com/garacil/paslang/blob/main/src/compiler/pasparse.paslang)), and
[`testdata/hash1`](https://github.com/garacil/paslang/blob/main/testdata/hash1.paslang) checks every digest, HMAC and checksum word against
Python's `hashlib`, `hmac` and `zlib` and the reference definitions
([`scripts/hashmodel.py`](https://github.com/garacil/paslang/blob/main/scripts/hashmodel.py)), [`testdata/tree1`](https://github.com/garacil/paslang/blob/main/testdata/tree1.paslang) the Merkle words, and
[`testdata/xxh32`](https://github.com/garacil/paslang/blob/main/testdata/xxh32.paslang), `xxh64` and `xxh3` the xxHash ones.
Adding an algorithm is the recipe in [Kernels and -cpu](Kernels).

---

_[The manual](Manual) · Chapter 14 of 22 · ← [13. Sync: mutex, rwmutex, waitgroup, cond, once](Sync) · [15. Reals and the calculation set](Reals-and-the-Calculation-Set) →_
