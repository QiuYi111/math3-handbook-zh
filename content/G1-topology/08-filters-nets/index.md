---
title: 滤子与网
---

在度量空间中，序列可以刻画一个集合的闭包、检验连续性、检验紧致性。在一般空间中，它们做不到。第1、2章提到了余可数直线，其中集合闭包里的某些点，该集合的序列永远达不到。本章用按更大序集编号的点族来代替序列。@fig:fil-opening展示主要例子：这个网在每个邻域里取一个点，较小的邻域排在后面。$p$

::: figure fig:fil-opening {fig=g1-fil-opening width=0.8}
一个收敛到$p$的网。它的指标是$p$的邻域，较小的邻域排在后面。在每个邻域$U$中，该网取一个点$x_U$，画在下一个更小集合的外面。较后指标对应的点落在更小的集合里，因此不断逼近$p$。
:::

把这个想法精确化有两条途径。网是从有向集出发的函数，如图。滤子是一族“大集合”，见 F3 节，第9章。两者给出同样的理论，本章加以证明。网看起来像序列，所以 N3 的证明稍加改动即可沿用。滤子是集合的族，所以不需要指标集，Mathlib 用它作为描述一切极限的语言。

最后一节使用超滤子。空间紧致，当且仅当它上面的每个超滤子都收敛。第9章用这个判别法证明 Tychonoff 定理。

## 目标

学完本章后，你可以：

- 给出序列刻画不了闭包的空间，并证明第一可数空间是序列空间；
- 用网和滤子求闭包、检验连续性、检验 Hausdorff 性质；
- 从网得到它的尾部滤子，从滤子得到它对应的网，并说明两者为何给出同样的极限；
- 从聚点构造一个收敛的子网；
- 证明：空间紧致，当且仅当它上面的每个超滤子都收敛，当且仅当它上面的每个网都有收敛的子网。

## 先决条件

F3 中需要：滤子、超滤子及其用 Zorn 引理得到的存 在性（@def:club-filter、@def:club-ultrafilter、@prop:club-ultrafilter-char、@thm:club-ultrafilter-exists），以及可数个可数序数的集合总有小于$\omega_1$的上界（@thm:cof-successor-regular、@lem:cof-bounded）。N3 中需要：度量空间中的序列。第1、2章中需要：邻域、收敛序列、序拓扑、点处的连续性以及用开集刻画闭包（@def:tsp-neighbourhood、@def:tsp-convergence、@def:tsp-order-topology、@def:tmap-continuous-at、@prop:tsp-closure-limit-points）。第5、6章中需要：用闭集刻画紧致性、Hausdorff 空间和第一可数空间（@thm:tcpt-fip、@def:tcpt-hausdorff、@def:sax-first-countable、@thm:sax-sequence-lemma）。
