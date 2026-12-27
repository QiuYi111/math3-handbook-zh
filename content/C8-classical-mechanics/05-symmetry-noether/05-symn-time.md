---
title: 时间与能量
---

第二章证明了当$L$不依赖于$t$时，能量是守恒的。这对应于时间的平移对称性。但这样的平移并不是$Q$的映射。我们将时间加入配置空间[@arnold1989, §20]。

## 时间作为坐标

设$Q$上的拉格朗日量$L$可以依赖于$t$。用不必是时间的参数$\tau$描述$Q$中的一条曲线：$q = q(\tau)$，$t = t(\tau)$，且$dt/d\tau > 0$。这是扩展配置空间$Q \times \mathbb{R}$中的一条曲线。记$(w, u)$为它的速度$(dq/d\tau, dt/d\tau)$。它在$Q$中的速度是$w/u$，且$dt = u\,d\tau$。因此作用量$\int L\,dt$是下面这个量对$\tau$的积分：
$$ \hat{L}(q, t, w, u) = L\Bigl(q, \frac wu, t\Bigr)u , \qquad u > 0 . $$ {#eq:symn-extended}
这是一个定义在切丛的开区域$u > 0$上的拉格朗日量$Q \times \mathbb{R}$。拉格朗日方程以及@thm:symn-noether的证明仅使用拉格朗日量在提升曲线附近的值，因此也适用于$\hat{L}$。

::: proposition prop:symn-energy (能量是时间平移的积分)
1. 坐标$t$的动量是$\partial\hat{L}/\partial u = -E(q, w/u, t)$，能量函数$E$由$L$给出。
2. 曲线$q(t)$是$(Q, L)$的一个运动，当且仅当：对每个满足$dt/d\tau > 0$的参数$\tau$，曲线$(q(\tau), t(\tau))$都满足$\hat{L}$的拉格朗日方程。
3. 如果$L$不依赖于$t$，平移$h_s(q, t) = (q, t + s)$保持$\hat{L}$不变，其诺特积分是$-E$。
:::

::: proof
1. 由链式法则和@def:lagm-energy-function，在$v = w/u$处可得，
$$ \frac{\partial\hat{L}}{\partial u} = L - \sum_i \frac{w^i}{u}\frac{\partial L}{\partial v^i} = L - \sum_i v^i\frac{\partial L}{\partial v^i} = -E , \qquad \frac{\partial\hat{L}}{\partial w^i} = \frac{\partial L}{\partial v^i} . $$ {#eq:symn-extended-momenta}
2. 由于$d/d\tau = u\,d/dt$，$q^i$的$\hat{L}$方程是$u\bigl( \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} \bigr) = 0$，即$L$的拉格朗日方程。$t$的方程是$u\bigl( -\frac{dE}{dt} - \frac{\partial L}{\partial t} \bigr) = 0$。由@thm:lagm-energy，它沿每个运动成立。
3. 如果$L$不依赖于$t$，则$t$不出现在$\hat{L}$中。生成元是$\partial/\partial t$，由@eq:symn-noether-integral和第一部分可得$-E$。
:::

所以能量对应时间，正如动量对应空间，但多一个负号。$t$的方程可由其他$n$个方程推出，因为参数$\tau$可以自由选取。@exr:symn-noether1918对此作了精确说明。

::: example ex:symn-turning-field (一个旋转的场)
设一个场绕$z$轴以角速度$\Omega$旋转，因此$U(\mathbf{x}, t) = U_0(R_{-\Omega t}\mathbf{x})$，其中$R_\alpha$是角度$\alpha$的旋转。一般而言，$E$和$M_z$都不是常数。但这些映射
$$ h_s(\mathbf{x}, t) = (R_{\Omega s}\mathbf{x}, t + s) $$
$\mathbb{R}^3 \times \mathbb{R}$保持$\hat{L}$不变。它们的生成元是$(\Omega\mathbf{e}_3 \times \mathbf{x}, 1)$，因此诺特积分是
$$ I = \Omega M_z - E . $$ {#eq:symn-turning}
在随场转动的参考系中，$\mathbf{x} = R_{\Omega t}\mathbf{y}$，$\mathbf{x}' = R_{\Omega t}(\mathbf{y}' + \Omega\mathbf{e}_3 \times \mathbf{y})$。由此得到
$$ E - \Omega M_z = \tfrac12m\lvert\mathbf{y}'\rvert^2 + U_0(\mathbf{y}) - \tfrac12m\lvert\Omega\mathbf{e}_3 \times \mathbf{y}\rvert^2 . $$
这就是转动参考系的能量函数@eq:lagm-frame-energy。在天文学中它称为雅可比积分@jacobi1836，你在@exr:symn-jacobi中会用到它。
:::

## 改变 L 的时间导数的映射

根据伽利略原理，匀速运动$\mathbf{x} \mapsto \mathbf{x} + \mathbf{u}t$把$N$个点的运动映为运动。但它改变了动能，所以不保持$L$。它使$L$改变一个函数的时间导数，而这样的项不改变方程（@prop:lagm-gauge）。诺特定理对此情形有对应的版本。

::: proposition prop:symn-up-to-derivative (相差一个时间导数的对称性)
设$X(q, t)$是定义在$Q$上的向量场，$f(q, t)$是函数，二者均光滑。假设对于定义在某一坐标系中的每一条光滑曲线$q(t)$，有
$$ \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i(q, t) \Bigr) = \frac{d}{dt}f(q, t) . $$ {#eq:symn-quasi}
则$\sum_i \frac{\partial L}{\partial v^i}X^i - f$在每一条运动过程中保持不变。
:::

@eq:symn-quasi的左边，是曲线沿方向$X$移动时$L$的一阶变化。当$f = 0$，且$X$与$t$无关时，这就是@thm:symn-noether的第一部分。你将在@exr:symn-noether中证明这个命题。

::: proposition prop:symn-boost (提升给出质心的运动)
设 $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$，其中 $U$在所有点同时平移同一个向量时保持不变。设 $m = \sum_i m_i$。对于 $\mathbf{u} \in \mathbb{R}^3$，设 $h_s(\mathbf{x}_i) = \mathbf{x}_i + st\mathbf{u}$。沿每条曲线 $h_s$变化 $L$。
$$ \frac{d}{dt}\Bigl( s\,m\mathbf{X} \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2t \Bigr) , $$ {#eq:symn-boost}
并且在每个运动中，$\mathbf{K} \cdot \mathbf{u}$是常数，其中$\mathbf{K} = m\mathbf{X} - t\mathbf{P}$。
:::

::: lean prop:symn-boost
:::

证明见@exr:symn-boost。$\mathbf{K}$的公式中含有$t$。所以$\mathbf{K}$是$TQ \times \mathbb{R}$上的函数，而不是$TQ$上向量场$Z$的第一积分。

| 对称性 | 积分 | 需要 |
| --- | --- | --- |
| 空间平移 | $\mathbf{P}$ | $U$在空间平移下不变 |
| 旋转 | $\mathbf{M}$ | $U$ 在关于原点的旋转下不变 |
| 时间平移 | $E$ | $L$与$t$无关 |
| 提升，至多相差$df/dt$ | $m\mathbf{X} - t\mathbf{P}$ | $U$ 在平移下不变 |

::: check chk:symn-time
1. 对$L = \frac12mv^2 - U(q)$计算$\hat{L}$，并验证$\partial\hat{L}/\partial u = -E$。
2. 一颗珠子在环上运动，电机使环以恒定速率绕其竖直直径转动。能量函数是常数吗？它是$T + U$吗？
3. 对于直线上自由运动的一个点，沿$x = x_0 + v_0t$写出$K = mx - tp$。它的值是多少？
:::
