# Release 1.3.3

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.3.3)_

# paslang 1.3.3

Three changes since 1.3.0: two faults of the runtime found and mended on
the way, the poller's (1.3.1) and the cond's (1.3.2), neither released on
its own, and the HTTP/2 client (1.3.3).

## An HTTP/2 client

`uses pashttp2` is new: a client of HTTP/2 (RFC 9113) with HPACK (RFC
7541) whole, written from the two RFCs and following Go's client where
it does not say otherwise. It is made for a service that keeps one
connection open and sends it many requests, which is what Apple's and
Google's push services ask of their callers.

- **A connection.** `Http2Dial(host, port, connectMs, config, options,
  err)` makes a TLS connection that asks for `h2` by ALPN and gives a
  `THttp2Conn`; a server that chooses another protocol is an error, never
  a connection in HTTP/1.1. `Http2DialPlain` is the same over TCP for a
  server known to speak HTTP/2 there.
- **Requests.** `c.Request(method, path, headers, body, timeoutMs,
  maxBody, resp, err)` sends one request and parks until its response is
  whole. Any number of routines call it at once on one connection: each
  request is a stream of its own, with flow control both ways, and none
  waits for another's write.
- **Limits, all of them set.** A deadline and a budget of content for
  each request; a budget for a response's header fields; a time a write
  may take; a PING when a connection has been silent, for a connection
  kept for hours that a network may drop without a word.
- **What a failure means.** `resp.NotProcessed` says the server never
  acted on the request (the connection ended or was going away before
  it, or the stream was refused), so it can be sent again whatever its
  method; `resp.TimedOut` and `resp.ErrorCode` say the rest, and the
  reason in words carries what a server wrote in its GOAWAY, where APNs
  says why it ends a connection.
- **A client that keeps its connection.** `THttp2Client` holds one
  connection to a server, makes another when that one ends or goes away,
  and sends once more a request the server did not act on.
- **When a connection ends for a fault.** The peer is sent GOAWAY with
  the RFC's code, also when another routine was in the middle of a
  write, and the requests on the connection fail at once with the
  reason, or a second later when the peer takes nothing.
- **Fields.** `Http2Field` keeps a credential out of the compression's
  table; `Http2FieldIndexed` puts any field in, so a token sent with
  every request is one octet from the second on; `Http2FieldOnce` is for
  a value said once. A path enters the table when it is said twice
  running and not otherwise, so a push to a new device does not push the
  token out.

The manual has the unit and a program that makes a connection and a
request, which make check runs.

With `pasrsa`'s signatures of 1.3.0 this is what a push to Android and
to iOS needs from the library: an RS256 token for Google's OAuth, and
HTTP/2 over TLS for both services.

## A reader and a writer on one descriptor (1.3.1)

A routine parked in a read of a descriptor was never woken again once
another routine parked in a write to the same descriptor. The poller
kept one registration a descriptor in its epoll set, with one mask and
one token, and the second wait took the place of the first: a
connection read by one routine and written by others went deaf the
first time a write did not fit the socket, unless its reads had
deadlines. Every paslang before this one had it; a test of the HTTP/2
client found it, with a field block of 600 KiB whose write waits for
the peer.

The waits for writing now have an epoll set of their own, which is a
member of the first: a descriptor has a registration and a token for
each direction, as Go's poller keeps a reader and a writer for a
descriptor. A wait makes the same system call as before; a connection
that waits both ways, as one this end made does for its connect, costs
two `epoll_ctl` and one `epoll_wait` more in its life (measured on
`testdata/httpsrv`). Go registers a descriptor once and makes no system
call a wait: that form of the poller is a milestone of its own.

`testdata/twowait` holds it in `make check` on amd64 and arm64: a reader
parked first and a writer after it and the other way round, with
deadlines and without; a deadline of one beside the wait of the other;
both ends reading and writing at once, four megabytes each way, over a
pair of sockets and over TCP; four hundred pairs closed and their
numbers used again. It fails on 1.3.0.

