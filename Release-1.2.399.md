# Release 1.2.399

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.399)_

# paslang 1.2.399

HTTP connection handling no longer updates a waitgroup that no code waits
for. Shutdown continues to use its protected connection list and its
separate acceptor waitgroup. The server instance layout is 304 bytes rather than
328 on both architectures, with two redundant updates removed per connection.

The shutdown regression now synchronizes handler startup and observes the
active count at Shutdown return, before waiting for the client. Actual
mutants show that the former test hid an early return and that the revised
check detects it on amd64 and arm64. Connection-count and premature-close
controls are detected too. Eight CPU/inlining profiles pass normal and GC
stress HTTP, shutdown and failure checks.

Units compiled against the previous httpserver interface need rebuilding;
the compiler detects that mismatch. Original and rebuilt client controls
pass on both architectures, and stale clients are refused explicitly.

Full build, regression and self-reproduction checks pass, as do installation
and installcheck. All 327 installed files match the tested build. All ten
package formats and actual packaged/installed SDK clients pass on both
architectures.

No comparative Go or Rust performance win is claimed by this cleanup.


## Checksums

```
93475795b539c750e7d349deb4ec92dba765683b5234982edd59b49996725a3f  paslang-1.2.399-1-aarch64.pkg.tar.zst
812b609444c334c3171ac009b09861625a35ec578fd7cd1794b9d1ab1834438e  paslang-1.2.399-1-x86_64.pkg.tar.zst
151e456d0260450301981d375d3b4d8b965360a38af6a4e17141c3e3bb04e604  paslang-1.2.399-1.aarch64.rpm
ef2707c4c5b9a96ef6746a086ba2bbce3510a9d9cf167a4076b856d8525c7efe  paslang-1.2.399-1.x86_64.rpm
7e0ca252aa0167acd1992eaba256ce2b072e55659df13ae19670fb7f482aa6f2  paslang-1.2.399-aarch64-1.tgz
abe06d6c1ba7837e9d8454964fe32d72b66e2adff31f2f8ef386f7018f888d10  paslang-1.2.399-linux-amd64.tar.gz
211ecb12f59bc29942d2e3d27f8ee7df80eec1c28a78a30622298f0bb4d1f597  paslang-1.2.399-linux-arm64.tar.gz
f0d9367584f52aec5a1755d09a15c79c53c1699919d1f8d7fc9d5d3c8c35a673  paslang-1.2.399-x86_64-1.tgz
709c355746fbb2151c7f6a60288cfedce3ac36dcfd6e00493c7fb9596feba3f1  paslang_1.2.399-1_amd64.deb
c4199f0f62c50c4e1b4b933af164ca1a8ca6e3cc62fd775d52e205d9a784d874  paslang_1.2.399-1_arm64.deb
```
