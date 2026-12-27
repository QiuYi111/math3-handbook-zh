---
title: 练习
---

::: exercise exr:clt-normal-binomial {level=1}
抛一枚公平硬币 100 次，设$S$为正面出现的次数。分别在不作连续性校正和作连续性校正的情况下，用正态分布近似$\mathbb{P}(S \ge 60)$。精确值是$0.02844$。哪种近似更好，好多少？
:::

::: exercise exr:clt-normal-poisson {level=1}
一天内打到帮助热线的电话数服从均值为 100 的泊松分布。分别在不作连续性校正和作连续性校正的情况下，近似至多接到 90 个电话的概率。解释为什么可以用正态近似，用@ex:clt-poisson-normal或用@thm:clt。
:::

::: exercise exr:clt-standardize {level=1}
设$U_1, \ldots, U_{50}$相互独立，且都在$[0, 1]$上均匀分布。设$\overline{U}$为它们的均值。

1. 求$\overline{U}$的均值和标准差。
2. 用$\overline{U}$表示标准化和$Z_{50}$。
3. 近似计算$\mathbb{P}(\overline{U} > 0.55)$。
:::

::: exercise exr:clt-dice-sum {level=2}
掷100个均匀的骰子。用连续性校正近似计算总和不超过330的概率，精确值为$0.12695$。再求数$c$，使总和超过$c$的概率约为1%。
:::

::: exercise exr:clt-uniform-twelve {level=2}
设$U_1, \ldots, U_{12}$相互独立，且都在$[0, 1]$上均匀分布。设$W = U_1 + \cdots + U_{12} - 6$。

1. 证明$\mathbb{E}[W] = 0$和$\operatorname{Var}(W) = 1$。
2. 计算$\mathbb{E}[W^4]$，并与标准正态分布的对应值3比较。用$\mathbb{E}[Y^4] = \frac95$计算$Y = \sqrt{12}(U_1 - \frac12)$。
3. $\mathbb{P}(|W| > 6)$是多少？它与正态分布的对应值$2 \cdot 10^{-9}$相比如何？$W$是生成尾部正态随机变量的好来源吗？
:::

::: exercise exr:clt-monte-carlo-samples {level=2}
在$n$个均匀点上用蒙特卡洛方法估计$\int_0^1 e^x \, dx = e - 1$。

1. 当$U$在$[0, 1]$上均匀分布时，求$e^U$的方差。
2. 由中心极限定理，需要多少个点，才能使误差不超过$0.001$的概率约为95%？
3. 取$1 \le e^U \le e$时，霍夫丁不等式（@thm:hoeffding）要求多少个点？
:::

::: exercise exr:clt-poll-small-p {level=2}
一项调查估计左撇子的比例为$p$。已知该比例不超过$0.1$。要使误差不超过3个百分点，且概率约为95%，调查需要询问多少人？并与@ex:clt-poll比较，后者对$p$没有做任何假设。
:::

::: exercise exr:clt-sample-sd {level=2}
设$X_1, X_2, \ldots$独立同分布，均值为$\mu$，方差为$\sigma^2 < \infty$。设$s_n$为@sec:clt-uses的样本标准差。证明
$$ s_n^2 = \frac{n}{n - 1}\Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) , $$
并两次运用强大数定律（@thm:strong-law），证明$s_n \to \sigma$几乎必然成立。
:::

::: exercise exr:clt-maximum-uniform {level=2}
设$U_1, U_2, \ldots$相互独立，且都在$[0, 1]$上均匀分布。设$M_n = \max(U_1, \ldots, U_n)$。证明$n(1 - M_n)$依分布收敛于均值为1的指数随机变量。1000个随机数中的最大值小于$0.999$的近似概率是多少？
:::

::: exercise exr:clt-galton {level=2 compute=true}
用`examples/P1/galton`中的`Board`，让100000个球穿过100行落下。

1. 将第50个箱子的计数与其均值$100000\binom{100}{50}2^{-100}$比较，并与@thm:de-moivre-laplace的局部形式比较。
2. 对期望计数至少为5的所有箱子计算卡方统计量。这样的箱子共有多少个？
3. 哪些箱子的期望计数低于1？平均要投多少个球，才会有一个球落入0号箱子？
:::

::: exercise exr:clt-sup-distance {level=2 compute=true}
设$X_i$服从参数为$p = 0.1$的伯努利分布。用`examples/P1/galton`中的`StandardizedSums`和`SupDistance`，取10万个样本，估计$D_n$在$n = 10, 100, 1000$处的值。将$\sqrt n \, D_n$与贝里-埃森常数$0.4748 \cdot 2.733 = 1.298$以及@fig:clt-berry-esseen在$n = 1000$处的精确值$0.841$比较。为什么模拟结果略微高估了这个距离？
:::

::: exercise exr:clt-lean {level=2 lean=true}
在 Mathlib 中，`ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub`是实值独立同分布且二阶矩有限的随机变量的中心极限定理。其极限是第二个概率空间上的随机变量`Y`，服从均值为0、方差为$\sigma^2$的正态分布。完成证明。

```lean
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {P : Measure Ω} [IsProbabilityMeasure P] {P' : Measure Ω'} [IsProbabilityMeasure P']
    (X : ℕ → Ω → ℝ) (Y : Ω' → ℝ)
    (hY : HasLaw Y (gaussianReal 0 Var[X 0; P].toNNReal) P')
    (hX : MemLp (X 0) 2 P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    TendstoInDistribution (fun n ω ↦ (√n)⁻¹ * (∑ k ∈ Finset.range n, X k ω - n * P[X 0]))
      atTop Y (fun _ ↦ P) P' := by
  sorry
```

