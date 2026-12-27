---
title: 无界、闭合且可闭合的算子
---

在量子力学中，直线上粒子的位置$Q$和动量$P$满足$PQ - QP = -iI$。有界算子做不到这一点。如果做到，那么对每个$n$都有$P Q^n - Q^n P = -in Q^{n-1}$，而左边的范数至多为$2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert$。因此对所有$n$，$n$都保持小于$2 \lVert P \rVert \lVert Q \rVert$（@fig:ubd-opening）。

::: figure fig:ubd-opening {fig=n12-ubd-opening width=0.95}
动量与位置的截断$P_m$和$Q_m$限制在前$m$个埃尔米特函数上，除一个角外都满足$P_m Q_m - Q_m P_m = -iI$。点表示$\lVert P_m Q_m^n - Q_m^n P_m \rVert / \lVert Q_m^{n-1} \rVert$，其中$m = 10$和$20$，该关系会使它等于$n$。它们始终低于$2 \lVert P_m \rVert \lVert Q_m \rVert$，虚线表示：$23.6$，其中$m = 10$；以及$58.0$，其中$m = 20$。
:::

出路在于放弃有界性。物理中的算子作用于一个稠密子空间，即其定义域，而该定义域是算子的一部分。本章建立具有定义域的算子的语言，包括闭算子和可闭算子、核以及谱，谱可以为空，也可以是$\mathbb{C}$。

## 目标

学完本章后，你将能够：

- 证明$PQ - QP = -iI$在有界算子中无解，并说明物理中的算子为何具有定义域。
- 把算子看作定义域和线性映射组成的一对，并求出和、积与逆的定义域；
- 判断一个算子是闭的还是可闭的，并计算它的闭包；
- 证明一个子空间是核，例如$C_c^\infty(\mathbb{R}^n)$是$-\Delta$在$H^2(\mathbb{R}^n)$上的核；
- 求带边界条件的导算子以及乘法算子的谱和预解式；
- 计算差分矩阵的特征值和预解式范数，并说明它们能说明算子的哪些方面，不能说明哪些方面。

## 预备知识

从N7部分，你需要闭算子（@def:omap-closed-operator）、闭图像定理和有界逆定理（@thm:omap-closed-graph，@thm:omap-bounded-inverse）、Hellinger-Toeplitz定理（@thm:omap-hellinger-toeplitz）以及Volterra算子（@def:bop-volterra）。你还需要有界算子的谱（@def:sptr-spectrum，@def:sptr-parts，@def:sptr-approximate，@prop:sptr-resolvent-identity，@thm:sptr-closed-bounded）和乘法算子的谱（@def:bop-multiplication，@cor:gelf-multiplication）。从N6部分，你需要$L^2$及其稠密类（@thm:lsp-riesz-fischer，@thm:lsp-dense）、控制收敛定理（@thm:mct-dominated）和绝对连续函数（@def:ldiff-absolutely-continuous，@thm:ldiff-ftc）。从N8部分，你需要@prop:ftr-schwartz-dense、Plancherel定理（@thm:plch-plancherel）、Sobolev空间（@def:tdis-sobolev，@prop:tdis-sobolev-integer），以及$-\Delta$作为乘子（@prop:fpde-laplacian-multiplier）。

$\mathcal{H}$是具有内积$\langle x, y \rangle$的复希尔伯特空间，关于$y$线性，关于$x$共轭线性。在$L^2$上，内积为$\langle f, g \rangle = \int \overline{f} g$。
