---
title: 练习
---

::: exercise exr:brown-covariance {level=1}
设$B$为布朗运动。求$\operatorname{Cov}(B_2, B_5)$、$\operatorname{Cov}(B_2 + B_5, B_5 - B_2)$和$\operatorname{Var}(B_1 + B_2 + B_3)$。
:::

::: exercise exr:brown-increment-law {level=1}
求$B_2 - B_1$的规律，概率$\mathbb{P}(B_2 - B_1 > 1)$，以及概率$\mathbb{P}(B_2 > B_1 > 0)$。
:::

::: exercise exr:brown-bridge-variance {level=1}
设 $X_t = B_t - t B_1$ 对于 $0 \le t \le 1$。

1. 求$\operatorname{Var} X_t$，对于$s \le t$，求$\operatorname{Cov}(X_s, X_t)$。
2. 证明 $\operatorname{Cov}(X_t, B_1) = 0$。
:::

::: exercise exr:brown-sum-law {level=1}
求$B_1 + B_2$的规律，以及概率$\mathbb{P}(B_1 + B_2 > \sqrt{5})$。
:::

::: exercise exr:brown-exit-numbers {level=1}
设$\tau$为$B$从$(-2, 3)$中退出的时间。求$B$在$-2$处退出的概率，求它在$3$处退出的概率，以及$\mathbb{E}[\tau]$。
:::

::: exercise exr:brown-scaling-covariance {level=2}
1. 对于哪些$a > 0$，$(c^{-a} B_{ct})_{t \ge 0}$是布朗运动对每一个$c > 0$成立？使用协方差。
2. 证明 $\max_{s \le 4} B_s$ 满足 $2 \max_{s \le 1} B_s$ 的规律，并求出 $\mathbb{P}(\max_{s \le 4} B_s \ge 2)$。
:::

::: exercise exr:brown-time-inversion {level=2}
设 $X_0 = 0$ 和 $X_t = t B_{1/t}$ 对于 $t > 0$。不先计算 $X$ 的协方差，证明对于 $0 \le u \le s < t$，$X_t - X_s$ 服从分布 $N(0, t - s)$ 和 $\operatorname{Cov}(X_u, X_t - X_s) = 0$。推导 @def:brown-brownian 的第1部分对 $X$，其中包含 @prop:brown-increments。
:::

::: exercise exr:brown-qv-moments {level=2}
设$\pi$是将$[0, t]$分成$n$段，每段长度为$h_1, \ldots, h_n$的分割。

1. 证明 $\mathbb{E}\, Q(B, \pi) = t$ 和 $\operatorname{Var} Q(B, \pi) = 2 \sum_k h_k^2$。
2. 在分成$n$部分的分拆中，均匀分拆的方差最小，$2t^2/n$。
3. 与@sec:brown-paths中$t = 1$和$n = 64$的样本方差$0.03171$比较。
:::

::: exercise exr:brown-reflection-ten {level=2}
设$S$为一个简单随机游走，$M_{10} = \max_{k \le 10} S_k$。

1. 用@thm:brown-walk-reflection求$\mathbb{P}(M_{10} \ge 3)$，并将其与@sec:brown-martingales中的路径数量进行核对。
2. 求 $\mathbb{P}(M_{10} \ge 3, S_{10} = 0)$。
:::

::: exercise exr:brown-bridge-psd {level=2}
证明$c(s, t) = \min(s, t) - st$在$[0, 1]$上是半正定的，无需过程。将$\sum_{i,j} a_i a_j c(t_i, t_j)$以$f = \sum_i a_i \mathbf{1}_{[0, t_i]}$的形式写成如@eq:brown-min-psd所示。
:::

::: exercise exr:brown-levy-route {level=3}
本题提供另一条通向@thm:brown-levy-construction的途径。

1. 仅使用$\mathbb{E} Z^4 = 3$来证明$\mathbb{P}(M_n > 2^{n/3}) \le \frac32 \, 2^{-n/3}$，其中$M_n$为证明中的内容。推导出该级数在没有@prop:brown-gaussian-tail的情况下的一致收敛性。
2. 设$h_0 = \mathbf{1}_{[0, 1]}$，设$h_{n,k}$在$s_{n,k}$支持域的左半部分为$2^{(n-1)/2}$，在右半部分为$-2^{(n-1)/2}$，其余部分为$0$。证明$s_{n,k}(t) = \int_0^t h_{n,k}$和$\int h_{n,k}^2 = 1$。
3. 这些哈尔函数构成$L^2[0, 1]$的正交归一基。利用帕塞瓦尔恒等式可证明$\sum_e e(s) \, e(t) = \min(s, t)$，即所有萨德勒函数的和为$e$。
:::

