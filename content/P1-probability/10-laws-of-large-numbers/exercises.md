---
title: 练习
---

::: exercise exr:lln-sample-size {level=1}
使用形式为@thm:weak-law的切比雪夫不等式，求每种情况下的样本量$n$。

1. 掷一颗公平的骰子。至少要使平均值落在$3.5$附近$0.1$以内的概率不小于$0.95$，需要掷多少次？
2. 一枚硬币出现正面的概率为未知数$p$。对于每个$p$，要使正面出现的频率落在$p$附近$0.01$以内的概率至少为$0.9$，需要抛掷多少次？
3. 一台机器装瓶，平均容量为 500 毫升，标准差为 2 毫升。有多少个瓶子能使内容量的平均值在 500 毫升附近不超过 $0.5$ 毫升，且概率至少为 $0.99$？
:::

::: exercise exr:lln-weak-law-examples {level=1}
设$X_1, X_2, \ldots$独立同分布。对每种分布，说明@thm:weak-law是否适用；若适用，给出$\overline{X}_n$的极限。

1. 泊松分布，其均值为$3$（@def:poisson）。
2. 速率为$2$的指数分布（@def:exponential-law）。
3. 在$\{-1, 0, 1\}$上均匀分布。
4. 柯西分布（@def:cauchy-law）。
5. $[1, \infty)$上的密度$\frac{3}{2} x^{-5/2}$。这里均值有限而方差无穷。第@sec:lln-weak-law节的哪个结果适用？
:::

::: exercise exr:lln-modes-examples {level=1}
设$U$在$[0, 1]$上服从均匀分布。对每一序列，判断其是否依概率收敛、几乎必然收敛及依分布收敛，并求出极限。

1. $X_n = \frac{U}{n}$.
2. $X_n = U^n$.
3. $X_n = n \, \mathbf{1}_{\{U \le 1/n\}}$。再计算$\mathbb{E}[X_n]$。$\mathbb{E}[X_n]$是否趋于极限的均值？
4. $X_n = (-1)^n U$.
:::

::: exercise exr:lln-chernoff-binomial {level=2}
设$S_n$服从参数为$n$和$p$的二项分布，且设$p < a < 1$。

1. 利用@thm:chernoff-bound和矩母函数$(1 - p + pe^t)^n$，证明$\mathbb{P}(S_n \ge an) \le e^{-n D(a \| p)}$，其中$D(a \| p) = a \ln\frac ap + (1 - a) \ln\frac{1 - a}{1 - p}$。
2. 证明$D(a \| p) > 0$以及$D(a \| p) \ge 2(a - p)^2$。与@thm:hoeffding比较。
3. 对于$n = 100$、$p = 0.1$和$a = 0.2$，计算切尔诺夫界，以及$\mathbb{P}(|S_n - 10| \ge 10)$的切比雪夫界和该概率的精确值$0.0020$。
:::

::: exercise exr:lln-chernoff-poisson {level=2}
设$X$为均值为$\lambda$的泊松分布，因此有$\mathbb{E}[e^{tX}] = e^{\lambda(e^t - 1)}$。

1. 对于$a > \lambda$，证明$\mathbb{P}(X \ge a) \le e^{-\lambda} \left( \frac{e\lambda}{a} \right)^a$。
2. 计算$\lambda = 2$和$a = 6$时的界，并与精确值$0.0166$及马尔可夫不等式得到的界比较。
:::

::: exercise exr:lln-chernoff-normal {level=2}
设$Z$为标准正态分布，其均值为$\mathbb{E}[e^{tZ}] = e^{t^2/2}$（@prop:mgf-normal）。

1. 证明：对$a > 0$，有$\mathbb{P}(Z \ge a) \le e^{-a^2/2}$。
2. 对于$a = 3$，将界$0.0111$与真实值$0.00135$以及$\mathbb{P}(|Z| \ge 3)$的切比雪夫界进行比较。
3. 设$Z_1, \ldots, Z_n$为独立同分布的标准正态变量。用同样的方法估计$\mathbb{P}(\overline{Z}_n \ge \varepsilon)$的上界。
:::

::: exercise exr:lln-typewriter {level=2}
完整证明@ex:lln-typewriter中的结论。

1. 将每个$n \ge 1$写成$n + 1 = 2^k + j$，其中$k \ge 1$且$0 \le j < 2^k$。证明第$n$个区间是$[\frac{j}{2^k}, \frac{j + 1}{2^k}]$，$\mathbb{P}(X_n \ne 0) = 2^{-k}$，且$X_n \to 0$依概率成立。
2. 对每一个$\omega \in [0, 1]$和每一个$k \ge 1$，都存在一个$n$，使得$2^k \le n + 1 < 2^{k+1}$且$X_n(\omega) = 1$。由此可得，$X_n(\omega)$对任何$\omega$都不收敛。
3. 找出一个子列 $n_1 < n_2 < \cdots$，使其几乎必然满足 $X_{n_k} \to 0$。
:::

