# Memory with every client connected

The burst tests launch all clients and let each exit as soon as its
work is done. To measure the cost of keeping connections open, we
held each client after the first HTTP response or terminal greeting.
We checked the socket count before releasing the clients and verified
the final output of every process. Server and clients share a process.

## Resident memory in MiB

| Service | Open clients | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | ---: | ---: | ---: | ---: |
| apisrv | 2,000 | 29.91 | **23.77** | 82.47 | 36.05 |
| apisrv | 10,000 | 114.44 | **104.63** | 325.50 | 159.93 |
| httpd | 2,000 | 13.32 | **12.78** | 84.12 | 35.85 |
| httpd | 10,000 | 55.71 | **47.37** | 331.31 | 158.61 |
| termd | 2,000 | 18.02 | 17.44 | 56.49 | **12.93** |
| termd | 10,000 | 78.04 | 74.98 | 234.55 | **47.67** |

Each cell gives the median of four readings of Linux
`/proc/PID/smaps_rollup` at the barrier on the Ryzen 9 5950X,
24 December 2026. Each program ran once in each position. The
readings include synchronization and client state. These are current
RSS measurements at one point in each run. The separate burst tests
measure peak RSS and time from launch to exit.

[JSON API](Json-API) · [Plain HTTP](Plain-HTTP) · [Terminal sessions](Terminal-sessions) · [All 96 samples](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-held.csv)

## Reproduction

In separate working copies of [this revision](https://github.com/garacil/paslang/commit/091dcedf0fc82f334c7c50c317ca65afd84a4010)
and [the previous revision](https://github.com/garacil/paslang/commit/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51),
apply the [barrier patch](https://raw.githubusercontent.com/wiki/garacil/paslang/p881-barrier.patch) with `git apply`.
Use the native builds and environment from the
[benchmark instructions](https://github.com/garacil/paslang/blob/091dcedf0fc82f334c7c50c317ca65afd84a4010/scripts/bench/servers/apisrv-rust/README.md).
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
