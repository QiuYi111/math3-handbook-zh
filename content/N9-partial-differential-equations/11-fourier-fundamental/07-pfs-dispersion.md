---
title: 色散
---

## 平面波

将$u(x, t) = e^{i(k \cdot x - \omega t)}$代入常系数方程，其中$k \in \mathbb{R}^n$，$\omega \in \mathbb{C}$。每个$\partial_{x_l}$给出因子$ik_l$，每个$\partial_t$给出因子$-i\omega$。

::: definition def:pfs-dispersion (色散关系)
设$P(\partial_x, \partial_t)$是$\mathbb{R}^n \times \mathbb{R}$上的常系数算子。它的**色散关系**是波矢$k \in \mathbb{R}^n$与频率$\omega$之间的方程$P(ik, -i\omega) = 0$。设$\omega(k)$是该方程的实值可微解。对于$k \ne 0$，*相速度*是$\frac{\omega(k)}{|k|}$，*群速度*是梯度$\nabla\omega(k)$。对于$n = 1$，群速度是$\omega'(k)$。
:::

::: lean def:pfs-dispersion
:::

波峰沿$k$方向以相速度移动。这里在变换的字母中取$k = 2\pi\xi$。@fig:pfs-dispersion给出了直线上的五个方程：

| 方程 | 关系 | 相速度 | 群速度 |
| --- | --- | --- | --- |
| 传输方程，$u_t + cu_x = 0$ | $\omega = ck$ | $c$ | $c$ |
| 波，$u_{tt} = u_{xx}$ | $\omega^2 = k^2$ | $\pm 1$ | $\pm 1$ |
| 克莱因-戈登方程，$u_{tt} = u_{xx} - \mu^2 u$ | $\omega^2 = k^2 + \mu^2$ | $\frac{\omega}{k}$ | $\frac{k}{\omega}$ |
| 薛定谔方程，$iu_t + u_{xx} = 0$ | $\omega = k^2$ | $k$ | $2k$ |
| 线性科特韦格-德弗里斯方程，$u_t + u_x + u_{xxx} = 0$ | $\omega = k - k^3$ | $1 - k^2$ | $1 - 3k^2$ |

表中的相速度是$\frac{\omega}{k}$，带方向的符号。前两行中它们与$k$无关。其余各行中，不同$k$的波会分开，这称为*色散*。对热方程，$\omega = -ik^2$不是实数。波会变小，没有东西传播。

::: figure fig:pfs-dispersion {fig=n9-pfs-dispersion width=0.75}
五种关系取分支$\omega \ge 0$或唯一分支：传输（$c = \frac12$）、波、克莱因-戈登（$\mu = 1$）、薛定谔方程和线性科特韦格-德弗里斯方程。曲线的斜率是群速度，从原点到该点的直线斜率是相速度。最后一条曲线在$k = \frac{1}{\sqrt3} = 0.577$处的斜率为$0$。
:::

## 为什么波包以导数移动

