---
title: 链式法则
---

一位徒步者沿着山坡的小路行走。地面的高度是位置的函数$f(x, y)$，而位置是时间的函数$\boldsymbol{\gamma}(t)$。徒步者爬升的速度是多少？在一元情况下，N1的链式法则通过两个导数的乘积来回答这类问题。在多元情况下，导数是线性映射，乘积变为映射的复合。@fig:chain-curve展示了某一条路径的答案：爬升速率是高度的梯度与徒步者的速度的点积。

::: figure fig:chain-curve {fig=n2-chain-curve width=0.95}
沿曲线的函数。（a）等值线$x^2 + 2y^2 = c$（椭圆），单位圆$\boldsymbol{\gamma}(t) = (\cos t, \sin t)$；在$\boldsymbol{\gamma}(\pi/4)$处，有梯度$\nabla f$和速度$\boldsymbol{\gamma}'$。圆在该处向外穿过等值线，因此$f$增大。（b）$\varphi(t) = f(\boldsymbol{\gamma}(t)) = 1 + \sin^2 t$的图像，它在$t = \pi/4$处的切线斜率为$\nabla f \cdot \boldsymbol{\gamma}' = 1$。
:::

本章证明全导数的链式法则，并以三种形式写出：线性映射的复合、雅可比矩阵的乘积，以及中间变量求和的经典形式。用它可计算沿曲线的导数，并证明梯度与等值面垂直。N1的中值定理对实值函数仍成立，但对映射到$\mathbb{R}^m$的情形只剩不等式，后续章节会把该不等式当作工具使用。齐次函数的欧拉恒等式是第一个应用。本章最后介绍极坐标、柱坐标、球坐标及其雅可比矩阵。

## 目标

学完本章后，你可以：

- 计算复合映射的导数，写成线性映射的复合和雅可比矩阵的乘积；
- 使用带有变量树的古典链式法则，沿一条曲线对函数求导；
- 用中值不等式限制映射的变化，并了解该界限在什么情况下失效；
- 用欧拉恒等式检验一个函数的齐次性；
- 在笛卡儿坐标、极坐标、柱坐标和球坐标之间进行变换，并对偏导数进行变换。

## 先决条件

从第4章你需要总导数和雅可比矩阵（@def:total-derivative、@def:jacobian-matrix、@thm:jacobian-represents-derivative）、梯度（@def:gradient），以及连续偏导数推出可微（@thm:c1-implies-differentiable）。从第1章你需要算子范数（@def:operator-norm）及其不等式@eq:rn-operator-inequality；从第2章你需要凸集和路径连通集（@def:path-connected）。从A1你需要矩阵乘积及其与复合的关系（@def:matrix-product、@thm:composition-matrix），以及乘积的行列式（@thm:det-product）。从N1你需要链式法则和中值定理（@thm:chain-rule、@thm:mean-value、@prop:zero-derivative-constant）。