然后解释：为什么陈述中是除以$\sqrt n$，而不是除以$\sigma\sqrt n$；以及@prop:clt-affine如何将其与@thm:clt联系起来。
:::

::: lean exr:clt-lean
:::

::: exercise exr:clt-berry-esseen-n {level=2}
对于均匀骰子，以及参数为$p = 0.1$的伯努利分布，$n$必须多大，才能使贝里-埃森界@eq:clt-berry-esseen小于$0.01$？对于均匀硬币，真实距离约为$\frac{0.399}{\sqrt n}$。要使它小于$0.01$，$n$必须多大？
:::

::: exercise exr:clt-fixed-point {level=3}
设$W$的均值为0，方差为1，其矩生成函数$M$在0附近有限。设$W'$是独立的副本，且假设$\frac{W + W'}{\sqrt 2}$与$W$同分布。

1. 证明$M(t) = M(\frac{t}{\sqrt 2})^2$。再证明：对每个$k \ge 1$，都有$M(t) = M(2^{-k/2} t)^{2^k}$。
2. 用@thm:clt-mgf的方法取$n = 2^k$，证明$M(t) = e^{t^2/2}$。由此得出$W$服从标准正态分布。
:::

::: exercise exr:clt-de-moivre-full {level=3 source=demoivre1738}
德莫弗研究了$p = \frac12$和一个偶数$n = 2m$，并把每个概率与中间那个概率作比较。

1. 证明 $\frac{\mathbb{P}(S_n = m + d)}{\mathbb{P}(S_n = m)} = \prod_{j=1}^{d} \frac{m - j + 1}{m + j}$。
2. 取对数，证明当$n \to \infty$时，若$\frac{d}{\sqrt n}$保持有界，则该比值趋于$e^{-2d^2/n}$。
3. 利用斯特林公式，证明$\mathbb{P}(S_n = m) \sim \sqrt{\frac{2}{\pi n}}$。由此推出@thm:de-moivre-laplace在$p = \frac12$处的局部形式，不必使用证明中的函数$g$。
:::

::: exercise exr:clt-gamma {level=3}
设$S_n$是$n$个独立的指数变量之和，其均值为1，服从伽马密度$g_n(x) = \frac{x^{n-1}e^{-x}}{(n-1)!}$，设$f_n(z) = \sqrt n \, g_n(n + \sqrt n z)$为$Z_n = \frac{S_n - n}{\sqrt n}$的密度。利用斯特林公式及$\ln(1 + u)$的展开式，证明对任意实数$z$有$f_n(z) \to \varphi(z)$。这是密度的局部极限定理。然后证明$f_n$的峰值位于$z = -\frac{1}{\sqrt n}$。
:::

::: exercise exr:clt-cauchy {level=3}
设$X_1, X_2, \ldots$为独立同分布的标准柯西变量。接受事实@pit:clt-infinite-variance，即对每个$n$，$\overline{X}_n$均为标准柯西变量。

1. 证明 $\mathbb{P}(|\overline{X}_n| > 1) = \frac12$ 对每个 $n$ 成立，因此弱律不成立。
2. 证明$\frac{S_n}{\sqrt n} = \sqrt n \, \overline{X}_n$不依分布收敛于任何随机变量。利用对每个$a$都成立的事实：$\mathbb{P}(|\sqrt n \, \overline{X}_n| \le a) \to 0$。
3. 哪种缩放$a_n$能使$\frac{S_n}{a_n}$依分布收敛？收敛到什么分布？
:::

::: exercise exr:clt-lindeberg {level=4 source=lindeberg1922}
设$X_1, X_2, \ldots$相互独立，它们的均值分别为$\mu_k$，方差分别为$\sigma_k^2$，并设$s_n^2 = \sigma_1^2 + \cdots + \sigma_n^2$。

1. 证明李雅普诺夫条件蕴含林德伯格条件@eq:clt-lindeberg。在事件$|X_k - \mu_k| > \varepsilon s_n$上，比较$(X_k - \mu_k)^2$与$\frac{|X_k - \mu_k|^{2+\delta}}{(\varepsilon s_n)^\delta}$。
2. 证明兰德伯格条件意味着$\max_{k \le n} \frac{\sigma_k^2}{s_n^2} \to 0$：没有任何一项携带方差的固定部分。
3. 设$X_k$在$[-k^a, k^a]$上服从均匀分布，其中$a \ge 0$。检验林德伯格条件，并陈述结论。
4. 设$X_k = \pm 2^k$，取$\frac12$的概率相等。证明第2部分的条件不成立。$\frac{S_n}{s_n}$近似服从正态分布吗？
:::

## 讨论

- 向朋友解释：为什么成年人的身高接近正态分布，而收入却不接近？定理的哪些条件对其中一个成立、对另一个不成立？
- 与同伴讨论：一则新闻报道说，对1000人的民意调查“误差范围为3个百分点”。这说明什么，不说明什么？谁选定了95%这个概率？
- 用木板、钉子和小球制作一个高尔顿板，或用计算机模拟一个。不用公式，向不懂概率的人解释为什么小球堆成钟形。
- 许多课程都有“30个观测值就足以使用正态分布”的规则。找一个该规则严重失效的分布，并用偏度解释它为什么失效。
- 比较蒙特卡洛估计的三种误差范围：切比雪夫、霍夫丁和中心极限定理。你会报告哪一种？为什么？
