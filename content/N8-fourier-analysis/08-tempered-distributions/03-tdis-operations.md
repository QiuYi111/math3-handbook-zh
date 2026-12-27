---
title: 运算
---

符号函数的导数是什么？对于一个具有多项式增长的可导函数 $g$ 和同类型函数 $g'$，分部积分得到 $\int g' \varphi = -\int g \varphi'$。右边无需对 $g$ 求导。对于 $g = \operatorname{sgn}$ 来说它是
$$ -\int_0^\infty \varphi'(x) \, dx + \int_{-\infty}^0 \varphi'(x) \, dx = 2 \varphi(0) . $$ {#eq:tdis-sign-derivative}
$\operatorname{sgn}$的导数应为$2\delta$。所有对$\mathcal{S}'(\mathbb{R}^n)$的操作都源于这一模式。

## 将运算移至检验函数

设$A : \mathcal{S}(\mathbb{R}^n) \to \mathcal{S}(\mathbb{R}^n)$为线性映射，并且对每个$N$都存在$C$和$M$，使得对一切$\varphi$都有$q_N(A\varphi) \le C q_M(\varphi)$。若$T$是缓增的，且满足界$|T(\varphi)| \le C' q_N(\varphi)$，则$|T(A \varphi)| \le C C' q_M(\varphi)$。所以$\varphi \mapsto T(A\varphi)$仍是缓增的。我们使用四个映射$A$。

::: proposition prop:tdis-operations (导数、乘积、平移、线性映射) {lean="none: Mathlib has derivatives and products with functions of temperate growth, but not translations and linear changes of variables of tempered distributions"}
设$T \in \mathcal{S}'(\mathbb{R}^n)$，$\beta$为多指标，$g$为缓增增长函数，$h \in \mathbb{R}^n$，且$B$为可逆实$n \times n$矩阵。下列都是缓增分布。

1. 导数$\partial^\beta T$，其中$(\partial^\beta T)(\varphi) = (-1)^{|\beta|} \, T(\partial^\beta \varphi)$。
2. 乘积$g T$，其中$(g T)(\varphi) = T(g \varphi)$。
3. 平移$T(\cdot - h)$，它将$\varphi$映到$T(\varphi(\cdot + h))$。
4. 复合函数$T(B \, \cdot)$，将$\varphi$映射到$|\det B|^{-1} \, T(\varphi(B^{-1} \, \cdot))$。

若$T$是如@prop:tdis-examples第1部分中$f$的函数，第2至第4部分给出函数$gf$、$f(x - h)$和$f(Bx)$。若$f$属于$C^1$，且$f$和$\partial_j f$都有多项式界，第1部分给出函数$\partial_j f$。此外还有$\partial_j (g T) = (\partial_j g) \, T + g \, \partial_j T$。
:::

::: proof
我们逐个检查每个 $A$ 的界。对于$\partial^\beta$，有$q_N(\partial^\beta \varphi) \le q_{N + |\beta|}(\varphi)$。对于乘积，利用莱布尼茨法则和@eq:tdis-temperate，把 $|x^\alpha \partial^\beta(g \varphi)|$ 界定为有限个$C (1 + |x|^2)^{m + |\alpha|} |\partial^\gamma \varphi|$之和，其中$\gamma \le \beta$；再由@eq:tdis-weight把这些项界定为$C' q_M(\varphi)$。对于平移，$x^\alpha = ((x + h) - h)^\alpha$是$x + h$的多项式。所以$\varphi(\cdot + h)$的半范数受$\varphi$的半范数控制。对于$B$，链式法则和$|x| \le \lVert B \rVert \, |B^{-1} x|$给出所需界。

若$T = f$是函数，第二部分是@eq:tdis-function，第三、第四部分是变量替换。在第一部分中，$\int \partial_j (f \varphi) \, dx = 0$，因为$f \varphi$及其关于$x_j$的导数都可积。这给出$-\int f \, \partial_j \varphi = \int (\partial_j f) \, \varphi$。最后，$(\partial_j (gT))(\varphi) = -T(g \, \partial_j \varphi) = -T(\partial_j(g \varphi)) + T((\partial_j g) \varphi)$，这正是乘积法则。
:::

在$C_c^\infty(\mathbb{R}^n)$上，导数是@def:lcvx-derivative的导数。由@eq:tdis-sign-derivative，$\operatorname{sgn}' = 2\delta$在$\mathcal{S}'(\mathbb{R})$中成立。下面是$\mathbb{R}$上的四个乘积：
$$ x \, \delta = 0 , \qquad x \, \delta' = -\delta , \qquad x \operatorname{pv} \tfrac1x = 1 , \qquad g \, \delta_a = g(a) \, \delta_a . $$ {#eq:tdis-products}
对于第二个，$(x \delta')(\varphi) = -(x\varphi)'(0) = -\varphi(0)$。对于第三个，$\operatorname{pv} \frac1x$在$x \varphi$处为$\int_0^\infty (\varphi(x) + \varphi(-x)) \, dx = \int \varphi$。

只有缓增函数才能相乘。若存在满足@eq:tdis-products规则的可结合、可交换乘积，则$(\delta \cdot x) \cdot \operatorname{pv} \frac1x = 0$，而$\delta \cdot (x \cdot \operatorname{pv} \frac1x) = \delta$。

## 与施瓦茨函数作卷积

对函数$f$与$\varphi \in \mathcal{S}(\mathbb{R}^n)$，其卷积是$\int f(y) \varphi(x - y) \, dy$，即$f$在检验函数$y \mapsto \varphi(x - y)$处的取值。对于$T \in \mathcal{S}'(\mathbb{R}^n)$，我们像在 N7 中那样定义：
$$ (T * \varphi)(x) = T\big( \varphi(x - \cdot) \big) , \qquad x \in \mathbb{R}^n . $$ {#eq:tdis-convolution}
例如 $\delta_a * \varphi = \varphi(\cdot - a)$。我们写 $\tilde \varphi(y) = \varphi(-y)$。

::: proposition prop:tdis-convolution-smooth (卷积是光滑的) {lean="none: Mathlib has no convolution of a tempered distribution with a Schwartz function"}
设 $T \in \mathcal{S}'(\mathbb{R}^n)$ 和 $\varphi \in \mathcal{S}(\mathbb{R}^n)$。

1. 函数$T * \varphi$具有任意阶导数，且是缓增的。对每个$\beta$，有$\partial^\beta (T * \varphi) = T * \partial^\beta \varphi = (\partial^\beta T) * \varphi$。
2. 作为缓增分布，$(T * \varphi)(\psi) = T(\tilde \varphi * \psi)$对所有$\psi \in \mathcal{S}(\mathbb{R}^n)$成立。
:::

::: proof
第一部分：设$|T(\theta)| \le C q_N(\theta)$对于$\theta \in \mathcal{S}(\mathbb{R}^n)$。由于$1 + |y| \le (1 + |x|)(1 + |x - y|)$，对于$|\alpha| \le N$我们有
$$ |y^\alpha| \le (1 + |x|)^N (1 + |x - y|)^N . $$ {#eq:tdis-shift}
从而由@eq:tdis-weight，$q_N(\varphi(x - \cdot)) \le C' (1 + |x|)^N q_{2N}(\varphi)$，并且
$$ |(T * \varphi)(x)| \le C'' \, (1 + |x|)^N q_{2N}(\varphi) . $$ {#eq:tdis-growth}
对于沿$e_j$方向的导数，令$0 < |t| \le 1$，并
$$ \theta_t(y) = \tfrac1t \big( \varphi(x + t e_j - y) - \varphi(x - y) \big) - \partial_j \varphi(x - y) . $$
由泰勒公式，$|\partial^\gamma \theta_t(y)| \le 2|t| \, \sup_{|r| \le 1} |\partial_j^2 \partial^\gamma \varphi(x - y + r e_j)|$。结合@eq:tdis-shift得到$q_N(\theta_t) \le C''' |t| (1 + |x|)^N q_{2N + 2}(\varphi)$，它当$t$时趋于$0$。所以$T(\theta_t) \to 0$，这说明$\partial_j (T * \varphi)(x)$存在且等于$(T * \partial_j \varphi)(x)$。把@eq:tdis-growth中的$\varphi$换成$\partial_j \varphi$，再对阶数归纳，可得所有导数都存在，且增长至多如$(1 + |x|)^N$。最后，由$\partial_{y_j} \big( \varphi(x - y) \big) = -(\partial_j \varphi)(x - y)$得$(\partial_j T) * \varphi = T * \partial_j \varphi$。

第二部分。我们必须把$T$从积分$\int T(\varphi(x - \cdot)) \, \psi(x) \, dx$中移出。对$t > 0$，令
$$ S_t(y) = t^n \sum_{k \in \mathbb{Z}^n} \psi(t k) \, \varphi(t k - y) , $$
一个关于$\int \psi(x) \varphi(x - y) \, dx = (\tilde \varphi * \psi)(y)$的黎曼和。固定$\alpha$和$\beta$，考虑$F_y(x) = y^\alpha \partial_y^\beta \big( \psi(x) \varphi(x - y) \big)$。由@eq:tdis-shift和$\psi$的衰减性，$|F_y(x)|$和$|\nabla_x F_y(x)|$至多为$M (1 + |x|^2)^{-n}$，其中$M$与$y$无关。于是$S_t$的级数在每个半范数下都收敛。在边长为$t \le 1$的立方体上，$F_y$的取值之差至多是最大梯度的$\sqrt n \, t$倍。对所有立方体求和得$\lVert S_t - \tilde \varphi * \psi \rVert_{\alpha, \beta} \le C M t$。故$S_t \to \tilde \varphi * \psi$在$\mathcal{S}(\mathbb{R}^n)$中成立，并且
$$ T(\tilde \varphi * \psi) = \lim_{t \to 0} T(S_t) = \lim_{t \to 0} t^n \sum_k \psi(tk) \, (T * \varphi)(tk) = \int \psi \, (T * \varphi) \, dx . $$
最后一步成立，是因为由第一部分，$\psi \, (T * \varphi)$属于$\mathcal{S}(\mathbb{R}^n)$。
:::

## 弱星收敛

与赋范空间的对偶（@def:wtop-weak-star）类似，$\mathcal{S}'(\mathbb{R}^n)$的弱*拓扑是这样的拓扑：其开集是形如以下集合的并：
$$ V(T; \varphi_1, \dots, \varphi_r; \varepsilon) = \{ S \in \mathcal{S}'(\mathbb{R}^n) : |S(\varphi_i) - T(\varphi_i)| < \varepsilon \text{ for } i = 1, \dots, r \} , $$ {#eq:tdis-weak-star}
其中$T \in \mathcal{S}'(\mathbb{R}^n)$、$\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$、$\varepsilon > 0$。序列或网$T_k$在此拓扑下收敛于$T$，当且仅当对每个$\varphi \in \mathcal{S}(\mathbb{R}^n)$都有$T_k(\varphi) \to T(\varphi)$。我们记作$T_k \to T$（在$\mathcal{S}'(\mathbb{R}^n)$中）。

由@eq:tdis-gauss-limit，当$\delta \to 0$时在$\mathcal{S}'(\mathbb{R})$中有$G_\delta \to \delta_0$。由黎曼-勒贝格引理（@thm:ftr-riemann-lebesgue），当$k \to \infty$时$e^{2\pi i k x} \to 0$，尽管每个函数的绝对值都是$1$。若$g_k \to g$几乎处处成立，且如@prop:tdis-examples的第一部分那样，对固定的$G$有$|g_k| \le G$，则由控制收敛定理，在$\mathcal{S}'(\mathbb{R}^n)$中有$g_k \to g$。

@prop:tdis-operations中的运算保持极限：若$T_k \to T$，则对每个$\varphi$有$T_k(A \varphi) \to T(A \varphi)$。所以$\partial^\beta T_k \to \partial^\beta T$总成立。对函数而言，$g_k$的收敛性并不说明$g_k'$的情况。在$\mathcal{S}'$中则说明。

::: check chk:tdis-operations
1. 计算 $x^2 \delta''$ 在 $\mathbb{R}$ 上的值。
2. 设$t > 0$，证明$\mathbb{R}^n$上的复合$\delta(t \, \cdot)$是$t^{-n} \delta$。
3. 当$T = 1$时$T * \varphi$是什么？当$\mathbb{R}$上$T = x$时又如何？
:::
