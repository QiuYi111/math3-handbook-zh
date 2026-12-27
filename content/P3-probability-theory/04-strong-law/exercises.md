---
title: 练习
---

::: exercise exr:slaw-two-variances {level=1}
设$\varepsilon_k$为公平符号，$S_n = \sum_{k \le n} \varepsilon_k / k$，$T_n = \sum_{k \le n} \varepsilon_k / \sqrt{k}$。

1. 计算 $\operatorname{Var}(S_n)$ 和 $\operatorname{Var}(T_n)$，并求出它们在 $n = 100$ 处的值。
2. 当$n \to \infty$时，两个方差的极限是什么？将答案与@fig:slaw-opening的两个子图联系起来。
:::

::: exercise exr:slaw-maximal-five {level=1}
取$n = 5$个公平符号，记其部分和为$S_1, \ldots, S_5$。

1. 一步步追踪所有路径，精确求出$\mathbb{P}(\max_{k \le 5} |S_k| \ge 2)$和$\mathbb{P}(\max_{k \le 5} |S_k| \ge 3)$。
2. 将它们与@thm:slaw-maximal中的界比较。对两者中的哪一个，这个界有用？
:::

::: exercise exr:slaw-power-06 {level=1}
$\sum_n \varepsilon_n / n^{0.6}$几乎必然收敛吗？$\sum_n \varepsilon_n / n^{0.4}$呢？用本章的哪个结果可以判断？
:::

::: exercise exr:slaw-uniform-power {level=2}
设$X_n$相互独立，且对某个数$a > 0$，都在$[-n^{-a}, n^{-a}]$上均匀分布。对哪些$a$，$\sum_n X_n$几乎必然收敛？用@thm:slaw-three-series证明两个方向。
:::

::: exercise exr:slaw-biased-signs {level=2}
设$a > 0$，$b > 0$。设$X_n$相互独立，以概率$\frac12 (1 + n^{-b})$取$X_n = n^{-a}$，否则取$X_n = -n^{-a}$。

1. 计算$\mathbb{E}[X_n]$和$\operatorname{Var}(X_n)$。
2. 证明$\sum_n X_n$几乎必然收敛当且仅当$a > \frac12$和$a + b > 1$成立。
3. 取 $a = 0.6$。对于哪些 $b$，该级数收敛？
:::

::: exercise exr:slaw-kronecker-weights {level=2}
1. 设$x_n$为实数，且$\sum_n x_n / n$收敛。证明$\frac1n \sum_{k \le n} x_k \to 0$，使用@lem:slaw-kronecker与$b_n = n$。
2. 说明逆命题不成立：对于$x_n = 1 / \log(n + 1)$，平均值趋近于$0$，但$\sum_n x_n / n$发散。
3. 设对所有$n$都有$b_n = 1$，使得$b_n$不趋于$\infty$。求数列$x_n$，使$\sum_n x_n / b_n$收敛，但$\frac{1}{b_n} \sum_{k \le n} x_k \not\to 0$。在@lem:slaw-kronecker的证明中，哪里用到了$b_n \to \infty$？
:::

::: exercise exr:slaw-renewal-exponential {level=2}
设@prop:slaw-renewal的寿命$T_k$服从均值为$1$的指数分布。

1. 证明$\mathbb{P}(N_t \ge n) = \mathbb{P}(T_1 + \cdots + T_n \le t)$，并证明$N_t$服从均值为$t$的泊松分布。
2. 计算$\mathbb{E}[N_t / t]$和$\operatorname{Var}(N_t / t)$，并将离散程度与@ex:slaw-renewal-gamma中在$t = 10^2, \ldots, 10^5$处的比率$0.8000$、$0.9460$、$0.9812$和$0.9979$比较。
3. 证明：当寿命独立同分布、取正值且均值无穷时，$N_t / t \to 0$几乎必然成立。
:::

::: exercise exr:slaw-not-necessary {level=2}
设$X_n$相互独立，$X_n = n^2$和$X_n = -n^2$各自以概率$1/(2n^2)$出现，其余情况取$X_n = 0$。

