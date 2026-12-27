---
title: 练习
---

::: exercise exr:sgv-constant {level=1}
以概率 1，有 $X = a$。求 $\lVert X \rVert_{\psi_2}$ 和 $\lVert X \rVert_{\psi_1}$。$\lVert X - \mathbb{E}[X] \rVert_{\psi_2}$ 是什么？
:::

::: exercise exr:sgv-sixes {level=1}
掷一枚公平的骰子600次。用切比雪夫不等式、霍夫丁不等式和伯恩斯坦不等式分别估计至少出现140个六点的概率上界。精确值为$1.7 \cdot 10^{-5}$。每个界分别用到了骰子的什么性质？
:::

::: exercise exr:sgv-which {level=1}
设$X$为标准高斯变量。下列变量$X$、$X^2$和$e^X$中，哪些是子高斯变量，哪些是子指数变量？
:::

::: exercise exr:sgv-best-lambda {level=1}
在@thm:sgv-bernstein的证明中，对每个$t \ge 0$，求$V\lambda^2 - \lambda t$关于$0 \le \lambda \le \frac{1}{M}$的最小值。当$t$很大时，改用定理中较简单的指数$-\frac{t}{2M}$会损失多少？
:::

::: exercise exr:sgv-tails-moments {level=2}
@thm:sgv-equivalence中的（1）推出（2）：若$\mathbb{P}(|X| \ge t) \le 2e^{-t^2/K^2}$对所有$t \ge 0$成立，则$\lVert X \rVert_{L^p} \le K\sqrt{p}$对$p \ge 2$成立，且$\lVert X \rVert_{L^p} \le K\sqrt{2p}$对$1 \le p < 2$成立。
:::

::: exercise exr:sgv-uniform {level=2}
设$X$在$[-1, 1]$ 上服从均匀分布，并设$z = \lVert X \rVert_{\psi_2}^{-2}$。证明$\sum_{k \ge 1} \frac{z^k}{k!\,(2k + 1)} = 1$，并利用$k \le 6$的项求出$\lVert X \rVert_{\psi_2}$，保留两位正确小数。将其与所有满足$|X| \le 1$ 的变量的界进行比较。
:::

::: exercise exr:sgv-psi1-proof {level=2}
证明@prop:sgv-psi1 的其余部分：(3) 推出 (1)，(1) 推出 (2)，(2) 推出 (3)，(1) 推出 (3)，以及 (4) 推出均值为 0 且满足 (1)，所用常数如原文所述。
:::

::: exercise exr:sgv-poisson-lower {level=2}
设$X$服从泊松分布，其均值为$\mu > 0$。证明$\mathbb{P}(X \le \mu - t) \le e^{-t^2/(2\mu)}$对$0 \le t \le \mu$成立。上尾更重（@prop:sgv-poisson）。将该界与$\mathbb{P}(X \le 60)$在$\mu = 100$时的精确值$1.1 \cdot 10^{-5}$进行比较。
:::

::: exercise exr:sgv-nonnegative {level=2}
设$X_1, \ldots, X_n$相互独立且非负，满足$0 < \mathbb{E}[X_i^2] < \infty$。设$m = \sum_i \mathbb{E}[X_i]$和$B = \sum_i \mathbb{E}[X_i^2]$。证明对$t \ge 0$有$\mathbb{P}(\sum_i X_i \le m - t) \le e^{-t^2/(2B)}$。为什么上尾不存在这样的界？
:::

::: exercise exr:sgv-median-of-means {level=2}
设$X_1, \ldots, X_{km}$相互独立且同分布，具有均值$\mu$和方差$\sigma^2$，其中仅知方差为有限值。将它们分为$k$组，每组含$m$个变量，对每组求平均值，令$\hat\mu$为$k$个平均值的中位数。

1. 证明 $\mathbb{P}(|\hat\mu - \mu| > 2\sigma/\sqrt{m}) \le e^{-k/8}$。
2. 设 $0 < \delta < 1$，并设$k = \lceil 8\log\frac{1}{\delta} \rceil$ 和$n = km$。证明$|\hat\mu - \mu| \le 2\sigma\sqrt{k/n}$以至少$1 - \delta$的概率成立。将其与切比雪夫不等式对$n$个变量的普通平均值给出的界进行比较。
:::

