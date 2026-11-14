# P525 benchmark evidence: frozen paslangc 1.2.405

_[Home](Home) · [Harness](Benchmark-Harness) · [Historical comparisons](Benchmarks)_

The runtime measurements were recorded on 2026-11-13. Probe dates are listed per record below. All results bind the frozen 1.2.405 compiler, programs and core units. The harness and documentation are published in [source commit `5ab31d8e8222746f93c3c2fb5485fbbd9b838fee`](https://github.com/garacil/paslang/commit/5ab31d8e8222746f93c3c2fb5485fbbd9b838fee) (compiler release 1.2.406). The existing 1.2.406 release archives predate this source integration; these measurements remain frozen 1.2.405 runs.

140 runtime comparisons yield 50 strict PASS and 90 strict FAIL; the 5 compiler comparisons yield 0 strict PASS and 5 strict FAIL. These are workload, CPU and provider-specific verdicts, not an overall Go or Rust superiority claim.

The machine recorded by the runtime series is an AMD Ryzen 7 4800H, Arch Linux, kernel 7.2.8-arch1-2. Each runtime comparison retains forty alternating rounds and five separately traced peak-RSS samples per side. Full-process timing includes setup, allocation, GC or ordinary Rust destruction, and teardown. Ratios are paslang/reference; medians are taken over paired round ratios, not separate medians.

Go preserves 45 programs/218 sections; this matched comparison subset covers eleven programs/28 sections. GNU-native and musl native/base remain separate provider series. Missing twins, external Go baseline provider evidence and the separate FMA workload gap remain P599/P600/P602. Equal output does not prove equal safety, hashing/HashDoS or ownership contracts. QEMU correctness is not an ARM speed result.

## Original JSON records

| Record | Provider | CPUs | UTC start | Rows | PASS | FAIL | Original SHA-256 |
|---|---|---|---|---:|---:|---:|---|
| [p525-405-runtime-go-native-base-v3.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-go-native-base-v3.json) | go | native, base | 2026-11-13T02:39:16.022267+00:00 | 56 | 19 | 37 | `6b2385151b00ad8502217d34cb4cc498d4cf16b666fdbf3d482b75d3acac2352` |
| [p525-405-runtime-rust-gnu-native.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-rust-gnu-native.json) | gnu | native | 2026-11-13T04:39:05.762532+00:00 | 28 | 11 | 17 | `a67a1968d8029fa333daeeafca781ba3ad61bd0515d3c0f5bf307d737615ac1e` |
| [p525-405-runtime-rust-musl-native-base.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-rust-musl-native-base.json) | musl | native, base | 2026-11-13T05:40:59.851052+00:00 | 56 | 20 | 36 | `f04ab2c4d7f6803921f224f640df0ce834bce96d1398fff853ddcd24bf078876` |
| [p525-405-compiler-go-native-base-v3.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-go-native-base-v3.json) | go | native, base | 2026-11-13T03:13:20.199310+00:00 | 2 | 0 | 2 | `43705f39afbd53aa161ca727105c28054d75e08e88e3d9a60e7aa18dcca924a8` |
| [p525-405-compiler-rust-gnu-native.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-rust-gnu-native.json) | gnu | native | 2026-11-13T04:54:28.670448+00:00 | 1 | 0 | 1 | `d73dacd816f3500756ccf950d5204d44a64675e9eadf855079f55d9f24ed5b51` |
| [p525-405-compiler-rust-musl-native-base.json](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-rust-musl-native-base.json) | musl | native, base | 2026-11-13T15:07:53.116423+00:00 | 2 | 0 | 2 | `c8fcb6f5524c3e839759b5d1c967afa4cc1a47861d64ced886a7ba7b24fbb3f4` |

## runtime-go

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-go-native-base-v3.json)

