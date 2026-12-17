---
layout: post
title:  "ソフトウェア部品表(SBOM)"
permalink: /projects/sbom
---
ソフトウェア部品表(SBOM)
---

### SBOMとは

現代のソフトウェアは、多数のOSSライブラリを組み合わせて作られています。
そのため、脆弱性やライセンス違反のリスクは、サプライチェーンを通じて広く波及します。
SBOM（Software Bill of Materials: ソフトウェア部品表）は、ソフトウェアに含まれる部品や依存関係、ライセンスなどを機械可読な形式で記録したもので、セキュリティ対策の基盤として注目されています。
普及が進む一方で、正確な生成やツール間の差異、現場での活用には課題が残っています。

### 研究事例

ソフトウェアサプライチェーンセキュリティを支えるSBOMの生成・統合・活用に取り組んでいます。

- Q&Aサイトを通したSBOM利用者視点での課題分析 *(W. Otoda et al., "SBOM Challenges for Developers: From Analysis of Stack Overflow Questions," SERA 2024)*{:.text-small}
- 脆弱性診断とファイル検証を行うツールOsmy *(R. Kishimoto et al., "Osmy: A Tool for Periodic Software Vulnerability Assessment and File Integrity Verification using SPDX Documents," SANER 2024)*{:.text-small}
- SBOM消費ツールのための評価用データセット *(R. Kishimoto et al., "A Dataset of Software Bill of Materials for Evaluating SBOM Consumption Tools," MSR 2025)*{:.text-small}
- 複数のSBOM生成ツールの出力を統合するsbom-unifier *(Y. Moriwaki et al., "sbom-unifier: Integration Framework for Heterogeneous SBOMs," ICSME 2026)*{:.text-small}