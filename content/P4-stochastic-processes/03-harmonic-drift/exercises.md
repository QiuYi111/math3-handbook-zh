---
title: 练习
---

::: exercise exr:drift-two-servers {level=1}
两人服务时，队列是$X_{n+1} = \max(X_n - 2, 0) + A_{n+1}$，其中到达过程是均值为$\rho$的泊松过程。

1. 求$V(x) = x$在$0$、$1$和$x \ge 2$处的漂移量，对于$\rho = 1.5$。
2. 证明链对于$\rho < 2$是正回返的。
3. 设 $\rho = 1.5$ 和 $F = \{0, 1\}$。利用 Wald 的恒等式证明 $\mathbb{E}_{10}[\tau_F]$ 介于 $18$ 和 $20$ 之间。
:::

::: exercise exr:drift-walk-numbers {level=1}
在反射行走中考虑$p = 0.7$。求行走从$4$到达$0$的概率，从$0$返回到$0$的概率，以及返回到$0$的期望次数。
:::

::: exercise exr:drift-maximum {level=1}
设$P$在有限集$S$上不可约。

1. 证明每一个调和函数都是常数，无需使用鞅。考虑函数取最大值的一个状态。
2. 证明每一个超调和函数都是常数。
3. 哪一步对无限集$S$不成立？
:::

::: exercise exr:drift-walk-mean {level=1}
在反射路径 @eq:cmc-reflected-walk中使用 $p < \frac12$。利用 $V(x) = x^2$ 和 @thm:drift-comparison 对其平稳分布的期望进行估计。将该估计值与精确期望进行比较，并计算 $p = 0.4$ 的两者值。
:::

::: exercise exr:drift-uniqueness {level=2}
设$A \subseteq S$非空。对于在$A$上有界的函数$\varphi$，考虑在$S$上有界且在$A$之外调和、在$A$上满足$f = \varphi$的函数$f$。若且仅若对所有$x$有$\mathbb{P}_x(\tau_A < \infty) = 1$，则对每一个有界的$\varphi$，存在且仅存在一个这样的$f$。
:::

::: exercise exr:drift-outward-bounded {level=2}
考虑@ex:drift-outward的向外路径，其函数为$h$的@eq:drift-outward。

1. 证明这个随机游走的所有调和函数都具有形式 $\alpha + \beta h$。因此，它的所有调和函数都是有界的。
2. 从$-3$出发的行走到达$+\infty$的概率是多少？
3. 在$\mathbb{Z}$上的随机游走，具有常概率$p = 0.6$，其调和函数为$(\frac23)^x$。为何这不违背其刘维勒性质？
:::

::: exercise exr:drift-least {level=2}
设$F \subseteq S$为有限且非空。

1. 证明$V(x) = \mathbb{E}_x[\tau_F]$是满足$PV \le V - 1$的最小函数$V : S \to [0, \infty]$，且在$F$下成立。
2. 对于反射路径，其中包含$p = 0.4$和$F = \{0\}$，找出所有满足$PV = V - 1$且在$F$处不为零的函数$V \ge 0$。哪一个最小？
:::

::: exercise exr:drift-general-arrivals {level=2}
在队列@eq:drift-queue中，到达过程在$\mathbb{N}$上服从任意分布，其均值为$\rho < 1$，方差为$\sigma^2 < \infty$，且链在$\mathbb{N}$上是不可约的。

