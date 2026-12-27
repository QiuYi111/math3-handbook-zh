---
title: 第9章 哈密顿-雅可比理论
---

对于振子，第8章找到了正则坐标$(\varphi, I)$，使得$H = I$（@ex:cano-polar）。于是$I$是常数，$\varphi$以恒定速率增长，无需再求解。怎样找到正则坐标，使$H$只依赖于新的动量？

@fig:hjac-opening展示了均匀场中一个质点的思路。具有同一能量和同一水平动量的上升运动，是同一个函数$S$的射线。它们与$S$的等值线垂直相交，就像光线穿过波前。

::: figure fig:hjac-opening {fig=c8-hjac-opening width=0.8}
势能为$U = y$的单位质量，$E = 1$，水平动量为$0.8$。上升运动（加粗）是$S = 0.8x - \frac13(1.36 - 2y)^{3/2}$的射线。黑曲线是等值线$S = -1.2, -0.8, \dots, 2.4$。运动在虚线$y = 0.68$处折返，这里就是此函数$S$的终点。
:::

一个含$n$个变量和$n$个常数的函数，包含了某点附近的所有运动。它满足一个一阶偏微分方程，即哈密顿-雅可比方程。对若干著名问题，该方程可以分离成每个变量各占一个的方程，再用积分求解。这样，我们第二次求解开普勒问题，然后求解质点受两个固定中心吸引的问题。

## 目标

学完本章后，你可以：

- 由一个函数构造典范映射；
- 写出系统的哈密顿-雅可比方程，并检验一个解是否为完全积分；
- 用雅可比定理从完全积分中求出运动；
- 计算作用量作为终点的函数；
- 对中心力场和两个固定中心的问题分离变量；
- 计算轨道的德劳内变量；
- 解释波前和射线。

## 预备知识

从第8章你需要典范映射（@def:cano-canonical-transformation，@prop:cano-fields），从第7章需要哈密顿函数和哈密顿方程（@def:hmec-hamiltonian-function，@thm:hmec-hamilton-equations）。从第1章需要开普勒问题（@thm:nwtn-kepler-orbit，@prop:nwtn-kepler-equation）。第9.3节使用作用量的第一变分（@thm:varp-first-variation），第9.7节使用雅可比度量（@def:varp-jacobi-metric）。从G4中我们使用典范形式$\omega$（@thm:dfm-symplectic-canonical）和庞加莱引理（@thm:drc-poincare-lemma）。从N2中我们使用反函数定理（@thm:inverse-function）和隐函数定理（@thm:implicit-function）。
