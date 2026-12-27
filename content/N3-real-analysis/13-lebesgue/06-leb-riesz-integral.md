---
title: 用里斯方法定义勒贝格积分
---

黎曼积分用上和与下和的阶梯函数夹逼出函数。本节的积分只用一侧：递增的阶梯函数序列，并取几乎处处极限。这是弗里吉斯·里斯的方法。它需要两条关于阶梯函数的引理，而这两条都基于 $[a, b]$ 的紧致性。本节中所有函数都在固定区间 $[a, b]$ 上，$\varphi_n \uparrow f$ 几乎处处成立，指的是 $\varphi_1 \le \varphi_2 \le \dots$ 在每一点成立，且对几乎所有 $x$ 有 $\varphi_n(x) \to f(x)$。

## 两条关于阶梯函数的引理

::: theorem thm:leb-monotone-lemmas (单调的分段函数序列)
设 $(\varphi_n)$ 是定义在 $[a, b]$ 上的阶梯函数序列。

1. 如果 $\varphi_1 \ge \varphi_2 \ge \dots \ge 0$ 且几乎处处有 $\varphi_n \to 0$，那么 $\int_a^b \varphi_n \to 0$。
2. 如果 $\varphi_1 \le \varphi_2 \le \dots$ 且积分 $\int_a^b \varphi_n$ 有上界，那么对几乎每个 $x$，序列 $(\varphi_n(x))$ 收敛到实数。
:::

::: proof
对第 1 部分，设 $B = \sup \varphi_1$，于是对所有 $n$ 有 $0 \le \varphi_n \le B$。设 $E$ 为满足 $\varphi_n(x) \not\to 0$ 的点集，再并上所有 $\varphi_n$ 的划分点。它是一个测度为零的集合与一个可数集的并，所以测度为零。设 $\varepsilon > 0$，用总长度小于 $\varepsilon$ 的开区间 $I_1, I_2, \dots$ 覆盖 $E$。

设 $x \in [a, b] \setminus E$。取某个 $n_x$ 使 $\varphi_{n_x}(x) < \varepsilon$。点 $x$ 位于 $\varphi_{n_x}$ 的划分的某个开区间段内部，所以 $\varphi_{n_x} < \varepsilon$ 在围绕 $x$ 的某个开区间 $J_x$ 上成立。由于序列递减，对所有 $n \ge n_x$ 在 $J_x$ 上有 $\varphi_n < \varepsilon$。区间 $I_j$ 和 $J_x$ 构成 $[a, b]$ 的开覆盖。由 @thm:cpt-heine-borel，其中有限个就能覆盖 $[a, b]$，设为 $I_1, \dots, I_p$ 和 $J_{x_1}, \dots, J_{x_q}$。令 $N$ 为 $n_{x_1}, \dots, n_{x_q}$ 中的最大值，并令 $G = I_1 \cup \dots \cup I_p$。当 $n \ge N$ 时，在 $G$ 之外有 $\varphi_n < \varepsilon$，在 $G$ 上有 $\varphi_n \le B$。因此 $\varphi_n \le \varepsilon + B \mathbf 1_G$，并且
$$ \int_a^b \varphi_n \le \varepsilon (b - a) + B \varepsilon . $$
这对所有 $n \ge N$ 都成立，所以 $\int_a^b \varphi_n \to 0$。

