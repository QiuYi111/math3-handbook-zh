---
title: 练习
---

::: exercise exr:mconv-urn-one-two {level=1}
波利亚罐子一开始有$1$个红球和$2$个蓝球。

1. 写出$M_\infty$的密度，并求$\mathbb{E}[M_\infty]$。
2. 求 $\mathbb{P}(M_\infty > \frac12)$。
3. 求前两次抽取都是红色的概率，有两种方法：直接计算，以及按$\mathbb{E}[M_\infty^2]$计算。
:::

::: exercise exr:mconv-upcrossing-list {level=1}
计算序列$1, -1, 3, 0, 2, -2, 1, 4$中$[0, 2]$和$[-1, 3]$的上穿次数。
:::

::: exercise exr:mconv-bounded {level=1}
1. 设$(X_n)$为一个鞅，且对每个$n$有$\lvert X_n \rvert \le K$。证明$X_n \to X_\infty$几乎必然成立且在$L^1$中成立，并且$X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$。
2. 设$(X_n)$为取整数值的鞅，且$\sup_n \mathbb{E}\lvert X_n \rvert < \infty$。证明几乎必然地，每条路径从某个时刻起保持不变。
:::

::: exercise exr:mconv-urn-hit {level=2}
在从一个红球和一个蓝球开始的波利亚罐子中，设$\tau = \min\{n : M_n \ge \frac34\}$；若不存在这样的$n$，则$\tau = \infty$。

1. 证明 $\mathbb{P}(\tau < \infty) \le \frac23$。
2. 证明 $\mathbb{P}(\tau < \infty) \ge \frac14$。
:::

::: exercise exr:mconv-branching-l2 {level=2}
设$(Z_n)$是从$Z_0 = 1$出发的分支过程，其子代均值为$m > 1$，子代方差为$\sigma^2 < \infty$，且设$W_n = Z_n / m^n$。

1. 证明 $\mathbb{E}[W_{n+1}^2 \mid \mathcal{F}_n] = W_n^2 + \sigma^2 Z_n / m^{2n+2}$。
2. 推导 $\operatorname{Var}(W_n) = \sigma^2 (1 - m^{-n}) / (m (m - 1))$。
3. 证明$W_n \to W$在$L^2$中，证明$\mathbb{E}[W] = 1$，以及证明$\mathbb{P}(W > 0) > 0$。
4. 对于$p_0 = p_1 = \frac14$和$p_2 = \frac12$，求$\operatorname{Var}(W)$，并将$\operatorname{Var}(W_{30})$与种子序列$6$进行比较。
:::

::: exercise exr:mconv-double-or-nothing {level=2}
设$\xi_1, \xi_2, \ldots$独立同分布于$\mathbb{P}(\xi_k = 0) = \mathbb{P}(\xi_k = 2) = \frac12$，且$M_n = \xi_1 \cdots \xi_n$。

1. 证明$M_n \to 0$几乎必然成立，且$(M_n)$不是一致可积的。
2. 求$\rho_k$与@thm:mconv-kakutani的比值，并验证该定理。
3. 证明：满足$M_0 = 1$和$M_\infty = 0$的非负鞅绝不一致可积。
:::

::: exercise exr:mconv-dyadic-square {level=2}
设$U$在$[0, 1)$上均匀分布，$\mathcal{D}_n$是@sec:mconv-levy-upward的二进制σ代数。

1. 在区间$[j 2^{-n}, (j + 1) 2^{-n})$上求$\mathbb{E}[U^2 \mid \mathcal{D}_n]$。
2. 证明$\lvert \mathbb{E}[U^2 \mid \mathcal{D}_n] - U^2 \rvert \le 2^{1 - n}$，并将其与$U = 0.7$的表格进行核对。
:::

::: exercise exr:mconv-l2-cauchy {level=2}
设$(X_n)$为一个鞅，且满足$\sup_n \mathbb{E}[X_n^2] < \infty$。

1. 用@eq:mconv-orthogonal证明当$m, n \to \infty$时，$\mathbb{E}[(X_n - X_m)^2] \to 0$。
2. 设$\varepsilon_1, \varepsilon_2, \ldots$为相互独立的公平符号。证明$\sum_k \varepsilon_k / k$几乎必然收敛，并求其和的期望与方差。
:::

