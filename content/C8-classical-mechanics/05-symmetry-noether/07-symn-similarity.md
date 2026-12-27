---
title: 相似性与维里定理
---

一颗距离太阳四倍远的行星，其公转周期需要八倍的时间。要理解这一点，只需知道当所有长度都乘以一个因子时，势能如何变化@landau1976，§10；@arnold1989，§11。

## 相似运动

在开集 $Q \subseteq (\mathbb{R}^3)^N$ 上，若对一切 $c > 0$ 都有 $cQ = Q$，则满足这一条件的函数 $U$ 称为 $k$ 次齐次函数。
$$ U(c\mathbf{x}) = c^kU(\mathbf{x}) , \qquad c > 0 , \ \mathbf{x} \in Q . $$ {#eq:symn-homogeneous}
重力有$k = -1$，弹簧有$k = 2$，重量$U = mgz$有$k = 1$。

::: proposition prop:symn-similarity (相似运动)
设$U$在$Q$上光滑，且为$k$次齐次函数。设$\mathbf{x}(t)$，$t \in (a, b)$，是$m_i\mathbf{x}_i'' = -\partial U/\partial\mathbf{x}_i$的解。对$c > 0$，令$\lambda = c^{1 - k/2}$。则
$$ \mathbf{y}(t) = c\,\mathbf{x}(t/\lambda) , \qquad t \in (\lambda a, \lambda b) , $$ {#eq:symn-similar}
也是解。它的速度是原来的$c^{k/2}$倍，能量是原来的$c^k$倍，角动量是原来的$c^{1 + k/2}$倍。
:::

::: proof
对@eq:symn-homogeneous在$\mathbf{x}_i$中求导。得到$c\,\partial_iU(c\mathbf{x}) = c^k\,\partial_iU(\mathbf{x})$，因此$\partial_iU(\mathbf{y}(t)) = c^{k-1}\,\partial_iU(\mathbf{x}(t/\lambda))$。另一方面，$\mathbf{y}_i'' = c\lambda^{-2}\mathbf{x}_i''(t/\lambda)$，且$c\lambda^{-2} = c^{k-1}$。所以$m_i\mathbf{y}_i'' = -\partial_iU(\mathbf{y})$。速度含有因子$c/\lambda = c^{k/2}$。其他因子随之得出。
:::

::: lean prop:symn-similarity
:::

这是**机械相似**。如果一个运动具有周期$T$，则其相似的运动具有周期$c^{1 - k/2}T$。

| $k$ | 例题 | 时间因子 $c^{1 - k/2}$ |
| --- | --- | --- |
| $-1$ | 重力 | $c^{3/2}$ |
| $1$ | 自由落体运动 | $c^{1/2}$ |
| $2$ | 弹簧，小振动 | $1$ |

对于$k = -1$这是开普勒第三定律，适用于相似轨道。@prop:nwtn-third-law说明得更全面，因为它还比较了不同形状的椭圆。对于$k = 2$，周期与振幅（@exr:symn-oscillator）无关。

::: example ex:symn-kepler-scaling (两个相似的开普勒轨道)
取轨道@ex:nwtn-running-elements和因子$c = 2.25$。时间因子是$2.25^{3/2} = 3.375$。新轨道从$r = 2.25$出发，速度为$1.2/\sqrt{2.25} = 0.8$。其周期是$3.375 \cdot 14.993321 = 50.60246$，能量是$-0.28/2.25$，角动量是$1.5 \cdot 1.2 = 1.8$。用龙格-库塔法计算两个周期，得到周期比为$3.375$∶$10^{-9}$。@fig:symn-similarity展示了两个轨道。
:::

::: figure fig:symn-similarity {fig=c8-symn-similarity width=0.9}
运行的开普勒轨道与具有$c = 2.25$的相似轨道，太阳位于共同焦点处。圆点把每个周期分成$12$段相等的时间。相位相同的圆点位于从太阳引出的一条射线上。
:::

@prop:symn-similarity的映射将运动映射为运动，但它们不是$L$的对称性。在新的运动中，$L$变为原来的$c^k$倍。作用获得因子$c^{1 + k/2}$。因此，对于$k \ne -2$，诺特定理不适用，我们得到一个缩放规律而没有守恒量。对于$k = -2$，位置和时间的映射保持$\hat{L}$的@eq:symn-extended，且$\sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i' - 2Et$为常数。

## 维里定理

对时间函数 $f$，记其在时间 $\tau$ 内的平均值为 $\langle f\rangle_\tau = \frac1\tau\int_0^\tau f\,dt$；若极限存在，记其在 $\tau \to \infty$ 时的极限为 $\langle f\rangle$。

::: proposition prop:symn-virial (维里定理)
设$U$在$Q$上光滑且关于$k$次齐次。设$\mathbf{x}(t)$为对所有$t \ge 0$都存在的运动，且所有$\lvert\mathbf{x}_i(t)\rvert$与$\lvert\mathbf{x}_i'(t)\rvert$有界。则
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau \to 0 \qquad (\tau \to \infty) , $$ {#eq:symn-virial}
差值最多为 $C/\tau$，其中 $C$ 为常数。若 $k \ne -2$，则两个平均值都有极限，且
$$ 2\langle T\rangle = k\langle U\rangle , \qquad \langle T\rangle = \frac{k}{k + 2}E , \qquad \langle U\rangle = \frac{2}{k + 2}E . $$ {#eq:symn-virial-energy}
:::

::: lean prop:symn-virial
:::

这就是**维里定理**。其证明是@exr:symn-virial。证明考察$G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$，它的导数是$2T - kU$。当函数有界时，导数的平均值很小。

对于$k = 2$，平均动能和平均势能相等。对于重力，$k = -1$，我们得到$2\langle T\rangle = -\langle U\rangle$和$\langle T\rangle = -E$。

::: example ex:symn-virial-orbit (运行轨道上的平均值)
在运行轨道上，$E = -0.28$，所以$\langle 2T\rangle = \langle -U\rangle = 0.56$。在一个完整周期内，两个平均值都精确成立，因为$G$回到原值。在相邻两次回原值之间，两者之差为$\lvert G(\tau) - G(0)\rvert/\tau$。这里，$G = rr'$在开始时为$0$，而由公式$rr' = e\sqrt{a}\sin u$可得$\lvert G\rvert \le e\sqrt{a} = 0.588$，其中$u$是@sec:nwtn-kepler-equation的偏近点角。经过二十个周期后，$\tau > 299.8$，平均值之差小于$0.002$。@fig:symn-virial画出了它们。
:::

::: figure fig:symn-virial {fig=c8-symn-virial width=0.9}
运行时开普勒轨道上$2T$与$-U$的滑动平均值，横轴是周期数。两者都趋于$-2E = 0.56$（虚线），并且每经过一个完整周期，它们都等于该值。
:::

::: pitfall pit:symn-virial-bounded (验证运动有界)
在开普勒场中的双曲线上，$T \to E > 0$，$U \to 0$，所以平均值趋于$E$和$0$，且$2\langle T\rangle = -\langle U\rangle$不成立。仅有位置有界也还不够。向中心坠落时，速度无界，运动在有限时间内结束。
:::

::: check chk:symn-similarity
1. 粒子的势能为$U = \lvert\mathbf{x}\rvert^4$。一个轨道按比例$4$放大为相似轨道。周期如何变化？
2. 对于$U = \lvert\mathbf{x}\rvert^4$，在有界运动中求$\langle T\rangle/E$。
3. 两个相似的开普勒轨道的周期为 $1$ 和 $27$。求两者大小之比和能量之比。
:::
