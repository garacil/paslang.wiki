# Terminal sessions on loopback

[Performance grid](Performance-grid) · [Reproduction steps](https://github.com/garacil/paslang/blob/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51/scripts/bench/servers/termd-rust/README.md) · [All 384 processes](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-termd.csv)

Each client checks a greeting, a name change, an echo, an unknown
command and a farewell. Each session has a separate writer with a
64-line channel. The server counts the quit before sending `bye`.

The Ryzen 9 5950X ran all 24 orders of the four builds on 23 December
2026. Each cell shows the median of 24 runs. Time and peak resident
memory include the clients and server in the same process.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Time (ms) | 67.11 | **34.11** | 122.59 | 99.30 |
| native | 2,000 | Peak (MiB) | 31.41 | **4.68** | 51.28 | 4.98 |
| native | 10,000 | Time (ms) | 291.60 | **172.52** | 4,171.44 | 4,153.95 |
| native | 10,000 | Peak (MiB) | 92.25 | **10.93** | 146.21 | 13.22 |
| base | 2,000 | Time (ms) | 69.01 | **33.85** | 118.84 | 98.08 |
| base | 2,000 | Peak (MiB) | 35.71 | **4.62** | 51.42 | 4.96 |
| base | 10,000 | Time (ms) | 285.82 | **168.48** | 2,188.03 | 4,157.68 |
| base | 10,000 | Peak (MiB) | 87.21 | **12.03** | 147.33 | 13.22 |

Paslang took the least time and memory at both loads in both
profiles. At 10,000 sessions on native, peak memory fell by 81.32 MiB
from the previous build and was 2.29 MiB below Rust. Go had fewer
minor faults at 10,000 sessions.

The 10,000-client burst can fill the TCP accept queue. Elapsed
times include retries. The counts are total clients launched.
The number active at once depends on scheduling.
These runs are separate from the 96 comparisons in the performance grid.

[Previous report](https://github.com/garacil/paslang/wiki/Terminal-sessions/574540970627939b17a7a9f76f86aa1ba40029e4)

## What changed

Each session registers a guest name in a shared map under a mutex.
The writer closes the socket after draining the channel. Paslang
can then reuse the record and channel for a new guest. The cache
holds at most 64 idle records. The server removes the old guest
before sending the end marker. Broadcast holds the map lock through
each send. A writer can only return a record after its last message.

Clients can make up to five connection attempts. Each greeting has
a three-second deadline. Go uses goroutines and buffered channels.
Rust uses Tokio tasks and bounded channels. None of the clients
broadcast during the timed run.

Paslang now yields earlier during bursts when many tasks are waiting
for I/O. It can reuse finished tasks sooner. Initial stacks come from
16 KiB blocks per scheduler processor. New amd64 tasks can start
with more stack space when multiple I/O waits are outstanding.
Each client still has its own task and performs the same requests.

## Measurements

The [previous build](https://github.com/garacil/paslang/commit/3e8c2964b07d2ed6076d9bedb885d31861068cf7) and
[new build](https://github.com/garacil/paslang/commit/c1f9735b8c9e99ea3c04570dc4955b7da3b76f51) each ran their own client
and server. Linux 7.3.8 exposed 32 logical CPUs. Go 1.27.5 used
v3 and Rust 1.100.1 used native tuning for the native comparison.
Base used Go v1 and Rust x86-64. Each program ran six times in
each position per load and profile. No samples were dropped.
The TCP counters cover the whole host. No process had a major fault.

| Profile | Sessions | Measure | Previous Paslang | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| native | 2,000 | Minor faults | 6,801.0 | **1,163.5** | 1,409.5 | 1,213.0 |
| native | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| native | 10,000 | Minor faults | 15,660.5 | 3,776.5 | **3,276.0** | 3,907.0 |
| native | 10,000 | SYN retries | 0.0 | 0.0 | 5,713.0 | 5,866.0 |
| base | 2,000 | Minor faults | 6,747.0 | **1,148.0** | 1,376.0 | 1,217.5 |
| base | 2,000 | SYN retries | 0.0 | 0.0 | 0.0 | 0.0 |
| base | 10,000 | Minor faults | 16,294.0 | 3,909.5 | **3,484.0** | 3,865.0 |
| base | 10,000 | SYN retries | 0.0 | 0.0 | 5,723.0 | 5,890.0 |

## Differences

Each entry subtracts the reference median from Paslang's median.
Percentages use that reference as the denominator. Negative values
favor Paslang. The peer is the better result of Go and Rust for
that measurement.

| Profile | Sessions | Measure | Change from previous | Change from best peer | Peer |
| --- | ---: | --- | ---: | ---: | --- |
| native | 2,000 | Time (ms) | -32.99 (-49.2%) | -65.18 (-65.6%) | Rust |
| native | 2,000 | Peak (MiB) | -26.74 (-85.1%) | -0.30 (-6.0%) | Rust |
| native | 2,000 | Minor faults | -5,637.5 (-82.9%) | -49.5 (-4.1%) | Rust |
| native | 10,000 | Time (ms) | -119.08 (-40.8%) | -3,981.43 (-95.8%) | Rust |
| native | 10,000 | Peak (MiB) | -81.32 (-88.2%) | -2.29 (-17.3%) | Rust |
| native | 10,000 | Minor faults | -11,884.0 (-75.9%) | +500.5 (+15.3%) | Go |
| base | 2,000 | Time (ms) | -35.16 (-51.0%) | -64.23 (-65.5%) | Rust |
| base | 2,000 | Peak (MiB) | -31.09 (-87.1%) | -0.33 (-6.7%) | Rust |
| base | 2,000 | Minor faults | -5,599.0 (-83.0%) | -69.5 (-5.7%) | Rust |
| base | 10,000 | Time (ms) | -117.33 (-41.1%) | -2,019.54 (-92.3%) | Go |
| base | 10,000 | Peak (MiB) | -75.18 (-86.2%) | -1.19 (-9.0%) | Rust |
| base | 10,000 | Minor faults | -12,384.5 (-76.0%) | +425.5 (+12.2%) | Go |

## Independent Go check

The [full record](https://raw.githubusercontent.com/wiki/garacil/paslang/p879-servers.json) covers all 16 cases,
including DNS. All passed both limits of 0.99. The benchmark alternates
Go and Paslang for three rounds. Time uses the median of paired ratios.
Memory uses the ratio of medians from separate traced processes.
Here the base profile disables optional CPU features on the same
Go v3 executable.

| Profile | Sessions | Paslang ms | Go ms | Time ratio | Paslang MiB | Go MiB | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| native | 2,000 | 41.82 | 112.03 | 0.367 | 6.81 | 40.32 | 0.169 |
| native | 10,000 | 174.38 | 4166.27 | 0.042 | 14.81 | 145.18 | 0.102 |
| base | 2,000 | 41.29 | 111.52 | 0.370 | 6.74 | 43.77 | 0.154 |
| base | 10,000 | 182.11 | 4183.97 | 0.044 | 14.93 | 150.47 | 0.099 |
