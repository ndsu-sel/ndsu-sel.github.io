---
layout: post
title:  "OSSライセンス"
permalink: /projects/license
---
OSSライセンス
---

### OSSライセンスとは

OSS（オープンソースソフトウェア）は、ライセンスに従えば誰でも利用・改変・再配布できます。
ただし、ライセンスごとに守るべき条件が異なります。
たとえば、著作権表示の保持やソースコードの公開を求めるものがあります。
多数のOSSを組み合わせる現代の開発では、ライセンス同士が矛盾しないかを確認することが難しくなっています。
また、ライセンス文書は自然言語で書かれているため、条件を機械的に扱うことも容易ではありません。

### 研究事例

大規模なOSSを対象としたライセンスの不整合の検出や、LLMを用いたライセンス条項の理解に取り組んでいます。

- 大規模OSSプロジェクトにおけるライセンス不整合の検出手法 *(Y. Wu et al., "A Method to Detect License Inconsistencies in Large-Scale Open Source Projects," MSR 2015)*{:.text-small}
- 大規模OSSコレクションにおけるライセンス不整合の分析 *(Y. Wu et al., "Analysis of license inconsistency in large collections of open source projects," Empirical Software Engineering, 2017)*{:.text-small}
- LLMによるライセンス条項の識別 *(T. Nagasaki et al., "Understanding Open-Source Licenses with License Term Identification Using Large Language Models," Journal of Information Processing, 2026)*{:.text-small}

### 事例：LLMによるライセンス条項の識別

OSSライセンスの文書は長く、「何ができて、何をしてはいけず、何をしなければならないのか」を読み取るのは大変です。
そこで、大規模言語モデル（LLM）にライセンスを読ませて、その内容を正しく理解できるかを調べました。
ライセンスごとに、ライセンスの条項（たとえば、改変や再配布についての決まり）と、その条項が「できる」「してはいけない」「しなければならない」のどれにあたるかを、すべての組み合わせについて判定させました。
LLMはある程度正確に答えられる一方で、正解率は条項や判定の種類によって異なりました。
また、どのように間違えたかを分析し、条項の定義をより明確にすることによって改善できる可能性も見えてきました。

- *出典：T. Nagasaki et al., "Understanding Open-Source Licenses with License Term Identification Using Large Language Models," Journal of Information Processing, 2026*{:.text-small}
