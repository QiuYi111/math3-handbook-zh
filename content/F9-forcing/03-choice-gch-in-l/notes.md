---
title: 补充阅读
---

## 历史

库尔特·哥德尔于1938年宣布了选择公理（AC）和广义连续统假设（GCH）的一致性 [@godel1938]，他1940年的著作给出了完整证明 [@godel1940]。罗纳德·詹森对$\mathbf{L}$进行了更细致的研究。论文[@jensen1972]中包含了钻石原则和$\mathbf{L}$中的苏斯林树。

米哈伊尔·苏斯林的问题是《数学基础》（Fundamenta Mathematicae）第一卷中的第3题 [@suslin1920]。久罗·库雷帕在其关于分叉集的工作中把这个问题转化为关于树的问题 [@kurepa1935]。这项工作还包含了纳赫曼·阿龙扎扬的树。斯坦利·滕嫩鲍姆 [@tennenbaum1968] 和托马斯·耶赫 [@jech1967] 用力迫法证明，ZFC不能否定苏斯林直线的存在。罗伯特·索洛维和滕嫩鲍姆证明，ZFC也不能证明它的存在 [@solovaytennenbaum1971]。

## 后续内容

第六章和第八章常常从满足GCH的模型出发，@thm:gchl-consistency可以无代价地给出这样的模型。第7.6节把苏斯林树当作偏序集使用，第9.4节和第9.7节则给出一个不含苏斯林树的模型。第十章把凝聚引理用于可测基数。第11.6节考察$\mathbf{L}$中的实数及其良序。

## 其他书籍

书籍[@kunen2011，第II.6、III.5和III.7节]和[@jech2003，第9、13和15章]论述了本章的所有内容。书籍[@devlin1984]从头到尾讲的都是$\mathbf{L}$。

Mathlib 把闭无界集表示为`IsClub`，把驻留集表示为`IsStationary`，把基数$\mathfrak{c}$和$\aleph_1$表示为`Cardinal.continuum`和`Cardinal.aleph 1`[@mathlib2026]。GCH 在 Mathlib 里可以一句话表述出来。类$\mathbf{L}$和苏斯林树还没有加入 Mathlib。