::: exercise exr:lln-subsequence {level=2}
设$X_n \to X$依概率成立。证明存在子列$n_1 < n_2 < \cdots$，使得$X_{n_k} \to X$几乎必然成立。选取$n_k$满足$\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$，并利用@thm:borel-cantelli-first。
:::

::: exercise exr:lln-constant-limit {level=2}
设$c$是一个常数，且$X_n \to c$依分布成立。证明$X_n \to c$依概率成立。因此，当极限是常数时，两种收敛方式相同，这与@ex:lln-flip不同。
:::

::: exercise exr:lln-uncorrelated {level=2}
设$X_1, X_2, \ldots$具有相同的均值$\mu$且方差至多为$\sigma^2$，设$\operatorname{Cov}(X_i, X_j) = 0$对$i \ne j$（@def:covariance）。

1. 证明$\operatorname{Var}(S_n) \le n\sigma^2$，并且$\overline{X}_n \to \mu$依概率成立。
2. 设$Y_1, Y_2, \ldots$相互独立同分布，且服从$\mathbb{P}(Y_i = 1) = \mathbb{P}(Y_i = -1) = \frac12$。将序列$X_1, X_2, \ldots$按三元组分块，即$Y_1, Y_2, Y_1 Y_2, Y_3, Y_4, Y_3 Y_4, \ldots$。证明$X_n$两两不相关但不独立，并求$\overline{X}_n$的极限。
3. 现在只设$\operatorname{Cov}(X_i, X_j) \le c^{|i - j|}$，其中$0 \le c < 1$为常数。证明弱大数定律仍然成立。
:::

::: exercise exr:lln-hoeffding-poll {level=2}
一项调查询问了$n$名独立选取的人是否支持某项计划。设$p$为真正的支持比例。

1. 求$n$，使得样本比例落在$p$附近$0.02$以内的概率至少为$0.99$。分别用切比雪夫不等式和@thm:hoeffding求出。
2. 这项调查使用了$n = 2500$，得出比例$0.52$。在风险$\delta = 0.05$下给出霍夫丁区间。能否说大多数人支持该计划？
3. 报纸每年发布20次这样的调查，每次的风险为$0.05$。利用并集界，估计这一年中至少有一个区间不包含$p$的概率。
:::

::: exercise exr:lln-hoeffding-sum {level=2}
一家商店把100张账单分别四舍五入到最接近的欧元。舍入误差独立，且在$[-0.5, 0.5]$上服从均匀分布。设$S$为总误差。

1. 利用@thm:hoeffding的第一种形式估计$\mathbb{P}(|S| \ge 10)$和$\mathbb{P}(|S| \ge 20)$的上界。
2. 用切比雪夫不等式对相同的概率进行界限估计。在$[-0.5, 0.5]$上的均匀分布的方差是$\frac{1}{12}$。
3. 10欧元时哪个界更好？20欧元时呢？请根据每个不等式所用的信息说明理由。
:::

::: exercise exr:lln-monte-carlo-ball {level=2 compute=true}
本题使用了`examples/P1/montecarlo`这个包。

1. $\mathbb{R}^{10}$中的单位球体积为$\frac{\pi^5}{120} \approx 2.550$。编写程序，在立方体$[-1, 1]^{10}$中均匀地随机生成$n$个点，并统计其中有几个点在球内。用$1024$乘以该比例来估计体积，并给出$\delta = 0.05$处的霍夫丁误差条，分别对应$n = 10^4, 10^5, 10^6$。
2. 该比例约为$0.0025$。解释为什么与体积相比误差条较大。并与第11章中的误差条$1.96 \cdot 1024 \cdot \sqrt{\hat p (1 - \hat p)/n}$比较。
3. 使用$n = 1000$和$\delta = 0.1$，将包中的`Pi`运行1000次。统计包含$\pi$的区间个数，并与理论保证比较。
:::

::: exercise exr:lln-lean-strong-law {level=2 lean=true}
在 Mathlib 中，`ProbabilityTheory.strong_law_ae_real`是实变量的强大数定律。其条件为：`X 0`可积，`X i`两两独立，且每个`X i`与`X 0`同分布（`ProbabilityTheory.IdentDistrib`）。证明它。

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) := by
  sorry
