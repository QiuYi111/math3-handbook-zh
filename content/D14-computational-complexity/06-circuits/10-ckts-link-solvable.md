---
title: 链接：可解群
---

本节是A3群读者的专属内容。后续章节无需依赖本节。

## 为何五个点 {#sec:ckts-link-five-points link=A3}

Barrington 的构造对五个点的置换有效。四个点可以吗？证明需要$X$中的一组置换，其中不含$e$，并且每个元素$\sigma$都是$X$中两个元素的交换子。5-循环就构成这样一个集合。

::: proposition prop:ckts-solvable (可解群中不存在这样的集合) {lean="none: a short argument with the derived series; Mathlib has IsSolvable"}
设$G$是一个可解群（@def:solv-solvable）。不存在非空集合$X \subseteq G \setminus \{e\}$，使得每个$\sigma \in X$都具有形式$p \, q \, p^{-1} q^{-1}$，且$p, q \in X$。
:::

::: proof
设$G = G^{(0)} \supseteq G^{(1)} \supseteq \cdots$为导出列（@def:solv-derived-series）。设$X$是这样的集合：其中每个元素都是$X$中两个元素的交换子。我们通过对$i$的归纳来证明$X \subseteq G^{(i)}$。当$i = 0$时这显然成立。若$X \subseteq G^{(i)}$，则每个$\sigma \in X$都是$G^{(i)}$中两个元素的交换子，所以它属于$G^{(i+1)}$。由于$G$可解，存在某个$m$使$G^{(m)} = \{e\}$（@prop:solv-derived-criterion）。于是$X \subseteq \{e\}$；如果它不含$e$，那么$X$为空。
:::

至多四个点上的置换群都是可解群（@thm:solv-sn），所以该构造需要五个点。反过来，$S_5$不可解。它的导出列终止于$A_5$，一个单群（@thm:alt-a5-simple），其中每个元素都是若干交换子的乘积。A3 从右往左乘置换。这样就把$q^{-1}$与$p^{-1}$的交换子改写成$p \, q \, p^{-1} q^{-1}$，论证中其余部分不变。

共轭这里有个小陷阱。在$S_5$中，所有$24$个5-循环都共轭（@thm:alt-conjugacy）。在$A_5$中，它们分成两个类，每类$12$个（@ex:alt-classes-a5）。所以$\theta$的@lem:ckts-commutator不一定能选在$A_5$中。不过各列表中的置换仍都落在$A_5$里。

因此，该证明无法适用于四个状态。这是关于证明本身的陈述：宽度为$4$的分支程序也可能使用非置换函数。

::: check chk:ckts-link-solvable
1. $S_4$的导出列中最后一个非平凡群是哪个？为什么在那里交换子也无济于事？
2. 设$X$为$A_5$中所有3循环的集合。每个3循环是否可表示为两个3循环的交换子？
:::
