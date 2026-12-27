---
title: 练习
---

::: exercise exr:mart-which {level=1}
设$S_n$为公平随机游走。判断下列过程是鞅、子鞅还是超鞅。

1. $S_n^2$ 和 $S_n - n$。
2. $S_n^4 - 6n S_n^2 + 3n^2 + 2n$.
3. $\max_{k \le n} S_k$.
4. $e^{S_n}$ 和 $e^{S_n} / \cosh(1)^n$。
:::

::: exercise exr:mart-hit-time {level=1}
1. 证明当$\tau$和$\sigma$是停时，$\tau + \sigma$也是停时。
2. 对于公平随机游走，设 $\lambda = \max\{n \le 10 : S_n = 0\}$。证明 $\lambda$ 不是自然滤下的停时。
:::

::: exercise exr:mart-ruin-numbers {level=1}
一位玩家在轮盘赌中下注红色，获胜的概率是$p = \frac{18}{37}$。

1. 取 $i = 10$、$N = 20$，赌注为 $1$，求 $r_{10}$ 和 $k_{10}$（见 @prop:mart-gambler-ruin）。
2. 求 $r_{50}$ 和 $k_{50}$ 对 $N = 100$ 的值。
3. 她每轮下注$10$，从$10$开始，目标为$20$。求她的破产概率，并解释结果。
:::

::: exercise exr:mart-likelihood {level=2}
设$X_1, X_2, \ldots$是独立同分布的，具有密度$f > 0$，设$g$是另一密度，且设$L_n = \prod_{k \le n} g(X_k)/f(X_k)$。

1. 证明 $(L_n)$ 是鞅，且 $\mathbb{E}[L_n] = 1$。
2. 设 $f$ 为标准正态密度，$g$ 为均值 $\theta \ne 0$、方差 $1$ 的正态密度，把 $L_n$ 写成关于 $S_n = X_1 + \cdots + X_n$ 的表达式。
3. 在第2部分中，证明 $L_n \to 0$ 几乎必然成立。
:::

::: exercise exr:mart-transform-l2 {level=2}
设 $(X_n)$ 为鞅，$(H_n)$ 可预测，且对每个 $n$，$H_n$ 和 $X_n$ 都属于 $L^2$。证明 $H \cdot X$ 是鞅。
:::

::: exercise exr:mart-polya {level=2}
在 Pólya 罐模型（@ex:mart-polya）中，证明 $\mathbb{P}(R_n = k) = \frac{1}{n + 1}$ 对 $k = 1, \ldots, n + 1$ 成立。推出 $\mathbb{E}[M_n] = \frac12$ 和 $\operatorname{Var}(M_n) = \frac{n}{12(n + 2)}$，并与用种子 $7$ 运行的结果比较。
:::

::: exercise exr:mart-ruin-drift {level=2}
设 $S_n$ 是从 $0$ 出发的随机游走，每步以概率 $p < \frac12$ 走 $+1$，以概率 $q = 1 - p$ 走 $-1$。

1. 用鞅 $(q/p)^{S_n}$ 证明该随机游走曾到达 $b \ge 1$ 的概率为 $(p/q)^b$。
2. 使用@thm:mart-wald证明首次到达$-1$的时间具有期望值$\frac{1}{q - p}$。首先证明该期望值是有限的。
:::

::: exercise exr:mart-lundberg {level=2}
设$Z_1, Z_2, \ldots$相互独立同分布，服从$\mathbb{E}[e^{R Z_1}] = 1$，其中存在$R > 0$，且设$W_k = Z_1 + \cdots + Z_k$。证明卢恩伯格界$\mathbb{P}(W_k > u \text{ for some } k) \le e^{-Ru}$的上界为@prop:ldev-lundberg，利用鞅$e^{R W_k}$和@thm:mart-optional-stopping在有界时间上的性质。
:::

::: exercise exr:mart-azuma-lcs {level=2}
设$L_n$为两个各自由$n$个独立字母组成的词的最长公共子序列的长度。证明$\mathbb{P}(\lvert L_n - \mathbb{E}[L_n] \rvert \ge s) \le 2 e^{-s^2/(4n)}$。
:::

::: exercise exr:mart-doob-l1 {level=3}
设$S_n$为从$1$出发的公平随机游走，设$\tau$为其首次到达$0$的时间，且$M_n = S_{\tau \wedge n}$。

