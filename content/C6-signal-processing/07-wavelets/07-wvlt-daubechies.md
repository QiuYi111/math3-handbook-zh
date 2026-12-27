---
title: 达贝奇斯滤波器
---

哪些滤波器会产生具有$p$个消失矩的小波？由@prop:wvlt-strang-fix可知，因子$\big( \frac{1 + e^{-i\omega}}{2} \big)^p$必须整除$m_0$。其余问题归结为一个多项式的问题。英格丽德·达布奇耶斯于1988年解决了这个问题。

::: theorem thm:wvlt-daubechies (达贝奇斯) {lean="none: Daubechies's theorem needs the Bezout identity for the polynomials of the filter, spectral factorization and the infinite product of Cohen, which Mathlib does not have"}
设 $p \ge 1$。

1. 设$h$为一个实共轭镜像滤波器，具有有限个抽头且抽头之和为$\sqrt2$，设$m_0$在$\pi$处至少有阶数为$p$的零点。若$h[N_1]$和$h[N_2]$分别为第一个和最后一个非零抽头，则$N_2 - N_1 + 1 \ge 2p$。
2. 存在一个具有恰好 $2p$ 个抽头的滤波器 $h[0], \dots, h[2p - 1]$。它满足 @thm:wvlt-cohen 的条件。其函数 $\varphi$ 和 $\psi$ 在长度为 $2p - 1$ 的区间上定义，小波 $\psi$ 具有 $p$ 个消失矩，而 $\psi_{j, k}$ 构成 $L^2(\mathbb{R})$ 的正交归一基。
:::

