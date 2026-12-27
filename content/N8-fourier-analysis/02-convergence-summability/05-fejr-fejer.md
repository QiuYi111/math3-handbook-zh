---
title: 费耶尔定理
---

::: definition def:fejr-cesaro-mean (Cesàro 平均值)
设$\sum_{n \ge 0} a_n$是复数项级数，其部分和为$s_N = a_0 + \dots + a_N$。它的$N$阶**Cesàro平均**是
$$ \sigma_N = \frac{s_0 + s_1 + \dots + s_N}{N + 1} . $$
如果$\sigma_N \to s$，那么该级数Cesàro收敛到$s$。对于圆周上可积函数$f$，其傅里叶级数的Cesàro平均是$\sigma_N f = \frac{1}{N + 1} \sum_{k=0}^{N} S_k f$，即$f$的Fejér平均。
:::

::: lean def:fejr-cesaro-mean
:::

如果$s_N \to s$，那么$\sigma_N \to s$。给定$\varepsilon > 0$，选取$K$，使得当$k > K$时$|s_k - s| < \varepsilon$。于是
$$ |\sigma_N - s| \le \frac{1}{N + 1} \sum_{k=0}^{K} |s_k - s| + \varepsilon , $$
第一项趋于$0$。逆命题不成立（@exr:fejr-grandi）。

## 费耶尔核

::: definition def:fejr-fejer-kernel (Fejér核)
对$N \ge 0$，**Fejér核**为
$$ F_N(t) = \frac{D_0(t) + D_1(t) + \dots + D_N(t)}{N + 1} . $$
:::

::: lean def:fejr-fejer-kernel
:::

::: proposition prop:fejr-fejer-formula (费耶尔核) {lean="none: Mathlib has no Fejér kernel"}
设 $N \ge 0$。

1. 对圆周上每个可积函数$f$，有$\sigma_N f = F_N * f$。
2. $F_N(t) = \sum_{n=-N}^{N} \big( 1 - \frac{|n|}{N + 1} \big) e^{int}$.
3. 当$t \notin 2\pi\mathbb{Z}$时，$F_N(t) = \dfrac{1}{N + 1} \, \dfrac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t / 2)}$，且$F_N(0) = N + 1$。
4. 对$0 < |t| \le \pi$，有$F_N \ge 0$，$\frac{1}{2\pi} \int_{-\pi}^{\pi} F_N = 1$和$F_N(t) \le \min \big( N + 1, \frac{\pi^2}{(N + 1) t^2} \big)$。
:::

::: proof
第1部分由$S_k f = D_k * f$和卷积的线性性得出。

第2部分。项$e^{int}$恰好当$k \ge |n|$时才出现在$D_k$中，即出现在指标$k = 0, \dots, N$中的$N + 1 - |n|$个指标处。除以$N + 1$。

第3部分。正弦的积化和差公式给出$2 \sin \frac{t}{2} \sin \big( (k + \frac12) t \big) = \cos kt - \cos (k + 1) t$。对$k = 0, \dots, N$求和，右边逐项相消，得$1 - \cos (N + 1) t = 2 \sin^2 \frac{(N + 1) t}{2}$。除以$2 \sin^2 \frac{t}{2}$：
$$ \sum_{k=0}^{N} D_k(t) = \sum_{k=0}^{N} \frac{\sin \big( (k + \frac12) t \big)}{\sin \frac{t}{2}} = \frac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t/2)} . $$
在$t = 0$处，第2部分给出$\sum_n \big( 1 - \frac{|n|}{N + 1} \big) = (2N + 1) - \frac{N (N + 1)}{N + 1} = N + 1$。

第四部分。第三部分给出$F_N \ge 0$，平均值是第二部分中$e^{i0t}$的系数，即$1$。由第二部分及三角不等式可知$F_N(t) \le F_N(0) = N + 1$。由第三部分可知，分子中为$\sin^2 \le 1$，且对$|t| \le \pi$有$|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$，从而得到第二个上界。
:::

