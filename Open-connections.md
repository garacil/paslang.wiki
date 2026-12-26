# Memory with every client connected

The burst tests launch all clients and let each exit as soon as its
work is done. To measure the cost of keeping connections open, we
held each client after the first HTTP response or terminal greeting.
We checked the socket count before releasing the clients and verified
the final output of every process. Server and clients share a process.

## Resident memory in MiB

| Service | Open clients | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: | ---: |
| apisrv | 2,000 | **22.35** | 22.38 | 93.18 | 36.20 |
| apisrv | 10,000 | 101.39 | **99.45** | 338.90 | 159.95 |
| httpd | 2,000 | **11.61** | 11.62 | 87.89 | 35.86 |
| httpd | 10,000 | 43.27 | **43.22** | 322.97 | 158.58 |
| termd | 2,000 | **10.01** | 11.86 | 66.13 | 12.97 |
| termd | 10,000 | 43.21 | **43.20** | 229.65 | 48.11 |

Paslang used less resident memory and incurred fewer minor faults
than Go and Rust at both loads for all three services. The terminal
writer now exits when it finishes its last outstanding line. A new
message starts a writer again. The session remains connected throughout.

Each cell gives the median of four readings of Linux
`/proc/PID/smaps_rollup` at the barrier on the Ryzen 9 5950X,
26 December 2026. Each program ran once in each position. The
readings include synchronization and client state. These are current
RSS measurements at one point in each run. The separate burst tests
measure peak RSS and time from launch to exit.

[JSON API](Json-API) · [Plain HTTP](Plain-HTTP) · [Terminal sessions](Terminal-sessions) · [All 96 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-held.csv)

## Reproduction

In separate working copies of [this revision](https://github.com/garacil/paslang/commit/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311)
and [the previous revision](https://github.com/garacil/paslang/commit/c7e63bc3cec5f053dd9c3a143878e11d3ac8737c),
apply the [barrier patch](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-barrier.patch) with `git apply`.
Use a fresh Cargo target directory for the patched Rust binaries.
Use the native builds and environment from the
[benchmark instructions](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/servers/apisrv-rust/README.md).
The timed driver expects unmodified programs. For this diagnostic,
use pipes for both standard input and standard output and start
each executable separately with `-selftest 2000` or `-selftest 10000`.

1. Wait for the process to print `ready`.
2. Count socket descriptors in `/proc/PID/fd`. Each sample had two
   per client and one listener.
3. Read `Rss` in KiB from `smaps_rollup` and field 10 of
   `/proc/PID/stat` for cumulative minor faults.
4. Write `ok` followed by a newline. Require a zero exit code and
   the same final output as the unmodified service. Let the sockets
   settle between processes as in the timed driver.

The CSV gives the execution order within each round. The per-service
pages also list the median fault counts. There are no timings for
this diagnostic.
