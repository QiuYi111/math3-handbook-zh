---
title: 补充阅读
---

## 历史

Samuel Eilenberg 和 Saunders Mac Lane 在 1945 年定义了范畴、函子和自然变换 [@eilenbergmaclane1945]。他们的目标是说清“自然”这个词：他们想说明为什么有限维空间与其双对偶空间的同构是自然的，而与对偶空间的同构不是。为了表述这一点，需要函子；而范畴是作为函子的源和目标而引入的。他们后来说，定义范畴是为了定义函子，定义函子是为了定义自然变换。他们的论文已经包含群范畴、空间范畴、对偶范畴、两个范畴的积以及箭头的对偶性，并指出了@sec:cat-size中讨论的大小问题。

Mac Lane 在 1950 年看到，群论的大部分内容可以只用箭头来表述 [@maclane1950]。他把群的直积和自由积写成一对对偶概念，并寻找群范畴所满足的公理。在较早的代数书中，“单态射”和“满态射”指的是单射同态和满射同态。通过消去来定义这两个词的用法@def:cat-mono-epi来自范畴的研究，当@thm:cat-epi-ring这类例子出现时，两种含义就分开了。

每个群的满态射是否都是满射，这个问题多年来一直悬而未决。已有利用带并合的自由积给出的证明；1970 年，C. E. Linderholm 给出了利用陪集置换的简短证明，@thm:cat-epi-grp用的就是这个证明 [@linderholm1970]。同年，Peter Freyd 证明了带点空间的同伦范畴不存在到集合的忠实函子 [@freyd1970]。所以一个范畴可以很大、很自然，而它的箭头未必是集合之间的映射。@exr:cat-freyd-outline概述了他的论证。

Grothendieck 在 20 世纪 60 年代初引入了宇宙，用于代数几何中层的范畴这样的大范畴。它们以不可达基数为代价，解决了@sec:cat-size中的大小问题。

## 后续内容

第 2 章定义函子（范畴之间的箭头）和自然变换（函子之间的箭头）。从$\mathsf{Grp}$和$\mathsf{Top}$到$\mathsf{Set}$的遗忘函子，解释了@sec:cat-opening中的说法：自由群有两种箭头。第 3 章探讨两个范畴何时具有相同的形状，并证明$\mathrm{Mat}_K$与有限维向量空间具有相同的形状。第 4 章证明米田引理，并把@fig:cat-opening中的四个三角形归结为一条陈述，即一个函子的表示。第 5 章把极限定义为@sec:cat-small中小范畴上的极限，第 6 章讨论伴随。单态射和满态射在第 9 章再次出现，其中阿贝尔范畴是指每个单态射都是核、每个满态射都是余核的范畴。

后续章节的程序使用程序包`fincat`，它们增加了函子、自然变换和有限范畴的极限。在 Mathlib@mathlib2026中，类型`C`上的范畴结构是`CategoryTheory.Category C`，复合按图示顺序写作`f ≫ g`，其定律是`Category.assoc`和`Category.id_comp`。同构是一种结构`CategoryTheory.Iso`，相应的性质是`CategoryTheory.IsIso`。单态射和满态射分别是类`CategoryTheory.Mono`和`CategoryTheory.Epi`，可分裂的单态射和满态射分别是`CategoryTheory.SplitMono`和`CategoryTheory.SplitEpi`。对偶范畴是`Cᵒᵖ`，积范畴是`CategoryTheory.prod`，切片范畴是`CategoryTheory.Over X`，广群是`CategoryTheory.Groupoid`，满子范畴是`CategoryTheory.ObjectProperty.FullSubcategory`。

## 其他书籍

[@maclane1998, 第 I 章] 是本章的经典来源。它篇幅短，假定读者了解群、环和空间，并包含许多例子。[@riehl2016, 第 1 章] 覆盖相同内容，有更多拓扑学的例子，并详细讨论了大小问题。[@leinster2014, 第 1 章] 面向初次接触范畴的读者，习题很好。这三本书都包含本章习题所问的关于环与群的满态射的事实。