::: exercise exr:brown-qv-route {level=3}
设$\pi_n$是将$[0, t]$均匀分割为$n$份。则$\sum_n \lvert \pi_n \rvert = \infty$，因此@thm:brown-quadratic-variation的证明不给出几乎必然极限。

1. 证明 $\mathbb{E}\big[(Z^2 - 1)^4\big] = 60$ 对于 $Z \sim N(0, 1)$。
2. 证明 $\mathbb{E}\big[(Q(B, \pi_n) - t)^4\big] \le 72 t^4 / n^2$。
3. 推得$Q(B, \pi_n) \to t$几乎必然成立。
:::

::: exercise exr:brown-nowhere-route {level=3}
设$\alpha > \frac12$，$M > 0$，且设$K$为一个整数，满足$K(\alpha - \frac12) > 1$。

1. 几乎必然地，对任意$\delta > 0$，不存在$t \in [0, 1)$，使得对所有$s \in [t, t + \delta]$都有$\lvert B_s - B_t \rvert \le M (s - t)^\alpha$。使用$K$个长度为$1/n$的连续增量，与证明@thm:brown-nowhere-differentiable时相同。
2. 由第一部分推导出@thm:brown-nowhere-differentiable。
:::

::: exercise exr:brown-reflection-route {level=3}
本题通过递推法证明@thm:brown-walk-reflection的第二个公式。设$p_n(a) = \mathbb{P}(M_n \ge a)$和$r_n(a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$对整数$a \ge 0$成立。

1. 证明当$n \ge 1$且$a \ge 1$时，$p_n(a) = \frac12 p_{n-1}(a - 1) + \frac12 p_{n-1}(a + 1)$成立，其中$p_{n-1}(0) = 1$。
2. 证明$r_n$满足相同的递推关系，且$r_n(0) = 1$，并且$p_0 = r_0$。
3. 推导出$p_n = r_n$，并得出$M_n / \sqrt{n} \Rightarrow \lvert Z \rvert$。
:::

::: exercise exr:brown-wiener1923 {level=4 source=wiener1923}
维纳1923年的论文计算了路径的泛函的均值，例如$B$对时间的积分@wiener1923。

1. 证明$(t, \omega) \mapsto B_t(\omega)$在$[0, 1] \times \Omega$上是可测的，并且$\mathbb{E} \int_0^1 B_t^2 \, dt = \frac12$。
2. 证明$\mathbb{E}\big[(\int_0^1 B_t \, dt)^2\big] = \frac13$，并证明$\int_0^1 B_t \, dt$服从$N(0, \frac13)$。
:::

::: exercise exr:brown-levy1948 {level=4 source=levy1948}
莱维找到了$B$的精确连续模[@levy1948]。从级数@eq:brown-levy-series可以证明一个较弱的形式：几乎必然存在一个常数$C$，使得
$$ \lvert B_t - B_s \rvert \le C \sqrt{h \log(1/h)} \quad \text{for all } s, t \in [0, 1] \text{ with } \lvert t - s \rvert \le h \le \tfrac12 . $$
用两种方式界定$\lvert F_n(t) - F_n(s) \rvert$：一种是帐篷的斜率，另一种是它们的高度，并在水平$m$处将和式拆开，其中$2^{-m} \approx h$。
:::

::: exercise exr:brown-grid-max {level=2 compute=true}
编写一个程序，根据$[0, 1]$上$n$步的$100\,000$条网格路径来估计$\mathbb{P}(\max_{k \le n} B_{k/n} \ge 1)$，其中$n = 10$、$100$和$1000$。

1. 将估算值与$2(1 - \Phi(1)) = 0.3173$比较，并将误差与$0.25/\sqrt{n}$比较。
2. Siegmund的修正指出，网格最大值的行为与真实最大值相似，只是水平上移了$0.5826/\sqrt{n}$。将估计值与$2\big(1 - \Phi(1 + 0.5826/\sqrt{n})\big)$比较。
:::

::: exercise exr:brown-lean-increment {level=2 lean=true}
在 Mathlib 中，`ProbabilityTheory.IsPreBrownianReal B P`指出$B$是一个高斯过程，其均值为$0$，协方差为$\min(s, t)$，由$t \ge 0$∈`ℝ≥0`索引。引理`variance_id_gaussianReal`指出$N(0, v)$的方差为$v$，而`IsPreBrownianReal.hasLaw_sub`给出了增量的分布。用`#check`查看独立增量性质的陈述，然后证明$\operatorname{Var}(B_t - B_s) = t - s$。

```lean
open MeasureTheory ProbabilityTheory
open scoped NNReal

#check @ProbabilityTheory.IsPreBrownianReal.hasIndepIncrements

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {B : ℝ≥0 → Ω → ℝ}
    (hB : IsPreBrownianReal B P) (s t : ℝ≥0) (hst : s ≤ t) :
    Var[B t - B s; P] = (t : ℝ) - s := by
  sorry
```
:::
