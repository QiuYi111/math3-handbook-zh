---
title: 一个数值与其平均数之间的距离是多少？
---

第三章用方差来限制计数与其均值之间的距离。切比雪夫不等式给出$\mathbb{P}(|X - \mathbb{E}X| \ge t) \le \mathrm{Var}(X)/t^2$，这样的尾部按$t^{-2}$衰减。随机图中许多计数的尾部按$e^{-c t^2}$衰减。本章对无法计算方差的函数证明这样的尾部衰减。

## 问题

设$\chi(G)$为图$G$的色数（D1，@def:chromatic-number），并设$G = G(n, p)$。没有公式能给出$\mathbb{E}[\chi(G)]$，也没有公式能给出$\chi(G)$的方差。P3，@ex:mart-chromatic仍然表明
$$ \mathbb{P}\big( |\chi(G) - \mathbb{E}[\chi(G)]| \ge \lambda \sqrt{n - 1} \big) \le 2 e^{-\lambda^2/2} \qquad \text{for } \lambda > 0 . $$
证明逐个顶点地揭示图。在看到顶点$k$之后，取在给定前$k$个顶点之间各边时$\chi(G)$的条件均值。这些均值构成一个鞅，其每步至多为1，再由 Azuma-Hoeffding 不等式（P3，@prop:mart-azuma）完成证明。

这个界对每个$p$都成立，而且证明不需要知道均值。但当$\chi$较小时，窗口$\lambda \sqrt{n}$没有用。在@fig:expo-opening中，色数是2或3；而当$n = 400$时，窗口约为$20 \lambda$。

## 样本说明了什么

在@fig:expo-opening中，平均度为$(n - 1) p$，当$n = 50$时为1.4，当$n = 400$时为1.8。一个图满足$\chi \le 2$当且仅当它没有奇数长度的圈。长度为$k$的固定圈出现的概率为$p^k$，而在$[n]$中共有$n (n - 1) \cdots (n - k + 1)/(2k)$个长度为$k$的圈。所以长度为$k$的圈的期望个数接近$((n - 1) p)^k/(2k)$，并且当$n$增大时，奇圈变得常见。

平均度$n^{0.1}$趋于无穷，所以当$n$大得多时，色数会超过3。问题是高概率下它取多少个值。@thm:expo-shamir-spencer回答了这个问题：当$p = n^{-\alpha}$时，对每个固定的$\alpha > 5/6$，色数至多取四个值。

## 本章的安排

此法有三个部分，本章将每一部分都作为工具来呈现。

1. 把函数写成鞅的最后一项。对于独立变量$f$的函数$\xi_1, \dots, \xi_N$，条件均值$\mathbb{E}[f \mid \xi_1, \dots, \xi_k]$构成 P3，@prop:mart-examples中的 Doob 鞅。对于$G(n, p)$，变量是点对或顶点，这个鞅是暴露鞅（@sec:expo-exposure）。
2. 限制它的步长。若改动一个$\xi_k$使$f$至多改变$c_k$，则鞅的第$k$步位于长度至多为$c_k$的区间内。
3. 限制尾部。霍夫丁引理（P1，@lem:lln-hoeffding-lemma）给出每一步指数矩的界，把这些界相乘就得到有界差分不等式，@thm:expo-bounded-differences。

@sec:expo-chromatic和@sec:expo-applications用这个工具研究色数、独立数、空桶以及超立方体中的集合。@sec:expo-talagrand证明塔拉格兰不等式，@sec:expo-lis用它把最长递增子序列的窗口从$n^{1/2}$改进为$n^{1/4}$。@sec:expo-limits说明这一方法的局限。

::: check chk:expo-opening
1. 当$n = 400$和$\lambda = 2$时，P3 的界给出$\mathbb{E}[\chi(G)]$周围什么区间，概率又是多少？
2. 求$G(n, n^{-0.9})$的三角形期望个数，其中$n = 400$。@fig:expo-opening中色数为$\chi = 3$的样本，大多数是由三角形造成的吗？
3. 若一个函数在单个顶点的边发生改变时至多改变1，为什么它给出的鞅每步至多为1？
:::
