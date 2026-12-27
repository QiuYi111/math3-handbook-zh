---
title: 核与边界值
---

$f$的球平均是与$\frac{1}{\omega_n r^n} 1_{B_r(0)}$的卷积。我们证明，如果核函数低于$|x|$的递减函数，则$Mf$也控制了在所有尺度$t$上与其他核的卷积。

对于$\mathbb{R}^n$和$t > 0$上的函数$k$，令$k_t(x) = t^{-n} k(x/t)$。这样积分保持不变。若函数$\psi$是$k$的**径向上界**，即$|k(x)| \le \psi(x)$，且对所有$x \ne 0$都有$\psi(x) = \psi_0(|x|)$，其中$\psi_0 : (0, \infty) \to [0, \infty)$为递减函数，则……

::: theorem thm:hmx-majorant (卷积与极大函数) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
设$k$是$\mathbb{R}^n$上的可测函数，并具有径向上界$\psi \in L^1(\mathbb{R}^n)$。对每个$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$和每个$x$
$$ \sup_{t > 0} \int |k_t(y)| \, |f(x - y)| \, dy \le \lVert \psi \rVert_1 \, Mf(x) . $$ {#eq:hmx-majorant}
特别地，在$Mf$有限处，处处有$\sup_{t > 0} |f * k_t| \le \lVert \psi \rVert_1 \, Mf$。
:::

把$\psi$切成水平层。每一层都是以$0$为中心的球；对一个球来说，该结论就是$Mf$的定义。

::: proof
函数$\psi_t$是$k_t$的径向上界，其积分与$\psi$相同。因此只需对每个径向上界证明$\int \psi(y) |f(x - y)| \, dy \le \lVert \psi \rVert_1 Mf(x)$。对$s > 0$，令$L_s = \{y \ne 0 : \psi(y) > s\}$。当$\psi_0$递减时，$L_s$为空集，或为以$0$为中心、去掉中心的球。其测度至多为$\frac1s \lVert \psi \rVert_1$，故其半径有限。球面的测度为$0$，所以$\int_{L_s} |f(x - y)| \, dy \le |L_s| \, Mf(x)$。现有$\psi(y) = \int_0^\infty 1_{L_s}(y) \, ds$对$y \ne 0$成立，由Tonelli定理得
$$ \int \psi(y) |f(x - y)| \, dy = \int_0^\infty \int_{L_s} |f(x - y)| \, dy \, ds \le Mf(x) \int_0^\infty |L_s| \, ds = \lVert \psi \rVert_1 \, Mf(x) . $$ {#eq:hmx-layers}
:::

高斯函数$k(x) = e^{-\pi |x|^2}$是其自身的径向上界，积分为$1$。因此$\sup_t |f * k_t| \le Mf$。直线上的核$1_{[1, 2]}$有上界$1_{[-2, 2]}$，所以常数为$4$，尽管其积分为$1$。

## 泊松核

N8用泊松核$\frac1\pi \frac{y}{x^2 + y^2}$解决了半平面上的狄利克雷问题。在$\mathbb{R}^n$中，我们寻找函数$P_t$，其变换为$e^{-2\pi t |\xi|}$。则$\hat{f}(\xi) e^{-2\pi t|\xi|} e^{2\pi i x \cdot \xi}$关于$n + 1$个变量$(x, t)$是调和的，且在$t = 0$处取值为$\hat{f}(\xi) e^{2\pi i x \cdot \xi}$。我们知道高斯函数的变换，因此把$e^{-2\pi t|\xi|}$写成高斯函数的平均。由@eq:ftr-subordination，取$\beta = 2\pi t |\xi|$
$$ e^{-2\pi t |\xi|} = \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \, e^{-\pi^2 t^2 |\xi|^2 / u} \, du . $$ {#eq:hmx-subordination}
由@thm:ftr-gaussian，函数$a^{n/2} e^{-\pi a |x|^2}$的变换为$e^{-\pi |\xi|^2 / a}$。我们需要$a = \frac{u}{\pi t^2}$。这些函数的同样平均是
$$ \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \Big( \frac{u}{\pi t^2} \Big)^{n/2} e^{-u |x|^2 / t^2} \, du = \frac{t^{-n}}{\pi^{(n+1)/2}} \int_0^\infty u^{\frac{n-1}{2}} e^{-u (1 + |x|^2/t^2)} \, du , $$
而最后的积分为$\Gamma\big( \frac{n+1}{2} \big) \big( 1 + \frac{|x|^2}{t^2} \big)^{-(n+1)/2}$。

::: definition def:hmx-poisson (泊松核与延拓)
半空间$\mathbb{R}^{n+1}_+ = \{(x, t) : x \in \mathbb{R}^n, \, t > 0\}$的泊松核是
$$ P_t(x) = c_n \frac{t}{(t^2 + |x|^2)^{(n+1)/2}} , \qquad c_n = \frac{\Gamma\big( \frac{n+1}{2} \big)}{\pi^{(n+1)/2}} . $$ {#eq:hmx-poisson}
对$1 \le p \le \infty$和$f \in L^p(\mathbb{R}^n)$，$f$的泊松延拓是$u(x, t) = P_t * f(x)$。
:::

::: lean def:hmx-poisson
:::

::: proposition prop:hmx-poisson (泊松核的性质) {lean="none: this library has only the positivity of the kernel"}
1. $P_t > 0$，$\int P_t \, dx = 1$，和$\hat{P_t}(\xi) = e^{-2\pi t |\xi|}$。
2. 对$f \in L^p(\mathbb{R}^n)$、$1 \le p \le \infty$，函数$u$在$\mathbb{R}^{n+1}_+$中是调和的。
3. 对$f \in L^p(\mathbb{R}^n)$，对每个$x$都有$\sup_{t > 0} |u(x, t)| \le Mf(x)$。
:::

::: proof
*第一部分。* 我们已算出$P_t$是正高斯函数的平均。每个高斯函数的积分为$1$，权重$\frac{1}{\sqrt\pi} e^{-u} u^{-1/2}$的积分为$\frac{1}{\sqrt\pi} \Gamma(\frac12) = 1$。因此由Tonelli定理$\int P_t = 1$，由Fubini定理可把变换移到积分号内。这得到@eq:hmx-subordination。

*第二部分。* 设$X = (x, t)$，$N = n + 1$。对$X \ne 0$，有$\Delta |X|^{-N} = 2N |X|^{-N-2}$和$\partial_t |X|^{-N} = -N t |X|^{-N-2}$。因此$\Delta ( t |X|^{-N} ) = t \, \Delta |X|^{-N} + 2 \, \partial_t |X|^{-N} = 0$，且$P_t(x)$在$(x, t)$中调和。对半空间中一小球内的$(x, t)$，$P_t(x - y)$及其直到$2$阶的导数至多为$C (1 + |y|)^{-n-1}$。该函数对每个$p'$属于$L^{p'}$，因此可在积分号下求导（@thm:mct-parameter-derivative），并得$\Delta u = 0$。

*第三部分。* $P_t = (P_1)_t$，而$P_1$是自身的径向上界，积分为$1$。使用@thm:hmx-majorant。
:::

## 非切向极限

$u$会回到边界上的$f$吗？对几乎每个$x$，我们希望极限$f(x)$沿每条不太靠近边界的路径趋于$(x, 0)$。对$\beta > 0$，集合$\{(y, t) : |y - x| < \beta t\}$是以$(x, 0)$为顶点的锥。若对每个$\beta > 0$，当$(y, t) \to (x, 0)$在该锥内时$u(y, t) \to L$成立，则半空间上的函数$u$在$x$处有**非切向极限**$L$。

::: theorem thm:hmx-fatou (非切向极限) {lean="none: the proof needs the bound of the Poisson extension by the maximal function, which this library has not stated yet"}
设$1 \le p \le \infty$，$f \in L^p(\mathbb{R}^n)$，并设$u$为其泊松延拓。

1. 对每一个$\beta > 0$和每一个$x$
$$ \sup_{|y - x| < \beta t} |u(y, t)| \le C_\beta \, Mf(x) , \qquad C_\beta = (2 + 2\beta^2)^{(n+1)/2} . $$ {#eq:hmx-cone-maximal}
2. 在$f$的每个勒贝格点$x$处，因而对几乎每个$x$，$u$有非切向极限$f(x)$。
:::

::: proof
*核的比较。* 设$|y - x| < \beta t$。对每个$z$，有$|x - z|^2 \le 2|y - z|^2 + 2\beta^2 t^2$，所以$t^2 + |x - z|^2 \le (2 + 2\beta^2)(t^2 + |y - z|^2)$。因此
$$ P_t(y - z) \le C_\beta \, P_t(x - z) \qquad (|y - x| < \beta t) . $$ {#eq:hmx-kernel-shift}

*第一部分.* 由@eq:hmx-kernel-shift、$|u(y, t)| \le C_\beta \int P_t(x - z) |f(z)| \, dz$，以及由@thm:hmx-majorant可知，这至多为$C_\beta Mf(x)$。

*第二部分。* 设$x$是$f$的勒贝格点，令$h(z) = |f(z) - f(x)|$。当$\int P_t = 1$时，@eq:hmx-kernel-shift对$|y - x| < \beta t$给出
$$ |u(y, t) - f(x)| \le \int P_t(y - z) \, h(z) \, dz \le C_\beta \int P_t(x - z) \, h(z) \, dz . $$
设$\varepsilon > 0$。存在$\delta > 0$，使$h$在$B_r(x)$上的平均对每个$r \le \delta$都至多为$\varepsilon$。在$|x - z| = \delta$处把最后的积分分开。

*靠近$x$时。* 核$P_t 1_{B_\delta(0)}$是半径的递减函数，其积分至多为$1$。它的层$L_s$是半径至多为$\delta$的球。因此对这个核以及函数$h$，@eq:hmx-layers只需$h$在半径至多为$\delta$的球上的平均，而$|x - z| < \delta$上的积分至多为$\varepsilon$。

*远离$x$时。* 设$P_t^\delta = P_t 1_{\{|\cdot| \ge \delta\}}$。由Hölder不等式
$$ \int_{|x - z| \ge \delta} P_t(x - z) \, h(z) \, dz \le \lVert P_t^\delta \rVert_{p'} \lVert f \rVert_p + |f(x)| \, \lVert P_t^\delta \rVert_1 . $$
对$t \to 0$有$\lVert P_t^\delta \rVert_\infty \le c_n t \delta^{-n-1} \to 0$，且$\lVert P_t^\delta \rVert_1 = \int_{|y| \ge \delta/t} P_1 \, dy \to 0$。对$1 < p' < \infty$使用$\lVert P_t^\delta \rVert_{p'}^{p'} \le \lVert P_t^\delta \rVert_\infty^{p'-1} \lVert P_t^\delta \rVert_1$。因此远端部分对每个$p$趋于$0$。

因此锥内$|u(y, t) - f(x)|$的上极限对每个$\varepsilon$至多为$C_\beta \varepsilon$，故为$0$。由@thm:ldiff-lebesgue-differentiation，几乎每个点都是勒贝格点。
:::

第二部分不需要稠密类，因此对$p = \infty$也成立。对直线上的块$f = 1_{[0, 1]}$，$u(x, t) = \frac1\pi \big( \arctan \frac{x}{t} + \arctan \frac{1 - x}{t} \big)$。这是$\frac1\pi$乘以点$(x, t)$看线段所张的角。@fig:hmx-cone显示了该角取常值的弧段。在边界点$x = \frac12$，锥内的所有路径都趋于值$1$。在端点$x = 0$，这些弧汇聚，沿路径的极限取决于方向。

::: figure fig:hmx-cone {fig=n13-hmx-cone width=0.95}
左图：半平面，在点$\frac12$上方有锥$|y - \frac12| < t$，以及$1_{[0,1]}$的泊松延拓$u$取值为$\frac14$、$\frac12$和$\frac34$的弧。右图：高度$t$的锥内$u(y, t)$的最大值与最小值。在$t = \frac14$处它们为$0.705$和$0.648$，当$t \to 0$时二者都趋于$1$。
:::

::: check chk:hmx-kernels
1. 求$c_2$，并写出$n = 2$的$P_t(x)$。
2. 设$k(x) = \frac{1}{1 + x^2}$在直线上。用$Mf$界定$\sup_t |f * k_t|$。
3. 设$f = 1_{(0, \infty)}$在直线上。求$u(st, t)$当$t \to 0$趋于$s \in \mathbb{R}$时的极限。这关于@thm:hmx-fatou说明了什么？
:::
