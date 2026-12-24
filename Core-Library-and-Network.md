# 16. The core library and pasnet

_[The manual](Manual) · Chapter 16 of 22 · ← [15. Reals and the calculation set](Reals-and-the-Calculation-Set) · [17. The clock, chance and order](Clock-Chance-and-Order) →_

Eleven units, the core, are compiled into `build/` (and `build/a64/`
for arm64) by `make`, for the base processor (`-cpu base`, so the
installed units serve a program compiled for any processor) and again
for a level (P143), and installed beside the compiler by `make
install`. Every program links them without `uses`:

- `pasobject` declares `TObject`, the root of every class, and the
  routines the class words call: the name, the parent and the size a
  class's method table carries ([§7](Classes-and-Interfaces)); `PasUncaught` writes the line of
  an exception object nobody handled ([§9](Errors)).
- `pasroutines` implements `mutex`, `rwmutex`, `waitgroup`, `cond` and
  `once`, the `lock` and `once` statements, `Goid`, `NumGoroutine`,
  `Yield` and `ReadLn`. It is Pascal over the park and wake words of the
  scheduler ([§19](Runtime-Model)).
- `pasnum` reads and writes numbers as text (P200). One scanner reads
  a number with Pascal's grammar or JSON's (RFC 8259), eight digits at a
  time where eight are there; its value is the nearest `Double` or
  `Single`, rounded once, by Go's conversion (the unrounded scaling of
  `internal/strconv`, and an exact decimal of 800 digits when more than
  19 digits matter), or, for an integer literal, an `Int64` or a
  `QWord`, exact or refused. It writes the fewest digits that read back
  as a real, in JSON's and ECMAScript's form (`1e+21`, `1.5e-7`, `-0`),
  and an integer, two digits at a time, into a buffer the caller gives.
  It allocates nothing and reads nothing past the text it is given.
  `Val`, `StrToFloat`, the compiler's real literals and `pasfmt` go
  through it.
- `pasfmt` writes and reads reals for `Write`, `WriteLn` and `x:w:d`
  (1.0.79): a real printed exactly, a literal read as the nearest double.
- `passtr` is the string words ([§14](Strings-and-Hashing)): `Pos`, `Insert`, `Delete`,
  `UpCase`, `StringOfChar`, `Val`'s reading of a number, with their
  kernels.
- `pasmap` implements `map[K] of V`: a Swiss table in Pascal, a
  directory of tables of at most 1024 slots that split ([§11](Maps-Trees-Heaps-and-the-Store)).
- `pashash` is the hash words ([§14](Strings-and-Hashing)): every algorithm in Pascal with its
  rounds written out and, for SHA-1, SHA-256, SHA-512 and the CRCs, a
  second body on the processor's instructions; `Hex`; the Merkle words.
- `pastree` implements `tree[K] of V`, `tree of K`, `heap of T` and
  the `store` ([§11](Maps-Trees-Heaps-and-the-Store)); it names `pashash` for the log's CRC.
- `pasheap` is the heap's slow paths and the collector ([§19](Runtime-Model)).
- `pasquad` is the arithmetic of `Quad`, in software ([§15](Reals-and-the-Calculation-Set)).
- `pasjson` is JSON's scans (P202), the first part of JSON in the
  language: the structural scan of a text, 64 bytes a block after
  simdjson's stage 1, which writes the index of the places a parser
  reads (every quote, every comma, colon, bracket and brace and the
  first byte of every other scalar outside a string, every escaping
  backslash and control byte inside one) and counts what the document
  holds; and the escape finder, the first byte of a string that JSON
  writes escaped. Each has a kernel per machine (AVX2, SSE2, NEON) and
  its Pascal body, chosen when the unit is built (docs/KERNELS.md).

The names of `pasobject`, `pasroutines`, `pasfmt`, `passtr`, `pashash`
and `pastree` are every program's, as those of a unit in `uses` are;
`pasnum`, `pasmap`, `pasheap`, `pasquad` and `pasjson` are only linked
(`uses pasnum`, `uses pasquad` or `uses pasjson` brings its names in).
Their
routines are there for the compiler, and a program may call them too:

