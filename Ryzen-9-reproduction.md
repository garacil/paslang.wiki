# Reproducing the Ryzen 9 comparison

[Performance grid](Performance-grid) · [Programs at the measured revision](https://github.com/garacil/paslang/tree/5baaddd5501bc72dbcf49a1c85acbb682a953abc/scripts/bench) · [Older tables](https://github.com/garacil/paslang/blob/5baaddd5501bc72dbcf49a1c85acbb682a953abc/README.md#benchmarks)

On **22 December 2026**, we reran the workloads from all five README tables on one
**AMD Ryzen 9 5950X** with Linux 7.3.8, Go 1.27.5 and Rust 1.100.1.
[Paslang at `5baaddd5`](https://github.com/garacil/paslang/commit/5baaddd5501bc72dbcf49a1c85acbb682a953abc)
recorded the lowest median in **82 of 96 measurements**.
Rust led in **11** and Go in **3**.

The 118 original rows covered 94 distinct measurements. We counted
repeated workloads once and added two cases previously described in
the text, a global address and the vector loop at depth 576.
The tables include 92 timings and four peak memory readings. A lower
value is better. **Bold** marks the lowest median. In 4 rows the
two lowest medians differ by at most 1%. Small leads can reverse on
another run. The 192 MiB rotations and the oversized line changed
leaders between series. Both series count toward the reported medians.

[The 14 cases where Go or Rust led](https://github.com/garacil/paslang/wiki/Ryzen-9-reproduction#remaining-performance-gaps)

## Data

* [All 96 medians and quartiles](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9.csv) include the previous README line numbers, sample counts, CPU affinity, input and page policy. Rows 283 and 285 previously appeared in prose. The numeric ID is the first source line selected for each measurement.
* [Every round](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-samples.csv) lists the series, launch position, language, unit and result. Exclude negative rounds for warmups. Group by ID and language across series, then take the median and the inclusive 25th and 75th percentiles. Use the original values before rounding.
* [Reproduction files](https://raw.githubusercontent.com/wiki/garacil/paslang/ryzen9-reproduce.tar.gz) include build and measurement scripts, the six additional Rust programs and Cargo lockfile, the earlier row mapping, executable digests and raw logs. SHA-256 `a196b055acbf1d0086efc410493b5188c5aace742ef4cdc309241136163aa50c`.

## Remaining performance gaps

P874 tracks the 14 measurements in which Go or Rust recorded a lower median. The final column shows how much Paslang time would need to fall to match the faster reference on this run. A new measurement is needed after any change.

| Workload and unit | Paslang | Go | Rust | Reduction to match |
| --- | ---: | ---: | ---: | ---: |
| Append 20 million integers and sum them, ms | 908.753 | 99.640 | **36.110** | 96.03% |
| b5map, integer keys, ms | 330.854 | 130.038 | **91.003** | 72.49% |
| b3spawn, one million tasks, ms | 1,053.992 | 535.887 | **315.904** | 70.03% |
| Parse 200,000 HTTP/1.1 requests with bodies, ms | 536.210 | 450.673 | **165.083** | 69.21% |
| b11tree, B+ tree with one million keys, ms | 781.249 | 320.887 | **308.432** | 60.52% |
| b6smap, string keys, ms | 564.400 | 403.943 | **343.415** | 39.15% |
| b2str, string construction, ms | 160.923 | **102.838** | 127.613 | 36.09% |
| All 4,096 strings and one character pointer, ms | 13.418 | **9.922** | 30.930 | 26.05% |
| b7narrow, narrow integers, ms | 282.160 | 358.711 | **240.523** | 14.76% |
| 128,000 socket echoes, 4 CPUs, ms | 316.416 | **290.710** | 368.733 | 8.12% |
| b9hash, SHA-256 and CRC-32C over 1 MiB, ms | 54.795 | 54.108 | **51.814** | 5.44% |
| 4 × 16 FMA, depth 576, ms | 47.529 | 102.905 | **46.244** | 2.70% |
| Forward a global address, ns/call | 1.784 | 3.595 | **1.766** | 1.04% |
| 4 × 16 FMA, depth 2,304, ms | 46.133 | 101.727 | **45.928** | 0.44% |

## Run the comparison

Use an idle Linux amd64 machine with CPUs 0–31 and the same topology. The Ryzen 9 5950X had 16 physical cores, boost disabled and transparent huge pages set to always. Use an installed SDK built from the measured revision under `/usr/local`, Go with the v3 target and the JSON and SIMD experiments, Rust GNU with Cargo, a C compiler, SQLite, Python 3, zstd and GNU coreutils. The test filesystem must allow direct reads. Cargo fetches locked dependencies. The release process and stricter multi-profile checks are documented in the [benchmark harness](Benchmark-Harness).

From a checkout of the [measured revision](https://github.com/garacil/paslang/commit/5baaddd5501bc72dbcf49a1c85acbb682a953abc), with the downloaded archive in the parent directory, run

```sh
export R="$PWD"
work=$(mktemp -d)
tar -xzf ../ryzen9-reproduce.tar.gz -C "$work"
cd "$work/reproduction"
bash run.sh
```

The build produces 48 executables per language. The programs use the same cases and inputs. Paslang and Rust use x86-64-v3 or native optimization as specified in the scripts. Go uses GOAMD64=v3. The programs run sequentially after compilation. All three languages share the same logical CPUs within a case. Most use CPU 4. Four-core tests use 0, 2, 4 and 6. The second UDP configuration uses siblings 4 and 20 with one scheduler processor. The pipe producer uses CPU 12. The two 32-CPU stack tests and the 16-worker dispatch can use all logical CPUs. Dispatch uses the default runtime limits.

## How to read the times

The driver rotates the three programs through shuffled permutations in groups of six. Each case normally starts with two warmup rounds. The parked handlers run one warmup and seven measured rounds. For dispatch, each of six processes per language runs 50 warmup calls and 2,000 measured calls. The grid reports the median of those six per-process p50s. The 100 µs bodies, 200 µs gap and 1,500 µs spin budget are identical. Over all 12,000 calls per language, mean overhead was 3.875 / 48.945 / 1.997 µs and p99 was 25.363 / 72.374 / 3.792 µs in Paslang / Go / Rust order.

The native launcher measures complete processes from spawn through wait for stacks, maps, trees, channels, task creation, the original numbered suite, retained strings, input records, sockets and UDP. The other programs report their timed region. The checksum has both intervals. For JSON output the RSS runs use the traced peak reader. For input records separate runs use the launcher's wait4 high-water mark, which includes startup overhead. Compare RSS within a row. Every executable exited successfully. The driver compared outputs or checksums after separating timers and runtime counters. For dispatch it checked every pair of timestamps. Timing differences between implementations include their libraries and scheduling choices.

## Checks for variation

We repeated a case once when the first two medians differed by at most 1% of the lower one or when any interquartile range exceeded 20% of its median. Both series count equally. No runs were removed. The columns give **Paslang / Go / Rust** in the stated unit. The last column uses all measured rounds together. The lowest median changed between series in 2 cases.

| Workload and unit | First series | Second series | Lowest pooled median |
| --- | ---: | ---: | --- |
| Two 192 MiB rotations, ms | 271.563 / 123.055 / 102.724 | 44.138 / 65.208 / 49.601 | Paslang |
| 4 × 16 FMA, depth 2,304, ms | 46.099 / 101.713 / 46.071 | 46.189 / 101.739 / 45.855 | Rust |
| 65,539 bytes, 4 workers, THP off, ms | 5.784 / 10.777 / 6.072 | 5.943 / 11.178 / 7.118 | Paslang |
| 65,535 bytes, 4 workers, THP off, ms | 5.532 / 9.707 / 6.220 | 5.574 / 10.019 / 6.093 | Paslang |
| One line over 1 MiB and 63 short lines, 64 record fields, ms | 1.499 / 1.611 / 1.497 | 1.469 / 1.598 / 1.471 | Paslang |
| Short file, peak RSS, KiB | 1,692 / 7,788 / 2,284 | 1,692 / 5,732 / 2,262 | Paslang |
| Cached 4 KiB positional read, ns/read | 773.827 / 910.514 / 778.936 | 778.588 / 920.030 / 793.816 | Paslang |
| Direct 4 KiB positional read, µs/read | 15.253 / 15.918 / 15.327 | 15.262 / 16.016 / 15.306 | Paslang |
| 100,000 array sums, 205,551,227 integers, ms | 9.396 / 122.871 / 14.987 | 9.429 / 123.649 / 14.962 | Paslang |
| Append 20 million integers and sum them, ms | 908.798 / 141.014 / 36.194 | 908.615 / 94.278 / 35.980 | Rust |
| b1loop, arithmetic loop, ms | 887.656 / 889.826 / 888.031 | 887.493 / 890.042 / 888.075 | Paslang |

The 192 MiB rotations showed large variation in the first series. The raw logs retain elapsed time, page faults and RSS. These observations alone cannot identify the cause. The XOR programs can compute the answer directly from the endpoints. Their small elapsed times include timer overhead.

## Additional Rust implementations

Six older workloads originally compared only against Go. Their Rust sources are included with the reproduction files. The other Rust programs come from the measured source tree.

* **b3spawn** starts one million Tokio tasks on one thread. Each increments a shared counter under a mutex and the last wakes the caller. The separate launch-and-join test starts fresh OS threads.
* **b4chan** uses two zero-capacity standard library channels and one worker thread pinned to the same CPU as the sender. Two OS threads exchange a million messages and replies. The cost of this scheduling model is part of the result.
* **b11tree** uses 32-key B+ tree nodes, the same splits, key sequence, searches and leaf traversal as Go. Indices link the owned nodes.
* **b9hash** uses the sha2 and crc32c crates, with 64 SHA-256 and 256 CRC-32C passes over the changing 1 MiB buffer.
* **b34json** parses the seven files with serde_json ten times and counts all values using an explicit stack.
* **b42http** uses httparse and http, constructs requests, consumes fixed-length and chunked bodies and checks the same total. This exercises the six valid inputs only.

Matching checksums establish agreement on these workloads. Results apply to these builds and inputs on this host. They do not establish a general ranking of compilers or libraries.
