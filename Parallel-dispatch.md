# Dispatch to 16 workers on the Ryzen 9 5950X

[Measured revision](https://github.com/garacil/paslang/commit/c82e96ce8c57b8bf5104dcbc569a37aee4ef775f) · [Programs and commands](https://github.com/garacil/paslang/tree/c82e96ce8c57b8bf5104dcbc569a37aee4ef775f/scripts/bench/parallelfor) · [Raw samples](https://raw.githubusercontent.com/wiki/garacil/paslang/dispatch-p859.tar.gz) · [Performance grid](Performance-grid)

The 23 December 2026 scheduler comparison used Linux 7.3.8, Go 1.27.5,
Rust 1.100.1 and the Paslang revision linked above. All programs could
use all 32 logical processors. No other benchmark or suite ran during
measurement. The original [96 comparisons](Ryzen-9-reproduction) used
the preceding compiler.

The caller handles one of 16 equal tasks. Last start measures the delay
until the last task begins. Return minus body measures the entire call
less one nominal body duration. Both include scheduling delays. Times
are in µs. Bold marks the smallest value in a row.

## Repeated warm calls

The 100 µs body follows a 200 µs pause. Each series uses all six orders
twice. Each process contributes 2,000 calls after 50 warmup calls.
The second series reverses both the rounds and the program order.
Each row pools the individual calls indicated by the series column.

| Series | Interval | Statistic | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: |
| First | Last start | p50 | **0.500** | 0.610 | 1.120 |
| First | Last start | mean | **0.586** | 2.487 | 1.200 |
| First | Last start | p99 | **1.010** | 2.420 | 1.860 |
| First | Return minus body | p50 | **0.922** | 61.144 | 1.262 |
| First | Return minus body | mean | **1.021** | 49.869 | 1.380 |
| First | Return minus body | p99 | **2.132** | 73.724 | 2.812 |
| Reverse | Last start | p50 | **0.500** | 0.610 | 1.130 |
| Reverse | Last start | mean | **0.598** | 2.075 | 1.205 |
| Reverse | Last start | p99 | **1.050** | 1.650 | 1.920 |
| Reverse | Return minus body | p50 | **0.912** | 61.134 | 1.282 |
| Reverse | Return minus body | mean | **1.029** | 49.664 | 1.496 |
| Reverse | Return minus body | p99 | **2.502** | 73.744 | 2.862 |
| Both | Last start | p50 | **0.500** | 0.610 | 1.130 |
| Both | Last start | mean | **0.592** | 2.281 | 1.203 |
| Both | Last start | p99 | **1.021** | 1.940 | 1.890 |
| Both | Return minus body | p50 | **0.913** | 61.143 | 1.272 |
| Both | Return minus body | mean | **1.025** | 49.766 | 1.438 |
| Both | Return minus body | p99 | **2.292** | 73.724 | 2.862 |

## All pauses

These separate runs use the standard rotation of the three programs
and a second run with reversed starting order. Both runs omit the first
50 calls per process. Each row pools 4,000 calls per language for
pauses through 700 µs and 600 for the longer pauses. The spin budget
is 1,500 µs. A worker can be descheduled at any time.

### 20 µs bodies

| Pause | Interval | Statistic | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: |
| 0 µs | Last start | p50 | **0.470** | 0.610 | 1.120 |
| 0 µs | Last start | mean | **0.496** | 0.909 | 1.240 |
| 0 µs | Last start | p99 | **0.780** | 1.270 | 4.370 |
| 0 µs | Return minus body | p50 | **0.801** | 60.921 | 1.281 |
| 0 µs | Return minus body | mean | **0.918** | 49.492 | 1.573 |
| 0 µs | Return minus body | p99 | **2.841** | 69.632 | 10.411 |
| 50 µs | Last start | p50 | **0.480** | 0.600 | 1.080 |
| 50 µs | Last start | mean | **0.602** | 1.248 | 1.268 |
| 50 µs | Last start | p99 | **1.150** | 4.040 | 1.880 |
| 50 µs | Return minus body | p50 | **0.801** | 60.982 | 1.230 |
| 50 µs | Return minus body | mean | **1.041** | 51.262 | 1.413 |
| 50 µs | Return minus body | p99 | 6.300 | 77.702 | **2.650** |
| 100 µs | Last start | p50 | **0.480** | 0.590 | 1.180 |
| 100 µs | Last start | mean | **0.576** | 0.754 | 1.211 |
| 100 µs | Last start | p99 | 1.440 | **1.410** | 2.110 |
| 100 µs | Return minus body | p50 | **0.811** | 61.032 | 1.321 |
| 100 µs | Return minus body | mean | **1.031** | 51.020 | 1.408 |
| 100 µs | Return minus body | p99 | 6.661 | 69.712 | **5.250** |
| 200 µs | Last start | p50 | **0.490** | 0.610 | 1.070 |
| 200 µs | Last start | mean | **0.569** | 1.605 | 1.142 |
| 200 µs | Last start | p99 | **1.020** | 2.360 | 1.900 |
| 200 µs | Return minus body | p50 | **0.871** | 61.072 | 1.200 |
| 200 µs | Return minus body | mean | **0.977** | 49.748 | 1.338 |
| 200 µs | Return minus body | p99 | **2.821** | 75.342 | 4.070 |
| 700 µs | Last start | p50 | **0.540** | 0.690 | 1.080 |
| 700 µs | Last start | mean | **0.628** | 2.181 | 1.532 |
| 700 µs | Last start | p99 | **1.310** | 5.310 | 1.831 |
| 700 µs | Return minus body | p50 | **0.970** | 61.531 | 1.260 |
| 700 µs | Return minus body | mean | **1.082** | 45.107 | 1.761 |
| 700 µs | Return minus body | p99 | **2.190** | 75.622 | 4.320 |
| 8 ms | Last start | p50 | **14.980** | 113.512 | 15.091 |
| 8 ms | Last start | mean | **16.541** | 116.412 | 17.788 |
| 8 ms | Last start | p99 | 31.441 | 160.384 | **29.761** |
| 8 ms | Return minus body | p50 | **15.311** | 182.084 | 15.351 |
| 8 ms | Return minus body | mean | **16.906** | 189.891 | 18.096 |
| 8 ms | Return minus body | p99 | 31.632 | 249.586 | **30.391** |
| 30 ms | Last start | p50 | **31.030** | 226.164 | 32.931 |
| 30 ms | Last start | mean | **77.472** | 265.873 | 127.692 |
| 30 ms | Last start | p99 | **380.198** | 593.843 | 398.288 |
| 30 ms | Return minus body | p50 | **31.411** | 297.987 | 33.221 |
| 30 ms | Return minus body | mean | **78.736** | 347.864 | 131.344 |
| 30 ms | Return minus body | p99 | **384.039** | 1006.353 | 410.650 |

### 100 µs bodies

| Pause | Interval | Statistic | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: |
| 0 µs | Last start | p50 | **0.470** | 0.580 | 1.061 |
| 0 µs | Last start | mean | **0.646** | 1.651 | 1.259 |
| 0 µs | Last start | p99 | **5.640** | 6.130 | 6.201 |
| 0 µs | Return minus body | p50 | **0.812** | 61.054 | 1.192 |
| 0 µs | Return minus body | mean | **1.306** | 50.636 | 1.959 |
| 0 µs | Return minus body | p99 | 12.182 | 90.485 | **11.812** |
| 50 µs | Last start | p50 | **0.490** | 0.620 | 1.070 |
| 50 µs | Last start | mean | **0.549** | 1.754 | 1.179 |
| 50 µs | Last start | p99 | **1.010** | 3.621 | 1.830 |
| 50 µs | Return minus body | p50 | **0.822** | 61.234 | 1.192 |
| 50 µs | Return minus body | mean | **0.955** | 50.172 | 1.444 |
| 50 µs | Return minus body | p99 | **3.882** | 89.585 | 5.292 |
| 100 µs | Last start | p50 | **0.490** | 0.610 | 1.080 |
| 100 µs | Last start | mean | **0.608** | 1.662 | 1.167 |
| 100 µs | Last start | p99 | **1.060** | 1.960 | 1.680 |
| 100 µs | Return minus body | p50 | **0.852** | 61.043 | 1.213 |
| 100 µs | Return minus body | mean | **1.015** | 49.390 | 1.345 |
| 100 µs | Return minus body | p99 | **2.502** | 75.003 | 3.112 |
| 200 µs | Last start | p50 | **0.500** | 0.630 | 1.120 |
| 200 µs | Last start | mean | **0.625** | 2.447 | 1.535 |
| 200 µs | Last start | p99 | **1.240** | 3.220 | 1.940 |
| 200 µs | Return minus body | p50 | **0.912** | 61.144 | 1.272 |
| 200 µs | Return minus body | mean | **1.050** | 47.894 | 1.716 |
| 200 µs | Return minus body | p99 | 5.172 | 83.144 | **3.232** |
| 700 µs | Last start | p50 | **0.550** | 0.690 | 1.120 |
| 700 µs | Last start | mean | **0.621** | 3.327 | 1.181 |
| 700 µs | Last start | p99 | **1.170** | 4.670 | 1.950 |
| 700 µs | Return minus body | p50 | **0.992** | 61.424 | 1.292 |
| 700 µs | Return minus body | mean | **1.070** | 42.858 | 1.394 |
| 700 µs | Return minus body | p99 | 2.502 | 81.194 | **2.252** |
| 8 ms | Last start | p50 | **13.960** | 109.683 | 15.551 |
| 8 ms | Last start | mean | **14.984** | 113.577 | 17.330 |
| 8 ms | Last start | p99 | **27.521** | 148.843 | 40.681 |
| 8 ms | Return minus body | p50 | **14.292** | 178.916 | 15.773 |
| 8 ms | Return minus body | mean | **15.472** | 195.234 | 19.963 |
| 8 ms | Return minus body | p99 | **28.393** | 837.170 | 44.693 |
| 30 ms | Last start | p50 | **31.421** | 232.755 | 229.195 |
| 30 ms | Last start | mean | **90.832** | 264.158 | 148.117 |
| 30 ms | Last start | p99 | 717.966 | 578.383 | **388.178** |
| 30 ms | Return minus body | p50 | **31.983** | 313.159 | 236.118 |
| 30 ms | Return minus body | mean | **100.241** | 361.705 | 154.728 |
| 30 ms | Return minus body | p99 | 1530.966 | 1622.918 | **398.581** |


## Repeat after 30 ms

A small number of long calls changed the upper percentiles substantially.
We repeated the 100 µs body after 30 ms in all six program orders,
50 warmup calls then 300 measured calls per process. This separate
check includes 1,800 calls per language. The original two orders are
still included in the table above.

| Pause | Interval | Statistic | Paslang | Go | Rust |
| ---: | --- | --- | ---: | ---: | ---: |
| 30 ms | Last start | p50 | **31.561** | 232.414 | 40.941 |
| 30 ms | Last start | mean | **90.358** | 264.229 | 141.426 |
| 30 ms | Last start | p99 | **371.138** | 569.790 | 392.466 |
| 30 ms | Return minus body | p50 | **32.033** | 310.857 | 41.312 |
| 30 ms | Return minus body | mean | **95.628** | 349.282 | 148.982 |
| 30 ms | Return minus body | p99 | **390.538** | 894.526 | 406.939 |

## Controls

These controls use one pass through the same durations. Manual creates
15 fresh pasroutines for each call. Condition broadcasts to persistent
pasroutines through a mutex and condition variable. The C program keeps
all 15 helpers spinning through the entire pause. It provides a latency
reference at a different CPU cost. Entries show last start / return
minus body, both medians in µs.

| Body | Pause | Manual | Condition | C spinning |
| ---: | ---: | ---: | ---: | ---: |
| 20 µs | 0 µs | 33.091 / 33.421 | 0.570 / 11.171 | 0.540 / 0.761 |
| 100 µs | 0 µs | 95.462 / 96.974 | 0.600 / 11.603 | 0.540 / 0.772 |
| 20 µs | 50 µs | 44.181 / 44.491 | 0.570 / 11.540 | 0.540 / 0.780 |
| 100 µs | 50 µs | 98.202 / 99.864 | 0.580 / 11.472 | 0.540 / 0.782 |
| 20 µs | 100 µs | 45.721 / 46.122 | 0.580 / 11.490 | 0.540 / 0.771 |
| 100 µs | 100 µs | 98.132 / 99.744 | 0.540 / 11.773 | 0.540 / 0.773 |
| 20 µs | 200 µs | 45.891 / 46.251 | 0.570 / 11.771 | 0.540 / 0.780 |
| 100 µs | 200 µs | 99.942 / 101.505 | 0.550 / 11.242 | 0.540 / 0.842 |
| 20 µs | 700 µs | 46.721 / 47.081 | 0.570 / 11.621 | 0.600 / 0.860 |
| 100 µs | 700 µs | 102.302 / 103.634 | 0.580 / 11.233 | 0.570 / 0.822 |
| 20 µs | 8 ms | 73.641 / 74.402 | 99.362 / 118.023 | 0.601 / 0.961 |
| 100 µs | 8 ms | 123.323 / 124.905 | 103.603 / 123.125 | 0.620 / 0.982 |
| 20 µs | 30 ms | 94.642 / 96.262 | 235.395 / 254.096 | 0.640 / 0.951 |
| 100 µs | 30 ms | 167.774 / 169.026 | 211.324 / 233.687 | 0.700 / 0.952 |

## Separate scheduler observations

The 100 µs case used 50 warmup calls and either 2,000 measured calls
at 200 µs or 300 at 8 ms. CPU seconds sum user and system time across
threads. Migrations sum the last per-thread counts observed in procfs
at 25 ms intervals. These are lower bounds. The wake column comes
from a separate trace of 10 warmup and 100 measured calls. It includes
startup and shutdown and counts calls even when no thread woke.
These diagnostics do not contribute to any timing row.

| Pause | Program | CPU seconds | Observed migrations | Futex wake calls |
| ---: | --- | ---: | ---: | ---: |
| 200 µs | Paslang | 9.8671 | 10 | 15 |
| 200 µs | Previous Paslang | 9.9047 | 172 | 131 |
| 200 µs | Go | 11.3836 | 296 | 120 |
| 200 µs | Rust | 9.8562 | 33 | 122 |
| 200 µs | Condition | 10.2287 | 97 | 89 |
| 200 µs | Manual | 4.0866 | 7135 | 1102 |
| 8 ms | Paslang | 11.2054 | 684 | 840 |
| 8 ms | Previous Paslang | 11.2067 | 970 | 1879 |
| 8 ms | Go | 11.1968 | 1643 | 1844 |
| 8 ms | Rust | 11.1901 | 205 | 227 |
| 8 ms | Condition | 11.2196 | 1806 | 1849 |
| 8 ms | Manual | 3.4132 | 1076 | 1036 |

Of the 840 Paslang wake calls traced at 8 ms, 108 targeted the shared
notification and 602 targeted the scheduler lock. Tracing can delay
the publisher while it holds that lock. The counts describe the traced
run. The data do not establish the frequency of lock contention in the
untraced timings.

The previous Paslang control uses [the preceding revision](https://github.com/garacil/paslang/commit/9064440ab433af5da00aec2688758b5f29fabae6).