1. 证明 $\pi(0) = 1 - \rho$ 和
$$ \sum_x x \, \pi(x) \le \frac{\rho}{2} + \frac{\sigma^2}{2 (1 - \rho)} . $$ {#eq:drift-general-mean}
2. 设 $\mathbb{E}[A_1^3] < \infty$。使用 $V(x) = x^3$ 证明 $\sum_x x^2 \pi(x) < \infty$，并推得 @eq:drift-general-mean 为等式。
3. 设$A_1$以概率$0.4$等于$2$，以概率$0.6$等于$0$。将平均线与相同负载下的泊松情形进行比较。
:::

::: exercise exr:drift-tail {level=2}
对于队列@eq:drift-queue，在$\rho < 1$的条件下，用$V(x) = \rho^{-x}$和@eq:drift-queue-geometric证明
$$ \sum_x \rho^{-x} \pi(x) \le \frac{(1 - \rho)^2 e^{1 - \rho}}{1 - \rho \, e^{1 - \rho}} . $$
推导$\pi(\{k, k + 1, \ldots\})$的一个上界，并计算它在$\rho = 0.8$和$k = 20$时的值。
:::

::: exercise exr:drift-plane {level=3}
对$x \in \mathbb{Z}^2$中的$x \ne 0$，设$V(x) = (\log |x|)^{1/2}$，且$V(0) = 0$。证明：对充分大的$|x|$，简单随机游走的$V$的漂移为负。由此推得在$\mathbb{Z}^2$上的游走是常返的，且无需计数路径。为什么$\log |x|$是更差的选择？
:::

::: exercise exr:drift-green {level=3}
设$P$不可约且为瞬态，设$G(x, y) = \sum_{n \ge 0} P^n(x, y)$为从$x$出发访问$y$的平均次数。

1. 证明$x \mapsto G(x, y)$有界，在$y$之外调和，是超调和函数且不是常数。
2. 推导出：一个不可约链是常返的，当且仅当每一个有界超调和函数都是常数。这与@prop:drift-liouville相比较，后者逆命题不成立。
3. 对于在$\mathbb{Z}$上的行走，若每步上移的概率为常数$p = 0.6$，求出每个$x$对应的$G(x, 0)$。检验在$0$处的漂移。
:::

::: exercise exr:drift-finite-range {level=3}
设$\xi_1, \xi_2, \ldots$为$\mathbb{Z}^d$中取值有限的独立同分布步长，均值为$0$，协方差矩阵为$\sigma^2 I$，且$\sigma^2 > 0$。设游走$X_n = x + \xi_1 + \cdots + \xi_n$在$\mathbb{Z}^d$上不可约，且$d \ge 3$。证明它是瞬态的。
:::

::: exercise exr:drift-reducible {level=3}
设$F$、$V$和$\varepsilon$满足@eq:drift-foster，但让$P$为任意的转移矩阵，不必是不可约的。

1. 至少存在一个正回返状态的闭类。
2. 至多有$|F|$个闭类，且每个闭类都是正常返的。
3. 从每一个起点出发，该链几乎必然会进入其中某一个状态。
:::

::: exercise exr:drift-log-correction {level=3}
设链@prop:drift-birth-death对所有足够大的$x$，步长上升的概率为
$$ p_x = \frac12 + \frac{1}{4x} + \frac{c}{x \log x} . $$
用$V(x) = (\log x)^\beta$证明：当$c < \frac14$时链是常返的，当$c > \frac14$时链是瞬态的。
:::

::: exercise exr:drift-foster-queue {level=4 source=foster1953}
设@eq:drift-queue中的到达服从分布$a_k = \mathbb{P}(A_1 = k)$，其中$a_0 > 0$、$a_0 + a_1 < 1$，且均值$\rho$有限。对$0 \le s \le 1$令$a(s) = \sum_k a_k s^k$。

1. 证明该链不可约：当$\rho < 1$时正常返，当$\rho = 1$时零常返，当$\rho > 1$时瞬态。
2. 当$\rho < 1$时，证明对$0 \le s < 1$有$a(s) > s$，并且平稳分布的生成函数为
$$ \sum_x \pi(x) s^x = (1 - \rho) \, \frac{(1 - s) \, a(s)}{a(s) - s} , \qquad 0 \le s < 1 . $$ {#eq:drift-generating}
3. 对泊松到达推导$\pi(1) = (1 - \rho)(e^\rho - 1)$，并在$\rho = 0.8$时计算它。
:::

::: exercise exr:drift-general-state {level=4 source=meyn2009}
漂移条件适用于定义在一般状态空间上的链，当存在一个集合$C$，使得链“忘记”其起始状态时，该集合替代了有限集合。以下是一个在$\mathbb{R}$上的例子。设$0 < |a| < 1$，设$\xi_1, \xi_2, \ldots$为相互独立的标准正态变量，设$X_{n+1} = a X_n + \xi_{n+1}$。

1. 对于$V(x) = 1 + x^2$，证明$\mathbb{E}_x[V(X_1)] = a^2 V(x) + 2 - a^2$。
2. 设 $a^2 < \lambda < 1$ 和 $C = \{x : V(x) \le (2 - a^2)/(\lambda - a^2)\}$。证明 $\mathbb{E}_x[V(X_1)] \le \lambda V(x) + (2 - a^2) \mathbf{1}_C(x)$ 和 $\mathbb{E}_x[\lambda^{-\tau_C}] \le V(x)$。
3. 证明存在$\delta > 0$以及一个概率$\nu$在$\mathbb{R}$上，满足对所有$x \in C$和所有Borel集$B$有$\mathbb{P}_x(X_1 \in B) \ge \delta \nu(B)$。
4. 证明正态分布 $\pi$，其均值为 $0$，方差为 $1/(1 - a^2)$，是平稳的，并且从任意初始状态出发，分布 $X_n$在弱意义下收敛到 $\pi$。将 $\int V \, d\pi$ 与 $(2 - a^2)/(1 - \lambda)$ 这个上界进行比较，该上界由 @thm:drift-comparison 提出。
:::

::: exercise exr:drift-compute {level=2 compute=true}
取$\rho = 0.95$从$x = 50$的队列。

1. 使用`MeanTimeToEmpty`中的`examples/P4/drift`，结合$10^4$次试验来估计$\mathbb{E}_{50}[\tau_0]$，并与@eq:drift-queue-empty进行比较。
2. 在$\mathbb{P}_x$条件下，$\tau_0$的方差为$x \rho / (1 - \rho)^3$。第一部分的差异是否典型？
3. 多少次试验能得到$1$步的标准误差？
:::

::: exercise exr:drift-lean-supermartingale {level=2 lean=true}
@lem:drift-supermartingale的证明使用了非负超鞅的收敛性。Mathlib 中给出了在$L^1$中有界的子鞅的收敛定理，即`MeasureTheory.Submartingale.exists_ae_tendsto_of_bdd`。推导非负超鞅的版本。

```lean
import Mathlib.Probability.Martingale.Convergence
open MeasureTheory Filter Topology

example {Ω : Type*} {m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    {ℱ : Filtration ℕ m0} {f : ℕ → Ω → ℝ} (hf : Supermartingale f ℱ μ)
    (h0 : ∀ n ω, 0 ≤ f n ω) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => f n ω) atTop (𝓝 c) := by
  sorry
```
:::
