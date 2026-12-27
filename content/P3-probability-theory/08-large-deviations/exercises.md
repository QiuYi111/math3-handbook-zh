---
title: 练习
---

::: exercise exr:ldev-coin-rate {level=1}
设$S_{100}$为在$100$次试验中成功的次数，成功概率为$p = 0.1$。

1. 计算伯努利定律中$I(0.05)$的值，使用$p = 0.1$。
2. 使用@thm:ldev-upper的第2部分来界定$\mathbb{P}(S_{100} \le 5)$，并将该界与精确值$0.057577$进行比较。
:::

::: exercise exr:ldev-chernoff-100 {level=1}
设$S_{100}$为进行$100$次公平硬币抛掷所得的正面数目。

1. 用切比雪夫不等式（@thm:chebyshev-inequality）、切尔诺夫界和霍夫丁不等式来界定$\mathbb{P}(S_{100} \ge 60)$，并将这三个界与精确值$0.028444$进行比较。
2. 证明：对于公平硬币，切尔诺夫界永不超过霍夫丁界。
:::

::: exercise exr:ldev-poisson-cgf {level=1}
$n$个独立的泊松随机变量，均值均为$1$，它们的和仍服从泊松分布，均值为$n$。

1. 使用均值为$1$的泊松分布的速率函数，来界定服从均值为$20$的泊松分布的$N$满足$\mathbb{P}(N \le 10)$的概率。
2. 将这个界与精确值$0.010812$进行比较。这个界大了多少倍？
:::

::: exercise exr:ldev-exponential-rate {level=2}
设$X_1, X_2, \ldots$是独立同分布的，其分布为$\operatorname{Exp}(1)$。

1. 计算 $\Lambda$ 及其定义域，并证明 $I(x) = x - 1 - \log x$ 对于 $x > 0$ 成立。
2. 证明 $\mathbb{P}(S_n \ge 2n) \le e^{-n(1 - \log 2)}$。
3. $S_n$是速率为$1$的泊松过程到达$n$的时间。利用这一点，将$\mathbb{P}(S_n \ge 2n)$表示为泊松概率，并与$n = 10$和$n = 100$的界限进行比较。对于$n = 10$，将其界限与@exr:ldev-poisson-cgf的界限进行比较，并解释为何两个界限一致。
:::

::: exercise exr:ldev-poisson-tilt {level=2}
1. 证明：均值为$\lambda$的泊松分布的倾斜分布，是均值为$\lambda e^\theta$的泊松分布。
2. 使用@prop:ldev-tilted-mean的第1部分求得$\Lambda'(\theta)$，并从方程$\Lambda'(\theta) = x$推出泊松速率$I(x) = x \log(x/\lambda) - x + \lambda$。
3. 证明：参数为$p$的伯努利分布的倾斜分布，是参数为$pe^\theta/(1 - p + pe^\theta)$的伯努利分布。
:::

::: exercise exr:ldev-rate-zero {level=2}
设$\mathbb{P}(X = k) = c/k^3$，其中$k = 1, 2, \ldots$，且$c = 1/\sum_k k^{-3}$。

1. 证明$X$具有有限的期望值$m$，且对每个$\theta > 0$有$\Lambda(\theta) = \infty$。
2. 证明：对每个$x \ge m$，$I(x) = 0$。
3. 证明$\mathbb{P}(S_n \ge nx) \ge c/\lceil nx \rceil^3$。解释为什么$\mathbb{P}(S_n \ge nx)$不可能有指数界，并指出@thm:ldev-upper的哪个假设不成立。
:::

::: exercise exr:ldev-type-count {level=2}
1. 验证：由$6$个字母组成、长度为$10$的类型共有$3003$种。
2. 对于公平硬币和$n = 10$，计算$\nu = (0.4, 0.6)$时的$\mathbb{P}(L_{10} = \nu)$，并检验@eq:ldev-types中的界。
3. 证明：由$k$个字母组成、长度为$n$的类型最多有$(n + 1)^{k - 1}$种，并将@eq:ldev-types的下界改进为$(n + 1)^{-(k - 1)} e^{-nH(\nu \mid \mu)}$。
:::

