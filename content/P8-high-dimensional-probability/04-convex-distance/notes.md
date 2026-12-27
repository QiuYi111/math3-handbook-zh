---
title: 补充阅读
---

## 历史

米歇尔·塔拉格兰德于1995年在一篇关于乘积空间的长篇论文中发表了凸距离及该不等式 [@talagrand1995]。该论文的应用包括装箱、递增子序列、首次通过时间和随机和的范数。1996年的一篇短文解释了这些思想 [@talagrand1996]。本章的证明就是他的归纳法。

塔拉格兰德于1988年给出了符号立方上的第一个版本 [@talagrand1988]。对于路径和装箱，此前的界来自鞅，见Wansoo T. Rhee与塔拉格兰德1987年的论文 [@rheetalagrand1987]。题57中的常数$4$见@lem:tcd-squares，收录于Donald Newman的书 [@newman1982]。

最长递增子序列的问题源自斯坦尼斯拉夫·乌拉姆。金洪·拜克、珀西·德弗特和库尔特·约瀚森于1999年发现了其极限定律 [@baikdeiftjohansson1999]。

@sec:tcd-computing的算法由 B. F. Mitchell、V. F. Dem'yanov 和 V. N. Malozemov [@mitchell1974] 提出。

## 后续内容

第5章用熵证明集中现象，也适用于最长递增链。第6章给出随机矩阵范数大小的界。

## 其他书目

Stéphane Boucheron、Gábor Lugosi和Pascal Massart详细论述了凸距离及其应用 [@boucheron2013, 第7章]。Michael Steele的讲义讲的是路径、匹配和子序列的概率论 [@steele1997]。

## 兰兰

Mathlib 中有汉明距离，记为 `hammingDist`，以及凸包，记为 `convexHull`[@mathlib2026]。其中未找到凸距离与塔拉格兰不等式。@lem:tcd-exponent与@prop:tcd-hull计划作为新的内容添加。