Two routines that wait for the same direction of one descriptor are
still one wait, and the last to park is the one woken: a descriptor
read by several routines is given to them in turn, with a mutex.

## A cond's Wait and a starving mutex (1.3.2)

A program could freeze for good. A cond's `Wait` queues its routine
under the cond's own lock and lets the mutex go before it parks. When
the mutex was starving (a routine had waited for it more than a
millisecond), letting it go handed it to that routine and yielded, so
the routine went back to a run queue with the cond's lock still held.
Another thread that then signalled the cond slept on that lock with its
processor, out of the scheduler's reach, and a collection that wanted
every thread stopped waited for it for ever. Every paslang before this
one had it; the release chain of the HTTP/2 client found it on arm64
under the collector's stress, and `testdata/condstarve`, sixty lines,
freezes 1.3.0 every time on amd64 with no stress at all.

`Wait` now lets the mutex go without a yield; the routine that gets the
mutex runs next all the same, since `Wait` parks at once. Every other
place the library holds that kind of lock was read again, and none
calls anything that could leave the processor. `testdata/condstarve`
runs in `make check` on amd64 and arm64 and under the collector's
stress. Go's `Wait` holds no lock at all while it unlocks (it takes a
ticket first); that form is a milestone of its own.

## What changed under the client

- `pasconn`'s `TNetStream` has `ReadInto` and `WriteFrom`, which read
  and write memory of the caller's with nothing copied on the way, and
  `Shutdown`, which ends a connection's reading or writing from another
  routine and brings back the routine parked on it.
- A `TTlsStream` may be read by one routine while others write: every
  record written, the alerts and key updates of the reading side among
  them, goes in turn, as in Go's `crypto/tls`. Its records are read
  into their place and written several to a write.

## How it was checked

On amd64 and on arm64 under QEMU, in `make check`:

- RFC 7541's sixteen examples decode to its lists and tables and are
  written to its octets; its Huffman code goes and comes back for every
  octet and for random strings; every malformed block is refused; the
  forms of a field and the integers at their edges are written and read
  as the RFC says.
- A peer the test plays itself, frame by frame over a pair of sockets:
  575 checks. The preface; requests and responses in every shape
  (padding, CONTINUATION, trailers, interim responses, HEAD); flow
  control both ways, a window taken below zero by SETTINGS; forty-four
  faults of a connection, each answered with GOAWAY and the RFC's code;
  thirty-nine faults of a stream (malformed responses, budgets passed),
  each ending its request while the connection goes on; GOAWAY and what
  may be sent again; deadlines, pings and a peer that is lost; the limit
  of streams; a peer gone in the middle of a frame; and as many
  descriptors open at the end as at the start.
- The turn to write: a field block of 600 KiB whose write waits for the
  peer while eight other routines send, each frame whole and the streams
  in the order of their numbers; a fault of the connection found
  meanwhile, its GOAWAY sent after the block and before the end; a peer
  that takes nothing, where the requests fail a second later and not
  when the write gives up; six routines sending 300 KiB each through a
  socket that takes 64; and three thousand frames in one write, the
  reader's buffer ending in the middle of a frame's head time after
  time.
- The connections the unit makes itself, over TCP with the test as the
  server: what `:authority` says, a port where nobody listens, and the
  client: one connection for its requests, another when the server goes
  away with a request not taken, which is sent again once and no more,
  a deadline that is over before the request can leave, and `Dispose`.
- Octets and frames nobody would send: thirty thousand blocks of
  random and damaged octets to the HPACK decoder, each taken or refused
  with a reason, and four hundred connections whose peer writes frames
  of any type, flags, stream and payload, each ending its request and
  its connection with nothing left behind.
- A client whose server takes the connection and says nothing: requests
  end at their own deadlines while one routine makes the connection for
  all of them.
- The unit built with other constants, to reach what its own keep out
  of reach: the last stream number, the connection's window, a window
  overrun.
