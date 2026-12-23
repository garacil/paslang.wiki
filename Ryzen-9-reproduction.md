# Reproducing the Ryzen 9 comparison

[Performance grid](Performance-grid) · [Programs at the measured revision](https://github.com/garacil/paslang/tree/9064440ab433af5da00aec2688758b5f29fabae6/scripts/bench) · [Older tables](https://github.com/garacil/paslang/blob/5baaddd5501bc72dbcf49a1c85acbb682a953abc/README.md#benchmarks)

On **23 December 2026**, Paslang had the lowest median in **96 of 96
comparisons** in each of two series on an AMD Ryzen 9 5950X.
We ran Paslang, Go 1.27.5 and Rust 1.100.1 on Linux 7.3.8.

The tables cover 92 timings and four peak memory readings. The original
118 rows covered 94 distinct measurements. We also included two cases
from the text, forwarding a global address and the vector loop at
depth 576. Each series used all six execution orders equally often.
The second reversed the sequence. **Bold** marks the lowest median
after pooling the measured rounds from both series. Lower is better.

[Terminal session timings and peak memory](Terminal-sessions)

[Plain HTTP timings and peak memory](Plain-HTTP)

[JSON API timings and peak memory](Json-API)

[Collector pauses and elapsed time](Collector-pauses)

[Concurrent recursion timings](Concurrent-recursion)

[Cache replacement timings and peak memory](Cache-replacement)

[Stack growth, page faults and peak memory](Stack-growth)

[New dispatch measurements for active and parked workers](Parallel-dispatch)

In 7 comparisons the lowest two medians differed by at most 1% in
at least one series. In 6, Paslang's interquartile range overlapped
that of Go or Rust. Treat the two 4 KiB reads as practical ties with
Rust. In that run Rust had lower mean and p99 dispatch overhead, and Go
incurred fewer minor page faults in the stack tests. See the
[separate series, dispatch tails and page faults](https://github.com/garacil/paslang/wiki/Ryzen-9-reproduction#both-series)
and the [previous 82 of 96 results](https://github.com/garacil/paslang/blob/64a3fa657b8f0bb066667dd985b0cb5b9f7aa5e1/README.md#benchmarks).

## Data

* [All 96 medians and quartiles](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9.csv) include the previous README line numbers, sample counts, CPU affinity, input and page policy. Rows 283 and 285 previously appeared in prose. The numeric ID is the first source line selected for each measurement.
* [Every round](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) lists the series, launch position, language, unit and result. Exclude negative rounds for warmups. Group by ID and language across series, then take the median and the inclusive 25th and 75th percentiles. Use the original values before rounding.
* [Reproduction files](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-reproduce.tar.gz) include build and measurement scripts, the six additional Rust programs and Cargo lockfile, the earlier row mapping, executable digests and raw logs. SHA-256 `11f6243afd224c144552b9c8fbd19bac8c055f80bf4f9998d4a6048a7c0b5359`.
* [Quartiles by series](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-orders.csv) lists every measurement twice, once in each order.

## Run the comparison

Use an idle Linux amd64 machine with CPUs 0–31 and the same topology. The Ryzen 9 5950X had 16 physical cores, boost disabled and transparent huge pages set to always. Use an installed SDK built from the measured revision under `/usr/local`, Go with the v3 target and the JSON and SIMD experiments, Rust GNU with Cargo, a C compiler, SQLite, Python 3, zstd and GNU coreutils. The test filesystem must allow direct reads. Cargo fetches locked dependencies. The release process and stricter multi-profile checks are documented in the [benchmark harness](Benchmark-Harness).

From a checkout of the [measured revision](https://github.com/garacil/paslang/commit/9064440ab433af5da00aec2688758b5f29fabae6), with the downloaded archive in the parent directory, run

```sh
export R="$PWD"
work=$(mktemp -d)
tar -xzf ../ryzen9-reproduce.tar.gz -C "$work"
cd "$work/reproduction"
bash run.sh
```

The build produces 48 executables per language. The programs use the same cases and inputs. Paslang and Rust use x86-64-v3 or native optimization as specified in the scripts. Go uses GOAMD64=v3. The programs run sequentially after compilation. All three languages share the same logical CPUs within a case. Most use CPU 4. Four-core tests use 0, 2, 4 and 6. The second UDP configuration uses siblings 4 and 20 with one scheduler processor. The pipe producer uses CPU 12. The two 32-CPU stack tests and the 16-worker dispatch can use all logical CPUs. Dispatch uses the default runtime limits.

## How to read the times

Each block of six measured rounds uses all permutations of the languages in a shuffled order. The second series reverses the sequence of rounds and the order within each round. Each workload starts with two warmup rounds except dispatch, which warms up internally. The 12 dispatch processes per language and series each perform 50 warmup calls and 2,000 measured calls. Each process contributes its p50. Each call uses a 100 µs body, a 200 µs gap and a 1,500 µs spin budget. No measured rounds were discarded.

The native launcher measures complete processes from spawn through wait for stacks, maps, trees, channels, task creation, the original numbered suite, retained strings, input records, sockets and UDP. The other programs report their timed region. The checksum has both intervals. For JSON output the RSS runs use the traced peak reader. For input records separate runs use the launcher's wait4 high-water mark, which includes startup overhead. Compare RSS within a row. Every executable exited successfully. The driver compared outputs or checksums after separating timers and runtime counters. For dispatch it checked every pair of timestamps. Timing differences between implementations include their libraries and scheduling choices.

## Both series

Each cell gives **Paslang / Go / Rust**. The final column indicates a lead within 1% or overlapping interquartile ranges in either series. The flags describe variation and do not test statistical significance. The fastest two implementations may be effectively tied. The single-interval XOR cases include timer overhead.

| Workload and unit | First series | Reverse series | Variation |
| --- | ---: | ---: | --- |
| Write 200,000 flat JSON objects, ms | 54.938 / 265.060 / 86.664 | 55.003 / 265.044 / 86.390 | — |
| Write 200,000 nested JSON objects, ms | 74.304 / 279.231 / 85.323 | 73.253 / 279.521 / 84.833 | — |
| Write 200,000 flat JSON objects, KiB | 486 / 2,180 / 2,446 | 484 / 2,184 / 2,456 | — |
| Write 200,000 nested JSON objects, KiB | 484 / 2,190 / 2,430 | 484 / 2,188 / 2,446 | — |
| Scan mixed arguments by index, ms | 11.158 / 22.402 / 13.554 | 11.146 / 22.353 / 13.552 | — |
| Scan grouped arguments by index, ms | 14.885 / 25.341 / 17.973 | 15.154 / 25.818 / 17.988 | — |
| Scan odd arguments by index, ms | 10.551 / 20.087 / 13.927 | 10.529 / 20.110 / 13.909 | — |
| Copy 1 byte, ns/pass | 2.354 / 4.293 / 3.897 | 2.359 / 4.280 / 3.893 | — |
| Copy 128 bytes, ns/pass | 4.477 / 11.050 / 11.013 | 4.487 / 11.037 / 11.001 | — |
| Copy 256 bytes, ns/pass | 5.092 / 11.125 / 10.789 | 5.065 / 11.125 / 10.787 | — |
| Zeroed local array, ns/call | 305.532 / 342.984 / 314.813 | 305.380 / 342.760 / 314.451 | — |
| Pass a scratch array address, ns/call | 3.123 / 343.192 / 12.793 | 3.119 / 342.968 / 12.794 | — |
| Overwrite the entire local array, ns/call | 617.901 / 999.247 / 632.091 | 618.044 / 999.226 / 632.325 | — |
| Two 64 MiB rotations, ms | 14.779 / 22.086 / 16.413 | 14.740 / 22.058 / 16.345 | — |
| Two 192 MiB rotations, ms | 115.493 / 161.903 / 138.478 | 118.349 / 165.157 / 140.931 | — |
| 4 × 16 FMA, depth 2,304, ms | 45.495 / 101.958 / 46.037 | 45.139 / 101.688 / 45.883 | — |
| 4 × 16 FMA, depth 576, ms | 46.005 / 103.144 / 46.296 | 45.800 / 102.890 / 46.205 | ≤1% |
| Forward a global address, ns/call | 1.618 / 3.592 / 1.766 | 1.618 / 3.592 / 1.766 | — |
| Four integers per array, fill phase, ms | 0.1548 / 0.3130 / 0.1672 | 0.1540 / 0.3237 / 0.1673 | — |
| 64 integers per array, fill phase, ms | 0.9382 / 5.647 / 2.399 | 0.9399 / 5.638 / 2.397 | — |
| 64 integers per array, shift and XOR phase, ms | 0.6135 / 2.401 / 0.8972 | 0.6172 / 2.400 / 0.8974 | — |
| 64 integers per array, local pointer, ms | 2.163 / 9.562 / 3.944 | 2.170 / 9.568 / 3.963 | — |
| 64 integers per array, private global pointer, ms | 2.189 / 13.514 / 3.817 | 2.192 / 13.507 / 3.817 | — |
| 1 GiB through two 128 MiB buffers, streaming, ms | 49.967 / 50.758 / 51.417 | 50.243 / 50.841 / 51.512 | overlap |
| 1,024 bytes, one buffer pair, ns/pass | 13.134 / 18.558 / 18.166 | 13.106 / 18.553 / 18.176 | — |
| 64 KiB, one buffer pair, ns/pass | 1,231.844 / 1,298.846 / 1,262.182 | 1,230.900 / 1,296.139 / 1,262.116 | — |
| 65,539 bytes, 4 workers, host THP, ms | 3.891 / 8.892 / 6.296 | 4.000 / 9.086 / 6.348 | — |
| 65,539 bytes, 4 workers, THP off, ms | 5.704 / 10.554 / 6.021 | 5.656 / 10.375 / 6.081 | overlap |
| 65,539 bytes, 1 worker, THP host, ms | 5.217 / 5.907 / 18.757 | 5.194 / 5.827 / 18.776 | — |
| 65,539 bytes, 1 worker, THP off, ms | 17.680 / 20.511 / 18.466 | 17.766 / 20.638 / 18.577 | — |
| 65,535 bytes, 4 workers, THP host, ms | 3.898 / 8.434 / 6.201 | 3.891 / 8.281 / 6.232 | — |
| 65,535 bytes, 4 workers, THP off, ms | 5.677 / 9.763 / 6.285 | 5.671 / 9.743 / 6.126 | — |
| 65,535 bytes, 1 worker, THP host, ms | 5.187 / 5.648 / 18.774 | 5.193 / 5.665 / 18.858 | — |
| 65,535 bytes, 1 worker, THP off, ms | 17.596 / 19.486 / 18.503 | 17.540 / 19.391 / 18.386 | — |
| 4,096 owned copies of long strings, 64 live, ms | 3.141 / 5.497 / 3.522 | 3.138 / 5.464 / 3.544 | — |
| 4,096 long copies into 64 reusable buffers, ms | 2.005 / 2.636 / 3.155 | 2.009 / 2.591 / 3.146 | — |
| 4,096 string copies, published array pointer, last 64 retained, ms | 2.698 / 5.526 / 3.808 | 2.667 / 5.532 / 3.766 | — |
| 4,096 string copies, published array pointer, all retained, ms | 7.163 / 9.797 / 30.921 | 7.104 / 9.685 / 30.449 | — |
| 8 million closures in 64 slots, ms | 33.640 / 199.289 / 97.040 | 33.577 / 199.237 / 97.472 | — |
| 32,768 short requests retained by closures, ms | 1.896 / 4.102 / 4.571 | 1.911 / 4.112 / 4.611 | — |
| 20 descents to a million calls, 1 CPU, ms | 82.626 / 178.440 / 193.119 | 79.064 / 182.613 / 192.331 | — |
| 2,000 tasks × 20,000 calls, 1 CPU, ms | 163.629 / 1,765.545 / 818.710 | 164.693 / 1,727.391 / 815.398 | — |
| 20 descents to a million calls, 32 CPUs, ms | 84.030 / 180.540 / 192.567 | 83.832 / 180.090 / 194.063 | — |
| 2,000 tasks × 20,000 calls, 32 CPUs, ms | 27.418 / 120.298 / 150.074 | 27.978 / 118.973 / 151.113 | — |
| One line over 1 MiB and 63 short lines, 64 record fields, ms | 1.395 / 1.556 / 1.506 | 1.413 / 1.591 / 1.537 | — |
| 32,768 short requests from a regular file, 64 fields per batch, ms | 1.920 / 3.544 / 3.205 | 1.901 / 3.601 / 3.254 | — |
| Short file, peak RSS, KiB | 1,692 / 5,728 / 2,284 | 1,692 / 7,788 / 2,270 | — |
| 4,096 long lines from a regular file, 64 fields per batch, ms | 7.359 / 30.419 / 16.025 | 7.308 / 30.073 / 15.869 | — |
| Long file, peak RSS, KiB | 1,692 / 8,308 / 3,820 | 1,692 / 8,308 / 3,786 | — |
| 4,096 long lines from a pipe, 64 fields per batch, ms | 8.981 / 34.141 / 18.684 | 8.936 / 34.141 / 18.627 | — |
| Launch, compute and join, fresh Rust thread, ns/task | 302.089 / 421.769 / 38,889.963 | 303.403 / 418.891 / 38,080.186 | — |
| 256 in-memory SQLite queries, ms | 90.319 / 91.905 / 90.979 | 90.158 / 91.698 / 90.642 | ≤1%, overlap |
| Last of 16 workers to start, µs | 0.4900 / 0.6150 / 1.095 | 0.4900 / 0.6150 / 1.105 | — |
| Dispatch through return minus one body, µs | 0.8920 / 61.204 / 1.247 | 0.8930 / 61.184 / 1.257 | — |
| Optional C call, compare 16 bytes, ns/call | 2.797 / 70.384 / 2.984 | 2.797 / 69.902 / 2.982 | — |
| Cached 4 KiB positional read, ns/read | 787.861 / 905.101 / 788.408 | 787.748 / 906.035 / 788.875 | ≤1%, overlap |
| Direct 4 KiB positional read, µs/read | 15.280 / 15.933 / 15.312 | 15.307 / 15.961 / 15.315 | ≤1%, overlap |
| 8,192 UDP datagrams of 4 KiB, 1 CPU, ms | 34.119 / 43.078 / 34.712 | 33.828 / 42.909 / 34.519 | — |
| 8,192 UDP datagrams of 4 KiB, 2 SMT siblings, ms | 33.992 / 42.186 / 34.679 | 33.920 / 42.162 / 34.667 | — |
| Embedded text checksum, 125 KiB × 256, loop, ms | 13.383 / 39.211 / 38.843 | 13.393 / 39.204 / 38.828 | — |
| Embedded text checksum, 125 KiB × 256, whole process, ms | 13.765 / 40.117 / 39.532 | 13.766 / 40.118 / 39.515 | — |
| Process startup and one numeric pass, ms | 0.3853 / 0.9745 / 0.7331 | 0.3779 / 0.9646 / 0.7162 | — |
| 33,554,432 integer conversions and additions, ms | 30.246 / 31.181 / 30.551 | 30.225 / 31.143 / 30.537 | — |
| 250,000 channel receives into record fields, ms | 7.704 / 19.221 / 10.534 | 7.692 / 19.171 / 10.499 | — |
| 128,000 socket echoes, 4 CPUs, ms | 252.784 / 290.770 / 362.690 | 251.021 / 294.441 / 369.832 | — |
| 1 GiB through two reused 64 KiB buffers, ms | 20.165 / 20.869 / 20.589 | 20.157 / 20.900 / 20.599 | — |
| 400,128 requests to 16 parked handlers, 4 CPUs, ms | 364.204 / 370.658 / 3,089.322 | 369.901 / 371.538 / 3,062.458 | ≤1%, overlap |
| Four page readers, 1 CPU, scheduler limit 4, ms | 49.130 / 54.209 / 81.752 | 49.156 / 54.656 / 83.131 | — |
| Four page readers, 1 CPU, scheduler limit 1, ms | 41.726 / 48.098 / 81.908 | 41.574 / 48.050 / 83.204 | — |
| Four page readers, 4 CPUs, scheduler limit 4, ms | 24.552 / 37.254 / 26.697 | 24.414 / 37.358 / 26.357 | — |
| 64 request lines read into record fields, ms | 0.4234 / 0.9715 / 0.7456 | 0.4228 / 1.014 / 0.7480 | — |
| 4,096 fresh 69-byte strings, ms | 0.4525 / 1.042 / 0.7915 | 0.4551 / 1.064 / 0.8022 | — |
| 4,096 long strings retained by reference, ms | 0.5636 / 1.183 / 1.384 | 0.5672 / 1.184 / 1.382 | — |
| 4,096 private string copies, last 64 retained, ms | 2.672 / 5.438 / 3.742 | 2.644 / 5.464 / 3.821 | — |
| 4,096 private string copies, all retained, host THP, ms | 7.042 / 9.765 / 30.829 | 7.058 / 9.678 / 30.361 | — |
| 4,096 copies, last 64 and an older character pointer, ms | 2.660 / 5.563 / 3.960 | 2.604 / 5.592 / 3.845 | — |
| All 4,096 strings and one character pointer, ms | 7.073 / 9.807 / 30.884 | 7.027 / 9.798 / 30.854 | — |
| 4,096 private string copies, all retained, THP off, ms | 29.750 / 34.609 / 30.275 | 30.093 / 34.840 / 30.629 | — |
| XOR through 2 billion, including timer, ms | 0.000630 / 592.800 / 74.143 | 0.000640 / 592.937 / 74.119 | — |
| XOR through 2 billion, global counter, including timer, ms | 0.000630 / 1,185.294 / 74.143 | 0.000630 / 1,185.310 / 74.152 | — |
| XOR over 20,000 varying intervals, ms | 0.0509 / 291.609 / 36.849 | 0.0509 / 291.608 / 36.849 | — |
| 100,000 array sums, 205,551,227 integers, ms | 8.008 / 122.806 / 14.967 | 8.001 / 122.715 / 8.758 | — |
| Append 20 million integers and sum them, ms | 31.273 / 160.665 / 35.504 | 31.597 / 164.591 / 35.696 | — |
| Parse seven JSON files and count values, 10 passes, ms | 247.913 / 503.775 / 326.242 | 247.570 / 506.852 / 325.717 | — |
| Parse 200,000 HTTP/1.1 requests with bodies, ms | 150.983 / 451.103 / 164.456 | 150.865 / 451.447 / 165.165 | — |
| b4chan, one million round trips, ms | 83.206 / 302.818 / 15,143.065 | 83.215 / 303.629 / 13,735.564 | — |
| b5map, integer keys, ms | 81.414 / 129.623 / 90.350 | 81.623 / 126.933 / 88.348 | — |
| b7narrow, narrow integers, ms | 200.487 / 358.174 / 240.252 | 200.564 / 358.437 / 240.427 | — |
| b8ptr, 32 MiB buffer and linked list, ms | 69.885 / 100.077 / 84.600 | 69.524 / 100.247 / 86.700 | — |
| b3spawn, one million tasks, ms | 42.011 / 528.111 / 316.540 | 43.136 / 531.423 / 319.402 | — |
| b6smap, string keys, ms | 312.747 / 394.487 / 346.729 | 314.238 / 394.957 / 347.210 | — |
| b2str, string construction, ms | 57.337 / 102.784 / 125.095 | 57.330 / 102.816 / 124.544 | — |
| b11tree, B+ tree with one million keys, ms | 239.183 / 318.294 / 306.692 | 238.696 / 320.588 / 305.435 | — |
| b1loop, arithmetic loop, ms | 887.377 / 889.707 / 887.828 | 887.484 / 889.870 / 887.892 | ≤1% |
| b10rot, 100 million xoshiro256 outputs, ms | 89.080 / 90.110 / 95.397 | 89.080 / 90.099 / 95.365 | — |
| b9hash, SHA-256 and CRC-32C over 1 MiB, ms | 51.428 / 53.789 / 51.807 | 51.463 / 53.856 / 51.766 | ≤1% |

## Dispatch latency

Mean and p99 use all 24,000 calls per language in each series. The last worker to start and the overhead through return measure different intervals. Values are in µs in Paslang / Go / Rust order.

| Series | Interval | Mean | p99 |
| --- | --- | ---: | ---: |
| First | Last start | 1.907 / 2.045 / 1.176 | 10.990 / 1.600 / 1.790 |
| First | Return minus body | 3.054 / 49.956 / 1.398 | 22.452 / 73.353 / 3.012 |
| Reverse | Last start | 1.945 / 2.033 / 1.225 | 9.850 / 1.660 / 1.810 |
| Reverse | Return minus body | 3.067 / 49.730 / 1.413 | 21.822 / 74.084 / 2.962 |

Paslang had the lowest median in both dispatch tests. The last worker started sooner at p99 in Go, while Rust had the lowest mean time to the last start and the lowest mean and p99 overhead through return.

## Minor faults

Median minor page faults per process in Paslang / Go / Rust order. These counters include startup and are separate from elapsed time.

| Workload | First series | Reverse series |
| --- | ---: | ---: |
| 20 descents to a million calls, 1 CPU | 2,166 / 160.5 / 7,898 | 2,166.5 / 159 / 7,899 |
| 2,000 tasks × 20,000 calls, 1 CPU | 474 / 131 / 316,392.5 | 482 / 130.5 / 316,391 |
| 20 descents to a million calls, 32 CPUs | 2,183 / 186.5 / 7,900 | 2,183 / 187 / 7,900 |
| 2,000 tasks × 20,000 calls, 32 CPUs | 5,487 / 286 / 316,371 | 5,448 / 277.5 / 316,371 |
| Two 64 MiB rotations | 883 / 486 / 736.5 | 883 / 484 / 735.5 |
| Two 192 MiB rotations | 108,194 / 107,908.5 / 107,278 | 111,771 / 111,226 / 110,348 |
| b3spawn, one million tasks | 83.5 / 1,226.5 / 64,033 | 82 / 1,258 / 64,032.5 |

The stack programs finished sooner in Paslang in both series. Go incurred fewer minor faults in all four cases. For the 192 MiB rotations the number of faults was much higher than for 64 MiB in all three languages. The counts alone do not identify the cause.

## Positional reads

We paired Paslang and Rust within each round and calculated the median difference in nanoseconds per read (Paslang minus Rust). The ranges are the 2.5th and 97.5th percentiles from 5,000 bootstrap resamples of the 120 pairs in each series. Differences of medians and medians of differences can have different signs.

| Series | 4 KiB read | Paired median (ns) | 95% interval (ns) |
| --- | --- | ---: | ---: |
| First | Cached | 0.62 | -1.56 to 2.40 |
| First | Direct | -16.45 | -44.25 to 1.17 |
| Reverse | Cached | -0.67 | -1.73 to 0.14 |
| Reverse | Direct | -30.46 | -58.80 to -13.49 |

## Additional Rust implementations

Six older workloads originally compared only against Go. Their Rust sources are included with the reproduction files. The other Rust programs come from the measured source tree.

* **b3spawn** starts one million Tokio tasks on one thread. Each increments a shared counter under a mutex and the last wakes the caller. The separate launch-and-join test starts fresh OS threads.
* **b4chan** uses two zero-capacity standard library channels and one worker thread pinned to the same CPU as the sender. Two OS threads exchange a million messages and replies. The cost of this scheduling model is part of the result.
* **b11tree** uses 32-key B+ tree nodes, the same splits, key sequence, searches and leaf traversal as Go. Indices link the owned nodes.
* **b9hash** uses the sha2 and crc32c crates, with 64 SHA-256 and 256 CRC-32C passes over the changing 1 MiB buffer.
* **b34json** parses the seven files with serde_json ten times and counts all values using an explicit stack.
* **b42http** uses httparse and http, constructs requests, consumes fixed-length and chunked bodies and checks the same total. This exercises the six valid inputs only.

Matching checksums establish agreement on these workloads. Results apply to these builds and inputs on this host. They do not establish a general ranking of compilers or libraries.
