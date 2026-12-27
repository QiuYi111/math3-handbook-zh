---
title: 和
---

$n$个范数为 1 的相同变量之和，其范数为$n$。均值为 0 的独立变量相互抵消，其和的范数只有$\sqrt{n}$这一量级。

## 和的范数

::: proposition prop:sgv-sum (独立和的范数) {lean="none: Mathlib has no Orlicz norm"}
设$X_1, \ldots, X_n$为均值为0的独立子高斯变量。则
$$ \Big\lVert \sum_{i=1}^n X_i \Big\rVert_{\psi_2}^2 \le \frac{16}{3} \sum_{i=1}^n \lVert X_i \rVert_{\psi_2}^2 . $$
:::

::: proof
设$K_i = \lVert X_i \rVert_{\psi_2}$，$V = \sum_i K_i^2$，$S = \sum_i X_i$。可以去掉满足$K_i = 0$的变量。$S$的矩生成函数是$n$个函数$\mathbb{E}[e^{\lambda X_i}]$（@thm:mgf-sum-independent）的乘积。由@thm:sgv-equivalence，(3) 给出 (4)，所以
$$ \mathbb{E}[e^{\lambda S}] = \prod_{i=1}^n \mathbb{E}[e^{\lambda X_i}] \le \prod_{i=1}^n e^{K_i^2\lambda^2} = e^{V\lambda^2} \qquad \text{for all } \lambda \in \mathbb{R} . $$ {#eq:sgv-sum-mgf}
这是关于$S$的陈述（4），常数为$\sqrt{V}$。同一定理也给出关于$S$的陈述（3），常数为$\frac{4}{\sqrt{3}}\sqrt{V}$。
:::

所以范数的平方相加，就像方差相加一样。因子$\frac{16}{3}$只出现一次，不会在每增加一项时再出现。

## 一个和的尾部

::: theorem thm:sgv-hoeffding (子高斯和的 Hoeffding 不等式)
设$X_1, \ldots, X_n$独立，均值为 0，且$\lVert X_i \rVert_{\psi_2} \le K_i$，其中$\sum_i K_i^2 > 0$。那么对每个$t \ge 0$
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{t^2}{4\sum_i K_i^2}\Big) , \qquad \mathbb{P}\Big(\Big|\sum_{i=1}^n X_i\Big| \ge t\Big) \le 2\exp\Big(-\frac{t^2}{4\sum_i K_i^2}\Big) . $$
如果所有$K_i \le K$，那么对每个满足$a \ne 0$的向量$a \in \mathbb{R}^n$
$$ \mathbb{P}\Big(\Big|\sum_{i=1}^n a_iX_i\Big| \ge t\Big) \le 2\exp\Big(-\frac{t^2}{4K^2|a|^2}\Big) . $$ {#eq:sgv-hoeffding-weights}
:::

::: proof
设$V = \sum_i K_i^2$。由切尔诺夫界和@eq:sgv-sum-mgf，对每个$\lambda \ge 0$都有$\mathbb{P}(S \ge t) \le e^{V\lambda^2 - \lambda t}$。指数在$\lambda = t/(2V)$处最小，此时等于$-t^2/(4V)$。变量$-X_i$满足同样的假设，两个尾部相加得到第二个界。对于第三个界，$a_iX_i$的均值为 0，范数至多为$|a_i|K$，且$\sum_i a_i^2K^2 = K^2|a|^2$。
:::

常数有多好？对于@sec:sgv-opening中的硬币，$2H - 1000$是 1000 个随机符号之和，其中$K^2 = 1/\log 2$。对$\mathbb{P}(2H - 1000 \ge 200)$的界是$e^{-10\log 2} = 2^{-10} \approx 9.8 \cdot 10^{-4}$。与 P1 中的指数 20 相比，这个指数缩小了因子$\frac{2}{\log 2} \approx 2.9$。

对于随机符号$\mathbb{E}[e^{\lambda\varepsilon_1}] = \cosh\lambda \le e^{\lambda^2/2}$，因为在指数级数中有$(2k)! \ge 2^k\,k!$。所以 (4) 对$K^2 = \frac{1}{2}$成立，并且证明给出了最佳指数：
$$ \mathbb{P}\Big(\Big|\sum_i a_i\varepsilon_i\Big| \ge t\Big) \le 2e^{-t^2/(2|a|^2)} , \qquad \Big\lVert \sum_i a_i\varepsilon_i \Big\rVert_{\psi_2} \le \sqrt{\tfrac{8}{3}}\,|a| . $$ {#eq:sgv-signs}
这里$\sqrt{8/3}$不能再小。设$a = (1, \ldots, 1)/\sqrt{n}$，这些和依分布收敛到标准高斯变量$g$。设$s$是它们所有范数的一个上界。对每个$m$，函数$x \mapsto \min(e^{x^2/s^2}, m)$有界且连续，且对每个和，其均值至多为 2，因此对$g$也是至多为 2。令$m \to \infty$。则$\mathbb{E}\exp(g^2/s^2) \le 2$，所以$s \ge \sqrt{8/3}$。

## 和的矩

对于均值为 0 的高斯变量，所有范数$\lVert \cdot \rVert_{L^p}$是可比的。对于均值为 0、方差为 1、子高斯范数至多为$K$的独立变量之和$\sum_i a_iX_i$，也是如此，且与项数和系数的选择无关。

::: theorem thm:sgv-khinchin (子高斯和的 Khinchin 不等式) {lean="none: not in Mathlib"}
设$X_1, \ldots, X_n$独立，满足$\mathbb{E}[X_i] = 0$、$\mathbb{E}[X_i^2] = 1$和$\lVert X_i \rVert_{\psi_2} \le K$。设$a \in \mathbb{R}^n$和$S = \sum_i a_iX_i$。则
$$ |a| \le \lVert S \rVert_{L^p} \le 2K\sqrt{p}\,|a| \quad (p \ge 2) , \qquad (4K)^{2 - 4/p}\,|a| \le \lVert S \rVert_{L^p} \le |a| \quad (0 < p < 2) . $$
:::

我们称其为**子高斯和的 Khinchin 不等式**。对于$p \ge 2$，下界无需证明，上界来自@thm:sgv-hoeffding的尾部。对于$p < 2$，上界无需证明。对于下界，必须排除$S$大多数时候接近 0 的情形。原因是$S$的四阶矩并不比二阶矩的平方大很多。

::: proof
因为$X_i$独立，均值为 0，方差为 1，所以$\mathbb{E}[S^2] = \sum_i a_i^2 = |a|^2$。由詹森不等式，范数$\lVert S \rVert_{L^p}$随$p$增大。这给出了$p \ge 2$的下界和$p < 2$的上界。

设$p \ge 2$和$a \ne 0$。由@eq:sgv-hoeffding-weights，@thm:sgv-equivalence的陈述 (1) 对$S$成立，常数为$2K|a|$。对于$p \ge 2$，从 (1) 到 (2) 的一步的常数为 1。所以$\lVert S \rVert_{L^p} \le 2K\sqrt{p}\,|a|$。

设$0 < p < 2$和$a \ne 0$。选取满足$\frac{1}{2} = \frac{\theta}{p} + \frac{1 - \theta}{4}$的$\theta \in (0, 1)$，即$\theta = \frac{p}{4 - p}$。对$S^2 = |S|^{2\theta}\,|S|^{2(1 - \theta)}$使用霍尔德不等式（@thm:lsp-holder），指数为$\frac{p}{2\theta}$和$\frac{4}{2(1 - \theta)}$，它们的倒数之和为 1，得到
$$ |a| = \lVert S \rVert_{L^2} \le \lVert S \rVert_{L^p}^\theta\,\lVert S \rVert_{L^4}^{1 - \theta} \le \lVert S \rVert_{L^p}^\theta\,(4K|a|)^{1 - \theta} . $$
最后一步中，我们使用了第一部分中取$p = 4$的情形。解出$\lVert S \rVert_{L^p}$。由于$\frac{1 - \theta}{\theta} = \frac{4}{p} - 2$，所以得到$\lVert S \rVert_{L^p} \ge (4K)^{-(4/p - 2)}\,|a|$。
:::

下界常数依赖于$K$和$p$，但与$n$或$a$无关。对$K$的依赖无法避免（@exr:sgv-khinchin-l1）。对于随机符号和$p = 1$，最佳常数是$1/\sqrt{2}$，@exr:sgv-best-constant证明了这一点。

@fig:sgv-sums展示了矩的增长情况。当随机符号数量很大时，$L^p$范数接近高斯变量的范数，后者接近$\sqrt{p/e}$。

::: figure fig:sgv-sums {fig=p8-sgv-sums width=0.8}
对由$n$个随机符号构成的、自变量为$\sqrt{p}$的和$S_n$，其范数$\lVert S_n \rVert_{L^p}/\sqrt{n}$，分别对应$n = 10$（下点）和$n = 100$（上点）。实线是标准高斯变量$g$的$\lVert g \rVert_{L^p}$。虚线是$\sqrt{p}$，即定理中的阶。
:::

::: check chk:sgv-sums
1. 设$g_1, \ldots, g_n$独立标准高斯变量。将$\lVert \sum_i g_i \rVert_{\psi_2}$与@prop:sgv-sum的界比较。这个界比实际值大多少倍？
2. 给出两个均值为 0 的依赖变量，使得当$\frac{16}{3}$处为 1 时，不等式不成立。
:::
