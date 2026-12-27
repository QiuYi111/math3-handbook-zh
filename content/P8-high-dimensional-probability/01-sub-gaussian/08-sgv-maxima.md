---
title: N个变量中的最大值
---

每个供应商的评分服从标准高斯分布，共1000家。评分达到3看起来很不错，但1000家独立供应商中最好的那个，平均得分是$3.24$。$N$个变量的最大值平均有多大？矩母函数能回答这个问题，而且不需要独立性。

## 最大值与矩生成函数

::: proposition prop:sgv-maximum (最大值的平均数) {lean="none: not in Mathlib"}
设$X_1, \ldots, X_N$可积，$\sigma > 0$满足：对所有$\lambda > 0$和所有$i$，都有$\mathbb{E}[e^{\lambda X_i}] \le e^{\sigma^2\lambda^2/2}$。则
$$ \mathbb{E}\Big[\max_{i \le N} X_i\Big] \le \sigma\sqrt{2\log N} . $$
如果该条件对所有$\lambda \in \mathbb{R}$都成立，那么$\mathbb{E}[\max_{i \le N}|X_i|] \le \sigma\sqrt{2\log(2N)}$也成立。
:::

证明将最大的指数项以所有项的和来界定，取对数后损失仅为 $\log N$。

::: proof
设 $Z = \max_i X_i$ 和 $\lambda > 0$。詹森不等式与 $e^{\lambda Z} \le \sum_i e^{\lambda X_i}$ 给出
$$ e^{\lambda\,\mathbb{E}[Z]} \le \mathbb{E}[e^{\lambda Z}] \le \sum_{i=1}^N \mathbb{E}[e^{\lambda X_i}] \le N e^{\sigma^2\lambda^2/2} , \qquad \text{so} \qquad \mathbb{E}[Z] \le \frac{\log N}{\lambda} + \frac{\sigma^2\lambda}{2} . $$
对于$N \ge 2$取$\lambda = \sqrt{2\log N}/\sigma$。对于$N = 1$令$\lambda \to 0$。第二个命题是第一个命题对$2N$个变量$X_1, -X_1, \ldots, X_N, -X_N$的情况。
:::

均值为0、方差至多为$\sigma^2$的高斯变量满足这个条件（见@prop:mgf-normal）。由@thm:sgv-equivalence可知，均值为0且满足$\lVert X_i \rVert_{\psi_2} \le K$的变量也满足这个条件，只需取$\sigma^2 = 2K^2$。并集界也用同样的方式控制尾部：对$t \ge 0$
$$ \mathbb{P}\Big(\max_{i \le N} X_i \ge \sigma\sqrt{2\log N} + t\Big) \le N\exp\Big(-\frac{(\sigma\sqrt{2\log N} + t)^2}{2\sigma^2}\Big) \le e^{-t^2/(2\sigma^2)} . $$ {#eq:sgv-maximum-tail}

对于独立的高斯变量，该常数是正确的。

::: proposition prop:sgv-gaussian-maximum (独立的高斯变量) {lean="none: not in Mathlib"}
设$g_1, g_2, \ldots$是相互独立的标准高斯变量。则当$N \to \infty$时，$\mathbb{E}[\max_{i \le N} g_i]/\sqrt{2\log N}$趋于1。
:::

上界是 @prop:sgv-maximum。对于下界，设 $0 < \eta < 1$ 和 $u = (1 - \eta)\sqrt{2\log N}$。$g_i$ 超过 $u$ 的平均值是 $N\,\mathbb{P}(g \ge u)$，其数量级为 $N^{1 - (1 - \eta)^2}$，至多乘以一些较小因子，且该值趋于无穷大。由独立性可知，没有任何 $g_i$ 超过 $u$ 的概率则趋于 0。@exr:sgv-gaussian-max 要求具体细节。

收敛很慢。函数`GaussianMaximum`对最大值的尾部作积分，@fig:sgv-maxima画出了结果。

| $N$ | $10$ | $100$ | $1000$ | $10^4$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\max_{i \le N} g_i]$ | $1.54$ | $2.51$ | $3.24$ | $3.85$ | $4.86$ |
| $\sqrt{2\log N}$ | $2.15$ | $3.03$ | $3.72$ | $4.29$ | $5.26$ |

