# 15. The core library and pasnet

_[The manual](Manual) · Chapter 15 of 21 · ← [14. Reals and the calculation set](Reals-and-the-Calculation-Set) · [16. The clock, chance and order](Clock-Chance-and-Order) →_

Eight units, the core, are compiled into `build/` (and `build/a64/`
for arm64) by `make`, for the base processor (`-cpu base`, so the
installed toolchain runs on any machine), and installed beside the
compiler by `make install`. Every program links them without `uses`:

- `pasobject` declares `TObject`, the root of every class, and the
  routines the class words call: the name, the parent and the size a
  class's method table carries ([§7](Classes-and-Interfaces)); `PasUncaught` writes the line of
  an exception object nobody handled ([§9](Errors)).
- `pasroutines` implements `mutex`, `rwmutex`, `waitgroup`, `cond` and
  `once`, the `lock` and `once` statements, `Goid`, `NumGoroutine`,
  `Yield` and `ReadLn`. It is Pascal over the park and wake words of the
  scheduler ([§18](Runtime-Model)).
- `pasfmt` writes and reads reals for `Write`, `WriteLn` and `x:w:d`
  (1.0.79): a real printed exactly, a literal read as the nearest double.
- `pasmap` implements `map[K] of V`: a Swiss table in Pascal, a
  directory of tables of at most 1024 slots that split ([§11](Maps-Trees-Heaps-and-the-Store)).
- `pashash` is the hash words ([§13](Strings-and-Hashing)): every algorithm in Pascal with its
  rounds written out and, for SHA-1, SHA-256, SHA-512 and the CRCs, a
  second body on the processor's instructions; `Hex`; the Merkle words.
- `pastree` implements `tree[K] of V`, `tree of K`, `heap of T` and
  the `store` ([§11](Maps-Trees-Heaps-and-the-Store)); it names `pashash` for the log's CRC.
- `pasheap` is the heap's slow paths and the collector ([§18](Runtime-Model)).
- `pasquad` is the arithmetic of `Quad`, in software ([§14](Reals-and-the-Calculation-Set)).

The names of `pasobject`, `pasroutines`, `pasfmt`, `pashash` and
`pastree` are every program's, as those of a unit in `uses` are; `pasmap`, `pasheap` and
`pasquad` are only linked (`uses pasquad` brings its names in). Their
routines are there for the compiler, and a program may call them too:

| Unit | Routine | What it does |
|---|---|---|
| `pasroutines` | `PasMutexLock(m)`, `PasMutexUnlock(m)`, `PasMutexTryLock(m): Boolean` | `m.Lock`, `m.Unlock`, `m.TryLock` of a `mutex`, whose record is `TPasMutex` |
| `pasroutines` | `PasRWLock(r)`, `PasRWUnlock(r)`, `PasRWBeginRead(r)`, `PasRWEndRead(r)` | the methods of an `rwmutex` (`TPasRWMutex`) |
| `pasroutines` | `PasWaitGroupAdd(w, n)`, `PasWaitGroupDone(w)`, `PasWaitGroupWait(w)` | those of a `waitgroup` (`TPasWaitGroup`) |
| `pasroutines` | `PasCondWait(c, m)`, `PasCondSignal(c)`, `PasCondBroadcast(c)` | those of a `cond` (`TPasCond`) |
| `pasroutines` | `PasOnceBegin(o): Boolean`, `PasOnceEnd(o)`, `PasOnceDone(o): Boolean` | `once o do stmt` is `if PasOnceBegin(o) then` the statement, then `PasOnceEnd(o)`; `PasOnceDone` is `o.Done` (`TPasOnce`) |
| `pasroutines` | `PasReadLn(Dest: Pointer)` | `ReadLn(s)`: one line of standard input into the string at `Dest` |
| `pasfmt` | `PasFmtReal(x, w, d): string` | `x:w:d` as text, `d` decimals padded to `w` columns; a `d` below 0 is `WriteLn`'s own form, up to six decimals |
| `pasfmt` | `PasFmtInt(v, w): string`, `PasFmtStr(s, w): string` | an integer, a string, padded to `w` columns |
| `pasfmt` | `PasParseReal(s, out bits): Boolean` | the double nearest the text `s`, its 64 bits into the `Int64` `bits`; `False` when `s` is not a number |
| `pasfmt` | `PasParseSingle(s, out bits): Boolean` | the single nearest the text, its bits in the low 32 |
| `pasfmt` | `PasF64ToF32(b)`, `PasF32ToF64(b)` | the bits of a double rounded to the nearest single, of a single widened to a double |
| `pasfmt` | `PasParseQuad(s, out lo, hi): Boolean`, `PasFmtQuad(lo, hi, w, d): string` | a `Quad`'s two words from text, and to text as `PasFmtReal` |
| `pashash` | `PasHex(s)`, `PasMd5(s)`, `PasSha3(s, bits)`, `PasAdler32(s, adler)`, `PasFnv1a32(s)`, `PasFnv1a64(s)`, `PasMurmur3(s, seed)`, `PasSipHash(s, k0, k1)` | the bodies of `Hex`, `Md5`, `Sha3_*`, `Adler32`, `Fnv1a32`, `Fnv1a64`, `Murmur3` and `SipHash`, one each |
| `pashash` | `PasSha1Cpu(s)`, `PasSha1Base(s)`, and the same pairs for `Sha224`, `Sha256`, `Sha384`, `Sha512`; `PasHmacCpu(alg, key, msg)`, `PasHmacBase` (alg 0 MD5, 1 SHA-1, 2 SHA-224, 3 SHA-256, 4 SHA-384, 5 SHA-512); `PasCrc32Cpu(s, crc)`, `PasCrc32Base`, `PasCrc32cCpu`, `PasCrc32cBase`; `PasMerkleRootCpu(leaves)`, `PasMerkleRootBase`, `PasMerkleProofCpu(leaves, i)`, `PasMerkleProofBase`, `PasMerkleCheckCpu(leaf, i, n, proof, root)`, `PasMerkleCheckBase` | the two bodies of each word, the `Cpu` one on the processor's instructions and the `Base` one in Pascal; the compiler calls one by `-cpu` ([§21](Command-Reference)), a program that calls `Cpu` itself answers for the processor it runs on |
| `pastree` | `PasTreeNew`, `PasTreeGet`, `PasTreePut`, `PasTreeDelete`, `PasTreeClear`, `PasTreeStep`, `PasTreeBound`, `PasTreeRank`, `PasTreeKeyAt`, `PasTreePop`, `PasTreeSplit`, `PasTreeJoin`, `PasHeapNew`, `PasHeapPush`, `PasHeapPop`, `PasHeapLow`, `PasHeapEmpty` | the tree and heap words, taking the compiler's descriptor of the type (key kind and sizes) and keys by address: written for the compiler, not for a program, which has `t[k]`, `Push` and the rest |
| `pastree` | `PasStoreOpen(path): Pointer`, `PasStorePut(db, k, v)`, `PasStoreGet(db, k): string`, `PasStoreHas(db, k): Boolean`, `PasStoreDelete(db, k)`, `PasStoreSync(db)`, `PasStoreClose(db)`, `PasStoreAbandon(db)` | the store words; `k in db` is `PasStoreHas` |