| Section | CPU | Time ratio / budget | Q1 to Q3 | RSS ratio / budget | Verdict | Pending owner |
|---|---|---:|---|---:|---|---|
| b1loop | native | 0.997211498 / 0.99 | 0.995782803 to 0.998518792 | 0.120071685 / 0.99 | FAIL | P233 |
| b2str | native | 0.97734496 / 0.99 | 0.965792526 to 0.985306342 | 0.615915119 / 0.99 | PASS |  |
| b5map | native | 1.05465208 / 0.99 | 1.00917449 to 1.07934724 | 1.02019338 / 0.99 | FAIL | P235 |
| b6smap | native | 0.787090984 / 0.99 | 0.772710852 to 0.80550181 | 0.968106961 / 0.99 | PASS |  |
| b7narrow | native | 0.909150302 / 0.90 | 0.898131799 to 0.921467651 | 0.962480276 / 0.99 | FAIL | P601 |
| b8ptr | native | 0.997449447 / 0.99 | 0.983740635 to 1.01799869 | 0.634937721 / 0.99 | FAIL | P231 |
| b10rot | native | 0.929658501 / 0.99 | 0.925555049 to 0.933295004 | 0.120287253 / 0.99 | PASS |  |
| b14sort:ints | native | 0.88873014 / 0.99 | 0.882293182 to 0.892358649 | 0.862987013 / 0.99 | PASS |  |
| b14sort:strings | native | 1.08136544 / 0.99 | 1.05485453 to 1.10336603 | 0.946366428 / 0.99 | FAIL | P243 |
| b14sort:reals | native | 0.921844849 / 0.99 | 0.915816391 to 0.928099462 | 0.862613587 / 0.99 | PASS |  |
| b24math:sin | native | 1.03188618 / 0.99 | 1.02491293 to 1.03463324 | 0.126297578 / 0.99 | FAIL | P252 |
| b24math:exp | native | 1.16460107 / 0.99 | 1.15806089 to 1.16797538 | 0.126297578 / 0.99 | FAIL | P252, P552 |
| b24math:ln | native | 0.897099618 / 0.99 | 0.889710986 to 0.909360716 | 0.126297578 / 0.99 | PASS |  |
| b24math:sqrt | native | 1.11676465 / 0.99 | 1.1002867 to 1.12973845 | 0.126297578 / 0.99 | FAIL | P252 |
| b24math:pow | native | 0.920184314 / 0.98 | 0.918497837 to 0.922784204 | 0.117443869 / 0.99 | PASS |  |
| b24math:atan | native | 1.67246597 / 0.99 | 1.66022205 to 1.68657055 | 0.126736111 / 0.99 | FAIL | P252, P552 |
| b24math:tan | native | 1.03303873 / 0.99 | 1.02540225 to 1.04010121 | 0.126736111 / 0.99 | FAIL | P552 |
| b24math:sinh | native | 1.44308717 / 0.99 | 1.43805372 to 1.44932987 | 0.117443869 / 0.99 | FAIL | P552 |
| b24math:tanh | native | 1.41003136 / 0.99 | 1.39576749 to 1.41840222 | 0.117443869 / 0.99 | FAIL | P552 |
| b24math:asinh | native | 1.46273576 / 0.99 | 1.45648007 to 1.4669706 | 0.117039587 / 0.99 | FAIL | P552 |
| b24math:log1p | native | 1.33342498 / 0.99 | 1.32516103 to 1.34409628 | 0.126297578 / 0.99 | FAIL | P552 |
| b26slice:ints | native | 0.712876721 / 0.99 | 0.672878365 to 0.75011556 | 0.574234323 / 0.99 | PASS |  |
| b26slice:strings | native | 0.67195635 / 0.90 | 0.662687952 to 0.681360375 | 0.641421272 / 0.99 | PASS |  |
| b31map:iter | native | 1.06250493 / 0.99 | 1.05117758 to 1.09217056 | 1.0078007 / 0.99 | FAIL | P257 |
| b31map:delete | native | 1.00055751 / 0.99 | 0.981616931 to 1.02380641 | 1.00514204 / 0.99 | FAIL | P257 |
| b31map:update | native | 0.699981597 / 0.99 | 0.694778273 to 0.707021654 | 1.02036625 / 0.99 | FAIL | P257 |
| b31map:sums | native | 0.701989307 / 0.99 | 0.693064406 to 0.708597957 | 1.00302852 / 0.99 | FAIL | P257 |
| b31map:bits | native | 0.786762157 / 0.99 | 0.780898838 to 0.792908058 | 1.00862871 / 0.99 | FAIL | P257 |
| b1loop | base | 0.996264346 / 0.99 | 0.994571078 to 0.997341267 | 0.119856887 / 0.99 | FAIL | P233 |
| b2str | base | 0.839396947 / 0.99 | 0.822946017 to 0.857031989 | 0.615588547 / 0.99 | PASS |  |
| b5map | base | 0.980802574 / 0.99 | 0.953782517 to 0.994279851 | 1.01480977 / 0.99 | FAIL | P235 |
| b6smap | base | 0.799114478 / 0.99 | 0.789225144 to 0.811855023 | 0.964436691 / 0.99 | PASS |  |
| b7narrow | base | 0.88119723 / 0.90 | 0.87602012 to 0.89267165 | 0.96281789 / 0.99 | PASS |  |
| b8ptr | base | 1.13225812 / 0.99 | 1.12204683 to 1.15476218 | 0.634888906 / 0.99 | FAIL | P231 |
| b10rot | base | 0.928453572 / 0.99 | 0.922632727 to 0.935649823 | 0.119856887 / 0.99 | PASS |  |
| b14sort:ints | base | 0.884033009 / 0.99 | 0.880410221 to 0.885795065 | 0.862240484 / 0.99 | PASS |  |
| b14sort:strings | base | 1.1497278 / 0.99 | 1.12541901 to 1.17439389 | 0.9512446 / 0.99 | FAIL | P243 |
| b14sort:reals | base | 0.914188301 / 0.99 | 0.909355977 to 0.91714926 | 0.861681435 / 0.99 | PASS |  |
| b24math:sin | base | 1.07427253 / 0.99 | 1.06742076 to 1.0810735 | 0.127586207 / 0.99 | FAIL | P252 |
| b24math:exp | base | 1.00479649 / 0.99 | 0.998112506 to 1.00728824 | 0.127586207 / 0.99 | FAIL | P252, P552 |
| b24math:ln | base | 0.969858499 / 0.99 | 0.962113366 to 0.978239356 | 0.127806563 / 0.99 | PASS |  |
| b24math:sqrt | base | 1.1235453 / 0.99 | 1.10412772 to 1.13659258 | 0.127586207 / 0.99 | FAIL | P252 |
| b24math:pow | base | 0.926860323 / 0.98 | 0.924782809 to 0.928741153 | 0.118353345 / 0.99 | PASS |  |
| b24math:atan | base | 1.55204966 / 0.99 | 1.54347843 to 1.56515856 | 0.127806563 / 0.99 | FAIL | P252, P552 |
| b24math:tan | base | 1.08582105 / 0.99 | 1.07540161 to 1.09627788 | 0.124161074 / 0.99 | FAIL | P552 |
| b24math:sinh | base | 1.35653972 / 0.99 | 1.34964648 to 1.36442614 | 0.118965517 / 0.99 | FAIL | P552 |
| b24math:tanh | base | 1.30974395 / 0.99 | 1.30137011 to 1.31767423 | 0.118965517 / 0.99 | FAIL | P552 |
| b24math:asinh | base | 1.49683222 / 0.99 | 1.49232648 to 1.50086422 | 0.118760757 / 0.99 | FAIL | P552 |
| b24math:log1p | base | 1.27046274 / 0.99 | 1.2620037 to 1.27871593 | 0.127586207 / 0.99 | FAIL | P552 |
| b26slice:ints | base | 0.681668122 / 0.99 | 0.646672971 to 0.702999683 | 0.574464581 / 0.99 | PASS |  |
| b26slice:strings | base | 0.648154624 / 0.90 | 0.642067181 to 0.655909217 | 0.563326641 / 0.99 | PASS |  |
| b31map:iter | base | 1.03815441 / 0.99 | 1.00053622 to 1.05649775 | 1.0134098 / 0.99 | FAIL | P257 |
| b31map:delete | base | 1.01842335 / 0.99 | 0.995966152 to 1.03775307 | 1.0037882 / 0.99 | FAIL | P257 |
| b31map:update | base | 0.769014048 / 0.99 | 0.762966743 to 0.774631323 | 1.01610567 / 0.99 | FAIL | P257 |
| b31map:sums | base | 0.700632325 / 0.99 | 0.6939945 to 0.706085083 | 1.00650008 / 0.99 | FAIL | P257 |
| b31map:bits | base | 0.878242959 / 0.99 | 0.86730655 to 0.892580523 | 1.01076636 / 0.99 | FAIL | P257 |