::: figure fig:sgv-maxima {fig=p8-sgv-maxima width=0.8}
$N$个相互独立的标准高斯变量中最大值的平均值（点），和界$\sqrt{2\log N}$（实线）。横轴为$N$，从1到$10^6$，取对数刻度。竖条包含最大值分布的中间90%。随着$N$增大，竖条变短。
:::

## 其他尾部

有一种定义将各种尾部情况统一起来。

::: definition def:sgv-orlicz (奥尔利茨范数) {lean="none: Mathlib has no Orlicz norm"}
设$\psi : [0, \infty) \to [0, \infty)$为凸且严格递增，且满足$\psi(0) = 0$。随机变量$X$的**Orlicz范数**是
$$ \lVert X \rVert_\psi = \inf\Big\{ s > 0 : \mathbb{E}\,\psi\Big(\frac{|X|}{s}\Big) \le 1 \Big\} , $$
若不存在这样的$s$，则取值为$\infty$。
:::

当$\psi(x) = x^p$且$p \ge 1$时，它就是$\lVert X \rVert_{L^p}$。当$\psi_2(x) = e^{x^2} - 1$和$\psi_1(x) = e^x - 1$时，它分别是亚高斯范数和亚指数范数。函数$\psi$连续，且趋于无穷大，所以它在$[0, \infty)$上有反函数$\psi^{-1}$。

::: proposition prop:sgv-orlicz-maximum (最大值与奥尔利茨范数) {lean="none: Mathlib has no Orlicz norm"}
满足$\lVert X \rVert_\psi < \infty$的变量构成一个向量空间，$\lVert \cdot \rVert_\psi$是这个空间上的范数，其中几乎必然相等的变量视为同一个。如果对每个$i = 1, \ldots, N$都有$\lVert X_i \rVert_\psi \le K$，那么$\mathbb{E}[\max_{i \le N}|X_i|] \le K\,\psi^{-1}(N)$。
:::

::: proof
@prop:sgv-norm第一部分对任意凸的递增函数都成立的证明如下。对$x < 0$取$\psi(x) = 0$。则$\psi$在$\mathbb{R}$上是凸的，因为它是递增函数且$\psi(0) = 0$。由凸性，对$x \ge 1$还有$\psi(x) \ge x\,\psi(1)$。所以范数有限的变量可积，詹森不等式（@prop:lsp-jensen）可以用。只有$X = 0$的范数为0：对所有$s > 0$都有$\psi(\mathbb{E}|X|/s) \le 1$，可推出对所有$s > 0$都有$\mathbb{E}|X| \le s\,\psi^{-1}(1)$。再看最大值，取$K > 0$和$Z = \max_i|X_i|$。和@eq:sgv-attained时一样，有$\mathbb{E}\,\psi(|X_i|/K) \le 1$。因为$\psi$递增，所以$\psi(Z/K) \le \sum_i \psi(|X_i|/K)$，再由詹森不等式得到$\psi(\mathbb{E}[Z]/K) \le \mathbb{E}\,\psi(Z/K) \le N$。
:::

所以最大值的平均值至多为$KN^{1/p}$（有界的$p$阶矩情形）、$K\log(N + 1)$（指数尾部情形），以及$K\sqrt{\log(N + 1)}$（亚高斯尾部情形）。

::: example ex:sgv-disjoint (这个上界是可以达到的)
把概率空间分成$N$个事件$A_1, \ldots, A_N$，每个的概率为$\frac{1}{N}$，令$X_i = \psi^{-1}(N)\,\mathbf{1}_{A_i}$。则$\mathbb{E}\,\psi(X_i) = \frac{1}{N} \cdot N = 1$，所以$\lVert X_i \rVert_\psi = 1$。恰好有一个变量不为0，所以最大值总是等于$\psi^{-1}(N)$。
:::

::: check chk:sgv-maxima
1. 用均值为 0、方差为 4 的 500 个高斯变量的最大值的均值进行界定。你需要知道它们的协方差吗？
2. 设$X_1, \ldots, X_N$满足$\mathbb{E}[X_i^4] \le 1$。估计$\mathbb{E}[\max_i|X_i|]$，并计算$N = 10^4$时的这个界。
:::