::: exercise exr:ldev-sixes {level=2}
掷一个公平的骰子 $n$ 次，设 $\Gamma = \{\nu \in \Delta : \nu_6 \ge \frac13\}$。

1. 设$s = \nu_6$，并设$\nu'$是按如下方式定义的分布：当$s < 1$时，对$a \le 5$有$\nu_a/(1 - s)$。证明$H(\nu \mid \mu) = s \log(6s) + (1 - s) \log\frac{6(1 - s)}{5} + (1 - s) H(\nu' \mid \mu')$，其中$\mu'$在$\{1, \ldots, 5\}$上均匀分布。
2. 使用@thm:ldev-sanov证明$\frac1n \log \mathbb{P}(\text{at least } n/3 \text{ sixes}) \to -0.082287$。
3. 说明为何这是伯努利定律的$-I(\frac13)$，依据$p = \frac16$。
:::

::: exercise exr:ldev-hoeffding-weak {level=2}
设 $p = 0.1$ 和 $x = 0.2$。

1. 计算伯努利速率$I(x)$和@eq:ldev-hoeffding-rate中的霍夫丁速率$2(x - p)^2$。
2. 比较两个关于$\mathbb{P}(S_{100} \ge 20)$的界限与精确值$0.0019786$。
3. 证明：当$x \to p$时，$I(x)/(2(x - p)^2) \to 1/(4p(1 - p))$。为什么霍夫丁速率只有在$p$接近$\frac12$时才接近真实速率？
:::

::: exercise exr:ldev-geometric {level=2}
抛一枚公平硬币，直到出现$n$个正面，设$T_n$为抛掷的次数。

1. $T_n$是$n$个独立的几何分布随机变量的和，其参数为$\mathbb{P}(X = k) = 2^{-k}$、$k \ge 1$。计算$\Lambda$及其定义域。
2. 证明 $I(4) = 4 \log \frac32 - \log 3 = 0.523248$，在 $\theta = \log \frac32$ 处取得。
3. 证明$\{T_n > 4n\} = \{\text{at most } n - 1 \text{ heads in } 4n \text{ tosses}\}$，并验证$I(4)$等于$4 I_{\mathrm{coin}}(\frac14)$，其中公平硬币的速率是@eq:ldev-coin-rate。解释为什么这两个数值必须相等。
:::

::: exercise exr:ldev-cycles {level=3}
设$K_n$是$[n]$上均匀随机置换的轮换个数，并设$H_n = \sum_{j \le n} 1/j$。由@prop:lind-cycles，$K_n$是独立伯努利变量之和，参数为$1/j$。

1. 证明 $\mathbb{E}[e^{\theta K_n}] \le \exp\big((e^\theta - 1) H_n\big)$。
2. 推导出 $\mathbb{P}(K_n \ge a H_n) \le \exp\big(-H_n (a \log a - a + 1)\big)$ 对于 $a \ge 1$。
3. 对于$n = 1000$和$a = 2$，计算界限，并与精确值$\mathbb{P}(K_{1000} \ge 15) = 0.0046183$进行比较。
:::

::: exercise exr:ldev-window {level=3}
设$\Lambda$在$\mathbb{R}$上有限，设$\Lambda'(\theta) = x$，且设$\delta > 0$。

1. 利用@thm:ldev-cramer的证明中第4步的倾斜，以及切比雪夫不等式，证明
$$ \mathbb{P}(\lvert S_n - nx \rvert < n\delta) \ge e^{-n(I(x) + \lvert\theta\rvert\delta)} \Big( 1 - \frac{\Lambda''(\theta)}{n\delta^2} \Big) . $$
2. 计算公平硬币的界限，使用$x = 0.6$、$\delta = 0.05$和$n = 100$，并与精确值$0.13387$进行比较。
3. 这个界限太小了。在窗口中，哪些$S_n$的取值承载了大部分的概率？
:::

::: exercise exr:ldev-gibbs-die {level=3}
一个有限集上的概率分布$\nu$的熵是$h(\nu) = -\sum_a \nu_a \log \nu_a$。

