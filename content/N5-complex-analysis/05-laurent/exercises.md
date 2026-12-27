---
title: 练习
---

::: exercise exr:laur-annuli {level=1}
1. 求$\frac{1}{(z - 1)(z - 2)}$在$|z| < 1$上、在$1 < |z| < 2$上和在$|z| > 2$上的洛朗级数。
2. 求$\frac{1}{z^2 (1 - z)}$在$0 < |z| < 1$上的洛朗级数。
:::

::: exercise exr:laur-types {level=1}
判断奇点的类型；若奇点是可去的，给出延拓后的值。

1. $\frac{z^2 - 1}{z - 1}$在$1$，且$\frac{\sin z}{z^2}$在$0$。
2. 求$z^2 \sin \frac1z$和$\cos \frac1z$在$0$处的奇点。
3. 判断$\frac{1}{e^z - 1} - \frac{1}{z}$在$0$处奇点的类型。
:::

::: exercise exr:laur-pole-orders {level=1}
求每个极点的阶数。

1. 求$\frac{1}{(z^2 + 1)^2}$在$i$处和$\frac{z}{\sin^2 z}$在$0$处奇点的类型，并求其极点的阶数。
2. 求$\frac{1}{z (e^z - 1)}$在$0$处和$\frac{z - \pi}{\sin^2 z}$在$\pi$处奇点的类型，并求其极点的阶数。
:::

::: exercise exr:laur-principal-parts {level=1}
求$\frac{e^z}{(z - 1)^2}$在$1$处的主部，求$\frac{1}{z \sin z}$在$0$处的主部，求$\cot z$在$k\pi$处的主部，其中$k$为整数。
:::

::: exercise exr:laur-integrals {level=1}
利用洛朗级数和@eq:laur-coefficients（取$n = -1$）计算积分。

1. 对每个整数 $k$，$\oint_{C(0, 1)} z^k e^{1/z} \, dz$。
2. $\oint_{C(0, 2)} \frac{dz}{z (z - 1)}$ 和 $\oint_{C(0, 1)} \cot z \, dz$。
:::

::: exercise exr:laur-bessel {level=2}
1. 证明$e^{z + 1/z} = \sum_{n \in \mathbb{Z}} c_n z^n$在$z \ne 0$上成立，其中$c_{-n} = c_n = \sum_{k \ge 0} \frac{1}{k! \, (n + k)!}$对$n \ge 0$成立。
2. 证明 $c_n = \frac{1}{\pi} \int_0^{\pi} e^{2 \cos t} \cos nt \, dt$。
3. 计算 $c_0$ 和 $c_1$，精确到小数点后六位。
:::

::: exercise exr:laur-bernoulli-numbers {level=2}
1. 计算$B_6$和$B_8$（来自@prop:laur-bernoulli的第2部分）。
2. 证明$\tan z = \cot z - 2 \cot 2z$，并由此推出，当$|z| < \pi/2$时$\tan z = z + \frac{z^3}{3} + \frac{2 z^5}{15} + \cdots$。
3. $\tan z$关于$0$的级数的收敛半径是多少？
:::

::: exercise exr:laur-tan-cot {level=2}
1. 证明$\cot z$的奇点是位于点$k\pi$处的简单极点，且$c_{-1} = 1$。
2. 证明$\tan z$的奇点是位于点$\frac{\pi}{2} + k\pi$处的简单极点，且$c_{-1} = -1$。
3. 证明$\pi \cot \pi z$在每个整数处有一个单极点，其留数为$c_{-1} = 1$，且$\pi/\sin \pi z$在$n$处有$c_{-1} = (-1)^n$。
:::

::: exercise exr:laur-infinity-types {level=2}
1. 对多项式$P$，判断$\sin z$、$\frac{z}{z^2 + 1}$和$P(1/z)$在$\infty$处奇点的类型。
2. 设$f$在$\mathbb{C} \setminus \{0\}$上全纯，且在$0$和$\infty$处有可去奇点。证明$f$为常数。
3. 设$f$在$\mathbb{C} \setminus \{0\}$上全纯，具有位于$0$和$\infty$的极点。证明$f(z) = \sum_{n = -m}^{M} c_n z^n$对某些$m$和$M$成立。
:::

::: exercise exr:laur-laurent-proof {level=3}
本题通过将$f$分成两部分来证明@thm:laur-laurent。设$f$在$A(a; r, R)$上全纯。

