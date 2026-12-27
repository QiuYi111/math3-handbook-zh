---
title: 一般算子的最大值原理
---

在没有加热器的房间里，最暖和的地方是墙边。这就是$-\Delta u = 0$的最大值原理。现在让房间里的材料产热，而且越暖的地方产热越多：$-u'' = \mu u + 1$在杆$(0, 1)$上，两端是冷的。当$\mu$较小时，内部温度为正值。当$\mu = 12$时，方程仍有解，但解处处为负，尽管每个点都在产热。在$\mu = 8$和$\mu = 12$之间丢失了什么？

::: figure fig:emx-opening {fig=n11-emx-opening width=0.95}
$-u'' - \mu u = 1$在$(0, 1)$上的解为$u(0) = u(1) = 0$。它对$\mu > 0$而言是$u = \frac1\mu \big( \cos(\sqrt\mu \, (x - \frac12)) / \cos \frac{\sqrt\mu}2 - 1 \big)$。 (a) $\mu = 0$和$\mu = 8$：正值，中间值分别为$0.125$和$0.677$。 (b) $\mu = 12$：负值，中间值为$-0.602$。 在$\mu = \pi^2$之间，无解。
:::

最大值原理仅用边界值来约束解，不需要解的公式。我们对带变系数、漂移项以及$cu$项的算子证明该原理。决定它的是$c$的符号。然后我们用它来证明唯一性，估计$u$和$\nabla u$的界，证明对称性，以及证明非线性方程解的存在性。

## 目标

学完本章后，你可以：

- 证明弱最大值原理和强最大值原理，并说明每一步中$c$的符号起什么作用；
- 用你构造的比较函数来约束解，并用伯恩斯坦方法约束其梯度；
- 在薄域、小域以及存在正超解的地方，对$c < 0$情形保留该原理；
- 证明漂移项有界时弱解的唯一性；
- 用移动平面证明球中的正解是径向的；
- 在纸上和在网格上求解一个介于下解与上解之间的非线性方程。

## 先决条件

来自 N9：拉普拉斯算子的最大值原理与霍普夫引理（@thm:plp-strong-maximum、@thm:plp-hopf）、牛顿势（@thm:pgn-newtonian）以及第一特征函数（@prop:psv-first）。来自第1至3章：截断（@lem:esb-truncation、@prop:esb-zero-rules）、不等式@thm:esm-sobolev、弱解（@def:ewk-weak-solution）和弗雷德霍姆二择一（@thm:ewk-fredholm）。跳过@sec:emx-strong和@sec:emx-negative的读者从中只需@cor:emx-positive、@lem:emx-volume及其证明，以及@prop:emx-small-volume及其后的注记。最后两项只用到第1至3章。

$U$是$\mathbb{R}^n$的非空开子集，$V \Subset U$表示$\bar V$是$U$的紧子集。$L^2(U)$的范数为$\lVert \cdot \rVert$，$|E|$是集合$E$的测度。我们记$u_+ = \max(u, 0)$和$u_- = \max(-u, 0)$，因此$u = u_+ - u_-$。对于有界漂移$b$，记$\lVert b \rVert_\infty$为$|b|$在$U$上的上确界。$a_0$和$a_1$是@eq:ewk-elliptic中的椭圆性界，$\lambda_1$是$-\Delta$在$U$中的第一狄利克雷特征值。