1. 证明 $\mathbb{E}[X_n] = 0$ 和 $\sum_n \operatorname{Var}(X_n) / n^2 = \infty$。
2. 证明$S_n / n \to 0$几乎必然成立。所以@thm:slaw-kolmogorov中的条件并非必要。
:::

::: exercise exr:slaw-cauchy-median {level=2}
设$X_1, X_2, \ldots$为独立同分布的标准柯西变量，设$M_n$为$X_1, \ldots, X_n$的中位数。因此至少有一半的值不超过$M_n$，至少有一半的值不小于$M_n$。

1. 设 $\varepsilon > 0$。使用指示函数的强律 $\mathbf{1}\{X_k \le \varepsilon\}$，证明对所有充分大的 $n$，几乎必然有 $M_n \le \varepsilon$。
2. 因此$M_n \to 0$几乎必然成立。你在$0$附近用到了柯西分布的什么性质？
:::

::: exercise exr:slaw-st-petersburg {level=2}
在圣彼得堡游戏中，对$k = 1, 2, \ldots$，$X$以概率$2^{-k}$取值$2^k$。

1. 证明 $\mathbb{E}[\min(X, 2^m)] = m + 1$。
2. 由@prop:slaw-infinite-mean的证明可得，对每个$m$，$\liminf_n S_n / n \ge m + 1$几乎必然成立。
3. 一位玩家每局支付固定费用$f$。证明无论费用是多少，该玩家的净收益几乎必然趋近于$\infty$。
:::

::: exercise exr:slaw-hajek-renyi {level=3}
设$X_1, X_2, \ldots$相互独立，均值为$0$，方差有限，且$c_1 \ge c_2 \ge \cdots > 0$。

1. 证明阿耶克和雷尼的不等式：对$\lambda > 0$和$m \le n$，
$$ \mathbb{P}\Big( \max_{m \le k \le n} c_k |S_k| \ge \lambda \Big) \le \frac{1}{\lambda^2} \Big( c_m^2 \sum_{k \le m} \operatorname{Var}(X_k) + \sum_{m < k \le n} c_k^2 \operatorname{Var}(X_k) \Big) . $$
如@thm:slaw-maximal的证明那样，使用满足$c_\tau |S_\tau| \ge \lambda$的首次时间$\tau$，并用到和$\sum_k (c_k^2 - c_{k+1}^2) S_k^2$。
2. 对于$c_k = 1$，证明由此得到@thm:slaw-maximal。
3. 对于$c_k = 1/k$，推导@thm:slaw-kolmogorov而不需@lem:slaw-kronecker。
:::

::: exercise exr:slaw-levy-equivalence {level=3}
设$X_1, X_2, \ldots$相互独立且对称。假设$S_n$依概率收敛。

1. 对每一个$\varepsilon > 0$，都存在一个$m$，使得对所有$n > m$都有$\mathbb{P}(|S_n - S_m| \ge \varepsilon) \le \varepsilon$。
2. 对各项$X_{m+1}, \ldots, X_n$使用@prop:slaw-levy-inequality，证明$\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \varepsilon) \le 2 \varepsilon$。
3. 可得$S_n$几乎必然收敛。这是莱维定理，该定理无需对称性即可成立。
:::

::: exercise exr:slaw-marcinkiewicz {level=3}
设$X_1, X_2, \ldots$独立同分布，均值为$0$，且对某个数$1 < p < 2$有$\mathbb{E}[|X_1|^p] < \infty$。证明马尔钦凯维奇-齐格蒙德强律：$S_n / n^{1/p} \to 0$几乎必然成立。仿照@prop:slaw-iid-truncation的证明，取截断$Y_n = X_n \mathbf{1}\{|X_n| \le n^{1/p}\}$，对$b_n = n^{1/p}$使用@lem:slaw-kronecker。你在哪里用到了$p > 1$和$p < 2$？
:::

