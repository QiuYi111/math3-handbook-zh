---
title: 练习
---

::: exercise exr:kext-coin-cylinders {level=1}
在$\{0, 1\}^{\mathbb{N}}$中，取柱集$\{\omega : (\omega(1), \ldots, \omega(n)) \in B\}$，其中$n \ge 1$，且$B \subseteq \{0, 1\}^n$。

1. 证明这些集合构成一个代数。
2. 证明$\{\omega : \omega(k) = 1 \text{ for some } k\}$是它们的可数并，但不是其中任何一个。因此，这个代数不是σ-代数。
:::

::: exercise exr:kext-coins-consistent {level=1}
对每个$t \in T$，令$p_t \in [0, 1]$。对互不相同的一组时刻$t_1, \ldots, t_k$，令$\nu_{t_1 \ldots t_k}$给点$x \in \{0, 1\}^k$赋予质量$\prod_i p_{t_i}^{x_i} (1 - p_{t_i})^{1 - x_i}$。直接验证@eq:kext-permute和@eq:kext-remove。
:::

::: exercise exr:kext-walk-positive {level=1}
对于高斯随机游走，证明 $\mathbb{P}(S_1 > 0, \, S_2 > 0) = \frac38$。利用 $(S_1, S_2 - S_1)$ 是平面上的标准正态向量，其分布在旋转下不变。
:::

::: exercise exr:kext-sup-not-measurable {level=1}
用@thm:kext-countable-coordinates证明$\{\omega \in \mathbb{R}^{[0, 1]} : \sup_t \omega(t) \le 1\}$不在$\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$中。
:::

::: exercise exr:kext-cylinder-product {level=2}
1. 证明@prop:kext-cylinder-product的第2部分：$E^T$中的可测柱集构成一个代数。
2. 证明当$T$有两个点，且$\mathcal{E}$是除$\varnothing$和$E$之外的集合时，单点圆柱$\pi_t^{-1}(B)$不构成一个代数。哪一个由这些圆柱的有限交集组成的家族是一个π-系统，并生成$\mathcal{E}^{\otimes T}$？
:::

::: exercise exr:kext-gaussian-consistent {level=2}
1. 设$(X_t)_{t \in T}$为一个过程，使得对每个有限的$J$，$(X_t)_{t \in J}$均为高斯向量。证明$K(s, t) = \operatorname{Cov}(X_s, X_t)$是半正定的，且有限维分布是@prop:kext-gaussian-consistent的分布$\mathcal{N}(m_J, K_J)$，其中$m(t) = \mathbb{E} X_t$成立。
2. 证明$K(s, t) = \cos(s - t)$在$\mathbb{R}$上是半正定的，对应的过程为$X_t = Z_1 \cos t + Z_2 \sin t$，其中$Z_1, Z_2$是独立的标准正态随机变量。
:::

::: exercise exr:kext-markov-chain {level=2}
设$P$是$\mathbb{N}$上的核，满足$P(0, 1) = 1$，并且对$x \ge 1$，有$P(x, x + 1) = p$和$P(x, x - 1) = 1 - p$，其中$p \in [0, 1]$。

1. 利用@thm:kext-extension和@ex:kext-markov-family，构建一个满足规律@eq:kext-markov-fdd的序列$(X_n)$，用于$\mu = \delta_0$。此处$\mathbb{N}$配备离散度量是波兰空间。
2. 证明$\mathbb{P}(X_{n+1} = y \mid X_0, \ldots, X_n) = P(X_n, y)$几乎必然成立。
3. 求 $\mathbb{P}(X_2 = 0)$ 和 $\mathbb{P}(X_4 = 0)$。
:::

::: exercise exr:kext-polya {level=2 compute=true}
设$(X_n)_{n \ge 0}$为波利亚 urn 的抽取过程@ex:kext-polya-kernels。

