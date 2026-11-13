# Release 1.2.406

_[Home](Home) · [Installation](Installation) · [Download](https://github.com/garacil/paslang/releases/tag/v1.2.406)_

# paslang 1.2.406

Running `paslangc` without arguments now identifies the compiler release in
the first line: `paslangc 1.2.406 - modern Pascal compiler`. The same header
appears with `-h`, `--help index`, `--help short` and the full help overview.
The release comes from the same `PaslangVersion` used by `-v`.

The command-line checks verify that the overview and version command agree,
that focused help and error handling work, and that successful program,
object and unit compilations remain silent. The focused matrix passes
84 commands across native amd64, baseline amd64 and the actual ARM compiler
under QEMU. README and help documentation explain the visible release header.

Validation passed: full `make check`, independent `make self`, seed bootstrap,
`make check-release`, installation and `make installcheck`. Both installed
SDKs and both relocated archives passed the 28-command CLI matrix with their
default library paths. All ten release packages and their checksums passed
validation.


## Checksums

```
abf7f23ff4ac6d5bfef884fae7e7a812db596a14ded409981fade7f04601af7e  paslang-1.2.406-1-aarch64.pkg.tar.zst
44e04ace83599a721e698fd07881dd6fd666f13a1fa078b2d6f52d19c361a14e  paslang-1.2.406-1-x86_64.pkg.tar.zst
af37446487eda41ac705d6b8e1c137a945bf7f39089ca834bcfccd8881e87363  paslang-1.2.406-1.aarch64.rpm
27472c6e186d3212e096532be4871d70fffda9957dd042f0f6f0a304fa8ed0c5  paslang-1.2.406-1.x86_64.rpm
782e90b52a19b8cf57824a7a98fa9c9c485f4836a9d1c465b5abb076989d7cf2  paslang-1.2.406-aarch64-1.tgz
cc2367f9a511b16712ca3a2c40a60d5bc7d320ee682aa5cb74bdad16bbc83708  paslang-1.2.406-linux-amd64.tar.gz
1194ae5bdb765235d66525bba918a165b7d864a20e683daa99354998563425b9  paslang-1.2.406-linux-arm64.tar.gz
b2fd2db2c3bd2e1b18f7c43733e14db678c7a57f54f80d33430bc1f9c44f29ad  paslang-1.2.406-x86_64-1.tgz
8c0b51b185ddced30656e3d8ca15013619e482f9f511647e1647cb8795aeb3fe  paslang_1.2.406-1_amd64.deb
6a94f20eef1f83cb8023f3e0fb29daeba7fb8ee480e43f8ad592f8cbaf35dc0f  paslang_1.2.406-1_arm64.deb
```
