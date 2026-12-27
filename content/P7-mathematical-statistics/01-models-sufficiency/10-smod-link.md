---
title: P3 中的指数族与大偏差
---

## 指数倾斜与最大熵 {#sec:smod-link-entropy link=P3}

设 $0 \in \Xi$ 且 $k = 1$。那么 $T$ 在 $P_\eta$ 下的分布，就是 $T$ 在 $P_0$ 下的分布经倾斜后得到的分布（@def:ldev-tilted）。这里 $A(\eta) - A(0)$ 是 P3 的累积量生成函数。对向量 $T$、位于 $\Xi$ 内部的点 $\eta$，以及 $\mathcal{X}$ 上任一满足 $E_Q T = \nabla A(\eta)$ 且 $\int \ln \frac{dQ}{dP_0} \, dQ$ 有限的分布 $Q$，有
$$ \int \ln \frac{dQ}{dP_0} \, dQ = \int \ln \frac{dQ}{dP_\eta} \, dQ + \langle \eta, E_Q T \rangle - A(\eta) + A(0) . $$ {#eq:smod-entropy}
右边的第一项是相对熵，所以它至少为 $0$，且仅在 $Q = P_\eta$ 时等于 $0$。在 $T$ 的均值相同的所有分布中，分布 $P_\eta$ 在相对熵意义下最接近 $P_0$。

**各样本量下的短统计量。** 从具有连续 $T$ 的指数族中取样本，无论样本量 $n$ 是多少，都存在仅含 $k$ 个分量的连续充分统计量。**Pitman-Koopman-Darmois 定理**指出，对于同一个区间上光滑的正密度，没有其他分布族具有这一性质。我们表述 Barndorff-Nielsen 与 Pedersen [@barndorffnielsenpedersen1968] 的形式。设 $k < n$，并设 $\mathcal{P}$ 的各分布具有正密度 $p_P$，且在同一个开区间 $I$ 上有连续导数。设 $T \colon I^n \to \mathbb{R}^k$ 连续，并固定 $P_0 \in \mathcal{P}$。假设对每个 $P \in \mathcal{P}$，比值 $\prod_i p_P(x_i)/p_{P_0}(x_i)$ 在每个点 $x \in I^n$ 处都是 $T(x)$ 的函数。则 $\mathcal{P}$ 是至多有 $k$ 个统计量的指数族。

有三个条件很重要。区间必须对所有分布相同：在 $(0, \theta)$ 上取均匀分布时，这个条件达到极限情形。映射 $T$ 必须连续，这就排除了 @lem:smod-one-number 的堆积。比值必须在每一个点都是 $T$ 的函数，而不能只在几乎处处成立。一道四星习题证明了 $k = 1$ 的情况。
