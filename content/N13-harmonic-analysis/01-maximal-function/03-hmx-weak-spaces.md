---
title: 一个函数有多大？
---

现在把$Mf$高于给定高度的集合的测度，看成这个高度的函数。

::: definition def:hmx-distribution (分布函数)
设$\mu$是$X$上的测度，设$f$是$X$上的可测函数，取实数值、无穷值或复数值。可测函数$f$的**分布函数**是
$$ d_f(\alpha) = \mu\{x \in X : |f(x)| > \alpha\} , \qquad \alpha > 0 . $$ {#eq:hmx-distribution}
:::

::: lean def:hmx-distribution
:::

函数$d_f$取值于$[0, \infty]$。它单调递减，并且右连续，因为集合$\{|f| > \alpha + \frac1i\}$逐渐增大到$\{|f| > \alpha\}$。用$d_f$表示，σ-有限测度的公式@eq:hmx-layer-cake是
$$ \int |f|^p \, d\mu = p \int_0^\infty \alpha^{p-1} d_f(\alpha) \, d\alpha \qquad (0 < p < \infty) . $$ {#eq:hmx-power}
所以$d_f$决定了每一个范数$\lVert f \rVert_p$。对于$p = 1$，它说明函数$|f|$图像下方的面积等于函数$d_f$图像下方的面积。@fig:hmx-distribution以分段常数函数为例展示了这一点。

::: figure fig:hmx-distribution {fig=n13-hmx-distribution width=0.95}
左边：直线上的分段常数函数$f$，取值为$1$、$3$、$2$，各段长度分别为$2$、$1$、$1.5$。右边：它的分布函数，取值为$4.5$、$2.5$、$1$。两图的总面积都是$8$。深色部分对应高度从$1$到$2$，其面积在两图中都是$2.5$。
:::

若$|f| \le |g|$，则$d_f \le d_g$。对于和的情况，$|f + g| > \alpha + \beta$仅在$|f| > \alpha$或$|g| > \beta$时可能，所以
$$ d_{f + g}(\alpha + \beta) \le d_f(\alpha) + d_g(\beta) . $$ {#eq:hmx-distribution-sum}
由马尔可夫不等式可知，$d_f(\alpha) \le \alpha^{-p} \lVert f \rVert_p^p$。满足此类不等式的函数，无论右边取何常数，都构成一个空间。

::: definition def:hmx-weak-lp (弱 $L^p$)
设$0 < p < \infty$。**弱$L^p$空间**$L^{p,\infty}(\mu)$是所有可测函数$f$（在几乎处处相等的意义下）的集合，满足
$$ \lVert f \rVert_{p,\infty} = \sup_{\alpha > 0} \alpha \, d_f(\alpha)^{1/p} < \infty . $$ {#eq:hmx-weak-norm}
我们放入 $L^{\infty,\infty} = L^\infty$。
:::

::: lean def:hmx-weak-lp
:::

所以 $\lVert f \rVert_{p,\infty} \le \lVert f \rVert_p$，而 $L^p$是弱 $L^p$的一个子空间。哈代与利特伍德不等式说明 $\lVert Mf \rVert_{1,\infty} \le 3^n \lVert f \rVert_1$。

设$f(x) = |x|^{-n}$在$\mathbb{R}^n$上。则$|f| > \alpha$恰好是半径为$\alpha^{-1/n}$的球去掉球心。因此$d_f(\alpha) = \omega_n / \alpha$，且$\lVert f \rVert_{1,\infty} = \omega_n$。但$f$不属于任何$L^p$：当$p \ge 1$时，$|x|^{-np}$在$0$附近积分发散；当$p \le 1$时，在远离$0$处积分也发散（@prop:cvar-power-integrable）。同样地，$|x|^{-n/p}$属于弱$L^p$，且$\lVert \, |x|^{-n/p} \rVert_{p,\infty} = \omega_n^{1/p}$，但它不属于任何$L^q$。

::: pitfall
函数$\lVert f \rVert_{p,\infty}$不是范数，尽管我们把它写成范数的形式。在$(0, 1)$上令$f(x) = \frac1x$，$g(x) = \frac{1}{1 - x}$。两者都有弱$L^1$范数$1$。但在整个区间上$f + g = \frac{1}{x(1 - x)} \ge 4$，所以$\lVert f + g \rVert_{1,\infty} \ge 4 > 1 + 1$。
:::

对于$p \ge 1$，存在一个带有因子$2$的三角不等式，由@eq:hmx-distribution-sum及$\beta = \alpha$得出。对于$p > 1$，也存在大小相当的范数，由@exr:hmx-weak-complete得到。

## 一个弱的界限能推出下面的强界限。

::: proposition prop:hmx-kolmogorov (柯尔莫哥洛夫不等式) {lean="none: this library has the weak Lp spaces, but not this inequality"}
设$0 < q < p < \infty$，设$f \in L^{p,\infty}(\mu)$，且设$E$为一个可测集，满足$\mu(E) < \infty$。则
$$ \int_E |f|^q \, d\mu \le \frac{p}{p - q} \, \mu(E)^{1 - q/p} \, \lVert f \rVert_{p,\infty}^q . $$ {#eq:hmx-kolmogorov}
:::

证明是@exr:hmx-kolmogorov。它使用了@eq:hmx-power中$E \cap \{|f| > \alpha\}$测度的两个上界，即$\mu(E)$和$\lVert f \rVert_{p,\infty}^p \alpha^{-p}$，并在二者相等时进行切换。该常数是最佳的：当$f = |x|^{-n/p}$和$E = B_1(0)$时，两边都等于$\frac{p}{p - q} \omega_n$。

对于$f \in L^1(\mathbb{R}^n)$和$0 < q < 1$可得$\int_E (Mf)^q \, dx \le \frac{1}{1 - q} |E|^{1-q} (3^n \lVert f \rVert_1)^q$。因此$Mf$一般不可积，但由这一上界可知，每个幂$(Mf)^q$在$q < 1$情形下，可在任意有界集合上可积。第九章利用这些幂构造权重。

## 算子

设$T$是一个把$L^p(\mu)$中的函数映射到带测度$\nu$的测度空间上可测函数的算子。若存在常数$C$，使得对所有$f \in L^p(\mu)$都有$\lVert Tf \rVert_{L^q(\nu)} \le C \lVert f \rVert_{L^p(\mu)}$，则称它具有**强型**$(p, q)$；若上述不等式左边换成$\lVert Tf \rVert_{q,\infty}$后仍成立，则称它具有弱型$(p, q)$。强型$(p, q)$蕴含以同一常数成立的弱型$(p, q)$。用这些术语说，$M$以及每个$M_d^\mu$都具有强型$(p, p)$（对$1 < p \le \infty$而言）和弱型$(1, 1)$，而$M$不具有强型$(1, 1)$。

@thm:hmx-dyadic的第2部分来自弱界的精确形式，其中对$\{M_d^\mu f > \alpha\}$积分。N6只用了$p = 1$处的弱界和$p = \infty$处的平凡界，并在高度处截断$f$。第2章对任意两个指数都这样做。

::: check chk:hmx-weak-spaces
1. 求$f(x) = e^{-x}$在$(0, \infty)$上的$d_f$，并检验$p = 1$时的@eq:hmx-power。
2. 设$f = c \, 1_E$，其中$c > 0$，且$0 < \mu(E) < \infty$。比较$\lVert f \rVert_{p,\infty}$与$\lVert f \rVert_p$。
3. 函数$\frac{1}{x \, |\log x|}$在$(0, \frac12)$上是否属于弱$L^1$？它是否属于$L^1$？
:::
