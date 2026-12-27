---
title: 练习
---

::: exercise exr:ctm-max-numbers {level=1}
计算 $\mathbb{P}(M_1 > 1)$、$\mathbb{P}(M_4 > 1)$ 和 $\mathbb{P}(M_1 > 1 \mid B_1 = 0)$ 的值，对应 $M_t = \max_{s \le t} B_s$。
:::

::: exercise exr:ctm-exit-numbers {level=1}
设 $X_t = B_t + t$。求从起点 $0$ 出发，$X$ 离开 $(-1, 2)$ 的停止时间的均值，并与无漂移时的均值比较。
:::

::: exercise exr:ctm-one-martingale {level=1}
用鞅导出：当 $\mu \ne 0$ 时，$B_t + \mu t$ 先到达 $a$ 而非 $-b$ 的概率。为什么尽管该鞅变成常数，$\mu \to 0$ 仍不影响结果？求 $b \to \infty$ 的极限，对 $\mu$ 的两种符号都求。
:::

::: exercise exr:ctm-hitting {level=2}
设$X$在$\mathbb{R}^d$中具有连续路径。

1. 设 $G$ 是开集，且 $\emptyset \ne G \ne \mathbb{R}^d$，令 $F_n$ 为到 $G$ 的补集的距离至少为 $\frac1n$ 的点集。证明 $T_{F_n} \downarrow T_G$。由第一部分推出 @prop:ctm-hitting-times 的第2部分。
2. 设$\Omega$为在时间$0$时取值为$0$、在时间$X_t(w) = w(t)$时取值为$\mathcal{F}_t = \sigma(X_u : u \le t)$的连续路径空间。证明$T_{(1, \infty)}$不是$(\mathcal{F}_t)$的停时。
:::

::: exercise exr:ctm-drift-passage {level=2}
设$\mu > 0$、$X_t = B_t + \mu t$和$T = \inf\{t : X_t = a\}$，并有$a > 0$。

1. 证明 $\mathbb{E}[T] = a/\mu$。
2. 证明 $\mathbb{E}[e^{-\lambda T}] = e^{-a(\sqrt{\mu^2 + 2 \lambda} - \mu)}$ 对于 $\lambda \ge 0$。
3. 求 $\operatorname{Var}(T)$。
:::

::: exercise exr:ctm-maximum-process {level=2}
1. 求 $\mathbb{E}[M_t]$ 和 $\operatorname{Var}(M_t)$。
2. 证明：对每个固定的 $t$，$M_t - B_t$ 与 $\lvert B_t \rvert$ 同分布；可从 $t$ 起倒着看路径来证。
3. 计算 $\mathbb{E}[M_t (M_t - B_t)]$。$M_t$与$M_t - B_t$是否独立？
:::

::: exercise exr:ctm-cauchy {level=2}
1. 设 $T, T'$ 相互独立，$T_1$ 同分布。证明 $\frac14 (T + T')$ 与 $T_1$ 同分布。当 $n \to \infty$ 时，这 $n$ 个独立副本的均值会怎样？
2. 设$(X, Y)$为从$0$出发的平面布朗运动，且设$T_a = \inf\{t : X_t = a\}$。证明$Y_{T_a}$具有密度$\frac{a}{\pi (a^2 + y^2)}$。
:::

::: exercise exr:ctm-next-zero {level=2}
1. 证明对$0 < s < t$，$\mathbb{P}(B \text{ has no zero in } [s, t]) = \frac2\pi \arcsin \sqrt{s/t}$。
2. 设$d_1 = \inf\{t \ge 1 : B_t = 0\}$。求$1/d_1$的分布，并求$\mathbb{E}[d_1]$。$d_1$是停时吗？
:::

::: exercise exr:ctm-optional-ui {level=3}
所有过程都具有右连续路径。

1. 设$M$为一致可积鞅，极限为$M_\infty$，设$\sigma \le \tau$是关于$(\mathcal{F}_{t+})$的停时，取值于$[0, \infty]$。证明$\mathbb{E}[M_\tau \mid \mathcal{F}_{\sigma+}] = M_\sigma$几乎必然成立。
2. 设$X$为适配且可积的，对每个停时$\tau$，有$\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$，且$(\mathcal{F}_t)$至多取两个值。证明$X$是鞅。
:::

::: exercise exr:ctm-not-strong {level=3}
设$\xi$为速率$1$的指数分布，设$X_t = \max(t - \xi, 0)$具有自然滤子。

1. 证明对$s < t$，给定$\mathcal{F}_s$时$X_t$的条件分布只依赖于$X_s$，并求出它。
2. 证明$\xi$是$(\mathcal{F}_{t+})$的停时，且$X$在时刻$\xi$不会从状态$X_\xi$重新开始。
3. 证明@thm:ctm-strong-markov中的哪一步对$X$不成立？
:::