| Unit | Routine | What it does |
|---|---|---|
| `pasroutines` | `PasMutexLock(m)`, `PasMutexUnlock(m)`, `PasMutexTryLock(m): Boolean` | `m.Lock`, `m.Unlock`, `m.TryLock` of a `mutex`, whose record is `TPasMutex` |
| `pasroutines` | `PasRWLock(r)`, `PasRWUnlock(r)`, `PasRWBeginRead(r)`, `PasRWEndRead(r)` | the methods of an `rwmutex` (`TPasRWMutex`) |
| `pasroutines` | `PasWaitGroupAdd(w, n)`, `PasWaitGroupDone(w)`, `PasWaitGroupWait(w)` | those of a `waitgroup` (`TPasWaitGroup`) |
| `pasroutines` | `PasCondWait(c, m)`, `PasCondSignal(c)`, `PasCondBroadcast(c)` | those of a `cond` (`TPasCond`) |
| `pasroutines` | `PasOnceBegin(o): Boolean`, `PasOnceEnd(o)`, `PasOnceDone(o): Boolean` | `once o do stmt` is `if PasOnceBegin(o) then` the statement, then `PasOnceEnd(o)`; `PasOnceDone` is `o.Done` (`TPasOnce`) |
| `pasroutines` | `PasReadLn(Dest: Pointer)` | `ReadLn(s)`: one line of standard input into the string at `Dest` |
| `pasroutines` | `PasIoRetry(answer, fd, ev, deadline): Boolean`, `PasIoDeadline(ms)`, `PasIoRead(fd, buf, n, deadline)`, `PasIoWrite(fd, buf, n, deadline)` | the one loop of I/O that parks: whether to make a system call again after its answer (EINTR at once, EAGAIN after parking until `fd` is ready or the deadline passes), a deadline `ms` from now, one read and one write through it |
| `pasroutines` | `PasNetRead(fd, max, dest)`, `PasNetWrite(fd, p, n)` | `NetRead(fd, max, s)` and `NetWrite(fd, s)` |
| `pasfmt` | `PasFmtReal(x, w, d): string` | `x:w:d` as text, `d` decimals padded to `w` columns; a `d` below 0 is `WriteLn`'s own form, up to six decimals |
| `pasfmt` | `PasFmtInt(v, w): string`, `PasFmtStr(s, w): string` | an integer, a string, padded to `w` columns |
| `pasfmt` | `PasParseReal(s, out bits): Boolean` | the double nearest the text `s`, its 64 bits into the `Int64` `bits`; `False` when `s` is not a number |
| `pasfmt` | `PasParseSingle(s, out bits): Boolean` | the single nearest the text, its bits in the low 32 |
| `pasfmt` | `PasF64ToF32(b)`, `PasF32ToF64(b)` | the bits of a double rounded to the nearest single, of a single widened to a double |
| `pasfmt` | `PasParseQuad(s, out lo, hi): Boolean`, `PasFmtQuad(lo, hi, w, d): string` | a `Quad`'s two words from text, and to text as `PasFmtReal` |
| `pasnum` | `PasNumScan(p, n, json, out sc): Boolean` | reads the number at the start of the `n` bytes at `p`, with Pascal's grammar or, with `json`, RFC 8259's, into a `TPasNumScan`: its first 19 significant digits (`Mant`), their power of ten (`Exp10`), how many significant digits it has, whether one past the 19th was dropped, its sign, whether it is an integer literal, and the bytes it takes (`Len`); `False` when the text does not start with a number, `Len` then the offset of the byte that stops it |
| `pasnum` | `PasNumF64(p, sc, out bits): Boolean`, `PasNumF32` | the double or single nearest the number `sc` read from the text at `p`, rounded once; `False` past the largest, `bits` then the infinity of its sign |
| `pasnum` | `PasNumI64(p, sc, out v): Boolean`, `PasNumU64` | an integer literal as an `Int64` or a `QWord` (in the `Int64`'s bits); `False` for `1.0`, `1e2` or a value that does not fit |
| `pasnum` | `PasNumAppendF64(p, bits): Integer`, `PasNumAppendF32`, `PasNumAppendInt(p, v)`, `PasNumAppendUint` | writes at `p` (`PasNumTextMax`, 32 bytes, are enough) the fewest digits that read back as the double or single with those bits, as JSON and ECMAScript lay them out, or the integer; the bytes written |
| `passtr` | `PasStrView(p, n): string` | the `n` bytes at `p` as a string with no copy, after a byte with the shared mark ([§6](Records-Pointers-Arrays-and-Slices)) |
| `passtr` | `PasFindByteCpu(p, n, c): Integer`, `PasFindByteBase`, `PasCompareByteCpu(a, b, n): Integer`, `PasCompareByteBase` | `IndexByte` and `CompareByte` on each processor's kernels (`PasIndexByteCpu`, `PasCmpByteCpu` and their base bodies, which take any length in one call), given at most 64 KiB a call, so the routine can be stopped between two; a shorter run goes to the kernel at once (1.1.120, P270) |
| `passtr` | `PasUtf8Valid(p, n, ijson): Integer` | whether the `n` bytes at `p` are UTF-8 (RFC 3629): -1 when they are, else the place from 0 of the first byte of the first sequence that is not, as Python's strict decoder gives it; with `ijson` a noncharacter is refused too (U+FDD0 to U+FDEF and the last two of each plane, I-JSON, RFC 7493 2.1). AVX2 or NEON 64 bytes at a time by simdjson's lookup4, the base SSE2's ASCII skip with Go's automaton (1.1.117, P201); nothing past `p[n-1]` is read, and the kernel gets at most 64 KiB a call, so a routine validating a large text can be stopped between two (1.1.119, P269) |
| `passtr` | `PasUtf8Start(st, ijson)`, `PasUtf8Feed(st, p, n): Integer`, `PasUtf8End(st): Integer` | the same in pieces, a sequence a piece cuts waiting for the next: `Feed` -1 while all is right, else the place in the whole; `End` the place of a sequence left open |
| `passtr` | `PasUtf8Plain(p, n, ijson, out pend)`, `PasUtf8BlocksCpu`, `PasUtf8BlocksBase` | the reference byte by byte (a sequence the end cuts is `pend` bytes, not an error) and the two kernels over blocks of 64 bytes, which take any number of blocks in one call where `PasUtf8Valid` and `PasUtf8Feed` give them 1024 at most (64 KiB); the tests hold them to the reference |
| `pasjson` | `PasJsonScanStart(st)`, `PasJsonIndex(p, n, st, idx, off): Integer` | the structural scan of the `n` bytes at `p`, whose first is at `off` in the text: the places from the start of the text, as `UInt32`, of every quote, of every comma, colon, bracket and brace and the first byte of every other scalar outside a string, and of every escaping backslash and control byte inside one, into `idx` (room for `n + 8`), and how many; the `TPasJsonScan` `st` carries whether the next byte is escaped, whether a string is open and whether a scalar goes on, and counts the values and member names (`Nodes`), the scalars that are not strings (`Scalars`) and the bytes of the strings from their opening quote and of the other scalars (`Bytes`). The text ends as if spaces followed it; nothing past `p[n-1]` is read (1.1.118, P202) |
| `pasjson` | `PasJsonIndexBlocks(p, nblocks, st, idx, off)`, `PasJsonIndexCpu`, `PasJsonIndexBase`, `PasJsonIndexPlain(p, n, st, idx, off)` | the same over whole blocks of 64 bytes, for a text that goes on (room for `64 * nblocks + 8`); the two kernels, which take any number of blocks in one call where `PasJsonIndexBlocks` gives them 1024 at most (64 KiB), so the routine can be stopped between two; and the reference byte by byte, which the tests hold them to |
| `pasjson` | `PasJsonEscIndex(p, n, html): Integer`, `PasJsonEscIndexCpu`, `PasJsonEscIndexBase`, `PasJsonEscIndexPlain` | the place from 0 of the first of the `n` bytes at `p` that JSON writes escaped (a quote, a backslash, a byte below 20h and, with `html`, `&`, `<` and `>`), -1 when there is none; the kernels read aligned blocks, which never cross a page, and `PasJsonEscIndex` gives them at most 64 KiB a call (1.1.120, P270) |
| `pashash` | `PasHex(s)`, `PasMd5(s)`, `PasSha3(s, bits)`, `PasAdler32(s, adler)`, `PasFnv1a32(s)`, `PasFnv1a64(s)`, `PasMurmur3(s, seed)`, `PasSipHash(s, k0, k1)` | the bodies of `Hex`, `Md5`, `Sha3_*`, `Adler32`, `Fnv1a32`, `Fnv1a64`, `Murmur3` and `SipHash`, one each |
| `pashash` | `PasSha1Cpu(s)`, `PasSha1Base(s)`, and the same pairs for `Sha224`, `Sha256`, `Sha384`, `Sha512`; `PasHmacCpu(alg, key, msg)`, `PasHmacBase` (alg 0 MD5, 1 SHA-1, 2 SHA-224, 3 SHA-256, 4 SHA-384, 5 SHA-512); `PasCrc32Cpu(s, crc)`, `PasCrc32Base`, `PasCrc32cCpu`, `PasCrc32cBase`; `PasMerkleRootCpu(leaves)`, `PasMerkleRootBase`, `PasMerkleProofCpu(leaves, i)`, `PasMerkleProofBase`, `PasMerkleCheckCpu(leaf, i, n, proof, root)`, `PasMerkleCheckBase` | the two bodies of each word, the `Cpu` one on the processor's instructions and the `Base` one in Pascal; the compiler calls one by `-cpu` ([§22](Command-Reference)), a program that calls `Cpu` itself answers for the processor it runs on |
| `pastree` | `PasTreeNew`, `PasTreeGet`, `PasTreePut`, `PasTreeDelete`, `PasTreeClear`, `PasTreeStep`, `PasTreeBound`, `PasTreeRank`, `PasTreeKeyAt`, `PasTreePop`, `PasTreeSplit`, `PasTreeJoin`, `PasHeapNew`, `PasHeapPush`, `PasHeapPop`, `PasHeapLow`, `PasHeapEmpty` | the tree and heap words, taking the compiler's descriptor of the type (key kind and sizes) and keys by address: written for the compiler, not for a program, which has `t[k]`, `Push` and the rest |
| `pastree` | `PasStoreOpen(path): Pointer`, `PasStorePut(db, k, v)`, `PasStoreGet(db, k): string`, `PasStoreHas(db, k): Boolean`, `PasStoreDelete(db, k)`, `PasStoreSync(db)`, `PasStoreClose(db)`, `PasStoreAbandon(db)` | the store words; `k in db` is `PasStoreHas` |

```
ok := PasParseReal('0.5', bits);       { True; bits = $3FE0000000000000 }
s := PasFmtReal(3.14159, 8, 2);        { '    3.14' }
```

With `uses pasnum`, a number is read where it lies and written into a
buffer, as a JSON reader and writer do:

```
t := '[1.5e-7,42]';
if PasNumScan(@t[2], Length(t) - 1, True, sc) then   { sc.Len = 6: the comma ends it }
  if PasNumF64(@t[2], sc, bits) then                  { bits = 1.5e-7's, in range }
    n := PasNumAppendF64(@buf[0], bits);               { buf = '1.5e-7', n = 6 }
```

With `uses pasjson`, a text is scanned for the places of its values:

```
t := '{"a":[1,"x\"y"]}';
PasJsonScanStart(st);
k := PasJsonIndex(@t[1], Length(t), st, @idx[0], 0);
{ k = 12: 0 1 3 4 5 6 7 8 10 13 14 15, the brace, the quotes of "a",
  the colon, the bracket, the 1, the comma, the quotes of the string and
  its backslash, the closing bracket and brace; st.Nodes = 5 (the
  object, "a", the array, 1 and the string), st.Bytes = 8 }
```

A missing core unit stops the compile with a message that names it:
`the core unit pasheap is missing (build/pasheap.pi)` for every program,
`map needs the core unit pasmap (build/pasmap.pi)`, `sync types need the
core unit pasroutines (build/pasroutines.pi)` and `Write of a real or a
width needs the core unit pasfmt`.

`uses pasnet` gives sockets, in Pascal over `Syscall` and the epoll
parking of the runtime:

```
TcpListen(port)  TcpPort(fd)  TcpAccept(fd)  TcpConnect(host, port)
TcpRead(fd, max)  TcpWrite(fd, data)  TcpClose(fd)
TcpListen6  TcpConnect6  TcpAccept6  TcpReadDeadline(fd, max, ms)
UdpBind  UdpPort  UdpSend  UdpRecv  UdpClose
```

Port 0 asks the kernel for a free port and `TcpPort` tells which one.
`TcpConnect` and `UdpSend` read their host as `TcpConnectTo` and
`UdpSendTo` do, a dotted quad, an IPv6 literal or a name, and answer -1
for one they cannot use (1.1.300); they ended the program on anything
but digits and dots.
`TcpReadDeadline` returns an empty string when the timer fires first,
and reads at most 512 bytes a call. A
routine that waits on a socket parks; the thread serves other routines.
The bytes `TcpRead` gives are an ordinary string, which the collector
gives back when nothing holds it.

**Servers (1.1.1).** A host is a dotted quad, an IPv6 literal (`::1`,
`fe80::1`, `::ffff:1.2.3.4`, with or without brackets) or a name,
which `Resolve(name)` turns into a dotted quad by /etc/hosts and then
the first nameserver of /etc/resolv.conf over UDP (`localhost` is
`127.0.0.1`; `''` when nothing knows it). It asks as Go's resolver does
(1.1.299): each question takes an id from the kernel's randomness, goes
over a socket connected to the nameserver, and every datagram that is
not the response to it (its id, its question's type, class and name,
the letters without regard to case) is ignored until the try's two
seconds run out; a response, with an answer or with none, ends it. A
host that is no domain name (letters, digits, hyphens and underscores
in labels of 1 to 63, not digits and dots alone) is no host and goes to
no nameserver, as in Go. `ResolveVia(name, server, port, ms)` asks the
nameserver it names,
within `ms` milliseconds. `HostToV4(s, ip)`,
`HostToV6(s, a)` (16 bytes), `V4ToStr`, `V6ToStr` (the longest run of
zeros as `::`, a mapped address as `::ffff:a.b.c.d`) and `IsV6Text`
read and write them.

| Word | What it does |
|---|---|
| `TcpListenAt(host, port, backlog)` | a listener at `host` of either family (`''`, `0.0.0.0` or `::` for every address; on `::` IPv4 connections come too), `SO_REUSEADDR` and `TCP_NODELAY` set, the backlog 4096 when 0 or less; `NetAccept` and `TcpAccept` park on it |
| `TcpConnectTo(host, port)` | a connection to a literal of either family or a name, parking while it is made as Go's `connect` waits: a spurious wake or an interrupted call waits on, a refused or unreachable one fails; -1 when it fails |
| `TcpConnectToMs(host, port, ms)` | the same within `ms` milliseconds of the call, the name's resolution included, as Go's `Dialer.Timeout` bounds both, else -1; 0 or less is a deadline already past, as `WaitMs` takes it (Go's `Timeout` of 0 is no limit, which here is `TcpConnectTo`) (1.1.102) |
| `TcpPeer(fd)`, `TcpLocal(fd)` | the two ends as `host:port`, `[host]:port` for IPv6; `''` on an error |
| `TcpShutdown(fd, how)` | no more reading (0), no more writing (1: the peer reads the end of the stream), both (2) |
| `TcpKeepAlive(fd, on)` | the kernel's keep-alive probes |
| `TcpTuneKeepAlive(fd, idleSec, intervalSec, count)` | set idle time and interval (1 to 32767 seconds each), probe count (1 to 127), then enable keepalive on this socket. Returns 0 or a negative errno. Earlier options can remain set on failure |
| `TcpOutQueue(fd)` | Linux SIOCOUTQ on an established TCP socket, in bytes, or a negative errno |
| `SockBuffers(fd, recv, send)` | the kernel's buffers of a socket, TCP or UDP, 0 leaves one alone; a datagram server under load wants megabytes |
| `TcpReadLine(fd, buf, line)` | a line without its LF and a CR before it, from the string `buf` the caller keeps for the connection, reading more into it as needed; False at the end of the stream with what was left in `line` |
| `TcpReadN(fd, n, buf, data)` | exactly `n` bytes, from `buf` first; False at the end of the stream |
| `UdpBindAt(host, port)` | a datagram socket at `host` of either family |
| `UdpSendTo(fd, host, port, data)` | a datagram of up to 65507 bytes to a literal or a name |
| `UdpDestination(host, port, dest)` | fill a `TUdpDestination` once for a fixed peer. Use it only on success. Resolve again to pick up address changes |
| `UdpSendPacket(fd, dest, data)` | send to a prepared destination. Returns the byte count or a negative error. Rejects more than 65507 bytes with -90 |
| `UdpRecvInto(fd, buf, capacity, ms)` | receive into caller storage and return the original datagram length, even when it exceeds capacity. Poll once for `ms <= 0`. Returns -110 on timeout or another negative error on failure |
| `UdpRecvFrom(fd, max, host, port)` | a datagram and its sender, parking until one comes: `host` a dotted quad or an IPv6 address without brackets, an empty datagram `''` with its sender; `UdpSend` and `UdpRecv` take datagrams of up to 65536 bytes too |
| `UdpRecvFromMs(fd, max, ms, host, port)` | the same within `ms` milliseconds, else `''` with `host` `''`: a client of a lossy protocol asks again (one body with `UdpRecvFrom` since 1.1.101) |
| `RaiseFdLimit` | the descriptor limit raised to what the system allows (the hard limit): the new soft limit. A server of tens of thousands of connections calls it first |
| `DnsQueryA(name, id)`, `DnsAnswerA(msg, id)` | a question for an A record and the first A of its answer as a dotted quad (`''` when none or the id differs) |
| `DnsQuestionName(msg)`, `DnsReplyA(query, ip4, ttl)`, `DnsReplyNx(query)` | what a server needs: the name asked, an answer with one A record, no such name |

**Unix-domain sockets (1.1.1).** A path, or an abstract name when it
starts with `@` (no file is made). The runtime's words serve a Unix
stream socket as they serve TCP: `NetAccept`, `NetRead`, `NetWrite`,
`TcpRead`, `TcpWrite`, `TcpReadLine`, `TcpReadN`, `TcpShutdown` and
`TcpClose` take its descriptor.

| Word | What it does |
|---|---|
| `UnixListen(path)` | a listening stream socket at `path`, the file there removed first; `UnixAccept(fd)` (or `TcpAccept`) parks for a connection |
| `UnixConnect(path)` | a connection to the socket at `path`; while the listener's backlog is full the routine parks a moment and tries again |
| `UnixConnectMs(path, ms)` | attempt a connection and bound backlog retries in milliseconds. Returns a descriptor or -1 |
| `UnixBind(path)`, `UnixSendTo(fd, path, data)`, `UnixRecvFrom(fd, max, from)` | datagrams: a socket at `path` (`''` for one without a name), a datagram to a path, a datagram with its sender's name |
| `UnixPair(a, b)` | two stream sockets joined to each other in this process, a routine at each end |
| `UnixPeer(fd, pid, uid, group)` | the process, user and group at the other end of a stream socket (`SO_PEERCRED`) |
| `UnixSendFd(fd, passed, data)`, `UnixRecvFd(fd, max, passed)` | a descriptor along with a message (`SCM_RIGHTS`): the receiver gets its own descriptor for the same open file |
| `UnixClose(fd)`, `UnixUnlink(path)` | the descriptor off the poller and closed; the socket file removed |
| `WaitAny(fds, ev, ms)` | the first of the slice `fds` ready for `ev` (1 to read, 4 to write) within `ms` milliseconds, as an index, or -1; the routine parks |

[`testdata/unixsock`](https://github.com/garacil/paslang/blob/main/testdata/unixsock.paslang) runs every one of them on both machines, and
`termd -unix path` serves the terminal on a Unix socket, its client
connecting with `termd -connect path`.

**Datagram limits and slow subscribers.** Use a nonblocking socket from
`UdpBindAt` and keep the writable buffer alive until the call returns.
`UdpRecvInto` uses Linux MSG_TRUNC and allocates no string per packet.
A zero result means an empty packet. If the result exceeds the capacity,
the kernel has consumed the packet and may have copied a prefix. Discard
that prefix before passing any data to the parser.

```
n := UdpRecvInto(fd, @buf[0], SizeOf(buf), 5000);
if n > SizeOf(buf) then Inc(oversize)
else if n >= 0 then HandlePacket(@buf[0], n)
else if n <> -110 then HandleError(n);
```

`TcpOutQueue` includes unsent data and bytes awaiting acknowledgement.
An acknowledgement only tells you that the peer's TCP stack received
the data. The remote application may still have the whole message in
its receive buffer. Treat the result as a sample for backpressure.
Check for a negative result before comparing it with a byte limit.
See [Linux tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html)
and [recv(2)](https://man7.org/linux/man-pages/man2/recv.2.html).

### Shared memory with passhm

`uses passhm` maps a Linux file under `/dev/shm`. Supply a single name,
optionally starting with one slash. The functions below return zero
on success and a negative errno on failure.

| Call | Effect |
|---|---|
| `ShmCreate(name, size, mode, mapping)` | exclusively create a new file, set its size and map it read/write. Use 384 for octal 0600. The process umask applies |
| `ShmOpen(name, size, readOnly, mapping)` | map an existing regular file of exactly this size. Pass True for an independent read-only reader |
| `ShmClose(mapping)` | unmap the full view and clear the record on success |
| `ShmUnlink(name)` | remove the name. Existing mappings remain valid |

Pass an empty `TShmView` for the output. The descriptor closes after
mapping. The view owns `Size` bytes at `Data` and uses MAP_SHARED. Give
one routine responsibility for closing it. Never truncate a file under
a live view. A `Pointer` into an external mapping survives stack growth
and collection. The collector ignores addresses outside its heap and
does not keep the mapping open. Stop all users, including routines
that might resume after waiting, before unmapping. Keep managed values
and process addresses out of the file.

Use byte offsets for a packed format. Check that the entire field lies
within the view before using a memory word. For a signed little-endian
32-bit field at byte 18 of a 23-byte record, read
`Int32(LoadLE32(PByte(p) + 18))`. The unaligned load is ordinary.
For a length byte followed by `capacity` bytes, use
`ShmGetString(p, capacity, value)` and `ShmPutString(p, capacity, value)`.
Both require space for the whole field, including the length byte.
They return False for a capacity outside 0 through 255 or a length
larger than the capacity. The writer preserves unused trailing bytes.
Initialize them explicitly when the format requires zero padding.

For an aligned word at a raw address, `ShmLoad32` and `ShmStore32`
use acquire and release ordering. `ShmFetchAdd32(p, delta)` returns
the previous value and adds modulo 2 to the power 32.
`ShmCas32(p, expected, desired)` returns True on replacement.
The 32-bit words use `UInt32`. The same four operations ending in
`64` use `Integer`. A nil or misaligned address raises
`EArgumentException`. Align each word to its own width in bytes and
keep the storage valid for the entire operation.

A sequence counter can live in process memory alongside a mapping.
One writer increments it before and after the update. A reader loads
the counter, retries if odd, copies the fields, calls `ShmReadFence`
and loads the counter again. Accept the copy only if both readings
match and the counter cannot have wrapped during the copy. A reader
in another process has no access to this private counter and may see
an update in progress. See `testdata/shmviews.paslang`.

### Service notifications

For an application with a small INI file, `testdata/servicefiles.paslang`
shows section and key lookup with a fallback, whole-line comments and
literal values. The last matching key wins. Its logging routine opens
the replacement path with `paslib.FileAppend` (O_APPEND) after rotation.
It closes the old descriptor only if opening the new one succeeded.
Send the reload request to the routine that owns the descriptor.

**Telling systemd (1.2.370, P560).** `uses passystemd` is `sd_notify(3)`
and `sd_watchdog_enabled(3)` over the datagram words above: a service
of `Type=notify` says when it is ready, one with `WatchdogSec=` says
that it is alive, and systemd restarts it when the pings stop.

| Word | What it does |
|---|---|
| `SdNotify(state)` | one datagram with `state`, a list of assignments one to a line (`READY=1`, `WATCHDOG=1`, `STATUS=text`, `STOPPING=1`, `MAINPID=n`; a last line feed is implied), to the socket `$NOTIFY_SOCKET` names, a path or `@name` for an abstract one: `True` when it was sent, `False` when the variable is unset or starts with anything else (`vsock:` is not served), when `state` is empty or when nobody listens |
| `SdNotifyTo(address, state)` | the same to the socket `address` |
| `SdWatchdogUsec` | the microseconds of `$WATCHDOG_USEC` when they are for this process (`$WATCHDOG_PID` unset or this process's number), else 0: unset, zero, not decimal digits, above `Int64`, or for another process |
| `SdWatchdogOf(usec, havepid, pid, self)` | the same from the two texts and this process's number |

A service that waits for work pings from the loop that does the work,
at least every half of the time `SdWatchdogUsec` gives, so that a worker
that hangs is not reported alive by a routine of its own:

```pascal
  half := SdWatchdogUsec div 2000;      { milliseconds; 0: no watchdog }
  SdNotify('READY=1' + #10 + 'STATUS=waiting');
  while Working do
  begin
    WaitForWork(half);                  { at most half of the watchdog time }
    SdNotify('WATCHDOG=1' + #10 + 'STATUS=' + Status);
  end;
  SdNotify('STOPPING=1');
```

The send is a socket with no name, three system calls and no wait, as
libsystemd's is; the kernel gives systemd the process behind it, so
`NotifyAccess=main` (the default of `Type=notify`) takes it from the
main process. The environment is read once, at the start, so there is
no `unset_environment`; file descriptors (`FDSTORE=1`) and
`sd_notify_barrier` are not here. [`testdata/sdnotify`](https://github.com/garacil/paslang/blob/main/testdata/sdnotify.paslang) sends to an
abstract name and to a path it listens at, and `make check` runs it with
chosen `NOTIFY_SOCKET`, `WATCHDOG_USEC` and `WATCHDOG_PID` on both machines.

Eight servers show them, each with a `-selftest n` that runs `n`
client routines in the same process and checks every answer (`make
check` runs them with 2000 on amd64 and 300 under qemu): `examples/httpd`
(HTTP/1.1 with keep-alive, a routine per connection), [`examples/dnsd`](https://github.com/garacil/paslang/blob/main/examples/dnsd.paslang)
(A records from a table over UDP), [`examples/termd`](https://github.com/garacil/paslang/blob/main/examples/termd.paslang) (a line
protocol with sessions that talk to each other, and its client), and
after them [`examples/ftpd`](https://github.com/garacil/paslang/blob/main/examples/ftpd.paslang), [`examples/ntpd`](https://github.com/garacil/paslang/blob/main/examples/ntpd.paslang), [`examples/wsd`](https://github.com/garacil/paslang/blob/main/examples/wsd.paslang),
[`examples/chat`](https://github.com/garacil/paslang/blob/main/examples/chat.paslang) and [`examples/proxy`](https://github.com/garacil/paslang/blob/main/examples/proxy.paslang). A
routine per connection costs a few kilobytes of stack and nothing
else: ten thousand clients make thirty thousand requests of `httpd`
in about a second, in one process with the clients.

A burst of connections larger than the kernel's SYN backlog
(`net.ipv4.tcp_max_syn_backlog`, 2048 by default) is answered with SYN
cookies, and a connection whose last ACK meets a full accept queue is
dropped with nothing kept to retry it: the client believes it is
connected and the server never heard of it. Where the client speaks
first, as in HTTP, its first bytes bring the connection back. Where the
server speaks first, with a greeting, as `termd`, `ftpd` and `chat` do,
a client reads the greeting with a deadline (`TcpReadDeadline`) and
connects again when it does not come, as their self-tests do; a server
that expects such bursts can also raise the backlog. A write to a peer
that has gone away fails (`TcpWrite` below 0) and the program goes on:
socket writes never raise `SIGPIPE`.

Any write to a pipe or a socket whose other end has gone away answers
`EPIPE` (-32) and the program goes on (1.1.236): every paslang program
has a handler for `SIGPIPE` that does nothing, as a Go program has, so
the kernel's signal ends nothing, and a program it starts gets the
default action back at `exec`, which ignoring the signal would not
give. The standard output and error are the exception, as `os.Stdout`
and `os.Stderr` are in Go: `Write` and `WriteLn` to a pipe whose reader
has gone end the program by `SIGPIPE` (141 in the shell), as `cat`
ends, so `prog | head` stops `prog` ([`testdata/brokenpipe`](https://github.com/garacil/paslang/blob/main/testdata/brokenpipe.paslang)).

[`examples/httpd.paslang`](https://github.com/garacil/paslang/blob/main/examples/httpd.paslang):

```pascal
{ An HTTP/1.1 server on routines (P114): one routine per connection,
  parked on the runtime's poller while it waits, so ten thousand open
  connections are ten thousand small stacks and no threads. Keep-alive
  by default, as the protocol says; GET / is a page, GET /hello a
  greeting, GET /stats the counters, GET /stats.json the same as JSON,
  JsonOf of a record (P210), anything else 404.

    httpd [port]            serve (8080 by default) until killed
    httpd -selftest [n]     n client routines (2000 by default), three
                            requests each on one kept-alive connection,
                            in this same process, then /stats.json read
                            back into the record; prints the totals

  make check runs the self-test on both machines. }
program httpd;

uses pasnet, paslib;

const
  Requests = 3;

type
  TStats = record
    Connections: Integer json 'connections';
    Requests: Integer json 'requests';
    Bad: Integer json 'bad';
  end;

var
  served, opened, bad: Integer;   { the counters, AtomicAdd from every routine }
  done: WaitGroup;

function Header(Code: Integer; const Text: string; const Body: string; KeepAlive: Boolean;
  const Kind: string = 'text/plain'): string;
const
  Prefix = 'HTTP/1.1 ';
  Media = #13#10 + 'Content-Type: ';
  SizeField = '; charset=utf-8' + #13#10 + 'Content-Length: ';
var
  codeText, sizeText, connection: string;
  cursor: Integer;

  procedure Put(const S: string);
  begin
    if Length(S) = 0 then Exit;
    Move(S[1], Result[cursor], Length(S));
    Inc(cursor, Length(S));
  end;

begin
  codeText := IntToStr(Code);
  sizeText := IntToStr(Length(Body));
  if KeepAlive then connection := 'Connection: keep-alive' + #13#10#13#10
  else connection := 'Connection: close' + #13#10#13#10;
  { Reserve the complete response once as Go strings.Join does. }
  SetLength(Result, Length(Prefix) + Length(codeText) + 1 + Length(Text) +
    Length(Media) + Length(Kind) + Length(SizeField) + Length(sizeText) +
    2 + Length(connection) + Length(Body));
  cursor := 1;
  Put(Prefix);
  Put(codeText);
  Put(' ');
  Put(Text);
  Put(Media);
  Put(Kind);
  Put(SizeField);
  Put(sizeText);
  Put(#13#10);
  Put(connection);
  Put(Body);
end;

{ The word from position I of S up to the next space, I moved past it. }
function Token(const S: string; var I: Integer): string;
var
  j: Integer;
begin
  j := I;
  while (j <= Length(S)) and (S[j] <> ' ') do
    j := j + 1;
  Result := Copy(S, I, j - I);
  I := j;
  while (I <= Length(S)) and (S[I] = ' ') do
    I := I + 1;
end;

function Answer(const Method, Path: string; KeepAlive: Boolean): string;
var
  body: string;
  st: TStats;
begin
  if Method <> 'GET' then
  begin
    Result := Header(405, 'Method Not Allowed', 'only GET' + #10, KeepAlive);
    Exit;
  end;
  if Path = '/' then
    body := 'paslang httpd: a routine per connection, parked between requests.' + #10 +
      'Try /hello, /stats and /stats.json.' + #10
  else if Path = '/hello' then
    body := 'hello' + #10
  else if Path = '/stats' then
    body := 'connections ' + IntToStr(opened) + #10 + 'requests ' + IntToStr(served) + #10 +
      'bad ' + IntToStr(bad) + #10
  else if Path = '/stats.json' then
  begin
    st.Connections := opened;
    st.Requests := served;
    st.Bad := bad;
    Result := Header(200, 'OK', JsonEncode(JsonOf(st)) + #10, KeepAlive, 'application/json');
    Exit;
  end
  else
  begin
    Result := Header(404, 'Not Found', 'no ' + Path + #10, KeepAlive);
    Exit;
  end;
  Result := Header(200, 'OK', body, KeepAlive);
end;

{ One connection: requests until the peer closes or asks to. }
procedure Serve(C: Integer);
var
  buf, line, method, path, version, key: string;
  i: Integer;
  keep, more: Boolean;
begin
  AtomicAdd(@opened, 1);
  buf := '';
  more := True;
  while more do
  begin
    if not TcpReadLine(C, buf, line) then
      Break;
    if line = '' then
      Continue;                       { a stray empty line between requests }
    i := 1;
    method := Token(line, i);
    path := Token(line, i);
    version := Token(line, i);
    keep := version <> 'HTTP/1.0';
    { the headers up to the empty line; Connection may change keep }
    while TcpReadLine(C, buf, line) and (line <> '') do
    begin
      i := 1;
      key := Token(line, i);
      if (key = 'Connection:') or (key = 'connection:') then
        keep := Token(line, i) <> 'close';
    end;
    if (method = '') or (path = '') then
    begin
      AtomicAdd(@bad, 1);
      Break;
    end;
    AtomicAdd(@served, 1);            { counted before the answer leaves: its client can end, and
                                        the self-test read the count, before this routine runs again }
    if TcpWrite(C, Answer(method, path, keep)) < 0 then
    begin
      AtomicAdd(@served, -1);
      Break;
    end;
    more := keep;
  end;
  TcpClose(C);
end;

procedure AcceptLoop(L: Integer);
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

{ Four acceptors share the runtime's poller and the same listener.
  Reserve before starting any clients or acceptors. Failure to grow
  the table in advance leaves ordinary descriptor allocation intact. }
procedure Listen(L: Integer);
var
  i: Integer;
begin
  for i := 1 to 3 do
    pas AcceptLoop(L);
  AcceptLoop(L);
end;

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

{ The body of the answer to GET Path on a new connection, '' when it
  fails. }
function Fetch(Port: Integer; const Path: string): string;
var
  c, i, n: Integer;
  buf, line, body: string;
begin
  Result := '';
  c := TcpConnectTo('127.0.0.1', Port);
  if c < 0 then
    Exit;
  buf := '';
  n := -1;
  if (TcpWrite(c, 'GET ' + Path + ' HTTP/1.1' + #13#10 + 'Connection: close' + #13#10 + #13#10) >= 0) and
    TcpReadLine(c, buf, line) and (line = 'HTTP/1.1 200 OK') then
  begin
    while TcpReadLine(c, buf, line) and (line <> '') do
    begin
      i := 1;
      if Token(line, i) = 'Content-Length:' then
        n := StrToIntDef(Token(line, i), -1);
    end;
    if (n >= 0) and TcpReadN(c, n, buf, body) then
      Result := body;
  end;
  TcpClose(c);
end;

{ A client of the self-test: one connection, Requests requests, each
  answer checked. }
procedure Client(Port, Id: Integer);
var
  c, k, i, n: Integer;
  buf, line, body: string;
  ok: Boolean;
begin
  c := TcpConnectTo('127.0.0.1', Port);
  if c < 0 then
  begin
    AtomicAdd(@bad, 1);
    done.Done;
    Exit;
  end;
  buf := '';
  for k := 1 to Requests do
  begin
    if TcpWrite(c, 'GET /hello HTTP/1.1' + #13#10 + 'Host: self' + #13#10 + #13#10) < 0 then
    begin
      AtomicAdd(@bad, 1);
      Break;
    end;
    ok := TcpReadLine(c, buf, line) and (line = 'HTTP/1.1 200 OK');
    n := -1;
    while ok and TcpReadLine(c, buf, line) and (line <> '') do
    begin
      i := 1;
      if Token(line, i) = 'Content-Length:' then
        n := StrToIntDef(Token(line, i), -1);
    end;
    if ok and (n >= 0) then
      ok := TcpReadN(c, n, buf, body) and (body = 'hello' + #10)
    else
      ok := False;
    if not ok then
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
  l, i, lim, port: Integer;
  st: TStats;
  e: EJsonError;
begin
  lim := RaiseFdLimit;
  if lim < 2 * N + 64 then
    N := (lim - 64) div 2;
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('httpd: cannot listen');
    Halt(1);
  end;
  TcpReserve(l, 4096);
  port := TcpPort(l);
  pas Listen(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(port, i);
  done.Wait;
  WriteLn(N, ' clients, ', N * Requests, ' requests, ', served, ' served, ', bad, ' bad');
  if (served <> N * Requests) or (bad <> 0) then
    Halt(1);
  { the counters as JSON, read back into the record: this request is
    the last one served and its connection the last opened }
  if not TryJsonDecode(Fetch(port, '/stats.json'), st, e) then
  begin
    WriteLn('httpd: /stats.json: ', e.Message);
    Halt(1);
  end;
  WriteLn('stats.json: ', st.Connections, ' connections, ', st.Requests, ' requests, ', st.Bad, ' bad');
  if (st.Connections <> N + 1) or (st.Requests <> N * Requests + 1) or (st.Bad <> 0) then
    Halt(1);
  Halt(0);                { the acceptors stay parked until process exit }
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
  port := 8080;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 8080);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('httpd: cannot listen on port ', port);
    Halt(1);
  end;
  TcpReserve(l, 4096);
  WriteLn('httpd: listening on port ', TcpPort(l), ' (GET /, /hello, /stats, /stats.json)');
  Listen(l);
end.
```

[`examples/dnsd.paslang`](https://github.com/garacil/paslang/blob/main/examples/dnsd.paslang):

```pascal
{ A DNS server over UDP on routines (P114): a table of names and IPv4
  addresses, an A answer for each, NXDOMAIN for the rest, the question
  echoed as the protocol asks (RFC 1035). One routine reads datagrams
  and answers; the peer's address comes with each datagram.

    dnsd [port]             serve (5353 by default) until killed; try
                            dig @127.0.0.1 -p 5353 one.example
    dnsd -selftest [n]      n client routines (2000 by default) ask a
                            name each and check the answer

  The names served: one.example 10.0.0.1, two.example 10.0.0.2, and
  n.example for any number n up to 65535 as 10.(n div 256).(n mod 256)
  with a leading 10.0. }
program dnsd;

uses pasnet, paslib;

var
  answered, missed, bad: Integer;
  done: WaitGroup;

{ The address of a name, 0 when the table has none. }
function Lookup(const Name: string): Integer;
var
  n: string;
  v, i: Integer;
begin
  Result := 0;
  n := Name;
  if (Length(n) > 0) and (n[Length(n)] = '.') then
    n := Copy(n, 1, Length(n) - 1);
  if n = 'one.example' then
    Result := $0A000001
  else if n = 'two.example' then
    Result := $0A000002
  else if (Length(n) > 8) and (Copy(n, Length(n) - 7, 8) = '.example') then
  begin
    v := 0;
    for i := 1 to Length(n) - 8 do
    begin
      if (n[i] < '0') or (n[i] > '9') then
        Exit;
      v := v * 10 + Ord(n[i]) - 48;
      if v > 65535 then
        Exit;
    end;
    Result := $0A000000 + v;
  end;
end;

procedure Serve(Fd: Integer);
var
  q, host, name, reply: string;
  port, ip: Integer;
begin
  while True do
  begin
    q := UdpRecvFrom(Fd, 512, host, port);
    if q = '' then
      Break;
    name := DnsQuestionName(q);
    if name = '' then
    begin
      AtomicAdd(@bad, 1);
      Continue;
    end;
    ip := Lookup(name);
    if ip = 0 then
    begin
      reply := DnsReplyNx(q);
      AtomicAdd(@missed, 1);
    end
    else
    begin
      reply := DnsReplyA(q, ip, 60);
      AtomicAdd(@answered, 1);
    end;
    UdpSendTo(Fd, host, port, reply);
  end;
end;

{ A client of the self-test: asks for Id.example, expects 10.x.y. }
procedure Client(Port, Id: Integer);
var
  fd, n, p, ip: Integer;
  q, m, host, got, want: string;
begin
  fd := UdpBindAt('', 0);
  if fd < 0 then
  begin
    AtomicAdd(@bad, 1);
    done.Done;
    Exit;
  end;
  q := DnsQueryA(IntToStr(Id) + '.example', Id and 65535);
  got := '';
  { a datagram may be lost: three tries, two seconds each, as a
    resolver does }
  for n := 1 to 3 do
  begin
    if UdpSendTo(fd, '127.0.0.1', Port, q) < 0 then
      Break;
    m := UdpRecvFromMs(fd, 512, 2000, host, p);
    got := DnsAnswerA(m, Id and 65535);
    if got <> '' then
      Break;
  end;
  want := '10.0.' + IntToStr(Id shr 8) + '.' + IntToStr(Id and 255);
  if got <> want then
    AtomicAdd(@bad, 1);
  UdpClose(fd);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  s, i, port: Integer;
begin
  RaiseFdLimit;
  s := UdpBindAt('', 0);
  if s < 0 then
  begin
    WriteLn('dnsd: cannot bind');
    Halt(1);
  end;
  SockBuffers(s, 8388608, 0);   { the queries of thousands of clients at once }
  port := UdpPort(s);
  pas Serve(s);
  done.Add(N);
  for i := 1 to N do
    pas Client(port, i);
  done.Wait;
  WriteLn(N, ' clients, ', answered, ' answered, ', missed, ' missed, ', bad, ' bad');
  if (answered <> N) or (bad <> 0) then
    Halt(1);
  Halt(0);                { the server routine parks for ever: end without waiting for it }
end;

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

var
  port, s: Integer;
begin
  if (ParamCount >= 1) and (ParamStr(1) = '-selftest') then
  begin
    if ParamCount >= 2 then
      SelfTest(StrToIntDef(ParamStr(2), 2000))
    else
      SelfTest(2000);
    Exit;
  end;
  port := 5353;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 5353);
  s := UdpBindAt('', port);
  if s < 0 then
  begin
    WriteLn('dnsd: cannot bind port ', port);
    Halt(1);
  end;
  SockBuffers(s, 8388608, 0);
  WriteLn('dnsd: serving one.example, two.example and <n>.example on UDP port ', UdpPort(s));
  Serve(s);
end.
```

[`examples/termd.paslang`](https://github.com/garacil/paslang/blob/main/examples/termd.paslang):

```pascal
{ A terminal server and its client (P114): a line protocol over TCP,
  one routine per session, the sessions in a map guarded by a mutex,
  and say broadcasts to every other session through its channel, so a
  session's writer is one routine and no two write at once.

    termd [port]            serve (2323 by default) until killed
    termd -unix path        serve on a Unix-domain socket at path
                            (@name for an abstract one) and the client
                            connects with -connect path
    termd -connect host port   a client: your lines go up, its answers
                            come down, until quit, an empty line or
                            the end of the input
    termd -selftest [n]     n sessions (2000 by default) run the
                            commands and check every answer

  The commands: help, name <yours>, who, echo <text>, say <text>,
  count, quit. }
program termd;

uses pasnet, paslib;

type
  PSession = ^TSession;
  TSession = record
    Fd: Integer;
    Name: string;
    Out: chan of string;      { lines to write, one writer routine; a
                                line of one LF alone tells it to close }
  end;

var
  sessions: map[Integer] of PSession;
  guard: Mutex;
  nextId, quitCount, bad: Integer;
  done: WaitGroup;
  { A bounded cache as in Go sync.Pool, protected here by the
    session mutex. A miss always creates a fresh channel. }
  spare: array[0..63] of PSession;
  available: Integer;

{ The writer of a session: what the channel brings goes to the socket. }
procedure Writer(S: PSession);
var
  line: string;
begin
  while True do
  begin
    line := Recv(S^.Out);
    if line = #10 then          { no line holds an LF: the end }
      Break;
    TcpWrite(S^.Fd, line + #10);
  end;
  TcpClose(S^.Fd);
  { Session removes S under guard before sending the final LF.
    Broadcast holds guard through Send, so no sender can still
    have work for this writer. Only the writer returns S. }
  S^.Name := '';
  guard.Lock;
  if available < Length(spare) then
  begin
    spare[available] := S;
    Inc(available);
  end;
  guard.Unlock;
end;

procedure Broadcast(From: PSession; const Text: string);
var
  id: Integer;
  s: PSession;
begin
  guard.Lock;
  for id, s in sessions do
    if s <> From then
      Send(s^.Out, '[' + From^.Name + '] ' + Text);
  guard.Unlock;
end;

function Who: string;
var
  id: Integer;
  s: PSession;
begin
  Result := '';
  guard.Lock;
  for id, s in sessions do
    Result := Result + s^.Name + ' ';
  guard.Unlock;
end;

procedure Session(Fd: Integer);
var
  s: PSession;
  buf, line, cmd, arg: string;
  i, id: Integer;
begin
  guard.Lock;
  if available > 0 then
  begin
    Dec(available);
    s := spare[available];
    spare[available] := nil;
  end
  else
  begin
    New(s);
    s^.Out := MakeChan(64);
  end;
  s^.Fd := Fd;
  nextId := nextId + 1;
  id := nextId;
  s^.Name := 'guest' + IntToStr(id);
  sessions[id] := s;
  guard.Unlock;
  pas Writer(s);
  Send(s^.Out, 'welcome ' + s^.Name + ', type help');
  buf := '';
  while TcpReadLine(Fd, buf, line) do
  begin
    { Split at the first space as in Go strings.Cut. }
    i := Pos(' ', line);
    if i = 0 then
    begin
      cmd := line;
      arg := '';
    end
    else
    begin
      cmd := Copy(line, 1, i - 1);
      arg := Copy(line, i + 1, Length(line) - i);
    end;
    if cmd = 'help' then
      Send(s^.Out, 'help name who echo say count quit')
    else if cmd = 'name' then
    begin
      if arg <> '' then
      begin
        guard.Lock;
        s^.Name := arg;
        guard.Unlock;
      end;
      Send(s^.Out, 'you are ' + s^.Name);
    end
    else if cmd = 'who' then
      Send(s^.Out, Who)
    else if cmd = 'echo' then
      Send(s^.Out, arg)
    else if cmd = 'say' then
    begin
      Broadcast(s, arg);
      Send(s^.Out, 'said');
    end
    else if cmd = 'count' then
    begin
      guard.Lock;
      i := Length(sessions);
      guard.Unlock;
      Send(s^.Out, IntToStr(i));
    end
    else if cmd = 'quit' then
    begin
      { the session is over before bye goes out, so a client that has
        read bye finds the count updated }
      guard.Lock;
      Delete(sessions, id);
      quitCount := quitCount + 1;
      guard.Unlock;
      Send(s^.Out, 'bye');
      Send(s^.Out, #10);
      Exit;
    end
    else
      Send(s^.Out, 'what? ' + cmd);
  end;
  { the peer went without quit: not counted as one }
  guard.Lock;
  Delete(sessions, id);
  guard.Unlock;
  Send(s^.Out, #10);        { the writer closes the socket }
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
    pas Session(c);
  end;
end;

{ The TCP listener and the runtime poller are shared. Unix sockets
  still use a single acceptor. }
procedure ListenTcp(L: Integer);
var
  i: Integer;
begin
  for i := 1 to 3 do
    pas Listen(L);
  Listen(L);
end;

function Expect(C: Integer; var Buf: string; const Cmd, Want: string): Boolean;
var
  line: string;
begin
  Result := False;
  if TcpWrite(C, Cmd + #10) < 0 then
    Exit;
  if not TcpReadLine(C, Buf, line) then
    Exit;
  Result := line = Want;
end;

{ A connection that has said welcome, or -1: the greeting is read with
  a deadline and a new connection tried when it does not come. A burst
  of connections past the kernel's SYN backlog is answered with SYN
  cookies, and one whose last ACK meets a full accept queue is dropped
  with nothing kept to retry it: the client holds a connection the
  server never had, and where the server speaks first both would wait
  for ever. }
function Greeted(Port: Integer; var Buf: string): Integer;
var
  k, c: Integer;
  line: string;
begin
  Result := -1;
  for k := 1 to 5 do
  begin
    c := TcpConnectTo('127.0.0.1', Port);
    if c >= 0 then
    begin
      Buf := '';
      if TcpReadLineDeadline(c, 3000, Buf, line) and (Copy(line, 1, 8) = 'welcome ') then
      begin
        Result := c;
        Exit;
      end;
      TcpClose(c);
    end;
  end;
end;

{ A client of the self-test: the commands, every answer checked. }
procedure Client(Port, Id: Integer);
var
  c: Integer;
  buf: string;
  ok: Boolean;
begin
  buf := '';
  c := Greeted(Port, buf);
  if c < 0 then
  begin
    AtomicAdd(@bad, 1);
    done.Done;
    Exit;
  end;
  ok := Expect(c, buf, 'name user' + IntToStr(Id), 'you are user' + IntToStr(Id));
  ok := ok and Expect(c, buf, 'echo hello ' + IntToStr(Id), 'hello ' + IntToStr(Id));
  ok := ok and Expect(c, buf, 'nothing', 'what? nothing');
  ok := ok and Expect(c, buf, 'quit', 'bye');
  if not ok then
    AtomicAdd(@bad, 1);
  TcpClose(c);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  l, i, port: Integer;
begin
  RaiseFdLimit;
  New(sessions);
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('termd: cannot listen');
    Halt(1);
  end;
  TcpReserve(l, 4096);
  port := TcpPort(l);
  pas ListenTcp(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(port, i);
  done.Wait;
  WriteLn(N, ' sessions, ', quitCount, ' quit, ', bad, ' bad');
  if (quitCount <> N) or (bad <> 0) then
    Halt(1);
  Halt(0);                { the server routine parks for ever: end without waiting for it }
end;

{ The client: stdin up, the answers down, in two routines. }
procedure Down(C: Integer);
var
  buf, line: string;
begin
  buf := '';
  while TcpReadLine(C, buf, line) do
    WriteLn(line);
  done.Done;
end;

procedure Connect(const Host: string; Port: Integer);
var
  c: Integer;
  line: string;
begin
  if (Host <> '') and ((Host[1] = '/') or (Host[1] = '@')) then
    c := UnixConnect(Host)          { a Unix-domain socket: the path alone }
  else
    c := TcpConnectTo(Host, Port);
  if c < 0 then
  begin
    WriteLn('termd: cannot connect to ', Host, ':', Port);
    Halt(1);
  end;
  done.Add(1);
  pas Down(c);
  while True do
  begin
    if Eof then                   { the end of the input, never an empty line }
      line := 'quit'
    else
      ReadLn(line);
    if TcpWrite(c, line + #10) < 0 then
      Break;
    if line = 'quit' then
      Break;
  end;
  done.Wait;
  TcpClose(c);
end;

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
  if (ParamCount >= 2) and (ParamStr(1) = '-connect') then
  begin
    if ParamCount >= 3 then
      Connect(ParamStr(2), StrToIntDef(ParamStr(3), 2323))
    else
      Connect(ParamStr(2), 2323);
    Exit;
  end;
  if (ParamCount >= 2) and (ParamStr(1) = '-unix') then
  begin
    New(sessions);
    RaiseFdLimit;
    l := UnixListen(ParamStr(2));
    if l < 0 then
    begin
      WriteLn('termd: cannot listen at ', ParamStr(2));
      Halt(1);
    end;
    WriteLn('termd: listening at ', ParamStr(2), '; termd -connect ', ParamStr(2));
    Listen(l);
    Exit;
  end;
  New(sessions);
  port := 2323;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 2323);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('termd: cannot listen on port ', port);
    Halt(1);
  end;
  TcpReserve(l, 4096);
  port := TcpPort(l);
  WriteLn('termd: listening on port ', port, '; termd -connect 127.0.0.1 ', port);
  ListenTcp(l);
end.
```

An FTP server, RFC 959, with its client in the same program: the
control connection is a line protocol, and each listing or transfer
opens a passive data connection (`PASV`, or `EPSV` for either family)
from a listener on a port the kernel picks, accepted by the command
that follows. The files are under the directory the server is given
and a path never leaves it. `ftpd -client host port user pass ls`
lists, `cat name` prints a file, `get name` fetches it, `put name`
sends one; a real client (`lftp`, `curl ftp://...`) works the same.
The self-test's sessions each make a directory of their own, store a
file, list it, fetch it back and remove both.

[`examples/ftpd.paslang`](https://github.com/garacil/paslang/blob/main/examples/ftpd.paslang):

```pascal
{ An FTP server and its client (P119): RFC 959 over TCP, the control
  connection a line protocol and a passive data connection for each
  listing or transfer, a routine per session, the files under the
  directory it is given. Any user name and password are accepted.

    ftpd [port] [dir]        serve (2121, the current directory) until killed
    ftpd -client host port user pass ls | cat name | get name | put name
                             a client: a listing, a file printed, a
                             file fetched into the current directory,
                             a file sent
    ftpd -selftest [n]       n client sessions (2000 by default) in this
                             process over a temporary directory: each
                             logs in, makes a directory of its own,
                             sends a file there, lists it, fetches it
                             back and checks it, removes both, quits

  The commands: USER, PASS, SYST, TYPE, PWD, CWD, CDUP, MKD, RMD, PASV,
  EPSV, LIST, NLST, RETR, STOR, DELE, SIZE, NOOP, QUIT. make check runs
  the self-test on both machines.

  Passive mode opens a listening port and a connection for every
  listing or transfer, and a closed connection keeps its port for a
  minute (TIME_WAIT): on one address the kernel's ephemeral ports
  (32768 to 60999) hold about five thousand sessions at once, not ten;
  a server for more gives each address its own range. }
program ftpd;

uses pasnet, paslib;

type
  PSession = ^TSession;
  TSession = record
    Fd: Integer;
    Root: string;             { the directory served }
    Cwd: string;              { the current directory under it, '' for the root }
    User: string;
    LoggedIn: Boolean;
    DataL: Integer;           { the listener of PASV, 0 for none }
  end;

var
  stored, fetched, bad: Integer;   { the counters of the self-test }
  done: WaitGroup;

{ ---- small words ---- }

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

function UpperOf(const S: string): string;
var
  i: Integer;
begin
  Result := S;
  for i := 1 to Length(Result) do
    if (Result[i] >= 'a') and (Result[i] <= 'z') then
      Result[i] := Chr(Ord(Result[i]) - 32);
end;

{ The line without its CR: the protocol ends lines in CRLF. }
function Trimmed(const S: string): string;
begin
  Result := S;
  while (Result <> '') and ((Result[Length(Result)] = #13) or (Result[Length(Result)] = ' ')) do
    SetLength(Result, Length(Result) - 1);
end;

{ The first word of S and the rest after the space. }
procedure HeadRest(const S: string; out Head, Rest: string);
var
  i: Integer;
begin
  i := 1;
  while (i <= Length(S)) and (S[i] <> ' ') do
    i := i + 1;
  Head := Copy(S, 1, i - 1);
  while (i <= Length(S)) and (S[i] = ' ') do
    i := i + 1;
  Rest := Copy(S, i, Length(S) - i + 1);
end;

{ Whether Sub occurs in S. }
function Has(const S, Sub: string): Boolean;
var
  i, j: Integer;
begin
  Result := False;
  if (Sub = '') or (Length(Sub) > Length(S)) then
    Exit;
  for i := 1 to Length(S) - Length(Sub) + 1 do
  begin
    j := 1;
    while (j <= Length(Sub)) and (S[i + j - 1] = Sub[j]) do
      j := j + 1;
    if j > Length(Sub) then
    begin
      Result := True;
      Exit;
    end;
  end;
end;

function IsDir(const Path: string): Boolean;
begin
  Result := FileExists(Path + '/.');
end;

{ A path under the root from the client's word: absolute from the root
  or relative to the current directory, . and .. resolved, never above
  the root. '' is the root itself. }
function Under(S: PSession; const Arg: string): string;
var
  parts: array of string;
  p, piece: string;
  i, n: Integer;
begin
  if (Arg <> '') and (Arg[1] = '/') then
    p := Arg
  else if S^.Cwd = '' then
    p := Arg
  else
    p := S^.Cwd + '/' + Arg;
  parts := nil;
  piece := '';
  for i := 1 to Length(p) + 1 do
  begin
    if (i > Length(p)) or (p[i] = '/') then
    begin
      if piece = '..' then
      begin
        if Length(parts) > 0 then
          SetLength(parts, Length(parts) - 1);
      end
      else if (piece <> '') and (piece <> '.') then
      begin
        SetLength(parts, Length(parts) + 1);
        parts[High(parts)] := piece;
      end;
      piece := '';
    end
    else
      piece := piece + p[i];
  end;
  Result := '';
  n := Length(parts);
  for i := 0 to n - 1 do
    if i = 0 then
      Result := parts[i]
    else
      Result := Result + '/' + parts[i];
end;

function RealPath(S: PSession; const Rel: string): string;
begin
  if Rel = '' then
    Result := S^.Root
  else
    Result := S^.Root + '/' + Rel;
end;

procedure RemoveFile(const Path: string);
var
  z: string;
begin
  z := Path + #0;
  if Amd64 = 1 then
    Syscall(87, Integer(@z[1]))
  else
    Syscall(35, -100, Integer(@z[1]), 0);
end;

procedure RemoveDir(const Path: string);
var
  z: string;
begin
  z := Path + #0;
  if Amd64 = 1 then
    Syscall(84, Integer(@z[1]))
  else
    Syscall(35, -100, Integer(@z[1]), 512);
end;

{ Everything a data connection brings until its end. }
function ReadAll(D: Integer): string;
var
  piece: string;
begin
  Result := '';
  while True do
  begin
    piece := TcpRead(D, 65536);
    if piece = '' then
      Break;
    Result := Result + piece;
  end;
end;

{ ---- the server ---- }

procedure Reply(S: PSession; const Text: string);
begin
  TcpWrite(S^.Fd, Text + #13#10);
end;

{ A listing in the form clients expect, one file a line. The lines are
  gathered and joined once: a directory of thousands of files listed by
  thousands of sessions must not copy a growing string for each. }
function Listing(S: PSession; const Rel: string; NamesOnly: Boolean): string;
var
  names, name, full, dir: string;
  lines: array of string;
  i, j, n, total: Integer;
begin
  Result := '';
  dir := RealPath(S, Rel);
  names := ListDir(dir);
  lines := nil;
  total := 0;
  i := 1;
  while i <= Length(names) do
  begin
    j := i;
    while (j <= Length(names)) and (names[j] <> #10) do
      j := j + 1;
    name := Copy(names, i, j - i);
    i := j + 1;
    if name = '' then
      Continue;
    if NamesOnly then
      name := name + #13#10
    else
    begin
      full := dir + '/' + name;
      if IsDir(full) then
        name := 'drwxr-xr-x 1 paslang paslang        0 Jan  1 00:00 ' + name + #13#10
      else
        name := '-rw-r--r-- 1 paslang paslang ' + IntToStr(FileSize(full)) +
          ' Jan  1 00:00 ' + name + #13#10;
    end;
    SetLength(lines, Length(lines) + 1);
    lines[High(lines)] := name;
    total := total + Length(name);
  end;
  SetLength(Result, total);
  n := 1;
  for i := 0 to High(lines) do
  begin
    Move(lines[i][1], Result[n], Length(lines[i]));
    n := n + Length(lines[i]);
  end;
end;

{ The passive data connection: a listener on a port the kernel picks,
  told to the client in the form the command asks for; the transfer
  command that follows accepts the one connection. }
procedure Passive(S: PSession; Epsv: Boolean);
var
  host, local: string;
  port, i: Integer;
begin
  if S^.DataL > 0 then
    TcpClose(S^.DataL);
  S^.DataL := TcpListenAt('', 0, 1);
  if S^.DataL < 0 then
  begin
    S^.DataL := 0;
    Reply(S, '425 cannot open a data port');
    Exit;
  end;
  port := TcpPort(S^.DataL);
  if Epsv then
  begin
    Reply(S, '229 Entering Extended Passive Mode (|||' + IntToStr(port) + '|)');
    Exit;
  end;
  { the address the client reached us at, in the dotted form }
  local := TcpLocal(S^.Fd);
  i := Length(local);
  while (i > 0) and (local[i] <> ':') do
    i := i - 1;
  host := Copy(local, 1, i - 1);
  if (host = '') or (host[1] = '[') then
    host := '127.0.0.1';
  for i := 1 to Length(host) do
    if host[i] = '.' then
      host[i] := ',';
  Reply(S, '227 Entering Passive Mode (' + host + ',' + IntToStr(port div 256) + ',' +
    IntToStr(port mod 256) + ')');
end;

{ The connection of the transfer, or 0 with the refusal sent. }
function DataConn(S: PSession): Integer;
begin
  if S^.DataL = 0 then
  begin
    Reply(S, '425 use PASV first');
    Result := 0;
    Exit;
  end;
  Reply(S, '150 opening the data connection');
  Result := TcpAccept(S^.DataL);
  TcpClose(S^.DataL);
  S^.DataL := 0;
  if Result < 0 then
  begin
    Reply(S, '425 no data connection');
    Result := 0;
  end;
end;

procedure Session(C: Integer; const Root: string);
var
  s: TSession;
  buf, line, cmd, arg, rel, data: string;
  d: Integer;
begin
  s.Fd := C;
  s.Root := Root;
  s.Cwd := '';
  s.User := '';
  s.LoggedIn := False;
  s.DataL := 0;
  buf := '';
  Reply(@s, '220 paslang ftpd ready');
  while TcpReadLine(C, buf, line) do
  begin
    HeadRest(Trimmed(line), cmd, arg);
    cmd := UpperOf(cmd);
    if cmd = 'USER' then
    begin
      s.User := arg;
      Reply(@s, '331 password, please');
    end
    else if cmd = 'PASS' then
    begin
      s.LoggedIn := True;
      Reply(@s, '230 logged in as ' + s.User);
    end
    else if cmd = 'QUIT' then
    begin
      Reply(@s, '221 bye');
      Break;
    end
    else if cmd = 'NOOP' then
      Reply(@s, '200 ok')
    else if cmd = 'SYST' then
      Reply(@s, '215 UNIX Type: L8')
    else if not s.LoggedIn then
      Reply(@s, '530 log in first')
    else if cmd = 'TYPE' then
      Reply(@s, '200 type ' + arg)
    else if cmd = 'PWD' then
      Reply(@s, '257 "/' + s.Cwd + '" is the current directory')
    else if (cmd = 'CWD') or (cmd = 'CDUP') then
    begin
      if cmd = 'CDUP' then
        rel := Under(@s, '..')
      else
        rel := Under(@s, arg);
      if IsDir(RealPath(@s, rel)) then
      begin
        s.Cwd := rel;
        Reply(@s, '250 now in /' + rel);
      end
      else
        Reply(@s, '550 no such directory');
    end
    else if cmd = 'PASV' then
      Passive(@s, False)
    else if cmd = 'EPSV' then
      Passive(@s, True)
    else if (cmd = 'LIST') or (cmd = 'NLST') then
    begin
      rel := Under(@s, arg);
      if not IsDir(RealPath(@s, rel)) then
        Reply(@s, '550 no such directory')
      else
      begin
        d := DataConn(@s);
        if d > 0 then
        begin
          TcpWrite(d, Listing(@s, rel, cmd = 'NLST'));
          TcpClose(d);
          Reply(@s, '226 listing sent');
        end;
      end;
    end
    else if cmd = 'RETR' then
    begin
      rel := Under(@s, arg);
      if (rel = '') or not ReadFile(RealPath(@s, rel), data) then
        Reply(@s, '550 no such file')
      else
      begin
        d := DataConn(@s);
        if d > 0 then
        begin
          TcpWrite(d, data);
          TcpClose(d);
          Reply(@s, '226 file sent');
        end;
      end;
    end
    else if cmd = 'STOR' then
    begin
      rel := Under(@s, arg);
      if rel = '' then
        Reply(@s, '553 a file name, please')
      else
      begin
        d := DataConn(@s);
        if d > 0 then
        begin
          data := ReadAll(d);
          TcpClose(d);
          if WriteFile(RealPath(@s, rel), data) then
            Reply(@s, '226 file stored')
          else
            Reply(@s, '550 cannot write ' + arg);
        end;
      end;
    end
    else if cmd = 'MKD' then
    begin
      rel := Under(@s, arg);
      if (rel = '') or IsDir(RealPath(@s, rel)) then
        Reply(@s, '550 cannot make ' + arg)
      else if EnsureDir(RealPath(@s, rel)) then
        Reply(@s, '257 "/' + rel + '" made')
      else
        Reply(@s, '550 cannot make ' + arg);
    end
    else if cmd = 'RMD' then
    begin
      rel := Under(@s, arg);
      if (rel = '') or not IsDir(RealPath(@s, rel)) then
        Reply(@s, '550 no such directory')
      else
      begin
        RemoveDir(RealPath(@s, rel));
        if IsDir(RealPath(@s, rel)) then
          Reply(@s, '550 not empty')
        else
          Reply(@s, '250 removed');
      end;
    end
    else if cmd = 'DELE' then
    begin
      rel := Under(@s, arg);
      if (rel = '') or not FileExists(RealPath(@s, rel)) then
        Reply(@s, '550 no such file')
      else
      begin
        RemoveFile(RealPath(@s, rel));
        Reply(@s, '250 deleted');
      end;
    end
    else if cmd = 'SIZE' then
    begin
      rel := Under(@s, arg);
      if (rel = '') or not FileExists(RealPath(@s, rel)) then
        Reply(@s, '550 no such file')
      else
        Reply(@s, '213 ' + IntToStr(FileSize(RealPath(@s, rel))));
    end
    else
      Reply(@s, '502 ' + cmd + ' is not a command here');
  end;
  if s.DataL > 0 then
    TcpClose(s.DataL);
  TcpClose(C);
end;

procedure Listen(L: Integer; const Root: string);
var
  c: Integer;
begin
  while True do
  begin
    c := TcpAccept(L);
    if c < 0 then
      Break;
    pas Session(c, Root);
  end;
end;

{ ---- the client ---- }

{ The reply to a command: its lines up to the last one of the code,
  the code given back; 0 when the connection ends. }
function Answer(C: Integer; var Buf: string; out Text: string): Integer;
var
  line: string;
begin
  Result := 0;
  Text := '';
  while TcpReadLine(C, Buf, line) do
  begin
    line := Trimmed(line);
    Text := Text + line + #10;
    if (Length(line) >= 4) and (line[4] = ' ') then
    begin
      Result := StrToIntDef(Copy(line, 1, 3), 0);
      Exit;
    end;
  end;
end;

function Ask(C: Integer; var Buf: string; const Cmd: string; out Text: string): Integer;
begin
  TcpWrite(C, Cmd + #13#10);
  Result := Answer(C, Buf, Text);
end;

{ PASV, and a connection to the port its reply names: h1,h2,h3,h4,p1,p2. }
function OpenData(C: Integer; var Buf: string; const Host: string): Integer;
var
  text, num: string;
  i, k, port: Integer;
  parts: array[0..5] of Integer;
begin
  Result := -1;
  if Ask(C, Buf, 'PASV', text) <> 227 then
    Exit;
  i := 1;
  while (i <= Length(text)) and (text[i] <> '(') do
    i := i + 1;
  i := i + 1;
  for k := 0 to 5 do
  begin
    num := '';
    while (i <= Length(text)) and (text[i] >= '0') and (text[i] <= '9') do
    begin
      num := num + text[i];
      i := i + 1;
    end;
    parts[k] := StrToIntDef(num, 0);
    i := i + 1;
  end;
  port := parts[4] * 256 + parts[5];
  Result := TcpConnectTo(Host, port);
end;

{ The client of the command line: prints every reply. }
procedure Client(const Host: string; Port: Integer; const User, Pass, Cmd, Name: string);
var
  c, d, code: Integer;
  buf, text, data: string;
begin
  c := TcpConnectTo(Host, Port);
  if c < 0 then
  begin
    WriteLn('ftpd: cannot connect to ', Host, ' port ', Port);
    Halt(1);
  end;
  buf := '';
  Answer(c, buf, text);
  Write(text);
  Ask(c, buf, 'USER ' + User, text);
  Write(text);
  if Ask(c, buf, 'PASS ' + Pass, text) <> 230 then
  begin
    Write(text);
    Halt(1);
  end;
  Write(text);
  if (Cmd = 'ls') or (Cmd = 'cat') or (Cmd = 'get') then
  begin
    d := OpenData(c, buf, Host);
    if d < 0 then
    begin
      WriteLn('ftpd: no data connection');
      Halt(1);
    end;
    if Cmd = 'ls' then
      code := Ask(c, buf, 'LIST', text)
    else
      code := Ask(c, buf, 'RETR ' + Name, text);
    Write(text);
    if code <> 150 then
      Halt(1);
    data := ReadAll(d);
    TcpClose(d);
    if Cmd = 'get' then
    begin
      if WriteFile(BaseName(Name), data) then
        WriteLn(Length(data), ' bytes into ', BaseName(Name))
      else
        WriteLn('ftpd: cannot write ', BaseName(Name));
    end
    else
      Write(data);
    Answer(c, buf, text);
    Write(text);
  end
  else if Cmd = 'put' then
  begin
    if not ReadFile(Name, data) then
    begin
      WriteLn('ftpd: cannot read ', Name);
      Halt(1);
    end;
    d := OpenData(c, buf, Host);
    if d < 0 then
    begin
      WriteLn('ftpd: no data connection');
      Halt(1);
    end;
    code := Ask(c, buf, 'STOR ' + BaseName(Name), text);
    Write(text);
    if code <> 150 then
      Halt(1);
    TcpWrite(d, data);
    TcpClose(d);
    Answer(c, buf, text);
    Write(text);
  end
  else
    WriteLn('ftpd: ls, cat name, get name or put name');
  Ask(c, buf, 'QUIT', text);
  Write(text);
  TcpClose(c);
end;

{ ---- the self-test ---- }

{ A connection that has said its greeting, or -1: the greeting is read
  with a deadline and a new connection tried when it does not come. A
  burst of connections past the kernel's SYN backlog is answered with
  SYN cookies, and one whose last ACK meets a full accept queue is
  dropped with nothing kept to retry it: the client holds a connection
  the server never had, and where the server speaks first both would
  wait for ever (termd has the same). }
function Greeted(Port: Integer; var Buf: string): Integer;
var
  k, c: Integer;
  text: string;
begin
  Result := -1;
  for k := 1 to 5 do
  begin
    c := TcpConnectTo('127.0.0.1', Port);
    if c >= 0 then
    begin
      Buf := TcpReadDeadline(c, 512, 3000);
      if (Buf <> '') and (Answer(c, Buf, text) = 220) then
      begin
        Result := c;
        Exit;
      end;
      TcpClose(c);
    end;
  end;
end;

{ One session: log in, make a directory and go there, store a file,
  list, fetch it back and compare, remove the file and the directory. }
procedure TestClient(Port, Id: Integer);
var
  c, d: Integer;
  buf, text, name, sub, body, back: string;
  ok: Boolean;
begin
  ok := False;
  buf := '';
  c := Greeted(Port, buf);
  if c >= 0 then
  begin
    name := 'f' + IntToStr(Id) + '.txt';
    sub := 'd' + IntToStr(Id);
    body := 'hello from session ' + IntToStr(Id) + #10;
    body := body + body + body + body;
    ok := (Ask(c, buf, 'USER test', text) = 331) and
      (Ask(c, buf, 'PASS x', text) = 230) and (Ask(c, buf, 'MKD ' + sub, text) = 257) and
      (Ask(c, buf, 'CWD ' + sub, text) = 250) and
      (Ask(c, buf, 'PWD', text) = 257) and (Copy(text, 1, 6 + Length(sub)) = '257 "/' + sub);
    if ok then
    begin
      d := OpenData(c, buf, '127.0.0.1');
      ok := (d >= 0) and (Ask(c, buf, 'STOR ' + name, text) = 150);
      if ok then
      begin
        TcpWrite(d, body);
        TcpClose(d);
        ok := Answer(c, buf, text) = 226;
      end;
    end;
    if ok then
      AtomicAdd(@stored, 1);
    if ok then
    begin
      d := OpenData(c, buf, '127.0.0.1');
      ok := (d >= 0) and (Ask(c, buf, 'NLST', text) = 150);
      if ok then
      begin
        back := ReadAll(d);
        TcpClose(d);
        ok := (Answer(c, buf, text) = 226) and Has(back, name + #13#10);
      end;
    end;
    if ok then
    begin
      d := OpenData(c, buf, '127.0.0.1');
      ok := (d >= 0) and (Ask(c, buf, 'RETR ' + name, text) = 150);
      if ok then
      begin
        back := ReadAll(d);
        TcpClose(d);
        ok := (Answer(c, buf, text) = 226) and (back = body);
      end;
    end;
    if ok then
      AtomicAdd(@fetched, 1);
    if ok then
      ok := (Ask(c, buf, 'DELE ' + name, text) = 250) and (Ask(c, buf, 'CDUP', text) = 250) and
        (Ask(c, buf, 'RMD ' + sub, text) = 250);
    Ask(c, buf, 'QUIT', text);
    TcpClose(c);
  end;
  if not ok then
    AtomicAdd(@bad, 1);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  l, i, lim: Integer;
  dir: string;
begin
  lim := RaiseFdLimit;
  if lim < 8 * N + 64 then
    N := (lim - 64) div 8;
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('ftpd: cannot listen');
    Halt(1);
  end;
  dir := '/tmp/paslang-ftpd-' + IntToStr(TcpPort(l));
  if not EnsureDir(dir) then
  begin
    WriteLn('ftpd: cannot make ', dir);
    Halt(1);
  end;
  pas Listen(l, dir);
  done.Add(N);
  for i := 1 to N do
    pas TestClient(TcpPort(l), i);
  done.Wait;
  RemoveDir(dir);
  WriteLn(N, ' sessions, ', stored, ' stored, ', fetched, ' fetched, ', bad, ' bad');
  if (stored <> N) or (fetched <> N) or (bad <> 0) then
    Halt(1);
  Halt(0);                { the server routine parks for ever: end without waiting for it }
end;

var
  port, l: Integer;
  root: string;
begin
  if (ParamCount >= 1) and (ParamStr(1) = '-selftest') then
  begin
    if ParamCount >= 2 then
      SelfTest(StrToIntDef(ParamStr(2), 2000))
    else
      SelfTest(2000);
    Exit;
  end;
  if (ParamCount >= 6) and (ParamStr(1) = '-client') then
  begin
    if ParamCount >= 7 then
      Client(ParamStr(2), StrToIntDef(ParamStr(3), 21), ParamStr(4), ParamStr(5), ParamStr(6), ParamStr(7))
    else
      Client(ParamStr(2), StrToIntDef(ParamStr(3), 21), ParamStr(4), ParamStr(5), ParamStr(6), '');
    Exit;
  end;
  port := 2121;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 2121);
  root := '.';
  if ParamCount >= 2 then
    root := ParamStr(2);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('ftpd: cannot listen on port ', port);
    Halt(1);
  end;
  WriteLn('ftpd: listening on port ', TcpPort(l), ', serving ', root);
  Listen(l, root);
end.
```

An NTP server, SNTP after RFC 4330 over UDP, with its client: a
48-byte packet with timestamps as seconds since 1900 and a binary
fraction of a second; the server gives back the client's transmit time
and adds its own clock at receipt and at answer, and the client works
out the offset of the server's clock from its own and the round trip
from the four times. `ntpd -query host [port]` asks any server, `ntpd
[port]` serves the clock of this machine (port 123 needs root), and
`ntpdate -q` or `chronyc` can ask it.

[`examples/ntpd.paslang`](https://github.com/garacil/paslang/blob/main/examples/ntpd.paslang):

```pascal
{ An NTP time server and its client (P119): SNTP, RFC 4330, over UDP.
  A request is a 48-byte packet in client mode; the answer carries the
  server's clock as it received the request and as it answers, so the
  client works out its offset from the server and the round trip.

    ntpd [port]              serve (123 needs root; 1123 by default) until killed
    ntpd -query host [port]  ask a server once: the offset and the delay
    ntpd -selftest [n]       n client routines (2000 by default) ask this
                             process's own server and check the answer

  make check runs the self-test on both machines. }
program ntpd;

uses pasnet, paslib, pastime;

const
  Era = 2208988800;         { seconds from 1900 to 1970: NTP time is since 1900 }

var
  answered, missed, bad: Integer;
  done: WaitGroup;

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

{ An NTP timestamp, 64 bits: seconds since 1900 above, the fraction of
  a second in 1/2^32 below; and back to nanoseconds since 1970. }
function NtpOf(Ns: Int64): Int64;
var
  secs, fr: Int64;
begin
  secs := Ns div 1000000000 + Era;
  fr := ((Ns mod 1000000000) shl 32) div 1000000000;
  Result := (secs shl 32) or fr;
end;

function NsOf(T: Int64): Int64;
var
  secs, fr: Int64;
begin
  secs := (T shr 32) - Era;
  fr := T and $FFFFFFFF;
  Result := secs * 1000000000 + (fr * 1000000000) shr 32;
end;

{ The eight bytes of a timestamp at position P of a packet, big-endian. }
procedure PutStamp(var Pk: string; P: Integer; T: Int64);
var
  i: Integer;
begin
  for i := 0 to 7 do
    Pk[P + i] := Chr((T shr (56 - 8 * i)) and 255);
end;

function GetStamp(const Pk: string; P: Integer): Int64;
var
  i: Integer;
begin
  Result := 0;
  for i := 0 to 7 do
    Result := (Result shl 8) or Ord(Pk[P + i]);
end;

{ The answer to a request: the version the client spoke, mode 4 (a
  server), stratum 1 (this clock), the request's transmit time given
  back as its originate time, and our clock at receipt and at answer. }
function Answer(const Req: string; Received: Int64): string;
var
  pk: string;
  i: Integer;
begin
  SetLength(pk, 48);
  for i := 1 to 48 do
    pk[i] := #0;
  pk[1] := Chr((Ord(Req[1]) and $38) or 4);     { LI 0, the version, mode 4 }
  pk[2] := #1;                                  { stratum 1 }
  pk[3] := Req[3];                              { the poll interval, as asked }
  pk[4] := Chr(256 - 20);                       { precision 2^-20 s }
  pk[13] := 'L';                                { the reference: LOCL }
  pk[14] := 'O';
  pk[15] := 'C';
  pk[16] := 'L';
  PutStamp(pk, 17, NtpOf(Received));            { the reference time }
  for i := 0 to 7 do
    pk[25 + i] := Req[41 + i];                  { originate: the client's transmit }
  PutStamp(pk, 33, NtpOf(Received));            { receive }
  PutStamp(pk, 41, NtpOf(NowNanos));            { transmit }
  Result := pk;
end;

procedure Serve(Fd: Integer);
var
  req, host: string;
  port: Integer;
begin
  while True do
  begin
    req := UdpRecvFrom(Fd, 512, host, port);
    if (Length(req) >= 48) and ((Ord(req[1]) and 7) = 3) then
      UdpSendTo(Fd, host, port, Answer(req, NowNanos));
  end;
end;

{ A request: version 4, mode 3, our clock as the transmit time. }
function Request(T1: Int64): string;
var
  i: Integer;
begin
  SetLength(Result, 48);
  for i := 1 to 48 do
    Result[i] := #0;
  Result[1] := Chr((4 shl 3) or 3);
  PutStamp(Result, 41, NtpOf(T1));
end;

{ One exchange: the offset of the server's clock from ours and the
  round trip, both in nanoseconds; False when no answer comes in Ms. }
function Query(const Host: string; Port, Ms: Integer; out Offset, Delay: Int64): Boolean;
var
  fd, p: Integer;
  t1, t2, t3, t4: Int64;
  rep, from: string;
begin
  Result := False;
  fd := UdpBindAt('', 0);
  if fd < 0 then
    Exit;
  t1 := NowNanos;
  if UdpSendTo(fd, Host, Port, Request(t1)) < 0 then
  begin
    UdpClose(fd);
    Exit;
  end;
  rep := UdpRecvFromMs(fd, 512, Ms, from, p);
  t4 := NowNanos;
  UdpClose(fd);
  if (Length(rep) < 48) or ((Ord(rep[1]) and 7) <> 4) then
    Exit;
  if GetStamp(rep, 25) <> NtpOf(t1) then
    Exit;                    { not the answer to this request }
  t2 := NsOf(GetStamp(rep, 33));
  t3 := NsOf(GetStamp(rep, 41));
  Offset := ((t2 - t1) + (t3 - t4)) div 2;
  Delay := (t4 - t1) - (t3 - t2);
  Result := True;
end;

procedure Client(Port, Id: Integer);
var
  off, del: Int64;
begin
  if not Query('127.0.0.1', Port, 5000, off, del) then
    AtomicAdd(@missed, 1)
  else if (off > 1000000000) or (off < -1000000000) or (del < 0) or (del > 5000000000) then
    AtomicAdd(@bad, 1)
  else
    AtomicAdd(@answered, 1);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  fd, i, lim: Integer;
begin
  lim := RaiseFdLimit;
  if lim < N + 64 then
    N := lim - 64;
  fd := UdpBindAt('127.0.0.1', 0);
  if fd < 0 then
  begin
    WriteLn('ntpd: cannot bind');
    Halt(1);
  end;
  SockBuffers(fd, 4 * 1024 * 1024, 4 * 1024 * 1024);
  pas Serve(fd);
  done.Add(N);
  for i := 1 to N do
    pas Client(UdpPort(fd), i);
  done.Wait;
  WriteLn(N, ' queries, ', answered, ' answered, ', missed, ' missed, ', bad, ' bad');
  if (answered <> N) or (bad <> 0) then
    Halt(1);
  Halt(0);                { the server routine parks for ever: end without waiting for it }
end;

var
  port, fd: Integer;
  off, del: Int64;
begin
  if (ParamCount >= 1) and (ParamStr(1) = '-selftest') then
  begin
    if ParamCount >= 2 then
      SelfTest(StrToIntDef(ParamStr(2), 2000))
    else
      SelfTest(2000);
    Exit;
  end;
  if (ParamCount >= 2) and (ParamStr(1) = '-query') then
  begin
    port := 123;
    if ParamCount >= 3 then
      port := StrToIntDef(ParamStr(3), 123);
    if Query(ParamStr(2), port, 3000, off, del) then
      WriteLn('offset ', off div 1000000, ' ms, delay ', del div 1000000, ' ms, server time ',
        StampStr((NowNanos + off) div 1000000000))
    else
    begin
      WriteLn('ntpd: no answer from ', ParamStr(2));
      Halt(1);
    end;
    Exit;
  end;
  port := 1123;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 1123);
  fd := UdpBindAt('', port);
  if fd < 0 then
  begin
    WriteLn('ntpd: cannot bind port ', port);
    Halt(1);
  end;
  WriteLn('ntpd: serving time on port ', UdpPort(fd));
  Serve(fd);
end.
```

A WebSocket server, RFC 6455: the HTTP handshake with the accept
key from `Sha1` and a base64 written in the program, then frames read
by their header (the length in one of three forms, the mask the client
must send), unmasked; text back to the sender on `/echo`, to every
other connection on `/chat` through a channel per connection and one
writer routine, `ping` answered by `pong`, `close` by `close`. A
browser reaches it with `new WebSocket('ws://host:8081/echo')`; `wsd
-send host port path text` is a client for one frame.

[`examples/wsd.paslang`](https://github.com/garacil/paslang/blob/main/examples/wsd.paslang):

```pascal
{ A WebSocket server (P119): RFC 6455 over the HTTP handshake, the
  accept key from Sha1 and base64, frames masked by the client and
  unmasked by the server, ping answered by pong, close by close. A
  connection to /echo gets every text frame back; one to /chat gets
  what every other connection there sends, through a channel per
  connection and one writer routine, as termd does.

    wsd [port]               serve (8081 by default) until killed
    wsd -send host port path text
                             a client: the handshake, one text frame,
                             the frame that comes back, printed
    wsd -selftest [n]        n client routines (2000 by default) on
                             /echo, three frames each, every echo
                             checked, in this same process

  A browser reaches it with new WebSocket('ws://host:8081/echo').
  make check runs the self-test on both machines. }
program wsd;

uses pasnet, paslib;

const
  Guid = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11';
  Frames = 3;

type
  PConn = ^TConn;
  TConn = record
    Fd: Integer;
    Out: chan of string;      { frames to write; '' tells the writer to close }
  end;

var
  echoed, opened, bad: Integer;
  chatters: map[Integer] of PConn;
  guard: Mutex;
  done: WaitGroup;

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

{ The word from position I of S up to the next space, I moved past it. }
function Token(const S: string; var I: Integer): string;
var
  j: Integer;
begin
  j := I;
  while (j <= Length(S)) and (S[j] <> ' ') do
    j := j + 1;
  Result := Copy(S, I, j - I);
  I := j;
  while (I <= Length(S)) and (S[I] = ' ') do
    I := I + 1;
end;

function Trimmed(const S: string): string;
begin
  Result := S;
  while (Result <> '') and ((Result[Length(Result)] = #13) or (Result[Length(Result)] = ' ')) do
    SetLength(Result, Length(Result) - 1);
end;

function ToLowerStr(const S: string): string;
var
  i: Integer;
begin
  Result := S;
  for i := 1 to Length(Result) do
    if (Result[i] >= 'A') and (Result[i] <= 'Z') then
      Result[i] := Chr(Ord(Result[i]) + 32);
end;

{ Base64 of any string, RFC 4648, with the = padding. }
function Base64(const S: string): string;
const
  Alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/';
var
  i, n, v: Integer;
begin
  Result := '';
  i := 1;
  while i <= Length(S) do
  begin
    n := Length(S) - i + 1;
    if n > 3 then
      n := 3;
    v := Ord(S[i]) shl 16;
    if n >= 2 then
      v := v or (Ord(S[i + 1]) shl 8);
    if n = 3 then
      v := v or Ord(S[i + 2]);
    Result := Result + Alphabet[((v shr 18) and 63) + 1] + Alphabet[((v shr 12) and 63) + 1];
    if n >= 2 then
      Result := Result + Alphabet[((v shr 6) and 63) + 1]
    else
      Result := Result + '=';
    if n = 3 then
      Result := Result + Alphabet[(v and 63) + 1]
    else
      Result := Result + '=';
    i := i + 3;
  end;
end;

{ The accept key of a handshake: base64 of the SHA-1 of the client's
  key and the GUID of the protocol. }
function AcceptKey(const Key: string): string;
begin
  Result := Base64(Sha1(Key + Guid));
end;

{ A frame to write: FIN set, the opcode, the length in its form, the
  payload; masked with the four bytes when the sender is a client. }
function Frame(Opcode: Integer; const Payload: string; Masked: Boolean; Mask: Integer): string;
var
  n, i: Integer;
  m: array[0..3] of Char;
  data: string;
begin
  n := Length(Payload);
  Result := Chr($80 or Opcode);
  if Masked then
    i := $80
  else
    i := 0;
  if n < 126 then
    Result := Result + Chr(i or n)
  else if n < 65536 then
    Result := Result + Chr(i or 126) + Chr(n shr 8) + Chr(n and 255)
  else
    Result := Result + Chr(i or 127) + #0#0#0#0 + Chr((n shr 24) and 255) + Chr((n shr 16) and 255) +
      Chr((n shr 8) and 255) + Chr(n and 255);
  if not Masked then
  begin
    Result := Result + Payload;
    Exit;
  end;
  m[0] := Chr((Mask shr 24) and 255);
  m[1] := Chr((Mask shr 16) and 255);
  m[2] := Chr((Mask shr 8) and 255);
  m[3] := Chr(Mask and 255);
  data := Payload;
  for i := 1 to n do
    data[i] := Chr(Ord(data[i]) xor Ord(m[(i - 1) and 3]));
  Result := Result + m[0] + m[1] + m[2] + m[3] + data;
end;

{ The next frame from a connection: its opcode and payload, unmasked;
  False at the end of the stream or on a malformed frame. }
function ReadFrame(Fd: Integer; var Buf: string; out Opcode: Integer; out Payload: string): Boolean;
var
  head, ext, mask: string;
  n, i: Integer;
  masked: Boolean;
begin
  Result := False;
  Opcode := 0;
  Payload := '';
  if not TcpReadN(Fd, 2, Buf, head) then
    Exit;
  Opcode := Ord(head[1]) and 15;
  masked := (Ord(head[2]) and $80) <> 0;
  n := Ord(head[2]) and 127;
  if n = 126 then
  begin
    if not TcpReadN(Fd, 2, Buf, ext) then
      Exit;
    n := (Ord(ext[1]) shl 8) or Ord(ext[2]);
  end
  else if n = 127 then
  begin
    if not TcpReadN(Fd, 8, Buf, ext) then
      Exit;
    n := 0;
    for i := 1 to 8 do
      n := (n shl 8) or Ord(ext[i]);
    if n > 16 * 1024 * 1024 then
      Exit;
  end;
  if masked then
    if not TcpReadN(Fd, 4, Buf, mask) then
      Exit;
  if n > 0 then
    if not TcpReadN(Fd, n, Buf, Payload) then
      Exit;
  if masked then
    for i := 1 to n do
      Payload[i] := Chr(Ord(Payload[i]) xor Ord(mask[((i - 1) and 3) + 1]));
  Result := True;
end;

{ ---- the server ---- }

{ The writer of a connection: frames from its channel to the socket. }
procedure Writer(C: PConn);
var
  f: string;
begin
  while True do
  begin
    f := Recv(C^.Out);
    if f = '' then
      Break;
    if TcpWrite(C^.Fd, f) < 0 then
      Break;
  end;
  TcpClose(C^.Fd);
end;

procedure Broadcast(From: PConn; const Text: string);
var
  id: Integer;
  c: PConn;
  f: string;
begin
  f := Frame(1, Text, False, 0);
  guard.Lock;
  for id, c in chatters do
    if c <> From then
      Send(c^.Out, f);
  guard.Unlock;
end;

{ The handshake, then the frames: text back on /echo, to the others on
  /chat, pong for ping, close for close. }
procedure Serve(Fd: Integer);
var
  buf, line, method, path, key, name, payload: string;
  i, op: Integer;
  c: PConn;
  chat: Boolean;
begin
  AtomicAdd(@opened, 1);
  buf := '';
  key := '';
  if not TcpReadLine(Fd, buf, line) then
  begin
    TcpClose(Fd);
    Exit;
  end;
  i := 1;
  method := Token(Trimmed(line), i);
  path := Token(Trimmed(line), i);
  while TcpReadLine(Fd, buf, line) and (Trimmed(line) <> '') do
  begin
    i := 1;
    name := ToLowerStr(Token(Trimmed(line), i));
    if name = 'sec-websocket-key:' then
      key := Token(Trimmed(line), i);
  end;
  if (method <> 'GET') or (key = '') then
  begin
    TcpWrite(Fd, 'HTTP/1.1 400 Bad Request' + #13#10 + 'Content-Length: 0' + #13#10 + #13#10);
    TcpClose(Fd);
    AtomicAdd(@bad, 1);
    Exit;
  end;
  TcpWrite(Fd, 'HTTP/1.1 101 Switching Protocols' + #13#10 + 'Upgrade: websocket' + #13#10 +
    'Connection: Upgrade' + #13#10 + 'Sec-WebSocket-Accept: ' + AcceptKey(key) + #13#10 + #13#10);
  chat := path = '/chat';
  New(c);
  c^.Fd := Fd;
  c^.Out := MakeChan(64);
  if chat then
  begin
    guard.Lock;
    chatters[Fd] := c;
    guard.Unlock;
  end;
  pas Writer(c);
  while ReadFrame(Fd, buf, op, payload) do
  begin
    if op = 8 then
    begin
      Send(c^.Out, Frame(8, payload, False, 0));
      Break;
    end
    else if op = 9 then
      Send(c^.Out, Frame(10, payload, False, 0))
    else if (op = 1) or (op = 2) then
    begin
      if chat then
        Broadcast(c, payload)
      else
      begin
        AtomicAdd(@echoed, 1);        { counted before the echo leaves: its client can end first }
        Send(c^.Out, Frame(op, payload, False, 0));
      end;
    end;
  end;
  if chat then
  begin
    guard.Lock;
    chatters[Fd] := nil;
    Delete(chatters, Fd);
    guard.Unlock;
  end;
  Send(c^.Out, '');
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

{ ---- the client ---- }

{ The handshake from the client's side: the key from Seed, the accept
  checked. The connection, or -1. }
function Open(const Host: string; Port: Integer; const Path: string; Seed: Integer;
  var Buf: string): Integer;
var
  key, line, name, accept: string;
  i: Integer;
  raw: string;
begin
  Result := -1;
  SetLength(raw, 16);
  for i := 1 to 16 do
    raw[i] := Chr((Seed * 7919 + i * 104729) and 255);
  key := Base64(raw);
  Result := TcpConnectTo(Host, Port);
  if Result < 0 then
    Exit;
  TcpWrite(Result, 'GET ' + Path + ' HTTP/1.1' + #13#10 + 'Host: ' + Host + #13#10 +
    'Upgrade: websocket' + #13#10 + 'Connection: Upgrade' + #13#10 +
    'Sec-WebSocket-Key: ' + key + #13#10 + 'Sec-WebSocket-Version: 13' + #13#10 + #13#10);
  Buf := '';
  accept := '';
  if not TcpReadLine(Result, Buf, line) or (Copy(line, 1, 12) <> 'HTTP/1.1 101') then
  begin
    TcpClose(Result);
    Result := -1;
    Exit;
  end;
  while TcpReadLine(Result, Buf, line) and (Trimmed(line) <> '') do
  begin
    i := 1;
    name := ToLowerStr(Token(Trimmed(line), i));
    if name = 'sec-websocket-accept:' then
      accept := Token(Trimmed(line), i);
  end;
  if accept <> AcceptKey(key) then
  begin
    TcpClose(Result);
    Result := -1;
  end;
end;

procedure SendText(const Host: string; Port: Integer; const Path, Text: string);
var
  c, op: Integer;
  buf, payload: string;
begin
  c := Open(Host, Port, Path, 1, buf);
  if c < 0 then
  begin
    WriteLn('wsd: no WebSocket at ', Host, ':', Port, Path);
    Halt(1);
  end;
  TcpWrite(c, Frame(1, Text, True, $12345678));
  if ReadFrame(c, buf, op, payload) then
    WriteLn(payload)
  else
    WriteLn('wsd: no frame came back');
  TcpWrite(c, Frame(8, '', True, $12345678));
  TcpClose(c);
end;

{ A client of the self-test: Frames texts, each echo checked. }
procedure Client(Port, Id: Integer);
var
  c, k, op: Integer;
  buf, text, payload: string;
  ok: Boolean;
begin
  ok := False;
  buf := '';
  c := Open('127.0.0.1', Port, '/echo', Id, buf);
  if c >= 0 then
  begin
    ok := True;
    for k := 1 to Frames do
    begin
      text := 'hello ' + IntToStr(Id) + ' ' + IntToStr(k);
      if TcpWrite(c, Frame(1, text, True, Id * 2654435761 + k)) < 0 then
        ok := False
      else
        ok := ReadFrame(c, buf, op, payload) and (op = 1) and (payload = text);
      if not ok then
        Break;
    end;
    TcpWrite(c, Frame(8, '', True, 1));
    TcpClose(c);
  end;
  if not ok then
    AtomicAdd(@bad, 1);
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
    WriteLn('wsd: cannot listen');
    Halt(1);
  end;
  pas Listen(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(TcpPort(l), i);
  done.Wait;
  WriteLn(N, ' clients, ', N * Frames, ' frames, ', echoed, ' echoed, ', bad, ' bad');
  if (echoed <> N * Frames) or (bad <> 0) then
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
  if (ParamCount >= 5) and (ParamStr(1) = '-send') then
  begin
    SendText(ParamStr(2), StrToIntDef(ParamStr(3), 8081), ParamStr(4), ParamStr(5));
    Exit;
  end;
  port := 8081;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 8081);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('wsd: cannot listen on port ', port);
    Halt(1);
  end;
  WriteLn('wsd: WebSocket on port ', TcpPort(l), ' (/echo, /chat)');
  Listen(l);
end.
```

A chat: rooms over a line protocol, a reader routine per client and
a writer routine on a `select` of the client's channel and a stop
channel, so the reader's end ends the writer without a sentinel line.
A line said goes to every other member of the room through their
channels, and a slow reader holds nobody up beyond the size of its
channel. `chat -connect host port` is the client.

[`examples/chat.paslang`](https://github.com/garacil/paslang/blob/main/examples/chat.paslang):

```pascal
{ A chat server (P119): rooms over TCP, a line protocol. A routine
  reads each client's lines; a second routine writes to it what its
  channel brings, and a select on that channel and a stop channel ends
  the writer when the reader is gone. A line said in a room goes to
  every other member through their channels, so no two routines write
  to one socket at once and a slow reader holds nobody else up beyond
  the size of its channel.

    chat [port]              serve (2324 by default) until killed
    chat -connect host port  a client: your lines go up, the room's
                             come down, until quit or the end of input
    chat -selftest [n]       n clients (2000 by default) in rooms of
                             ten, each says one line and reads the
                             other nine, in this same process

  The commands: name <yours>, join <room>, who, quit; any other line
  is said to the room. }
program chat;

uses pasnet, paslib;

const
  RoomSize = 10;

type
  PClient = ^TClient;
  TClient = record
    Fd: Integer;
    Name, Room: string;
    Out: chan of string;
    Stop: chan of Integer;
  end;
  PRoom = ^TRoom;
  TRoom = record
    Members: map[Integer] of PClient;
  end;

var
  rooms: map[string] of PRoom;
  guard: Mutex;
  nextId, said, delivered, bad: Integer;
  joined, done: WaitGroup;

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

{ The first word of S and the rest after the space. }
procedure HeadRest(const S: string; out Head, Rest: string);
var
  i: Integer;
begin
  i := 1;
  while (i <= Length(S)) and (S[i] <> ' ') do
    i := i + 1;
  Head := Copy(S, 1, i - 1);
  while (i <= Length(S)) and (S[i] = ' ') do
    i := i + 1;
  Rest := Copy(S, i, Length(S) - i + 1);
end;

{ ---- the server ---- }

{ The writer: lines from the channel to the socket, until the stop. }
procedure Writer(C: PClient);
var
  line: string;
  x: Integer;
  more: Boolean;
begin
  more := True;
  while more do
    select
      Recv(C^.Out, line):
        if TcpWrite(C^.Fd, line + #10) < 0 then
          more := False;
      Recv(C^.Stop, x):
        more := False;
    end;
  TcpClose(C^.Fd);
end;

{ Under the guard: the client out of its room, the room gone when empty. }
procedure Leave(C: PClient);
var
  r: PRoom;
begin
  if C^.Room = '' then
    Exit;
  r := rooms[C^.Room];
  if r <> nil then
  begin
    Delete(r^.Members, C^.Fd);
    if Length(r^.Members) = 0 then
      Delete(rooms, C^.Room);
  end;
  C^.Room := '';
end;

procedure Enter(C: PClient; const Name: string);
var
  r: PRoom;
begin
  guard.Lock;
  Leave(C);
  r := rooms[Name];
  if r = nil then
  begin
    New(r);
    New(r^.Members);
    rooms[Name] := r;
  end;
  r^.Members[C^.Fd] := C;
  C^.Room := Name;
  guard.Unlock;
end;

{ The line to every other member of the client's room. }
procedure Say(C: PClient; const Text: string);
var
  r: PRoom;
  id: Integer;
  m: PClient;
begin
  guard.Lock;
  r := nil;
  if C^.Room <> '' then
    r := rooms[C^.Room];
  if r <> nil then
    for id, m in r^.Members do
      if m <> C then
        Send(m^.Out, '[' + C^.Name + '] ' + Text);
  guard.Unlock;
end;

function Who(C: PClient): string;
var
  r: PRoom;
  id: Integer;
  m: PClient;
begin
  Result := '';
  guard.Lock;
  r := nil;
  if C^.Room <> '' then
    r := rooms[C^.Room];
  if r <> nil then
    for id, m in r^.Members do
      if Result = '' then
        Result := m^.Name
      else
        Result := Result + ' ' + m^.Name;
  guard.Unlock;
  if Result = '' then
    Result := 'nobody: join a room first';
end;

{ The reader of a client: its lines, the commands, the rest said. }
procedure Serve(Fd: Integer);
var
  c: PClient;
  buf, line, cmd, arg: string;
begin
  New(c);
  c^.Fd := Fd;
  c^.Name := 'guest' + IntToStr(AtomicAdd(@nextId, 1));
  c^.Room := '';
  c^.Out := MakeChan(256);
  c^.Stop := MakeChan(1);
  pas Writer(c);
  Send(c^.Out, 'welcome ' + c^.Name + ': name <yours>, join <room>, who, quit; anything else is said');
  buf := '';
  while TcpReadLine(Fd, buf, line) do
  begin
    HeadRest(line, cmd, arg);
    if cmd = 'quit' then
      Break
    else if (cmd = 'name') and (arg <> '') then
    begin
      c^.Name := arg;
      Send(c^.Out, 'you are ' + arg);
    end
    else if (cmd = 'join') and (arg <> '') then
    begin
      Enter(c, arg);
      Send(c^.Out, 'in ' + arg + ' with ' + Who(c));
    end
    else if cmd = 'who' then
      Send(c^.Out, Who(c))
    else if line <> '' then
    begin
      AtomicAdd(@said, 1);            { counted before the line leaves: the clients can end first }
      Say(c, line);
    end;
  end;
  guard.Lock;
  Leave(c);
  guard.Unlock;
  Send(c^.Stop, 1);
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

{ ---- the client ---- }

procedure Down(C: Integer);
var
  buf, line: string;
begin
  buf := '';
  while TcpReadLine(C, buf, line) do
    WriteLn(line);
  Halt(0);
end;

procedure Connect(const Host: string; Port: Integer);
var
  c: Integer;
  line: string;
begin
  c := TcpConnectTo(Host, Port);
  if c < 0 then
  begin
    WriteLn('chat: cannot connect to ', Host, ' port ', Port);
    Halt(1);
  end;
  pas Down(c);
  while True do
  begin
    ReadLn(line);
    if line = '' then             { an empty line, or the end of the input }
      line := 'quit';
    if TcpWrite(c, line + #10) < 0 then
      Break;
    if line = 'quit' then
      Break;
  end;
  Sleep(100);
  TcpClose(c);
end;

{ ---- the self-test ---- }

{ A connection that has said its greeting, or -1: the greeting is read
  with a deadline and a new connection tried when it does not come. A
  burst of connections past the kernel's SYN backlog is answered with
  SYN cookies, and one whose last ACK meets a full accept queue is
  dropped with nothing kept to retry it: the client holds a connection
  the server never had, and where the server speaks first both would
  wait for ever (termd has the same). }
function Greeted(Port: Integer; var Buf: string): Integer;
var
  k, c: Integer;
  line: string;
begin
  Result := -1;
  for k := 1 to 5 do
  begin
    c := TcpConnectTo('127.0.0.1', Port);
    if c >= 0 then
    begin
      Buf := TcpReadDeadline(c, 512, 3000);
      if (Buf <> '') and TcpReadLine(c, Buf, line) and (Copy(line, 1, 8) = 'welcome ') then
      begin
        Result := c;
        Exit;
      end;
      TcpClose(c);
    end;
  end;
end;

{ A client: named, in its room, then (everyone in) one line said and
  the others' lines read. The room of client i is i div RoomSize. }
procedure TestClient(Port, Id, Expect: Integer);
var
  c, got: Integer;
  buf, line: string;
  ok: Boolean;
begin
  ok := False;
  got := 0;
  buf := '';
  c := Greeted(Port, buf);
  if c >= 0 then
  begin
    ok := True;
    if ok then
    begin
      TcpWrite(c, 'name c' + IntToStr(Id) + #10);
      ok := TcpReadLine(c, buf, line) and (line = 'you are c' + IntToStr(Id));
    end;
    if ok then
    begin
      TcpWrite(c, 'join room' + IntToStr(Id div RoomSize) + #10);
      ok := TcpReadLine(c, buf, line) and (Copy(line, 1, 3) = 'in ');
    end;
    joined.Done;
    joined.Wait;                      { everyone is in before anyone speaks }
    if ok then
    begin
      TcpWrite(c, 'hi from c' + IntToStr(Id) + #10);
      while (got < Expect) and TcpReadLine(c, buf, line) do
        if (Copy(line, 1, 2) = '[c') and (Copy(line, Length(line) - 7, 8) = 'hi from ') or
          (Length(line) > 10) and (Copy(line, 1, 2) = '[c') then
          got := got + 1
        else
        begin
          ok := False;
          Break;
        end;
      ok := ok and (got = Expect);
    end;
    TcpWrite(c, 'quit' + #10);
    TcpClose(c);
  end
  else
    joined.Done;
  AtomicAdd(@delivered, got);
  if not ok then
    AtomicAdd(@bad, 1);
  done.Done;
end;

procedure SelfTest(N: Integer);
var
  l, i, lim, size, expect: Integer;
begin
  lim := RaiseFdLimit;
  if lim < 2 * N + 64 then
    N := (lim - 64) div 2;
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('chat: cannot listen');
    Halt(1);
  end;
  New(rooms);
  pas Listen(l);
  done.Add(N);
  joined.Add(N);
  expect := 0;
  for i := 0 to N - 1 do
  begin
    size := N - (i div RoomSize) * RoomSize;
    if size > RoomSize then
      size := RoomSize;
    expect := expect + size - 1;
    pas TestClient(TcpPort(l), i, size - 1);
  end;
  done.Wait;
  WriteLn(N, ' clients, ', said, ' said, ', delivered, ' delivered of ', expect, ', ', bad, ' bad');
  if (said <> N) or (delivered <> expect) or (bad <> 0) then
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
  if (ParamCount >= 3) and (ParamStr(1) = '-connect') then
  begin
    Connect(ParamStr(2), StrToIntDef(ParamStr(3), 2324));
    Exit;
  end;
  port := 2324;
  if ParamCount >= 1 then
    port := StrToIntDef(ParamStr(1), 2324);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('chat: cannot listen on port ', port);
    Halt(1);
  end;
  WriteLn('chat: rooms on port ', TcpPort(l));
  New(rooms);
  Listen(l);
end.
```

A reverse proxy at the level of TCP: every connection accepted is
joined to a new connection to the backend, and two routines copy the
bytes, one each way, until each side ends; a direction that ends
shuts the write side of the other socket (`TcpShutdown`) so the peer
sees the end, and the last of the two routines closes both. Anything
over TCP goes through as it is. The self-test puts a small HTTP
backend behind it.

[`examples/proxy.paslang`](https://github.com/garacil/paslang/blob/main/examples/proxy.paslang):

```pascal
{ A reverse proxy (P119): every connection accepted is joined to a new
  connection to the backend, and two routines copy the bytes, one each
  way, until each side ends; the proxy sees no protocol, so HTTP,
  WebSocket or anything over TCP goes through as it is. Ten thousand
  connections are twenty thousand parked routines.

    proxy [port] host backendport   listen (8082 by default) and forward
                                    to host:backendport until killed
    proxy -selftest [n]             a small HTTP backend, the proxy in
                                    front, n clients (2000 by default)
                                    through it with three requests each
                                    on a kept-alive connection, every
                                    answer checked, in this same process

  make check runs the self-test on both machines. }
program proxy;

uses pasnet, paslib;

const
  Requests = 3;

var
  forwarded, served, bad: Integer;
  done: WaitGroup;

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

function Token(const S: string; var I: Integer): string;
var
  j: Integer;
begin
  j := I;
  while (j <= Length(S)) and (S[j] <> ' ') do
    j := j + 1;
  Result := Copy(S, I, j - I);
  I := j;
  while (I <= Length(S)) and (S[I] = ' ') do
    I := I + 1;
end;

{ ---- the proxy ---- }

{ One direction: what comes from A goes to B until A ends, then B is
  told there is no more (its write side shut); the last of the two
  routines to end closes both. }
procedure Copy1(A, B: Integer; Left: PInteger);
var
  data: string;
begin
  while True do
  begin
    data := TcpRead(A, 65536);
    if data = '' then
      Break;
    if TcpWrite(B, data) < 0 then
      Break;
  end;
  TcpShutdown(B, 1);
  if AtomicAdd(Left, -1) = 0 then
  begin
    TcpClose(A);
    TcpClose(B);
    FreeMem(Left);
  end;
end;

procedure Relay(C: Integer; const Host: string; Port: Integer);
var
  b: Integer;
  left: PInteger;
begin
  b := TcpConnectTo(Host, Port);
  if b < 0 then
  begin
    TcpClose(C);
    AtomicAdd(@bad, 1);
    Exit;
  end;
  AtomicAdd(@forwarded, 1);
  GetMem(left, 8);
  left^ := 2;
  pas Copy1(C, b, left);
  Copy1(b, C, left);
end;

procedure Listen(L: Integer; const Host: string; Port: Integer);
var
  c: Integer;
begin
  while True do
  begin
    c := TcpAccept(L);
    if c < 0 then
      Break;
    pas Relay(c, Host, Port);
  end;
end;

{ ---- the backend of the self-test: GET /hello, kept alive ---- }

procedure Backend(C: Integer);
var
  buf, line, method, path: string;
  i: Integer;
  body: string;
begin
  buf := '';
  while TcpReadLine(C, buf, line) do
  begin
    if line = '' then
      Continue;
    i := 1;
    method := Token(line, i);
    path := Token(line, i);
    while TcpReadLine(C, buf, line) and (line <> '') do
      ;
    if (method = 'GET') and (path = '/hello') then
      body := 'hello through the proxy' + #10
    else
      body := 'no' + #10;
    AtomicAdd(@served, 1);            { counted before the answer leaves: its client can end first }
    if TcpWrite(C, 'HTTP/1.1 200 OK' + #13#10 + 'Content-Length: ' + IntToStr(Length(body)) + #13#10 +
      'Connection: keep-alive' + #13#10 + #13#10 + body) < 0 then
    begin
      AtomicAdd(@served, -1);
      Break;
    end;
  end;
  TcpClose(C);
end;

procedure BackendListen(L: Integer);
var
  c: Integer;
begin
  while True do
  begin
    c := TcpAccept(L);
    if c < 0 then
      Break;
    pas Backend(c);
  end;
end;

{ A client through the proxy: Requests requests on one connection. }
procedure Client(Port, Id: Integer);
var
  c, k, i, n: Integer;
  buf, line, body: string;
  ok: Boolean;
begin
  c := TcpConnectTo('127.0.0.1', Port);
  if c < 0 then
  begin
    AtomicAdd(@bad, 1);
    done.Done;
    Exit;
  end;
  buf := '';
  for k := 1 to Requests do
  begin
    if TcpWrite(c, 'GET /hello HTTP/1.1' + #13#10 + 'Host: self' + #13#10 + #13#10) < 0 then
    begin
      AtomicAdd(@bad, 1);
      Break;
    end;
    ok := TcpReadLine(c, buf, line) and (line = 'HTTP/1.1 200 OK');
    n := -1;
    while ok and TcpReadLine(c, buf, line) and (line <> '') do
    begin
      i := 1;
      if Token(line, i) = 'Content-Length:' then
        n := StrToIntDef(Token(line, i), -1);
    end;
    if ok and (n >= 0) then
      ok := TcpReadN(c, n, buf, body) and (body = 'hello through the proxy' + #10)
    else
      ok := False;
    if not ok then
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
  b, l, i, lim: Integer;
begin
  lim := RaiseFdLimit;
  if lim < 4 * N + 64 then
    N := (lim - 64) div 4;
  b := TcpListen(0);
  l := TcpListen(0);
  if (b < 0) or (l < 0) then
  begin
    WriteLn('proxy: cannot listen');
    Halt(1);
  end;
  pas BackendListen(b);
  pas Listen(l, '127.0.0.1', TcpPort(b));
  done.Add(N);
  for i := 1 to N do
    pas Client(TcpPort(l), i);
  done.Wait;
  WriteLn(N, ' clients, ', forwarded, ' forwarded, ', N * Requests, ' requests, ', served, ' served, ',
    bad, ' bad');
  if (forwarded <> N) or (served <> N * Requests) or (bad <> 0) then
    Halt(1);
  Halt(0);                { the server routines park for ever: end without waiting for them }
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
  if ParamCount < 3 then
  begin
    WriteLn('proxy [port] host backendport, or proxy -selftest [n]');
    Halt(2);
  end;
  port := StrToIntDef(ParamStr(1), 8082);
  RaiseFdLimit;
  l := TcpListenAt('', port, 1024);
  if l < 0 then
  begin
    WriteLn('proxy: cannot listen on port ', port);
    Halt(1);
  end;
  WriteLn('proxy: port ', TcpPort(l), ' to ', ParamStr(2), ':', ParamStr(3));
  Listen(l, ParamStr(2), StrToIntDef(ParamStr(3), 80));
end.
```

`pasnet` is written over the compiler's own network words, which every
program has without `uses`:

| Word | What it does |
|---|---|
| `NetListen(port)` | a TCP socket bound to `port` on every IPv4 address and listening, non-blocking, with `SO_REUSEADDR` and `TCP_NODELAY`: its descriptor, or a negative number when that fails |
| `NetPort(fd)` | the socket's local port; 0 when it cannot be read |
| `NetAccept(fd)` | the descriptor of the next connection, parking until one comes; negative on an error |
| `NetConnect(ip4, port)` | a connection to the IPv4 address given as one `Integer` (`127.0.0.1` is `$7F000001`), parking until it is made as Go's `connect` waits (a spurious wake or an interrupted call waits on, 1.1.102): its descriptor, or -1 |
| `NetRead(fd, max, s)` | a procedure: parks until bytes come and puts up to `max` of them (1 to 65536) in the string variable `s`, which is empty at the end of the stream or on an error |
| `NetWrite(fd, s)` | writes all of `s`, parking while the socket is full: the count written, negative on an error |
| `NetClose(fd)` | a procedure: takes the descriptor off the poller and closes it |
| `WaitFd(fd)` | parks until `fd` can be read; 0 on wake, negative errno if registration fails |
| `WaitIo(fd, ev)` | parks until `fd` is ready for `ev`: 1 to read, 4 to write; 0 on wake, negative errno if registration fails |
| `WaitMs(fd, ev, ms)` | `WaitIo`, which also wakes after `ms` milliseconds; 0 or less does not wait and answers 0, the answer of a deadline that came, as Go answers a deadline already past. Failed registration returns negative errno and removes its deadline |

A descriptor a wait has put in the epoll set leaves it before it is
closed, by `NetClose` and by any close made with `Syscall` (`OsClose`,
`FileClose`, `TcpClose`), as Go's poller takes a descriptor out before
it closes it (1.1.241): left in, a socket closed while the thread in
`epoll_wait` looked at it stayed open until that thread came back from
the kernel, and its peer waited for an end of the stream that did not
come. A fork's child closes its copies without touching the set, which
is its parent's.

The three `Wait` words park the routine on the runtime's epoll, one wake
per wait, and the thread goes on with other routines. After a wake the
caller tries its read or its write again. That loop is written once,
in `pasroutines` (1.1.94), as Go's `internal/poll` writes it:
`PasIoRetry(answer, fd, ev, deadline)` takes the answer of a system
call and says whether to make the call again: at once on EINTR (-4),
and on EAGAIN (-11) after the routine has parked until `fd` is ready
for `ev` or until `deadline` passes, a `Nanotime` (`PasIoDeadline(ms)`
is the one `ms` milliseconds from now, 0 or less now; a deadline of 0
is none). A wait that fails leaves its negative errno in `answer`, a
deadline that passed -110 (ETIMEDOUT), and a descriptor epoll does not
take, a file on disk or a directory, its -11, as Go's poller answers
for a descriptor it never registered. `PasIoRead(fd, buf, n,
deadline)` and `PasIoWrite` are one transfer each through it, at most
1 GiB, giving the count or a negative errno; `NetRead`, `NetWrite`,
`ReadLn`, SysUtils' file reads and writes and every word of `pasnet`
use them:

```
nr := 63;                                { read on arm64 }
if Amd64 = 1 then
  nr := 0;                               { read on amd64 }
repeat
  n := Syscall(nr, fd, @buf, 512);       { -4 EINTR, -11 EAGAIN }
until not PasIoRetry(n, fd, 1, 0);       { parks until fd can be read }
n := PasIoRead(fd, @buf, 512, PasIoDeadline(100));   { the same, or -110 after 100 ms }
```

One routine may wait to read a descriptor while another waits to write
it (1.3.1, P667): they are two waits, and each is woken by its own
event, as Go's poller keeps a reader and a writer for a descriptor.
It is the shape of a connection with a routine that reads and others
that write, and of a proxy's two routines. Before, a descriptor had one
registration in the epoll set: the second wait took the place of the
first, and a reader stayed parked for ever once a writer's bytes did
not fit the socket, unless its read had a deadline.
[`testdata/twowait`](https://github.com/garacil/paslang/blob/main/testdata/twowait.paslang) holds both orders,
with deadlines and without, both ends reading and writing at once over
a pair of sockets and over TCP, and descriptors closed and their
numbers used again, on both machines. The waits for writing have an
epoll set of their own, which is a member of the first, so a wait
makes the same system call as before. Two routines that wait for the
same direction of one descriptor are still one wait, and the last to
park is the one woken: a descriptor read by several routines is given
to them in turn, with a mutex, as Go's `internal/poll` does for its
own.

`uses paslib` gives files and processes: `ReadFile`, `WriteFile`,
`FileExists`, `ListDir`, `GetEnv`, `Run(exe, args)`, `RunCapture`,
`IntToStr`, `StrToInt64` and string helpers. `uses paslinux` gives the
raw system calls under Pascal names such as `OsOpen`, `OsRead`,
`OsWrite`, `OsFork` and `OsWait`.

The words of `paslib`, with their shapes: `ReadFile(path, out data)`
and `WriteFile(path, data)` take or write the whole of a file and say
whether they could, `ReadPrefix(path, n, out data)` the first `n`
bytes, `FileExists(path)`, `FileSize(path)`, `EnsureDir(path)`,
`CopyFile(src, dst)`, `ReadLink(path, out target)` and
`ListDir(path)`, the names of the entries joined by a newline (`''` for
a directory that cannot be read). A whole file is read into its string
where it stays, at the size the system gives for it and one byte more,
so a regular file takes one read and a second that finds the end, as
Go's `os.ReadFile` does; a pipe or a file of `/proc`, which give no
size, start at 512 bytes and double. Every descriptor `paslib` opens,
and the pipe of `RunCapture`, closes on exec, as Go's do: a program
`Run` starts from another routine at the same moment does not inherit
it, and one meant for a child gets there by `dup2` to the number the
child expects. A piece at a time goes through a
descriptor, an `Int64` below zero when the open failed: `FileOpen`
opens to read, `FileCreate` makes or empties and opens to write,
`FileAppend` opens to add at the end, making the file when it is not
there, `FileEdit` opens to read and write keeping what is there;
`FileRead(fd, n)` gives up to `n` bytes from where the handle stands,
`''` at the end, `FileWrite(fd, data)` the count written,
`FileSeek(fd, off, whence)` moves it (0 from the start, 1 from where
it is, 2 from the end) and gives the new place, `FileTell` where it
is, `FileEnd` moves to the end, and `FileClose` closes. `Run(exe,
args)` runs a program with an `array of string` of arguments and waits
for it, giving the status it ended with; `RunCapture(exe, args, out
output)` also collects what it wrote to standard output and standard
error, read as a pipe is; `LookPath(exe)`
finds a name with no slash in `PATH`, as a shell does. `GetEnv(name)`
reads the environment, `LookupEnv(name, out value)` too and says
whether the name is set at all (`TZ=` is set and empty), `IntToStr`, `StrToInt64(s, out v)`,
`IntToHex2(b)`, `ToLower`, `HasSuffix`, `ChangeExt`, `BaseName`,
`DirName` and `JoinPath` shape strings and paths.

`uses passignal` gives signals as Go's `os/signal` does (1.1.256,
P439). `SignalNotify(c, [SIGTERM, SIGINT])` makes those signals, sent to
the program, no longer do their default action: each comes as its
number on the `chan of Integer` `c`, and on every other channel that
asked for it. An empty list asks for every signal a program may catch,
and a second call with the same channel adds to its signals. A signal
is sent on without waiting for a receiver, so `c` is made with room
(`MakeChan(1)` is enough for one kind of signal): a channel that is
full misses it, and many of one kind that come together may arrive as
one, as in Go. `SignalStop(c)` returns when no signal can reach `c` any
more. `SignalReset(sigs)` gives each signal the disposition it had
before the program first changed it (an empty list: every one), and
`SignalIgnore(sigs)` has the kernel drop them; neither sends them on any
channel after. `SignalIgnored(sig)` says whether `sig` is dropped,
`SignalRaise(sig)` sends it to the program itself, and `SignalName(sig)`
gives `'SIGTERM'` for 15 and `'SIGRTMIN+3'` for 35. The constants
`SIGHUP` to `SIGSYS`, `SIGRTMIN` and `SIGRTMAX` are Linux's, the same
on both machines. A program may catch every signal from 1 to 64 but the
faults its own instructions raise (`SIGILL`, `SIGTRAP`, `SIGBUS`,
`SIGFPE`, `SIGSEGV`, `SIGSYS`), the two no program catches (`SIGKILL`,
`SIGSTOP`) and the two the runtime keeps (`SIGPIPE`, `SIGURG`):
`SignalNotify`, `SignalReset` and `SignalIgnore` answer `False` for a
list that names one of them, and change nothing.

The kernel's handler only marks the signal and writes to an eventfd;
one routine of the unit, parked on that eventfd, sends it on. So a
routine that waits on the channel parks like any other wait, and while
the unit's routine waits for a signal no program is reported as
deadlocked, as in Go after `signal.Notify`: a signal may still come.
That routine is not one the program waits for when its main routine
ends. A program it starts (`ExecuteProcess`, `Run`) takes each caught
signal's default action and keeps each ignored one ignored, as the
runtime resets caught handlers before `exec`. [`testdata/signals`](https://github.com/garacil/paslang/blob/main/testdata/signals.paslang) checks
all of it on both machines.

```pascal
{ a service that stops cleanly when systemd sends SIGTERM }
stop := MakeChan(1);
SignalNotify(stop, [SIGTERM, SIGINT]);
pas Serve(listener);
sig := Recv(stop);
WriteLn('stopping on ', SignalName(sig));
```

`uses httpserver` is an HTTP/1.1 server (1.1.257, P434), as Go's
`net/http` serves: one routine per connection, parked while it waits
for the network ([§19](Runtime-Model)), behind a proxy such as Nginx on a Unix socket,
on TCP, or on the sockets systemd passes. A `THttpRouter` takes routes
by method and path: `router.Handle('GET', '/api/items/:id', @GetItem)`
and `router.Handle('POST', '/upload', @Upload, 26214400)`, whose last
argument is the route's limit on a request body (the server's `MaxBody`
when it is left out). A segment `:name` takes one segment of the path
and `*name`, last, the rest of it; a literal segment wins over
`:name`, which wins over `*name`. A path no route takes is answered
404, and one whose routes take other methods 405 with `Allow` listing
them, sorted, `HEAD` with `GET`; a route for `GET` answers `HEAD` too,
with the head alone. A handler is a `procedure(Req: THttpRequest;
Resp: THttpResponse)`. `router.Use(m)` puts a middleware around every
route's handler, the first used outermost: a `THttpMiddleware` is a
`function(Next: THttpHandler): THttpHandler` that gives a closure
([§5](Routines)), which may answer by itself (a check of a token) or call `Next`.
Routes and middleware are set before `Serve`.

`THttpServer.Create(router)` makes a server whose settings are fields,
set before it serves:
- `MaxHeaderBytes` (16384) and `MaxHeaders` (100) bound the request
  line and the header lines, and either past its bound is answered 431;
- `MaxBody` (1 MiB) bounds a body, answered 413;
- `HeaderTimeoutMs` (10 s) is the time from a request's first byte to
  the end of its head, and from a new connection to its first byte;
- `IdleTimeoutMs` (60 s) is the time a kept connection waits for its
  next request;
- `BodyTimeoutMs` (60 s) is the time from the end of the head to the
  end of the body;
- `WriteTimeoutMs` (60 s) is the time from the end of the head to the
  end of the answer;
- `ShutdownTimeoutMs` (10 s), below;
- `AccessLog` (on) writes one line a request, `ip method path status
  bytes Nms`: the address from `X-Real-IP` (`-` without it) and the
  path without its query. It never writes a body, a cookie or a
  credential. The line goes to `LogTo` when it is set, else to standard
  output.

`ListenUnix(path, mode, group)` listens on a Unix socket (a path, or an
abstract `@name`): the file there is removed first, then given `mode`
(`432` is 0660) and `group` (a name of `/etc/group` or a number). Go's
`UnixListener` removes it again when it stops. `ListenTcp(host, port)`
listens on TCP, port 0 asking the kernel for one (`Port`).
`ListenSystemd` takes the sockets systemd passes for socket activation
(`LISTEN_PID`, `LISTEN_FDS`, from descriptor 3). `Serve` serves until
`Shutdown`, which:
- stops accepting, waking its acceptors through the poller (1.2.377): a
  listening socket is only closed, never shut down, so one systemd passed
  goes on listening for the next start, and a Unix socket whose file
  someone removed stops like any other ([`testdata/httpstop`](https://github.com/garacil/paslang/blob/main/testdata/httpstop.paslang));
- ends the idle connections at once;
- lets the requests in flight finish, with `Connection: close`, within
  `ShutdownTimeoutMs`, and then cuts what is left.
`ServeUntilSignal` serves until SIGTERM or SIGINT (`uses passignal`),
then shuts down and gives the signal, so a service under systemd
stops cleanly. `Active` counts the connections open.

A request (RFC 9110, 9112):
- comes on HTTP/1.1, kept alive unless it says `Connection: close`, or
  on HTTP/1.0, kept alive when it says `Connection: keep-alive`;
- has its body by `Content-Length` or chunked, the trailers read and
  dropped, `Expect: 100-continue` answered as the body is first read;
- answered 400 when it is malformed: a malformed request line, no
  `Host` on HTTP/1.1, a space before a header's colon, a folded line, a
  control byte in a value, two `Content-Length`s that differ,
  `Transfer-Encoding` beside `Content-Length` or on HTTP/1.0, a bad
  escape or a `.` or `..` segment in the path;
- answered 501 for a transfer coding other than chunked, 505 for a
  version other than 1.0 and 1.1, and 417 for an expectation other than
  100-continue;
- after one of these, has its connection closed, as Go does.
A body the handler leaves unread is read and dropped up to 256 KiB, so
the connection is kept; past that it is closed.

`THttpRequest` holds:
- `Method`, `Target` (as sent), `RawPath` and `Path` (percent-decoded),
  `RawQuery` and `Proto`;
- `Header` (a `THttpHeaders`: `Get`, `Values`, `Has`, `Count`, `NameAt`,
  `ValueAt`, names compared without case);
- `ContentLength` (-1 when chunked), `RemoteAddr`, and `RealIP` (the
  `X-Real-IP` the proxy sets);
- `Param(name)`, the route's `:name` or `*name`;
- `Query(name)`, `QueryValues(name)` and `HasQuery(name)`, the query
  decoded as Go's `url.ParseQuery` decodes it (`+` a space, a pair with
  a `;` or a bad escape dropped);
- `Form(name)`, `FormValues(name)` and `HasForm(name)`, the fields of an
  `application/x-www-form-urlencoded` body, read whole within the
  route's limit and decoded as the query is (Go's `PostFormValue`);
- `Cookie(name)` and `HasCookie(name)`, the `Cookie` lines read as Go's
  `readCookies` reads them;
- `ReadBody(n)`, up to `n` bytes of the body, `''` at its end;
  `ReadAllBody`, the whole of it; `ReadJson(depth)`, the body as a
  `json` within the route's limit and a nesting of `depth` (64 by
  default), 400 with the parser's words when it is no JSON;
- `Multipart`, the parts of a `multipart/form-data` body (RFC 7578,
  2046) as a `THttpMultipart`. Its `Next` gives each `THttpPart` in turn
  (`nil` after the last) with its `Name`, its `FileName` (the last
  element of the path the client sent, and the RFC 8187 `filename*`
  when there is one), its `ContentType` and its `Header`. `ReadData(n)`
  gives the part's bytes a piece at a time, so an upload of tens of
  megabytes is never held whole, and `ReadAllData(limit)` gives them
  all.
A read past the route's limit raises `EHttpError` with 413, past
`BodyTimeoutMs` with 408, and on a body that breaks the protocol with
400.

`THttpResponse` holds:
- `Header` (with `Add`, `Put` and `Remove` too), `SetStatus(code)` and
  `Status`;
- `WriteData(s)`: a piece of the body. Up to 16 KiB is held, so a small
  answer goes whole with its `Content-Length` in one write; past that
  the head goes first, chunked unless the handler put a
  `Content-Length`;
- `Reply(code, contentType, body)`; `ReplyText` (text/plain;
  charset=utf-8); `ReplyJson(code, j)` (application/json;
  charset=utf-8); `ReplyError(code, message)`, as Go's `http.Error`;
  `Redirect(code, location)`;
- `SetCookie(c)`: a `THttpCookie` with `Name`, `Value`, `Path`,
  `Domain`, `MaxAge` (0 none, below 0 `Max-Age=0`), `Secure`,
  `HttpOnly` and `SameSite`, written as Go's `Cookie.String` writes it;
- `ServeFile(path, contentType, downloadName)`: a regular file by
  sendfile(2) with its `Content-Length` and, with a name,
  `Content-Disposition: attachment; filename="..."; filename*=UTF-8''...`
  (RFC 6266, RFC 8187). It answers 404 and gives `False` when the file
  is not there.
The server sends `Date` itself and never guesses a `Content-Type`: the
handler names it.

An exception the handler raises answers that request alone, and every
other routine and connection goes on: an `EHttpError` answers its
`Status` with its message as text; any other exception answers 500 and
writes a line on the error output. A checked failure of the runtime in
the handler (an index out of range, a division by zero: [§19](Runtime-Model)) is such an
exception since 1.2.378, so it answers 500 too and the server goes on,
as Go's `net/http` recovers a handler's panic ([`testdata/httpfault`](https://github.com/garacil/paslang/blob/main/testdata/httpfault.paslang)); a
nil pointer still ends the program. When
the head has already gone, the connection is closed instead.
`ConstantTimeEqual(a, b)` compares two strings in a time that depends
on their length alone, as Go's `crypto/subtle`, for tokens and MACs.
`HttpStatusText`, `HttpDate`, `HttpEscape` and `HttpUnescape` are the
helpers it uses.

There is no HTTP/2, no TLS, no compression and no `Range`: the proxy in
front gives them. [`testdata/httpsrv`](https://github.com/garacil/paslang/blob/main/testdata/httpsrv.paslang) checks every limit, deadline,
error and feature above on both machines, the sockets systemd passes
included ([`scripts/check_httpsystemd.py`](https://github.com/garacil/paslang/blob/main/scripts/check_httpsystemd.py)).
[`examples/apisrv`](https://github.com/garacil/paslang/blob/main/examples/apisrv.paslang) is a JSON API with a self-test, and
[`scripts/bench/servers.py`](https://github.com/garacil/paslang/blob/main/scripts/bench/servers.py) measures it against its Go twin
([`scripts/bench/servers/apisrv.go`](https://github.com/garacil/paslang/blob/main/scripts/bench/servers/apisrv.go)).

```
procedure GetItem(Req: THttpRequest; Resp: THttpResponse);
begin
  Resp.ReplyJson(200, JsonObject(['id', StrToInt(Req.Param('id'))]));
end;

router := THttpRouter.Create;
router.Handle('GET', '/api/items/:id', @GetItem);
srv := THttpServer.Create(router);
srv.ListenUnix('/run/app/app.sock', 432, 'www-data');
srv.ServeUntilSignal;
```

`uses argon2` hashes passwords with Argon2 (RFC 9106; 1.1.258, P438), on
BLAKE2b (RFC 7693), as Go's `golang.org/x/crypto/argon2` computes it,
each lane of each pass a routine of its own. `Argon2idHash(password)`
gives the string a users table keeps,
`$argon2id$v=19$m=65536,t=3,p=4$<salt>$<tag>`: RFC 9106's second
recommended option (64 MiB of memory, 3 passes, 4 lanes), a 16-byte
salt from the kernel (`RandomBytes`) and a 32-byte tag, the salt and the
tag in base64 with no padding, as the PHC string format says.
`Argon2idVerify(password, phc)` computes the tag again with the
parameters the string names and compares in a time that depends on the
lengths alone; it answers `False` for a string that is not an
`$argon2id$` string of version 19. `Argon2idHashWith(password, salt, t,
m, p, tagLen)` takes its own parameters, and `Argon2idParse(phc, out t,
m, p, salt, tag)` reads a string without computing. `Argon2idKey`,
`Argon2iKey` and `Argon2dKey(password, salt, t, m, p, tagLen)` give the
raw tag of each type, and `Argon2Raw(mode, password, salt, secret,
data, t, m, p, tagLen)` takes RFC 9106's secret K and associated data X
too; `''` for a parameter outside its range (a salt under 8 bytes, a
tag under 4, no pass, no lane, more than 255 lanes, less than 8 KiB a
lane). A hash of the default parameters holds 64 MiB while it runs and
takes about a tenth of a second on this machine: a login burst of N
users holds N times that, which is the point of the function.

`Blake2b(s, size, key)` is BLAKE2b of 1 to 64 bytes, keyed with up to 64
bytes or `''`; `TBlake2b` with `Blake2bInit`, `Blake2bUpdate` and
`Blake2bFinal` takes a message in pieces. `Base64NoPad(s)` and
`Base64NoPadDecode(s, out r)` are RFC 4648's base64 without padding;
the decoder refuses a byte outside the alphabet, a length of 1 mod 4
and nonzero bits left over. [`testdata/argon2kat`](https://github.com/garacil/paslang/blob/main/testdata/argon2kat.paslang) checks the reference
implementation's vectors of the three types with a secret and
associated data, RFC 7693's vectors, the PHC string written, parsed and
verified, and the refusals, on both machines.

```
phc := Argon2idHash(password);                 { stored at sign-up }
if Argon2idVerify(password, phc) then ...      { at login }
```

`uses pascipher` has the ciphers TLS needs, in pure paslang (1.1.290,
P428), following Go's `crypto/aes`, `crypto/cipher` and
`golang.org/x/crypto`'s `chacha20` and `poly1305` routine by routine.
Keys, nonces, messages and tags are strings of bytes.
- `AesInit(a, key)` makes a `TAes` of a 16, 24 or 32-byte key (FIPS 197)
  and `False` for another size; `AesEncrypt(a, block)` and
  `AesDecrypt(a, block)` take a block of 16 bytes, and
  `AesEncryptBlock(a, src, dst)` and `AesDecryptBlock` two pointers.
  `AesCtr(a, iv, s)` is counter mode over the whole 16-byte counter, as
  Go's `cipher.NewCTR`.
- `GcmInit(g, key)` makes a `TGcm` (SP 800-38D); `GcmSeal(g, nonce,
  plain, ad)` gives the ciphertext followed by its 16-byte tag, and
  `GcmOpen(g, nonce, sealed, ad, plain)` gives `False`, with `plain`
  empty, when the tag does not match. The nonce is 12 bytes in TLS and
  any length but empty otherwise.
- `ChaChaPolySeal(key, nonce, plain, ad)` and `ChaChaPolyOpen(key,
  nonce, sealed, ad, plain)` are RFC 8439's AEAD (a 32-byte key, a
  12-byte nonce); `ChaCha20Xor(key, nonce, counter, s)` and
  `Poly1305Tag(key, s)` its parts.
- `HkdfExtract(hash, salt, ikm)` and `HkdfExpand(hash, prk, info, n)`
  are RFC 5869's, `Tls12Prf(hash, secret, label, seed, n)` RFC 5246's
  P_hash, and `CipherHmac(hash, key, s)` the HMAC they use, on
  `CipherSha256`, `CipherSha384` or `CipherSha512`.

None of them branches on a secret or reads a table with one. AES and
GHASH have a kernel on each machine (AES-NI and PCLMULQDQ, FEAT_AES and
FEAT_PMULL, docs/KERNELS.md) that `-cpu` chooses; the base path works
the S-box out in GF(2^8) eight bytes at a time and multiplies GHASH's
blocks with integer products, so it holds no table either.
[`testdata/cipherkat`](https://github.com/garacil/paslang/blob/main/testdata/cipherkat.paslang) checks Go's own known answers (FIPS 197, Go's GCM
table, x/crypto's ChaCha20-Poly1305 and Poly1305 tables, RFC 5869),
RFC 8439's examples and SP 800-38A's counter mode, and
[`testdata/cipherwyche`](https://github.com/garacil/paslang/blob/main/testdata/cipherwyche.paslang) Wycheproof's 893 vectors of AES-GCM,
ChaCha20-Poly1305 and HKDF, through the kernels and the base path, on
both machines.

```
g: TGcm;
GcmInit(g, key);                           { 16 or 32 bytes }
sealed := GcmSeal(g, nonce, 'text', ad);   { 4 bytes, then the 16 of the tag }
if GcmOpen(g, nonce, sealed, ad, plain) then ...
```

Three units hold the public-key side of TLS, in pure paslang (1.1.292,
P429), each following Go's code routine by routine:
- `uses pasx25519` is X25519 (RFC 7748, Go's `crypto/ecdh` and the
  field of `edwards25519`): `X25519(scalar, u)` is the function itself,
  `X25519PublicKey(priv)` the scalar times the base point, and
  `X25519Shared(priv, peer, out shared)` the shared secret, `False` for a
  low-order peer whose result is all zeros, as Go refuses it.
- `uses pasnist` is P-256 and P-384 (`NistP256`, `NistP384`; Go's
  `nistec`, its fiat-crypto field code translated by
  [`scripts/fiat2pas.py`](https://github.com/garacil/paslang/blob/main/scripts/fiat2pas.py)): `NistPublicKey(curve, priv)` the uncompressed
  point of a private scalar (`''` outside [1, n-1]), `NistEcdh(curve,
  priv, peer, out shared)` the x-coordinate of the product, refusing a
  point off the curve, and `NistEcdsaVerify(curve, pub, hash, r, s)` and
  `NistEcdsaVerifyAsn1(curve, pub, hash, der)` ECDSA verification as
  Go's `crypto/ecdsa` checks it, the DER parsed as strictly.
  `NistEcdsaSign(curve, priv, hash, out r, out s)` signs a precomputed
  SHA-256 digest with P-256 or a SHA-384 digest with P-384. The private
  scalar and digest must be exactly 32 or 48 bytes respectively, and
  the scalar must be in [1, n-1]. Nonces follow RFC 6979, with HMAC
  over the private scalar and reduced digest, and rejection of
  out-of-range candidates. Secret order arithmetic uses fixed public
  loop bounds and mask-based reduction. Each call has its own nonce
  state and returns the same signature for the same inputs.
  On success, `r` and `s` are exactly 32 or 48 big-endian bytes,
  including leading zeros. Their concatenation is the raw ES256 or
  ES384 signature of [RFC 7518, section 3.4](https://www.rfc-editor.org/rfc/rfc7518.html#section-3.4); there is no DER encoding or low-S
  rewriting. `False` clears both outputs. Inputs may alias outputs,
  but `r` and `s` must name distinct variables.
  `NistGenerateKey(curve)` obtains a private scalar from Linux's
  kernel CSPRNG with rejection sampling. It returns `''` on an
  unsupported curve or entropy error, and never falls back to a weak
  generator. Entropy waits use the shared syscall scheduler.
  Generator multiples are compiled constants: the first operation
  performs no table construction or initialization lock. P-256 keeps
  43 affine windows; P-384 keeps 96 affine windows and reconstructs
  the selected point's Z with a mask, reading every entry. Its table
  occupies 138,240 bytes instead of 207,360 bytes of projective points.
  `scripts/nist_tables.py --check` regenerates all constants from
  SEC 1's group law. `make check` independently recomputes every
  point with the library's point operations, checks every P-384
  selection, and detects corrupted limbs and selector defects.
  For VAPID, hash the JWS signing input with SHA-256 and base64url
  encode `r + s`; the signing key must differ from the payload's ECDH
  key ([RFC 8292, section 3](https://www.rfc-editor.org/rfc/rfc8292.html#section-3)). The application constructs the JWT claims and
  HTTP request. [`signatures`](https://github.com/garacil/paslang/blob/main/examples/signatures.paslang) shows
  key generation, signing and verification.
- `uses pasrsa` is RSA verification (RFC 8017; Go's `bigmod` and
  `fips140/rsa`): `RsaVerifyPkcs1v15(n, e, hash, hashed, sig)` and
  `RsaVerifyPss(n, e, hash, hashed, sig, saltLen)` (`-1` finds the salt
  length) on `RsaSha256`, `RsaSha384`, `RsaSha512` and the rest, with
  Go's checks of the key (1024 bits or more, e odd and below 2^31);
  `RsaPublicKeyInit` makes a key ready once for many checks. `TNat` and
  `TModulus` are Go's `bigmod`, its Montgomery products and
  exponentiations.
- `pasrsa` signs too (1.3.0, P616). A `TRsaPrivateKey` is made by
  `RsaPrivateKeyInit(key, n, e, d, p, q, err)` or, with the three
  Chinese remainder values a key file holds,
  `RsaPrivateKeyInitCrt(key, n, e, d, p, q, dp, dq, qinv, err)`, and is
  refused with its reason in `err` when its parts disagree: `p * q` is
  not `n` (the whole product is compared, where Go takes a multiple),
  a remainder value that does not match, a `d` that disagrees with
  them, primes closer than Fermat's method allows, a modulus under
  1024 bits. `RsaSignPkcs1v15(key, hash, hashed, sig)` is
  RSASSA-PKCS1-v1_5, one signature for a key and a message: JWT's RS256
  is `RsaSignPkcs1v15(key, RsaSha256, Sha256(signingInput), sig)`.
  `RsaSignPss(key, hash, hashed, saltLen, sig)` is RSASSA-PSS with a
  salt from the kernel's generator: `RsaPssSaltEqualsHash` is the
  digest's size (TLS 1.3, JWT's PS256), `RsaPssSaltAuto` the longest the
  key takes, a number that many bytes; `RsaSignPssSalt` takes the salt
  itself, for test vectors. Each gives `False` and an empty signature
  when the key was never made, the digest is not the hash's or the key
  is too short. The private operation is the Chinese remainder form on
  the constant-time arithmetic above, and its result is raised to `e`
  and compared with what was signed before it leaves, so a fault in
  the computation never gives the key's factors away; there is no
  blinding, as there is none in Go's, since nothing in it takes a time
  that depends on the key. A key once made is only read, and any number
  of routines sign with it at once. A key that is refused holds nothing
  afterwards; `RsaPrivateKeyClear(key)` zeroes the secret numbers of a
  key that is no longer needed (a copy made with `:=` shares them and
  is zeroed with it). Keys of more than two primes are not taken.

What touches a secret (the X25519 ladder, the scalar products of ECDH,
the field inversions, signing's order arithmetic and RSA's private
operation) uses constant-time algorithms. Input validity, unbiased nonce rejection and degenerate
signature checks remain explicit. Verification works on public values
and may not be constant time, as Go's. [`testdata/nistsign`](https://github.com/garacil/paslang/blob/main/testdata/nistsign.paslang) checks the
literal RFC 6979 P-256/SHA-256 and P-384/SHA-384 signatures, strict
inputs, aliases, scalar boundaries, key generation and concurrent
calls through collection and stack growth. [`testdata/x25519kat`](https://github.com/garacil/paslang/blob/main/testdata/x25519kat.paslang) checks RFC 7748's
vectors, and `x25519wyche`, `nistwyche` and `rsawyche` Wycheproof's
(518 X25519, 1,530 ECDSA, 1,145 ECDH, 1,394 RSA), on both machines.

The signing gates in `make check` also compare 90 deterministic signatures
with Go's recorded results, model order arithmetic with Python integers,
force nonce/entropy rejection and error paths, and analyze the production
parser's scalar-arithmetic AST for secret-dependent control and addressing.
Compiled arithmetic and nonce mutants must be detected. These checks and
emitted-code review support the constant-time implementation; they are not
a formal proof or cryptographic certification.

RSA's signing is checked in `make check` by [`testdata/rsasign`](https://github.com/garacil/paslang/blob/main/testdata/rsasign.paslang) and
[`testdata/rsasigwyche`](https://github.com/garacil/paslang/blob/main/testdata/rsasigwyche.paslang) on both machines: with fixed keys of 2048, 3072
and 4096 bits, and two of 2049 and 2050 whose moduli are not whole
octets, its 44 PKCS #1 v1.5 signatures are OpenSSL's byte for byte and
its 44 PSS ones those of an independent model with their salts written
down ([`scripts/rsasign_vectors.py`](https://github.com/garacil/paslang/blob/main/scripts/rsasign_vectors.py), which works every vector out again);
NIST CAVP's 160 signature generation vectors (FIPS 186-4) and
Wycheproof's 158 come out equal; 54 defective key files are each
refused for their own reason and leave nothing in the key, among them
primes and a private exponent just at their limits, beside good keys
just past them; salts are read back from signatures, whole and
different; eight routines sign with one key at once.
[`scripts/check_rsa_faults.py`](https://github.com/garacil/paslang/blob/main/scripts/check_rsa_faults.py) writes a fault into each half of the
private operation and finds no signature leaving, and with the last
comparison taken out, a signature that factors the modulus; it also
answers for the kernel's generator (an interrupted call, short reads,
an error) and finds the salt whole or no signature at all. The
compiler's code for the private operation was read on both machines for
a branch or an index that depends on the key, and none was found; that
reading is not yet repeated by `make check`.

`uses pasx509` reads and checks certificates as Go's `crypto/x509` does
(1.1.293, P430), routine by routine:
- `X509Parse(der, out cert, out err)` is Go's `ParseCertificate`: a
  `TX509Cert` with its raw parts, validity, public key (`RsaN`, `RsaE`,
  `EcCurve`, `EcPoint`), names, constraints, key usages, extensions and
  `UnhandledCriticalExtensions`; `err` in Go's words.
- `X509VerifyServer(chain, host, now, roots, out err)` checks a chain as
  TLS gets it (DER, the leaf first, the rest intermediates) for a server
  name at a Unix time against `roots` (`nil`: the system's): Go's
  `Verify` with its chain building and limits, validity, name
  constraints, path lengths, key usages, the server-auth EKU and
  `VerifyHostname`, and `err` as Go writes it (`x509: certificate signed
  by unknown authority`, `x509: certificate is valid for a, b, not c`).
  `X509Verify(cert, opts, ...)` takes Go's options in full.
- `TX509Pool` (`AppendCertsFromPEM`, `AddCert`) is a pool of roots;
  `X509SystemRoots(err)` loads the system's once, as Go's
  `SystemCertPool` (`SSL_CERT_FILE`, `SSL_CERT_DIR`, the first of Go's
  files for Linux, then its directories), and routines may share a pool
  they only read. `PemDecode` and `PemDecodeAll` are `encoding/pem`'s.
- `X509ParsePemRsaKey(pem, out key, out err)` reads an RSA private key
  (1.3.0, P616) from the first block of `pem` that is a private key:
  `PRIVATE KEY`, which is PKCS #8, what OpenSSL writes and what a Google
  service account's JSON holds, or `RSA PRIVATE KEY`, which is PKCS #1.
  `X509ParsePkcs8RsaKey(der, ...)` and `X509ParsePkcs1RsaKey(der, ...)`
  take the DER. They read as Go's `ParsePKCS8PrivateKey` and
  `ParsePKCS1PrivateKey` and are stricter: nothing may follow the key,
  inside its structure or after it, the versions are checked, and the
  three Chinese remainder values come together or not at all (a key
  without them has them worked out). An encrypted key and a key that is
  not RSA are refused by name. The key is then checked whole by
  `pasrsa`, whose reason `err` carries.

Signatures are checked by `pasnist` (ECDSA on P-256 and P-384) and
`pasrsa` (PKCS #1 v1.5 and PSS on SHA-256, SHA-384, SHA-512); SHA-1 and
MD5 are refused as Go refuses them, and Ed25519, ML-DSA and DSA keys are
read but their signatures give Go's `algorithm unimplemented`.
[`testdata/x509verify`](https://github.com/garacil/paslang/blob/main/testdata/x509verify.paslang) gives Go's verdict and text on 1,237 cases (PKIs
made by `CreateCertificate`, Go's own tables, NIST's PKITS, the chains of
two real servers at fixed times), `x509pem` on 522 PEM texts, and
`x509conc` has eight routines share one pool.

`uses pastls` is a TLS client (1.1.294, P431), Go's `crypto/tls` routine
by routine: TLS 1.3 (RFC 8446) with AES-128-GCM, AES-256-GCM and
ChaCha20-Poly1305 over X25519, P-256 or P-384 (a HelloRetryRequest when
the server wants another group, KeyUpdate both ways) and TLS 1.2 with
ECDHE and the same ciphers (RFC 5289, RFC 7905), the extended master
secret (RFC 7627) and the downgrade sentinel; SNI, ALPN, an empty
certificate when the server asks for one; the server's chain checked by
`pasx509` against the system's roots and its name, its signatures by
`pasnist` and `pasrsa`. AES-GCM comes first when the unit is compiled
for a processor with AES, ChaCha20 first without, as Go orders them. A
program that uses it has `pasconn`'s `TlsDialer` and `TlsUpgrader` set,
so `ImapDial(host, 993, ImapImplicit, ms)`, SMTPS and `https` work with
nothing more. `TlsDial(host, port, ms, config, out err)` and
`TlsClient(stream, config, host, deadline, out err)` give a
`TTlsStream` (a `TNetStream`: `ReadSome`, `WriteAll`, `Dispose` sends
close_notify), with `Version`, `CipherSuite`, `Protocol`,
`PeerCertificates` and `LastError`; `TTlsConfig` has `ServerName`,
`Alpn`, `MinVersion`, `MaxVersion`, `RootsPem` (roots of one's own
instead of the system's), `NowUnix` and Go's `InsecureSkipVerify`, for
tests only. Errors are Go's texts (`tls: failed to verify certificate:
x509: ...`, `remote error: tls: handshake failure`). Every wait parks
the routine until its deadline.

```
uses pasimap, pastls;
c := ImapDial('correo.example.com', 993, ImapImplicit, 15000);   { IMAPS }
```

`TTlsConfig` is a class, as Go's `*tls.Config` is a pointer: `nil` given
to `TlsDial` or `TlsClient` asks for Go's defaults (the host dialed is
the name checked, the system's roots, TLS 1.2 and 1.3, no ALPN), and one
made with `TTlsConfig.Create` has those same defaults until a field is
set (1.2.301, P473). This program sets four of them and is
[`testdata/tlsdoc`](https://github.com/garacil/paslang/blob/main/testdata/tlsdoc.paslang), which make check compiles and runs against Go's
`crypto/tls` on both machines ([`scripts/check_tlsdoc.py`](https://github.com/garacil/paslang/blob/main/scripts/check_tlsdoc.py) has the manual
show it word for word):

```
program tlsdoc;

uses
  sysutils, paslib, pastls;

var
  cfg: TTlsConfig;
  s: TTlsStream;
  roots, err, got, data: string;
  n, dl: Integer;

begin
  { TTlsConfig is a class: nil asks for Go's defaults, a made one sets what
    it names; the host is checked against ServerName, the roots are
    RootsPem's instead of the system's, NowUnix is the time the
    certificates are checked at (0 is now) }
  cfg := TTlsConfig.Create;
  cfg.ServerName := 'localhost';
  if not ReadFile(ParamStr(3), roots) then
    Halt(1);
  cfg.RootsPem := roots;
  cfg.NowUnix := 1811808000;
  SetLength(cfg.Alpn, 1);
  cfg.Alpn[0] := 'http/1.1';
  s := TlsDial(ParamStr(1), StrToInt(ParamStr(2)), 10000, cfg, err);
  if s = nil then
  begin
    WriteLn('handshake failed: ', err);
    Halt(1);
  end;
  dl := Nanotime + 10000000000;
  s.WriteAll('hello pastls'#10, dl);
  got := '';
  while Pos(#10, got) = 0 do
  begin
    n := s.ReadSome(65536, dl, data);
    if n <= 0 then
      Break;
    got := got + data;
  end;
  Write('TLS ', IntToHex(s.Version, 4), ' ', s.Protocol, ' ', got);
  s.Dispose;
end.
```

[`scripts/tls_interop.sh`](https://github.com/garacil/paslang/blob/main/scripts/tls_interop.sh) runs [`testdata/tlsinterop`](https://github.com/garacil/paslang/blob/main/testdata/tlsinterop.paslang) against Go's
`crypto/tls` (25 cases: every version, suite, group and key, the
HelloRetryRequest, ALPN, a certificate request, a MiB each way, wrong
names refused, eight routines at once) and `openssl s_server` (17
cases), on both machines, in make check when Go and openssl are there.

### TLS servers

`pastls` also serves TLS 1.3 with a certificate (P628). Load PEM text
with `TTlsServerConfig.LoadKeyPair(certPem, keyPem, out err)` before
serving. Put the leaf first in the chain, followed by intermediates.
An unencrypted PKCS #1 RSA, SEC 1 EC or PKCS #8 key is accepted when
its public key matches the leaf. RSA requires at least 2048 bits.
The server supports RSA-PSS,
P-256 and P-384 ECDSA, and Ed25519 identities. Key establishment uses
X25519, P-256 or P-384 and can retry when a client's first key share
uses another group. The ciphers are AES-128-GCM, AES-256-GCM and
ChaCha20-Poly1305. [RFC 9846](https://www.rfc-editor.org/info/rfc9846)

```
uses paslib, httpserver, pastls;

{ router is configured and certPem and keyPem contain the PEM files. }
config := TTlsServerConfig.Create;
if not config.LoadKeyPair(certPem, keyPem, err) then
begin
  WriteLn(err);
  Halt(1);
end;
server := THttpServer.Create(router);
server.Tls := config;
if not server.ListenTcp('0.0.0.0', 8443) then
  Halt(1);
server.ServeUntilSignal;
```

The HTTP server chooses `http/1.1` when a client offers ALPN. It accepts
HTTP/1.1 from clients that omit ALPN. Keep the loaded config alive and
its fields fixed while serving. For another TCP protocol, use
`TlsServer(raw, config, deadline, out err)`. It owns `raw` on both
success and failure. A standalone server can set `config.Alpn` in
preference order and read `RequestedServerName` and `Protocol` from
the resulting stream. The configuration serves one identity.
TLS 1.3 rotates its traffic keys before reaching the record limit.

To renew a certificate, load a fresh `TTlsServerConfig` and publish
it under a lock only after `LoadKeyPair` succeeds. Take the same lock
to copy the reference for each accepted connection. Release it before
the handshake. Keep the old configuration alive and unchanged for
handshakes and streams using it. One routine may read while another
writes an established `TTlsStream`. Coordinate shutdown and wait for
both routines to finish before `Dispose`. See `testdata/tlsrenew.paslang`.

To measure the server on your machine, compile that example as
`build/tlsrenew` and run the following from the source directory.

```
PASLANG_MAXPROCS=4 TLS_IDLE_COUNT=2048 python3 -IB scripts/check_tlsrenew.py build/tlsrenew
```

The test holds three connections as a baseline and measures the
additional live heap and resident bytes per TLS 1.3 connection, first
idle and then after traffic. It uses separate clients, disables
tickets and collects before sampling. RSS includes allocator and
stack costs. Kernel socket buffers are outside these figures.

Set `config.SessionTickets := True` to enable session resumption. The
config holds up to 1024 resumable sessions, each valid for up to an hour.
Both versions check the SNI and negotiated ALPN against the saved session. TLS 1.3
uses a fresh ephemeral key exchange and matches the cipher suite's KDF
hash. Each connection can issue one single-use ticket after verifying the
client's Finished. Early application data is discarded.
[RFC 9846](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.7.1)

Set `config.MinVersion := TlsVersion12` before serving to also accept
TLS 1.2. The default requires TLS 1.3. A client that offers both gets
TLS 1.3. TLS 1.2 requires the extended main secret extension and uses
ECDHE with the same AEAD ciphers. It also accepts RSA PKCS #1 signatures
with SHA-256, SHA-384 or SHA-512. Each TLS 1.2 connection uses fresh
record keys and ends at its record limit. Renegotiation is disabled.
TLS 1.2 issues a ticket to clients that offer tickets and a session ID
to other clients. Both come from a full handshake with the extended main
secret. Abbreviated handshakes preserve the original cipher suite and
expiry and derive fresh record keys from the new client and server randoms.
[RFC 5077](https://www.rfc-editor.org/info/rfc5077), [RFC 7627](https://www.rfc-editor.org/info/rfc7627), [RFC 9325](https://www.rfc-editor.org/info/rfc9325)

### HTTP/2

`uses pashttp2` is an HTTP/2 client (1.3.3, P617): RFC 9113 over a TLS
connection whose ALPN chose `h2`, or over TCP for a server known to
speak it there, and HPACK (RFC 7541) whole, following Go's client
(`net/http/internal/http2` and its `hpack`) where it does not say
otherwise. It is made for the service that keeps one connection open
and sends it many requests, as Apple's and Google's push services ask.

- `Http2Dial(host, port, connectMs, config, options, out err)` makes the
  TLS connection, asks for `h2` and gives a `THttp2Conn`, or `nil` with
  the reason: a server that chooses another protocol is an error, never
  a connection in HTTP/1.1. `Http2DialPlain(host, port, connectMs,
  options, out err)` is the same on TCP alone (prior knowledge, RFC 9113
  3.3), and `THttp2Conn.Create(stream, scheme, authority, options)` takes
  any `TNetStream`. `config` is `pastls`'s `TTlsConfig` or `nil`. The
  two calls write `:authority` as `Http2Authority(host, port, tls)`
  gives it: the port left out when it is the scheme's own, 443 with TLS
  and 80 without, and an IPv6 address in its brackets.
- `c.Request(method, path, headers, body, timeoutMs, maxBody, out resp,
  out err)` sends one request and parks until its response is whole.
  Any number of routines call it at once on one connection: each request
  is a stream of its own and none waits for another's write. `headers`
  are the fields after the four pseudo-header fields the call writes,
  their names in lower case; `content-length` is written from `body`; a
  field of an HTTP/1.1 connection (`connection`, `host`,
  `transfer-encoding`, `upgrade`, `keep-alive`) is refused with its
  reason, for HTTP/2 has no place for it. `True` is a response whatever
  its status (a redirect is not followed): `resp.Status`, `resp.Fields`
  (without `:status`; `Http2Get(resp.Fields, 'name')` reads one),
  `resp.Body` whole and `resp.Trailers`.
- Everything has a limit. `timeoutMs` is the deadline of the whole
  exchange (0 is none) and `maxBody` the octets its content may take (0
  is the connection's `MaxBodyBytes`); `THttp2Options` sets
  `MaxHeaderBytes` (1 MiB), `MaxBodyBytes` (64 MiB), `WriteTimeoutMs`
  (30000), `PingTimeoutMs` (15000) and `ReadIdleMs` (0, never: with a
  value, a PING asks whether the peer is there when nothing came for
  that long, and the connection ends when no answer comes; set it on a
  connection kept for hours). `Default(THttp2Options)` is all of them at
  their defaults.
- A request that fails says what can be done about it:
  `resp.NotProcessed` when it never reached the server's handling (the
  connection ended or was going away before it, or the server refused
  the stream), so that it can be sent again whatever its method (RFC
  9113 8.7); `resp.TimedOut` at its deadline; `resp.ErrorCode` with the
  code of the server's `RST_STREAM` or `GOAWAY` (`Http2ErrorName(code)`
  names it), -1 when it sent neither. `err` is the reason in words, and
  carries what a server wrote in its `GOAWAY` (`c.GoAwayData`), where
  APNs says why it ends a connection.
- `Http2Field(name, value)` is a field; a credential (`authorization`,
  `proxy-authorization`, `cookie`, `set-cookie`) is kept out of the
  compression's table and marked never to enter one (RFC 7541 7.1.3).
  `Http2FieldIndexed` puts any field in the table: a token sent with
  every request on a connection all of whose requests are one's own is
  then one octet from the second request on. `Http2FieldOnce` is for a
  value that is not said again (an identifier made for one request),
  which would only push out of the table what is.
- `c.Ping(timeoutMs)` is a PING and its answer; `c.Alive` says whether
  the connection takes new requests; `c.Streams` and `c.PeerMaxStreams`
  the requests on their way and how many the server lets be at once (a
  request past that number waits its turn, within its deadline);
  `c.LastError` why the connection ended. `c.Dispose` sends GOAWAY, ends
  the connection and waits for its two routines: a program that is done
  with a connection calls it, and a connection that ended by itself has
  given its descriptors back already.
- `THttp2Client.Create(host, port, config, options)` keeps one
  connection to a server and makes another when that one has ended or is
  going away; its `Request` takes the same arguments and sends a request
  the server did not act on once more. `Plain` set makes it TCP without
  TLS; `Dials` counts the connections it has made.

This program is [`testdata/http2doc`](https://github.com/garacil/paslang/blob/main/testdata/http2doc.paslang), which make check runs against Go's
`net/http` on both machines ([`scripts/check_tlsdoc.py`](https://github.com/garacil/paslang/blob/main/scripts/check_tlsdoc.py) has the manual
show it word for word):

```
program http2doc;

uses
  sysutils, paslib, pastls, pashttp2;

var
  cfg: TTlsConfig;
  c: THttp2Conn;
  resp: THttp2Response;
  headers: THpackFields;
  roots, err: string;

begin
  { the server's certificate is checked against the roots of a file, as
    testdata/tlsdoc does; nil in cfg's place asks for the system's }
  cfg := TTlsConfig.Create;
  cfg.ServerName := 'localhost';
  if not ReadFile(ParamStr(3), roots) then
    Halt(1);
  cfg.RootsPem := roots;
  { one connection, to keep: h2 is asked for by ALPN, and a server that
    does not choose it is an error here, not an HTTP/1.1 connection }
  c := Http2Dial(ParamStr(1), StrToInt(ParamStr(2)), 10000, cfg, Default(THttp2Options), err);
  if c = nil then
  begin
    WriteLn('no connection: ', err);
    Halt(1);
  end;
  { a field that says the same on every request enters the compression's
    table and is one octet from then on; one made for this request alone
    stays out of it; Http2Field keeps a credential out and marks it so }
  SetLength(headers, 3);
  headers[0] := Http2FieldIndexed('authorization', 'bearer a-token-that-lasts-an-hour');
  headers[1] := Http2Field('content-type', 'application/json');
  headers[2] := Http2FieldOnce('x-request-id', '7f1c2a');
  { five seconds for the whole exchange, 64 KiB of answer at most }
  if c.Request('POST', '/echo', headers, '{"aps":{"alert":"hello"}}', 5000, 65536, resp, err) then
    WriteLn(resp.Status, ' ', Http2Get(resp.Fields, 'x-proto'), ' ', Http2Get(resp.Fields, 'content-type'))
  else if resp.NotProcessed then
    WriteLn('not taken, it can be sent again: ', err)
  else
    WriteLn('failed: ', err);
  c.Dispose;
end.
```

The client sends what a server may rely on and refuses what a server
must not send: a malformed response (RFC 9113 8.1, 8.2: a field name in
upper case, a field of an HTTP/1.1 connection, a `content-length` that
is not the content's length) ends its request with `RST_STREAM` and the
connection goes on; a fault of the connection (a frame out of place, a
window overrun, a block that is not HPACK) sends `GOAWAY` with the
RFC's code and ends it. [`testdata/http2fake`](https://github.com/garacil/paslang/blob/main/testdata/http2fake.paslang) plays the peer frame by
frame over a pair of sockets, 575 checks on both machines (among them
a field block of 600 KiB whose write waits for the peer while eight
other routines send, each frame whole and the streams in order, and a
client that makes its connection again, over TCP with the test as its
server), and
[`scripts/check_http2_variants.py`](https://github.com/garacil/paslang/blob/main/scripts/check_http2_variants.py) builds the unit with other constants
to reach the last stream number and the windows' edges;
[`scripts/http2_interop.sh`](https://github.com/garacil/paslang/blob/main/scripts/http2_interop.sh) runs [`testdata/http2go`](https://github.com/garacil/paslang/blob/main/testdata/http2go.paslang) against Go's server
over TLS and in the clear: every size of request and response, two
thousand requests of fifty routines on one connection, a limit of four
streams, a server that goes away and a client that makes its connection
again, and six thousand requests ended, given up at their deadlines and
cut by `Dispose` at once. Against Go's own client on the same server,
small requests take about two thirds to three quarters of its time,
a large download without TLS two thirds and a large upload nine tenths
(a request alone on its connection sends frames as large as Go's, 512
KiB, and frames of 64 KiB when others share it); over TLS large
transfers are behind it by what `pascipher`'s AES-GCM is behind Go's.

`pasconn`'s `TNetStream` has three methods more for it, which any
connection may use (1.3.3): `ReadInto(p, maxN, deadline)` and
`WriteFrom(p, n, deadline)` read and write memory of the caller's with
nothing copied on the way, and `Shutdown(how)` ends the reading (0), the
writing (1) or both (2) of a connection without giving it back, which
brings back a routine parked on it in `ReadSome` or `WriteAll`, as
`Dispose` from another routine does not. A `TTlsStream` may now be read
by one routine while others write: every record written, the alerts and
key updates of the reading side among them, goes in turn.

`uses pascodec` has the text codecs a service needs (1.1.260, P435), as
Go's packages give them, checked against Go's own output
([`testdata/codec`](https://github.com/garacil/paslang/blob/main/testdata/codec.paslang), with [`scripts/codec_oracle.go`](https://github.com/garacil/paslang/blob/main/scripts/codec_oracle.go)):
- `Base64Encode(s, url, pad)` and `Base64Decode(s, url, pad, out r)`:
  the standard alphabet, or with `url` the one with `-` and `_`, with
  `pad` the `=` at the end. The decoder reads as `DecodeString` does: CR
  and LF are skipped anywhere, nothing but the alphabet is let by, and
  the padding must be there with `pad` and must not be without it;
  `False` for what it refuses.
- `UrlQueryEscape` and `UrlPathEscape` are `url.QueryEscape` (a space is
  `+`, all but letters, digits and `-_.~` is `%XX`) and `url.PathEscape`
  (a path segment, which keeps `$&+=:@`); `UrlQueryUnescape(s, out r)`
  and `UrlPathUnescape` read them back, `False` for a `%` not followed
  by two hex digits.
- `TCsvReader.Create(text)` reads records as `csv.Reader` does:
  `ReadRecord(out fields)` gives the next record, `False` at the end, and
  raises `ECsvError` (`Kind` 1 for a bare quote, 2 for an extraneous or
  missing quote, 3 for a wrong number of fields, `StartLine`, `Line`,
  `Column`) for a bad one. A line ends at LF or CRLF, a CRLF in a quoted
  field is read as LF, empty lines and the lines that start with
  `Comment` are skipped, a UTF-8 byte order mark at the start is dropped
  (Go keeps it), and the settings are fields: `Comma` and `Comment` (one
  byte each), `FieldsPerRecord` (0: the first record's count, above 0:
  that count, below 0: any), `LazyQuotes` and `TrimLeadingSpace`.
  `CsvLine(fields, comma, crlf)` writes one record as `csv.Writer` does.
- `FoldAccents(s)` takes the marks off the letters of Latin-1 and Latin
  Extended-A for a search key that ignores accents (`é` is `e`, `ñ` is
  `n`, `ç` is `c`; `ß` is `ss`, `æ` is `ae`, `œ` is `oe`, `ø` is `o`,
  `ł` is `l`, `þ` is `th`), and `UpperText` and `LowerText` map the code
  points U+0000 to U+017F as Go's `strings.ToUpper` and `ToLower` do
  (`ñ` to `Ñ`, `ÿ` to `Ÿ`; `ß` stays). Other code points, and bytes that
  are not UTF-8, pass as they are.
- **Windows-1252 and UTF-8 (1.2.372, P562).** `Windows1252ToUtf8(s)` turns
  the bytes of a Windows-1252 text (the CSV Excel exports, the mail of
  Windows programs) into UTF-8 by the index of the WHATWG Encoding
  Standard: the 123 bytes above 127 that Microsoft's `CP1252.TXT`
  defines, and the five it leaves undefined (81 8D 8F 90 9D) as the C1
  controls of the same number, as browsers and mail readers take them.
  `Utf8ToWindows1252(s, out r)` is the way back, `False` when a code
  point has no byte or a sequence is not UTF-8, with `r` holding the
  bytes written up to there. `Utf8Valid(s)` says whether `s` is UTF-8
  throughout (no overlong form, no surrogate, nothing past U+10FFFF, no
  sequence the end cuts) and `Utf8BadAt(s)` is the index of the first byte
  that breaks it, 0 when none does; both are passtr's kernel, the one
  `json` validates with. `pasmime` decodes `windows-1252` and `pasx509`
  and `paszip` validate UTF-8 through these words. [`testdata/codec1252`](https://github.com/garacil/paslang/blob/main/testdata/codec1252.paslang)
  is checked line by line against Python's codecs by
  [`scripts/cp1252_check.py`](https://github.com/garacil/paslang/blob/main/scripts/cp1252_check.py).

`LoadZone(name)` of `uses pastime` (1.1.260) gives a `TZone` for a zone of
the system's zoneinfo, whatever `TZ` is: `LoadZone('Europe/Madrid')`.
It is Go's `time.LoadLocation`: `''` and `'UTC'` are UTC, `'Local'` the
local clock, a name a file under `/usr/share/zoneinfo` (and the other
directories the local zone looks in), and `nil` for a name that names no
zone or that has `..` in it or starts with `/` or a backslash. A `TZone`
is read once and never changes, so any number of routines may use one.
`z.OffsetAt(t)`, `z.AbbrevAt(t)` and `z.IsDstAt(t)` say what the zone is
at the Unix second `t`; `z.ToDate(t)` is the date its clock shows;
`z.ToUnix(y, m, d, hh, mm, ss)` is the moment its clock shows that
reading, one of the two when the clock skipped or showed it twice, as
`time.Date` does; `z.Name` is the name it was loaded by. A service that
cuts off at 13:00 in Madrid asks `LoadZone('Europe/Madrid')` once and
needs no `TZ=Europe/Madrid` in its environment.

`uses pasxml` reads, edits and writes XML (1.1.263, P426): a reader that
refuses what XML 1.0 (Fifth Edition) and Namespaces in XML 1.0 (Third
Edition) call not well-formed, with the line and column; a tree that keeps
the bytes of every node it read, so a document edited and written back
differs from the original only where it was edited; a writer; escaping.
It is made for the parts of a spreadsheet, a feed or a configuration, and
it is checked three ways: [`testdata/xmlcorpus`](https://github.com/garacil/paslang/blob/main/testdata/xmlcorpus.paslang) reads 4,165 documents (one
for each production of the two recommendations, the declarations of a
DOCTYPE, and the same with bytes changed, inserted and removed) with and
without namespaces and gets what expat gets ([`scripts/xml_corpus.py`](https://github.com/garacil/paslang/blob/main/scripts/xml_corpus.py) has pyexpat make the expected lines);
the W3C conformance suite ([`scripts/xmlconf.py`](https://github.com/garacil/paslang/blob/main/scripts/xmlconf.py), with the suite from
w3.org) runs 1,494 cases that apply to a processor that reads the internal
subset and no external entity, and the cases it does not pass are listed in
ENGINEERING (with `--ext` the reader has a resolver and reads the 20 valid
cases that refer to an external general entity too); [`testdata/xmldom`](https://github.com/garacil/paslang/blob/main/testdata/xmldom.paslang) reads each of those documents and writes it
back byte for byte, and makes six edits on up to a dozen elements of each,
each edit leaving every byte outside the edited element as it was.

```pascal
d := XmlParse(Text);                  { EXmlError (Offset, Line, Column, Reason) when not well-formed }
sheet := d.Root.Find('sheetData');    { children by local name, joined with / }
for each row in sheet.Elems('row') ...
c := row.Item(0);                     { all kinds: elements, text, CDATA, comments, PIs }
c.Attr('r'); c.Find('is/t').Text;     { an attribute; all the text under an element }
c.Find('is/t').SetText('new & "text"');  { escaped on writing }
row.SetAttr('ht', '20'); row.RemoveAttr('spans');
sheet.AppendXml('<row r="3"><c r="A3"><v>1</v></c></row>');   { read in sheet's namespace scope }
Out := d.Xml;                         { the document written; Text itself when nothing changed }
```
- **What is kept.** A node that was read knows its bytes. Writing copies an
  untouched node as it was: its attribute order, quotes, white space,
  entity and character references (`&#169;`, `&amp;`), CDATA sections,
  comments, the XML declaration, the DOCTYPE, the line ends (CRLF as CRLF)
  and a byte order mark; the nodes read from an entity's text have no bytes
  of the document, but those at the level of the reference are a group that
  knows the bytes of it (1.2.328, P478): when an ancestor is edited the
  reference `&e;` is written again where every node of the group is there,
  in its order and untouched, and their text where one was changed, removed,
  added among them or moved (`TXmlNode.FromEntity` is the entity a node was
  read from, '' for any other, and `TXmlDoc.EntitiesExpanded` says whether
  writing the document now would write a reference as the nodes it gave); an
  entity with no text gives an empty text node, that its reference be kept.
  An edited element is written again as far as it
  changed: a changed attribute is written `name="value"` (keeping its quote
  character) in its place, the others as they were; a new attribute goes
  after the last with one space; text you set is escaped (`&`, `<`, `>`,
  CR) and every character XML does not allow becomes U+FFFD. `<a/>` given
  a child becomes `<a>..</a>`, and an element emptied keeps its end tag.
  A document read as UTF-16 or ISO-8859-1 is written as UTF-8 with its
  declaration saying so.
- **Reading.** Names are XML Names (the Fifth Edition's characters);
  attributes are unique, with their prefixes expanded too; `]]>` is not
  text; `--` is not in a comment; the XML declaration is only at the start
  and its version, encoding and standalone are checked; text before or
  after the root, a second root, a second DOCTYPE and an unbound prefix are
  refused. The DOCTYPE's internal subset is read for its syntax: element,
  attribute-list and notation declarations, comments and processing
  instructions, and entities. Entities are the five of XML, character
  references and the internal general entities, expanded in text and in
  attribute values; a loop, more than `MaxExpansion` bytes (16 MiB), or
  more than 20 levels is refused, so a billion-laughs document is. What the
  internal subset declares is applied, as XML 1.0 5.1 asks of a processor
  that reads it (1.2.303, P446): an entity whose text holds markup is read
  where it is referenced, as content in the scope of the element it is in
  (its elements must close inside it; one in an attribute value is
  refused); an attribute declared with a default value is on the start tags
  that do not give it, marked `Defaulted` and not written back; the value of
  an attribute declared with a type other than CDATA has its spaces
  trimmed and collapsed. The parameter entities of the internal subset are
  read where a declaration may stand (1.2.329, P511): their text is read as
  declarations and what it declares is used, and one inside a declaration
  of the internal subset is refused. Past a reference to a parameter entity
  that is not read, and when `standalone` is not `yes`, the declarations
  are not used, since the entity may have overridden them, and a reference
  to an entity not declared, in a document with an external subset or with
  a reference to a parameter entity, is skipped and not refused. **Left
  out:** the DOCTYPE's external subset and the external parameter entities
  are not read unless the program gives a resolver and sets `LoadSubset`
  (below); an external general entity is read only through a resolver the
  program gives (`TXmlReader.Resolver`, below), and a reference to one is
  refused when there is none, in an attribute value and when the entity is
  unparsed (it has NDATA); names in the namespace are not checked as URIs. UTF-16 is taken with a byte order mark or when
  it starts `<?`, ISO-8859-1 when the declaration says so, and any other
  declared encoding is refused, as Go's decoder refuses it without a
  `CharsetReader`.
- **The tree.** `TXmlNode`: `Kind` (`xkElement`, `xkText`, `xkCData`,
  `xkComment`, `xkPI`, `xkDoctype`, `xkDecl`), `Name` as written, `Prefix`,
  `Local`, `URI`, `Parent`; `Count`/`Item(i)`, `Elem(name)`/`Elems(name)`
  (a name with a colon is the qualified name, else the local name),
  `ElemNS(uri, local)`/`ElemsNS`, `Find('a/b/c')`; `Attr`, `HasAttr`,
  `AttrNS(uri, local)`, `AttrCount`/`AttrAt(i)` (name, prefix, local, URI,
  value, `IsNs` for a declaration, `Defaulted` for a default value the
  DOCTYPE gave), `SetAttr`, `RemoveAttr`; `Text`,
  `SetText`, `Value` (text, CDATA, comment and PI data, readable and
  writable); `AddElem(name)` (made, appended and returned), `AddChild`,
  `InsertChild(i, n)`, `RemoveAt`, `Detach`, `AppendText`, `AppendXml(s)` and
  `InsertXml(i, s)` (content in XML text, read in the scope of the element,
  its namespace declarations included); `OuterXml`, `InnerXml`; `Offset` and
  `ByteLength` in the text it was read from (`Offset` is -1 for a node read
  from an entity's text). `TXmlDoc`: `Root`,
  `Count`/`Item(i)` for the top level (the declaration, comments, the
  DOCTYPE and the white space between them), `CreateElement`, `CreateText`,
  `CreateCData`, `CreateComment`, `CreatePI`, `AddTop`, `Xml`, and the
  declaration's `Encoding`, `Standalone` and `Version`. A node made with
  `CreateElement('r:id')` gets its namespace from the prefixes in scope
  where it is put. A node has one parent; `Detach` it to move it. An edit
  that cannot be made (a name that is no name, a second root, a node put
  inside itself) raises `EXmlError` with `Offset` -1.
- **The pull reader.** `TXmlReader.Create(text)` and `Next(tok)` give the
  tokens one at a time (`xtStart` with `Attrs`, `Trail` and the places of
  its bytes, `xtEnd` (a tag `<a/>` gives both, the end with `Synth`),
  `xtText`, `xtCData`, `xtComment`, `xtPI`, `xtDecl`, `xtDoctype`),
  checking the document as it goes, so a part of any size is read in memory
  that grows with its depth and its longest token. `SkipElement`,
  `OpenCount`, `LineColumn`, and the options `Namespaces`, `MaxDepth`
  (10,000) and `MaxExpansion`. `TXmlReader.CreateFragment(text)` with
  `Bind(prefix, uri)` reads content, as `AppendXml` does.
  `Resolver` (1.2.327, P477) is a `function(const PublicId, SystemId: string):
  string` the program gives to read an external parsed entity: it is asked
  once for each entity that is referred to, with the identifiers the
  DOCTYPE wrote (the public one with its white space made single spaces),
  and returns the bytes; where they are, relative to what and whether they
  may be read at all is the program's to say, and an exception refuses the
  entity and the read with it. The bytes are taken as an external parsed
  entity: a byte order mark skipped, UTF-16 and, when the text declaration
  says so, ISO-8859-1 turned into UTF-8, the text declaration read and left
  out, and the rest entered as the text of an internal entity that holds
  markup is, with the same limits. `XmlParseWith(text, resolver,
  namespaces)` reads a document with one. With no resolver, the default, a
  reference to an external entity is refused as before. `LoadSubset`
  (1.2.329, P511), false by default, makes the reader ask the resolver also
  for the external subset the DOCTYPE names, after the internal subset
  (whose declarations bind first), and for the external parameter entities:
  their text is read as declarations (XML 1.0 4.4.8), a parameter entity
  reference may stand inside a declaration and in an entity value there,
  the conditional sections `<![INCLUDE[` and `<![IGNORE[` are read, a
  system identifier met in the text of an entity is relative to that
  entity's (the resolver is given it joined, the document's own being
  the program's to place), and in a standalone document what is declared
  there is not used (WFC Entity Declared). `XmlParseDtd(text, resolver,
  namespaces)` reads a document with it set. `scripts/xmlconf.py --dtd`
  runs the W3C suite so: all 1,494 cases but one of the Second Edition's
  are as the suite says, and [`testdata/xmlcorpus`](https://github.com/garacil/paslang/blob/main/testdata/xmlcorpus.paslang) has expat read the
  parameter entities of its documents too.
  On a 91 MB sheet the reader takes 1.7 times less than Go's
  `xml.Decoder.Token` (`scripts/bench/b37xml`).
- **The writer.** `TXmlWriter`: `Decl`, `Start(name)`, `Attr(name, value)`,
  `Text`, `CData`, `Comment`, `ProcInst`, `Raw`, `Element(name, text)`,
  `EndElement` and `Output`; an element with nothing in it is `<a/>`,
  `Indent` puts each element on a line of its own where no text has been
  written, and `Raw` XML and text suppress the indentation of their parent.
  `XmlEscapeText`, `XmlEscapeAttr`, `XmlIsName` and `XmlIsNCName` stand
  alone.
- **Routines.** A document that is not edited may be read by any number of
  routines at once; an edit needs one routine that owns the tree, as a map
  written does. A reader belongs to the routine that uses it.

`uses pasflate` reads and writes DEFLATE (RFC 1951), zlib (RFC 1950) and
gzip (RFC 1952) streams, and `uses paszip` ZIP archives (PKWARE's APPNOTE
6.3.10), in paslang (1.1.264, P427). They are made for a workbook or a
package taken apart, one part edited and the file written back with every
other part as it was, and they are checked against zlib and Go on 1,893
streams read whole and in pieces ([`testdata/flate`](https://github.com/garacil/paslang/blob/main/testdata/flate.paslang)), a writer of
twelve shapes of data at the eleven levels, round trip and byte for byte
against Go's compress/flate ([`testdata/flatec`](https://github.com/garacil/paslang/blob/main/testdata/flatec.paslang), [`scripts/flate_gocheck.py`](https://github.com/garacil/paslang/blob/main/scripts/flate_gocheck.py);
its output read by zlib, gzip and Go through [`scripts/flate_verify.py`](https://github.com/garacil/paslang/blob/main/scripts/flate_verify.py)) and
189 archives against Python's zipfile and Go's archive/zip ([`testdata/zip`](https://github.com/garacil/paslang/blob/main/testdata/zip.paslang)).

```pascal
Text := ZlibDecode(Bytes);                 { EFlateError (Offset, Message) when the stream is wrong }
Bytes := GzipEncode(Text, 6);              { levels 0 (stored) to 9; -1 is 6, -2 codes the bytes alone }
z := TInflater.Create(flGzip);             { or flRaw, flZlib }
z.MaxOutput := 64 shl 20;                  { more than this is an error, before it is made }
while Read(piece) do begin z.Feed(piece); Out := Out + z.Take; end;
Out := Out + z.Finish;                     { raises if the stream has not ended }
r := TZipReader.Create(Archive);
i := r.Find('xl/worksheets/sheet1.xml');   { -1 when absent }
Sheet := r.Extract(i);                     { inflated, its size and CRC-32 checked }
w := TZipWriter.Create;
for k := 0 to r.Count - 1 do
  if k = i then w.Add(r.Entry(k).Name, NewSheet)
  else w.AddRaw(r.Entry(k), r.Raw(k));     { the entry as it was: bytes, method, CRC, times }
Archive := w.Finish;
```
- **Streams.** `TInflater.Create(kind)` with `Feed(s)`, `Take` (the output
  made so far), `Done`, `Finish`, `Unused` (the input after the stream),
  `Consumed`, `Total`, `MaxOutput` (0 is no limit) and, for gzip,
  `Multistream` (on: a file of several members is read on, as gzip(1) does)
  and the header's `HeaderName`, `HeaderComment`, `HeaderMTime`,
  `HeaderOS`, `HeaderExtra`. A piece may end anywhere, even inside a
  symbol. `FlateInflate(s, start, used)`, `ZlibDecode(s)` and
  `GzipDecode(s)` do it in one call. `TDeflater.Create(kind, level)` with
  `Feed`, `Take`, `Flush` (ends the block so what was fed can be read;
  zlib's Z_SYNC_FLUSH) and `Finish`, and the gzip header's name, comment
  and time; `FlateDeflate`, `ZlibEncode`, `GzipEncode` in one call. The
  writer is the compressor of Go's `compress/flate` (1.2.355, P449): at
  every level, -2 (the bytes coded alone) and 0 to 9, it writes the bytes
  that package writes, for one write and for pieces with flushes between
  ([`scripts/flate_gocheck.py`](https://github.com/garacil/paslang/blob/main/scripts/flate_gocheck.py) compares them with Go's; levels 1 to 6 are
  Go's fast encoders and 7 to 9 its lazy matching on hash chains), 1 %
  more than zlib's streams on large data at level 6 and up to 14 % more
  on a file of a few kilobytes; what it writes is deterministic, the same
  bytes on both machines. Its memory follows its input: a stream of a few
  hundred bytes holds 4 KB. Refused: a preset dictionary, a method that
  is not deflate, a reserved flag, a bad checksum or length, a code table
  that is not a prefix code, a distance before the start. An error says the
  byte of the input it was found at.
- **Archives.** `TZipReader.Create(bytes)`: `Count`, `Entry(i)` (a
  `TZipEntry`: `Name`, `Comment`, `Method` 0 stored or 8 deflated, `Flags`,
  `DosTime`, `DosDate`, `Crc`, `CompSize`, `Size`, `ExternalAttr`, `Extra`,
  `LocalExtra`, `HeaderOffset`), `Find(name)`, `Extract(i)`, `Raw(i)`,
  `IsDir(i)`, `Comment`, `MaxEntrySize`. The directory is what is read, as
  Go does, so an archive written to a stream (sizes after the data) and one
  with bytes in front of it (a self-extractor) read. **Refused**, with
  `EZipError`: ZIP64, encryption, a method other than stored and deflated,
  a wrong signature, size, CRC or offset. `TZipWriter`: `Add(name, data)`
  (deflated at `Level`, stored when that is not smaller, the UTF-8 flag
  when the name needs it), `AddRaw(entry, raw)`, `Replace(entry, data)` (an
  entry of another archive with new data: name, times, flags, attributes and
  extra fields as it had them), `Comment`, `DosDate` and
  `DosTime` (1980-01-01 00:00 unless set, so an archive is the same each
  time), `Finish`; the local headers hold the sizes, no descriptors.
  `ZipDosFromUnix(secs, date, time)`, `ZipUnixFromDos(date, time)` (UTC, as
  Go reads them) and `ZipNameIsSafe(name)` (no `..`, not absolute, no drive,
  no NUL) stand alone.
- **Speed.** On an 11 MB worksheet inflate takes 18 ms against zlib's 30
  and Go's 40; deflate at level 6 takes 56 ms against zlib's 105 and Go's
  48 (it took 190 before P449), and a gzip file of 2 KB from a new writer
  135 us against Go's 290, since the writer holds only what its input
  needs. What is left of the gap to Go is the compiler's spills in the
  loops of the encoders (P546). [`scripts/bench/b39flate`](https://github.com/garacil/paslang/blob/main/scripts/bench/b39flate.paslang) measures all
  three.
- **Routines.** A reader or a writer belongs to the routine that uses it;
  any number of routines may each have one, and an archive's bytes may be
  read by any number of readers at once.

`uses pasxlsx` fills XLSX workbooks (1.1.265, P436): a book is opened from
its bytes, cells are read and written, and the book is saved with everything
that was not written exactly as it was. It is made for a template that a
service fills each day: the sheets, styles, hidden sheets, validations,
merged cells, defined names, document properties and the archive's other
entries are the template's own, byte for byte, and Excel and LibreOffice
open the result. It is checked on two templates written by
[`scripts/xlsx_make.py`](https://github.com/garacil/paslang/blob/main/scripts/xlsx_make.py) (one laid out as Excel writes a file, one
pretty-printed, in the 1904 date system, with cells that have no `r`)
by [`testdata/xlsx`](https://github.com/garacil/paslang/blob/main/testdata/xlsx.paslang), which shows every changed part and checks that every
other entry is the entry it was (its compressed bytes, CRC-32, times and
attributes), and by [`scripts/xlsx_verify.py`](https://github.com/garacil/paslang/blob/main/scripts/xlsx_verify.py), which has openpyxl and
LibreOffice read what is saved; nine workbooks that other programs wrote
(an options model, budgets, a calendar, a tracker, a pipeline, forecasts and
two valuation models of up to 16 sheets) were filled and read the same way.

```pascal
b := TXlsxBook.Open(Template);           { EXlsxError: not a workbook, a part missing }
s := b.SheetByName('Datos');             { nil when there is none; the name is compared without case }
s.SetText('A2', '007');                  { an inline string: zeros, spaces and codes stay as written }
s.SetNumber('B2', '1234.50');            { the number as its text; SetInteger, SetBool }
s.SetDate('C2', 2024, 10, 24);           { days since the book's epoch; the cell wants a date style }
s.SetFormula('D2', 'B2*2');
s.SetStyle('E2', 4);  s.Blank('F2');     { a style index of the template's; a cell emptied keeps its style }
x := s.GetText('A1');                    { a shared or inline string resolved, a number as stored }
Out := b.Save;                           { the workbook as an archive }
```
- **What a write does.** The cell element is changed where it is: its
  `r` and style `s` stay, its type is set (`inlineStr` for text, none for a
  number, `b`), its old value and formula go, its value metadata (`vm`,
  `cm`) goes. A cell that is not there is added in the row, in its column's
  place, and the row's `spans` widens if it must; a row that is not there is
  added in its place among the rows; the sheet's `dimension` takes in the
  cells added. White space between the cells, the order of attributes, the
  cells and rows around are kept (the sheet is read and written by pasxml).
  A text with a space at either end or a line end is written
  `xml:space="preserve"`; characters XML does not allow become U+FFFD. The
  shared strings table is not touched unless a text is written as a shared
  string or a cell that was one is written over (see the next point).
- **Shared strings (1.1.268, P454).** `SetSharedText(ref, s)` writes the cell
  as a shared string, `t="s"`, the form Vodafone's lots have, and `b.TextAsShared := True`
  makes `SetText` do it. The text goes at the end of `xl/sharedStrings.xml` as
  `<si><t xml:space="preserve">text</t></si>`, the existing items and their indices are
  kept, an item that is only that text (no runs) is used again when the text is equal
  (the item with runs is never taken), and a book with no table gets the part, its
  relationship and its content type. When the book is saved with the table touched,
  `count` is the number of cells of the book that are shared strings, counted again
  (a file whose own count was wrong comes out right), and `uniqueCount` the number
  of items; a cell that was a shared string and is written over is no longer
  counted. `CopyRowAttrs(from, to)` gives row `to` (made if need be) the `ht`,
  `customHeight`, `s` and `customFormat` of row `from`, False when `from` has no
  record: a row made for a template that had none is a bare `<row r="n">`.
  [`testdata/xlsxsst`](https://github.com/garacil/paslang/blob/main/testdata/xlsxsst.paslang) checks it on both templates and on 2,000 references to 500
  texts, and [`scripts/xlsx_sst_verify.py`](https://github.com/garacil/paslang/blob/main/scripts/xlsx_sst_verify.py) has openpyxl and LibreOffice read the books.
- **Formulas.** Writing a formula, or writing over one, drops the
  calculation chain (`xl/calcChain.xml`, its relationship and its content
  type), which an application builds again, and sets `fullCalcOnLoad` in
  the workbook so Excel calculates every formula when it opens the file.
  The values other formulas had stay until then: LibreOffice by default
  does not recalculate a file it did not write, so a formula that depends
  on a cell written keeps its old value there.
  `RecalcOnLoad` sets the flag without a formula.
- **Reading.** `Sheet(i)`, `SheetCount`, `Name`, `State` (visible, hidden,
  veryHidden), `Path`; `GetText`, `CellType` (`s`, `inlineStr`, `str`, `b`,
  `e`, `n`), `HasCell`, `HasFormula`, `Formula`, `StyleOf`, `LastRow`,
  `LastColumn`; `SharedString(i)`, `SharedCount` (the text of a rich string
  is its runs', a phonetic run is left out); `Date1904`. The workbook is
  found through the package's relationships, as the Open Packaging
  Conventions say, so a sheet at any path or an absolute target is found.
- **Numbers and dates (1.2.371, P563).** `GetNumber(ref, out v)` is the
  number of a numeric cell (no `t`, or `t="n"`): `False` for text, a
  Boolean, an error, a cell that is not there or a value that is not a
  finite number. `GetDate(ref, out y, m, d)`, `GetDateTime(ref, out y, m,
  d, h, mi, s)`, `DateText(ref)` (`YYYY-MM-DD`) and `DateTimeText(ref)`
  (`YYYY-MM-DD HH:MM:SS`) read the date a cell holds: a numeric cell as a
  serial of the book's date system (ECMA-376 Part 1, 18.17.4.1 and
  L.2.16.9.1): in the 1900 system the days of Excel's compatibility count,
  where 1 is 1 January 1900 and 60 the 29 February 1900 that never was,
  the count `SetDate` writes (the standard's own 1900 base, 30 December
  1899 as 0, differs from it only before 1 March 1900); with `Date1904`,
  the days since 1 January 1904; the fraction of the day is the time,
  rounded to the second; or a
  `t="d"` cell as the ISO 8601 text it has (`2024-10-24`,
  `2024-10-24T13:45:30`; a fraction of a second is dropped, a `Z` or an
  offset is read and left alone). `False`, and `''`, for a cell that is
  neither, for a serial below 0, for 60 in the 1900 system and for a day
  past 9999-12-31. A date is not told from a number by its style, so any
  number reads as a date when asked. `XlsxSerialToDate(serial, date1904,
  out y, m, d, h, mi, s)` and `XlsxParseIsoDate(text, out y, m, d, h, mi,
  s)` are the same from the values. `testdata/xlsxdate` reads both
  templates and is checked line by line against Python's `datetime` by
  [`scripts/xlsxdate_check.py`](https://github.com/garacil/paslang/blob/main/scripts/xlsxdate_check.py).
- **The package.** `HasPart`, `ReadPart(name)` and `SetPart(name, data)`
  reach any part (a part set is written in its place in the archive with the
  times and attributes it had, or added at the end). `XlsxParseRef`,
  `XlsxColumnName` and `XlsxCellRef` turn `A1` into column and row and back
  (columns up to XFD, rows up to 1048576).
- **Left out.** A table (`xl/tables`) is not widened when cells are written
  below it; a chart sheet is not a sheet to write to; adding a sheet is not
  done; a cell's rich text cannot be written (inline strings are plain).
- **Routines.** A book belongs to the routine that edits it.

`uses paspdf` reads PDF files (1.2.313, P476): their objects, their pages and
the text on them. It was asked for by the portal, to look into a customer's
invoice for a phone number. The file is held in a string, as the other readers
of this chapter take theirs, and what comes out is UTF-8.

```pascal
d := TPdfDoc.Create(Data);         { EPdfError: not a PDF, encrypted, no catalog }
n := d.PageCount;                  { the pages of the page tree }
t := d.PageText(0);                { page 1 in lines, from the top down, each left to right }
r := d.PageTextRaw(0);             { the same in the order the content stream shows it }
all := d.Text;                     { every page, a form feed after each }
p := d.Info('Producer');           { the document information, as UTF-8 }
s := PdfText(Data);                { one call for the text of a file }
for i := 0 to d.WarningCount - 1 do WriteLn(d.WarningAt(i));   { what was read round }
```
- **What it reads.** The cross-reference tables and streams of ISO 32000-1 7.5
  (a table, a stream, a hybrid of both, any number of incremental updates), the
  object streams of PDF 1.5, the filters of 7.4 (Flate and LZW with their TIFF
  and PNG predictors, ASCII85, ASCIIHex, RunLength) and the page tree with the
  Resources the pages inherit. A page's content streams are read as 7.8 and 9.4
  have them: `Tj TJ ' "` and the operators that move the text (`Td TD Tm T*`), the
  text state (`Tc Tw Tz TL Tf Tr Ts`), `q Q cm`, form XObjects (`Do`, with their
  matrix and their own resources) and inline images (left out). Whatever
  an operator needs and does not have is left alone.
- **Fonts.** A simple font by its Encoding (WinAnsi, MacRoman, Standard) and the
  Differences array, whose glyph names are read through the Adobe Glyph List
  (`uniXXXX`, `uXXXXXX`, `f_i`, `A.sc` as the specification of the list reads
  them); a Type0 font by Identity-H and -V, by the Unicode CMaps (UCS2, UTF16)
  and by an embedded CMap with its code space (one and two bytes together). The
  font's ToUnicode map wins where there is one: bfchar and bfrange, with the
  array form, surrogate pairs and a target of several characters. The widths of
  Widths and W (and DW) place the strings, so the spaces between them are found.
  The 14 standard fonts need no Widths array and have Adobe's widths without one
  (1.2.330, P495), by the glyph's name where a Differences array names it; with no
  Encoding they are in StandardEncoding, and Symbol and ZapfDingbats in their own
  built-in encodings (the Greek letters and the dingbats, as the AFM files have
  them; an Encoding the file names is honoured, as pdftotext honours it).
  A TrueType font program in the file (FontFile2, or an OpenType FontFile3) says
  what its glyphs are when the file does not (1.2.331, P512): a Type0 font whose
  descendant is a CIDFontType2, with no ToUnicode map, gives each CID's glyph (by
  the CIDToGIDMap, Identity if none) the character the font's Unicode subtables
  map to it, else the Adobe Glyph List's reading of its name in the `post` table;
  a symbolic simple font that names no encoding is read by its (3,0) or (1,0)
  subtable as ISO 32000-1 9.6.6.4 asks, and then the same way. `uses pasfonttt`
  gives the reader of those tables, `TTrueType.Create(Data)`: `Valid`,
  `NumGlyphs`, the subtables of `cmap` (formats 0, 4, 6, 12) with `CmapGlyph`,
  `GlyphOfCode`, `GlyphUnicode` (the inverse of the Unicode subtables, the best
  first, the lowest code where several map to one glyph) and `GlyphName` (`post`
  formats 1 and 2); a damaged font gives nothing and is never a fault.
  A CFF program (FontFile3 with Subtype Type1C or CIDFontType0C, or the CFF table
  of an OpenType font) and a Type 1 program (FontFile) say what their glyphs are
  in the same way (1.2.332, P513): a simple font that names no base encoding is
  read by the program's own encoding (a CFF's, with its charset's names and its
  strings; a Type 1's `/Encoding`, whose clear text is all that is read), with
  Differences over it; a CIDFontType0 gets the glyph its CID selects by the CFF's
  charset (the CID itself where the CFF is not CID-keyed) and then the character
  of the OpenType wrapper's cmap, else the glyph's name. `uses pasfontcff` gives
  `TCffFont` (`Valid`, `IsCID`, `NumGlyphs`, `GlyphName`, `GlyphOfCode`,
  `CidOfGlyph`, `GlyphOfCid`) and `TType1Font` (`HasEncoding`, `IsStandard`,
  `CodeName`); a damaged program gives nothing and is never a fault.
  A code the font's encoding does not define is read as pdftotext reads it (1.2.334,
  P517): a font with no Encoding and nothing else to say what its codes are (a
  TrueType subset with the symbolic flag, as Ghostscript writes them) is read as
  WinAnsi, so the codes 0x80 to 0x9F are the Windows characters and never the
  control characters of Latin-1; MacRomanEncoding has the fifteen signs of Mac OS
  Roman that the table of the specification lacks (the not-equal sign, infinity,
  the integral and others); the codes StandardEncoding leaves undefined give
  nothing; StandardEncoding named by a TrueType font is read as if it were not.
  The ligatures of the Alphabetic Presentation Forms (U+FB00 to U+FB06) and the
  private-use fi and fl (U+F001, U+F002) are written as their letters. A Type0
  font with no map gives U+FFFD for each code, and `WarningAt` says which font.
- **Text.** `PageText` puts a space between two strings of a line when the gap is
  wider than 0.15 of the font's size, and inside a TJ array where an adjustment
  is 180 thousandths or more; a line is the strings whose baselines are within
  0.4 of the smaller size; where every string of a line is one glyph (letter-spaced
  text, which Chromium writes a Tj to a glyph) or every piece of a TJ array is, the
  least gap of the line is the spacing of the letters and a space is a gap more than
  1.3 times it, at least 0.15 of the size and at most 0.4 of it, as pdftotext reads it
  (1.2.336, P518); no space is put after a space. Text drawn invisible (mode 3, the layer an OCR program
  adds to a scan) is text. A string shown a second time in its place, which is how
  a face with no bold is faked and a title is given a shadow (1.2.333, P514), is read
  once: the same font, size (to an eighth of a point) and bytes, starting within a
  tenth of the size along the line and a fifth across it of one already read on the
  page, the numbers pdftotext leaves it by; a string moved further, or in another
  font or size, or with other bytes, is read, and so is vertical writing. A marked-content sequence tagged
  Span with an ActualText entry (1.2.335, P516), which is how a producer says what a
  ligature, a hyphen or a glyph its font has no Unicode for stands for, is read as
  that text, once, where the sequence begins, in place of its glyphs: the outermost
  of nested sequences counts, the entry may be in the Properties of the resources, a
  UTF-16BE or PDFDocEncoding string is decoded and the language escape sequences left
  out, and a form or a page keeps to itself the sequences it began. The text of the annotations
  of a page comes after its own (1.2.338, P521), where pdftotext reads it: the normal
  appearance of each one that is shown (not those flagged Hidden or NoView) is drawn
  into the box of its Rect as 12.5.5 asks, a form field's value, a stamp, a free text
  note; of a checkbox the state /AS names, else Off, else the first; a text or
  choice field that has no appearance gives its value (a list box its options, a
  password a star for each character), its entries inherited from its parents.
  Rotated text comes after the lines, in the order of the
  stream. A run of text ends where its last glyph does (1.2.339, P522): the number
  that closes a TJ array moves the pen and is not part of the run, so a layout
  program that sets each letter of a turned line by itself and takes the last glyph
  back as far as it advanced (QuarkXPress 8.5 does) keeps that letter in its line;
  a run with no length, a glyph with no width, goes the way its text is set. What
  is not read: images and scans (there is no recognition), and
  a font program that says nothing: a CID-keyed CFF with no cmap (a bare CIDFontType0C) has no names to give,
  a TrueType subset that kept no cmap and no names (the CID subsets of cairo) has none, and a symbolic
  font whose subset has nothing but the codes (LibreOffice's) is only its codes; they give U+FFFD, or the
  guess of the Windows characters for a simple font (P517).
- **Encryption (1.2.315, P494).** A file with the standard security handler is read
  when the empty password opens it, which is how the encrypted files that readers
  open without asking are protected (an owner password forbids copying or
  printing): RC4 with a key of 40 to 128 bits (R2, R3), AES-128 (R4, V4's crypt
  filters) and AES-256 (R5 and R6, V5), with the metadata clear or not, a Crypt
  filter that names Identity, and the objects held in object streams. `Encrypted`
  says the file was; the strings of its objects (`Info('Producer')`) and its streams
  are read as they are in a file that is not. A file that needs the user's password,
  a handler that is not the standard one and a V or R that is not listed are an
  EPdfError that says so; the owner password is not tried (it gives the same key).
  The key and the ciphers are `paspdfcrypt`: Algorithms 1 and 2 and the checks of U
  of ISO 32000-1 7.6, and for R5 and R6 the file key of Adobe's extension levels 3
  and 8 (SHA-256, or the hardened hash of Algorithm 2.B for R6), RC4 and AES-CBC with
  PKCS #5 padding. [`testdata/pdfenc`](https://github.com/garacil/paslang/blob/main/testdata/pdfenc.paslang) reads 11 files that qpdf wrote from two of
  [`testdata/pdfreal`](https://github.com/garacil/paslang/tree/main/testdata/pdfreal) (RC4 of 40 and 128 bits, AES-128, AES-256 of R5 and R6, metadata
  clear, object streams) and finds the original's text and information in each,
  refuses the two that need a password, then bends each file 12 times; every stream of
  all of them (and of the same encryptions of 963 pages of a manual) is what
  `qpdf --json` gives; the standard itself, which is R3 with RC4 of 128 bits, reads as
  its decrypted copy does. A form that is encrypted can be read, not edited
  (`paspdfform`: what it wrote would have to be encrypted).
- **Damage.** A file with no `startxref`, a table that points to the wrong places
  (junk in front, an edit that moved the objects), a trailer that lost its Root,
  false stream lengths, a missing `endstream` or `endobj`, a Flate stream cut short
  or with a bad checksum or with no zlib header, is read as far as it can be: the
  table is rebuilt by looking for `N G obj` in the file and the catalog by its
  type. Each repair is a warning.
- **Limits.** Objects nest 100 deep, pages 64, forms 12, the graphics state 256;
  a file has at most 4,000,000 objects; a decoded stream is at most `MaxStreamSize`
  (128 MiB) and the object streams together 512 MiB; a page gives at most
  3,000,000 strings; a page reads at most `PageWorkLimit` bytes of content stream (a
  form counted each time it is drawn: 100 MB) and a document `DocWorkLimit` (1 GB),
  and what is past them is left out with a warning (1.2.337, P520). Whatever the
  bytes, `TPdfDoc.Create` and the readings raise
  EPdfError or return; the reader writes nothing, runs nothing the file holds
  (JavaScript, actions) and reads nothing but the string it was given.
- **Routines.** A TPdfDoc caches its objects, fonts and decoded object streams
  without a lock: it belongs to the routine that uses it, and any number of
  routines may each have one.
- **Checked.** [`testdata/pdftext`](https://github.com/garacil/paslang/blob/main/testdata/pdftext.paslang) reads 64 files and gives their text: 58 made
  byte by byte by [`scripts/gen_pdf_tests.py`](https://github.com/garacil/paslang/blob/main/scripts/gen_pdf_tests.py) (every filter, both kinds of table and
  object streams, a hybrid file, an update, the encodings, ToUnicode maps, Type0
  fonts with mixed code lengths, forms, an inline image that holds `EI`, the page
  tree with a loop, sixteen kinds of damage, an encrypted file, a file that is
  no PDF), and six that cairo, Skia (Edge), LibreOffice, Ghostscript, groff and
  librsvg wrote from invented text; `qpdf --check` accepts the valid ones and
  `pdftotext` gives the same words (`--verify`). Then every file is bent 12 times
  (cut, a piece taken out, bytes changed, a piece copied over, bits flipped, junk
  in front) by a fixed generator and read again: 756 files, 595 read and 161
  refused, none anything else; 37,800 more of another seed, and 6,300 on the
  collector's stress (`PASLANG_GCSTRESS=3`, verify and poison), gave the same
  result. Against pdftotext's words on the first pages of six public manuals
  (about 230,000 words) 98.9 to 99.7 % agree.
  A whole manual of 963 pages (2.6 MB of text) takes 0.83 s, pdftotext -raw 2.2 s;
  the 5,364 pages of the Intel manual take 2.4 s against 5.6 s. Go has no PDF reader
  in its library, so there is no pair against Go yet (P496).

`uses paspdfform` fills the forms of PDF files and lays text over their pages
(1.2.314, P437). It is the other half of what the portal asked for: the
customer's form comes in, its fields are filled, a line of text goes where
the page has no field, and the file goes out, as the original with the changes
added at its end (an incremental update, ISO 32000-1 7.5.6), so that every byte
of the original is where it was and a signature that covers it stays valid.

```pascal
e := TPdfEditor.Create(Data);                  { EPdfError: not a PDF, encrypted }
f := e.FindField('person.first');              { the fully qualified name; nil when there is none }
e.SetText(f, 'Ana García');                    { a text field or a combo box, UTF-8 }
e.SetChecked(e.FindField('agree'), True);      { a check box }
e.SetState(e.FindField('plan'), 'plus');       { a radio button field: a state, or an Opt value }
e.SetChoice(e.FindField('city'), 'Valencia');  { a choice field: an item, its label or its export value }
e.DrawText(0, 72, 760, 'Ref 2026-0042', 'Helvetica', 11, 0, 0, 0, taLeft);   { page 1, 72 from the left, 760 up }
Out := e.Save;                                 { EPdfFormError: refused, with the reason }
```
- **Fields.** `FieldCount`, `Field(i)` and `FindField` give the fields of the AcroForm
  with their kind (`ftText`, `ftCheck`, `ftRadio`, `ftPush`, `ftCombo`, `ftList`,
  `ftSignature`), flags and widgets; `FieldValue` reads a value (a button's state
  name, `Off` when it is off), `IsChecked`, `OptionCount`, `OptionExport`,
  `OptionLabel`, `StateCount` and `StateName` read what a button or a choice has.
  A text is written as the file wants it (PDFDocEncoding when it fits, UTF-16BE
  when it does not), a rich text value is removed, a password field is refused,
  a value that is not an item of a list (or of a combo box that cannot be
  edited) is refused, a radio button's state that no widget has is refused.
- **Appearances.** Each widget of a field gets its appearance made again, as
  12.7.3.3 says: the font, its size and the colour from the default appearance
  DA (the field's, an ancestor's or the AcroForm's), a size of 0 fitted to the
  widget (the height, the width, at most 12 points, at least 4), the alignment
  Q, a Multiline field wrapped to the width (line breaks kept), a Comb field
  divided into MaxLen cells, the text cut to MaxLen, the background and border
  of MK and BS drawn if the widget had no appearance and kept if it had one (only the
  part between `/Tx BMC` and `EMC` is replaced). A list box shows its items
  with the selected one marked, a check box or a radio button that has no
  appearance is given ZapfDingbats' check mark or circle. The widths are those of
  the Widths array of the font, or, for the 14 standard fonts, Adobe's
  (`paspdfafm`, written by [`scripts/gen_pdfafm.py`](https://github.com/garacil/paslang/blob/main/scripts/gen_pdfafm.py) from the AFM files and
  compared with Ghostscript's fonts: 6,856 widths, no difference). What a
  font does not have is left out. A widget whose appearance cannot be made
  (a font that is not simple, one that cannot be measured, a rotated widget, no
  default appearance) keeps its value and the AcroForm gets `NeedAppearances`,
  which asks a viewer to make it; `NeedAppearances := True` asks it for all.
- **Text over a page.** `DrawText(Page, X, Y, Text, Font, Size, R, G, B, Align)` puts
  a line in Helvetica, Times, Courier (with Bold and Oblique or Italic) or their
  names Arial, Times New Roman and Courier New, in WinAnsiEncoding, with the
  colour and `taLeft`, `taCenter` or `taRight` of the point; `TextWidth` measures it.
  The page's content is wrapped in `q` and `Q` once, so that a graphics state
  it leaves (a scale, a colour) does not move the new text, the new content is
  the last of its `Contents`, and the font is added to the resources the page
  has (or inherits, which are written into the page).
- **The file.** `Save` appends the changed objects (the field and widget
  dictionaries, the AcroForm or the catalog when it holds the AcroForm itself,
  the pages that were written on) and the new ones (appearances, fonts, the
  content), then a cross-reference section of the file's own kind (a table, or a
  stream when the file's is one) with `Prev` to the one before. A file that
  was linearized, that has object streams or a hybrid table, that ends with
  other bytes or no end of line, is updated the same way. A file whose table
  had to be rebuilt is refused (an update would point back to a table that is
  not there), and an encrypted one is read but not edited (what it wrote would
  have to be encrypted). `DropXfa := True` takes the
  XFA entry out of the AcroForm, which a viewer needs to show the fields of a form
  that has both. JavaScript (formatting, calculation) is neither run nor
  removed: the value is written as it is given.
- **Checked.** [`testdata/pdfform`](https://github.com/garacil/paslang/blob/main/testdata/pdfform.paslang) fills 26 forms (23 built by
  [`scripts/gen_pdf_forms.py`](https://github.com/garacil/paslang/blob/main/scripts/gen_pdf_forms.py): text, multiline, comb, right-aligned and
  auto-sized fields, a hierarchy, two widgets of one field on two pages, check
  boxes and radio buttons with and without appearances and with Opt, combo and list
  boxes, a default font with a Differences array over StandardEncoding, inherited DA and Q, an
  AcroForm inside the catalog, resources inherited, contents in an array,
  XFA, passwords, the refusals; and three that qpdf wrote from the first:
  linearized, object streams, QDF), reads each result back (the original's bytes
  first, the values, the text laid over the page found by paspdf) and bends each
  form 8 times: 208 files, none raising anything but EPdfError and EPdfFormError.
  `scripts/gen_pdf_forms.py --verify` has qpdf --check, qpdf's JSON (every value
  and state), Ghostscript's rendering and pdftotext check the files the test writes
  (`testdata/pdfform out DIR`); 3,000 fields are filled in 0.6 s.

`uses httpclient` is an HTTP/1.1 client, and `pasconn`, `pastextproto`, `pashttp`
and `pasurl` are what it is made of (1.1.266, P432): `pasconn` is the connection as an object
(`TNetStream`: `ReadSome` and `WriteAll` with a deadline, TCP or a Unix socket,
`DialTcp`, `DialUnix`, `ReadLineFrom`), `pasurl` reads and writes URLs as Go's `net/url`
does, `pastextproto` reads header blocks as `net/textproto` does (`TMimeFields`,
`MimeReadHeader`; mail uses it too), `pashttp` reads HTTP/1.1 messages as `net/http` and `net/textproto` do,
and `httpclient` sends a request and reads the answer a piece at a time. They
are written for a service that calls other services (the portal calls a JSON
API over HTTPS and fetches files); the connection is TCP, or a Unix socket,
and `uses pastls` gives `https` (`TlsDialer` of `pasconn`, and `TlsUpgrader` for STARTTLS, which the IMAP and
SMTP clients use too; a program that links no TLS unit has an `https` address refused
with a clear error). Each is checked against Go:
[`testdata/url`](https://github.com/garacil/paslang/blob/main/testdata/url.paslang) runs 1,232 strings (RFC 3986's examples, Go's own cases, and
the same with a character put in, changed or taken out) through `Parse`,
`ParseRequestURI`, three `ResolveReference`s and `ParseQuery`, with Go's
answer and its error texts; [`testdata/httpmsg`](https://github.com/garacil/paslang/blob/main/testdata/httpmsg.paslang) reads 2,492 requests and
responses (every framing, each cut short and with a byte changed) whole and
in pieces of 1, 2, 3 and 7 bytes, and gets what `ReadRequest`, `ReadResponse`
and the body read to its end get; [`testdata/httpcli`](https://github.com/garacil/paslang/blob/main/testdata/httpcli.paslang) runs the client against
the project's own server and a scripted one, and
[`scripts/http_client_go.sh`](https://github.com/garacil/paslang/blob/main/scripts/http_client_go.sh) runs the same checks against Go's `net/http` and
diffs what is printed.

```pascal
c := THttpClient.Create;
c.TimeoutMs := 30000;                         { the whole exchange; also ConnectTimeoutMs, ReadTimeoutMs, HeaderTimeoutMs }
f := THttpFields.Create;
f.Add('Authorization', 'Bearer ' + Key);  f.Add('Content-Type', 'application/json');
r := c.Perform('POST', 'http://127.0.0.1:8080/v1/chat', f, Body);
if r.Status = 200 then j := JsonParse(r.ReadAll(1 shl 20));   { EHttpClientError past the limit }
while r.ReadChunk(piece) do ...               { or the body as it arrives: an event stream }
r.Dispose;                                    { not needed after the body was read to its end }
u: TUrl;  UrlParse('http://u:p@h:81/a%20b?q=1#f', u, err);  UrlString(u);  UrlResolve(base, ref);
```
- **The client.** `Get`, `Head`, `Post(url, type, body)` and `Perform(method,
  url, fields, body)` give a `THttpClientResponse` once the head is read:
  `Status`, `StatusLine`, `Proto`, `Fields`, `Url` (after redirects),
  `Redirects`, `ContentLength` (-1 when unknown or decoded), `Uncompressed`,
  and the body by `ReadChunk` (a piece when there is one, False at the end)
  or `ReadAll(max)`; `Trailers` once the body is read. The request is
  written as Go's `Request.Write` writes it: the request line, `Host`,
  `User-Agent`, `Content-Length` (also 0 for POST, PUT and PATCH), the other
  fields in name order, then `Accept-Encoding: gzip` (a gzip body is decoded
  while it is read, as the transport does, and `Content-Encoding` and
  `Content-Length` go; `DisableCompression` leaves it) and `Connection:
  close` when `DisableKeepAlives`. Connections are kept (`MaxIdle` 4,
  `IdleTimeoutMs` 90 s) and used again; a request that finds the kept
  connection closed by the server and got no byte back is made again on a
  new one when it is safe (GET, HEAD, OPTIONS, TRACE, or no body and not
  POST or PATCH). 1xx answers but 101 are passed over. Redirects (301, 302
  and 303 become GET without the body, 307 and 308 keep both; `Location`
  resolved against the URL; at most `MaxRedirects`, 10) are followed unless
  `FollowRedirects` is off; `Authorization`, `Www-Authenticate`, `Cookie` and
  `Cookie2` are dropped when the host is not the old one or a subdomain of
  it; `Referer` is set unless it goes from https to http. `UnixPath` sends
  every request to a Unix socket.
- **Limits and deadlines.** Every wait has a deadline and every size a limit:
  `TimeoutMs` (the whole exchange, body included), `ConnectTimeoutMs`
  (30 s; the name's resolution inside it), `HeaderTimeoutMs`, `ReadTimeoutMs`
  (each wait for bytes), `MaxHeaderBytes` (10 MiB, as Go's transport),
  `MaxBodyBytes`. A routine that waits parks. `EHttpClientError` has `Kind`
  (`ceUrl`, `ceDial`, `ceTimeout`, `ceProtocol`, `ceClosed`, `ceTooLarge`,
  `ceRedirects`, `ceTls`) and `Timeout`.
- **Messages.** `THttpMessageReader.Create(IsRequest, ReqMethod)` is fed with
  `Feed` and says `State` (`msHead`, `msBody`, `msDone`), `Head` (a
  `THttpHead`: method, target, `Url`, `Host`, proto and version, `Status`,
  `StatusLine`, `Fields`, `ConnClose`, `Chunked`, `ContentLength`,
  `BodyKind`), the decoded body by `TakeBody`, `Trailers`, `Unused` and
  `AtEof`. It does no I/O, so a server can use it as the client does. The
  rules are `net/http`'s: the header lines of `textproto.ReadMIMEHeader`
  (continuation lines, the colon, the bytes a name and a value may hold, the
  key made canonical), `Transfer-Encoding` chunked on HTTP/1.1 only, one
  `Content-Length` (several that agree are one), no body for HEAD, 1xx, 204
  and 304, until the connection closes for a response with neither, chunk
  extensions and a trailer, the HTTP/2 preface read as `net/http` reads it;
  the error texts are Go's, and `MaxHeaderBytes` and `MaxHeaders` make an
  `EHttpMsgError` with `TooLarge`. `THttpFields` keeps the lines in their
  order (`Add`, `Put`, `Get`, `ValuesOf`, `Has`, `HasToken`, `Remove`).
  `HttpChunk`, `HttpLastChunk`, `HttpRequestLine` and `HttpStatusLine` write.
- **URLs.** `UrlParse` and `UrlParseRequestURI` give a `TUrl` (scheme, opaque,
  user and password, host with its port, path decoded with `RawPath` when its
  spelling is not the canonical one, query, fragment), `UrlString`,
  `UrlRequestURI`, `UrlEscapedPath`, `UrlHostname`, `UrlPort`,
  `UrlResolve(base, ref)` and `UrlParseRef(base, text)`; the errors are
  Go's (`parse "x": reason`), the IPv6 literal checked as `netip.ParseAddr`
  checks it. `UrlEscape(s, mode)` and `UrlUnescape(s, mode, r, err)` with the
  seven modes of Go's `shouldEscape`; `TUrlValues` and `UrlParseQuery` are
  `url.Values` and `ParseQuery` (`Encode` sorts the keys). `pascodec` has
  `UrlQueryEscape` and `UrlPathEscape` for whole strings.
- **Cookies (1.2.375, P564).** `c.Jar := TCookieJar.Create` gives the client a
  jar: the `Set-Cookie` fields of every response (the redirects' too) are
  kept and the `Cookie` header of every request is written, unless the
  caller gave one. The jar is RFC 6265 section 5 as Go's
  `net/http/cookiejar` keeps it without a public suffix list: a cookie
  with no `Domain` is the host's alone, one with a `Domain` the host ends
  in goes to that domain and its subdomains (a leading dot ignored, a
  domain of one label, an address other than the host's, a trailing dot
  or a domain the host is not in refused); `Path` is the attribute's or
  the request path's default (5.1.4); `Max-Age` wins over `Expires`, zero
  or below deletes, a date is read as 5.1.1 reads every form servers send
  and an unreadable one is ignored; `Secure` cookies go over https only,
  or to `localhost` and the loopback addresses as Go sends them; a new
  cookie of the same name, domain and path takes the old one's creation
  time; at most 50 for a domain and 3000 in all, the least recently used
  going first (6.1). The header lists the longest paths first, then the
  oldest, as `name=value; name2=value2`, a value with a space or a comma
  or one that came in quotes written in quotes. `SetCookie(url, header)`,
  `SetCookies(url, fields)`, `CookieHeader(url)`, `CookiesFor(url)`,
  `Count`, `Reset`, `All` and `Clock` (Unix seconds, 0 for the real one)
  work the jar by hand; `CookieParse(header, out c)` reads a `Set-Cookie`
  as Go's `http.ParseSetCookie` (a token name, value bytes 0x20 to 0x7E
  but quote, semicolon and backslash, a pair of quotes stripped and
  remembered), `CookieParseDate` the dates, `CookieDefaultPath` the
  default path. [`testdata/cookiejar`](https://github.com/garacil/paslang/blob/main/testdata/cookiejar.paslang) runs the script
  [`testdata/cookiejar.txt`](https://github.com/garacil/paslang/blob/main/testdata/cookiejar.txt) (Go's jar tests adapted: hosts, paths,
  domains, addresses, secure, expiry, every form of header, the order)
  and [`scripts/cookie_oracle.go`](https://github.com/garacil/paslang/blob/main/scripts/cookie_oracle.go) runs it through Go's jar: the same
  headers; [`testdata/cookiehttp`](https://github.com/garacil/paslang/blob/main/testdata/cookiehttp.paslang) logs into a server on the loopback and
  follows the redirect with the cookies.
- **Left out.** Proxies, authentication beyond `HttpBasicAuth`, HTTP/2,
  `Expect: 100-continue`, a request body that is not a string and a public
  suffix list for the jar. `httpserver` still reads requests
  with its own code (P450 moves it onto `pashttp`).
- **Routines.** A client may be used by any number of routines (its pool is
  guarded); a response, a reader and a `TUrlValues` belong to the routine
  that uses them.

`uses pashtml` reads HTML as the HTML Standard of the WHATWG tokenizes it
(1.2.373, P565), for the mail that comes as HTML and the pages a program
scrapes: no tree is built, a program reads the tokens itself.
- **The tokenizer.** `t := THtmlTokenizer.Create(text)` then `while t.Next do`:
  `Kind` is `hkText`, `hkStartTag`, `hkEndTag`, `hkComment` or `hkDoctype`;
  `Name` the tag's name in lower case (or the doctype's); `Data` the text with
  its character references decoded, the comment's data or what follows the
  doctype's name; `Attrs[i].Name` and `.Value` (names in lower case, values
  decoded as in an attribute, a repeated name keeping its first value;
  `Attr(name)`, `HasAttr(name)`, `AttrCount`); `SelfClosing` for `<br/>`;
  `Start` and `Stop` the token's bytes in `Source`, the text with its line
  ends normalized (CR LF and CR become LF, as the standard's input stream).
  The states of 13.2.5 are followed: `<3` and `< a` are text, `</>` is
  nothing, `</3>` and `<!ELEMENT ...>` and `<?xml ...?>` and `<![CDATA[`
  are bogus comments to the first `>`, a comment ends at `-->` or `--!>`
  (`<!-->` and `<!--->` are empty), a doctype at the first `>`, a tag the
  text ends inside is dropped; the contents of `script`, `style`, `xmp`,
  `iframe`, `noembed` and `noframes` are raw text and those of `title` and
  `textarea` escapable raw text, both ending at their own end tag only
  (`</script foo>`, `</SCRIPT >` end it; `</scri` does not), `plaintext`
  runs to the end; a U+0000 is dropped in text and U+FFFD elsewhere.
- **References.** `HtmlUnescape(s)` decodes as in text: the 2231 names of
  the standard with their semicolon (`&nLt;` and `&fjlig;` give two code
  points), the 106 legacy names without it by the longest match (`&notit;`
  is `¬it;`, `&copy2` is `©2`, `&ampx;` is `&x;`), decimal and hex numbers
  with or without the semicolon (`&#65`, `&#x41g` is `Ag`; 0, surrogates
  and what is past U+10FFFF become U+FFFD; `&#x80;` to `&#x9F;` the
  characters Windows-1252 has there; other control characters and
  noncharacters stay, where Python drops them); `&#`, `&#x` with no digit
  and an ampersand that starts no reference stay. `HtmlUnescapeAttr(s)`
  decodes as inside an attribute value: a legacy name without its semicolon
  stays when `=`, a letter or a digit follows it (`&copy=x`, `&notit;`),
  and there is no prefix match. `HtmlEscape(s)` writes `& < > " '` as
  `&amp; &lt; &gt; &#34; &#39;`, Go's `html.EscapeString`. The table is
  written by [`scripts/gen_htmlent.py`](https://github.com/garacil/paslang/blob/main/scripts/gen_htmlent.py) from the list Python ships
  (`html.entities.html5`, the standard's), which make check compares it
  with; Go's table lacks `&nLt;` and `&nGt;`, which its in-place decoder
  cannot hold.
- **The text.** `HtmlToText(s)` is what a reader shows: references decoded;
  `br` and the block elements (`div`, `tr`, `li`, `dd`, `dt`, `section`,
  `article`, `header`, `footer`, `nav`, `aside`, `main`, `form`, `fieldset`,
  `address`, `figure`, `details`, `center`, `tbody`, `thead`, `tfoot`,
  `caption`, `option`, `dl` and the like) as line breaks, a blank line
  around `p`, the headings, `table`, `ul`, `ol`, `blockquote`, `pre` and
  `hr`, never two; a tab between the cells of a row; the contents of
  `script`, `style`, `head` and `template` dropped; white space runs made
  one space and lines trimmed outside `pre`, a no-break space a space; the
  line feed after `<pre>` or `<textarea>` dropped; no line break at either
  end. [`testdata/htmltok`](https://github.com/garacil/paslang/blob/main/testdata/htmltok.paslang) runs the 222 cases of [`testdata/htmltok.txt`](https://github.com/garacil/paslang/blob/main/testdata/htmltok.txt)
  (the standard's own examples, Go's vectors, every state, Outlook's
  conditional comments) and [`scripts/html_oracle.py`](https://github.com/garacil/paslang/blob/main/scripts/html_oracle.py) works them out again
  with Python's `html.parser` and `html.unescape` where the two agree by
  design (193 of them; the other 16 are the standard's alone: a reference to
  a control character, a tag the text ends inside, `plaintext`, a U+0000 in
  a tag).
- **Routines.** A tokenizer belongs to the routine that reads it; the
  functions keep no state.

`uses pasmime`, `uses passmtp` and `uses pasimap` are mail (1.1.267, P433): `pasmime`
reads and writes Internet messages as Go's `mime`, `mime/multipart`, `mime/quotedprintable`
and `net/mail` do (quoted-printable, encoded words, media types with RFC 2231 parameters,
multipart, addresses, dates) and adds what a mail program needs on top, a message read into a tree of
parts and a composer; `passmtp` is `net/smtp` (the same commands, the same replies read the same way, the
same dot writer) with AUTH LOGIN and XOAUTH2 added; `pasimap` is an IMAP4rev1 client. They sit on
`pasconn` (P432), so a connection is TCP and TLS comes from `pastls` (P431) through
`TlsDialer` (SMTPS on 465, IMAPS on 993, `SmtpImplicit`, `ImapImplicit`) and `TlsUpgrader` (STARTTLS on 587 and
143), set when the program uses it; without it a TLS connection is refused with a message and a plain one works (and PLAIN and LOGIN are refused
on a connection that is neither TLS nor to localhost, as Go's PlainAuth refuses). Checked: [`testdata/mime`](https://github.com/garacil/paslang/blob/main/testdata/mime.paslang)
has 2,213 cases (quoted-printable both ways, encoded words, media types, multipart, 653 addresses and lists, 302 dates,
89 messages) with what Go's `mime`, `net/mail` and `mime/multipart` answer, error text included; [`testdata/mailtree`](https://github.com/garacil/paslang/blob/main/testdata/mailtree.paslang)
has 153 messages that Python's `email` package reads and the same tree is read here; [`testdata/mailbuild`](https://github.com/garacil/paslang/blob/main/testdata/mailbuild.paslang) builds 93
messages that [`scripts/mail_build_verify.py`](https://github.com/garacil/paslang/blob/main/scripts/mail_build_verify.py) reads back with `email` (seven bits, CRLF, line lengths, fields,
bodies, files, structure); [`testdata/mailscale`](https://github.com/garacil/paslang/blob/main/testdata/mailscale.paslang) reads a text of 1 MB, a header of 20,000 words, a Content-Type of 20,000 parameters, 5,000 parts and the like in milliseconds; [`testdata/mailtls`](https://github.com/garacil/paslang/blob/main/testdata/mailtls.paslang) checks the TLS hooks with an upgrader of its own; [`testdata/smtp`](https://github.com/garacil/paslang/blob/main/testdata/smtp.paslang) runs 57 scenarios of a scripted server and prints what the server received,
identical to what [`scripts/smtp_client_go.go`](https://github.com/garacil/paslang/blob/main/scripts/smtp_client_go.go) prints for Go's `smtp.SendMail`; [`testdata/imap`](https://github.com/garacil/paslang/blob/main/testdata/imap.paslang) runs 47 scenarios
(the examples of RFC 3501 and what go-imap's server and Python's `imaplib` send and take) against a server of
its own, and [`scripts/imap_python_check.py`](https://github.com/garacil/paslang/blob/main/scripts/imap_python_check.py) reads a mailbox a go-imap server holds with `imaplib` after
this client wrote to it, and the other way.

```pascal
{ read }
if MailParseEntity(raw, e, err) then
begin
  WriteLn(e.HeaderText('Subject'));                         { encoded words decoded }
  t := MailFindText(e, False);                               { the plain text part, nil if none }
  if t <> nil then Body := t.Text(True);                     { in UTF-8, by the charset (True: also windows-1252, ISO-8859-15) }
  Body := MailTextOf(e, True);                               { the same, or the HTML part as text when there is no plain one }
  atts := MailAttachments(e);                                { FileName, MediaType, Body (decoded), ContentId }
end;
MailParseAddressList('"Garc' + ... + '" <g@x.y>, =?UTF-8?Q?Mar=C3=ADa?= <m@x.z>', True, list, err);
MailParseDate('Tue, 10 Jun 2003 04:00:00 +0200', unix, offset, err);

{ compose and send }
b := TMailBuilder.Create;
b.Sender.Name := 'Ana'; b.Sender.Address := 'ana@example.com';
b.AddTo('Bea', 'bea@example.org');  b.AddBcc('', 'audit@example.com');
b.Subject := 'Informe'; b.TextBody := Texto; b.HtmlBody := Pagina;       { alternative when both }
b.Attach('informe.xlsx', '', Datos);  b.AttachInline('logo.png', 'image/png', 'logo1', Png);
b.SetDate(NowUnix, 7200);                                       { NowUnix of pastime }
SmtpSend('smtp.example.com', 587, SmtpStartTls, 'ana', Clave, b, 30000);   { EMimeError for what is refused, ESmtpError }

{ read a mailbox }
c := ImapDial('imap.example.com', 143, ImapStartTls, 30000);
c.Login('ana', Clave);
sel := c.SelectMailbox('INBOX', False);                      { Exists, UidValidity, UidNext, Flags... }
uids := c.UidSearch('UNSEEN SINCE 1-Oct-2026');             { the UIDs, in the server's order }
msgs := c.UidFetch('1:*', '(UID FLAGS RFC822.SIZE ENVELOPE)');  { or '(BODY.PEEK[])' and MailParseEntity(m.Body, ...) }
c.UidStore('12', '+FLAGS', '(\Seen)');  c.UidMove('12', 'Archivo');  c.Logout;
```
- **Messages.** `MailParseEntity` gives a `TMailEntity`: `Header` (`TMimeFields`), `MediaType`, `Params`,
  `Disposition`, `Encoding`, `Body` (the transfer encoding undone: base64 and quoted-printable as mail readers take
  them, bytes that do not belong passed over and `BodyErr` set), `Kid(i)` for a multipart's parts and for the message
  inside a `message/rfc822`, `Text(Extra)`, `FileName` (the disposition's, else the type's `name`, an encoded word
  decoded), `ContentId`, `IsAttachment`, `HeaderText(key)`. `MailFindText(e, Html)` and `MailAttachments(e)` find
  the body and the files. `MailTextOf(e, Extra)` (1.2.374, P566) is the text a reader shows: the first
  text/plain body that is not an attachment as it is, else the first text/html one through `HtmlToText` of
  `pashtml` (blocks as lines, a tab between cells, scripts and styles gone), in UTF-8 by its charset; `''` when
  there is neither. `MailHtmlOf(e, Extra)` is the HTML body alone as text. [`testdata/mailtext`](https://github.com/garacil/paslang/blob/main/testdata/mailtext.paslang) shows a message of
  every shape the portal receives, Outlook's included. The reading is the lenient one a mail reader needs (a message that Go's `ReadMessage`
  refuses is refused here too, the parts of a broken multipart are kept, a part with no Content-Type is text/plain,
  the parts of `multipart/digest` are messages); at most 24 levels and 4,000 parts.
- **Addresses and dates.** `MailParseAddress` and `MailParseAddressList` are `net/mail`'s parser (groups, comments,
  quoted strings, domain literals, encoded words), the error texts Go's; `Extra` adds windows-1252 and ISO-8859-15
  to the three charsets of Go's default decoder, which Spanish mail needs. `MailAddressString` writes a name quoted or
  as encoded words. `MailParseDate` tries mail's 48 layouts as `time.Parse` does (a zone `GMT+3` keeps the
  clock reading as UTC, as Go does) except that the North American names EST to PDT have their offsets (Go knows them
  only when its local zone has them; elsewhere it takes them for UTC); `MailFormatDate` writes the RFC 5322 form.
- **Words and media types.** `MimeEncodeWord`, `MimeDecodeWord`, `MimeDecodeHeader`, `MimeParseMediaType` and
  `MimeParseMediaTypeEx` (Loose: also the RFC 2231 parameters in iso-8859-1, windows-1252 and iso-8859-15, which `MimeParseMediaType` drops as Go does) and `MimeFormatMediaType` (RFC 2231 continuations and encodings), `QpEncode`, `QpDecode` (Go's reader, strict) and
  `MailDecodeQp`, `MailDecodeBase64` (lenient), `MimeReadMultipart`, `MimeWriteMultipart`, `MimeNewBoundary`.
- **The composer.** `TMailBuilder.Build` gives the message with CRLF and seven bits: `text/plain` alone, or
  `multipart/alternative` with the page, `multipart/related` when the page has inline files, `multipart/mixed` with
  the attachments; text parts as 7bit when they are ASCII with lines of at most 998 bytes, else quoted-printable or
  base64, whichever is shorter; files in base64 of 76 columns; names and subject beyond ASCII as encoded words; every
  field folded to 78 where a space allows; a `Message-ID` from random bytes and the sender's domain, a boundary from
  random bytes (both can be set, and are in the tests); no `Date` unless `SetDate` (a submission server adds it);
  `Bcc` is never written, only returned by `Recipients`. A CR or LF in an address, a name, the subject or a
  header, an address with no `@`, a boundary that is not valid: `EMimeError`, nothing is written.
- **SMTP.** `SmtpSendMail(host, port, mode, user, pass, from, rcpts, msg, ms)` is `smtp.SendMail`: EHLO (HELO when it is
  refused), STARTTLS when offered and a TLS unit is linked (`SmtpStartTls` demands it), AUTH when `user` is not empty
  (PLAIN, else LOGIN, else CRAM-MD5), `MAIL FROM` with `BODY=8BITMIME` and `SMTPUTF8` when the server has them,
  `RCPT TO` for each, `DATA` with the text as the dot writer writes it, `QUIT`. `TSmtpClient` has the steps
  (`Hello`, `Extension`, `StartTls`, `AuthPlain`, `AuthLogin`, `AuthCramMd5`, `AuthXOAuth2`, `MailFrom`, `RcptTo`,
  `SendData`, `Verify`, `Reset`, `Noop`, `Quit`, `Disconnect`). An error is an `ESmtpError` with `Code` (the reply's, 0 when
  none) and `Timeout`; its text for a reply is Go's: `550 "no such user"`.
- **IMAP.** `ImapDial(host, port, mode, ms)` reads the greeting; `TImapClient` has `Login`, `AuthenticatePlain`,
  `AuthenticateXOAuth2`, `StartTls`, `ListMailboxes`, `SelectMailbox`, `MailboxStatus`, `UidSearch`, `UidFetch`,
  `FetchRaw`, `UidStore`, `Expunge`, `UidCopy`, `UidMove` (MOVE, else copy, mark and expunge), `AppendMessage` (the
  UID of UIDPLUS or 0), `CreateMailbox`, `DeleteMailbox`, `RenameMailbox`, `Subscribe`, `Unsubscribe`, `CloseMailbox`,
  `Idle(ms)` (True when the server told of a change), `Noop`, `Logout`. Mailbox names are UTF-8 and travel in the
  modified UTF-7 of RFC 3501 5.1.3 (`ImapEncodeMailbox`, `ImapDecodeMailbox`); a string with a CR, LF, NUL or a
  byte past 127 goes as a literal, after the server's `+` or at once with LITERAL+ (or LITERAL- when it is short). A
  response is read by the grammar of section 9: `TImapMessage.Attr('BODYSTRUCTURE')` gives any item as a
  `TImapNode` tree, `ImapParseEnvelope` the envelope (encoded words decoded, groups left out),
  `ImapParseInternalDate` the date; `Body`, `Header` and `BodyText` hold `BODY[]`, `BODY[HEADER]` and `BODY[TEXT]`.
  An error is an `EImapError`: `Kind` is `ImapNo`, `ImapBad` (the server said NO or BAD, `Code` is its response
  code, TRYCREATE and AUTHENTICATIONFAILED among them), `ImapBye`, `ImapIo` or `ImapProtocol` (the bytes were
  not IMAP). A literal is taken up to 1 GiB and a line up to 1 MiB. `Close`, `Select` and `Append` are words of
  the language, so the methods are `Disconnect`, `SelectMailbox` and `AppendMessage` (`CloseMailbox` is CLOSE).

### PostgreSQL with paspostgres

`uses paspostgres` supplies a native PostgreSQL protocol 3.0 client.
Use **one routine per connection**. Keep the entire transaction on
that connection and call `Disconnect` in a `finally` block.
This example takes a prepared password and a trusted CA bundle from
the caller. The two empty values in the first two columns are distinct.

```
var opt: TPgOptions; db: TPgConnection; rows: TPgResult; empty: TPgRow;
begin
  opt := Default(TPgOptions);
  opt.Host := 'db.example.org';
  opt.Port := 5432;
  opt.UserName := 'reader';
  opt.Database := 'catalog';
  opt.ApplicationName := 'catalog-reader';
  opt.UseTls := True;
  opt.RootsPem := caPem;
  db := TPgConnection.Create;
  try
    db.Connect(opt, password, 5000);
    rows := db.Query('BEGIN READ ONLY', empty, 2000);
    rows := db.Query('SELECT $1::text, $2::text, ($3::text[])[2]',
                     [PgNull, PgText(''), PgText('{a,b}')], 2000);
    if rows.RowCount = 1 then
      WriteLn(rows.Rows[0][0].IsNull, ' ', rows.Rows[0][2].Text);
    rows := db.Query('COMMIT', empty, 2000);
  finally
    db.Disconnect;
  end;
end;
```

Set `UnixPath` to the complete Unix socket path to use it in place of
TCP. TCP connections enable keepalive. `UseTls` requires SSLRequest
to succeed and verifies the certificate for `ServerName` or, by
default, `Host`. Specify the name explicitly for a Unix socket.
A failed TLS negotiation closes the connection. For plaintext transport
leave `UseTls` False only when the transport is trusted.

The client supports trust, MD5, SCRAM-SHA-256 and, only when
`AllowCleartext` is True, cleartext password authentication. Prefer
verified TLS and SCRAM. Supply prepared password bytes when Unicode
SASLprep changes them. SCRAM verifies the server signature, accepts
up to one million iterations and does not implement channel binding.
The client retains the password for redacting server diagnostics
until disconnection. See [PostgreSQL SASL authentication](https://www.postgresql.org/docs/18/sasl-authentication.html).

Each `Query` sends one SQL statement with positional text parameters
and unnamed statement and portal names. Parse, Bind, Describe, Execute
and Sync complete in one exchange, including under transaction pooling.
`PgNull` represents SQL NULL. `PgText('')` represents a present empty
string. Pass a PostgreSQL array literal as one parameter for a cast
such as `$3::text[]`. Text arguments must be free of NUL bytes.
`TPgResult.Columns` gives column names. `Rows` and its fields are
indexed from zero. Check `IsNull` before using `Text`. `RowCount`
counts returned rows. `CommandTag` contains the server's command
completion text. The client buffers results with a 16 MiB limit per
message payload and a 64 MiB row budget including field descriptors.
It does not stream COPY data or pipeline queries.

`EPgError` carries `SqlState`, `Message` and `Timeout`. Notices and
parameter status messages are consumed. `TransactionStatus` follows
ReadyForQuery and is I for idle, T in a transaction, E in a failed
transaction and #0 when disconnected. Roll back a failed transaction
before reusing the connection. `Connected` reports an open transport.
The next operation detects a peer that has gone away.

Pass a positive millisecond budget to `Connect` and each `Query`.
They use a single deadline per exchange. On a query timeout the client
attempts a separate CancelRequest when a backend key is available,
allowing up to 250 ms more for that exchange. It discards the original
connection even if cancellation fails. Reconnect explicitly after
transport failure or timeout. A timeout does not establish whether
a write committed. See [PostgreSQL message flow](https://www.postgresql.org/docs/18/protocol-flow.html)
and `testdata/pgclient.paslang`.

### SQLite

`uses sqlite` gives SQLite 3.54.1 in paslang: the library itself, written
from SQLite's own file format, documents and sources (P403 the file,
P404 the SQL, 1.1.253 P405 the rest). It is a library unit, as `pasnet`
and `sysutils` are (1.1.247, P418): installed with the compiler and
built for each processor level, its names are a program's when the
program names it and not otherwise, and a program that does not name it
carries nothing of it. A program that names it and reaches none of it
carries none of it either: each read-only item of a unit (a literal, a
class's tables, a call site's descriptor) is a section of its own that
the linker keeps only when kept code reaches it (1.1.246, P417), and so
is each of its variables and typed constants, with its entry in the
collector's roots (1.1.250, P420).

Its files are SQLite's to the byte: a database a paslang program
writes, in rollback-journal or WAL mode, is one the `sqlite3` program
reads, and the other way, at the same time, with SQLite's own POSIX
locks; a program killed in the middle of a commit leaves a file either
side brings back to the state before the transaction or after it. Its
SQL includes windows, JSON and date functions, application-defined
virtual tables, `ATTACH` and `VACUUM INTO`. The [`testdata/sqlapi`](https://github.com/garacil/paslang/blob/main/testdata/sqlapi.paslang) tests
compare rows, types, result codes and messages with SQLite on UTF-8 and
UTF-16 databases. See the [SQLite guide](SQLite) for examples
and the library's build options and extension coverage.

SQL's math functions are there as the `sqlite3` program and the
distributions build SQLite, with `SQLITE_ENABLE_MATH_FUNCTIONS` (1.1.255,
P411): `ceil`, `ceiling`, `floor`, `trunc`, `ln`, `log`, `log10`, `log2`,
`log(B, X)`, `exp`, `pow`, `power`, `mod`, `sqrt`, `pi`, `radians`,
`degrees`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `sinh`,
`cosh`, `tanh`, `asinh`, `acosh` and `atanh` (lang_mathfunc.html), and
`sqlite_compileoption_used('ENABLE_MATH_FUNCTIONS')` is 1. SQLite answers
them with the C library's libm; the unit carries a port of glibc 2.44's,
as its build for a processor with FMA computes them, so each answer is
the double SQLite on a current Linux gives, to the bit, on both machines
and on any processor ([`testdata/sqlmath`](https://github.com/garacil/paslang/blob/main/testdata/sqlmath.paslang) checks 20000 arguments of each
against SQLite's own). `exp`, `log`, `log2` and `pow` are Arm's
optimized-routines; `sin`, `cos`, `tan`, `asin`, `acos`, `atan` and
`atan2` IBM's Accurate Mathematical Library; the hyperbolic functions
CORE-MATH's, correctly rounded; their notices are in the unit.

`TSqlite` is a connection as a class. `TSqlite.Open(path)` opens or
makes a database file (`':memory:'` for one in memory), and
`TSqlite.Open(path, flags)` takes `sqlite3_open_v2`'s flags
(`SQLITE_OPEN_READONLY`, `SQLITE_OPEN_READWRITE`, `SQLITE_OPEN_CREATE`,
`SQLITE_OPEN_URI`, ...). `Exec(sql)` runs every statement of a text;
`Exec(sql, [args])` runs one with its parameters (`?`, `?NNN`, `:name`,
`@name`, `$name`) bound in order: an integer, a Boolean, a real, a
string (a text), `nil` (NULL), or `SqliteBlob(bytes)` for a blob; it
gives the rows changed. `Query(sql, [args])` gives the rows of a query,
a `TSqliteRows` walked with `Next`, each row's `Column(i)` a
`TSqliteValue` (its `Kind` `SQLITE_INTEGER`, `SQLITE_FLOAT`,
`SQLITE_TEXT`, `SQLITE_BLOB` or `SQLITE_NULL`, its value in `I`, `R` or
`S`) and `ColumnName(i)` its name; `QueryValue(sql, [args])` the first
column of the first row. `LastInsertRowId` and `Changes` are
`sqlite3_last_insert_rowid` and `sqlite3_changes64`. An error raises
`ESqliteError` with SQLite's extended code (`ExtendedCode`), its primary
code (`Code`) and SQLite's words (`Message`). `Schema` gives
`sqlite_schema`'s rows, and `Rows(name)` and `RowsAt(rootpage)` the
records of a table's b-tree by rowid, or an index's keys in their order,
as the file holds them.

```
db := TSqlite.Open('shop.db');
db.Exec('CREATE TABLE IF NOT EXISTS item(id INTEGER PRIMARY KEY, name TEXT, price REAL)');
db.Exec('INSERT INTO item(name, price) VALUES(?, ?)', ['pen', 1.25]);
rows := db.Query('SELECT id, name, price FROM item WHERE price < ?', [10]);
while rows.Next do
  WriteLn(rows.Column(0).I, ' ', rows.Column(1).S, ' ', rows.Column(2).R);
db.Free;
```

Underneath is SQLite's C interface, under its own names and with its
constants (all of `sqlite3.h`'s): `sqlite3_open_v2`, `sqlite3_exec`,
`sqlite3_prepare_v2` and `_v3`, `sqlite3_step`, `sqlite3_reset`,
`sqlite3_finalize`, `sqlite3_bind_*`, `sqlite3_column_*`,
`sqlite3_value_*`, `sqlite3_result_*`, `sqlite3_create_function_v2`,
`sqlite3_create_window_function`, `sqlite3_create_collation_v2`,
`sqlite3_create_module_v2`, `sqlite3_backup_*`, `sqlite3_blob_*`,
`sqlite3_serialize`, `sqlite3_deserialize`, `sqlite3_wal_checkpoint_v2`,
the hooks, `sqlite3_trace_v2`, `sqlite3_db_config`, `sqlite3_db_status`
and the rest, on the classes `TSqlite3` (a connection, `sqlite3*`),
`TSqlite3Stmt`, `TSqlite3Context`, `TSqlite3Value`, `TSqlite3Backup`
and `TSqlite3Blob`; `TSqlite.Handle` is a `TSqlite` connection's. A
text is a string (UTF-8; the `16` routines take and give UTF-16 in the
machine's order), and where C tells a NULL text from an empty one an
overload says it in `IsNull`. A callback is a routine value and C's
`void*` an object: an application's function is a procedure of a
context and its arguments, `procedure(Ctx: TSqlite3Context; Argc:
Integer; const Argv: array of TSqlite3Value)`, and
`sqlite3_aggregate_context(Ctx, TMyState)` makes an aggregate's state an
object of a class. A virtual table is a `TSqlite3Module` of routine
values over classes derived from `TSqlite3Vtab` and
`TSqlite3VtabCursor`.

A connection can be shared by routines: as in SQLite's default build,
each call holds the connection's mutex, which the routine that holds it
may take again (a function of the application runs SQL on the
connection that calls it), and a routine that waits for it, or for a
file another connection holds (`sqlite3_busy_timeout`), parks while the
others run. A statement belongs to one routine at a time. The unit
keeps no count of its memory, which is the collector's
(`sqlite3_memory_used` is 0), and loads no extension library.

`SqliteParseTrace(sql)` gives the trees SQLite's debug build traces for
a statement (`.treetrace 0x10000`), then `ok`, or `error: ` and the
message (1.1.248, P404).

The [SQLite guide](SQLite) covers values, transactions, database
files, memory, WAL, callbacks and concurrent access. Its seven example
programs run under `make check`.

---

_[The manual](Manual) · Chapter 16 of 22 · ← [15. Reals and the calculation set](Reals-and-the-Calculation-Set) · [17. The clock, chance and order](Clock-Chance-and-Order) →_