## runtime-rust-gnu

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-rust-gnu-native.json)

| Section | CPU | Time ratio / budget | Q1 to Q3 | RSS ratio / budget | Verdict | Pending owner |
|---|---|---:|---|---:|---|---|
| b1loop | native | 1.00019701 / 0.99 | 0.996482333 to 1.00225625 | 0.113752122 / 0.99 | FAIL | P603 |
| b2str | native | 0.746344901 / 0.99 | 0.732953189 to 0.755971357 | 1.94798658 / 0.99 | FAIL | P604 |
| b5map | native | 1.34223584 / 0.99 | 1.2924116 to 1.39843863 | 0.873992083 / 0.99 | FAIL | P605 |
| b6smap | native | 0.725319044 / 0.99 | 0.684008754 to 0.774244316 | 0.858439581 / 0.99 | PASS |  |
| b7narrow | native | 0.908959134 / 0.90 | 0.89734456 to 0.916226131 | 0.972138599 / 0.99 | FAIL | P601 |
| b8ptr | native | 0.934563446 / 0.99 | 0.909716384 to 0.949175054 | 0.498912518 / 0.99 | PASS |  |
| b10rot | native | 0.965506986 / 0.99 | 0.961834079 to 0.970206087 | 0.113559322 / 0.99 | PASS |  |
| b14sort:ints | native | 2.60306384 / 0.99 | 2.5490483 to 2.66229461 | 0.894949495 / 0.99 | FAIL | P606 |
| b14sort:strings | native | 0.825661318 / 0.99 | 0.795896859 to 0.84996121 | 0.626049282 / 0.99 | PASS |  |
| b14sort:reals | native | 2.9779484 / 0.99 | 2.90064152 to 3.01011569 | 0.895955056 / 0.99 | FAIL | P606 |
| b24math:sin | native | 0.882576554 / 0.99 | 0.876397198 to 0.88648519 | 0.0986486486 / 0.99 | PASS |  |
| b24math:exp | native | 2.20741235 / 0.99 | 2.19183705 to 2.22137277 | 0.0963060686 / 0.99 | FAIL | P607 |
| b24math:ln | native | 2.19814041 / 0.99 | 2.17182233 to 2.21821282 | 0.0964332893 / 0.99 | FAIL | P607 |
| b24math:sqrt | native | 1.19227768 / 0.99 | 1.18160248 to 1.20163993 | 0.105491329 / 0.99 | FAIL | P607 |
| b24math:pow | native | 3.61426692 / 0.98 | 3.58242724 to 3.6268635 | 0.0888888889 / 0.99 | FAIL | P607 |
| b24math:atan | native | 1.46056093 / 0.99 | 1.44690158 to 1.47073403 | 0.0979865772 / 0.99 | FAIL | P607 |
| b24math:tan | native | 0.746032462 / 0.99 | 0.739835201 to 0.751382961 | 0.0966887417 / 0.99 | PASS |  |
| b24math:sinh | native | 1.65538619 / 0.99 | 1.64986054 to 1.66018957 | 0.0870678617 / 0.99 | FAIL | P607 |
| b24math:tanh | native | 0.952313536 / 0.99 | 0.948726077 to 0.955871139 | 0.0879689521 / 0.99 | PASS |  |
| b24math:asinh | native | 1.47833436 / 0.99 | 1.4727271 to 1.48385123 | 0.0891218873 / 0.99 | FAIL | P607 |
| b24math:log1p | native | 1.6496296 / 0.99 | 1.64452218 to 1.65347239 | 0.0995907231 / 0.99 | FAIL | P607 |
| b26slice:ints | native | 3.00053877 / 0.99 | 2.96284213 to 3.01454128 | 2.02519248 / 0.99 | FAIL | P608 |
| b26slice:strings | native | 0.822578936 / 0.90 | 0.814259477 to 0.830551399 | 0.684225625 / 0.99 | PASS |  |
| b31map:iter | native | 2.80583345 / 0.99 | 2.70238413 to 2.86580532 | 0.87944664 / 0.99 | FAIL | P609 |
| b31map:delete | native | 1.86088445 / 0.99 | 1.82852674 to 1.9000417 | 0.873233248 / 0.99 | FAIL | P609 |
| b31map:update | native | 0.922363041 / 0.99 | 0.904703487 to 0.933433758 | 0.873297202 / 0.99 | PASS |  |
| b31map:sums | native | 0.891797029 / 0.99 | 0.875273165 to 0.904145318 | 0.873160015 / 0.99 | PASS |  |
| b31map:bits | native | 0.973200583 / 0.99 | 0.95146429 to 0.984067173 | 0.873032145 / 0.99 | PASS |  |

