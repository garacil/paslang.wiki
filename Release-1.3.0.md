# Release 1.3.0

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.3.0)_

# paslang 1.3.0

The series 1.3 begins. With a new release the build number starts again
at 0: this is 1.3.0, and the next change is 1.3.1.

## RSA signatures

`pasrsa` signs. Until now it verified RSA signatures; it now holds the
private key and makes them, as Go's `crypto/rsa` does and following its
sources routine by routine.

- **A private key.** `RsaPrivateKeyInit(key, n, e, d, p, q, err)` makes a
  `TRsaPrivateKey` from its parts and works out the Chinese remainder
  values; `RsaPrivateKeyInitCrt` takes them as a key file holds them. The
  key is checked whole before it is used: `p * q` is `n` (the whole
  product, where Go takes a multiple of `n`), the remainder values agree
  with `d`, `e` and the primes, the primes are not close enough for
  Fermat's method, the modulus has 1024 bits or more. A key that is
  refused says why in `err` and holds nothing afterwards;
  `RsaPrivateKeyClear` zeroes the secret numbers of a key that is no
  longer needed.
- **RSASSA-PKCS1-v1_5.** `RsaSignPkcs1v15(key, hash, hashed, sig)`. JWT's
  RS256, which Google's OAuth and Firebase Cloud Messaging ask for, is
  `RsaSignPkcs1v15(key, RsaSha256, Sha256(signingInput), sig)`.
- **RSASSA-PSS.** `RsaSignPss(key, hash, hashed, saltLen, sig)` with a salt
  from the kernel's generator: `RsaPssSaltEqualsHash` for the digest's
  size (TLS 1.3, JWT's PS256), `RsaPssSaltAuto` for the longest the key
  takes. `RsaSignPssSalt` takes the salt, for test vectors.
- **Key files.** `pasx509` reads an RSA private key:
  `X509ParsePemRsaKey(pem, key, err)` takes the first private key block of
  a PEM text, `PRIVATE KEY` (PKCS #8, what OpenSSL writes and what a
  Google service account's JSON holds) or `RSA PRIVATE KEY` (PKCS #1);
  `X509ParsePkcs8RsaKey` and `X509ParsePkcs1RsaKey` take the DER. They are
  stricter than Go's readers: nothing may follow the key, versions are
  checked, an encrypted key and a key that is not RSA are refused by name.

## How the private operation is kept safe

It is the Chinese remainder form on the constant-time arithmetic the unit
already had from Go's `bigmod`: its time depends on the key's lengths and
not on its value. Its result is raised to `e` and compared with what was
signed before it leaves, so a fault in the computation never gives the
key's factors away. There is no blinding, as there is none in Go's:
blinding hides an exponentiation whose time varies, and this one does not
vary. A key once made is only read, and any number of routines sign with
it at once.

The compiler's code for the private operation was read on amd64 and arm64
for a branch or an index that depends on the key, and none was found. That
reading is not yet repeated by `make check`, and on arm64 the time of the
multiply instruction itself is promised by the architecture only with
`PSTATE.DIT` set, which paslang does not set yet: both are the next
milestone of this unit.

## How it was checked

On amd64 and on arm64 under QEMU, in `make check`:

- with fixed test keys of 2048, 3072 and 4096 bits, and two of 2049 and
  2050 bits whose moduli are not whole octets, 44 PKCS #1 v1.5
  signatures are OpenSSL 3's byte for byte, and 44 PSS signatures are
  those of an independent Python model with their salts written down;
  every one also verifies;
- NIST CAVP's 160 signature generation vectors (FIPS 186-4, SHA-224 to
  SHA-512) and Wycheproof's 158, with keys of 1024 to 4096 bits, come out
  equal;
- 54 defective key files are each refused for their own reason and
  leave nothing in the key; ten forms of one good key load and sign
  alike, and keys at the edges (the largest exponent, a prime of one
  machine word, primes and a private exponent just past their limits)
  sign what their own public half verifies;
- the salts of PSS signatures are read back from the signatures and are
  whole and different; when the kernel's generator is interrupted or
  answers a byte at a time the salt is still whole, and when it fails
  there is no signature;
- a fault written into either half of the private operation, or into
  their joining, gives no signature; with the last comparison taken out
  the same fault gives a signature from which the modulus is factored,
  which is the attack that comparison stops;
- eight routines sign with one key at once.

## Speed

Measured here, not won. On a Ryzen 7 4800H an RSA-2048 signature takes
about 3.5 ms (Go's `crypto/rsa`: 1.1 ms) and an RSA-4096 one 22 ms (Go:
6.6 ms): Go has hand-written assembly for the multiplication of big
numbers and paslang's is still Pascal. That gap was already recorded for
verification and stays open as its own milestone. Rust's standard library
has no RSA to compare with.

## Building

- `make` runs its recipes in the `C.UTF-8` locale. A check that reads
  the section headers `objdump` prints failed when the chain was started
  from a session in another language, with nothing wrong in the compiler.
- The builds of `scripts/check_uint32.py` have 900 s each. One of them
  takes 171 s on this machine with nothing beside it and had a limit of
  180 s; why that compile is so long at `-inline 40` is a milestone of
  its own.

## Compatibility

Nothing that compiled changes. `RsaKeyVerifyPss` also takes
`RsaPssSaltEqualsHash`.


## Checksums

```
0e990d52c76829a336e4159ec6045358d9d197079cbe72646a979402e4dbd8cf  paslang-1.3.0-1-aarch64.pkg.tar.zst
32fdfa60fafc501b003effb59e25da0cc75fab2a1b39946711974b32e1a7b383  paslang-1.3.0-1-x86_64.pkg.tar.zst
b88f567d7afc141f751b100ee9cd53306b2fadf16956802d2d934ba3e8438191  paslang-1.3.0-1.aarch64.rpm
f8e6bfb73e3635b11c891d9995a0b26590a488499644ced65cc281f68ba8771a  paslang-1.3.0-1.x86_64.rpm
620e82378c74831c417a2626ff07f4568e3c2b084978b28ddb4a390595406fcc  paslang-1.3.0-aarch64-1.tgz
f2df68bda1c77a8bc2c1c3cef3daac0c968eaa0b9b83c1987901a4c4ff3a454a  paslang-1.3.0-linux-amd64.tar.gz
dd52eda95eceefd81a5784eee6ca53389f8e9b432edcefccdc771be6053aeb3a  paslang-1.3.0-linux-arm64.tar.gz
be0b3e6496e0b4ac86829596d1b76d3c5ad5f626a7fe9d7c511e62db4bf76997  paslang-1.3.0-x86_64-1.tgz
82c751d6fece2f81e178d952dd76cb7ca6cc83f19a7031a3b56d94d97dab8a63  paslang_1.3.0-1_amd64.deb
2f9b34f3897b72ea1a350d7645b7d740cdb3fdaecfd7dcf92b80f19628884ca8  paslang_1.3.0-1_arm64.deb
```