@fig:fejr-fejer比较两个核函数。

::: figure fig:fejr-fejer {fig=n8-fejr-fejer width=0.95}
Dirichlet核$D_N$（细）和Fejér核$F_N$（粗）对应于（a）$N = 5$和（b）$N = 10$。峰值为$2N + 1$和$N + 1$。Fejér核为正，在远离$0$的区域其值很小。
:::

## 定理

::: theorem thm:fejr-fejer (费耶尔定理) {lean="none: Mathlib has no Fejér kernel and no Cesàro means of Fourier series"}
设$f$在圆上可积。

1. 若$f$连续，则$\sigma_N f \to f$在圆上一致成立。
2. 若$f \in L^p(\mathbb{T})$与$1 \le p < \infty$，则$\lVert \sigma_N f - f \rVert_p \to 0$。
3. 如果$f$有界且在$\theta$处有单侧极限，则$\sigma_N f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$。
:::

::: proof
费耶核是良好的核。性质1和性质2中，@def:fejr-good-kernel成立，以$A = 1$代替，由@prop:fejr-fejer-formula的第4部分可知。对于性质3，令$\delta \in (0, \pi)$。在$\delta \le |t| \le \pi$上，由第3部分得$F_N(t) \le \frac{1}{(N + 1) \sin^2 (\delta/2)}$，所以
$$ \int_{\delta \le |t| \le \pi} F_N(t) \, dt \le \frac{2\pi}{(N + 1) \sin^2 (\delta / 2)} \to 0 . $$
每一个$F_N$都是偶数。@thm:fejr-good-kernel的第2、3和4部分分别对应第1、2和3部分。
:::

这是**费耶尔定理**[@fejer1900]。不同于第2.3节的那些判别法，它只需要连续性这一条件。它有三个推论。

首先，三角多项式在$C(\mathbb{T})$中是稠密的，因为由@prop:fejr-fejer-formula的第2部分可知。
$$ \sigma_N f(\theta) = \sum_{n=-N}^{N} \Big( 1 - \frac{|n|}{N + 1} \Big) \hat f(n) e^{in\theta} $$ {#eq:fejr-fejer-mean}
是次数不超过$N$的三角多项式，当$f$为实数时是实数。这是在N3第14.5和14.8节中承诺的@cor:sw-trigonometric的构造性证明，来源于Stone-Weierstrass定理。

其次，一个函数由其系数决定。若$f \in L^1(\mathbb{T})$和$\hat f(n) = 0$对每一个$n$成立，则$\sigma_N f = 0$对每一个$N$成立，且第2部分结合$p = 1$得到$\lVert f \rVert_1 = 0$，因此$f = 0$几乎处处成立。

第三，如果$f$在$\theta$处有界且连续，且级数在$\theta$处收敛，则其和为$f(\theta)$，因为Cesàro平均值由@thm:fejr-good-kernel的第一部分可知趋近于$f(\theta)$。

::: remark rem:fejr-two-proofs (费耶尔定理的两个证明)
N7 第5.2节用 Banach-Steinhaus 定理证明了第1部分。$C(\mathbb{T})$上的映射$\sigma_N$的范数为$1$，因为$F_N \ge 0$的均值为$1$，且对三角多项式$P$，由@eq:fejr-fejer-mean可知$\sigma_N P \to P$。由于这些三角多项式稠密，由@thm:omap-banach-steinhaus可得$\sigma_N f \to f$。那个证明需要 N3 中给出的稠密性；这里的证明则给出了稠密性。这个直接证明还给出了点态收敛（在$L^p$中）以及收敛速度（@exr:fejr-rate）。
:::

## 勒贝格点

由@prop:fejr-fejer-formula的第4部分可知，$F_N$至多为$N + 1$，且衰减如$t^{-2}$，即N6中核函数的形状。将$f$从$[-\pi, \pi)$延拓为在$\mathbb{R}$上的周期函数，该函数局部可积；点$\theta$是$f$的勒贝格点，当且仅当它在此延拓意义下满足@def:ldiff-lebesgue-point。

::: corollary cor:fejr-lebesgue-points (勒贝格点上的收敛) {lean="none: Mathlib has Lebesgue points but no Fejér means of Fourier series"}
设 $f \in L^1(\mathbb{T})$。在每一个勒贝格点 $\theta$ 处关于 $f$，有 $\sigma_N f(\theta) \to f(\theta)$。因此 $\sigma_N f \to f$ 几乎处处成立。
:::

::: proof
设$\Phi(r) = \int_{-r}^{r} |f(\theta - t) - f(\theta)| \, dt$对$0 < r \le \pi$成立。由于$\theta$是勒贝格点，当$r \to 0$时，有$\Phi(r)/(2r) \to 0$。设$\varepsilon > 0$，并选取$\eta \in (0, \pi]$，使对$0 < r \le \eta$有$\Phi(r) \le 2 \varepsilon r$。设$N + 1 \ge 1/\eta$和$a = \frac{1}{N + 1}$，于是$a \le \eta$，并令$J \ge 0$为满足$2^J a \le \eta < 2^{J+1} a$的整数。由@prop:fejr-fejer-formula的第1部分及均值为$1$的$F_N \ge 0$，
$$ |\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) \, |f(\theta - t) - f(\theta)| \, dt . $$
将积分分成三部分。

