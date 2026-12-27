---
title: 一次形式
---

在本章中，$U$是$\mathbb{R}^n$中的一个开集，其坐标为$x_1, \dots, x_n$。在平面和空间中，我们也写作$x, y, z$。定义在$U$上的向量场，会在每个点上给出一个向量。一个1次形式在每个点上给出一个线性函数，它把一个向量变成一个数。

## 定义

::: definition def:differential-1-form (一阶微分形式)
在$U$上的**1次形式**是一个表达式
$$ \omega = a_1 \, dx_1 + a_2 \, dx_2 + \dots + a_n \, dx_n , $$
其中系数 $a_1, \dots, a_n$ 是定义在 $U$ 上的函数。如果其系数属于某类，则该形式为 $C^k$ 类。在点 $\mathbf{x} \in U$ 处，该形式将向量 $\mathbf{v} \in \mathbb{R}^n$ 映射为一个数。
$$ \omega(\mathbf{x})(\mathbf{v}) = a_1(\mathbf{x}) \, v_1 + a_2(\mathbf{x}) \, v_2 + \dots + a_n(\mathbf{x}) \, v_n . $$ {#eq:df-one-form-value}
:::

::: lean def:differential-1-form
:::

特别地，$dx_i(\mathbf{v}) = v_i$：形式$dx_i$把向量映到它的第$i$个坐标。在每一点处，$\omega(\mathbf{x})$是$\mathbb{R}^n$上的线性函数，是一个行向量，而向量场给出的是一个列向量。

第一个例子是函数的微分。设$f$在$U$上属于$C^1$类。它的微分是1次形式
$$ df = \frac{\partial f}{\partial x_1} \, dx_1 + \dots + \frac{\partial f}{\partial x_n} \, dx_n . $$ {#eq:df-differential}
由@def:total-derivative，$df(\mathbf{x})(\mathbf{v}) = Df(\mathbf{x}) \, \mathbf{v}$，这是$f$在$\mathbf{x}$处沿方向$\mathbf{v}$的变化率。对于坐标函数$f(\mathbf{x}) = x_i$，该公式给出$d(x_i) = dx_i$。因此，符号$dx_i$是第$i$个坐标的微分，记号是一致的。

## 一幅图片

平面上的一个线性函数 $\mathbf{v} \mapsto \omega(\mathbf{x})(\mathbf{v})$ 的等值线是平行的。在点 $\mathbf{x}$ 处画出函数取值为 $0, \pm 1, \pm 2, \dots$ 的那些直线。那么，向量 $\mathbf{v}$ 上的值大约等于 $\mathbf{v}$ 穿过的直线条数，并计入符号。@fig:df-one-form-levels 用形式 $2 \, dx + dy$ 以及函数 $f(x, y) = x^2 + y^2$ 的微分说明了这一点。对于 $df$，各点处的短栈拼在一起，形成函数 $f$ 的等值线，而 $df$ 沿曲线的积分计算曲线穿过的等值线条数。

::: figure fig:df-one-form-levels {fig=n2-one-form-levels width=0.95}
(a) 某一点处的1次形式 $2 \, dx + dy$，画作 $\mathbf{v} \mapsto 2 v_1 + v_2$ 取值为 $-2, \dots, 3$ 的等值线。向量 $\mathbf{v} = (1, 1)$ 穿过三条线，$(2 \, dx + dy)(\mathbf{v}) = 3$。(b) 函数 $f(x, y) = x^2 + y^2$ 的微分，画作等值圆 $f = 1, 2, \dots, 8$。从 $f = 1$ 到 $f = 8$ 的曲线穿过七个圆，$df$ 沿该曲线的积分是 $8 - 1 = 7$。
:::

## 1次形式的线积分

1-形式是我们在曲线上积分的对象。

::: definition def:df-line-integral-form (沿曲线对1-形式求积分)
设$\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$是定义在$U$上的连续1次形式，设$\boldsymbol{\gamma} \colon [a, b] \to U$是一条分段光滑曲线。$\omega$沿$\boldsymbol{\gamma}$的积分是
$$ \int_{\boldsymbol{\gamma}} \omega = \int_a^b \omega(\boldsymbol{\gamma}(t))\big( \boldsymbol{\gamma}'(t) \big) \, dt = \int_a^b \sum_{i=1}^{n} a_i(\boldsymbol{\gamma}(t)) \, \gamma_i'(t) \, dt , $$ {#eq:df-line-integral}
光滑部分的求和如@def:line-integral-vector所示。
:::

::: lean def:df-line-integral-form
:::

比较 @eq:df-line-integral 与 @eq:li-vector。若 $\mathbf{F} = (a_1, \dots, a_n)$，则 $\int_{\boldsymbol{\gamma}} \omega = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$。因此，第12章中的记号 $\int P \, dx + Q \, dy$ 是一个1次形式的积分，每个向量场 $\mathbf{F}$ 都对应一个1次形式 $F_1 \, dx_1 + \dots + F_n \, dx_n$，即 $\mathbf{F}$ 的功形式。梯度定理现在表述为
$$ \int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:df-gradient-theorem}
如果向量场和1次形式给出同样的数，为什么两者都要有？向量场是我们画成箭头的东西，形式是我们用来积分的东西。当坐标改变时，两者的变化方式不同：形式的系数会随雅可比矩阵的行而变化，正如 $dx_i$ 在 @sec:df-pullback 中那样。$\mathbb{R}^n$ 的点积把一个变成另一个，而形式本身不需要点积。

::: example ex:df-one-form (一个1-形式及其积分)
设$\omega = y \, dx + x \, dy$是定义在$\mathbb{R}^2$上的形式。在点$(1, 2)$处，它作用于向量$\mathbf{v} = (3, -1)$，给出$2 \cdot 3 + 1 \cdot (-1) = 5$。沿$\boldsymbol{\gamma}(t) = (t, t^2)$（其中$0 \le t \le 1$），有$\boldsymbol{\gamma}'(t) = (1, 2t)$，并且
$$ \int_{\boldsymbol{\gamma}} \omega = \int_0^1 \big( t^2 \cdot 1 + t \cdot 2t \big) \, dt = 1 . $$
这里 $\omega = d(xy)$，梯度定理给出相同的数值：$xy$ 在 $(1, 1)$ 处为 1，在 $(0, 0)$ 处为 0。形式 $\eta = -y \, dx + x \, dy$ 不是某个函数的微分：它沿单位圆 $(\cos t, \sin t)$（$0 \le t \le 2\pi$）的积分是 $\int_0^{2\pi} (\sin^2 t + \cos^2 t) \, dt = 2\pi$，而不是 0。
:::

::: check chk:df-one-forms
1. 计算$\omega = x \, dy - y \, dx$在点$(1, 1)$处作用于向量$(2, 3)$所得的值。
2. 计算 $df$ 对于 $f(x, y, z) = x e^{yz}$。
3. 计算 $\int_{\boldsymbol{\gamma}} z \, dx + x \, dy + y \, dz$ 沿螺旋线 $\boldsymbol{\gamma}(t) = (\cos t, \sin t, t)$、$0 \le t \le 2\pi$。
:::
