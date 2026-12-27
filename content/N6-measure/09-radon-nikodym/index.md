---
title: 有符号测度与 Radon-Nikodym 定理
---

一个密度$f \ge 0$给出一个测度$A \mapsto \int_A f \, d\mu$（@prop:mct-density-measure）。如果$f$改变符号会怎样？考虑在$[0, 3]$上的$f(x) = \pi \cos \pi x + \frac12$，如图@fig:radn-opening所示。集合函数$\nu(A) = \int_A f \, dx$仍然是可数可加的，但可以为负。它的分布函数$F(x) = \sin \pi x + \frac{x}{2}$会上下波动。本章研究这类有符号测度，然后提出反向问题：哪些测度具有密度？

::: figure fig:radn-opening {fig=n6-radn-opening width=0.95}
左图：密度 $f(x) = \pi \cos \pi x + \frac12$ 定义在 $[0, 3]$ 上。$f$ 与坐标轴之间的区域，在 $f > 0$ 处涂彩色，在 $f < 0$ 处涂灰色。右图：$F(x) = \nu([0, x]) = \sin \pi x + \frac{x}{2}$。它在 $f > 0$ 处上升，在 $f < 0$ 处下降。右侧的虚线标出 $f$ 的零点 $x_0 \approx 0.551$、$2 - x_0$ 和 $2 + x_0$。
:::

首先我们定义有符号测度及其正集和负集（@sec:radn-signed）。每一个有符号测度将空间分成正部分和负部分（@sec:radn-hahn），因此它可表示为两个在不相交集合上定义的测度之差（@sec:radn-jordan）。一个测度$\nu$对另一个测度$\mu$绝对连续，当且仅当它不赋予$\mu$的零集任何质量（@sec:radn-absolute）。Radon-Nikodym 定理指出，此时$\nu$具有密度$d\nu / d\mu$（@sec:radn-theorem）。一般而言，$\nu$可分解为具有密度的部分和奇异部分（@sec:radn-lebesgue-decomposition）。该定理也给出了条件期望（@sec:radn-conditional），并为P1提供了其密度及其一般的条件期望（@sec:radn-link-p1）。

## 目标

学完本章后，你可以：

- 求一个有符号测度的正集与负集、Jordan 分解及其总变差；
- 证明 Hahn 定理和 Jordan 定理，并将它们与有界变差函数的 Jordan 分解对应起来；
- 检验两个测度的绝对连续性及相互奇异性；
- 用 $L^2$ 上的泛函证明 Radon-Nikodym 定理，并使用测度导数的链式法则；
- 将 $\mathbb{R}$ 上的测度分解为绝对连续部分、奇异连续部分和原子部分；
- 给定 σ-代数构造条件期望，并证明它存在且唯一。

## 预备知识

从第 2 章你需要测度、σ-有限测度、测度的唯一性以及直线上的 Borel 集（@def:salg-measure，@thm:salg-continuity，@thm:salg-uniqueness，@cor:salg-line）。从第 3 章你需要 Lebesgue-Stieltjes 测度、Cantor 测度和正则性（@thm:omeas-stieltjes，@prop:omeas-cantor-measure，@thm:omeas-regularity）。从第 5 章你需要可积函数（@def:lint-integrable，@prop:lint-zero-ae，@prop:lint-translation）、积分的绝对连续性（@thm:lint-absolute-continuity），以及 Riemann 积分和反常积分（@thm:lint-riemann，@thm:lint-improper）。从第 6 章你需要单调收敛定理及其级数形式（@thm:mct-monotone，@cor:mct-series-signed）、有密度的测度（@prop:mct-density-measure）以及 Borel-Cantelli 第一引理（@prop:mct-borel-cantelli）。从第 8 章你需要 Hölder 不等式以及 $L^2$ 上的有界泛函（@thm:lsp-holder，@prop:lsp-l2-functional）。从 N3 你需要有界变差函数（@thm:bv-jordan，@prop:bv-variation-continuous）。对于 @sec:radn-link-p1，了解 P1 中的分布、密度和条件期望会有帮助（@def:distribution，@def:density，@def:ce-general）。