1. 由 $n$ 对 $n$ 次抽取中包含 $k$ 个红球的概率进行归纳，可得其概率为 $k! \, (n - k)! / (n + 1)!$。由此推得这些抽取是可交换的。
2. 证明在前$n$次抽取中红球的数量在$\{0, \ldots, n\}$上是均匀分布的。
3. 由 P3 第11章，红球所占比例几乎必然收敛。证明其极限在$[0, 1]$上均匀分布。
4. 在$10^3$轮、每轮$10^3$次抽样中运行`PolyaFraction`和`KSUniform`，并将其柯尔莫哥洛夫距离与$10^4$次抽样的结果比较。
:::

::: exercise exr:kext-not-measurable-sets {level=2}
用@thm:kext-countable-coordinates证明这些路径集合中没有一个属于$\mathcal{B}(\mathbb{R})^{\otimes [0, 1]}$：

1. 路径满足$\omega(t) = 0$，其中$t$为某值；
2. 递增路径；
3. 有界的路径；
4. $t$的路径是博雷尔函数。用不可测的集合$V \subseteq [0, 1]$。（原译“使用一个不是博雷尔集的集合”语序不通，改为“用不可测的集合”。）
:::

::: exercise exr:kext-bridge {level=2}
设$(B_t)$为布朗运动，设$X_t = B_t - t B_1$是$t \in [0, 1]$上的过程。

1. 证明 $\operatorname{Cov}(X_s, X_t) = \min(s, t) - st$。推导出该函数在 $[0, 1]$上是半正定的。
2. 使用@cor:kext-existence得到一个具有这些有限维分布的过程，并求其在时间$t$处取值的方差。方差最大出现在何处？
:::

::: exercise exr:kext-ulam {level=3}
乌拉姆引理需要完备度量。已知存在集合$V \subseteq [0, 1]$，使得$V$和$[0, 1] \setminus V$的勒贝格外测度都为$1$。在$V$上取直线度量，并取博雷尔集的迹。

1. 证明：$\mu(B \cap V) = \lambda(B)$对博雷尔集$B \subseteq [0, 1]$是有明确定义的概率，定义在$V$的博雷尔集上。
2. 对每个紧集$K \subseteq V$，证明$\mu(K) = 0$。因此@lem:kext-ulam在可分度量空间$V$上不成立。
3. 证明@lem:kext-ulam中的哪一步对$V$不成立？
:::

::: exercise exr:kext-extension-from-it {level=3}
假定P3中Ionescu-Tulcea定理的一般形式为@thm:mkv-ionescu-tulcea，其中对$E$@ionescutulcea1949无任何条件。设$(\lambda_n)$为定义在$\mathbb{R}^{n+1}$上的规律，具有$\lambda_{n+1}(C \times \mathbb{R}) = \lambda_n(C)$。

1. 设$(Y_0, \ldots, Y_{n+1})$的分布是$\lambda_{n+1}$。用@thm:cexp-regular-exists，求从$\mathbb{R}^{n+1}$到$\mathbb{R}$的核$P_n$，使$\lambda_{n+1}$由@eq:kext-it-step给出。
2. 推导@thm:kext-extension适用于$S = \mathbb{R}$和$T = \mathbb{N}$。
:::

::: exercise exr:kext-countable-functions {level=3}
1. 设$f \colon E^T \to \mathbb{R}$是关于$\mathcal{E}^{\otimes T}$可测的函数。证明存在可数集$T_0 \subseteq T$，使得当$\omega$和$\omega'$在$T_0$上一致时，$f(\omega) = f(\omega')$。使用集合$\{f < q\}$（$q$为有理数）。
2. 设$(X_t)_{t \in [0, 1]}$是一个所有路径都连续的过程。证明$\sup_t X_t$是随机变量，并说明为何这不与@exr:kext-sup-not-measurable矛盾。
:::

::: exercise exr:kext-uncountable-coins {level=3}
设$\mu$是独立公平硬币$X_t$（$t \in [0, 1]$）在$\{0, 1\}^{[0, 1]}$上的分布。

