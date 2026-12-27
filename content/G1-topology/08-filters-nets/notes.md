---
title: 补充阅读
---

## 历史

E. H. Moore 和 H. L. Smith 在1922年提出了第一个一般的极限理论@moore1922。他们的极限沿一组指标进行，其中任意两个指标都有共同的后继。例子包括数列的极限、函数在一点处的极限和黎曼积分。这些 Moore-Smith 序列就是本章的网。“网”这个名称以及我们使用的子网定义是后来由 J. L. Kelley 在1950年提出的@kelley1950conv。Kelley 引入了通用网，证明了每个网都有通用子网，从而使网具有超滤子那样的力量。

亨利·卡坦于1937年发表了两篇短论，引入了滤子与超滤子 [@cartan1937]。卡坦是布尔巴基小组的成员，布尔巴基在其《一般拓扑学》中将滤子作为极限的语言，该书的第一章于1940年出版。理查德·阿伦斯于1950年在一篇关于数列极限的论文中提出了@exr:fil-arens空间 [@arens1950]。

## 后续内容

第9章用超滤子证明 Tychonoff 定理：乘积空间上的超滤子投影到各因子后收敛（@prop:fil-image-ultrafilter、@exr:fil-product-convergence），所以它本身收敛。同一章构造$\beta \mathbb{N}$，即$\mathbb{N}$上所有超滤子构成的空间。第11章定义柯西滤子和完备一致空间，其中滤子代替了柯西序列。F9 中，力迫法从偏序上的泛滤子出发，构造集合论的新模型。

## 其他书籍

[@engelking1989, 1.6节] 把网与滤子并列讨论，并讲述了历史。[@munkres2000, 第3章] 用一组补充习题介绍网。在 Mathlib 中，每个极限都是关于滤子的陈述@mathlib2026。滤子的类型是 `Filter`，`Filter.NeBot` 表示不含 $\emptyset$ 的滤子，`Filter.Tendsto`、`nhds`、`Filter.map`、`Filter.atTop` 和 `nhdsWithin` 是@sec:fil-filters中的名称。滤子的聚点是 `ClusterPt`，函数沿滤子（作为网）的聚点是 `MapClusterPt`。超滤子是 `Ultrafilter`，`Ultrafilter.map` 是滤子的像，`Ultrafilter.of` 是把滤子扩张为超滤子的操作。序列空间是 `SequentialSpace`，`IsSeqClosed` 表示序列闭集，每个 `FirstCountableTopology` 都是它的实例。@thm:fil-compact-ultrafilters 对应 `isCompact_iff_ultrafilter_le_nhds`，@thm:fil-closure-filters 中关于序列的第3部分对应 `tendsto_nhds_unique`。
