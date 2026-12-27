---
title: 拉格朗日乘数法
---

在圆$x^2 + y^2 = 2$上，乘积$xy$在哪里最大？所求的点必须在圆上，所以这不是第7章中求临界点的问题：$xy$的梯度只在原点处为零，而原点不在圆上。@fig:lag-tangency说明了实际发生的情形。等值线$xy = c$是双曲线。当$c$较小时，它们与圆相交；当$c$较大时，它们不与圆相交。使圆上$c$的值最大的数为$c = 1$；在取得最大值的点处，双曲线$xy = 1$与圆相切。

::: figure fig:lag-tangency {fig=n2-lagrange-tangency width=0.5}
圆$x^2 + y^2 = 2$与函数$f(x, y) = xy$的等值线。虚线$xy = \pm\tfrac12$与圆相交。曲线$xy = 1$和$xy = -1$在$(\pm 1, \pm 1)$处与圆相切，在该处$f$在圆上取得最大值1和最小值$-1$。
:::

两条曲线相切时，有相同的切线，所以也有相同的法线。由@prop:chain-gradient-level-set可知，等值线的法线沿梯度方向。所以在最优点处，$xy$的梯度和$x^2 + y^2$的梯度在同一直线上：一个是另一个的倍数$\lambda$。约瑟夫-路易·拉格朗日把这个想法变成了一种方法。求$f$在集合$g = c$上的极值，就是解方程$\nabla f = \lambda \nabla g$和$g = c$，求出点的坐标和数$\lambda$，即乘数。这个方法不需要把集合参数化，对任意维数和多个约束都适用。

本章用第8章的隐函数定理证明这个方法，先证一个约束，再证多个约束。本章指出方法在何处失效：在约束的梯度为零的点。然后，用这个方法求椭球中最大的长方体、曲线上最近的点，并证明均值不等式。对称矩阵的特征值表现为二次型在球面上的极值。本章最后讨论不等式约束$g \le c$，以及乘数的符号。

## 目标

学完本章后，你可以：

- 对曲线、曲面或等值集上的函数，求其极值；约束可以有一个或多个，使用拉格朗日乘数法；
- 根据隐函数定理证明拉格朗日定理，并说明对各约束梯度的条件；
- 找出方法失效的点，并处理这些情况。
- 用乘数证明不等式，并求对称矩阵的特征值；
- 求区域$g \le c$上的极值，从内部和边界两方面入手，并考虑乘数的符号。

## 先决条件

从本卷你需要梯度（@def:gradient）、链式法则（@thm:chain-rule-rn）、$C^1$类（@def:class-c1-rn），以及$\mathbb{R}^n$中的临界点和费马法则（@def:critical-point、@thm:fermat-rn）。你还需要二元及一般情形的隐函数定理（@thm:implicit-function-two-variables、@thm:implicit-function），以及紧集上的极值定理（@thm:extreme-value-rn）。从N1需要一元情形的费马法则（@thm:fermat-extremum）。从A1需要行空间与零空间及其正交性（@prop:fundamental-orthogonality、@thm:complement），以及对称矩阵和二次型（@def:symmetric-matrix、@def:quadratic-form、@thm:spectral-real）。
