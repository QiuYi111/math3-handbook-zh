---
title: 热方程
---

## 一次热脉冲

设物体$\mathbb{R}^n$是冷的，直到在时刻$0$于点$0$出现一个单位热量。此时温度就是@prop:pht-kernel的热核$K_t(x) = (4\pi t)^{-n/2} e^{-|x|^2/(4t)}$。在空间和时间上，它是同一个函数
$$ E(x, t) = K_t(x) \ \text{ for } t > 0 , \qquad E(x, t) = 0 \ \text{ for } t \le 0 . $$ {#eq:pfs-heat}
由于$\int K_t \, dx = 1$对每个$t > 0$成立，所以$E$在$\mathbb{R}^n \times (-T, T)$上的积分是$T$。因此$E$局部可积，并定义一个缓增分布。

::: proposition prop:pfs-heat (热算子的基本解) {lean="none: Mathlib has no fundamental solution of the heat operator as a distribution"}
1. 函数$E$（见@eq:pfs-heat）满足$(\partial_t - \Delta)E = \delta$，其中$\mathbb{R}^n \times \mathbb{R}$。
2. 对于$f \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$，函数
$$ (E * f)(x, t) = \int_{-\infty}^t \int_{\mathbb{R}^n} K_{t-s}(x - y) \, f(y, s) \, dy \, ds $$ {#eq:pfs-heat-source}
是光滑的，并且满足$u_t = \Delta u + f$。
:::

第二部分由第一部分和@prop:lcvx-solve推出。第一部分说明，对每个检验函数$\varphi$，有$\langle E, -\varphi_t - \Delta\varphi \rangle = \varphi(0, 0)$。对$x$作变换后，这相当于对每个$\xi$在$t$中做一次分部积分（@exr:pfs-heat-proof）。N7 中有$n = 1$的情形（@exr:lcvx-heat）。

若$f = 0$在$t < 0$时成立，则@eq:pfs-heat-source是杜哈梅尔公式@eq:pht-duhamel。源$f$是位于各点$(y, s)$的脉冲之和，每个脉冲产生的作用为$E(x - y, t - s)$。初温$g$也是一种源，它只在时刻$0$起作用。对于连续有界$g$，令$u = K_t * g$（当$t > 0$时），且$u = 0$（当$t \le 0$时）。然后对$t > \varepsilon$和$\varepsilon \to 0$分部积分，可知$u_t - \Delta u$是分布$\varphi \mapsto \int g(x) \varphi(x, 0) \, dx$。

::: example ex:pfs-heat-transform (对所有变量作变换求热核)
由除法求出$E$，其中对偶变量$(\xi, \tau)$对应$(x, t)$。$\partial_t - \Delta$的符号是$2\pi i \tau + 4\pi^2|\xi|^2$，它唯一的实零点是$(0, 0)$。其倒数在该点附近可积。对于$|\xi| \le 1$和$|\tau| \le 1$，有$|2\pi i\tau + 4\pi^2|\xi|^2| \ge |\tau| + |\xi|^2$，至多相差一个常数因子。倒数在$\tau$上的积分至多是一个常数乘以$1 + \log\frac{1}{|\xi|}$，而后者在$\xi$上可积。在其他地方它是有界的。所以它是某个缓增基本解的变换。

哪一个？对于$\xi \ne 0$，倒数是$\int_0^\infty e^{-4\pi^2 t|\xi|^2} \, e^{-2\pi i t\tau} \, dt$。这是函数在$t$中的变换，该函数在$e^{-4\pi^2 t|\xi|^2}$范围内取$t > 0$，在$0$范围内取$t \le 0$。由@thm:ftr-gaussian可知，函数$K_t$在$x$中的变换为$e^{-4\pi^2 t|\xi|^2}$，其中用数字$\frac{1}{4\pi t}$替代了它的$\delta$。取一个施瓦茨函数检验，并利用Fubini定理，先对$0 < t < T$验证，再取极限$T \to \infty$。因此两个变量下的逆变换为$E$。
:::

## 只有一个吗？

::: definition def:pfs-forward (前向基本解）{lean="none: Mathlib 包含分布，但没有微分算子 P(D) with constant coefficients from a polynomial acting on them"}
设$L$为在$\mathbb{R}^n \times \mathbb{R}$上的常系数微分算子。$L$的**前向基本解**是分布$E$，满足$LE = \delta$，且其支撑位于半空间$\{ (x, t) : t \ge 0 \}$内。
:::

对于热算子，这并不能确定 $E$。Tychonoff函数（@thm:pht-tychonoff）满足 $u_t = u_{xx}$，在 $\mathbb{R}^2$上光滑，对 $t \le 0$是 $0$，且在 $t > 0$上不恒为 $0$。因此 $E + u$是 $n = 1$的另一个前向基本解，而 $E + u(x_1, t)$是 $n > 1$的一个前向基本解。它不是有界分布：$E$是唯一的有界前向基本解（@exr:pfs-difference）。波动方程情况更好。

::: check chk:pfs-heat
1. 哪个$E$属于满足$\kappa > 0$的算子$\partial_t - \kappa\Delta$？
2. 给出在$t \le 0$中有支撑的$-\partial_t - \Delta$的基本解。
3. $E$的@eq:pfs-heat在哪里不连续？
:::
