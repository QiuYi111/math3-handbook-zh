---
title: 能量
---

第一章证明了当力有势能时，$T + U$是常数。拉格朗日系统只有一个函数$L$。本节在$L$中揭示能量。

## 能量函数

::: definition def:lagm-energy-function (能量函数)
拉格朗日量$L$的能量函数是$TQ$（或$TQ \times J$）上的函数$E$，满足
$$ E(q, v, t) = \sum_{i=1}^n v^i\frac{\partial L}{\partial v^i}(q, v, t) - L(q, v, t) $$ {#eq:lagm-energy}
在每个自然坐标图中，
:::

这个和是$s \mapsto L(p, sv, t)$在$s = 1$处的导数。它不含坐标，所以$E$在每个坐标图中都是同一个函数。

::: theorem thm:lagm-energy (能量守恒)
沿$(Q, L)$的每一条运动，
$$ \frac{d}{dt}E(q, q', t) = -\frac{\partial L}{\partial t}(q, q', t) . $$ {#eq:lagm-energy-rate}
所以如果$L$不依赖$t$，则$E$沿每条运动都是常数。如果矩阵$W$还在$TQ$上可逆，那么$E$是@prop:lagm-second-order-field中向量场$Z$的第一积分。
:::

::: proof
沿运动，乘积法则和链式法则给出
$$ \frac{dE}{dt} = \sum_i (q^i)''\frac{\partial L}{\partial v^i} + \sum_i (q^i)'\frac{d}{dt}\frac{\partial L}{\partial v^i} - \sum_i\frac{\partial L}{\partial q^i}(q^i)' - \sum_i\frac{\partial L}{\partial v^i}(q^i)'' - \frac{\partial L}{\partial t} . $$
第一项与第四项相消。第二项与第三项由拉格朗日方程相消。每个$Z$的积分曲线都是某个运动的提升，所以$E$沿其不变。
:::

::: example ex:lagm-natural-energy (自然系统)
设$L = T - U$，其中$T = \frac12\sum g_{ij}(q)v^i v^j$。则$\sum_i v^i\,\partial T/\partial v^i = 2T$，因为$T(q, sv) = s^2T(q, v)$。所以$E = 2T - (T - U) = T + U$，即第一章的总能量。由于$T \ge 0$，能量为$E$的运动始终位于$U \le E$。质量为@fig:lagm-opening的双摆从静止开始，所以其能量为$E = -2\cos 2.5 - \cos 2 = 2.018434$。势能在两杆都竖直向上处取最大值$3$。因此运动永远不会接近该位置。
:::

::: example ex:lagm-one-degree (一个自由度)
设$n = 1$，$L = \frac12 a(q)v^2 - U(q)$，其中$a > 0$。能量决定了整个运动：$\frac12 a(q)q'^2 = E - U(q)$。在$q' > 0$处，从$q_1$到$q_2$的时间为
$$ t_2 - t_1 = \int_{q_1}^{q_2}\sqrt{\frac{a(q)}{2(E - U(q))}} \, dq . $$ {#eq:lagm-quadrature}
对于$a = m$这是第一章的积分。
:::

::: pitfall pit:lagm-energy-not-t-plus-u (能量函数未必是$T + U$)
对于绕转动圆环滑动的珠子，@eq:lagm-hoop给出
$$ E = \tfrac12 mR^2\bigl( q'^2 - \Omega^2\sin^2 q \bigr) - mgR\cos q = (T + U) - mR^2\Omega^2\sin^2 q . $$ {#eq:lagm-hoop-energy}
函数$L$不依赖$t$，所以$E$为常数。但$T + U = E + mR^2\Omega^2\sin^2 q$随$q$变化。电动机对珠子做功，正如@pit:lagm-moving-constraint所说。公式$E = T + U$要求动能关于$v$是二次的。
:::

::: check chk:lagm-energy
1. 求$L = \frac12 v^2 + a(q)v - U(q)$在$\mathbb{R}$上的能量函数。
2. 单摆的摆长$\ell(t)$被一只手改变。在$\ell'' = 0$的时刻，计算$\partial L/\partial t$对$L = \frac12 m(\ell^2v^2 + \ell'^2) + mg\ell\cos q$的值。$E$何时增大？
3. 在 $\mathbb{R}$ 上的拉格朗日量 $L = \sqrt{1 + v^2}$ 不具有形式 $T - U$。计算 $E$，并得出 $q'$ 为常数。
:::