::: exercise exr:ctm-two-levels {level=3}
设$a, b > 0$，设$T$为$T_a$之后首次满足$B$为$-b$的时刻。

1. 用强马尔可夫性质和一个反射方法，证明$T$服从$T_{2a+b}$的分布。
2. 证明 $2 \, \mathbb{P}(M_t \ge a) - 2 \, \mathbb{P}(M_t \ge 3a) \le \mathbb{P}(\max_{s \le t} \lvert B_s \rvert \ge a) \le 2 \, \mathbb{P}(M_t \ge a)$。
3. 给出$a = t = 1$的两个界限。
:::

::: exercise exr:ctm-closest {level=3}
设$B$是定义在$\mathbb{R}^d$上的布朗运动，起始于$x \ne 0$。

1. 设$d = 3$。证明$\inf_t \lvert B_t \rvert / \lvert x \rvert$在$(0, 1)$上服从均匀分布。
2. 设$d = 2$，$0 < r < \lvert x \rvert$。则$S_r < \infty$几乎必然成立。证明$\mathbb{E}_x[S_r] = \infty$。
3. 设$d = 2$。证明几乎必然有$\liminf_t \lvert B_t \rvert = 0$和$\limsup_t \lvert B_t \rvert = \infty$。
:::

::: exercise exr:ctm-hunt {level=4 source=hunt1956}
1. 查 Hunt 在其论文 [@hunt1956] 中如何表述在随机时刻的马尔可夫性质。他允许哪些时刻？过去的 σ-代数是什么？
2. 设$X$为路径都右连续且左极限存在的莱维过程，设$\tau < \infty$为关于$X$的滤子$(\mathcal{F}_{t+})$的停时。证明$(X_{\tau + t} - X_\tau)_{t \ge 0}$与$X$同分布，且与$\mathcal{F}_{\tau+}$独立。
3. 速率为$1$的泊松过程$(N_t)$在$J$发生第一次跳跃。第2部分在$\tau = J$处说了什么？为什么在$1$之前的最后一次跳跃处它没有说明什么？
:::

::: exercise exr:ctm-kakutani {level=4 source=kakutani1944}
设$U$为平面上的有界区域，$\tau$为退出时间，$A \subseteq \partial U$为博雷尔集。对$z \in U$令$\omega(z) = \mathbb{P}_z(B_\tau \in A)$。

1. 证明从$U$中以$z$为圆心的每个闭圆盘出发、退出时间为$\sigma$时，$\omega$满足$\omega(z) = \mathbb{E}_z[\omega(B_\sigma)]$，且$\omega$连续。
2. 证明 $\omega$ 在 $U$ 上恒等于 $0$ 或在 $U$ 上恒为正。
3. 求环域$r < \lvert z \rvert < R$及内圆$A$的$\omega$。当$r \to 0$时会怎样？
4. 查阅 Kakutani 的论文 [@kakutani1944]。他假设区域具有什么性质？
:::

::: exercise exr:ctm-compute {level=2 compute=true}
模拟$10^5$条路径，分别用@alg:ctm-last-zero和$100$步。把十类中最后零点位置的直方图与反正弦定律比较。然后去掉对`Crosses`的调用，只统计网格时刻之间的符号变化。各类会向哪个方向移动？为什么？
:::

::: exercise exr:ctm-lean {level=2 lean=true}
在Lean中证明：若$B$是布朗运动，则$-B$也是布朗运动。Mathlib中定义了谓词`IsBrownianReal`，并提供了一个关于它的引理。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (B : ℝ≥0 → Ω → ℝ) (hB : IsBrownianReal B P) :
    IsBrownianReal (-B) P := by
  sorry
```
:::

::: exercise exr:ctm-enlarge {level=2}
设$M$是关于$(\mathcal{F}_t)$的鞅，且其所有路径右连续。证明$M$关于$(\mathcal{F}_{t+})$也是鞅，并且关于@sec:ctm-filtrations的扩充滤子$(\bar{\mathcal{F}}_t)$也是鞅。因此对这种鞅，通常条件不带来任何额外代价。
:::

::: exercise exr:ctm-second-moment {level=2}
设 $d = 1$、$a, b > 0$ 和 $\tau = \inf\{t : B_t \notin (-b, a)\}$。

1. 证明$B_t^4 - 6 t B_t^2 + 3 t^2$是鞅，可用指数鞅或矩方法。
2. 由$a = b$导出$\mathbb{E}[\tau^2] = \frac53 a^4$，并求$\operatorname{Var}(\tau)$。
:::
