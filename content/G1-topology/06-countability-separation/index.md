---
title: 可数性与分离公理
---

一个度量空间具有两种良好的性质，而拓扑空间可能失去这些性质。每个点都有可数多个半径为$1/n$的邻域球，且两个不相交的闭集可以被不相交的开集所分离。@fig:sax-opening展示了第二种性质的三个步骤：两个点、一个点与一个闭集，以及两个闭集，每一对都分别位于不相交的开集中。

::: figure fig:sax-opening {fig=g1-sax-opening width=0.95}
三个分离性质。左图：两个点$x$和$y$位于不相交的开集中，如同在豪斯多夫空间中。中图：一个点$x$和一个闭集$F$位于不相交的开集中，如同在正则空间中。右图：两个不相交的闭集$F$和$G$位于不相交的开集中，如同在正常空间中。
:::

本章列出这些性质并加以比较。可数公理要求可数的开集族：每个点处的、整个拓扑的，或每个开覆盖中的。分离公理要求开集把点和闭集分开。度量空间具有所有分离公理；对度量空间而言，可数公理几乎相同。一般情况下，它们彼此不同，Sorgenfrey线、Sorgenfrey平面和摩尔平面说明了这一点。本章末尾有一张表，列出十五个空间与十个性质，可当作本卷例子的地图。

## 目标

学完本章后，你可以：

- 检验一个空间是否满足第一可数公理、第二可数公理、可分性和Lindelöf性质，并在第一可数空间中使用序列；
- 陈述公理$T_0$、$T_1$、Hausdorff、正则和正常，并按强度排序。
- 证明紧致Hausdorff空间、正则Lindelöf空间、度量空间和良序集都是正规的；
- 判断哪些公理能传给子空间和乘积；
- 使用Jones引理证明Sorgenfrey平面和摩尔平面不正规；
- 在@sec:sax-table的表中找出具有给定性质列表的空间。

## 预备知识

从N3你需要可分度量空间以及度量空间中闭集的分离（@def:mtop-separable，@exr:mtop-countable-base，@cor:mcont-closed-sets）。从F1和F3你需要康托尔定理和基数$\mathfrak{c} = 2^{\aleph_0}$（@thm:cantor-power-set，@prop:crd-continuum），以及第一个不可数序数（@sec:wo-countable）。从第1到第5章你需要基、闭包、收敛、序拓扑、子空间、乘积、紧空间和Hausdorff空间（@def:tsp-basis，@def:tsp-closure，@def:tsp-convergence，@def:tsp-order-topology，@def:spq-subspace，@def:spq-product，@def:tcpt-compact，@def:tcpt-hausdorff）。
