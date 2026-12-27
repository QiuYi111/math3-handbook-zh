---
title: 练习
---

::: exercise exr:cmc-rain-spells-law {level=1}
在雨链 @eq:cmc-rain-chain 中，一段湿期是指连续湿天的极大段。

1. 求湿期长度的分布及其均值。把该均值与记录中 $263$ 个完整湿期的均值 $1.97$ 比较。
2. 对干期做同样的计算，并与记录中 $241$ 个完整干期的均值 $7.17$ 比较。
3. 记录中最长的干期有 $44$ 天。求链中一段干期持续 $44$ 天或更长的概率，以及 $241$ 段干期中这类干期的期望个数。
:::

::: exercise exr:cmc-walk-transient {level=1}
设 $0 < p < 1$，其中 $p \ne \frac12$，并令 $q = 1 - p$。对 $\mathbb{Z}$ 上满足 $P(x, x + 1) = p$ 和 $P(x, x - 1) = q$ 的游走，证明 $P^{2n}(0, 0) = \binom{2n}{n} (pq)^n \le (4pq)^n$。用 @thm:recurrence-criterion 推出该游走是暂留的，不用强大数律。
:::

::: exercise exr:cmc-two-step {level=1}
设$(X_n)$为降雨链@eq:cmc-rain-chain。证明$Y_n = X_{2n}$是一个马尔可夫链，其转移矩阵为$P^2$。求出$P^2(0, 1)$和$P^2(1, 1)$，并证明$Y$与$X$具有相同的平稳分布。
:::

::: exercise exr:cmc-finite-recurrent {level=1}
设$P$是有限集$S$上的一个链。

1. 证明至少有一个状态是常返的。
2. 证明每个闭类是常返的。
3. 由 @thm:cmc-positive-recurrence 和 @thm:stationary-exists-unique 推出，$S$ 上不可约的链是正常返的。
:::

::: exercise exr:cmc-reflected-walk {level=2}
设 $P$ 为反射游走 @eq:cmc-reflected-walk。

1. 设 $p > \frac12$。让游走在 $\mathbb{Z}$ 上按 @prop:cmc-transient-invariant、用同样的步长运行。证明反射游走至少一样高，并推出它是暂留的。
2. 设 $p = \frac12$，令 $(S_n)$ 为 $\mathbb{Z}$ 上的简单随机游走。定义 $g(x) = x$，当 $x \ge 0$；定义 $g(x) = -1 - x$，当 $x < 0$。证明 $g(S_n)$ 是反射游走。
3. 推出：当 $p = \frac12$ 时，反射游走是常返的，且计数测度是不变测度。证明它是零常返的。
:::

::: exercise exr:cmc-ehrenfest {level=3 source=ehrenfest1907}
在有$N$个球的厄恩费斯特链中，状态是第一个容器中的球数。每一步中，均匀地选择一个$N$个球并将其移到另一个容器。其平稳分布为$\pi(k) = \binom{N}{k} 2^{-N}$（@ex:markov-ehrenfest-stationary）。

1. 求到 $N$ 和到 $N/2$ 的平均返回时间，其中 $N$ 为偶数。
2. 对 $N = 10$，把两者分别与 $3000$ 次回到 $10$ 的模拟均值 $1023.0$、以及 $10^5$ 次回到 $5$ 的模拟均值 $4.06$ 比较。
3. 对每秒走一步的 $N = 100$，回到 $N$ 的平均返回时间是多少年？
:::

::: exercise exr:cmc-dry-counter {level=2}
设 $(X_n)$ 为从湿天开始的雨链，即 $X_0 = 1$，令 $Z_n$ 为自上次湿天以来的干天数，当第 $n$ 天为湿天时 $Z_n = 0$。

1. 证明 $(Z_n)$ 是 $\mathbb{N}$ 上的马尔可夫链，且对 $k \ge 1$ 有 $P(0, 0) = 1 - b$、$P(0, 1) = b$、$P(k, 0) = a$ 和 $P(k, k + 1) = 1 - a$。
2. 求其平稳分布，并验证 $\pi(0) = 269/1343$。
3. 求$Z_n$的平稳均值。
:::

