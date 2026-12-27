---
title: 拓扑空间与基
---

在N3中，一个度量空间的子集是开集，当且仅当其中每一个点都是该集合内的某个球的中心。这些开集满足三条规则：空集和整个空间都是开集，任意多个开集的并集仍是开集，有限个开集的交集也是开集（@thm:mtop-open-set-algebra）。N3第2章的许多结论都依赖于这些规则，而并不依赖距离。

::: figure fig:tsp-opening {fig=g1-tsp-opening width=0.8}
三个点上的拓扑（不计点的改名）。灰色图形是整个空间，每个彩色轮廓是除空集和整个空间之外的一个开集。每幅图下方是该类型拓扑的个数。九个数相加等于29。
:::

本章把这三条规则作为公理。集合上的拓扑就是满足这三条规则的子集族，其中的集合称为开集。有些拓扑不能由度量得到。有限集合上的拓扑可以像@fig:tsp-opening中那样列出并计数。本章在这一框架下定义闭集、闭包、邻域和序列的极限，并说明一个小的集合族，即基或子基，如何确定一个拓扑。

## 目标

学完本章后，你可以：

- 检验拓扑的公理，并处理离散拓扑、平凡拓扑、余有限拓扑、余可数拓扑和序拓扑；
- 求一个集合的闭包、内部、边界和极限点；
- 用闭集、闭包算子、邻域或基来描述一个拓扑；
- 通过基来比较两个拓扑；
- 给出一个空间，其中的序列不能刻画集合的闭包；
- 用计算机计算小有限集上的拓扑个数。

## 预备知识

从N3第2章你需要度量空间的开集与闭集、聚点、内部、闭包和边界，以及序列的极限（@def:mtop-open-set、@thm:mtop-open-set-algebra、@def:mtop-closed-set、@def:mtop-limit-point、@def:mtop-closure、@thm:mtop-closure-limits、@def:mtop-limit、@thm:mtop-closed-sequential）。从F1你需要补集和德摩根定律、可数集和全序（@def:complement、@prop:sets-de-morgan-families、@def:countable、@def:total-order）。@sec:tsp-subbases用到了F3第3章的序数（@def:wo-ordinal、@def:wo-successor、@def:wo-limit）。
