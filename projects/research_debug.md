---
layout: post
title:  "デバッグ支援"
permalink: /projects/debug
---
デバッグ支援
---

### 従来型のデバッグと課題

プログラムの不具合の原因を探すデバッグは、開発コストの大きな部分を占める作業です。
従来のデバッガは、実行を一時停止して状態を確認する方式が中心で、「その値はいつ、なぜそうなったのか」を後から遡るのは容易ではありません。

### 研究事例

実行トレースを使って過去の状態をたどり、コードの変更が実行にどう影響したのかを把握しやすくする研究を行っています。

- コードと実行トレースの変更を並べて比較するdidiffff *(T. Kanda et al., "didiffff: A Viewer for Comparing Changes in both Code and Execution Traces," ICPC 2022)*{:.text-small}
- 実行経路の比較と可視化でコードレビューを支援するJCompaths *(神田ら, "JCompaths: 実行経路の比較と可視化を行うコードレビュー向けツール," コンピュータ ソフトウェア, 2025)*{:.text-small}

### 参考画像

JCompathsの実行例。
赤の行を不等号を書き換えて緑の行に変更したところ、if文に入るループが変わり（83行目からの色付きの四角）、紫色の変数の内容が変化した（丸123）ことが可視化されている。

![JCompaths](/static/projects/article/debug_jc-m82.png)
