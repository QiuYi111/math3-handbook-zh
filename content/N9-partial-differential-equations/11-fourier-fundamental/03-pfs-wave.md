---
title: 波
---

## 三个核函数通过一个变换实现

对于波算子 $\Box = \partial_t^2 - \Delta$（速度 $1$），在 $x$ 中取变换。满足 $u_{tt} = \Delta u$ 且在 $u = 0$ 和 $u_t = h$ 处为 $t = 0$ 的解具有 $\hat u(\xi, t) = S_t(\xi) \hat h(\xi)$，其因子为 @eq:fpde-wave-factors。
$$ S_t(\xi) = \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \quad (\xi \ne 0) , \qquad S_t(0) = t . $$ {#eq:pfs-wave-factor}
在点$0$处施加一个力，其作用与$\hat h = 1$相$h = \delta$。因此，在时刻$t$处的效果是$S_t$的逆变换。函数$S_t$不可积，甚至在$n = 1$下也不可积，因此无法应用逆变换公式，必须猜测其逆变换。第六章的公式告诉我们应尝试哪些形式。对于$t > 0$，令$W_t$为定义在$\mathbb{R}^n$上的如下正测度：

- 对于$n = 1$，在$(-t, t)$上的密度为$\frac12$，在$0$以外的部分为零。
- 对于$n = 2$，在$|x| < t$上的密度为$\frac{1}{2\pi\sqrt{t^2 - |x|^2}}$，在$0$以外的部分为零。
- 对于$n = 3$，是球面$|x| = t$上的测度$\frac{1}{4\pi t} \, dS$，其中$dS$是其表面测度。

核函数不同（@fig:pfs-wave-kernels），尽管每个维度中$S_t$的公式相同。在$\mathbb{R}^n \times \mathbb{R}$上定义$W$为
$$ \langle W, \varphi \rangle = \int_0^\infty \int_{\mathbb{R}^n} \varphi(x, t) \, dW_t(x) \, dt , \qquad \varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R}) . $$ {#eq:pfs-wave-solution}

::: figure fig:pfs-wave-kernels {fig=n9-pfs-wave-kernels width=0.95}
在维度$1$、$2$和$3$中，核函数$W_1$随到原点距离的变化情况。对于$n = 1$，密度为$\frac12$。对于$n = 2$，原点处密度为$\frac{1}{2\pi} = 0.159$，边缘处为无穷大。对于$n = 3$，没有密度：质量$1$集中在单位球面上，箭头表示它。三个核函数的总质量均为$1$。
:::

::: theorem thm:pfs-wave (一维、二维和三维中的波核) {lean="none: Mathlib has no wave kernels as distributions and no surface measures on spheres with their Fourier transform"}
设 $n \in \{ 1, 2, 3 \}$。

1. 对于$t > 0$，测度$W_t$的总质量为$t$，且$\int e^{-2\pi i x \cdot \xi} \, dW_t(x) = S_t(\xi)$对所有$\xi \in \mathbb{R}^n$成立。
2. 泛函$W$是一个分布，且在$\mathbb{R}^n \times \mathbb{R}$上满足$\Box W = \delta$。
3. $W$的支撑在$n = 1$和$n = 2$时是实心锥$\{ |x| \le t \}$，在$n = 3$时只是曲面$\{ |x| = t \}$，且$t \ge 0$。
:::

::: proof
计划：我们计算$n = 1$和$n = 3$的变换，并从$\mathbb{R}^3$逐步推导到$\mathbb{R}^2$。第二部分是针对每个$\xi$在$t$中的分部积分。

*第1步：$n = 1$。* 当$\xi \ne 0$时，有$\frac12 \int_{-t}^t e^{-2\pi i x\xi} \, dx = \frac{\sin 2\pi t\xi}{2\pi\xi}$。该函数关于$\xi$是偶函数。当$\xi = 0$时，其值为$t$。

*第2步：$n = 3$。* 测度在旋转下不变，因此设$\xi = |\xi| e_3$。由阿基米德原理，球面$|x| = t$上介于高度$x_3$之间的部分，其面积为$2\pi t$乘以高度差。因此
$$ \frac{1}{4\pi t} \int_{|x| = t} e^{-2\pi i x_3|\xi|} \, dS(x) = \frac{1}{4\pi t} \int_{-t}^t e^{-2\pi i s|\xi|} \, 2\pi t \, ds = \frac12 \int_{-t}^t e^{-2\pi i s|\xi|} \, ds = S_t(\xi) . $$
质量是$\xi = 0$处的值，即$\frac{4\pi t^2}{4\pi t} = t$。

*步骤3：$n = 2$.* 设$\chi$在$\mathbb{R}^2$上连续且有界。球面$|x| = t$位于$\mathbb{R}^3$中，由两个图形$x_3 = \pm\sqrt{t^2 - x_1^2 - x_2^2}$和一个面积为$0$的圆组成。每个图形的面积元素为$\frac{t}{\sqrt{t^2 - x_1^2 - x_2^2}} \, dx_1 \, dx_2$。所以
$$ \frac{1}{4\pi t} \int_{|x| = t} \chi(x_1, x_2) \, dS(x) = \frac{2}{4\pi t} \int_{|y| < t} \chi(y) \, \frac{t}{\sqrt{t^2 - |y|^2}} \, dy = \int_{\mathbb{R}^2} \chi \, dW_t . $$
这就是用其他字母写出的@eq:pwv-disc-mean。当$\chi(y) = e^{-2\pi i y \cdot \xi}$时，左边是$\mathbb{R}^3$中核函数的变换在点$(\xi, 0)$处的值。由第2步，它等于$S_t(\xi)$，因为$|(\xi, 0)| = |\xi|$。这就证明了第1部分。

*第4步：$W$是一个分布。* 测度$W_t$等于$t$乘以$W_1$在$x \mapsto tx$下的像，因此$\int \varphi(x, t) \, dW_t(x) = t \int \varphi(tx, t) \, dW_1(x)$在$t$中是连续的。如果$\varphi = 0$在$t \ge T$成立，则$|\langle W, \varphi \rangle| \le \frac{T^2}{2} \sup|\varphi|$成立。

*第5步：$x$的变换。* 设$\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$，并令$\hat\varphi(\xi, t) = \int \varphi(x, t) e^{-2\pi i x \cdot \xi} \, dx$。因为$\varphi$光滑，且在紧集外为$0$，所以$\hat\varphi$及其关于$t$的导数对每个$N$都不超过$C_N (1 + |\xi|)^{-N}$，且对$t$一致成立。由反演公式（@thm:ftr-inversion），有$\varphi(x, t) = \int \hat\varphi(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$。对$W_t$积分，并利用Fubini定理、第1部分和$S_t(-\xi) = S_t(\xi)$，得到$\int \varphi(x, t) \, dW_t(x) = \int S_t(\xi) \, \hat\varphi(\xi, t) \, d\xi$。

*第6步：方程。* 算子$\Box$等于自身的转置，且$\Box\varphi$的变换为$\hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi$。由第5步和Fubini定理（条件$|S_t| \le t$满足，故适用），
$$ \langle \Box W, \varphi \rangle = \langle W, \Box\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty S_t \, \big( \hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
固定$\xi$。在$t$中分部积分两次。当$t$很大时，边界项为$0$。由于$\partial_t^2 S_t = -4\pi^2|\xi|^2 S_t$，积分相消，内层积分为$-S_0 \hat\varphi_t(\xi, 0) + (\partial_t S_t)|_{t=0} \, \hat\varphi(\xi, 0)$。这里$S_0 = 0$，且$\partial_t S_t = \cos(2\pi t|\xi|)$在$t = 0$处的值为$1$。因此$\langle \Box W, \varphi \rangle = \int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$。

*第7步：支撑。* 当$n = 1$和$n = 2$时，密度在开锥$|x| < t$内为正，在其闭包外为$0$。当$n = 3$时，在曲面上取值为$0$的测试函数给出$\langle W, \varphi \rangle = 0$，而在曲面上满足$t > 0$的点处取正值$\varphi(x, t) > 0$的测试函数$\varphi \ge 0$给出正值。支撑是闭集，因此它包含原点。
:::

由@fig:pfs-forward可知，信号的速度最多为$1$。惠更斯原理在$\mathbb{R}^3$中成立，但在$\mathbb{R}^2$中不成立，如@prop:pwv-huygens所示。

::: figure fig:pfs-forward {fig=n9-pfs-forward width=0.95}
$W$在时空中的支撑域。对于$n = 1$(a)和$n = 2$(b)，它是实心圆锥$|x| \le t$。对于$n = 3$(c)，它仅是表面$|x| = t$，此处以三个空间变量中的两个绘制。位于$x$的听者在(a)和(b)中从时间$|x|$开始听到推力，在(c)中仅在时间$|x|$听到。
:::

::: example ex:pfs-kirchhoff (再次讨论基尔霍夫公式)
设$n = 3$且$g, h \in \mathcal{S}(\mathbb{R}^3)$。由@thm:fpde-wave可知，满足$u_{tt} = \Delta u$、且在$t = 0$时满足$u = g$和$u_t = h$的解为$\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$。函数$S_t \hat h$是光滑函数$\int h(x - y) \, dW_t(y) = t \, M_h(x, t)$的变换，其中$M_h(x, t)$是$h$在以$x$为球心、半径为$t$的球面上的平均。因此$u = \partial_t(t M_g) + t M_h$，也就是@eq:pwv-kirchhoff。对于源$f \in C_c^\infty(\mathbb{R}^3 \times \mathbb{R})$，解$W * f$为
$$ (W * f)(x, t) = \int_0^\infty \frac{1}{4\pi s} \int_{|y| = s} f(x - y, t - s) \, dS(y) \, ds = \int_{\mathbb{R}^3} \frac{f(x - y, t - |y|)}{4\pi|y|} \, dy , $$
一个*推迟势*。若当$t < 0$时$f = 0$，则它等于@eq:pwv-retarded。第六章的要求更低：只需数据的几个导数。
:::

## 没有过去的数据时解唯一

::: proposition prop:pfs-forward (正向解的唯一性) {lean="none: needs the uniqueness for the wave equation for distributions, which Mathlib does not have"}
设$n \in \{ 1, 2, 3 \}$。

1. 如果$D \in \mathcal{D}'(\mathbb{R}^n \times \mathbb{R})$满足$\Box D = 0$，且$D = 0$在开集$\{ t < 0 \}$上成立，则$D = 0$。
2. $W$是$\Box$在$\mathbb{R}^n \times \mathbb{R}$上的唯一前向基本解。
:::

::: proof
设$\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$为$0$，除非$|x| \le R$且$|t| \le R$。设$\psi(y, s) = \langle W, \varphi(y + \cdot, s + \cdot) \rangle$。由@lem:pfs-testing可知，$\psi$光滑且满足$\Box\psi = \varphi$，其支撑中每一点都可写成$(y, s) = (a - x, b - t)$的形式，其中$|a| \le R$，$|b| \le R$且$|x| \le t$。若还满足$s \ge -1$，则$t = b - s \le R + 1$。因此$|x| \le R + 1$且$|y| \le 2R + 1$，所以$-1 \le s \le R$。于是$\operatorname{supp} \psi$在$s \ge -1$中的部分是紧的。

设$\chi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$在这个紧集的邻域上等于$1$。函数$(1 - \chi)\psi$在$s > -1$时为$0$。因此$\varphi - \Box(\chi\psi) = \Box\big( (1 - \chi)\psi \big)$是一个支撑在$s \le -1$内的测试函数，其中$D$为$0$。所以
$$ \langle D, \varphi \rangle = \langle D, \Box(\chi\psi) \rangle = \langle \Box D, \chi\psi \rangle = 0 . $$
在第二部分中，两个前向基本解的差是一个$D$，如同第一部分所述。
:::

证明用到了有限传播速度：只有过去的一个有界部分会影响某一点。对热算子，$E$的支集是半空间$t \ge 0$，紧性不再成立，结论也随之不成立。$W$（即$t$的反射）这个*反向*解也是$\Box$的基本解。

::: check chk:pfs-wave
1. 在哪些维数下，$W_t$是有界函数？
2. 设 $n = 3$，且对所有 $t \in \mathbb{R}$ 有 $f(x, t) = \varphi(x)$，其中 $\varphi \in C_c^\infty(\mathbb{R}^3)$。按 @ex:pfs-kirchhoff 计算 $f$ 的推迟势。你得到的是哪个势？
3. 设$D$是$\mathbb{R} \times \mathbb{R}$上的函数：当$x > t$时定义为$1$，当$x \le t$时定义为$0$。证明$\Box D = 0$。为什么这与@prop:pfs-forward不矛盾？
:::
