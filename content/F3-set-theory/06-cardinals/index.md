---
title: 基数与积、并的基数
---

按方格逐个列出自然数的有序对：先列出$(0, 0)$，再列出最大项为$1$的三个有序对，然后是最大项为$2$的五个有序对，依此类推。每个有序对都有一个位置，每个位置也都有一个有序对。因此，自然数的有序对与自然数一样多。@fig:crd-opening展示了$5 \times 5$方格上的排列。对任意无限序数上的有序对使用同样的顺序，即可证明$\kappa \cdot \kappa = \kappa$对每个无限基数$\kappa$成立。

::: figure fig:crd-opening {fig=f3-crd-opening width=0.55}
$5 \times 5$上的标准序。路径按顺序连接各个有序对，每个有序对都标有它的位置。路径依次填满正方形$1 \times 1$、$2 \times 2$、$3 \times 3$，依此类推，在离开每个正方形之前都把它填满。因此，正方形$n \times n$包含位置$0$到$n^2 - 1$。
:::

F1比较了集合的大小，但没有说明大小是什么。本章把大小变成了集合。一个集合的基数就是与它等势的最小序数，而基数就是初始序数。哈托格斯定理对每个集合给出一个不能单射到该集合中的序数，且不使用选择公理。借助它，无限基数排成一个递增的列表，即阿列夫$\aleph_0 < \aleph_1 < \aleph_2 < \dots$。然后本章定义基数的和、积与幂，证明无限基数的和与积都是其中的最大值，并计算分析中各集合的大小。最后一节用Lean陈述同样的事实。

## 目标

学完本章后，你可以：

- 判断哪些序数是基数，并求一个良序集的基数；
- 证明哈托格斯定理，并定义阿列夫$\aleph_\alpha$和初始序数$\omega_\alpha$；
- 对基数进行加、乘和乘方运算，并运用这些运算的法则；
- 证明对每个无限基数，$\kappa \cdot \kappa = \kappa$都成立；并证明当两者中有一个是无限的且都不为零时，$\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$成立；
- 用@alg:crd-cantor-pairing和@alg:crd-canonical-order计算康托配对函数以及$\omega \times \omega$上的标准序；
- 估计若干集合的并的大小，并说明选择公理在哪里起作用；
- 把$\mathbb{R}$、$\mathbb{R}^n$、$C(\mathbb{R})$和$\mathbb{R}^{\mathbb{R}}$的大小表示为贝特数；
- 阅读 Mathlib 的语句 `Cardinal.mul_eq_self`、`Cardinal.power_def` 和 `Cardinal.mk_real`。

## 预备知识

你需要F1第10章的等势集合、施罗德-伯恩斯坦定理和康托尔定理（@def:equinumerous、@thm:schroeder-bernstein、@thm:cantor-power-set）。你需要第3章的序数和序型（@def:wo-ordinal、@thm:wo-ordinal-type），以及第4章的超限归纳法和超限递归法（@thm:tfr-induction、@thm:tfr-recursion）。第5章给出了序数运算，本章将把它们与基数运算作对比。第6.8节用到前面各章的Lean内容。