::: exercise exr:slaw-glivenko-free {level=3}
设$F$为一个连续分布函数，$U_1, U_2, \ldots$是来自$(0, 1)$上的独立同分布的均匀随机变量。

1. 使用分位数变换（@prop:pspace-quantile-sample）证明$X_k = F^{-1}(U_k)$的分布函数为$F$，且$X_k \le x$当且仅当$U_k \le F(x)$。
2. 证明$D_n$对于$X_k$和$F$等于$D_n$对于$U_k$和均匀分布，因此$D_n$的分布不依赖于$F$。
3. 由均匀分布的情形证明连续$F$的@prop:slaw-glivenko-cantelli，并用网格$x_j = j/m$证明均匀分布的情形。
:::

::: exercise exr:slaw-kolmogorov-1928 {level=4 source=kolmogorov1928}
柯尔莫哥洛夫1928年的论文《关于由随机独立量决定的和》证明了最大不等式和三系列定理。阅读该论文，并用本章的语言表述其中的两个不等式和三系列定理。它们对应本章的哪些结论？然后证明：他1930年笔记中的条件$\sum_n \operatorname{Var}(X_n) / n^2 < \infty$（@thm:slaw-kolmogorov）结合@thm:slaw-variance-series和@lem:slaw-kronecker可推出强律。
:::

::: exercise exr:slaw-khinchin-1924 {level=4 source=khinchin1924}
辛钦1924年的论文《关于概率论的一个定理》证明了伯努利试验的迭代对数律。阅读该论文，并陈述其对公平符号序列的结果，如@prop:slaw-lil所示。沿用文中沿时刻$n_k = \lfloor \theta^k \rfloor$对二项分布尾概率的处理方法（$\theta > 1$），证明公平符号情形的上半部分：对每个$\varepsilon > 0$，几乎必然对所有充分大的$n$有$S_n \le (1 + \varepsilon) \sqrt{2 n \log \log n}$。对$n_k$与$n_{k+1}$之间的时刻，使用@thm:slaw-maximal或@prop:slaw-levy-inequality，以及界$\mathbb{P}(S_n \ge x) \le e^{-x^2 / (2n)}$。
:::

::: exercise exr:slaw-table-compute {level=2 compute=true}
设$X_n$相互独立，以概率$q_n = 1/(2n^2)$有$X_n = n$，否则以条件概率$\frac12 + \frac14 n^{-b}$和$\frac12 - \frac14 n^{-b}$分别取$X_n = n^{-0.6}$或$X_n = -n^{-0.6}$。这是`examples/P3/series`中的`TableLaw(b)`。

1. 使用`ThreeSeries`，取级别$c = 1$，对$b = 0.5$和$b = 0.3$分别将第一、第二个级数计算到$N = 10^3$和$N = 10^6$。
2. 求第一个级数的精确极限，并判断每个$b$对应的级数是否收敛。用积分估计第二个级数在$N$之后的余项。
3. 使用`SeriesPath`，取种子$14$、$15$和$16$，计算在$n = 10, 10^2, \ldots, 10^6$处的部分和。这些路径与@thm:slaw-three-series的判断一致吗？用第二个级数解释$b = 0.3$时的增长。
:::

::: exercise exr:slaw-lean {level=2 lean=true}
在 Mathlib 中，`strong_law_ae`是两两独立、同分布、可积随机变量的强大数律。证明二阶矩有限的独立同分布序列的平方$X_n^2$的强律。用`iIndepFun.comp`和`iIndepFun.indepFun`得到平方的两两独立性，用`IdentDistrib.comp`得到它们的共同分布。

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} {m : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hint : Integrable (fun ω ↦ X 0 ω ^ 2) μ)
    (hindep : iIndepFun X μ) (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) :
    ∀ᵐ ω ∂μ, Tendsto (fun n : ℕ ↦ (n : ℝ)⁻¹ • ∑ i ∈ range n, X i ω ^ 2) atTop
      (𝓝 μ[fun ω ↦ X 0 ω ^ 2]) := by
  sorry
```
:::
