---
title: 补充阅读
---

## 历史

N3 解释了闭有界区间覆盖性质是如何源于海涅和博雷尔的工作。莫里斯·弗雷歇在1906年的论文中首次使用“紧致”一词，用来描述每个无穷子集都有一个聚点的性质[@frechet1906]，这在@sec:tcpt-variants的语言中称为聚点紧致性。对于度量空间，这种性质与覆盖形式等价，因此这两种含义曾并存多年。

保罗·亚历山大罗夫与保罗·乌里松于1924年发表了一篇关于拓扑空间理论的论文@alexandroffurysohn1924。他们在文中将满足每个开覆盖都有有限子覆盖的空間称为双紧空间。这正是我们所说的紧致性，且@exr:tcpt-bicompact将其与弗雷歇的形式进行了比较。术语“双紧”在几十年间主要见于俄语文献中，后来“紧致”一词逐渐取代了它。在同一卷《数学年刊》中，亚历山大罗夫还研究了局部紧空间的度量化问题@alexandroff1924。此后，单点紧化以他的名字命名，通常称为亚历山大罗夫紧化。

费利克斯·豪斯多夫于1914年[@hausdorff1914]将@def:tcpt-hausdorff的分离性纳入其对空间的公理之中。因此，以他名字命名的空间，在他看来都是所有空间。

## 它去了哪里

第六章说明每个紧致豪斯多夫空间都是正常的，第七章利用乌尔苏恩引理在该空间上构造连续函数。第八章通过网和超滤子检验紧致性，第九章证明每个紧致空间的积仍是紧致的。恰当映射在G4中再次出现，它们是具有良好无穷远行为的流形映射，平面的一点紧化是N5中的黎曼球面。

## 其他书籍

@munkres2000第3章讨论了紧空间、极限点紧性和局部紧性，以及单点紧化。@engelking1989第3章深入讨论了紧空间，并把狭义映射（英文原名为 perfect maps）与可数紧性一并讨论。在 Mathlib 中，紧空间由`CompactSpace`表示，紧集由`IsCompact`表示，开覆盖的形式为`isCompact_iff_finite_subcover`，闭集形式为`isCompact_iff_finite_subfamily_closed`。Hausdorff 空间由`T2Space`表示。@sec:tcpt-hausdorff中的结论对应`IsClosed.isCompact`、`IsCompact.isClosed`、`IsCompact.image`和`Continuous.homeoOfEquivCompactToT2`，有限乘积用到`IsCompact.prod`。Mathlib 有`SeqCompactSpace`和`LocallyCompactSpace`，单点紧化是`OnePoint`。其狭义映射是`IsProperMap`。Mathlib 把它们定义为这样的连续映射：与任一空间作乘积后仍为闭映射；`isProperMap_iff_isClosedMap_and_compact_fibers`和`isProperMap_iff_isCompact_preimage`把这一概念与我们的定义联系起来@mathlib2026。
