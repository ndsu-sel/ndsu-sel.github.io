---
layout: post
title:  "Stack Overflowの分析"
permalink: /projects/so
---
Stack Overflowの分析
---

### Q&Aサイトの分析と課題

Stack Overflowなどの開発者向けQ&Aサイトには、質問への回答やコード例が大量に蓄積されています。
多くの開発者が、これらをコピーして自分のプログラムに取り入れています。
しかし、投稿された時点のコードが、今の環境でも動くとは限りません。
ライブラリや言語のバージョンが変わったり、元の投稿が修正されたりするためです。
また、Q&Aサイトの情報と、公式の言語ドキュメントは別々に存在しており、両者を行き来するのは手間がかかります。

### 研究事例

Stack Overflowのコード片の品質と、その利用の分析、および公式ドキュメントとの関連づけに取り組んでいます。

- コード片の変更に追従しないGitHubプロジェクトの分析 *(栗原ら, "Stack Overflowのコード片へ加えられた変更に追従しないGitHubプロジェクトの変更パターン分類による考察," 電子情報通信学会論文誌D, 2022)*{:.text-small}
- コード片のPythonバージョン互換性の問題の調査 *(S. Yang et al., "Unveiling Python Version Compatibility Challenges in Code Snippets on Stack Overflow," IEICE Transactions on Information and Systems, 2024)*{:.text-small}
- Stack Overflowと言語ドキュメントを紐づける手法 *(鬼塚ら, "Stack Overflowと言語ドキュメント間の相互参照のための紐づけ手法," 情報処理学会論文誌, 2025)*{:.text-small}