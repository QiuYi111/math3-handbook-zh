---
title: 消失矩
---

在@ex:wvlt-four-taps上，四通道滤波器的细节是$0$，而哈尔滤波器则不是。原因在于频率$\pi$处的滤波器方程。本节中$h$是如@thm:wvlt-cohen所示的滤波器，$\varphi$和$\psi$是它的函数。两者都有有界支撑，因此下文的所有积分均存在。

::: definition def:wvlt-vanishing-moments (消失矩)
具有有界支撑的函数$\psi$若有$p$**消失矩**，是指
$$ \int_{\mathbb{R}} x^m \, \psi(x) \, dx = 0 \qquad \text{for } m = 0, 1, \dots, p - 1 . $$ {#eq:wvlt-moments}
:::

::: lean def:wvlt-vanishing-moments
:::

则$\psi$与所有次数低于$p$的多项式正交，每一个$\psi_{j, k}$也是如此。哈尔小波具有一个消失矩，因为它的第一阶矩为$\int x \, \psi(x) \, dx = -\frac14$。

::: proposition prop:wvlt-strang-fix (矩、零点与多项式) {lean="none: the equivalence of vanishing moments, zeros of m_0 and the reproduction of polynomials needs the Strang-Fix theory on L^2 of the line, which Mathlib does not have"}
对于$p \ge 1$，以下条件等价。

1. 小波$\psi$具有$p$个消失矩。
2. 函数$m_0$在$\omega = \pi$处至少有$p$阶零点。
3. 对于每个次数为$m < p$的多项式$q$，都存在一个次数为$m$的多项式$\tilde q$，使得
$$ q(x) = \sum_{k \in \mathbb{Z}} \tilde q(k) \, \varphi(x - k) \qquad \text{for almost every } x . $$ {#eq:wvlt-polynomials}
:::

第3部分中的和在每个$x$处都只有有限个非零项。因此，在每个点附近，次数低于$p$的多项式都是$\varphi$的平移的线性组合，尽管$\varphi$可能看起来并不光滑。

::: proof
*1 和 2。*变换$\hat\psi$是光滑的，由@prop:ftr-derivative使用$m$次可知，它的$m$阶导数在$0$处为$(-2\pi i)^m \int x^m \psi(x) \, dx$。因此第1部分说明，$\hat\psi$在$0$处至少有$p$阶零点。由@eq:wvlt-psi和@eq:wvlt-m1
$$ \hat\psi(\xi) = m_1(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) = -e^{-i\pi\xi} \, \overline{m_0(\pi\xi + \pi)} \, \hat\varphi\big( \tfrac\xi2 \big) , \qquad \hat\varphi(0) = 1 . $$
因此，$\hat\psi$在$0$处的零点阶数与$m_0$在$\pi$处的零点阶数相同。

*2 推出 3。*首先，$\hat\varphi$在每个整数$l \ne 0$处至少有$p$阶零点。把$l = 2^r l'$写成$l'$为奇数的形式。在$\hat\varphi$的乘积@eq:wvlt-iterate中，因子$m_0(2\pi\xi/2^{r + 1})$在$\xi = l$处的自变量为$\pi l'$，它在那里至少有$p$阶零点。其余因子都是光滑的。

设$m < p$。函数$\sum_k (x - k)^m \varphi(x - k)$以$1$为周期。由@prop:psum-periodization-coefficients可知，它的第$l$个傅里叶系数是$x^m \varphi(x)$在$l$处的变换。由@prop:ftr-derivative可知，这是$\hat\varphi$在$l$处的$m$阶导数的倍数，因此对$l \ne 0$它等于$0$。由@thm:fser-uniqueness
$$ \sum_{k \in \mathbb{Z}} (x - k)^m \, \varphi(x - k) = \mu_m , \qquad \mu_m = \int_{\mathbb{R}} x^m \varphi(x) \, dx , \quad \mu_0 = 1 , $$ {#eq:wvlt-constant-sums}
对几乎所有的$x$成立。现在写出$k = x - (x - k)$并展开：
$$ \sum_k k^m \, \varphi(x - k) = \sum_{i=0}^m \binom mi x^{m - i} (-1)^i \mu_i = x^m + (\text{terms of lower degree}) . $$
所以线性映射$\tilde q \mapsto \sum_k \tilde q(k) \varphi(x - k)$把次数低于$p$的多项式映为同次数的多项式，并保持首项系数不变。它在基$1, x, \dots, x^{p - 1}$下的矩阵是对角线元素为$1$的上三角矩阵。因此它可逆。

*3 推出 1。*在$\psi$的支撑集上，@eq:wvlt-polynomials只有有限多个非零项。每个$\varphi(x - k)$都属于$V_0$，而$\psi$属于$W_0$，因此$\langle \psi, q \rangle = \sum_k \tilde q(k) \langle \psi, \varphi(\cdot - k) \rangle = 0$。对于$q = x^m$，在差一个共轭的意义下这等于@eq:wvlt-moments。
:::

对于$p = 1$，方程@eq:wvlt-constant-sums表示$\sum_k \varphi(x - k) = 1$。这在此处始终成立，因为$m_0(\pi) = 0$由@eq:wvlt-sum得出。

## 光滑函数的系数较小

由@def:mcont-holder可知，若$|f(x) - f(y)| \le K |x - y|^\alpha$成立，则称函数是$\alpha \le 1$阶赫尔德函数。对于$\alpha > 1$，令$m$为小于$\alpha$的最大整数。若$f$具有$m$阶连续导数，且$f^{(m)}$是$\alpha - m$阶赫尔德函数，常数为$K$，则称$f$是$\alpha$阶赫尔德函数，常数为$K$。对于$\alpha = 2$，这成立当且仅当$|f''| \le K$。

::: theorem thm:wvlt-decay (系数的大小) {lean="none: the decay of wavelet coefficients of Holder functions needs the vanishing moments and the decay of the wavelet, with a Taylor bound that has no short proof from Mathlib"}
设$\psi$具有$p$个消失矩，且$f$在$\mathbb{R}$上是$\alpha \le p$阶赫尔德函数，常数为$K$。则对所有$j$和$k$
$$ |\langle \psi_{j, k}, f \rangle| \le C \, 2^{-j(\alpha + 1/2)} , \qquad C = K \int_{\mathbb{R}} |y|^\alpha \, |\psi(y)| \, dy . $$ {#eq:wvlt-decay}
对于给定的$j$和$k$，只需$f$在同时包含$k 2^{-j}$和$\psi_{j, k}$的支撑集的最短区间上满足该条件。
:::

::: proof
代入$x = 2^{-j}(y + k)$：
$$ \langle \psi_{j, k}, f \rangle = 2^{-j/2} \int_{\mathbb{R}} \overline{\psi(y)} \, f\big( k 2^{-j} + 2^{-j} y \big) \, dy . $$
设$T$为$f$在点$x_0 = k 2^{-j}$处的$m$次泰勒多项式。由泰勒定理，在$x_0$与$x_0 + u$之间存在一点$z$，使得
$$ |f(x_0 + u) - T(u)| = \frac{|u|^m}{m!} \, \big| f^{(m)}(z) - f^{(m)}(x_0) \big| \le K |u|^\alpha . $$
对于一个复数$f$，积分形式的余项给出相同的上界。由于$m < \alpha \le p$，函数$\psi$与多项式$y \mapsto T(2^{-j} y)$正交。因此可以在积分下减去它。其余部分至多为$2^{-j/2} \cdot K 2^{-j\alpha} \int |y|^\alpha |\psi(y)| \, dy$。
:::

消失矩越多，系数越小，但这仅在$f$光滑的范围内成立：当函数有$p$个有界导数时，每个尺度上的因子为$2^{-p - 1/2}$。

*跳跃处。* 设$f$在除$x_0$处高度为$c$的跳跃外处处光滑。设$\psi$定义在长度为$D$的区间上，且取整数$D$。在每一尺度下，函数$\psi_{j, k}$中最多有$D$个函数的支撑包含点$x_0$。对于这些函数，当$t = 2^j x_0 - k$时，
$$ \langle \psi_{j, k}, f \rangle = c \, 2^{-j/2} \int_t^\infty \overline{\psi(y)} \, dy + O\big( 2^{-3j/2} \big) . $$ {#eq:wvlt-jump-size}
跳跃处的少数系数仅衰减如$2^{-j/2}$，如同哈尔函数中的@eq:wvlt-jump-third。其余系数则遵循定理（@fig:wvlt-jump）。

::: figure fig:wvlt-jump {fig=c6-wvlt-jump width=0.95}
左图：函数$\sin 2\pi x$在$0.3$处有高度为$1$的跳跃。右图：四点小波在尺度为$2$的幂次上的最大系数。上方的点属于满足跳跃的三个小波，它们始终低于斜率为$-\frac12$的直线，且偏差小于因子$4$。下方的点属于其余所有小波，它们位于斜率为$-\frac52$的直线上。
:::

::: example ex:wvlt-two-rates (两个数值中的速率)
对于四点小波$\int \psi = \int y \, \psi = 0$和$\int y^2 \psi(y) \, dy = -\frac{\sqrt3}{8}$。因此当$f$平滑时，$|\langle \psi_{j, k}, f \rangle| \approx \frac{\sqrt3}{16} \, |f''| \, 2^{-5j/2}$。对于$f = \sin 2\pi x$，$|f''|$的最大值为$4\pi^2$，得到$4.274 \cdot 2^{-5j/2}$。在尺度$j = 10$时，这是$1.3 \cdot 10^{-7}$。在@fig:wvlt-jump的跃变处，该尺度上的最大系数为$4.4 \cdot 10^{-3}$，大于$30000$倍。
:::

有一个部分逆命题。假设$\psi$本身是高于$\alpha$阶的霍尔德函数，$\alpha < p$不是整数，且$f$有界且连续。若对所有$j \ge 0$和所有$k$，@eq:wvlt-decay成立，且存在常数$C$，则$f$是阶为$\alpha$的霍尔德函数[@daubechies1992, 第9章]。我们不证明这一点。对于傅里叶变换，系数的大小仅说明整个函数的光滑性。小波系数还表明了光滑部分出现在哪些位置。

::: check chk:wvlt-moments
1. 兰兰所使用的滤波器@eq:wvlt-four有多少个消失矩？
2. 一个函数有三个有界的导数，且$\psi$有两个消失矩。系数的界从一个尺度到下一个尺度会降低多少倍？
3. 一个滤波器有$8$个抽头。每个尺度的多少个系数可以满足一次跳跃？
:::
