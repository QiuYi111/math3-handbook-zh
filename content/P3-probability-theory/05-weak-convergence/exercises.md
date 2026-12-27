---
title: 练习
---

::: exercise exr:wconv-uniform-grid {level=1}
设$X_n$在$n$个点$\{1/n, 2/n, \ldots, n/n\}$上均匀分布，设$U$在$[0, 1]$上均匀分布。

1. 计算$X_n$的分布函数$F_n$，并证明对于$0 \le x \le 1$有$|F_n(x) - x| \le 1/n$。
2. 推出当 @prop:wconv-cdf 时 $X_n \Rightarrow U$ 成立。$\mathbb{P}(X_n \in \mathbb{Q}) \to \mathbb{P}(U \in \mathbb{Q})$ 吗？用 @def:wconv-continuity-set 解释答案。
:::

::: exercise exr:wconv-dirac {level=1}
设 $x_n$ 和 $x$ 是度量空间 $S$ 中的两点。@ex:wconv-point-masses 表明 $x_n \to x$ 蕴含 $\delta_{x_n} \Rightarrow \delta_x$。证明逆命题。利用函数 $f(y) = \max(0, 1 - d(y, x)/\varepsilon)$。
:::

::: exercise exr:wconv-normal-tight {level=1}
设 $M > 0$ 和 $s_0 > 0$。证明参数满足 $|m| \le M$ 和 $0 < s \le s_0$、形如 $N(m, s^2)$ 的正态分布族是紧的：用 $M$ 和 $s_0$ 表示一个区间 $[-a, a]$，使该族中的每个分布都满足 $N(m, s^2)([-a, a]) \ge 0.99$。当 $s > 0$ 时，分布族 $N(0, s^2)$ 是否紧？
:::

::: exercise exr:wconv-closed-open {level=2}
设$\mu_n$是$(0, 1/n)$上的均匀分布。

1. 证明 $\mu_n \Rightarrow \delta_0$。
2. 找出一个闭集 $F$，使它满足 $\limsup_n \mu_n(F) < \delta_0(F)$；再找出一个开集 $G$，使它满足 $\liminf_n \mu_n(G) > \delta_0(G)$。
3. 下列集合$(-1, 1)$、$[0, 1]$、$(0, 2)$和$\{1/2\}$中，哪些是$\delta_0$的连续性集合？其中哪些满足$\mu_n(A) \to \delta_0(A)$？
:::

::: exercise exr:wconv-discontinuity-set {level=2}
设 $h : S \to S'$ 是两个度量空间之间的函数，$D_h$ 是其不连续点集。对 $k \ge 1$，设 $A_k$ 是由满足以下条件的点 $x$ 组成的集合：对每个 $\delta > 0$，都存在 $y, z$，使得 $d(x, y) < \delta$、$d(x, z) < \delta$ 且 $d'(h(y), h(z)) \ge 1/k$。

1. 证明 $D_h = \bigcup_k A_k$。
2. 证明每个 $A_k$ 都是闭集。因此 $D_h$ 是博雷尔集，即使 $h$ 不是博雷尔集。
:::

::: exercise exr:wconv-shrinking-family {level=2}
设 $\mathcal{F}$ 是分布 $N(0, 1/n)$ 组成的族，其中 $n \ge 1$。

1. 证明 $\mathcal{F}$ 是紧的。
2. 求 $\mathcal{F}$ 中各分布序列的所有弱极限。证明 $\delta_0$ 是其中一个，且它不属于 $\mathcal{F}$。
3. 推出 $\mathcal{F}$ 在弱收敛意义下相对紧，但不是闭集。
:::

::: exercise exr:wconv-wald {level=2}
设 $S_n$ 服从二项分布，参数为 $n$ 和 $p \in (0, 1)$，且令 $\hat p_n = S_n / n$。

