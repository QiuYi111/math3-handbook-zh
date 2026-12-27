---
title: 类型为 (1, 0) 和 (0, 1) 的形式
---

黎曼面是一个光滑表面，因此具有G4的微分形式。复结构将每一个复$1$形式分解为两部分，一部分表现为$dz$，另一部分表现为$d\bar{z}$。外导数也以相同方式分解。

## 复形式

设$X$是一个黎曼面。由@prop:rsurf-orientable，它是一个定向光滑曲面，其上每个复坐标图$z = x + i y$都是正向的。$X$上的复$k$形式是$\omega = \alpha + i \beta$的形式，其中$\alpha$和$\beta$是@def:dfm-k-form意义下的两个$k$形式。当$k = 1$时，它在一点处的值$\omega_p$是一个$\mathbb{R}$线性映射$T_p X \to \mathbb{C}$，即带复系数的余切向量组合（@def:tgt-cotangent-space）。楔积、外微分（@def:dfm-exterior-derivative）、拉回和积分都按$\mathbb{C}$线性延拓，并且$\bar{\omega} = \alpha - i \beta$。本章中，除另有说明外，形式都是光滑且复值的。

在图表$z = x + i y$中放入$dz = dx + i \, dy$和$d\bar{z} = dx - i \, dy$。然后放入$dx = \frac{1}{2} (dz + d\bar{z})$和$dy = \frac{1}{2i} (dz - d\bar{z})$。因此，每个$1$-形式在其图表定义域上是，
$$ P \, dx + Q \, dy = \tfrac{1}{2} (P - i Q) \, dz + \tfrac{1}{2} (P + i Q) \, d\bar{z} . $$ {#eq:sdf-type-split}
对于$2$型微分形式，$dx \wedge dx = 0 = dy \wedge dy$给出
$$ dz \wedge d\bar{z} = -2 i \, dx \wedge dy , \qquad dx \wedge dy = \tfrac{i}{2} \, dz \wedge d\bar{z} . $$ {#eq:sdf-area}

设$w$为另一张坐标图。在重叠区域$w$中，$z$是全纯函数，其导数为$w' = dw/dz$，而柯西-黎曼方程给出
$$ dw = w' \, dz , \qquad d\bar{w} = \overline{w'} \, d\bar{z} , \qquad dw \wedge d\bar{w} = |w'|^2 \, dz \wedge d\bar{z} . $$ {#eq:sdf-chart-change}
所以$dz$的倍数是$dw$的倍数，而$d\bar{z}$的倍数是$d\bar{w}$的倍数。

::: definition def:sdf-type ((1形式的类型）Mathlib中没有定义流形上的微分形式，因此没有(1, 0)型和(0, 1)型形式。)"}
$X$上的$1$-形式$\omega$称为**（1, 0）型形式**，如果它在每个坐标卡中都是$f \, dz$，其中$f$是光滑函数。如果它在每个坐标卡中都是$f \, d\bar{z}$，则称它为**（0, 1）型形式**。我们也说$\omega$具有类型$(1, 0)$或$(0, 1)$。由@eq:sdf-chart-change，只需检查一个图册的坐标卡即可。
:::

由@eq:sdf-type-split，每个$1$-形式都可以写成$\omega = \omega^{1,0} + \omega^{0,1}$，分为两种类型。这些部分是唯一的，因为$dz$和$d\bar{z}$在每一点上在$\mathbb{C}$上都线性无关。因此它们不依赖于坐标卡。如果$\omega$具有类型$(1, 0)$，那么$\bar{\omega}$具有类型$(0, 1)$。如果$\omega$和$\eta$类型相同，那么$\omega \wedge \eta = 0$，因为$dz \wedge dz = 0$。

类型无需图表即可读出。在图表中，切向量$a \, \partial_x + b \, \partial_y$对应复数$a + i b$，而由@eq:sdf-chart-change可知，乘以$i$与图表无关。记为$J \colon T_p X \to T_p X$，于是有$J \partial_x = \partial_y$和$J \partial_y = -\partial_x$。则有$dz(J v) = i \, dz(v)$和$d\bar{z}(J v) = - i \, d\bar{z}(v)$。因此，当每个$\omega_p$是$\mathbb{C}$-线性时，$\omega$的类型为$(1, 0)$；当每个$\omega_p$是反线性（@fig:sdf-type）时，类型为$(0, 1)$。

::: figure fig:sdf-type {fig=g6-sdf-type width=0.95}
实共轭$\alpha = 1.2 \, dx + 0.8 \, dy$及其两个部分，作为从切向量单位圆$v = e^{it}$到$\mathbb{C}$的映射。（a）$\alpha^{1,0}(v) = a e^{it}$以$a = 0.6 - 0.4 i$圈绕$v$。（b）$\alpha^{0,1}(v) = \bar{a} e^{-it}$逆时针绕$v$。（c）它们的和$\alpha(v) = 2 \operatorname{Re}(a e^{it})$保持在实轴上，介于$-2|a|$与$2|a|$之间。点表示在$t = 0$、$\pi/4$和$\pi/2$处的值。
:::

## 算子 ∂ 和 ∂̄

设$f$是定义在$X$上的光滑函数。$df$的两部分在局部坐标下由维特里希导数（@def:hol-wirtinger）给出：以$P = f_x$和$Q = f_y$表示，@eq:sdf-type-split可写为
$$ df = \frac{\partial f}{\partial z} \, dz + \frac{\partial f}{\partial \bar{z}} \, d\bar{z} . $$ {#eq:sdf-df-split}

::: definition def:sdf-dolbeault (运算符 $\partial$ 和 $\bar{\partial}$) {lean="none: Mathlib has no differential forms on a manifold and no exterior derivative of such forms"}
对于定义在$f$上的函数$X$，$\partial f$是类型为$(1, 0)$的$df$的部分，而$\bar{\partial} f$是类型为$(0, 1)$的部分。对于一个$1$形式$\omega$，规定
$$ \partial \omega = d(\omega^{0,1}) , \qquad \bar{\partial} \omega = d(\omega^{1,0}) . $$ {#eq:sdf-dolbeault}
运算符$\bar{\partial}$是$X$的**Dolbeault算子**。
:::

所以$d = \partial + \bar{\partial}$对函数和$1$-形式都成立。在坐标卡中，令$\omega = f \, dz + g \, d\bar{z}$，并记$f_{\bar{z}} = \partial f/\partial \bar{z}$、$g_z = \partial g/\partial z$。那么$\bar{\partial} \omega = df \wedge dz = f_{\bar{z}} \, d\bar{z} \wedge dz$和$\partial \omega = dg \wedge d\bar{z} = g_z \, dz \wedge d\bar{z}$。按定义$\partial \partial f = d((\partial f)^{0,1}) = 0$，同样有$\bar{\partial} \bar{\partial} f = 0$。由于$d(df) = 0$（@thm:dfm-dd-zero），由此可得$\partial \bar{\partial} f = - \bar{\partial} \partial f$。在坐标卡中
$$ \partial \bar{\partial} f = \frac{\partial^2 f}{\partial z \, \partial \bar{z}} \, dz \wedge d\bar{z} = - \frac{i}{2} \Big( \frac{\partial^2 f}{\partial x^2} + \frac{\partial^2 f}{\partial y^2} \Big) \, dx \wedge dy , $$ {#eq:sdf-laplace}
因为 $4 \, \partial^2 f/\partial z \, \partial \bar{z}$ 是拉普拉斯算子 $\Delta f = f_{xx} + f_{yy}$。函数 $\Delta f$ 依赖于坐标图，但形式 $\partial \bar{\partial} f$ 不依赖。因此可以谈论黎曼面上的调和函数。

::: proposition prop:sdf-holomorphic-dbar (解析函数) {lean="none: the statement uses the Dolbeault operators on forms on a surface, which Mathlib does not have"}
设$f$是黎曼曲面$X$上的光滑函数。则$f$是全纯的，当且仅当$\bar{\partial} f = 0$，且在此情况下$df = \partial f$。
:::

::: proof
由@eq:sdf-df-split可知，在每张坐标图中，$\bar{\partial} f = 0$当且仅当$\partial f/\partial \bar{z} = 0$。对于一个光滑的$f$，这即是柯西-黎曼方程组，因此它说明$f$在每张坐标图中是全纯的（@thm:hol-cauchy-riemann）。则$df = \partial f + \bar{\partial} f = \partial f$。
:::

解析映射$F \colon X \to Y$保持所有这些性质。在坐标图$w = F(z)$中，所以$F^* dw = F'(z) \, dz$和$F^* d\bar{w} = \overline{F'(z)} \, d\bar{z}$。因此$F^*$保持类型，且由于$F^* d = d F^*$（@thm:dfm-pullback-d），也得到$F^* \partial = \partial F^*$和$F^* \bar{\partial} = \bar{\partial} F^*$。

::: check chk:sdf-forms
1. 将$dx$和$x \, dx + y \, dy$分解为类型$(1, 0)$和$(0, 1)$的部分，在$\mathbb{C}$上进行。
2. 计算 $\bar{\partial} f$ 和 $\partial \bar{\partial} f$ 对于 $f = |z|^2$。
3. 设$f$光滑且满足$\partial f = 0$。证明$\bar{f}$是全纯的。
:::
