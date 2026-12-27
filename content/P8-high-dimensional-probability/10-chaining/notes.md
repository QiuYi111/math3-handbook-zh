---
title: 补充阅读
---

## 历史

保罗·莱维发现了布朗运动的连续模 [@levy1937]，后来又用二进制点构造了布朗运动 [@levy1948]。安德雷·柯尔莫哥洛夫和弗拉基米尔·季霍米罗夫对许多函数类的网统计了球的个数，并把这一数的对数称为$\varepsilon$-熵 [@kolmogorovtikhomirov1959]。理查德·杜德利定义了希尔伯特空间中集合的熵积分，并证明了熵积分有限时高斯过程的路径连续 [@dudley1967】。弗拉基米尔·苏达科夫把高斯过程的上确界与其指标集的熵联系起来 [@sudakov1969]。后来，杜德利把@eq:chn-dudley的功劳归于苏达科夫 [@dudley2016]。

泽维尔·费尔尼克证明了该积分也是平稳过程的下界（@exr:chn-stationary）[@fernique1975]。戴维·波拉德用链式方法研究经验过程，所用的是函数类在样本上的熵@pollard1990。

## 后续章节

第11章使用稀疏向量的熵界。第12章用分区序列替代了网。

## 其他书籍

兰兰的书第八章讨论了相同主题@vershynin2018。本的书第二章说明了熵积分在何处失效@talagrand2021。莱多克斯与塔拉格兰德的书第十一章介绍了奥尔利茨范数下的链式方法，如@exr:chn-psi1@ledouxtalagrand1991所示。

## 兰兰

Mathlib 包含 `Metric.coveringNumber`，以及柯尔莫哥洛夫的矩条件 `ProbabilityTheory.IsKolmogorovProcess`[@mathlib2026]。它没有可分版本，也没有熵积分。