## runtime-rust-musl

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-runtime-rust-musl-native-base.json)

| Section | CPU | Time ratio / budget | Q1 to Q3 | RSS ratio / budget | Verdict | Pending owner |
|---|---|---:|---|---:|---|---|
| b1loop | native | 1.00159835 / 0.99 | 1.00087374 to 1.00238667 | 0.72826087 / 0.99 | FAIL | P603 |
| b2str | native | 0.0998683489 / 0.99 | 0.0992207034 to 0.100491083 | 12.09375 / 0.99 | FAIL | P604 |
| b5map | native | 1.40540013 / 0.99 | 1.35750249 to 1.45607014 | 0.907658343 / 0.99 | FAIL | P605 |
| b6smap | native | 0.65671627 / 0.99 | 0.64491098 to 0.670027252 | 0.869611254 / 0.99 | PASS |  |
| b7narrow | native | 0.992390157 / 0.90 | 0.982704997 to 0.999633325 | 1.00103331 / 0.99 | FAIL | P601 |
| b8ptr | native | 0.740763719 / 0.99 | 0.728279365 to 0.749840434 | 0.49615477 / 0.99 | PASS |  |
| b10rot | native | 0.980283001 / 0.99 | 0.975800004 to 0.984727738 | 0.62037037 / 0.99 | PASS |  |
| b14sort:ints | native | 2.84324704 / 0.99 | 2.79231386 to 2.87771182 | 1.00251446 / 0.99 | FAIL | P606 |
| b14sort:strings | native | 0.770718441 / 0.99 | 0.752723102 to 0.784552449 | 0.879087452 / 0.99 | PASS |  |
| b14sort:reals | native | 3.17783054 / 0.99 | 3.14038026 to 3.22853158 | 1.0027666 / 0.99 | FAIL | P606 |
| b24math:sin | native | 0.871760916 / 0.99 | 0.870068442 to 0.875427113 | 0.744897959 / 0.99 | PASS |  |
| b24math:exp | native | 2.47231738 / 0.99 | 2.45207649 to 2.48588941 | 0.744897959 / 0.99 | FAIL | P607 |
| b24math:ln | native | 1.60227609 / 0.99 | 1.58787879 to 1.6078172 | 0.75257732 / 0.99 | FAIL | P607 |
| b24math:sqrt | native | 1.23787799 / 0.99 | 1.22812383 to 1.24782274 | 0.640350877 / 0.99 | FAIL | P607 |
| b24math:pow | native | 2.71969387 / 0.98 | 2.71272946 to 2.7265294 | 0.601769912 / 0.99 | FAIL | P607 |
| b24math:atan | native | 1.14075255 / 0.99 | 1.13668621 to 1.14988416 | 0.634782609 / 0.99 | FAIL | P607 |
| b24math:tan | native | 0.620387315 / 0.99 | 0.618545841 to 0.621855606 | 0.634782609 / 0.99 | PASS |  |
| b24math:sinh | native | 1.1552179 / 0.99 | 1.15203257 to 1.15861176 | 0.581196581 / 0.99 | FAIL | P607 |
| b24math:tanh | native | 1.04871574 / 0.99 | 1.04543417 to 1.05359645 | 0.586206897 / 0.99 | FAIL | P607 |
| b24math:asinh | native | 2.04473328 / 0.99 | 2.04040347 to 2.04746473 | 0.693877551 / 0.99 | FAIL | P607 |
| b24math:log1p | native | 1.22773131 / 0.99 | 1.22429318 to 1.23303251 | 0.623931624 / 0.99 | FAIL | P607 |
| b26slice:ints | native | 3.28984561 / 0.99 | 3.25345081 to 3.37901836 | 2.04940353 / 0.99 | FAIL | P608 |
| b26slice:strings | native | 0.712303624 / 0.90 | 0.701733276 to 0.729647579 | 0.91678278 / 0.99 | PASS |  |
| b31map:iter | native | 3.03822789 / 0.99 | 2.96594189 to 3.13180002 | 0.914453155 / 0.99 | FAIL | P609 |
| b31map:delete | native | 1.91850099 / 0.99 | 1.87643749 to 1.9616874 | 0.907665373 / 0.99 | FAIL | P609 |
| b31map:update | native | 0.905403251 / 0.99 | 0.895410919 to 0.926056283 | 0.907112971 / 0.99 | PASS |  |
| b31map:sums | native | 0.882989797 / 0.99 | 0.826024769 to 0.919033465 | 0.907036896 / 0.99 | PASS |  |
| b31map:bits | native | 0.964537964 / 0.99 | 0.949182473 to 0.982480518 | 0.90738204 / 0.99 | PASS |  |
| b1loop | base | 1.00169412 / 0.99 | 1.00066186 to 1.00330436 | 0.62037037 / 0.99 | FAIL | P603 |
| b2str | base | 0.0852775004 / 0.99 | 0.0838161866 to 0.0866442302 | 10.4594595 / 0.99 | FAIL | P604 |
| b5map | base | 1.45430147 / 0.99 | 1.41788981 to 1.49492641 | 0.90731299 / 0.99 | FAIL | P605 |
| b6smap | base | 0.657862603 / 0.99 | 0.650373618 to 0.664709665 | 0.869819084 / 0.99 | PASS |  |
| b7narrow | base | 1.05589139 / 0.90 | 1.04844525 to 1.06366755 | 0.999090027 / 0.99 | FAIL | P601 |
| b8ptr | base | 0.738293133 / 0.99 | 0.722229517 to 0.754668595 | 0.49615477 / 0.99 | PASS |  |
| b10rot | base | 0.979444935 / 0.99 | 0.976313608 to 0.984500627 | 0.712765957 / 0.99 | PASS |  |
| b14sort:ints | base | 2.9587191 / 0.99 | 2.91368218 to 2.99646303 | 1.00251446 / 0.99 | FAIL | P606 |
| b14sort:strings | base | 0.815021103 / 0.99 | 0.80581075 to 0.829474107 | 0.879398897 / 0.99 | PASS |  |
| b14sort:reals | base | 3.00314219 / 0.99 | 2.98308244 to 3.03554882 | 1.00251446 / 0.99 | FAIL | P606 |
| b24math:sin | base | 0.90236941 / 0.99 | 0.899846303 to 0.905603108 | 0.637931034 / 0.99 | PASS |  |
| b24math:exp | base | 2.5089798 / 0.99 | 2.4981357 to 2.51565242 | 0.637931034 / 0.99 | FAIL | P607 |
| b24math:ln | base | 1.6646011 / 0.99 | 1.65923391 to 1.66796976 | 0.755102041 / 0.99 | FAIL | P607 |
| b24math:sqrt | base | 1.22291068 / 0.99 | 1.20869068 to 1.23162614 | 0.755102041 / 0.99 | FAIL | P607 |
| b24math:pow | base | 2.72535906 / 0.98 | 2.72327407 to 2.72784805 | 0.6 / 0.99 | FAIL | P607 |
| b24math:atan | base | 1.1724412 / 0.99 | 1.16935816 to 1.17590481 | 0.762886598 / 0.99 | FAIL | P607 |
| b24math:tan | base | 0.641889495 / 0.99 | 0.640794362 to 0.643499931 | 0.755102041 / 0.99 | PASS |  |
| b24math:sinh | base | 1.17611494 / 0.99 | 1.16881677 to 1.18040411 | 0.605263158 / 0.99 | FAIL | P607 |
| b24math:tanh | base | 1.08554359 / 0.99 | 1.08223071 to 1.08771351 | 0.704081633 / 0.99 | FAIL | P607 |
| b24math:asinh | base | 2.06271467 / 0.99 | 2.05839251 to 2.06514934 | 0.610619469 / 0.99 | FAIL | P607 |
| b24math:log1p | base | 1.26583638 / 0.99 | 1.26303118 to 1.26862399 | 0.637931034 / 0.99 | FAIL | P607 |
| b26slice:ints | base | 3.305646 / 0.99 | 3.26702529 to 3.36146971 | 2.04966532 / 0.99 | FAIL | P608 |
| b26slice:strings | base | 0.721503048 / 0.90 | 0.714745783 to 0.745544586 | 0.916826831 / 0.99 | PASS |  |
| b31map:iter | base | 3.13118072 / 0.99 | 3.04786121 to 3.24845782 | 0.914453155 / 0.99 | FAIL | P609 |
| b31map:delete | base | 1.90235057 / 0.99 | 1.82644734 to 1.94649927 | 0.907458143 / 0.99 | FAIL | P609 |
| b31map:update | base | 0.908302084 / 0.99 | 0.89566138 to 0.917254859 | 0.906974975 / 0.99 | PASS |  |
| b31map:sums | base | 0.902180848 / 0.99 | 0.891462844 to 0.916609418 | 0.90752017 / 0.99 | PASS |  |
| b31map:bits | base | 0.95196018 / 0.99 | 0.928519977 to 0.974960979 | 0.907105904 / 0.99 | PASS |  |

