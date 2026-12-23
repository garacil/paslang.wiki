# Stack growth on Ryzen 9 5950X

[Measured revision](https://github.com/garacil/paslang/commit/f1ec34742474b6d4877bc5a2c39f480e08a2c257) · [Programs and commands](https://github.com/garacil/paslang/tree/f1ec34742474b6d4877bc5a2c39f480e08a2c257/scripts/bench/stackgrow) · [Measured rounds](https://raw.githubusercontent.com/wiki/garacil/paslang/p545-stack.csv) · [Performance grid](Performance-grid)

## Stack growth on Ryzen 9 (P545, 23 December 2026)

The programs and recursive work are unchanged. The machine was a
Ryzen 9 5950X with boost off, Linux 7.3.8 and transparent huge pages
set to `always`. Paslang used `-cpu native -tune native`, Go 1.27.5 used
`GOAMD64=v3`, and Rust 1.100.1 used `-O -C target-cpu=native`.
The previous compiler was built from
[c82e96ce](https://github.com/garacil/paslang/commit/c82e96ce8c57b8bf5104dcbc569a37aee4ef775f).
The additional 16-CPU series compares the base and native Paslang
builds against the same optimized Go and Rust programs. CPUs 0 to 15
were used for that series, CPU 10 for one CPU and 0 to 31 for all CPUs.

Each series covers all 24 launch orders after four warmups. The second
series reverses the rounds and the order in each round. Each process
must return the exact expected sum. The launcher includes startup,
first touch and exit in the measurements. The table gives medians over
both series. Page faults and peak resident memory cover the whole process.
Linux can fall back to smaller pages on a busy machine, so page counts
depend on the host's available memory.

The first numeric column after the metric shows the previous compiler
for 1 and 32 CPUs, and the current base build for 16 CPUs. The Paslang
column always shows the current native build.

| Descents × depth | CPUs | Metric | Previous or base | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| 20 × 1,000,000 | 1 | ms | 82.013 | **73.621** | 181.730 | 185.193 |
| 20 × 1,000,000 | 1 | Minor faults | 2,166 | **70** | 159 | 7,898 |
| 20 × 1,000,000 | 1 | Peak KiB | 31,088 | **22,700** | 62,004 | 33,666 |
| 2,000 × 20,000 | 1 | ms | 144.448 | **94.550** | 1,734.681 | 810.438 |
| 2,000 × 20,000 | 1 | Minor faults | 477 | **78** | 130 | 316,392.5 |
| 2,000 × 20,000 | 1 | Peak KiB | **1,792** | 2,260 | 9,762 | 52,112 |
| 20 × 1,000,000 | 16 | ms | 77.059 | **75.908** | 175.636 | 197.186 |
| 20 × 1,000,000 | 16 | Minor faults | **78** | **78** | 174 | 7,898 |
| 20 × 1,000,000 | 16 | Peak KiB | **22,732** | **22,732** | 63,016 | 33,404 |
| 2,000 × 20,000 | 16 | ms | **19.563** | 19.818 | 124.529 | 168.282 |
| 2,000 × 20,000 | 16 | Minor faults | **135** | 136 | 215 | 316,363.5 |
| 2,000 × 20,000 | 16 | Peak KiB | **14,588** | 14,594 | 26,212 | 57,216 |
| 20 × 1,000,000 | 32 | ms | 83.715 | **77.002** | 177.933 | 194.752 |
| 20 × 1,000,000 | 32 | Minor faults | 2,183 | **87** | 185 | 7,898 |
| 20 × 1,000,000 | 32 | Peak KiB | 31,156 | **22,768** | 63,104 | 33,268 |
| 2,000 × 20,000 | 32 | ms | 30.105 | **20.304** | 120.287 | 151.123 |
| 2,000 × 20,000 | 32 | Minor faults | 5,638.5 | **180.5** | 276 | 316,373 |
| 2,000 × 20,000 | 32 | Peak KiB | **18,176** | 22,844 | 38,608 | 56,996 |

For 2,000 concurrent descents, peak memory rose relative to the previous
compiler. Paslang still used less memory than Go and Rust at every CPU
count tested.

The main stack starts at 64 KiB. From 32 KiB through 4 MiB a growing
stack takes two doubling steps at once. This skips a copy and a walk
of the frame chain. The recursive call is still present. On amd64 its
compact entry is aligned to 64 bytes so the guard and call can fit
in one fetch region.

A fresh 2 MiB mapping can supply several independently guarded stacks.
Writing a usable word before installing the first guard lets Linux
allocate a transparent huge page. Each guard is installed before the
stack receives a live frame. Adjacent routine records also use nearby
slots in the collector's table of recently dispatched routines. Every
lookup checks the full address.

## Forward series

| Descents × depth | CPUs | Metric | Previous or base | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| 20 × 1,000,000 | 1 | ms | 81.139 | **72.708** | 180.683 | 183.989 |
| 20 × 1,000,000 | 1 | Minor faults | 2,166 | **70** | 159 | 7,898 |
| 20 × 1,000,000 | 1 | Peak KiB | 31,088 | **22,700** | 62,004 | 33,652 |
| 2,000 × 20,000 | 1 | ms | 144.385 | **94.697** | 1,724.764 | 816.756 |
| 2,000 × 20,000 | 1 | Minor faults | 478 | **78** | 131 | 316,394.5 |
| 2,000 × 20,000 | 1 | Peak KiB | **1,792** | 2,260 | 9,762 | 61,400 |
| 20 × 1,000,000 | 16 | ms | 78.777 | **75.229** | 176.354 | 198.703 |
| 20 × 1,000,000 | 16 | Minor faults | **78** | **78** | 174 | 7,899 |
| 20 × 1,000,000 | 16 | Peak KiB | **22,732** | **22,732** | 63,010 | 33,268 |
| 2,000 × 20,000 | 16 | ms | **19.466** | 20.009 | 124.311 | 169.393 |
| 2,000 × 20,000 | 16 | Minor faults | **134.5** | 137.5 | 215.5 | 316,363.5 |
| 2,000 × 20,000 | 16 | Peak KiB | **14,576** | 14,596 | 26,202 | 57,192 |
| 20 × 1,000,000 | 32 | ms | 83.519 | **76.586** | 178.458 | 195.793 |
| 20 × 1,000,000 | 32 | Minor faults | 2,183.5 | **87** | 184.5 | 7,897 |
| 20 × 1,000,000 | 32 | Peak KiB | 31,156 | **22,768** | 63,058 | 33,268 |
| 2,000 × 20,000 | 32 | ms | 29.887 | **20.218** | 120.287 | 151.079 |
| 2,000 × 20,000 | 32 | Minor faults | 5,652 | **182.5** | 276 | 316,372.5 |
| 2,000 × 20,000 | 32 | Peak KiB | **18,176** | 23,834 | 38,602 | 56,786 |

## Reverse series

| Descents × depth | CPUs | Metric | Previous or base | Paslang | Go | Rust |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| 20 × 1,000,000 | 1 | ms | 83.450 | **76.979** | 182.107 | 185.914 |
| 20 × 1,000,000 | 1 | Minor faults | 2,166 | **70** | 159 | 7,898 |
| 20 × 1,000,000 | 1 | Peak KiB | 31,088 | **22,700** | 61,994 | 33,694 |
| 2,000 × 20,000 | 1 | ms | 144.559 | **94.418** | 1,738.183 | 804.054 |
| 2,000 × 20,000 | 1 | Minor faults | 477 | **78** | 129.5 | 316,392.5 |
| 2,000 × 20,000 | 1 | Peak KiB | **1,792** | 2,260 | 9,762 | 51,378 |
| 20 × 1,000,000 | 16 | ms | **74.853** | 76.433 | 173.156 | 196.591 |
| 20 × 1,000,000 | 16 | Minor faults | **78** | **78** | 173.5 | 7,898 |
| 20 × 1,000,000 | 16 | Peak KiB | **22,732** | **22,732** | 63,040 | 33,460 |
| 2,000 × 20,000 | 16 | ms | 19.752 | **19.657** | 125.114 | 167.588 |
| 2,000 × 20,000 | 16 | Minor faults | **135** | **135** | 214.5 | 316,363.5 |
| 2,000 × 20,000 | 16 | Peak KiB | 14,592 | **14,590** | 26,220 | 57,238 |
| 20 × 1,000,000 | 32 | ms | 84.003 | **77.002** | 176.813 | 193.833 |
| 20 × 1,000,000 | 32 | Minor faults | 2,183 | **87** | 186 | 7,898 |
| 20 × 1,000,000 | 32 | Peak KiB | 31,156 | **22,768** | 65,056 | 33,340 |
| 2,000 × 20,000 | 32 | ms | 30.214 | **20.315** | 120.419 | 151.259 |
| 2,000 × 20,000 | 32 | Minor faults | 5,604 | **179** | 278 | 316,373 |
| 2,000 × 20,000 | 32 | Peak KiB | **17,920** | 22,838 | 38,614 | 57,220 |