1. 说明$\mu$为何存在。
2. 证明$\{\omega : \omega(t) = 1 \text{ for some } t\}$不属于乘积σ-代数，但其中一个集合属于乘积σ-代数，且该集合的概率为$1$。
3. 假设$(t, \omega) \mapsto X_t(\omega)$关于$\mathcal{B}[0, 1] \otimes \mathcal{F}$可测。对每个区间$A \subseteq [0, 1]$，用富比尼定理求出$\mathbb{E}\big[\big(\int_A (X_t - \frac12) \, dt\big)^2\big]$。推出：对几乎每个$t$，几乎每条路径都满足$X_t = \frac12$，而这是假的。因此不存在这样的联合可测过程。
:::

::: exercise exr:kext-doob1953 {level=4 source=doob1953}
兰兰1953年的著作从其有限维分布出发构建一个过程。找出她在哪里构建，并注意她对状态空间作了什么假设。然后说明某些假设是必要的。已知$[0, 1]$是可数个互不相交的集合$V_1, V_2, \ldots$的并，每个集合的勒贝格外测度都是$\lambda^*(V_k) = 1$。设$A_n = \bigcup_{k \ge n} V_k$，取其上的博雷尔集的迹。

1. 证明：对博雷尔集$B \subseteq [0, 1]$，$P_n(B \cap A_n) = \lambda(B)$在$A_n$上是一个良定义的概率。
2. 设$\mu_n$是$P_n$在$x \mapsto (x, \ldots, x)$作用下的像，位于$A_1 \times \cdots \times A_n$中。证明$\mu_n$是一致的。
3. 证明不存在定义在$\prod_n A_n$上的概率测度，其像为$\mu_n$。使用事件$\{\omega_1 = \cdots = \omega_n\}$。

这里的空间$A_n$各不相同，而@def:kext-projective-family有同一个$E$。定义和@thm:kext-extension可推广到不同波兰空间的乘积上，证明方法相同。
:::

::: exercise exr:kext-daniell1919 {level=4 source=daniell1919}
丹尼尔1919年的论文用有限维空间中的积分，构建了无穷维空间中的积分。阅读他的做法，并与@eq:kext-mu0比较。然后用函数的积分证明@thm:kext-extension对紧度量空间$S$和$T = \mathbb{N}$成立：

1. 证明$S^{\mathbb{N}}$是一个紧致度量空间。
2. 设$\mathcal{C}$为函数$g \circ \pi_J$，具有有限的$J$和$g \in C(S^J)$。用@thm:sw-stone-weierstrass证明$\mathcal{C}$在$C(S^{\mathbb{N}})$中是稠密的。
3. 证明$\Lambda(g \circ \pi_J) = \int g \, d\mu_J$在$\mathcal{C}$上是良定义的、正的且线性的，且$\lvert \Lambda f \rvert \le \lVert f \rVert_\infty$。把它延拓到$C(S^{\mathbb{N}})$上，再应用@thm:rmk-riesz。
:::

::: exercise exr:kext-brownian-grid {level=2 compute=true}
用`CovMatrix`、`Cholesky`和`GaussianSample`，取协方差$\min(s, t)$，在$k / 1000$取$1000$个时刻。

1. 验证因子$L$中对角线及其下方每一项都是$\sqrt{1/1000}$。
2. 抽取具有种子 $1$ 的样本 $2000$，并计算每个 $1000$ 项增量的样本方差。将它们的均值、最小值和最大值与 $\frac{1}{1000}$ 比较。
3. 用$2000$个正态值的样本方差的分布，解释第2部分中数据的离散程度。
:::

::: exercise exr:kext-lean-unique {level=2 lean=true}
Mathlib 证明了：乘积上的有限测度由它在有限子乘积上的像唯一确定，这就是`MeasureTheory.IsProjectiveLimit.unique`。证明@prop:kext-fdd-determine对概率测度$\mu$的相应形式。

```lean
open MeasureTheory

example {ι : Type*} {α : ι → Type*} [∀ i, MeasurableSpace (α i)]
    (μ ν : Measure (∀ i, α i)) [IsProbabilityMeasure μ]
    (h : ∀ I : Finset ι, μ.map I.restrict = ν.map I.restrict) : μ = ν := by
  sorry
```
:::