对第 2 部分，把 $\varphi_n$ 换成 $\varphi_n - \varphi_1$。于是 $\varphi_n \ge 0$，并且对某个 $M > 0$ 以及所有 $n$ 有 $\int_a^b \varphi_n \le M$。序列 $(\varphi_n(x))$ 递增，所以除非它趋于 $\infty$，否则收敛。设 $E$ 是它趋于 $\infty$ 的点集，并设 $\varepsilon > 0$。设 $E_n$ 为满足 $\varphi_n > M / \varepsilon$ 的点集。它是有限个区间的并，其中一些是单点；它的总长度 $|E_n|$ 满足
$$ \frac{M}{\varepsilon} |E_n| \le \int_a^b \varphi_n \le M , $$ {#eq:leb-chebyshev}
所以 $|E_n| \le \varepsilon$。集合 $E_n$ 随着 $n$ 增大而增大，且 $E$ 位于它们的并集中。这个并集是 $E_1$ 和差集 $E_{n+1} \setminus E_n$ 的并集。这些集合各自又是有限个区间的并集，所有这些区间的长度之和为 $\lim |E_n| \le \varepsilon$。将这些区间中的第 $j$ 个区间扩大为一个开区间，其长度增加 $\varepsilon / 2^j$。这些开区间覆盖了 $E$，总长度不超过 $2 \varepsilon$。因此 $E$ 的测度为零。
:::

不等式@eq:leb-chebyshev是阶梯函数情形下的切比雪夫不等式：一个非负函数如果积分很小，那么它取大值的集合只能是短集。

## 上函数

::: definition def:leb-upper-function (上函数)
一个函数$f \colon [a, b] \to \mathbb{R}$称为**上函数**，如果存在阶梯函数$\varphi_n$，使$\varphi_n \uparrow f$几乎处处成立，并且积分$\int_a^b \varphi_n$有界。它的积分是
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b \varphi_n . $$ {#eq:leb-upper-integral}
:::

积分$\int_a^b \varphi_n$递增且有界，所以极限存在。由@thm:leb-monotone-lemmas的第2部分可知，递增且有界的阶梯函数序列处处几乎处处有极限，所以上函数有很多。每个阶梯函数都是上函数（取常数列）。每个几乎处处等于$0$的函数都是上函数，积分$0$，取$\varphi_n = 0$。

::: theorem thm:leb-well-defined (上函数的积分是良定义的)
几乎处处有$\varphi_n \uparrow f$和$\psi_n \uparrow g$，步函数$\varphi_n$和$\psi_n$的积分有界。若几乎处处有$f \le g$，则$\lim \int_a^b \varphi_n \le \lim \int_a^b \psi_n$成立。特别地，积分@eq:leb-upper-integral与序列$(\varphi_n)$的选择无关。
:::

::: proof
固定$k$。对每个$n$，令$\chi_n = \max(\varphi_k - \psi_n, 0)$。这是一个阶梯函数，$\chi_n \ge 0$，并且$\chi_n$随$n$增大而减小。几乎处处有$\varphi_k \le f \le g$和$\psi_n \to g$，所以$\chi_n \to \max(\varphi_k - g, 0) = 0$几乎处处成立。由@thm:leb-monotone-lemmas的第1部分，$\int_a^b \chi_n \to 0$。由于$\varphi_k \le \psi_n + \chi_n$，
$$ \int_a^b \varphi_k \le \int_a^b \psi_n + \int_a^b \chi_n \le \lim_{m \to \infty} \int_a^b \psi_m + \int_a^b \chi_n , $$
$n \to \infty$给出$\int_a^b \varphi_k \le \lim_m \int_a^b \psi_m$。现在令$k \to \infty$。如果$f$和$g$是同一个上函数的两个名称，那么不等式两个方向都成立，所以两个极限相等。
:::

如果$f$和$g$是上函数，那么$f + g$、$c f$（常数$c \ge 0$）、$\max(f, g)$和$\min(f, g)$也都是上函数：对阶梯函数做同样的运算即可。积分具有可加性，并且$f \le g$几乎处处成立可推出$\int_a^b f \le \int_a^b g$。但$-f$不必是上函数（@exr:leb-upper-not-symmetric）。上函数的和对是封闭的，但对差不封闭，所以我们改取差。

## 勒贝格可积函数

::: definition def:leb-integrable (勒贝格可积函数)
一个函数$f \colon [a, b] \to \mathbb{R}$称为**勒贝格可积的**，如果存在上函数$u$和$v$，使$f = u - v$几乎处处成立。
:::

::: definition def:leb-integral (勒贝格积分)
勒贝格可积函数$f = u - v$的**勒贝格积分**是$\int_a^b f = \int_a^b u - \int_a^b v$。
:::

这个值不依赖于$u$和$v$。如果$u - v = u' - v'$几乎处处成立，那么$u + v' = u' + v$几乎处处成立，这些是积分相等的上函数（由@thm:leb-well-defined）。再由上函数积分的可加性得到$\int u - \int v = \int u' - \int v'$。同样，勒贝格可积函数构成向量空间，积分是线性的，且$f \ge 0$几乎处处成立推出$\int_a^b f \ge 0$。令$f = u - v$，函数$|f|$几乎处处等于$\max(u, v) - \min(u, v)$，所以$|f|$也是勒贝格可积的。几乎处处相等的两个函数有相同的勒贝格积分。

::: theorem thm:leb-riemann-agree (两个积分结果一致)
每个在$[a, b]$上黎曼可积的函数$f$都是上函数，因此它是勒贝格可积的。它的勒贝格积分等于它的黎曼积分。
:::

::: proof
令$P_n$是把$[a, b]$分成$2^n$个等长的分法。每个$P_{n+1}$都细分$P_n$。令$s_n(x)$为$f$在包含$P_n$的点$x$的那个小区间上的下确界，并在$P_n$的各点处令$s_n(x) = f(x)$。于是$s_n$是阶梯函数，$s_n \le f$且$\int_a^b s_n = L(f, P_n)$。$P_{n+1}$的一个小区间位于$P_n$的一个小区间之内，而集合越小下确界越大。所以$s_n \le s_{n+1}$在分点处也成立。

设$x$是$f$连续且不是任何$P_n$的点。设$\varepsilon > 0$，并选取$\delta > 0$满足$f(y) > f(x) - \varepsilon$对$|y - x| < \delta$成立。当$(b - a)/2^n < \delta$时，包含$x$的$P_n$的部分位于$(x - \delta, x + \delta)$内部，因此$f(x) - \varepsilon \le s_n(x) \le f(x)$。所以$s_n(x) \to f(x)$。由@thm:leb-criterion知，这种失效的点构成一个测度为零的集合与可数集的并集。所以$s_n \uparrow f$几乎处处成立。

积分$L(f, P_n)$被$U(f, P_0)$所界，所以$f$是上函数。$P_n$的网格趋于$0$，所以由@thm:riemann-sums-converge得$U(f, P_n) - L(f, P_n) \to 0$，再由@cor:ri-sequence-of-partitions得到$L(f, P_n) \to \int_a^b f$。由@eq:leb-upper-integral可知，这个极限就是$f$的勒贝格积分。
:::

所以符号$\int_a^b f$是安全的：当两个积分都存在时，它们相等。新的积分范围更广。

::: example ex:leb-unbounded (一个无界函数)
令$f(x) = x^{-1/2}$对$0 < x \le 1$成立，并令$f(0) = 0$。它是无界的，所以在$[0, 1]$上没有黎曼积分。令$s_n$为阶梯函数：在每个小区间$((k-1)/2^n, k/2^n)$上（$k = 1, \dots, 2^n$）它等于$f$的下确界$(k/2^n)^{-1/2}$，在$x = k/2^n$各点处和在$x = 0$处取$f(x)$。与@thm:leb-riemann-agree的证明一样，$s_n \le s_{n+1}$。又因为$f$在$(0, 1]$上连续，所以每个$x > 0$处有$s_n(x) \to f(x)$。这些积分是
$$ \int_0^1 s_n = 2^{-n/2} \sum_{k=1}^{2^n} k^{-1/2} . $$
对于$n = 1, \dots, 6$它们是$1.2071$、$1.3922$、$1.5455$、$1.6660$、$1.7574$和$1.8253$。由$k^{-1/2} \le \int_{k-1}^{k} t^{-1/2} \, dt$和$k^{-1/2} \ge \int_{k}^{k+1} t^{-1/2} \, dt$可得
$$ 2 \big( \sqrt{1 + 2^{-n}} - 2^{-n/2} \big) \le \int_0^1 s_n \le 2 . $$
所以$f$是一个上函数，其勒贝格积分是$2$。这同时也是N1的广义黎曼积分的值。
:::

@fig:leb-upper-functions显示了本例中的前几个阶梯函数。胖康托集给出第二个例子。令$G = [0, 1] \setminus S$为被移去的开区间之并，$G_k$为前$k$阶段中移去的开区间之并。阶梯函数$\mathbf 1_{G_k}$在每一点增到$\mathbf 1_G$，其积分为$\frac12 - 2^{-k-1}$。所以$\mathbf 1_G$是上函数，积分为$\frac12$。于是$\mathbf 1_S = 1 - \mathbf 1_G$勒贝格可积，积分为$\frac12$。这就是@prop:leb-l1-not-complete所要求的数值，它是$\mathbf 1_{S_k}$的积分的极限。狄利克雷函数几乎处处等于$0$，所以它的勒贝格积分为$0$。

::: figure fig:leb-upper-functions {fig=n3-leb-upper-functions width=0.85}
函数$x^{-1/2}$定义在$(0, 1]$上，它下方有阶梯函数$s_2$和$s_3$，分别有$4$和$8$个部分。它们递增到该函数，其积分$1.3922$和$1.5455$递增到$2$。在$0$附近，这些阶梯函数无界增长，但它们的面积保持在$2$以下。
:::

::: check chk:leb-riesz-integral
1. 证明$[0, 1]$中有理数的指示函数是上函数。它的积分是多少？
2. 设$f$是上函数，$\varphi$是阶梯函数。$f - \varphi$是上函数吗？
3. 在@ex:leb-unbounded中，阶梯函数$s_n$在点$x = k/2^n$处取值为$f(x)$。如果在这些点处取值为$0$，那么对次序$s_n \le s_{n+1}$会出现什么问题？
:::
