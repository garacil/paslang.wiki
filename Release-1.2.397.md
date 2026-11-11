# Release 1.2.397

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.397)_

This release adds deterministic ECDSA signing and secure private-key generation
to `pasnist`, for P-256/SHA-256 and P-384/SHA-384.

## Signing and key generation

```pascal
function NistEcdsaSign(Curve: Integer; const Priv, Hash: string;
  out R, S: string): Boolean;
function NistGenerateKey(Curve: Integer): string;
```

Private scalars and precomputed digests must be exactly 32 bytes for P-256 or
48 bytes for P-384. The private scalar must lie in [1, n-1]. Signing follows
RFC 6979 with HMAC-SHA256 or HMAC-SHA384 and rejection sampling. Order
arithmetic uses fixed public loop bounds and masked reduction.

R and S retain their full 32/48-byte big-endian widths, including leading
zeros. Concatenating them produces the raw ES256/ES384 signature required
by RFC 7518; no DER conversion or low-S rewriting is performed. Failures
clear both outputs. Inputs may alias outputs; the two output variables
must be distinct.

Key generation uses Linux's kernel CSPRNG through the shared runtime syscall
dispatcher. Interrupted and partial reads are retried, invalid scalars are
rejected, and entropy errors return an empty key without a weak fallback.
The manual and `examples/signatures.paslang` show the API. For VAPID, hash
the JWS signing input and base64url-encode the concatenated components;
RFC 8292 requires distinct signing and payload ECDH keys.

## Other fixes since the previous published release

Value parameters keep their documented snapshots when user routines or
units have names resembling core runtime symbols. The compiler applies
borrowing contracts using the declaration's recorded unit identity.

Ordinary unit initialization and finalization blocks can handle supported
checked and memory failures in their own handlers. Eligibility is decided
separately for each block, and runtime units retain their exclusions.

## Verification

The full build, `make check`, separate `make self`, installation and
`make installcheck` passed. All 327 installed artifacts matched the validated
candidate, and both installed compilers report this release. The installed
native and arm64 compilers found their own units and passed the signing/key
example and all 90 Go signature cases, including arm64's Cortex-A53 baseline.

All ten package formats passed `make check-release` and checksum verification.
The tests unpacked each format, checked current documentation, and executed
relocated compilers, the signing example and debugger sessions on both
architectures. The three release compiler binaries match the validated
candidate byte for byte.

Development checks include four literal RFC 6979 signatures, 90 independent
Go signature cases, 19,912 Python integer-model arithmetic observations,
144 forced nonce/entropy cases, both-target CPU/inline/GC/concurrency tests
and actual linked defect controls. The emitted scalar kernels and the
production parser's AST were reviewed for secret-dependent control and
addressing. This is not a formal proof or cryptographic certification.
No Go/Rust speed superiority is claimed.

## Upgrade

Rebuild units and their importers together. The interface format remains
`PASLANGI34`. Packages carry baseline compilers and debuggers for GNU/Linux
amd64 and arm64, the manual and examples. Verify downloads with
`SHA256SUMS`. The README documents the exact Go reference checkout used by
the full-test power-of-ten preflight.

[Changes since v1.2.394](https://github.com/garacil/paslang/compare/v1.2.394...v1.2.397)


## Checksums

```
15de221e435bd6bb9d01683e4b47117a337eff8ea178429231fddd1338c2d9d8  paslang-1.2.397-1-aarch64.pkg.tar.zst
a23a66819cda4e76b83690eb39a3a3a50bedd23db25152e29b9a3e346da3ae00  paslang-1.2.397-1-x86_64.pkg.tar.zst
46d189b6e63efd0f0cf6f4c7360a30cedb491f36417a11efdcd15ebedbcc3fa0  paslang-1.2.397-1.aarch64.rpm
52c680206058faea50b6652c707b5f0df4793c40af66a9e3cd74b1d3e592ab18  paslang-1.2.397-1.x86_64.rpm
8880cb12471594c92d0d4092a1a34fa8cdf4d38bb0908862e492d64b4261af6a  paslang-1.2.397-aarch64-1.tgz
5ab4783a4a7f0eac7c18852687bfa2a6414ee6e7633c0139b36749909ebfccda  paslang-1.2.397-linux-amd64.tar.gz
91a75e92bccedaf256d8a9a17d437e5b056a64e33ee612f5d6ee984dd080b5dc  paslang-1.2.397-linux-arm64.tar.gz
4a5d467724bf580d7691d00e46e70c9a0f9c851a31b96ed86dc964ca036fd98f  paslang-1.2.397-x86_64-1.tgz
6acb4c838ee5b9554294fec2cb06e8eb9eb3d4d0173b9f7ebce8c79451351831  paslang_1.2.397-1_amd64.deb
360c0c3ac7a5a4dd29ac87a397d08581b0e3f31143119be70262ae6299e8482d  paslang_1.2.397-1_arm64.deb
```
