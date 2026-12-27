---
title: 黎曼曲面与全纯映射
---

函数$\sqrt{z}$在每点 $z \neq 0$ 处有两个值，而 $\log z$ 有无穷多个值。黎曼的做法是把函数铺展在位于平面上方的一个曲面上，每个值对应一个点。在这个曲面上，函数在每点只有一个值。@fig:rsurf-opening展示了$\sqrt{z}$的曲面：两张平面沿正实轴剪开，再交叉黏合。本章把这类曲面作为独立的空间来研究，即黎曼曲面，并研究它们之间的全纯映射。

::: figure fig:rsurf-opening {fig=g6-rsurf-opening width=0.7}
$\sqrt{z}$的表面在圆盘$|z| < 1$上。沿线段$[0, 1)$剪开两张纸片。每张纸片上的上边缘被粘合到另一张纸片的下边缘，因此绕$0$一圈的环路会在两张纸片之间交替移动。点的高度为$\operatorname{Im} \sqrt{z}$，在两张纸片上符号相反。它在剪口处是$0$，空间中的图示必须让两张纸片相交。
:::

第1.1节从N5的解析延拓出发，构造$\sqrt{z}$和$\log z$的曲面。第1.2节用带全纯过渡映射的坐标图定义黎曼面，第1.3节给出第一批例子：$\mathbb{C}$的开集、黎曼球面$\mathbb{P}^1$和环面$\mathbb{C}/\Lambda$。第1.4节和第1.5节把N5中全纯函数和全纯映射的理论推广到黎曼面，从恒等定理讲到局部形式$z \mapsto z^k$。第1.6节和第1.7节从平面曲线（仿射曲线和射影曲线）构造黎曼面。第1.8节定义紧致黎曼面的亏格，第1.9节介绍G3中的曲面。

## 目标

学完本章后，你能够：

- 用复坐标图集构造黎曼面，并验证一个给定空间（附带坐标图）是黎曼面；
- 证明黎曼面是可定向的光滑曲面，且紧致黎曼面上的全纯函数是常数；
- 计算亚纯函数在$\mathbb{P}^1$上各点（包括$\infty$）处的阶，并使用全纯映射的局部形式$z \mapsto z^k$；
- 求$\mathbb{C}$和$\mathbb{P}^1$的自同构；
- 证明平面曲线是光滑的，写出它的坐标图，并用手算和 Go 语言包`continuation`沿$x$平面中的路径追踪$y$的值；
- 利用曲面的分类，求$\mathbb{P}^1$和环面的亏格。

## 预备知识

从N5部分，你需要黎曼球面（@def:hol-riemann-sphere）、恒等定理和最大模原理（@thm:cif-identity，@thm:cif-maximum-modulus）。你需要极点及其阶数，以及无穷远点（@def:laur-order，@def:laur-meromorphic，@def:laur-infinity，@thm:laur-rational）。你还需要全纯函数的局部形式（@thm:argp-local-form，@thm:argp-open-mapping）和莫比乌斯变换（@thm:conf-mobius-group）。最后是解析延拓（@def:gz-function-element，@thm:gz-monodromy）和环面$\mathbb{C}/\Lambda$（@def:ell-torus）。从G4部分，你需要坐标图集和极大坐标图集（@def:smf-atlas，@thm:smf-maximal-atlas）、定向（@def:stk-orientation）以及三角剖分定理（@thm:pou-triangulation）。从G5部分，你需要覆叠映射（@def:covr-covering）、曲面的分类（@thm:cw-classification）以及闭流形的最高维同调（@thm:pdual-top-homology）。从N2部分，你需要隐函数定理（@thm:implicit-function）。
