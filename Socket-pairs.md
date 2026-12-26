# Unix socket echo

[Performance grid](Performance-grid) · [Programs and build commands](https://github.com/garacil/paslang/blob/f6eea24e6dba73ff6892aa9ecdaddb4b4d36d311/scripts/bench/gc/README.md#unix-socket-echo-on-one-and-four-physical-cores-p892) · [First series](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-echo.csv) · [Reverse series](https://raw.githubusercontent.com/wiki/garacil/paslang/p892-reverse.csv)

Each of 64 clients exchanges 2,000 messages of 64 bytes with a server
over a Unix socket pair. The Ryzen 9 5950X ran all 24 orders of the
four programs per core count on 26 December 2026. Each cell gives
the median of 24 runs. The second series reversed all 192 launches.
All 384 processes printed 16,437,760.

| Series | Physical cores | Measure | Paslang | C (GCC) | Rust | Go |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| First | 1 | Elapsed (ms) | **1,023.21** | 1,530.11 | 1,514.04 | 1,065.39 |
| First | 1 | CPU (ms) | **1,010.90** | 1,523.11 | 1,506.76 | 1,044.31 |
| First | 1 | Peak RSS (MiB) | 6.29 | **3.09** | 3.59 | 10.45 |
| First | 1 | Minor faults | 2,230.50 | **380.00** | 421.00 | 452.50 |
| First | 1 | Major faults | 0.00 | 0.00 | 0.00 | 0.00 |
| First | 4 | Elapsed (ms) | **247.78** | 370.39 | 366.59 | 288.95 |
| First | 4 | CPU (ms) | **969.86** | 1,468.11 | 1,448.52 | 1,087.71 |
| First | 4 | Peak RSS (MiB) | 6.33 | **2.60** | 3.09 | 12.21 |
| First | 4 | Minor faults | 2,271.50 | **397.00** | 423.00 | 529.00 |
| First | 4 | Major faults | 0.00 | 0.00 | 0.00 | 0.00 |
| Reverse | 1 | Elapsed (ms) | **1,022.87** | 1,534.28 | 1,513.95 | 1,065.18 |
| Reverse | 1 | CPU (ms) | **1,011.21** | 1,527.10 | 1,506.88 | 1,046.22 |
| Reverse | 1 | Peak RSS (MiB) | 6.29 | **2.93** | 3.59 | 11.54 |
| Reverse | 1 | Minor faults | 2,229.00 | **379.00** | 421.00 | 451.50 |
| Reverse | 1 | Major faults | 0.00 | 0.00 | 0.00 | 0.00 |
| Reverse | 4 | Elapsed (ms) | **244.86** | 370.94 | 366.70 | 288.88 |
| Reverse | 4 | CPU (ms) | **964.16** | 1,468.59 | 1,450.88 | 1,092.20 |
| Reverse | 4 | Peak RSS (MiB) | 6.33 | **2.59** | 3.14 | 12.17 |
| Reverse | 4 | Minor faults | 2,271.50 | **397.50** | 424.00 | 510.00 |
| Reverse | 4 | Major faults | 0.00 | 0.00 | 0.00 | 0.00 |

Paslang completed the 128,000 exchanges fastest on both CPU sets.
C and Rust used less peak memory, and all three peers incurred
fewer minor page faults than Paslang.

The C and Rust programs use blocking sockets and join both client
and server threads. Paslang and Go schedule routines and wait for
all clients. Each read uses a fresh buffer. Clients sum the first
and last bytes of every reply. The driver checks the output byte
for byte against the expected sum and requires a successful exit.

The one-core test uses CPU 14. The other test uses CPUs 11 through
14 on separate physical cores. The driver alternates which set runs
first and limits the Paslang and Go schedulers to the CPU count.
GCC 16.2.1 used `-O3 -march=native -pthread`, Rust 1.100.1 used
`-O -C target-cpu=native`, Go 1.27.5 used `GOAMD64=v3`, and Paslang
used `-cpu native -tune native`. Wall time includes startup and exit.
CPU time includes the small measurement launcher. Peak RSS and
fault counts come from the child process.

## Paired elapsed times

Each difference takes the Paslang time minus the peer time from the
same round. The interval uses the 2.5th and 97.5th percentiles of
10,000 bootstrap medians, resampling whole pairs with replacement.
Negative values favor Paslang.

| Series | Cores | Peer | Faster runs out of 24 | Median difference (ms) | 95% interval (ms) |
| --- | ---: | --- | ---: | ---: | ---: |
| First | 1 | C | 24 | -499.71 | -507.35 to -489.03 |
| First | 1 | Rust | 24 | -472.43 | -495.54 to -455.47 |
| First | 1 | Go | 24 | -41.33 | -47.14 to -35.46 |
| First | 4 | C | 24 | -121.39 | -124.34 to -118.76 |
| First | 4 | Rust | 24 | -119.71 | -121.39 to -114.98 |
| First | 4 | Go | 24 | -41.29 | -46.12 to -38.05 |
| Reverse | 1 | C | 24 | -501.54 | -515.57 to -492.80 |
| Reverse | 1 | Rust | 24 | -490.39 | -495.04 to -478.45 |
| Reverse | 1 | Go | 24 | -47.70 | -57.55 to -40.11 |
| Reverse | 4 | C | 24 | -125.18 | -128.16 to -124.07 |
| Reverse | 4 | Rust | 24 | -121.87 | -123.47 to -117.56 |
| Reverse | 4 | Go | 24 | -41.77 | -45.54 to -39.33 |
