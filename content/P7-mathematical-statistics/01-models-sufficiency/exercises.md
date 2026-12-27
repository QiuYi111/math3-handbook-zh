---
title: 练习
---

::: exercise exr:smod-uniform-likelihood {level=1}
写出从 $(0, \theta)$ 上的均匀分布中抽取的、样本量为 $n$ 的样本的密度（$\theta > 0$）。找出一个只有一个分量的充分统计量，并画出样本 $0.5$、$2$、$1.2$ 的似然函数。
:::

::: exercise exr:smod-beta {level=1}
把 $(0, 1)$ 上的贝塔分布写成一个指数族，其密度在 $a, b > 0$ 时正比于 $x^{a-1} (1 - x)^{b-1}$。给出 $\eta$、$T$、$h$、$A$ 和 $\Xi$，并用求导的方法求出 $E \ln X$。
:::

::: exercise exr:smod-exponential-split {level=1}
设 $X_1$ 和 $X_2$ 是相互独立、速率同为 $b$ 的指数随机变量。证明：在给定 $X_1 + X_2 = s$ 时，变量 $X_1$ 在 $(0, s)$ 上服从均匀分布。怎样由和构造一对新的随机变量？
:::

::: exercise exr:smod-geometric {level=1}
几何分布在 $x = 0, 1, 2, \ldots$ 且 $0 < p < 1$ 时满足 $P(x) = p (1 - p)^x$。把它写成一个指数族，其中 $T(x) = x$。由 $A$ 求均值和方差。
:::

::: exercise exr:smod-one-to-one {level=2}
1. 设 $T$ 充分，并设 $f$ 是单射，且为可测映射，其像可测，逆映射也可测。证明 $f(T)$ 充分。
2. 证明：一个常数统计量是充分的，当且仅当模型中的所有分布律相等。
:::

::: exercise exr:smod-three-normals {level=2}
证明：在 $\theta \in \{0, 1, 2\}$ 时，来自 $N(\theta, 1)$ 的样本之和是极小充分统计量。它是完备的吗？
:::

::: exercise exr:smod-uniform-max {level=2}
证明：在 $\theta > 0$ 时，来自 $(0, \theta)$ 上均匀分布的样本的最大值是完备统计量。
:::

::: exercise exr:smod-shifted {level=2}
设样本量为 $n \ge 2$，其密度为 $b e^{-b(x - a)}$（$x > a$），其中 $a \in \mathbb{R}$ 和 $b > 0$ 未知。证明 $X_{(1)}$ 和 $\sum_i (X_i - X_{(1)})$ 相互独立。
:::

::: exercise exr:smod-bounded-only {level=2}
对 $0 < \theta < 1$，设 $P_\theta(X = -1) = \theta$，且对 $x = 0, 1, 2, \ldots$ 有 $P_\theta(X = x) = (1 - \theta)^2 \theta^x$。证明 $X$ 有界完备，但不完备。
:::

::: exercise exr:smod-space-shapes {level=3}
设 $\mu$ 是 $\mathbb{R}$ 上的勒贝格测度，且 $T(x) = x$。求函数 $h > 0$，使得 $\Xi$ 等于 $[-1, 1]$、$(-1, 1]$ 和 $\{0\}$。
:::

::: exercise exr:smod-double-exponential {level=3}
设样本来自密度 $\frac12 e^{-\lvert x - \theta \rvert}$，$\theta \in \mathbb{R}$。证明次序统计量是极小充分统计量。
:::

::: exercise exr:smod-subfamily {level=3}
在 $\{0, 1, 2, 3\}$ 上，设 $P_1 = (\frac12, \frac12, 0, 0)$、$P_2 = (\frac13, \frac23, 0, 0)$ 和 $P_3 = (0, 0, \frac12, \frac12)$。证明 $T(x) = x$ 对 $\{P_1, P_2, P_3\}$ 充分，对 $\{P_1, P_2\}$ 极小充分，但对这三个分布不是极小充分。定理 @thm:smod-minimal-ratio 的哪一个假设不成立？求一个极小充分统计量。
:::

::: exercise exr:smod-koopman {level=4 source=barndorffnielsenpedersen1968}
设 $\mathcal{P}$ 是开区间 $I$ 上具有正密度 $p_P$ 的分布族，每个密度都有连续导数，并设 $P_0 \in \mathcal{P}$。对某个 $n \ge 2$，设 $T \colon I^n \to \mathbb{R}$ 连续，使得对每个 $P$，比值 $\prod_i p_P(x_i)/p_{P_0}(x_i)$ 在每个 $x \in I^n$ 处都是 $T(x)$ 的函数。令 $q_P = \ln(p_P/p_{P_0})$。

1. 证明：开圆盘上不存在单射的连续实函数。
2. 证明：对所有的 $P, R \in \mathcal{P}$ 和 $x, y \in I$，有 $q_P'(x) \, q_R'(y) = q_P'(y) \, q_R'(x)$。
3. 由此推出 $\mathcal{P}$ 是含一个统计量的指数族。
:::

::: exercise exr:smod-fit-compute {level=2 compute=true}
用 @alg:smod-resample 生成 $100{,}000$ 组新的十个计数，它们的和为 $36$。对拟合检验求 $p$ 值，该检验在 @eq:smod-counts 中十个计数的方差较大时拒绝原假设。你会得出什么结论？
:::

::: exercise exr:smod-lean {level=2 lean=true}
对于有限的 $\mathcal{X}$，命题 $h$ 说的是 $T$ 充分。在 Lean 中证明：$T$ 的单射函数也充分。一个有用的引理名是 `Function.Injective.eq_iff`。

```lean
example {Θ X 𝒯 𝒱 : Type*} [Fintype X] [DecidableEq 𝒯] [DecidableEq 𝒱]
    (P : Θ → X → ℝ) (T : X → 𝒯) (f : 𝒯 → 𝒱) (hf : Function.Injective f)
    (h : ∃ κ : 𝒯 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with T y = T x, P θ y) * κ (T x) x) :
    ∃ κ : 𝒱 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with f (T y) = f (T x), P θ y) * κ (f (T x)) x := by
  sorry
```
:::

## 讨论

- **给同学讲课。** 用十次投掷和一副纸牌，解释充分统计量保留了哪些信息，丢掉了哪些信息。
- **讨论。** 实验室仅保存每组测量数据的均值和方差。对于哪些模型而言，信息没有丢失？又有哪些内容再也无法验证？
- **项目。** 从报纸或报告中选一张计数表。用 @alg:smod-resample 检验单一速率的泊松分布是否拟合：一次用方差作为统计量，一次用你自己设计的统计量。