::: proof
*第一步：一个多项式。* 设$h$如第1部分所述。则$m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^p r(\omega)$，其中$r$是具有实系数的三角多项式，且有$N_2 - N_1 - p + 1$个抽头。由于$r(-\omega) = \overline{r(\omega)}$，函数$|r|^2$是偶函数。因此它是$\cos \omega$的多项式，次数为$N_2 - N_1 - p$，因为$r$的第一个和最后一个抽头的乘积不是$0$。
$$ y = \sin^2 \tfrac\omega2 = \tfrac12 (1 - \cos \omega) , \qquad \Big| \frac{1 + e^{-i\omega}}{2} \Big|^2 = \cos^2 \tfrac\omega2 = 1 - y , \qquad |r(\omega)|^2 = B(y) , $$ {#eq:wvlt-y}
一个实系数多项式$B$，次数为$N_2 - N_1 - p$。当$\omega$增加$\pi$时，$y$变为$1 - y$。因此@eq:wvlt-cmf变成
$$ (1 - y)^p B(y) + y^p B(1 - y) = 1 . $$ {#eq:wvlt-bezout}
它对$0 \le y \le 1$成立，因而对所有$y$都成立。

*第2步：最小解。* 设$B$为任意一个具有@eq:wvlt-bezout的多项式。第二项以$y^p$开头，因此$B(y)$和$(1 - y)^{-p} = \sum_k \binom{p - 1 + k}{k} y^k$在$0$处的泰勒级数直到$y^{p - 1}$次幂都一致。所以
$$ B(y) = B_p(y) + y^p R(y) , \qquad B_p(y) = \sum_{k=0}^{p - 1} \binom{p - 1 + k}{k} \, y^k , $$ {#eq:wvlt-smallest}
有一些多项式 $R$。$B$中$y^{p - 1}$的系数是$\binom{2p - 2}{p - 1} \ne 0$。因此$B$的次数至少为$p - 1$，得到$N_2 - N_1 \ge 2p - 1$。这是第一部分。

*步骤3：$B_p$ 是一个解。* 多项式 $(1 - y)^p$ 和 $y^p$ 没有公因式。由贝祖恒等式（@prop:minp-bezout）可知，存在多项式 $U$ 和 $V$ 满足 $(1 - y)^p U(y) + y^p V(y) = 1$。我们将 $U$ 除以 $y^p$ 并取余数，然后将 $(1 - y)^p$ 的倍数加到 $V$ 上。因此我们可以取 $U$ 的次数低于 $p$，且 $V$ 的次数也低于 $p$。这一对是唯一的：对于两对，$y^p$ 整除两个 $U$ 的差，从而得到 $0$。交换 $y$ 和 $1 - y$。对偶对 $V(1 - y)$、$U(1 - y)$ 满足相同的方程，因此 $V(y) = U(1 - y)$。故 $U$ 满足 @eq:wvlt-bezout。它的次数低于 $p$，且步骤2给出 $U = B_p$。

*第4步：平方根。* $B_p$的所有系数为正，因此$B_p(y) \ge 1$对$0 \le y \le 1$成立。所以$B_p\big( \sin^2 \frac\omega2 \big)$是度数为$p - 1$的正的三角多项式。根据费耶尔-里茨定理（@thm:ztrf-fejer-riesz），它等于$|r(\omega)|^2$，其中$r(\omega) = \sum_{n=0}^{p - 1} r_n e^{-in\omega}$。零点位于单位圆盘内的因子在常数倍意义下是唯一的，因此对于具有实系数的功率谱，我们可以取$r_n$为实数。由于$B_p(0) = 1$，我们还可以选择符号为$r(0) = 1$。设
$$ m_0(\omega) = \Big( \frac{1 + e^{-i\omega}}{2} \Big)^p r(\omega) , \qquad h[n] = \sqrt2 \cdot (\text{coefficient of } e^{-in\omega} \text{ in } m_0) . $$ {#eq:wvlt-factor}
这是一个关于$e^{-i\omega}$的$2p - 1$次多项式，因此$h$的抽头为$h[0], \dots, h[2p - 1]$，其前后都没有抽头。由第3步可知，它满足@eq:wvlt-cmf，且其和为$\sqrt2 \, m_0(0) = \sqrt2$。在$[-\pi, \pi]$中，$m_0$的唯一零点是$\pm\pi$，因为$|r|^2 \ge 1$。因此@thm:wvlt-cohen适用，而@thm:wvlt-mallat-meyer给出基。@prop:wvlt-strang-fix给出消失矩。
:::

这些是 **Daubechies 小波**。当$p = 1$时，$B_1 = 1$，又得到哈尔小波。由第1部分可知，没有抽头更少的实滤波器拥有这么多消失矩。

::: example ex:wvlt-daubechies-four (具有四个抽头的滤波器)
对于$p = 2$我们有$B_2(y) = 1 + 2y = 2 - \cos \omega$。我们寻找$r(\omega) = \alpha + \beta e^{-i\omega}$满足$|r|^2 = \alpha^2 + \beta^2 + 2\alpha\beta \cos \omega$和$r(0) = 1$。所以
$$ \alpha^2 + \beta^2 = 2 , \quad 2\alpha\beta = -1 , \quad \alpha + \beta = 1 , \qquad \text{hence} \quad \alpha = \frac{1 + \sqrt3}{2} , \quad \beta = \frac{1 - \sqrt3}{2} . $$ {#eq:wvlt-r-four}
它与$\big( \frac{1 + e^{-i\omega}}{2} \big)^2 = \frac14 (1 + 2 e^{-i\omega} + e^{-2i\omega})$的乘积的系数为$\frac14 (\alpha, \, 2\alpha + \beta, \, \alpha + 2\beta, \, \beta)$。乘以$\sqrt2$后，它们就是抽头@eq:wvlt-four。交换$\alpha$和$\beta$，我们得到相同滤波器的反向排列。
:::

对于较大的$p$，必须借助计算机求解$B_p$的零点。对于$p = 3$和$p = 4$，滤波器的抽头是
$$ \begin{aligned} h &= (0.332671, \ 0.806892, \ 0.459878, \ -0.135011, \ -0.085441, \ 0.035226) , \\ h &= (0.230378, \ 0.714847, \ 0.630881, \ -0.027984, \ -0.187035, \ 0.030841, \ 0.032883, \ -0.010597) . \end{aligned} $$ {#eq:wvlt-longer}
对于每组零点，我们可以选择取其在圆内或圆外的部分，因此存在多个具有$2p$个抽头的滤波器。取单位圆盘内的所有零点是通常的选择。根据@prop:ztrf-energy-delay，这会使前几个抽头获得最多的能量。@fig:wvlt-daubechies展示了这些函数。

::: figure fig:wvlt-daubechies {fig=c6-wvlt-daubechies width=0.95}
$\varphi$（顶部）和$\psi$（底部）是$p = 2, 3, 4$的尺度函数和小波函数。它们定义在长度为$3$、$5$和$7$的区间上。随着$p$的增加，这些函数变得越来越长且平滑。
:::

## 光滑性

@fig:wvlt-daubechies中的函数是连续的，但$p = 2$中的函数在每一个尺度上都有角点。对于$p = 2$，函数$\varphi$和$\psi$具有霍尔德阶数为
$$ 2 - \log_2 (1 + \sqrt3) = 0.5500 , $$ {#eq:wvlt-holder}
且阶数不超过此。两个因子$\frac{1 + e^{-i\omega}}{2}$带来光滑性，其余因子$r$则部分地削弱它。当$p$较大时，光滑阶数增长类似于$0.2075 \, p$。我们不证明这两个结果@daubechies1992，第7章。

因此存在代价。每一个新的消失时刻都多耗费两个按键，函数变得越来越长，因此更多函数会遇到跃变。当$p$很大时，仅能获得导数的约五分之一。实际上，使用$4$到$20$个按键的滤波器。较长的滤波器适合光滑信号，较短的滤波器适合含有许多跃变的信号。

::: check chk:wvlt-daubechies
1. 求$B_3(y)$，检验@eq:wvlt-bezout在$p = 3$处的$y = \frac12$。
2. 一个真实滤波器至少需要多少个抽头才能有$5$个消失矩，以及$\psi$的支撑长度是多少？
3. 为什么滤波器@ex:wvlt-stretched不与@thm:wvlt-daubechies的第2部分相矛盾？
:::