```
ok := PasParseReal('0.5', bits);       { True; bits = $3FE0000000000000 }
s := PasFmtReal(3.14159, 8, 2);        { '    3.14' }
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
`TcpReadDeadline` returns an empty string when the timer fires first,
and reads at most 512 bytes a call. A
routine that waits on a socket parks; the thread serves other routines.
The bytes `TcpRead` gives are an ordinary string, which the collector
gives back when nothing holds it.

**Servers (1.1.1).** A host is a dotted quad, an IPv6 literal (`::1`,
`fe80::1`, `::ffff:1.2.3.4`, with or without brackets) or a name,
which `Resolve(name)` turns into a dotted quad by /etc/hosts and then
the first nameserver of /etc/resolv.conf over UDP (`localhost` is
`127.0.0.1`; `''` when nothing knows it). `HostToV4(s, ip)`,
`HostToV6(s, a)` (16 bytes), `V4ToStr`, `V6ToStr` (the longest run of
zeros as `::`, a mapped address as `::ffff:a.b.c.d`) and `IsV6Text`
read and write them.

| Word | What it does |
|---|---|
| `TcpListenAt(host, port, backlog)` | a listener at `host` of either family (`''`, `0.0.0.0` or `::` for every address; on `::` IPv4 connections come too), `SO_REUSEADDR` and `TCP_NODELAY` set, the backlog 4096 when 0 or less; `NetAccept` and `TcpAccept` park on it |
| `TcpConnectTo(host, port)` | a connection to a literal of either family or a name, parking while it is made; -1 when it fails |
| `TcpPeer(fd)`, `TcpLocal(fd)` | the two ends as `host:port`, `[host]:port` for IPv6; `''` on an error |
| `TcpShutdown(fd, how)` | no more reading (0), no more writing (1: the peer reads the end of the stream), both (2) |
| `TcpKeepAlive(fd, on)` | the kernel's keep-alive probes |
| `SockBuffers(fd, recv, send)` | the kernel's buffers of a socket, TCP or UDP, 0 leaves one alone; a datagram server under load wants megabytes |
| `TcpReadLine(fd, buf, line)` | a line without its LF and a CR before it, from the string `buf` the caller keeps for the connection, reading more into it as needed; False at the end of the stream with what was left in `line` |
| `TcpReadN(fd, n, buf, data)` | exactly `n` bytes, from `buf` first; False at the end of the stream |
| `UdpBindAt(host, port)` | a datagram socket at `host` of either family |
| `UdpSendTo(fd, host, port, data)` | a datagram of up to 65507 bytes to a literal or a name |
| `UdpRecvFrom(fd, max, host, port)` | a datagram and its sender, parking until one comes; `UdpSend` and `UdpRecv` take datagrams of up to 65536 bytes too |
| `UdpRecvFromMs(fd, max, ms, host, port)` | the same within `ms` milliseconds, else `''` with `host` `''`: a client of a lossy protocol asks again |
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
| `UnixBind(path)`, `UnixSendTo(fd, path, data)`, `UnixRecvFrom(fd, max, from)` | datagrams: a socket at `path` (`''` for one without a name), a datagram to a path, a datagram with its sender's name |
| `UnixPair(a, b)` | two stream sockets joined to each other in this process, a routine at each end |
| `UnixPeer(fd, pid, uid, group)` | the process, user and group at the other end of a stream socket (`SO_PEERCRED`) |
| `UnixSendFd(fd, passed, data)`, `UnixRecvFd(fd, max, passed)` | a descriptor along with a message (`SCM_RIGHTS`): the receiver gets its own descriptor for the same open file |
| `UnixClose(fd)`, `UnixUnlink(path)` | the descriptor off the poller and closed; the socket file removed |
| `WaitAny(fds, ev, ms)` | the first of the slice `fds` ready for `ev` (1 to read, 4 to write) within `ms` milliseconds, as an index, or -1; the routine parks |

[`testdata/unixsock`](https://github.com/garacil/paslang/blob/main/testdata/unixsock.paslang) runs every one of them on both machines, and
`termd -unix path` serves the terminal on a Unix socket, its client
connecting with `termd -connect path`.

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

[`examples/httpd.paslang`](https://github.com/garacil/paslang/blob/main/examples/httpd.paslang):

```pascal
{ An HTTP/1.1 server on routines (P114): one routine per connection,
  parked on the runtime's poller while it waits, so ten thousand open
  connections are ten thousand small stacks and no threads. Keep-alive
  by default, as the protocol says; GET / is a page, GET /hello a
  greeting, GET /stats the counters, anything else 404.

    httpd [port]            serve (8080 by default) until killed
    httpd -selftest [n]     n client routines (2000 by default), three
                            requests each on one kept-alive connection,
                            in this same process; prints the totals

  make check runs the self-test on both machines. }
program httpd;

uses pasnet, paslib;

const
  Requests = 3;

var
  served, opened, bad: Integer;   { the counters, AtomicAdd from every routine }
  done: WaitGroup;

function Header(Code: Integer; const Text: string; const Body: string; KeepAlive: Boolean): string;
var
  h: string;
