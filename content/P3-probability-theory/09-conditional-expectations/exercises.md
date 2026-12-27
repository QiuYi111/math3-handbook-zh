---
title: 练习
---

::: exercise exr:cexp-die {level=1}
掷一枚公平的骰子，设$X$为出现的点数，设$\mathcal{G}$由分区$\{1, 2\}, \{3, 4, 5, 6\}$生成。

1. 求$\mathbb{E}[X \mid \mathcal{G}]$和$\mathbb{E}[X^2 \mid \mathcal{G}]$。
2. 验证 $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]\big] = 3.5$。
3. 求$\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2$在每个事件上的取值。
:::

::: exercise exr:cexp-extremes {level=1}
设$X$可积。

1. 证明$\mathbb{E}[X \mid \{\emptyset, \Omega\}] = \mathbb{E}[X]$处处成立，不仅几乎必然成立。
2. 证明$\mathbb{E}[X \mid \mathcal{F}] = X$。
3. 设$\mathcal{G}$包含概率为$0$或$1$的事件。求$\mathbb{E}[X \mid \mathcal{G}]$。
:::

::: exercise exr:cexp-tower-partitions {level=1}
设$\mathcal{P}$和$\mathcal{Q}$是$\Omega$的有限划分，划分为概率为正的事件，且$\mathcal{P}$的每个单元格都包含于$\mathcal{Q}$的某个单元格中。利用@prop:cexp-partition直接证明塔式规则$\mathbb{E}\big[\mathbb{E}[X \mid \sigma(\mathcal{P})] \bigm| \sigma(\mathcal{Q})\big] = \mathbb{E}[X \mid \sigma(\mathcal{Q})]$，作为加权平均的计算。
:::

::: exercise exr:cexp-triangle {level=2}
设$(X, Y)$在三角形$\{(x, y) : 0 < y < x < 1\}$上服从均匀分布。

1. 求 $\mathbb{E}[X \mid Y]$ 和 $\mathbb{E}[Y \mid X]$。
2. 对两者都验证一下@thm:cexp-properties的第3部分。
3. 写出在$Y$给定条件下$X$的正则条件律。
:::

::: exercise exr:cexp-total-variance {level=2}
设$X \in L^2$，记$\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}\big[(X - \mathbb{E}[X \mid \mathcal{G}])^2 \bigm| \mathcal{G}\big]$。

1. 证明$\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2$。
2. 证明 $\operatorname{Var} X = \mathbb{E}\big[\operatorname{Var}(X \mid \mathcal{G})\big] + \operatorname{Var}\big(\mathbb{E}[X \mid \mathcal{G}]\big)$。
3. 用@exr:cexp-die验证一下第2部分。
:::

::: exercise exr:cexp-exchangeable {level=2}
设$X_1, X_2, \ldots$是随机偏差为@prop:cexp-random-bias的硬币的抛掷序列。

1. 求 $\mathbb{P}(X_1 = 1, X_2 = 0)$ 和 $\mathbb{P}(X_1 = 0, X_2 = 1)$。
2. 证明$(X_{\pi(1)}, \ldots, X_{\pi(n)})$对$\{1, \ldots, n\}$的每一个排列$\pi$，都有$(X_1, \ldots, X_n)$的分布。具有这种性质的序列称为可交换的。
3. 求 $\operatorname{Cov}(X_1, X_2)$ 和 $\operatorname{Var}(S_n)$。将 $\operatorname{Var}(S_n)$ 与公平硬币的方差 $n/4$ 相比较。
:::

::: exercise exr:cexp-symmetric-sum {level=2}
设$X$和$X'$相互独立且分布相同，可积。

