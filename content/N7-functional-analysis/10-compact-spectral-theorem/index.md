---
title: 紧自伴算子的谱定理
---

对称矩阵有由特征向量构成的正交归一基，在这组基下它是对角矩阵。一根两端固定的弦，其振动模式是$\sin(n \pi x)$，弦的每一种形状都是这些模式的叠加。@fig:cst-opening展示了前四个模式。本章证明这两件事是同一个定理。希尔伯特空间上的紧自伴算子在一组正交归一特征向量下是对角算子，且其特征值趋于$0$。弦的算子$K$就是这样的算子，其特征向量就是这些模式。

::: figure fig:cst-opening {fig=n7-cst-opening width=0.8}
弦在$[0, 1]$上的前四个振动模式$\sin(n \pi x)$，其中$n = 1, 2, 3, 4$。
:::

## 目标

学完本章后，你能够：

- 证明紧自伴算子的谱定理；
- 用极小-极大原理刻画特征值，并用检验函数和雷利-里茨方法估计它们；
- 定义紧自伴算子的函数、正算子的平方根，以及紧算子的奇异值；
- 把$L^2$上的希尔伯特-施密特算子与具有平方可积核的积分算子对应起来；
- 用 Mercer 定理展开 Mercer 核，并计算其算子的迹；
- 用特征函数解积分方程，并证明N4题中Sturm-Liouville问题的展开定理。

## 预备知识

从 A1 和 A2 中，你需要矩阵的谱定理（@thm:spectral-real、@thm:spec-complex）、雷利商（@thm:rayleigh）、平方根（@thm:spec-square-root）以及 Courant-Fischer 定理（@thm:man-courant-fischer）。从 N3 中，你需要紧算子（@def:asc-compact-operator）和迪尼定理（@prop:nsp-dini）；从 N6 中，你需要 Fubini 定理（@thm:fub-fubini）。从前面各章中，你需要完备正交系（@thm:hilb-parseval）、第3章中的算子$V$、$M$和$K$（@sec:bop-examples）、数值域（@thm:sptr-self-adjoint、@prop:sptr-numerical-norm）以及紧算子及其谱（@prop:fred-ideal、@thm:fred-spectrum）。

本章中，$H$是定义在$\mathbb{K} = \mathbb{R}$或$\mathbb{C}$上的希尔伯特空间，定理对两者都成立。内积$\langle x, y \rangle$对$y$线性，对$x$共轭线性。空间$L^2[0, 1]$和$L^2([0, 1]^2)$上取勒贝格测度。字母$V$、$M$和$K$沿用第3章的含义。紧自伴算子的非零特征值为$\mu_1, \mu_2, \ldots$，而$e_1, e_2, \ldots$是对应的正交归一特征向量。
