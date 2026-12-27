---
title: 练习
---

::: exercise exr:mkv-ar1-square {level=1}
设$P$是@ex:mkv-ar1中AR(1)链的转移核，并设$f(y) = y^2$，$g(y) = y^4$。

1. 通过反复应用$Pf(x) = a^2 x^2 + 1$$n$次来求$P^n f$，并用分布$P^n(x, \cdot)$检验。
2. 求 $Pg$。
:::

::: exercise exr:mkv-no-arrival {level=1}
设$(N_t)$为速率$\lambda$的泊松过程，固定$s, t > 0$。

1. 求$[s, s + t]$中无到达事件的概率。
2. 证明当$t \to 0$时，$\mathbb{P}(N_t \ge 2) / t \to 0$。
:::

::: exercise exr:mkv-order-mean {level=1}
已知$N_t = n$，求$\mathbb{E}[T_k]$，其中$k = 1, \ldots, n$。
:::

::: exercise exr:mkv-two-state-q {level=1}
机器的工作时间服从$\operatorname{Exp}(\alpha)$，维修时间服从$\operatorname{Exp}(\beta)$，如此交替。在$\{0, 1\}$上写出其Q矩阵，以$0$表示工作状态。求跳跃矩阵和平稳分布。
:::

::: exercise exr:mkv-ar1-stationary {level=2}
在@ex:mkv-ar1的AR(1)链中，令$\pi = \mathcal{N}(0, 1/(1 - a^2))$，其中$\lvert a \rvert < 1$。

1. 用@thm:chf-levy-continuity证明：对每个$x$，$P^n(x, \cdot)$弱收敛到$\pi$。
2. 由此推出$\pi$是唯一的平稳分布。
3. 证明当$a = 1$时不存在平稳分布。
:::

::: exercise exr:mkv-superposition-race {level=2}
设$N^1$和$N^2$是相互独立的泊松过程，速率分别为$\lambda_1$和$\lambda_2$。证明$N^1$在$N^2$首次到达之前发生的到达次数$K$满足$\mathbb{P}(K = k) = r^k (1 - r)$，$k \ge 0$，其中$r = \lambda_1 / (\lambda_1 + \lambda_2)$。
:::

::: exercise exr:mkv-two-state-exp {level=2}
对于@exr:mkv-two-state-q的Q矩阵，证明$Q^2 = -(\alpha + \beta) Q$。由此推出
$$ e^{tQ} = I + \frac{1 - e^{-(\alpha + \beta) t}}{\alpha + \beta} Q , $$
求$P_{00}(t)$及其极限。
:::

::: exercise exr:mkv-mm1-line {level=2}
在M/M/1排队模型中，当$\rho < 1$时，设$L_q$为稳态下排队等待的平均顾客数（不计正在服务的顾客）。求$L_q$以及开始服务前的平均等待时间$W_q$。验证$L_q = \lambda W_q$，并计算$\lambda = 2$和$\mu = 3$时的这两个量。
:::

::: exercise exr:mkv-expected-exit {level=2}
对于在$\{0, \ldots, 6\}$上的随机游走，向上走的概率为$p = 0.4$，设$g(i) = \mathbb{E}_i[H_A]$，其中$A = \{0, 6\}$。用@prop:mkv-chain-martingale证明：在$\{1, \ldots, 5\}$上满足$g(0) = g(6) = 0$和$g - Pg = 1$的有界$g$，其值等于这个期望。求$g$和$g(3)$。
:::

::: exercise exr:mkv-inspection-limit {level=2}
设$L_t$为覆盖$t$的间隙，如@prop:mkv-inspection所示，设$g(x) = \lambda e^{-\lambda x}$为典型间隙的密度。

1. 证明当$t \to \infty$趋于无穷时，$L_t$依分布收敛于密度为$\lambda^2 x e^{-\lambda x}$的分布律。
2. 证明此极限密度等于$x g(x) / \int_0^\infty y g(y) \, dy$，并解释因子$x$。
:::

::: exercise exr:mkv-restart-route {level=3}
设$S$为可数的，设$\tau$为一个停时，例如集合$B$的首次命中时间$H_B$。从P1、@prop:markov-restart出发，不借助标准概率空间，证明$\tau$的强马尔可夫性质：对$A \in \mathcal{F}_\tau$及状态$y, z_1, \ldots, z_m$，
$$ \mathbb{P}(A, \tau < \infty, X_\tau = y, X_{\tau + i} = z_i \text{ for } 1 \le i \le m) = \mathbb{P}(A, \tau < \infty, X_\tau = y) \, \mathbb{P}_y(X_i = z_i \text{ for } 1 \le i \le m) . $$
:::