1. 证明 $\mathbb{E}[X \mid X + X'] = \mathbb{E}[X' \mid X + X']$。
2. 推导 $\mathbb{E}[X \mid X + X'] = \frac12 (X + X')$。
3. 设$X_1, \ldots, X_n$独立同分布且可积，其和为$S_n$，求$\mathbb{E}[X_1 \mid S_n]$。
:::

::: exercise exr:cexp-ci-examples {level=2}
设$X$和$Z$为相互独立的公平硬币投掷，取值分别为$0$和$1$。

1. 证明$X$和$Z$在给定$X + Z$的条件下不是条件独立的。
2. 设 $U$ 在 $(0, 1)$ 上服从均匀分布，给定 $U$ 时，$X_1, X_2$ 是一个偏差为 $U$ 的硬币抛掷结果。解释为何 $X_1$ 和 $X_2$ 在给定 $U$ 的条件下相互条件独立，但不相互独立。
3. 可得，独立性并不蕴含条件独立性，条件独立性也不蕴含独立性。
:::

::: exercise exr:cexp-poisson-mixture {level=2}
设$Y$服从速率为$1$的指数分布，给定$Y = y$时，设$N$服从均值为$y$的泊松分布。

1. 写出核，并用@thm:cexp-disintegration求$\mathbb{P}(N = k)$。
2. 求 $\mathbb{E}[N \mid Y]$、$\mathbb{E}[N]$ 和 $\operatorname{Var} N$。
3. 求$Y$在给定$N = k$条件下的正则条件分布。
:::

::: exercise exr:cexp-self-adjoint {level=3}
设 $X, Z \in L^2$，设 $P X = \mathbb{E}[X \mid \mathcal{G}]$。

1. 证明 $\mathbb{E}[Z \, P X] = \mathbb{E}[P Z \, P X] = \mathbb{E}[P Z \, X]$。
2. 证明$P$是线性的，且$P^2 = P$、$\lVert P X \rVert_2 \le \lVert X \rVert_2$。
3. 设$\mathcal{H} \subseteq \mathcal{G}$，又设$R X = \mathbb{E}[X \mid \mathcal{H}]$。证明$P R = R P = R$在$L^2$上成立，并解释两个嵌套子空间上的塔式规则，两个子空间都在$L^2$中。
:::

::: exercise exr:cexp-gaussian-vector {level=3}
将@prop:cexp-gaussian扩展至$X$，取值于$\mathbb{R}^d$。设$(X, Y)$为位于$\mathbb{R}^{d + m}$中的高斯向量，其协方差块为$\Sigma_{XX}$、$\Sigma_{XY}$和$\Sigma_{YY}$，且$\Sigma_{YY}$可逆。

1. 证明$X - \mu_X - \Sigma_{XY} \Sigma_{YY}^{-1}(Y - \mu_Y)$与$Y$相互独立，并求其协方差矩阵。
2. 求$\mathbb{E}[X \mid Y]$，以及$X$在给定$Y$条件下的正则条件分布。
:::

::: exercise exr:cexp-kalman-steady {level=3}
在卡尔曼滤波中，设$f(p) = (p + q) r/(p + q + r)$，因此$p_k = f(p_{k-1})$。

1. 证明$f$是递增的且$0 < f'(p) < 1$对于$p \ge 0$成立。
2. 证明对任意$p_0 \ge 0$，$p_k$都收敛到$p^2 + qp - qr = 0$的正根$p_\infty$，且收敛是单调的。
3. 对于$q = 1$和$r = 4$，计算$p_\infty$以及增益的极限。
:::

::: exercise exr:cexp-markov-ci {level=3}
设$(X_n)$是定义在可数集$S$上的马尔可夫链，转移矩阵为$P$，并设$\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$。

1. 证明 $\mathbb{E}[f(X_{n+1}) \mid \mathcal{F}_n] = \sum_j P(X_n, j) f(j)$ 对有界 $f$ 成立。
2. 证明 $\mathbb{P}(X_{n+1} = j, X_{n+2} = l \mid \mathcal{F}_n) = P(X_n, j) P(j, l)$。
3. 由此可知，对$n \ge 1$，$\sigma(X_{n+1}, X_{n+2})$与$\mathcal{F}_{n-1}$在给定$\sigma(X_n)$的条件下条件独立。
:::

::: exercise exr:cexp-borel-limits {level=3}
设 $(X, Y)$ 在 $[0, 1]^2$ 上的密度为 $f(x, y) = x + y$。

1. 求$X$在给定$Y$条件下的正则条件分布，使它在$y$上连续。
2. 使用@prop:cexp-borel-kolmogorov求$\lim_{\varepsilon \to 0} \mathbb{P}(X \le \frac12 \mid \lvert Y - \frac12 \rvert < \varepsilon)$。
3. 设$Z = (Y - \frac12)/X$。证明$\{Z = 0\} = \{Y = \frac12\}$在除去一个零测集后成立，并求$\lim_{\varepsilon \to 0} \mathbb{P}(X \le \frac12 \mid \lvert Z \rvert < \varepsilon)$。说明为什么答案与第2部分不同。
:::

::: exercise exr:cexp-kolmogorov1933 {level=4 source=kolmogorov1933}
柯尔莫哥洛夫《基础概念》第五章通过尼科迪姆定理定义了在给定函数值$u$的情况下事件$\mathbf{P}_u(A)$的条件概率。

1. 阅读定义，并用本章的符号表示出来，包含$\mathbb{P}(A \mid Y)$和法则$\mathbb{P}_Y$。
2. 对每个固定的事件序列，柯尔莫哥洛夫证明了$\mathbf{P}_u$对几乎每个$u$都是可数可加的。把这一点与@ex:cexp-bad-versions比较。
3. 查找柯尔莫哥洛夫关于球体的论述，并与@prop:cexp-borel-kolmogorov进行比较。
:::

::: exercise exr:cexp-doob1953 {level=4 source=doob1953}
Doob 1953年的《随机过程》第一章给出了条件期望和条件分布。

1. Doob 用“Borel field”指σ-代数。找出他关于相对于一个 Borel field 的条件期望的定义，并与 N6、@def:radn-conditional对照。
2. Doob 也使用一种“广义的”条件期望，即在线性张量上的投影。描述它，并说明为何对于高斯向量，它与 $\mathbb{E}[X \mid Y]$ 一致，$(X, Y)$。
3. 找出 Doob 关于实值随机变量存在条件分布的证明，并与@thm:cexp-regular-exists的证明比较。
:::

::: exercise exr:cexp-binned {level=2 compute=true}
使用`BinnedRegression`中的`examples/P3/condexp`。

1. 取$100\,000$组数据对，$\rho = 0.8$，种子$2$，复现@sec:cexp-gaussian的表格，覆盖全部十个区间。
2. 将每个区间中$X$的样本方差相加。证明在$Y$落在区间$J$的条件下，$X$的方差为$1 - \rho^2 + \rho^2 \operatorname{Var}(Y \mid Y \in J)$，并用此解释为何样本方差略高于$1 - \rho^2 = 0.36$。
3. 取$\rho = -0.5$，区间宽度为$0.1$。要求在$[-1, 1]$内部的各个区间里，$X$的区间平均值的标准误差不超过$0.005$。需要多少对数据？用程序运行检验你的答案。
:::

::: exercise exr:cexp-lean-independent {level=2 lean=true}
在 Mathlib 中，`μ[X | m]`是`X`关于`m`的条件期望，取自`MeasureTheory.condExp`。定理`MeasureTheory.condExp_indep_eq`表明，当σ-代数相互独立时，它等于常数`μ[X]`。证明@prop:cexp-independent的第1部分，其中`X`是实值可测变量。`X`的σ-代数是`MeasurableSpace.comap X inferInstance`。

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} {𝒢 : MeasurableSpace Ω} [mΩ : MeasurableSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {X : Ω → ℝ} (hX : Measurable X) (h𝒢 : 𝒢 ≤ mΩ)
    (hind : Indep (MeasurableSpace.comap X inferInstance) 𝒢 μ) :
    μ[X | 𝒢] =ᵐ[μ] fun _ => μ[X] := by
  sorry
```
:::
