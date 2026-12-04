# SpliceWeave

SpliceWeave integrates short-read RNA-seq and long-read Iso-Seq evidence for transcript structure and alternative splicing analysis.

## Source code

Download the [frozen SpliceWeave 0.1.8 source archive](./SpliceWeave-0.1.8-public-source.zip). It contains the Python package source, tests, documentation, example configurations, replay inputs, a wheel, and a SHA256 manifest. The archive SHA256 is `36fd601704a45b4a28b85eaf386406dc718a1a11acdf9a0696445483399f43fb`. Personal filesystem paths in configuration and replay sample tables were replaced with portable placeholders; the package source and wheel were not modified.

After extracting, verify the archive contents with `shasum -a 256 -c SHA256SUMS.txt`. Installation and replay commands are documented in `FREEZE.txt`. The frozen four-module manuscript experiment used version 0.1.7; version 0.1.8 is the subsequent frozen code snapshot.

No software license has been selected yet. Public access to the source archive does not grant permission to redistribute or modify it.

## 更新说明

2026-12-04 · SpliceWeave 0.1.8：解决迭代问题。
