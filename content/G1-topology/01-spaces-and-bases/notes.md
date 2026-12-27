---
title: 补充阅读
---

## 历史

莫里斯·弗雷歇在1906年的博士论文中研究了抽象集合中的极限：函数集、曲线集或点集，这些集合上有距离，或给出了序列极限的规则 [@frechet1906]。1914年，费利克斯·豪斯多夫迈出了一步，转向用邻域给出的空间 [@hausdorff1914]。他的公理（A）、（B）和（C）就是@exr:tsp-hausdorff-axioms中的公理，他的公理（D）则用不相交的邻域把两个点分开。第6章研究这条公理。

1922年，卡西米尔·库拉托夫斯基以闭包为基本概念 [@kuratowski1922a]。这篇论文是他1920年学位论文的第一部分，讨论的对象是欧几里得空间中的点集。他把闭包的四个性质取作公理（就是@def:tsp-kuratowski中的那些性质），并由此推出闭集与开集理论的其余内容。在同一篇论文中，他证明：闭包与补集最多只能生成十四个集合，并且给出了直线上一个能生成十四个集合的例子，如@thm:tsp-fourteen所示。

半开区间作为基出现于罗伯特·索根弗雷1947年的一则简短笔记 [@sorgenfrey1947]。他用直线$\mathbb{R}_{\ell}$说明：两个仿紧空间的乘积不一定是仿紧的。正方形$\mathbb{R}_{\ell} \times \mathbb{R}_{\ell}$不满足第6章的一条分离公理。

## 它去了哪里

第2章用开集定义连续映射，第3章用旧空间构造新空间，如子空间、乘积和商。第4章研究连通空间，第6章研究分离公理，并以$\mathbb{R}_{\ell}$和$[0, \omega_1)$作为检验例子。第8章用网和滤子代替序列，它们能在每个空间中找到闭包，而@prop:tsp-cocountable-sequences中的序列做不到。

## 其他书籍

[@munkres2000，第2章] 讨论基、子基、序拓扑和闭包，顺序与本章相同，并有许多习题。Mathlib 用类 `TopologicalSpace` 定义一个空间，并用到 `IsOpen`、`IsClosed`、`closure`、`interior`、`frontier`、`nhds`、`TopologicalSpace.IsTopologicalBasis`和`TopologicalSpace.generateFrom`[@mathlib2026]。