- Go's `net/http` server, over TLS and in the clear: every size of
  request and response, two thousand requests of a hundred routines on
  one connection, a limit of four streams, a server that goes away and a
  client that makes its connection again, and six thousand requests
  ended, given up at their deadlines and cut by `Dispose` at once.
- nginx, another server's HTTP/2: files of every size, and three
  thousand requests across the connections nginx ends after a thousand
  each.

Mutants: of the 3,500 small changes `scripts/mutunit.py` makes to the
unit's code, 480 were taken at random. 18 do not compile; of the other
462 the checks above catch 418: the two test programs 407, the builds
with other constants and the two servers the other 11. The 44 left were
each read, and none changes what a caller or a peer can see: a variable
that is zero already, the room asked for a buffer, a condition that
guards what cannot happen, which routine makes a write. The first
sample found the fault of the poller above, a reset where the peer was
owed a GOAWAY, requests held for half a minute by a peer that had sent a
fault and took nothing, and over a hundred checks that were missing;
every mutant of the unit is a milestone still.

Outside `make check`, Apple's sandbox push service answered requests
without a token with `403 {"reason":"MissingProviderToken"}`, three on
one connection, and Google's with its `401`.

## Speed

Against Go's `net/http` client with a scripted server on a pair of
sockets (the pair `b46http2` of `make bench`), on a Ryzen 7 4800H: fifty
thousand requests one after another take 0.34 of Go's time, 128,000 from
64 routines 0.28, and a hundred responses of 2 MiB 0.56, with less
memory in all three.

Against a real server (Go's) small requests take 0.64 to 0.77 of the
time of Go's client, with TLS and without; a download of 50 MB without
TLS 0.65 and an upload of 50 MB 0.88. A request that is alone on its
connection sends its content in frames as large as Go's, 512 KiB when
the server takes them, and in frames of 64 KiB when other requests
share the connection. Over TLS large transfers are behind Go's client,
a download 1.08 and an upload 1.57 of its time: that is the cipher,
whose AES-GCM here is several times slower than Go's hand-written
assembly, and it has its own milestone. Rust's standard library has no
HTTP/2; a twin on its `h2` crate is a milestone too.

## Compatibility

Nothing that compiled changes. A class that descends from `TNetStream`
may override the three new methods; the ones it inherits work through
its `ReadSome` and `WriteAll`.


## Checksums

```
73ec417e89d26bb3ae662c91a07b78f031b94ce45b51987d649e4c137d610cb3  paslang-1.3.3-1-aarch64.pkg.tar.zst
c490795ee613f9f92c795ae49e2aca52200dcc30d374fddad542789e28d3ddc4  paslang-1.3.3-1-x86_64.pkg.tar.zst
d356cf0a4aa1f0cd128ec8f55394fa0b0520b1fe3b0650cc6c1b68310c50eaac  paslang-1.3.3-1.aarch64.rpm
54c826b2f30ea6bdbd0309f3fd3cc31cd4c27ff6d7744dbe8c0585b7f2c0990c  paslang-1.3.3-1.x86_64.rpm
89da79cd1b45aa43d298793ee903c51352b3c8f0a78b444d8adc678ca766b630  paslang-1.3.3-aarch64-1.tgz
4d1e702a0427f798c0503ca9d6e99e0d0e2fbda724151e4c0d5c240576cc4130  paslang-1.3.3-linux-amd64.tar.gz
d5e239f69649d3dbbaffb8db950d7b5915cde6fc8de39ba2d175db336e493fa2  paslang-1.3.3-linux-arm64.tar.gz
8ec91af4714e546716cade8cc1e2b81e5640639a985f03cb5b418f1504be3b9f  paslang-1.3.3-x86_64-1.tgz
76ea7b6ea325ba7a02df8a588f541a56a8ec743838961acdc54897b8f2a343c2  paslang_1.3.3-1_amd64.deb
e70b50fd10443f52e36a2b86acba9e44c2f939c3bb1860a462b56f36ef8a758a  paslang_1.3.3-1_arm64.deb
```