::: exercise exr:sgv-gaussian-max {level=3}
证明 @prop:sgv-gaussian-maximum。将 $\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}e^{-(u + 1)^2/2}$用于 $u \ge 0$，并处理最大值为负的情形。
:::

::: exercise exr:sgv-khinchin-l1 {level=3}
设 $S = \sum_i a_i\varepsilon_i$ 的随机符号相互独立。

1. 证明 $\mathbb{E}[S^4] = 3|a|^4 - 2\sum_i a_i^4$，并推导出 $\mathbb{E}|S| \ge |a|/\sqrt{3}$。
2. 设$c(K)$为使$\mathbb{E}|S| \ge c(K)|a|$在@thm:sgv-khinchin中对$p = 1$成立的最大常数。用@eq:sgv-three-points证明$c(K)$随$K \to \infty$趋于0。
:::

::: exercise exr:sgv-boosting {level=3}
一个随机程序用“是”或“否”回答问题。答案正确的概率为$\frac{1}{2} + \delta$，其中$0 < \delta < \frac{1}{2}$。独立运行该程序$N$次，其中$N$为奇数，取多数答案。

1. 证明多数答案是错的概率至多为$e^{-2\delta^2N}$。设$0 < \eta < 1$。要使误差至多为$\eta$，需要运行多少次？
2. 证明多数答案正确的概率至多为$\frac{1}{2} + \delta\sqrt{N}$。因此，第1部分中的量级$\delta^{-2}$是必要的。
:::

::: exercise exr:sgv-sparse-degrees {level=3}
证明@prop:sgv-degrees的第2部分。计算度数等于$k$的顶点个数$Y$的方差，并按顶点1与顶点2之间的边将事件$D_1 = D_2 = k$分类。
:::

::: exercise exr:sgv-kearns-saul {level=3}
设$\xi$以概率$p$等于1，以概率$1 - p$等于0，其中$0 < p < 1$和$p \ne \frac{1}{2}$。证明对所有$\lambda \in \mathbb{R}$，都有$\mathbb{E}[e^{\lambda(\xi - p)}] \le e^{c(p)\lambda^2}$，其中$c(p) = \frac{1 - 2p}{4}\big/\log\frac{1 - p}{p}$，并且不存在更小的常数能满足此式。霍夫丁不等式对每个$p$都用$c = \frac{1}{8}$。当$p = 0.01$时，二项分布的尾部指数如何改善？
:::

::: exercise exr:sgv-best-constant {level=4 source=latalaoleszkiewicz1994}
设 $S = \sum_{i=1}^n a_i\varepsilon_i$，其随机符号相互独立。证明 $\mathbb{E}|S| \ge \frac{1}{\sqrt{2}}|a|$，且常数 $\frac{1}{\sqrt{2}}$ 是最优的。对于 $x \in \{-1, 1\}^n$，将 $f(x) = |\sum_i a_ix_i|$ 表示为乘积 $w_A(x) = \prod_{i \in A}x_i$ 的组合，并研究算子 $Lf(x) = \frac{1}{2}\sum_i (f(x) - f(x^{(i)}))$，其中 $x^{(i)}$ 是 $x$ 的第 $i$ 个坐标符号被改变后的结果。
:::

::: exercise exr:sgv-ratio {level=2 compute=true}
计算精确尾部$\mathbb{P}(S \ge k)$与贝内特界对服从$\operatorname{Bin}(n, p)$分布的$S$之比。取$p = 0.5, 0.1, 0.01$和$n = 100, 1000, 10000$，并对$z = 2$和$z = 4$，令$k$为至少比均值大$z$个标准差的最小整数。将比值与$\frac{1}{z\sqrt{2\pi}}$比较，并解释你看到的现象。
:::

::: exercise exr:sgv-lean-sign {level=2 lean=true}
在Lean中证明随机符号的矩母函数为$\cosh\lambda$，且它不超过$e^{\lambda^2/2}$。该分布是两个点质量之和。Mathlib已将第二个结论表述为`Real.cosh_le_exp_half_sq`。

```lean
open MeasureTheory

example (l : ℝ) :
    ∫ x, Real.exp (l * x)
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = Real.cosh l ∧ Real.cosh l ≤ Real.exp (l ^ 2 / 2) := by
  sorry
```
:::