考虑直线上一列波之和，其$k$在固定的$k_0$附近，$u(x, t) = \int_{\mathbb{R}} a(k) \, e^{i(kx - \omega(k)t)} \, dk$，其中$a$和$k^2 a$可积。设$\omega_0 = \omega(k_0)$，$\omega_0' = \omega'(k_0)$，$A(y) = \int a(k_0 + q) e^{iqy} \, dq$。若用$\omega_0 + \omega_0' q$替换$\omega(k_0 + q)$，我们得到
$$ u(x, t) \approx e^{i(k_0 x - \omega_0 t)} \, A(x - \omega_0' t) . $$ {#eq:pfs-packet}
第一个因子中的波峰以相速度$\frac{\omega_0}{k_0}$移动。包络$|A|$以群速度$\omega_0'$移动（@fig:pfs-packet）。这是一个近似，我们可以估计其误差。若$|\omega''| \le M$，由泰勒公式和$|e^{i\alpha} - 1| \le |\alpha|$可知，两边之差至多为$\frac{M|t|}{2} \int |a(k_0 + q)| \, q^2 \, dq$。因此，若$a$集中在$k_0$附近，该公式在很长时间内都很好。之后包络会扩散（@ex:fpde-packet）。

::: figure fig:pfs-packet {fig=n9-pfs-packet width=0.95}
克莱因-戈登方程的一个波包，其中$\mu = 4$，$k_0 = 3$，$\omega_0 = 5$，在$t = 0$时包络为$e^{-x^2/8}$，即$a(k) = \sqrt{2/\pi} \, e^{-2(k-3)^2}$。曲线是$\operatorname{Re} u$，在时刻$0$、$4$和$8$由积分算出。虚线包络是近似@eq:pfs-packet的$|A(x - 0.6t)|$。点标出一个波峰，它以约相速度$\frac53$移动，穿过波包。在$t = 8$处，精确的$|u|$的最大值为$0.984$，而非$1$。
:::

## 克莱因-戈登方程

设$\mu > 0$。**克莱因-戈登方程**是
$$ u_{tt} = \Delta u - \mu^2 u . $$ {#eq:pfs-klein-gordon}
它描述一根由弹簧拉向静止位置的弦；在量子物理中，它描述质量为$\mu$、光速为$1$的自由粒子。我们设$\omega(k) = \sqrt{|k|^2 + \mu^2}$，其中$k \in \mathbb{R}^n$。

::: proposition prop:pfs-klein-gordon (克莱因-戈登方程) {lean="none: this library has only the phase speed and the group velocity, not the solution formula or the energy"}
1. 对$k \ne 0$，相速度$\frac{\omega(k)}{|k|}$大于$1$。群速度$\nabla\omega(k) = \frac{k}{\omega(k)}$的长度小于$1$，两者之积为$1$。
2. 设$g, h \in \mathcal{S}(\mathbb{R}^n)$，记$\omega = \omega(2\pi\xi)$。则
$$ \hat u(\xi, t) = \cos(\omega t) \, \hat g(\xi) + \frac{\sin(\omega t)}{\omega} \, \hat h(\xi) $$ {#eq:pfs-klein-gordon-solution}
是@eq:pfs-klein-gordon的一个光滑解的$x$变换，该解满足$u = g$，且在$t = 0$时$u_t = h$。它是在$\mathbb{R}^n \times \mathbb{R}$上类$C^2$且满足这些数据及以下性质的唯一解：函数$u$、$u_t$、$u_{tt}$以及$u$关于$x$到$2$阶的导数都快速衰减。对每个$T$，在$|t| \le T$时它们的模至多为$C_T(1 + |x|)^{-n-1}$，其中$C_T$为常数。
3. 这个解的能量$\frac12 \int_{\mathbb{R}^n} \big( |u_t|^2 + |\nabla u|^2 + \mu^2|u|^2 \big) \, dx$与$t$无关。
:::

::: proof
第一部分：我们有$\omega > |k|$，$\sqrt{|k|^2 + \mu^2}$的导数是$\frac{k}{\omega}$。

*第一部分。* 函数$\cos(\omega t)$和$\frac{\sin(\omega t)}{\omega}$以及它们关于$\xi$和$t$的所有导数，在$|t| \le T$时至多为$C(1 + |\xi|)^N$，其中$C$和$N$依赖于$T$和该导数。因此$\hat u(\cdot, t)$及其关于$t$的导数是施瓦茨函数，其半范数在$|t| \le T$时有界。逆变换保持这种界（@thm:ftr-schwartz-invariant和@thm:ftr-inversion），所以对$u(\cdot, t)$也成立，且$u$具有命题中的性质。由于$\hat u_{tt} = -\omega^2 \hat u = -(4\pi^2|\xi|^2 + \mu^2)\hat u$，方程成立。

设$u$是任一具有该性质的解。该界在$\mathbb{R}^n$上可积。所以我们可以对方程取变换，并在$t$时在积分号下求两次导数。由@prop:ftr-derivative，对每个$\xi$有$\hat u_{tt} = -\omega^2\hat u$，且在$t = 0$时$\hat u = \hat g$、$\hat u_t = \hat h$。该方程有唯一解@eq:pfs-klein-gordon-solution，而$\hat u$确定$u$。

*第三部分。* 由普朗歇尔定理（@thm:plch-plancherel），能量为$\frac12 \int (|\hat u_t|^2 + \omega^2|\hat u|^2) \, d\xi$。对每个$\xi$，被积函数与$t$无关：由公式，它在每个时刻都是$\omega^2|\hat g|^2 + |\hat h|^2$。
:::

波峰比光速快。信号并非如此。对$n = 1$和$n = 2$，设$v(x, y, t) = u(x, t) \cos \mu y$，其中多一个变量$y$。则$v_{tt} - v_{yy} - \Delta v = (u_{tt} - \Delta u + \mu^2 u) \cos \mu y = 0$。所以$v$是$n + 1$维波动方程的解，且由@prop:pwv-huygens可知，$u(x, t)$只依赖于距$x$不超过$|t|$处的数据。

::: example ex:pfs-group-speed (波峰、波包与能量)
设$n = 1$，$\mu = 4$，$k = 3$。则$\omega = 5$。相速度是$\frac53$，群速度是$\frac35$。在物理中，除一个常数因子外，$\omega$是能量，$k$是动量，而$\frac k\omega$是质量为$\mu$的粒子的速度。
:::

::: check chk:pfs-dispersion
1. 求梁的方程$u_{tt} + u_{xxxx} = 0$的色散关系及其两个速度。
2. 对于哪些$k$，线性科特韦格-德弗里斯方程的波包向左移动？
3. 克莱因-戈登方程的群速度当$k \to 0$时和当$|k| \to \infty$时分别是什么？
:::