1. 当$|z - a| < \rho < R$时，令$f_1(z) = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$。证明这个值与$\rho$无关，并且$f_1$在$D(a, R)$上是全纯的。
2. 当$r < \rho < |z - a|$时，令$f_2(z) = -\frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$。证明$f_2$在$|z - a| > r$上是全纯的，并且当$z \to \infty$时它趋近于$0$。
3. 证明在环域上$f = f_1 + f_2$，并且这样的函数对只有一对。
4. 将$f_1$按$z - a$的幂级数展开，将$f_2$按$1/(z - a)$的幂级数展开。
:::

::: exercise exr:laur-riemann-proof {level=3}
设$a$是$f$的一个孤立奇点，以$(z - a) f(z) \to 0$为$z \to a$。

1. 将$h(z) = (z - a)^2 f(z)$代入$z \ne a$和$h(a) = 0$。证明$h$在$a$处复可微，其导数为$h'(a) = 0$。
2. 由$h$的泰勒级数推导出@thm:laur-riemann-removable，不使用洛朗级数。
3. 以例说明，假设无法弱化为“$(z - a) f(z)$在$a$附近有界”。
:::

::: exercise exr:laur-cw-proof {level=3}
设 $f$ 在 $a$ 处有本性奇点。

1. 证明对每一个$w \in \mathbb{C}$，都存在点$z_n \to a$满足$f(z_n) \to w$。
2. 设$f$为整函数且不是多项式。对每个$w \in \mathbb{C}$，存在点$z_n$使得$|z_n| \to \infty$且$f(z_n) \to w$。
3. 证明$f^2$在$a$处有本质奇点。利用$|f|$的行为来描述三种类型的特征。
:::

::: exercise exr:laur-rational-proof {level=3}
1. 给出@thm:laur-rational的另一个证明。设$a_j$是$f$在$\mathbb{C}$中的极点，阶数为$m_j$，并定义$Q(z) = \prod_j (z - a_j)^{m_j}$。证明$Qf$是一个多项式，且具有@thm:laur-entire-polynomial。
2. 当$f(1/w)$在$0$处有$m$阶零点时，称$f$在$\infty$处有$m$阶零点。设$f$是有理函数且非常数。证明$f$在$\hat{\mathbb{C}}$上的零点个数和极点个数相同，都按阶数计。
3. 由此推出，$f$取每个值$w \in \hat{\mathbb{C}}$的次数都相同，按重数计算。
:::

::: exercise exr:laur-little-picard {level=4 source=picard1879}
第11章证明了如下事实：一个有限阶且无零点的整函数是$e^{p(z)}$，其对应的多项式为$p$。利用这一结论，可证明有限阶整函数的皮卡小定理$f$：若$f$遗漏两个不同的值$a$和$b$，则$f$为常数。
:::

::: exercise exr:laur-largest-annulus {level=4 source=laurent1843}
设$f$在$A(a; r, R)$上全纯，其洛朗系数为$c_n$。设$A(a; r^*, R^*)$是关于$a$的、能让$f$全纯延拓的最大环域。

1. 证明 $1/R^* = \limsup_{n \to \infty} |c_n|^{1/n}$ 和 $r^* = \limsup_{n \to \infty} |c_{-n}|^{1/n}$。
2. 推得，对每一个$\rho_1$和$\rho_2$，若满足$r^* < \rho_1 < \rho_2 < R^*$，则存在$C$，使得$|c_n| \le C \rho_2^{-n}$和$|c_{-n}| \le C \rho_1^{n}$成立，且适用于$n \ge 0$。
3. 求$1/\sin z$在$0 < |z| < \pi$上的$r^*$和$R^*$。
:::

::: exercise exr:laur-compute {level=2 compute=true}
1. 用`examples/N5/laurent`或你自己写的程序，在圆$|z| = 1$上计算$e^{z + 1/z}$的$c_{-3}, \dots, c_3$，其中$N = 32$。与@exr:laur-bessel比较。
2. 对圆$|z| = 0.9$上的$f(z) = 1/(z(z - 1))$，分别取$N = 8$、$16$和$32$计算$\tilde c_0$。用@eq:laur-aliasing解释误差。
:::

::: exercise exr:laur-lean {level=2 lean=true}
在 Mathlib 中，`Complex.differentiableOn_update_limUnder_of_bddAbove` 是黎曼定理。如果$f$在$s \setminus \{c\}$上复可微，$s$是$c$的邻域，且$\|f\|$在该邻域上有界，则把极限值取作在$c$处的值之后，$f$在$s$上复可微。结合界`Complex.sin_bound`利用这一定理，证明：在$0$处取这个值时，$\sin z / z$在单位圆盘上复可微。
:::

::: lean exr:laur-lean
:::