begin
  h := 'HTTP/1.1 ' + IntToStr(Code) + ' ' + Text + #13#10 +
    'Content-Type: text/plain; charset=utf-8' + #13#10 +
    'Content-Length: ' + IntToStr(Length(Body)) + #13#10;
  if KeepAlive then
    h := h + 'Connection: keep-alive' + #13#10
  else
    h := h + 'Connection: close' + #13#10;
  Result := h + #13#10 + Body;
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
begin
  if Method <> 'GET' then
  begin
    Result := Header(405, 'Method Not Allowed', 'only GET' + #10, KeepAlive);
    Exit;
  end;
  if Path = '/' then
    body := 'paslang httpd: a routine per connection, parked between requests.' + #10 +
      'Try /hello and /stats.' + #10
  else if Path = '/hello' then
    body := 'hello' + #10
  else if Path = '/stats' then
    body := 'connections ' + IntToStr(opened) + #10 + 'requests ' + IntToStr(served) + #10 +
      'bad ' + IntToStr(bad) + #10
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
  l, i, lim: Integer;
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
  pas Listen(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(TcpPort(l), i);
  done.Wait;
  WriteLn(N, ' clients, ', N * Requests, ' requests, ', served, ' served, ', bad, ' bad');
  if (served <> N * Requests) or (bad <> 0) then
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
  WriteLn('httpd: listening on port ', TcpPort(l), ' (GET /, /hello, /stats)');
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
  New(s);
  s^.Fd := Fd;
  s^.Out := MakeChan(64);
  guard.Lock;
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
    i := 1;
    while (i <= Length(line)) and (line[i] <> ' ') do
      i := i + 1;
    cmd := Copy(line, 1, i - 1);
    arg := Copy(line, i + 1, Length(line) - i);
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
      Send(s^.Out, IntToStr(Length(sessions)));
      guard.Unlock;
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
  l, i: Integer;
begin
  RaiseFdLimit;
  New(sessions);
  l := TcpListen(0);
  if l < 0 then
  begin
    WriteLn('termd: cannot listen');
    Halt(1);
  end;
  pas Listen(l);
  done.Add(N);
  for i := 1 to N do
    pas Client(TcpPort(l), i);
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
    ReadLn(line);
    if line = '' then             { an empty line, or the end of the input }
      line := 'quit';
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
  WriteLn('termd: listening on port ', TcpPort(l), '; termd -connect 127.0.0.1 ', TcpPort(l));
  Listen(l);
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
| `NetConnect(ip4, port)` | a connection to the IPv4 address given as one `Integer` (`127.0.0.1` is `$7F000001`), parking until it is made: its descriptor, or -1 |
| `NetRead(fd, max, s)` | a procedure: parks until bytes come and puts up to `max` of them (1 to 65536) in the string variable `s`, which is empty at the end of the stream or on an error |
| `NetWrite(fd, s)` | writes all of `s`, parking while the socket is full: the count written, negative on an error |
| `NetClose(fd)` | a procedure: takes the descriptor off the poller and closes it |
| `WaitFd(fd)` | parks until `fd` can be read; 0 on wake, negative errno if registration fails |
| `WaitIo(fd, ev)` | parks until `fd` is ready for `ev`: 1 to read, 4 to write; 0 on wake, negative errno if registration fails |
| `WaitMs(fd, ev, ms)` | `WaitIo`, which also wakes after `ms` milliseconds; 0 or less does not wait. Failed registration returns negative errno and removes its deadline |

The three `Wait` words park the routine on the runtime's epoll, one wake
per wait, and the thread goes on with other routines. Their `Integer`
result says nothing: after one the caller tries its read or its write
again, as `pasnet` does:

```
nr := 63;                                { read on arm64 }
if Amd64 = 1 then
  nr := 0;                               { read on amd64 }
n := Syscall(nr, fd, @buf, 512);         { -11: nothing yet (EAGAIN) }
while n = -11 do
begin
  WaitIo(fd, 1);                         { park until fd can be read }
  n := Syscall(nr, fd, @buf, 512);
end;
```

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
a directory that cannot be read). A piece at a time goes through a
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
output)` also collects what it wrote to standard output; `LookPath(exe)`
finds a name with no slash in `PATH`, as a shell does. `GetEnv(name)`
reads the environment, `LookupEnv(name, out value)` too and says
whether the name is set at all (`TZ=` is set and empty), `IntToStr`, `StrToInt64(s, out v)`,
`IntToHex2(b)`, `ToLower`, `HasSuffix`, `ChangeExt`, `BaseName`,
`DirName` and `JoinPath` shape strings and paths.

---

_[The manual](Manual) · Chapter 15 of 21 · ← [14. Reals and the calculation set](Reals-and-the-Calculation-Set) · [16. The clock, chance and order](Clock-Chance-and-Order) →_