::: exercise exr:cmc-all-invariant {level=2}
对 $\mathbb{Z}$ 上按 $p \ne \frac12$ 的 @prop:cmc-transient-invariant 游走，证明每个不变测度都是 $\alpha \lambda_1 + \beta \lambda_2$，其中 $\alpha, \beta \ge 0$。当 $p = \frac12$ 时有什么变化？
:::

::: exercise exr:cmc-lazy {level=2}
设$P$在$S$上不可约。

1. 若$P(x, x) > 0$对一个$x$成立，则$P$是无周期的。
2. 设 $Q = \frac12 (I + P)$。证明 $Q$不可约且无周期性，并且 $\pi Q = \pi$当且仅当 $\pi P = \pi$。
3. 设 $P$ 正常返，平稳分布为 $\pi$。推出对一切 $x, y$ 都有 $Q^n(x, y) \to \pi(y)$，即使 $P$ 是周期的。
:::

::: exercise exr:cmc-descent {level=2}
设 $P$ 为 $p < \frac12$ 时的反射游走 @eq:cmc-reflected-walk，并令 $k \ge 1$。

1. 证明在 $\tau_0$ 之前，从 $k$ 出发的游走与 $\mathbb{Z}$ 上的游走走法相同。
2. 利用 Wald 的恒等式（@thm:mart-wald）证明 $\mathbb{E}_k[\tau_0] = k / (1 - 2p)$。
3. 验证这与 @eq:cmc-reflected-m0 一致，并与 @pit:cmc-slow-start 中 $200$ 步的情况一致。
:::

::: exercise exr:cmc-pairs {level=3}
设 $P$ 在 $S$ 上不可约且正常返，平稳分布为 $\pi$，并令 $S_2 = \{(x, y) : P(x, y) > 0\}$。

1. 证明$Y_k = (X_k, X_{k+1})$是在$S_2$上的不可约链，其平稳分布为$\pi_2(x, y) = \pi(x) P(x, y)$。
2. 推出：对每个有界 $g$，从任一初始状态出发，都有 $\frac1n \sum_{k < n} g(X_k, X_{k+1}) \to \sum_{x, y} \pi(x) P(x, y) \, g(x, y)$ 几乎必然成立。
3. 令 $N_n(x, y)$ 计数在 $k < n$ 时从 $x$ 到 $y$ 的步数，并令 $N_n(x) = \sum_y N_n(x, y)$。证明 $N_n(x, y) / N_n(x) \to P(x, y)$。解释这为何能说明 @sec:cmc-opening 中的估计 $a$ 和 $b$。
4. 对雨链，把 $\pi_2(0, 0)$ 与记录中 $2678$ 个连续对里全干对所占的比例比较。为什么这种吻合不能检验模型？
:::

::: exercise exr:cmc-birth-death-recurrence {level=3}
设 $P$ 为生灭链 @eq:cmc-birth-death，其中对 $k \ge 0$ 有 $p_k > 0$，对 $k \ge 1$ 有 $q_k > 0$。令 $\rho_0 = 1$，并令 $\rho_j = \prod_{i=1}^{j} q_i / p_i$。

1. 设 $\varphi(k) = \sum_{j < k} \rho_j$。证明 $P\varphi(k) = \varphi(k)$ 对于 $k \ge 1$ 成立。
2. 设 $0 < k < n$。证明 $\mathbb{P}_k(\tau_0 < \tau_n) = 1 - \varphi(k) / \varphi(n)$。
3. 推出：该链常返当且仅当 $\sum_j \rho_j = \infty$。
4. 把这用于反射游走，并与 @exr:cmc-reflected-walk 比较。
:::

::: exercise exr:cmc-product-walks {level=3}
设$X^1, X^2, X^3$为在$\mathbb{Z}$上的独立简单随机游走，从$0$出发，且$u_n = \binom{2n}{n} 4^{-n}$。

1. 证明$(X^1_n, X^2_n)$是定义在$\mathbb{Z}^2$上的马尔可夫链，且其在时间$2n$处于$(0, 0)$的概率为$u_n^2$。
2. 用 @eq:cmc-srw-tail 证明该链在其所在的类上常返。
3. 证明$(X^1_n, X^2_n, X^3_n)$是瞬态的。
4. 这对链在 $\mathbb{Z}^2$ 上不可约。求 $(0, 0)$ 所在的类。
5. 证明这对链在这个类上不可约且零常返，但它的两个独立副本的乘积链是暂留的。因此，两个零常返链的乘积可以是暂留的。
:::