1. 证明 $\sqrt{\hat p_n (1 - \hat p_n)} \to \sqrt{p(1-p)}$ 依概率成立。
2. 证明 $\sqrt{n} \, (\hat p_n - p) / \sqrt{\hat p_n (1 - \hat p_n)} \Rightarrow Z$，并约定分母为 $0$ 时可任意取值。
3. 设当 $p = \frac12$ 时 $Y_n = \sqrt{n} \, (\hat p_n - p)$。证明 $Y_n \Rightarrow N(0, \frac14)$，但当 $Y_n'$ 是另一个满足 $Y_n' \Rightarrow N(0, \frac14)$ 的序列时，$Y_n / Y_n'$ 不一定依分布趋于 $1$。在 @thm:wconv-slutsky 中哪一步不成立？
:::

::: exercise exr:wconv-delta-method {level=2}
设 $\sqrt{n} \, (\hat\theta_n - \theta) \Rightarrow N(0, \sigma^2)$，且 $g$ 在 $\theta$ 处可微。

1. 证明 $\hat\theta_n \to \theta$ 依概率成立。
2. 把 $g(t) - g(\theta) = (g'(\theta) + r(t))(t - \theta)$ 写成关于 $r(t) \to 0$ 的形式，其中 $t \to \theta$ 且 $r(\theta) = 0$。证明 $r(\hat\theta_n) \to 0$ 依概率成立。
3. 结合 @thm:wconv-slutsky，推出 $\sqrt{n} \, (g(\hat\theta_n) - g(\theta)) \Rightarrow N(0, g'(\theta)^2 \sigma^2)$。
4. 设独立同分布的指数变量均值为 $\theta$。求其样本均值所对应 $\sqrt{n} \, (1/\bar X_n - 1/\theta)$ 的极限分布。
:::

::: exercise exr:wconv-quantile-gap {level=2}
设 $\mu_n$ 为 $\{1/n, \ldots, n/n\}$ 上的均匀分布，$\mu$ 为 $[0, 1]$ 上的均匀分布，如 @exr:wconv-uniform-grid 中那样。计算 @prop:wconv-skorokhod-real 的分位数耦合的 $\mathbb{E}|X_n - X|$，并验证它等于 $\int |F_n(x) - F(x)| \, dx$。
:::

::: exercise exr:wconv-wasserstein {level=3}
设$F$和$G$分别为具有有限均值的分布函数。证明
$$ \int_0^1 |F^{-1}(u) - G^{-1}(u)| \, du = \int_{-\infty}^\infty |F(x) - G(x)| \, dx . $$
两边都是 $\mathbb{R} \times (0, 1)$ 中位于两条曲线之间的点 $(x, u)$ 所成集合的面积。利用 @prop:rv-quantile-switch 的交换法则，用两种方式描述这个集合，并应用托内利定理。
:::

::: exercise exr:wconv-semicontinuous {level=3}
若对每个 $t$，集合 $\{f > t\}$ 都是开集，则称函数 $f : S \to \mathbb{R}$ 是下半连续的。设 $\mu_n \Rightarrow \mu$ 是度量空间 $S$ 上的弱收敛关系。

1. 设 $f$ 下半连续且有下界。证明 $\liminf_n \int f \, d\mu_n \ge \int f \, d\mu$。利用 @thm:wconv-portmanteau 的形式（4）和 @prop:fub-tail-formula。
2. 由 @thm:wconv-portmanteau 推出形式（3），并推出不依赖 @prop:wconv-skorokhod-real 的 Fatou 不等式 @eq:wconv-fatou。
:::

::: exercise exr:wconv-helly-compact {level=3}
设 $\bar{\mathbb{R}} = [-\infty, \infty]$ 取度量 $d(x, y) = |\arctan x - \arctan y|$。它是紧度量空间。

1. 证明：每一个定义在$\bar{\mathbb{R}}$上的律的序列，都存在一个弱收敛的子序列，由@thm:wconv-prokhorov得出。
2. 用此再次证明 @thm:wconv-helly：把 $\bar{\mathbb{R}}$ 上的极限分布看作有缺陷的分布函数，损失的质点为 $\{-\infty, \infty\}$。
:::

::: exercise exr:wconv-prokhorov-real {level=3}
直接证明 @thm:wconv-prokhorov 在 $\mathbb{R}$ 上的后半部分。设 $\mathcal{F}$ 是 $\mathbb{R}$ 上的一族概率分布，使得 $\mathcal{F}$ 中的每个序列都有弱收敛子列。假设 $\mathcal{F}$ 不是紧的，选取 $\varepsilon > 0$ 和 $\mu_n \in \mathcal{F}$ 满足 $\mu_n([-n, n]) \le 1 - \varepsilon$。取一个弱收敛子列，其极限为 $\mu$，并利用 @thm:wconv-portmanteau 的形式（4）中的开集 $(-m, m)$ 推出矛盾。
:::

::: exercise exr:wconv-levy-metric {level=3}
1. 证明 Lévy 距离 @eq:wconv-levy 是 $\mathbb{R}$ 上分布函数上的度量。对于三角不等式，证明 $(F, G)$ 满足以 $\varepsilon_1$ 为参数的条件和 $(G, H)$ 满足以 $\varepsilon_2$ 为参数的条件，可推出 $(F, H)$ 满足以 $\varepsilon_1 + \varepsilon_2$ 为参数的条件。
2. 设 $\mu_n \Rightarrow \mu$ 和 $\varepsilon > 0$。选取 $F$ 的连续点 $x_0 < x_1 < \cdots < x_k$，使得 $x_i - x_{i-1} < \varepsilon$、$F(x_0) < \varepsilon$ 和 $F(x_k) > 1 - \varepsilon$ 成立。证明对所有充分大的 $n$，有 $L(F_n, F) \le 2\varepsilon$。这就完成了 @prop:wconv-metric 的第一部分。
:::

::: exercise exr:wconv-prokhorov-1956 {level=4 source=prokhorov1956}
阅读普罗霍罗夫 1956 年论文的第一章。他研究定义在完备可分度量空间上的分布，并使用 @def:wconv-levy-prokhorov 中的度量。找出他关于分布族相对紧性的条件，并与 @def:wconv-tight 和 @thm:wconv-prokhorov 比较。本章没有证明他的哪些结果？
:::

::: exercise exr:wconv-skorokhod-1956 {level=4 source=skorokhod1956}
阅读斯科罗霍德 1956 年论文的前几节。找出其表示定理的表述，并与 @thm:wconv-skorokhod 比较。他研究的轨道可以有跳跃。用自己的话解释：为什么这类轨道之间的一致距离不是一个好的度量，以及他用什么距离代替它。
:::

::: exercise exr:wconv-distance-compute {level=2 compute=true}
将 @alg:wconv-kolmogorov-distance 和 @alg:wconv-levy-distance 用于 $p = 0.1$ 的标准二项计数，与正态分布比较。

1. 对于 $n = 10$、$100$、$1000$ 和 $10^4$，计算 $K_n$ 和 $L_n$，以及乘积 $\sqrt{n} \, K_n$ 和 $\sqrt{n} \, L_n$。
2. 在 $p = 0.1$ 时，将 $K_n$ 与 @prop:berry-esseen 的 Berry–Esseen 界比较。
3. 将这些乘积与 @ex:wconv-distances 中 $p = 0.5$ 和 $p = 0.3$ 的乘积比较。它们如何依赖于 $p$？
:::

::: exercise exr:wconv-lean {level=2 lean=true}
在 Mathlib 中，拓扑空间 $\Omega$ 上的概率分布构成类型 `ProbabilityMeasure Ω`，带有弱收敛拓扑。用 `ProbabilityMeasure.limsup_measure_closed_le_of_tendsto` 证明 @thm:wconv-portmanteau 的闭集形式（3）。测度被强制转换为定义在集合上、取值于 `ℝ≥0∞` 的函数。

```lean
open MeasureTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] [TopologicalSpace Ω] [OpensMeasurableSpace Ω]
    [HasOuterApproxClosed Ω] {μ : ProbabilityMeasure Ω} {μs : ℕ → ProbabilityMeasure Ω}
    (hμ : Tendsto μs atTop (𝓝 μ)) {F : Set Ω} (hF : IsClosed F) :
    limsup (fun n ↦ (μs n : Measure Ω) F) atTop ≤ (μ : Measure Ω) F := by
  sorry
```
:::