1. 证明 $\mathbb{P}(\sup_n M_n \ge m) = \frac1m$ 对于 $m \ge 1$，并且 $\mathbb{E}[\sup_n M_n] = \infty$。
2. 推导出不存在常数$C$使得$\mathbb{E}[\max_{k \le n} \lvert M_k \rvert] \le C \, \mathbb{E}\lvert M_n \rvert$对所有鞅和所有$n$成立。
:::

::: exercise exr:mart-mcdiarmid {level=3}
1. 设$(M_n)$为一个鞅，且$D_k = M_k - M_{k-1}$位于$[A_k, A_k + c_k]$中，其中$A_k$是$\mathcal{F}_{k-1}$可测的。使用Hoeffding引理（P1，@lem:lln-hoeffding-lemma）的证明，证明$\mathbb{P}(M_n - M_0 \ge s) \le \exp(-2s^2 / \sum_k c_k^2)$。
2. 推导@prop:mart-azuma第2部分中$Z - \mathbb{E}[Z]$的相同上界。你可以假设每个$E_k$为有限值。
:::

::: exercise exr:mart-exponential-hitting {level=3}
设$\tau$为从$0$出发的公平随机游走首次到达$1$的时间。

1. 对于$\theta > 0$，对$e^{\theta S_n} / \cosh(\theta)^n$应用停时定理，并证明$\mathbb{E}[s^\tau] = \frac{1 - \sqrt{1 - s^2}}{s}$在$0 < s < 1$成立。
2. 再次推导出$\tau < \infty$几乎必然成立且$\mathbb{E}[\tau] = \infty$。
:::

::: exercise exr:mart-ville1939 {level=4 source=ville1939}
1939年，让·维利的博士论文提出了“鞅”的概念，并将其用于对抗冯·米泽斯的“集体”。

1. 查找维尔莱对鞅作为投注系统的定义，并用@def:mart-martingale的语言写出它。
2. 兰兰证明了非负超级鞅$(M_n)$满足$\mathbb{P}(\sup_n M_n \ge \lambda) \le \mathbb{E}[M_0] / \lambda$。用@thm:mart-optional-stopping来证明它。
3. 兰兰序列会通过每一个可数的家庭选择规则，但赌徒仍能击败它。
:::

::: exercise exr:mart-doob1953 {level=4 source=doob1953}
多布1953年《随机过程》第七章讨论的是鞅。

1. 兰兰写道：“半鞅”和“下半鞅”。将这些词语与@def:mart-martingale中的词语对应起来。
2. 查找多布关于停时抽样的定理，并将其条件与@thm:mart-optional-stopping进行比较。
3. 本章的最大不等式是什么，并与@thm:mart-doob-maximal进行比较。
:::

::: exercise exr:mart-waiting-compute {level=2 compute=true}
使用`WaitingTime`和`Overlaps`中的`examples/P3/martingale`。

1. 求长度为$3$、共八个单词在$\{H, T\}$上的$\mathbb{E}[\tau]$。
2. 求字符串 GATTACA 在字母表 $\{A, C, G, T\}$上的平均等待时间。
3. 长度为$5$、在$\{H, T\}$上的单词中，哪一个具有最长的平均等待时间？哪一个具有最短的平均等待时间？
:::

::: exercise exr:mart-lean-optional {level=2 lean=true}
Mathlib 证明了亚鞅的@thm:mart-optional-stopping第一部分为`MeasureTheory.Submartingale.expected_stoppedValue_mono`。其中，停时取值于`WithTop ℕ`，且`stoppedValue X τ`是$X_\tau$。证明对鞅的相等关系，其中`Martingale.submartingale`和`Martingale.neg`成立。

```lean
open MeasureTheory

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} {τ σ : Ω → WithTop ℕ}
    (hX : Martingale X 𝒢 μ) (hτ : IsStoppingTime 𝒢 τ) (hσ : IsStoppingTime 𝒢 σ)
    (hle : τ ≤ σ) {N : ℕ} (hbdd : ∀ ω, σ ω ≤ N) :
    ∫ ω, stoppedValue X τ ω ∂μ = ∫ ω, stoppedValue X σ ω ∂μ := by
  sorry
```
:::