1. 证明：对于$\{1, \ldots, 6\}$上的分布$\nu$，当$\mu$为均匀分布时，有$h(\nu) = \log 6 - H(\nu \mid \mu)$。
2. 由@thm:ldev-contraction推出：在$\{1, \ldots, 6\}$上、均值为$4$的分布中，@fig:ldev-tilting的倾斜分布的熵最大，并计算这个熵。
3. 设$f : A \to \mathbb{R}$，且设$\min f < c < \max f$。证明：在$A$上满足$\sum_a \nu_a f(a) = c$的分布$\nu$中，只有质量与$e^{\beta f(a)}$成正比的分布才能达到最大熵。
:::

::: exercise exr:ldev-sanov-empty-interior {level=3}
抛一枚公平硬币，并把$\{\text{tails}, \text{heads}\}$上的分布写成$(1 - y, y)$。

1. 设 $\Gamma_1 = \{(1 - y, y) : y = 1/\sqrt2\}$。证明对每个 $n$，有 $\mathbb{P}(L_n \in \Gamma_1) = 0$，而 $\inf_{\Gamma_1} H$是有限的。这里 @thm:ldev-sanov的哪个界是紧的？
2. 设 $\Gamma_2 = \{(\frac12, \frac12)\}$。证明 $\frac1{2m} \log \mathbb{P}(L_{2m} \in \Gamma_2) \to 0 = -\inf_{\Gamma_2} H$。
3. 这两个例子说明了没有内点的集合有什么特点？
:::

::: exercise exr:ldev-cramer1938 {level=4 source=cramer1938}
阅读Cramér 1938年的论文，参考其2018年英文译本。找出他对$X_1$分布的条件，以及他给倾斜分布起的名字。陈述他关于$\mathbb{P}(S_n > m n + x \sigma \sqrt{n})$的结果，其中$x$随$n$增长，并解释该结果如何给出@thm:ldev-cramer的指数$I$。
:::

::: exercise exr:ldev-sanov1957 {level=4 source=sanov1957}
阅读Sanov 1957年的论文。找出他使用的分布空间和拓扑，以及他给出的速率形式$H(\nu \mid \mu)$。将他的方法与@thm:ldev-sanov证明中按类型计数的方法进行比较。
:::

::: exercise exr:ldev-tilted-sim {level=2 compute=true}
Go 包中的函数`TiltedCoinTailWith`通过抛掷正面概率为$q$的硬币，来估计公平硬币的$\mathbb{P}(S_n \ge 0.6n)$，该概率不必为$0.6$。

1. 当$10^4$次运行的种子取为$n$时，计算$q = 0.55$、$0.6$、$0.65$和$0.7$以及$n = 500$和$1000$的估计值及相对误差，并与精确值$4.47 \times 10^{-6}$和$1.3642 \times 10^{-10}$进行比较。
2. 哪一个$q$最好？用@prop:ldev-importance后面的讨论来解释它。
3. 对于$q = 0.7$和$n = 500$，估计值远小于真实值，但报告的相对误差小于$1$。解释原因。
:::

::: exercise exr:ldev-lean {level=2 lean=true}
Mathlib中有矩生成函数`ProbabilityTheory.mgf`、切尔诺夫界`measure_ge_le_exp_mul_mgf`、独立变量的乘积法则`iIndepFun.mgf_sum`，以及同分布变量的`mgf_congr_of_identDistrib`。像@thm:ldev-upper的第1部分那样，证明由$n$个独立同分布变量之和的切尔诺夫界。

```lean
open MeasureTheory ProbabilityTheory Real Finset

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {μ : Measure Ω} [IsProbabilityMeasure μ]
    {X : ℕ → Ω → ℝ} (hmeas : ∀ i, Measurable (X i)) (hindep : iIndepFun X μ)
    (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) (n : ℕ) (x t : ℝ) (ht : 0 ≤ t)
    (hint : Integrable (fun ω ↦ exp (t * ∑ i ∈ range n, X i ω)) μ) :
    μ.real {ω | n * x ≤ ∑ i ∈ range n, X i ω} ≤ exp (-t * (n * x)) * mgf (X 0) μ t ^ n := by
  sorry
```
:::