```

然后用文字说明`MeasureTheory.tendstoInMeasure_of_tendsto_ae`如何把这个结果变成弱大数定律。Mathlib 中的定理只要求两两独立。与@thm:strong-law比较。
:::

::: lean exr:lln-lean-strong-law
:::

::: exercise exr:lln-strong-law-details {level=3}
设$Y_1, Y_2, \ldots$独立同分布，$\mathbb{E}[Y_i] = 0$，$\mathbb{E}[Y_i^2] = \sigma^2$，$\mathbb{E}[Y_i^4] = K < \infty$，并且设$T_n = Y_1 + \cdots + Y_n$。

1. 证明恰好有$\mathbb{E}[T_n^4] = nK + 3n(n - 1)\sigma^4$。
2. 检验公式$n = 2$和$Y_i = \pm 1$与概率$\frac12$是否相符，列出四种可能结果。
3. 这是只用到二阶矩的强大数定律，沿平方序列。设$X_i$独立同分布，且有有限方差。用切比雪夫不等式和@lem:lln-fast-convergence，证明$\overline{X}_{k^2} \to \mu$几乎必然成立。
4. 现在也设 $0 \le X_i \le 1$。对于 $k^2 \le n < (k + 1)^2$，证明 $\frac{k^2}{n} \overline{X}_{k^2} \le \overline{X}_n \le \frac{(k + 1)^2}{n} \overline{X}_{(k+1)^2}$。得出 $\overline{X}_n \to \mu$几乎必然成立。
:::

::: exercise exr:lln-bernstein-lipschitz {level=3}
设$f : [0, 1] \to \mathbb{R}$满足$|f(s) - f(t)| \le L |s - t|$，这对所有$s, t$都成立。

1. 用@eq:lln-bernstein-mean和詹森不等式，证明$|B_n f(x) - f(x)| \le L \sqrt{\frac{x(1 - x)}{n}} \le \frac{L}{2\sqrt n}$。
2. 设$f$具有连续的二阶导数。证明$|B_n f(x) - f(x)| \le \frac{\lVert f'' \rVert}{8n}$，其中$\lVert f'' \rVert$是$|f''|$在$[0, 1]$上的最大值。
3. 与@fig:lln-bernstein的误差以及 N1 中@exr:fs-bernstein-lipschitz的误差比较。
:::

::: exercise exr:lln-truncation {level=4 source=khinchin1929}
辛钦弱大数定律：设$X_1, X_2, \ldots$独立同分布，$\mathbb{E}[|X_1|] < \infty$，均值为$\mu$。则$\overline{X}_n \to \mu$依概率成立，且不需要对@khinchin1929方差作任何条件。

1. 设$n \ge 1$，$i \le n$，并设$Y_{n,i} = X_i \mathbf{1}_{\{|X_i| \le \varepsilon^3 n\}}$。用$n \mathbb{P}(|X_1| > cn) \le \frac1c \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > cn\}}]$，证明$\mathbb{P}(Y_{n,i} \ne X_i \text{ for some } i \le n) \le n \, \mathbb{P}(|X_1| > \varepsilon^3 n)$，并证明这个量趋于 0。
2. 证明$\mathbb{E}[Y_{n,1}] \to \mu$。
3. 证明$\operatorname{Var}(Y_{n,1}) \le \mathbb{E}[Y_{n,1}^2] \le \varepsilon^3 n \, \mathbb{E}[|X_1|]$。
4. 对$\frac1n \sum_{i \le n} Y_{n,i}$应用切比雪夫不等式，并完成证明。
:::

::: exercise exr:lln-borel-normal {level=4 source=borel1909}
一个数$x \in [0, 1)$在底数$b$下是正常的，当且仅当每个长度为$k$的数字块在其以底数$b$展开的表示中出现的极限频率为$b^{-k}$。1909年，埃米尔·博雷尔证明了几乎每一个数在每一个底数下都是正常的[@borel1909]。

1. 设$U$在$[0, 1)$上均匀分布，它在十进制下的数字为$D_1, D_2, \ldots$。仿照@thm:cp-coin-tossing，证明这些数字独立同分布，且都在$\{0, \ldots, 9\}$上均匀分布。
2. 用@cor:lln-frequency证明：几乎必然地，每个数字的极限频率是$\frac{1}{10}$。。
3. 对于由$k$个数字组成的块，事件“该块从第$i$位开始”并不独立。按$i \bmod k$把位置$i$分成$k$类，并在每一类中应用强大数定律。
4. 进制、数字块和块长都只有可数多个。用@thm:union-bound得出结论：几乎所有数在每个进制下都是正规的。举一个在十进制下不正规的数。
:::

## 讨论

- 向朋友解释这两种说法的区别：“抛很多次后，正面出现的频率接近$\frac12$”和“连续出现很多次正面后，反面更容易出现”。哪一种说的是大数定律？
- 与同伴讨论：保险公司和赌场都依赖大数定律。为了使大数定律发挥作用，他们需要从客户那里获得什么？当风险相互依赖时，比如洪水，可能会出现什么问题？
- 向不懂概率的人解释：为什么对 2000 人的民意调查能反映一个有 1 亿人的国家？国家的大小有关系吗？
- 从新闻中找一条用许多事例求平均的说法。用霍夫丁不等式说明，样本至少要多大，这个说法才可信。
- 小项目：往画有一个四分之一圆的正方形上撒米粒，用米粒估算$\pi$。数一数落在圆内的米粒，给出误差范围，并讨论每次撒米是否独立、是否均匀。
