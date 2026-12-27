---
title: 完备度量空间与贝尔纲定理
---

N3 证明了完备度量空间的贝尔纲定理。完备性是度量的性质，而一个拓扑空间可以有许多相容度量。本章讨论哪些空间有完备的相容度量，哪些拓扑空间的结论与贝尔定理相同。答案引出波兰空间，即描述集合论中的空间。它们的模型是所有自然数序列构成的空间：它是一棵树，每个点都是一条无穷分支（@fig:cplt-opening）。

::: figure fig:cplt-opening {fig=g1-cplt-opening width=0.9}
自然数有限序列组成的树。每个节点$s$的子节点是$s0, s1, s2, \dots$，图中只画出了其中一些。从根出发的无穷路径（例如粗线路径$1, 0, 2, \dots$）是$\mathbb{N}^{\mathbb{N}}$中的一个点$x$。路径经过节点$s = (1, 0)$的点构成开集$N_s$。
:::

第1节说明完备性不是拓扑性质，并给出完全可度量空间的定义。第2节在完备空间的子空间中找到这些空间：它们正是$G_\delta$集。第3节引入波兰空间，并证明每个波兰空间都是$\mathbb{N}^{\mathbb{N}}$的连续像。第4节对局部紧豪斯多夫空间证明贝尔定理，这些空间不一定可度量。第5节给出一种结构，在其中即使没有度量，柯西序列也有意义，即均匀空间。

## 目标

学完本章后，你可以：

- 证明两个同胚的度量空间可以在完备性上有所不同，并判断一个空间是否完全可度量；
- 证明：完备度量空间中的完全可度量子空间正是它的$G_\delta$集；
- 在空间$\mathbb{N}^{\mathbb{N}}$、其柱体及其树上工作，并将其映射到每一个波兰空间；
- 对局部紧豪斯多夫空间证明贝尔纲定理，并在度量空间之外使用它；
- 定义均匀空间、周围和柯西滤子，并求出度量空间和拓扑群的均匀结构。

## 预备知识

从 N3 需要完备度量空间、康托尔交集定理和贝尔纲定理（@def:cmpl-complete，@thm:cmpl-cantor-intersection，@thm:baire-category，@def:baire-space，@def:baire-g-delta，@prop:baire-rationals）。从第5、6、10章需要局部紧致性、单点紧化、正则性和可度量性（@def:tcpt-locally-compact，@thm:tcpt-one-point，@thm:sax-compact-normal，@def:metz-metrizable，@thm:metz-countable-product）。第5节使用第8章的滤子和第3章的拓扑群（@def:fil-filter-limit，@def:spq-topological-group）。