在$|t| \le a$中使用$F_N \le N + 1 = \frac1a$。这部分最多为$\frac{1}{2\pi a} \Phi(a) \le \frac{\varepsilon}{\pi}$。

在壳层$2^j a < |t| \le 2^{j+1} a$上，对于$0 \le j < J$，使用$F_N(t) \le \frac{\pi^2}{(N + 1) t^2} \le \frac{\pi^2}{4^j a}$。这部分最多为$\frac{1}{2\pi} \frac{\pi^2}{4^j a} \Phi(2^{j+1} a) \le \frac{\pi}{2 \cdot 4^j a} \, 2 \varepsilon \, 2^{j+1} a = \frac{2\pi \varepsilon}{2^j}$。对$j$的求和最多为$4 \pi \varepsilon$。

在$2^J a < |t| \le \pi$上，我们有$|t| > \frac{\eta}{2}$，所以$F_N(t) \le \frac{4 \pi^2}{(N + 1) \eta^2}$。这部分至多为$\frac{4 \pi^2}{(N + 1) \eta^2} \big( \lVert f \rVert_1 + |f(\theta)| \big)$，当$N \to \infty$趋近于$0$时。

$\limsup_N |\sigma_N f(\theta) - f(\theta)| \le (\frac{1}{\pi} + 4\pi) \varepsilon$ 对于每一个 $\varepsilon > 0$ 成立。$f$ 的周期延拓是局部可积的，因此根据 @thm:ldiff-lebesgue-differentiation，几乎每一个点都是勒贝格点。
:::

::: remark rem:fejr-maximal (最大费耶平均值)
相同的分裂方式中，$|f|$以 N6 的最大函数的倍数界定了$\sup_N |\sigma_N f|$，因此结合@thm:ldiff-maximal-inequality，N6 的方案可无需借助勒贝格点证明该推论。
:::

::: check chk:fejr-fejer
1. 从 @prop:fejr-fejer-formula 的第 2 部分计算 $F_1(t) = 1 + \cos t$，并检查 $N = 1$ 的第 3 部分。
2. 兰兰、本和小金的$\sigma_N f$的$f(\theta) = \cos 3\theta$对于$N = 0, \dots, 4$，它们趋向于$f$的速度如何？
3. 如果$f$连续，且$\hat f(n) = \hat g(n)$对所有$n$成立，且$g$连续，为何$f = g$处处成立，而不仅几乎处处成立？
:::