::: exercise exr:cmc-ratio-limit {level=3}
设 $P$ 不可约且常返（正常返或零常返），固定 $x$。令 $V_y(n)$ 计数 $k < n$ 中满足 $X_k = y$ 的次数。

1. 证明 $V_y(n) / V_x(n) \to \mu_x(y)$ 在 $\mathbb{P}_x$ 下几乎必然成立，其中游程测度为 @eq:cmc-excursion-measure。
2. 对 $\mathbb{Z}$ 上的简单随机游走，推出对每个 $y$ 都有 $V_y(n) / V_0(n) \to 1$，尽管 $V_y(n) / n \to 0$。
3. 设 $P$ 是零常返的。由第 1 部分推出 $V_x(n)/n \to 0$ 在 $\mathbb{P}_x$ 下几乎必然成立，而不必用 @prop:slaw-infinite-mean。
:::

::: exercise exr:cmc-doeblin1938 {level=4 source=doeblin1938}
有限链的耦合论证通常归功于多布林 [@doeblin1938]。设 $P$ 是有限集上的链，其平稳分布为 $\pi$，并假设某个幂次 $P^m$ 的所有元素均为正。独立运行两条链，一条从 $x$ 出发，一条从 $\pi$ 出发，直到它们首次相遇，之后一起运行。证明对某个 $\varepsilon > 0$ 有 $d_{TV}(P^n(x, \cdot), \pi) \le (1 - \varepsilon)^{\lfloor n/m \rfloor}$。证明中哪一步需要有限状态空间？证明 @thm:cmc-convergence 又用什么代替了这一点？
:::

::: exercise exr:cmc-kac1947 {level=4 source=kac1947}
本题公式出自 Kac [@kac1947]。设 $X_0, X_1, \ldots$ 是取值于可数集 $S$ 的平稳序列，且 $A \subseteq S$ 满足 $\mathbb{P}(X_0 \in A) > 0$。假设几乎每条路径都访问 $A$。令 $r = \min\{n \ge 1 : X_n \in A\}$。

1. 证明$\mathbb{E}[r \mid X_0 \in A] = 1/\mathbb{P}(X_0 \in A)$。使用$b_n = \mathbb{P}(X_0 \notin A, \ldots, X_{n-1} \notin A)$。
2. 证明在没有“几乎每条路径都访问$A$”这一假设的情况下，该公式不成立。使用常数序列$0$和$1$的等概率混合，取$A = \{1\}$。
3. 推导@eq:cmc-kac，并将公式应用于@exr:cmc-ehrenfest。
:::

::: exercise exr:cmc-winters-compute {level=2 compute=true}
使用`examples/P4/chains`中的`SimulateWinters`、`Spells`和`Mean`，取$a = 269/2148$和$b = \frac12$。取记录中$30$个冬天的长度，每个冬天为$90$或$91$天。

1. 取种子$11$，抽取$1000$组、每组$30$个冬天，求出每组中完整干旱期的均值。求这$1000$个数的均值和标准差。
2. 求均值不超过$7.17$的组所占的比例。对模型来说，这个记录是否异常？
3. 解释为什么完整干旱期的均值小于$1/a$。
:::

::: exercise exr:cmc-lean-reversible {level=2 lean=true}
Mathlib 将可逆核定义为`ProbabilityTheory.Kernel.IsReversible`，并用`Kernel.IsReversible.invariant`证明可逆测度是不变的。对核来说，这就是@prop:detailed-balance-stationary。证明两步核的可逆测度也是不变的，并把不变性写成积分形式。

```lean
import Mathlib.Probability.Kernel.Invariance
open MeasureTheory ProbabilityTheory

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) : (κ ∘ₖ κ).Invariant π := by
  sorry

example {α : Type*} [MeasurableSpace α] (κ : Kernel α α) [IsMarkovKernel κ] (π : Measure α)
    (h : κ.IsReversible π) (s : Set α) (hs : MeasurableSet s) : ∫⁻ x, κ x s ∂π = π s := by
  sorry
```
:::