::: exercise exr:mkv-grid-route {level=3}
本习题从P1第5章的伯努利网格出发，用另一种方法证明@thm:mkv-poisson-increments。对$m \ge 1$，在每个小区间$((j-1)/m, j/m]$中抛一枚成功概率为$\lambda / m$的硬币。设$N^{(m)}_t$统计区间$[0, t]$内各小区间中成功的次数，设$T^{(m)}_n$为第$n$次成功所在小区间的右端点。

1. 证明对于$0 = t_0 < t_1 < \cdots < t_k$，$N^{(m)}$的增量在分布上收敛到独立的$\operatorname{Poisson}(\lambda (t_i - t_{i-1}))$变量（P1，@thm:poisson-limit）。
2. 证明$(T^{(m)}_1, \ldots, T^{(m)}_K)$依分布收敛于@eq:mkv-gaps的到达时间$(T_1, \ldots, T_K)$，对每个$K$。
3. 推导由 @eq:mkv-gaps 构建的过程的 @def:mkv-poisson-process 的第2和第3部分，使用 @thm:wconv-portmanteau。
:::

::: exercise exr:mkv-colouring {level=3}
证明着色定理。一个强度为 $\lambda$ 的泊松过程中的每个点被赋予一种 $m$ 种颜色，赋予每种颜色的概率为 $p_1, \ldots, p_m$，且相互独立。证明具有 $m$ 种颜色的点构成强度为 $p_1 \lambda, \ldots, p_m \lambda$ 的独立泊松过程。
:::

::: exercise exr:mkv-finite-queue {level=3}
1. 设$Q$是有限集合$S$上的Q矩阵，且$\pi Q = 0$。证明对每个$C \subseteq S$，$C$的流出量等于流入量：$\sum_{x \in C, \, y \notin C} \pi(x) q(x, y) = \sum_{x \notin C, \, y \in C} \pi(x) q(x, y)$。由此推出@prop:mkv-birth-death-stationary在$\{0, \ldots, N\}$上满足$C = \{0, \ldots, k\}$。
2. M/M/1/N 队列拒绝到达时系统中已有$N$位顾客的顾客。求其平稳分布$\pi_N$，即顾客被拒绝的平稳概率，并求当$N \to \infty$趋于无穷时$\pi_N$在$\rho < 1$下的极限。当$\lambda = \mu$时，分布是什么？
:::

::: exercise exr:mkv-erlang1909 {level=4 source=erlang1909}
阅读埃尔朗1909年的关于电话呼叫的论文。他假设呼叫的时间服从什么分布？他证明了在某个时间区间内呼叫的数量具有什么性质？用 @def:mkv-poisson-process 和 @thm:mkv-poisson-increments 重新表述他的结论。
:::

::: exercise exr:mkv-kolmogorov1931 {level=4 source=kolmogorov1931b}
Kolmogorov 1931年的论文用转移函数建立了连续时间过程。找出文中的前向方程和后向方程，并与@prop:mkv-forward-backward比较。他对转移函数提出了哪些条件？
:::

::: exercise exr:mkv-gillespie-compute {level=2 compute=true}
使用`Gillespie`、`TimeFractions`和`Stationary`中的`examples/P3/markov`，结合@eq:mkv-q3的Q矩阵。

1. 从状态$1$（在 Go 中索引为$0$）出发，用种子$1$到$5$运行链直到$T = 10^4$，并将时间占比与$\pi$比较。
2. 计算每单位时间的跳跃次数，并与$\sum_x \pi(x) q(x)$比较。
3. 重复第1部分，使用$T = 10^2$、$10^3$和$10^5$。最大误差如何随$T$变化？
:::

::: exercise exr:mkv-lean-poisson-sum {level=2 lean=true}
Mathlib 证明了两个相互独立的泊松变量之和仍服从泊松分布，其参数为`ProbabilityTheory.IndepFun.hasLaw_add_poissonMeasure`。由@prop:mkv-superposition可知，这正是两个合并过程在时刻$1$的计数。请证明速率分别为$2$和$3$的情形。

```lean
open MeasureTheory ProbabilityTheory Real
open scoped NNReal Nat

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {X Y : Ω → ℕ}
    (hXY : IndepFun X Y P) (hX : HasLaw X Po(2) P) (hY : HasLaw Y Po(3) P) (k : ℕ) :
    P.real {ω | X ω + Y ω = k} = exp (-5) * 5 ^ k / k ! := by
  sorry
```
:::