::: exercise exr:mconv-polya-general {level=3}
在一个从$r$个红球和$b$个蓝球开始的Pólya urn中，每次抽取一个球后，将该球放回，并加入$c \ge 1$个同色的新球。证明红球的比例几乎必然收敛，并求出极限的分布。
:::

::: exercise exr:mconv-levy-borel-cantelli {level=3}
设 $A_n \in \mathcal{F}_n$ 对于 $n \ge 1$，且 $p_n = \mathbb{P}(A_n \mid \mathcal{F}_{n-1})$。设 $M_n = \sum_{k \le n} (1_{A_k} - p_k)$。

1. 证明$(M_n)$是一个鞅。
2. 固定 $K > 0$，并设 $\tau = \min\{n : p_1 + \cdots + p_{n+1} > K\}$。证明 $\tau$ 是一个停时，并且 $M_{\tau \wedge n} \ge -K$。
3. 推导可知，在事件$\{\sum_n p_n < \infty\}$上，几乎必然只有有限个$A_n$发生。
:::

::: exercise exr:mconv-tail-zero-one {level=3}
设$X_1, X_2, \ldots$独立同分布于$\mathbb{P}(X_1 = 1) = \mathbb{P}(X_1 = -1) = \frac12$，且$S_n = X_1 + \cdots + X_n$。

1. 证明 $A = \{S_n = 0 \text{ for infinitely many } n\}$ 不是尾事件。
2. 证明$A$是可交换的，因此$\mathbb{P}(A)$等于$0$或$1$。
3. 使用@thm:mconv-doob和@prop:mart-stopped证明$\mathbb{P}(A) = 1$。
:::

::: exercise exr:mconv-doob1953 {level=4 source=doob1953}
杜布的著作（1953 年）给出了以全体整数为指标的鞅的收敛定理。

1. 求他关于$n \to \infty$时收敛的条件，并与@thm:mconv-doob比较。
2. 找出他证明的$n \to -\infty$，并将其与@thm:mconv-backward对应起来。
3. 他如何运用这些关于给定递增和递减σ-代数的条件期望的定理，并与@thm:mconv-levy-upward进行比较。
:::

::: exercise exr:mconv-kakutani1948 {level=4 source=kakutani1948}
角谷的论文（1948 年）使用了两个分布的积分$\rho(\mu, \nu) = \int \sqrt{d\mu \, d\nu}$。

1. 对于$\nu = g \mu$，证明$\int (\sqrt{g} - 1)^2 \, d\mu = 2 (1 - \rho)$。
2. 证明$\prod_k \rho_k > 0$当且仅当$\sum_k (1 - \rho_k) < \infty$，对于$\rho_k \in (0, 1]$。
3. 找出论文中二分法的形式，并与@prop:mconv-kakutani-measures进行比较。
:::

::: exercise exr:mconv-ks-compute {level=2 compute=true}
使用`PolyaLimits`和`KSBeta`中的`examples/P3/mconv`。

1. 求$M_{1000}$在$(1, 1)$出发的$10^5$个罐子中的分布的柯尔莫哥洛夫距离，与均匀分布比较，初始条件为$1$到$5$。
2. 对于从$(1, 2)$出发的罐子，把它到$\beta_{1,2}$的距离与到均匀分布的距离作比较。精确求出后一个距离。
3. 当罐子在$10$次抽取后停下，而不是在$1000$次后停下时，到$\beta_{1,1}$的距离如何变化？
:::

::: exercise exr:mconv-lean-convergence {level=2 lean=true}
Mathlib 把@thm:mconv-doob作为`MeasureTheory.Submartingale.ae_tendsto_limitProcess`证明。它的条件是`⨆ n, eLpNorm (f n) 1 μ < ∞`，即在`ℝ≥0∞`中对$L^1$范数的上界；其极限是`limitProcess`。证明：若一个鞅的$L^1$范数至多为$R$，则它几乎必然收敛。

```lean
open MeasureTheory Filter Topology
open scoped ENNReal NNReal

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} (hX : Martingale X 𝒢 μ) (R : ℝ≥0)
    (hbdd : ∀ n, eLpNorm (X n) 1 μ ≤ R) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => X n ω) atTop (𝓝 c) := by
  sorry
```
:::
