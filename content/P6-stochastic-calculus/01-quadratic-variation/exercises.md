---
title: 练习
---

::: exercise exr:qvs-smooth-sums {level=1}
设$f$在$[0, t]$上具连续导数。利用中值定理可得$Q(f, \pi) \le t \lvert \pi \rvert \max_{[0, t]} (f')^2$，因此当$\lvert \pi \rvert \to 0$时，有$Q(f, \pi) \to 0$。对于将$\pi_n$等分为$n$份的划分，有$n \, Q(f, \pi_n) \to t \int_0^t f'(s)^2 \, ds$。
:::

::: exercise exr:qvs-scaling {level=1}
设$M$为连续局部鞅，$c$为常数。证明$\langle cM \rangle = c^2 \langle M \rangle$和$\langle M + c \rangle = \langle M \rangle$。
:::

::: exercise exr:qvs-bounded-martingale {level=1}
证明@prop:qvs-supermartingale的第一部分：一个连续局部鞅$M$，满足对所有$t$有$\lvert M_t \rvert \le Y$，且对一个可积的$Y$，是鞅。
:::

::: exercise exr:qvs-independent {level=1}
设$B^1$和$B^2$为滤子下的独立布朗运动，如同@ex:qvs-correlated所述。证明$(B^1 + B^2)/\sqrt2$和$(B^1 - B^2)/\sqrt2$为滤子下的布朗运动，并推得$\langle B^1, B^2 \rangle = 0$。
:::

::: exercise exr:qvs-bounded-below {level=2}
证明 @prop:qvs-supermartingale 的第 2 部分：若 $M$ 是一个连续局部鞅，且 $M_0$ 可积，且对所有 $t$ 有 $M_t \ge -c$，则 $M$ 是一个超级鞅。由此推得 $\mathbb{E}[1/\lvert B_t \rvert] \le 1$ 在 @ex:qvs-inverse-norm 中无需使用该公式。
:::

::: exercise exr:qvs-stopped-bracket {level=2}
设$M$为连续局部鞅，$\tau$为停止时间。证明$\langle M^\tau \rangle = \langle M \rangle^\tau$，即$\langle M^\tau \rangle_t = \langle M \rangle_{\tau \wedge t}$。
:::

::: exercise exr:qvs-polarization {level=2}
设$M$、$M'$和$N$为连续局部鞅，$a, b$为常数。利用@prop:qvs-covariation-properties的第一部分，证明$\langle aM + bM', N \rangle = a \langle M, N \rangle + b \langle M', N \rangle$。推得$\langle M + N \rangle = \langle M \rangle + 2 \langle M, N \rangle + \langle N \rangle$。
:::

::: exercise exr:qvs-correlated {level=2}
在@ex:qvs-correlated中，证明$W = \rho B^1 + \sqrt{1 - \rho^2} \, B^2$对于该滤子是布朗运动。求$\langle W, B^1 \rangle$、$\langle W - \rho B^1 \rangle$，以及$W_t$与$B^1_t$的相关性。
:::

::: exercise exr:qvs-stopped-h2 {level=2}
设$M$为一个连续局部鞅，且满足$M_0 = 0$，设$\tau$为一个停止时间。

1. 证明$M^\tau \in \mathbb{H}^2$当且仅当$\mathbb{E}[\langle M \rangle_\tau] < \infty$，其中$\langle M \rangle_\tau = \langle M \rangle_\infty$在$\{\tau = \infty\}$上成立。
2. 设 $\tau = \inf\{t : B_t = 1\}$。证明 $B^\tau \notin \mathbb{H}^2$，并推导 $\mathbb{E}[\tau] = \infty$。
:::

::: exercise exr:qvs-poisson-rate-three {level=2}
设$N$为速率$3$和$M_t = N_t - 3t$的泊松过程，如@sec:qvs-poisson所示。

1. 求$\langle M \rangle_1$，以及$[M]_1$的均值和方差。
2. 在一条带有$N_1 = 6$的路径上，每一次跳跃都落在其自身所属的$\pi_n$分区中，该分区是将$[0, 1]$等分为$n$份的划分，当$n$足够大时成立。求出此类$n$的$Q(M, \pi_n)$。Go包提供了$3.3000$、$5.7300$和$5.9730$，分别对应于$n = 10$、$100$和$1000$在该路径上的值；验证这些结果。
:::

::: exercise exr:qvs-progressive {level=2}
证明@prop:qvs-continuous-progressive的第一部分：连续适配过程是渐进的。用将$[0, t]$划分为$n$等份的分法，构造一个在每一份上恒定的进程，其值取自每段右端点处的$X$，来近似$X$。
:::

::: exercise exr:qvs-square-plus-t {level=2}
设 $X_t = B_t^2 + t$。

1. 求$X$的局部鞅部分和有限变差部分。$X$是局部鞅吗？
2. 证明$B_t^3 - 3t B_t$和$t B_t - \int_0^t B_s \, ds$是鞅，并推导出$\langle X, B \rangle_t = 2 \int_0^t B_s \, ds$。
:::

::: exercise exr:qvs-converges {level=3}
1. 设$M$为连续局部鞅，且$M_0$可积，且对所有$t$有$M_t \ge -c$。证明$M_t$几乎必然收敛于一个可积极限，当$t \to \infty$趋于无穷。
2. 设 $\tau = \inf\{t : B_t = -1\}$ 和 $M = 1 + B^\tau$。证明 $M$ 是一个非负鞅，满足 $M_0 = 1$ 和 $M_\infty = 0$。因此，第1部分中的收敛性在 $L^1$ 中不一定成立。
:::

::: exercise exr:qvs-kw-holder {level=3}
设 $p, q > 1$与 $\frac1p + \frac1q = 1$，且设 $H$和 $K$为可测过程（在 $(s, \omega)$上联合可测，例如是渐进可测的）。在 @thm:qvs-kunita-watanabe的其他假设下，证明
$$ \mathbb{E} \int_0^\infty \lvert H_s K_s \rvert \, \lvert d\langle M, N \rangle_s \rvert \le \Big\lVert \Big( \int_0^\infty H_s^2 \, d\langle M \rangle_s \Big)^{1/2} \Big\rVert_p \, \Big\lVert \Big( \int_0^\infty K_s^2 \, d\langle N \rangle_s \Big)^{1/2} \Big\rVert_q . $$
推得$\langle M, N \rangle$在$[0, \infty)$上的变化，其均值至多为$\lVert M \rVert_{\mathbb{H}^2} \lVert N \rVert_{\mathbb{H}^2}$，适用于$M, N \in \mathbb{H}^2$。
:::

::: exercise exr:qvs-stopping-contraction {level=3}
设 $M \in \mathbb{H}^2$，设 $\tau$ 为一个停止时间。

1. 证明$M_{\tau \wedge t} = \mathbb{E}[M_\infty \mid \mathcal{F}_{\tau \wedge t}]$，并在$L^2$中将$M_{\tau \wedge t} \to M_\tau$表示为$t \to \infty$，其中$M_\tau = M_\infty$在$\{\tau = \infty\}$上。
2. 证明$M^\tau$和$M - M^\tau$属于$\mathbb{H}^2$，且相互正交，因此得$\lVert M \rVert_{\mathbb{H}^2}^2 = \lVert M^\tau \rVert_{\mathbb{H}^2}^2 + \lVert M - M^\tau \rVert_{\mathbb{H}^2}^2$，停止过程在$\mathbb{H}^2$上是压缩的。
:::

::: exercise exr:qvs-morters2010 {level=4 source=morters2010}
证明：几乎必然存在从该路径中选取的$[0, 1]$的分割$\pi_n$，使得$\lvert \pi_n \rvert \to 0$且$Q(B, \pi_n) \to \infty$。所以@thm:qvs-bracket中的极限需要事先固定的分割。在每个固定时刻使用@cor:bpth-local-lil，再用富比尼定理，可找到几乎必然地具有满测度的一组时刻，在这些时刻上，对任意小的$h$，都有$(B_{s+h} - B_s)^2 \ge K h$。然后用维塔利覆盖引理（@thm:ldiff-vitali-lemma）选取两两不相交的区间。这一评注见 Mörters 和 Peres 的书@morters2010。
:::

::: exercise exr:qvs-compute-sums {level=2 compute=true}
使用 Go 语言包，在网格上绘制 $1000$ 布朗路径，网格包含 $[0, 1]$ 步，计算 $1000$ 分成 $Q(B, \pi_n)$、$n = 10$、$100$ 和 $1000$ 等份的分段和。将每组和的样本均值与样本标准差与 $1$ 和 $\sqrt{2/n}$ 进行比较。
:::

::: exercise exr:qvs-lipschitz-lean {level=2 lean=true}
在Lean中证明：对于一个在$[0, t]$上$L$-Lipschitz的函数$f$，以及一个步长不超过$\delta$的划分$0 = x_0 \le x_1 \le \cdots \le x_n = t$，函数$f$的平方增量之和不超过$L^2 t \delta$。

```lean
import Mathlib

open Finset

theorem sum_sq_le (f : ℝ → ℝ) (L t δ : ℝ) (n : ℕ) (x : ℕ → ℝ)
    (hf : ∀ y ∈ Set.Icc 0 t, ∀ z ∈ Set.Icc 0 t, |f y - f z| ≤ L * |y - z|)
    (hx : Monotone x) (h0 : x 0 = 0) (hn : x n = t)
    (hδ : ∀ k < n, x (k + 1) - x k ≤ δ) :
    ∑ k ∈ range n, (f (x (k + 1)) - f (x k)) ^ 2 ≤ L ^ 2 * t * δ := by
  sorry
```
:::

## 谈谈它

- 布朗运动的括号是$t$，它是每个时间点上的一个数值；而一般连续局部鞅的括号是随机的。随机括号说明了路径的什么特性？
- 为什么@thm:qvs-fv-constant需要连续性？其证明过程中哪一步对补偿泊松过程失效？
- 局部鞅与鞅的区别仅在于可积性。本章中，过程或其括号的什么界限使局部鞅变为鞅？
- 路径平方和给出$\sigma^2$在@ex:qvs-semimartingale-examples中，但不能得到漂移$\mu$。要从一条路径估计$\mu$，需要什么？