## compiler-go

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-go-native-base-v3.json)

| CPU | Paslang build s | Reference build s | Paired ratio / budget | Q1 to Q3 | Median linked bytes: paslang / reference | Verdict | Pending owner |
|---|---:|---:|---:|---|---|---|---|
| native | 58.5274175 | 1.45702197 | 40.1347614 / 0.99 | 39.4882044 to 41.1996993 | 3402376.0 / 3792516.0 | FAIL | P259 |
| base | 58.448385 | 1.47590138 | 39.9087146 / 0.99 | 39.4056777 to 41.2493101 | 3401048.0 / 3810348.0 | FAIL | P259 |

## compiler-rust-gnu

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-rust-gnu-native.json)

| CPU | Paslang build s | Reference build s | Paired ratio / budget | Q1 to Q3 | Median linked bytes: paslang / reference | Verdict | Pending owner |
|---|---:|---:|---:|---|---|---|---|
| native | 57.0680184 | 5.80722421 | 9.86223031 / 0.99 | 9.68139077 to 10.0594419 | 3402376.0 / 4641440.0 | FAIL | P610 |

## compiler-rust-musl

[Complete original JSON](https://raw.githubusercontent.com/wiki/garacil/paslang/p525-405-compiler-rust-musl-native-base.json)

| CPU | Paslang build s | Reference build s | Paired ratio / budget | Q1 to Q3 | Median linked bytes: paslang / reference | Verdict | Pending owner |
|---|---:|---:|---:|---|---|---|---|
| native | 56.5905096 | 5.73372186 | 9.86205989 / 0.99 | 9.75504118 to 10.0419662 | 3402376.0 / 4790160.0 | FAIL | P610 |
| base | 56.4821026 | 5.70429827 | 9.9113133 / 0.99 | 9.79270368 to 9.99185677 | 3401048.0 / 4790160.0 | FAIL | P610 |

## Baseline scope

At the P525 freeze, source and relocation analysis identified a separate SDK profile issue: full checks could replace the baseline `paslinux` object with host-native calls. Section garbage collection removes the affected functions from all eleven measured base programs and the retained generated probes, so these frozen measurements remain valid.

The P612 follow-up on 2026-11-13 reproduced SIGILL with a private polluted SDK for both 32-byte and 33-byte names on a calibrated CPU model without AVX. The 32-byte case reaches the compiler's documented common `VZEROUPPER` cleanup; longer inputs also enter the AVX2 search body. The corrected baseline SDK passes 32-, 33-, 64- and 65-byte names, including malformed names, on amd64 and ARM. The [SDK checks](https://github.com/garacil/paslang/blob/371b18500850fcadf7a1a8c374ec63a038bb84cb/scripts/check_environment_names.py) verify actual default-library resolution as well as the selected call targets.

Full checks now preserve the prepared SDK files and usable CPU-level variants. Full-suite, self-reproduction, actual installed-prefix and relocated-package checks passed. All 2,430 SDK artifacts across fifteen profiles in the ten package formats match the prepared build. The three compiler binaries remain byte-identical to 1.2.406, and its published release archives remain unchanged. These records do not certify every SDK API for the base processor.

## Integer-append Go acceptance follow-up (P254)

The 2026-11-14 acceptance review confirms P254's original Go-only target using the retained frozen 1.2.405 measurements above. Twenty million individual integer appends and the complete sum take time ratios 0.712876721 native and 0.681668122 base, with Q3 0.750115560 and 0.702999683; peak-RSS ratios are 0.574234323 and 0.574464581. Both time and memory budgets remain 0.99. Each profile retains forty alternating rounds and five traced memory samples per side, with exact output and clean statuses and diagnostics.

The existing P287 allocation-class/frontier fix is unchanged in current 1.2.406. Its both-target slice/GC tests, full checks, self-reproduction, packaging and actual installed SDK evidence pass; a fresh installation check also passes. The [source update](https://github.com/garacil/paslang/commit/1de4c76e7a16cb6d48c8d593370260a873827278) records the evidence and preserves the benchmark budgets. This is a documentation and acceptance reconciliation, not a new compiler release or timing campaign. All original records and result tables remain unchanged. Rust integer-append losses remain open under P608.

## Compiler probe limits

This is a generated 3,000-function compile-and-link workload with warm installed libraries and a fresh independently checked nonce every round. Compiler processes retain ordinary host CPU capabilities; target CPU controls apply to generated programs. Build time is separate from program runtime. File sizes are default linked executables: no stripped/equal-provider size acceptance target or compiler RSS measurement is claimed. A byte count is not a peak-memory measurement.

## Reproduce and verify

[Harness source and configuration](https://github.com/garacil/paslang/blob/5ab31d8e8222746f93c3c2fb5485fbbd9b838fee/scripts/bench/README.md). Match the exact compiler/core/standard-library/provider hashes and flags in the original records. Timing results remain specific to that machine and workload. The JSON attachments preserve all original bytes, including full stdout, statuses, environments, source/artifact identities and failures.

After cloning the wiki, verify the attached original records:

```sh
sha256sum -c p525-405-SHA256SUMS.txt
```

Strict verdicts retain the recorded sub-1 budgets and require Q3 below 1. Every failed comparison keeps its pending milestone owner; no loss is hidden or averaged across providers.

Copyright (C) 2026 Germán Luis Aracil Boned. See [License](License).
