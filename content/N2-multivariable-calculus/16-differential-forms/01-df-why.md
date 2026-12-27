---
title: 为何使用形式？
---

本卷有四个定理形式相同。它们从一维到三维依次是：
$$ \begin{aligned} \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} &= f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) , \\ \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA &= \oint_{\partial D} P \, dx + Q \, dy , \\ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} &= \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} , \\ \iiint_E \operatorname{div} \mathbf{F} \, dV &= \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} . \end{aligned} $$ {#eq:df-four-theorems}
它们是梯度定理（@thm:gradient-theorem）、格林定理（@thm:green-general）、斯托克斯定理（@thm:stokes-surface）和高斯定理（@thm:gauss-general）。微积分基本定理，$\int_a^b G' = G(b) - G(a)$，是实数轴上的梯度定理。

## 一个模式

每一行的左边，都在 $k$ 维集合 $M$ 上对导数积分：曲线、平面区域、曲面或立体。右边则在边界 $\partial M$（$k - 1$ 维）上对求导前的对象积分。曲线的边界是它的两个端点，对两个点的积分就是两个值之差。终点取符号 $+$，起点取符号 $-$。

| $k$ | 集合 $M$ | 边界 $\partial M$ | 对象 | 其导数 |
| --- | --- | --- | --- | --- |
| 1 | 一条曲线 | 两个点 | 一个函数 $f$ | $\nabla f$ |
| 2 | 一个平面区域 | 闭合曲线 | 一个场 $(P, Q)$ | $Q_x - P_y$ |
| 2 | 空间中的一个曲面 | 闭合曲线 | 一个场 $\mathbf{F}$ | $\operatorname{curl} \mathbf{F}$ |
| 3 | 一个立体 | 闭合曲面 | 一个场 $\mathbf{F}$ | $\operatorname{div} \mathbf{F}$ |

表格隐藏了一个问题。同一个场 $\mathbf{F}$，在第三行的导数是 $\operatorname{curl} \mathbf{F}$，在第四行却是 $\operatorname{div} \mathbf{F}$。差别来自积分：第三行沿曲线积分 $\mathbf{F}$，第四行则在曲面上积分。所以要求导的不是场本身，而是积分号下的表达式：一种情况是 $\mathbf{F} \cdot d\mathbf{r}$，另一种情况是 $\mathbf{F} \cdot d\mathbf{S}$。

这些表达式是本章的微分形式。第12章将线积分写成$\int P \, dx + Q \, dy + R \, dz$，表达式$P \, dx + Q \, dy + R \, dz$是一种1次形式。$\mathbf{F} = (P, Q, R)$的通量将是2次形式的积分，记为$P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy$，三重积分是3次形式的积分，记为$f \, dx \wedge dy \wedge dz$。一个算子$d$——外导数——取代了梯度、旋度和散度。于是四个定理变为一个：
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:df-stokes-general}
本章证明 @eq:df-stokes-general 在 $M$ 是立方体 $[0, 1]^k$ 在光滑映射下的像时成立（@thm:stokes-cube）。

## 符号与维度

微分形式有两个额外的优点。第一是符号。在二重积分中，由富比尼定理，$dx \, dy$ 和 $dy \, dx$ 给出相同的数，而变量代换公式 @eq:cov-formula 带有绝对值 $|\det J_{\boldsymbol{\Phi}}|$。但格林定理中的线积分取决于曲线的方向，通量则取决于曲面的哪一侧。微分形式能记录方向：形式的乘积满足 $dy \wedge dx = -dx \wedge dy$，形式的变量代换公式用的是 $\det J_{\boldsymbol{\Phi}}$，不带绝对值（@sec:df-pullback）。

第二个优势是维度。向量场的旋度仅在$\mathbb{R}^3$中是向量场。在$\mathbb{R}^4$中，旋度的类比有六个分量，对应每一对坐标轴，而六不是四。在$\mathbb{R}^n$上的$k$次形式有$\binom{n}{k}$个分量，且$d$在每一维中都成立。在$\mathbb{R}^3$中，这些数值是1、3、3和1。这就是为什么函数和向量场在上表中各出现两次。

::: check chk:df-why
1. 写出微积分基本定理对 $[a, b]$ 上的 $G$ 的形式 @eq:df-stokes-general。$M$、$\partial M$（连同其符号）、$\omega$ 和 $d\omega$ 分别是什么？
2. $\mathbb{R}^5$ 上的 2 次形式有多少个分量？当 $n$ 取何值时，$\mathbb{R}^n$ 上的 2 次形式的分量个数等于 $n$？
:::
