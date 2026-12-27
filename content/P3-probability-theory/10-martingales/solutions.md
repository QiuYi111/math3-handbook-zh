---
title: 答案与解法
---

## 自我测试

::: answer chk:mart-fair-games
1. 以概率$\frac12$得到 W，以概率$\frac14$得到 LW，以概率$\frac18$得到 LLW，各赢得$1$。以概率$\frac18$得到 LLL，输掉$1 + 2 + 4 = 7$。平均收益为$\frac78 - \frac78 = 0$。
2. 在$\{\tau > n\}$上，该行走最多为$0$，且$\mathbb{E}[S_n \mathbf{1}\{\tau > n\}] = -\mathbb{P}(\tau \le n)$，这趋近于$-1$。由于$\mathbb{P}(\tau > n) \to 0$，在此事件上，该行走的平均值远低于$0$。
:::

::: answer chk:mart-martingales
1. $\mathbb{E}[(S_n + \xi)^3 \mid \mathcal{F}_n] = S_n^3 + 3 S_n$，因为$\mathbb{E}[\xi] = \mathbb{E}[\xi^3] = 0$和$\mathbb{E}[\xi^2] = 1$。所以$\mathbb{E}[S_{n+1}^3 - 3(n + 1) S_{n+1} \mid \mathcal{F}_n] = S_n^3 - 3n S_n$，它是一个鞅。$S_n^2$是下鞅，因为$\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$，而不是鞅。
2. 设$H_k$为前$k$次抛掷中正面朝上的次数，则$X_k = H_k + \frac{3 - k}{2}$。所以$X_2 = H_2 + \frac12$，$X_1 = H_1 + 1$和$X_0 = \frac32$。
3. $\mathbb{E}[X_n] = \mathbb{E}[X_0] = 0$和$X_n \ge 0$，所以$X_n = 0$几乎必然成立。
:::

::: answer chk:mart-transforms
1. $\mathbf{1}\{X_{n-1} > 0\}$是$\mathcal{F}_{n-1}$-可测的，因此是可预测的。$\mathbf{1}\{X_{n+1} > X_n\}$依赖于未来，一般甚至不是适应的。
2. 求和 $X_k^2 - X_{k-1}^2 = 2 X_{k-1} (X_k - X_{k-1}) + (X_k - X_{k-1})^2$ 至 $k \le n$。对于公平行走，平方项为 $1$，且 $(H \cdot S)_n = \frac12 (S_n^2 - n)$。
:::

::: answer chk:mart-stopping
1. $\{\tau + 1 = n\} = \{\tau = n - 1\} \in \mathcal{F}_{n-1} \subseteq \mathcal{F}_n$，所以$\tau + 1$是一个停时。$\{\tau - 1 = n\} = \{\tau = n + 1\}$在$\mathcal{F}_{n+1}$中，但一般不在$\mathcal{F}_n$中。设$\tau$为公平随机游走首次到达$1$的时刻，则$\tau - 1$不是停时。
2. 不对。最后一次出现$n$需要$X_{n+1}, \ldots, X_{10} \notin B$，而这一点在时间$n$时未知。@exr:mart-hit-time给出了一个例子。
3. $\{\tau \le \sigma\} \cap \{\tau = n\} = \{\tau = n\} \cap \{\sigma \le n - 1\}^c \in \mathcal{F}_n$.
:::

::: answer chk:mart-optional-stopping
1. 停过程有界，所以$0 = b \, \mathbb{P}(S_\tau = b) - a \, \mathbb{P}(S_\tau = -a)$，且$\mathbb{P}(S_\tau = b) = \frac{a}{a + b}$。如@prop:mart-gambler-ruin中那样，$\mathbb{E}[\tau] = \mathbb{E}[S_\tau^2] = \frac{a b^2 + b a^2}{a + b} = ab$。
2. HTTH 有重叠 $1$ 和 $4$，因此平均值是 $2 + 16 = 18$。HHTT 只有重叠 $4$，因此平均值是 $16$。
3. 第一部分不成立，因为$\tau$无界。条件（a）不成立，因为增量$2^{k-1}$无界，尽管$\mathbb{E}[\tau] = 2$。条件（b）不成立，因为在$\{\tau > n\}$上有$X_{\tau \wedge n} = 1 - 2^n$。
:::

::: answer chk:mart-wald
1. 这些骰子是独立同分布的，均值为$\frac72$，第一个$6$出现在几何分布的时间点，其均值为$6$。因此，总和的均值为$21$。
2. 上下界之比趋近于$1$，所以$\mathbb{E}[\tau] \sim a^2/\sigma^2$。
3. 设$\tau$为公平随机游走首次到达$1$的时刻，则$\tau < \infty$且$\mathbb{E}[S_\tau] = 1$，但$\mathbb{E}[\xi_1] \, \mathbb{E}[\tau] = 0 \cdot \infty = 0$。因此恒等式不成立。证明需要$\mathbb{E}[\tau] < \infty$来保证可积界$W$。
:::

::: answer chk:mart-doob
1. $\mathbb{E}[S_k^2 - S_{k-1}^2 \mid \mathcal{F}_{k-1}] = 2\mu S_{k-1} + \sigma^2 + \mu^2$。在$S_0 = 0$时，$A_n = n(\sigma^2 + \mu^2) + 2\mu \sum_{k < n} S_k$且$M_n = S_n^2 - A_n$。
2. 由@eq:mart-maximal-p与$p = 2$可知，概率至多为$\frac{1}{100}$。由@thm:mart-doob-lp知，$\mathbb{E}[\max_{k \le n} M_k^2] \le 4$。
3. $\mathbb{E}\lvert S_1 \rvert = 1$、$\mathbb{E}\lvert S_2 \rvert = \frac{2 + 0 + 0 + 2}{4} = 1$和$\mathbb{E}\lvert S_3 \rvert = \frac{2 \cdot 3 + 6 \cdot 1}{8} = \frac32$。该公式给出$1$、$1 + 0$和$1 + 0 + \frac12$。
:::

::: answer chk:mart-azuma
1. $\exp(-900/200) = e^{-4.5} = 0.0111$。精确值为$\mathbb{P}(\text{at least } 65 \text{ heads}) = 0.00176$。
2. 球离开一个箱子，该箱子可能变为空；球进入另一个箱子，该箱子可能不再为空。其他箱子保持不变，因此$Z$的变化为$-1$、$0$或$1$。
3. 如果$I$是$G$的一个最大独立集，那么$I \setminus \{v\}$在新图$G'$中是独立的。所以$\alpha(G') \ge \alpha(G) - 1$，并且由对称性得$\alpha(G) \ge \alpha(G') - 1$。
:::

## 练习题

::: solution exr:mart-which
1. $\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$，所以$S_n^2$是下鞅。$\mathbb{E}[S_{n+1} - (n + 1) \mid \mathcal{F}_n] = S_n - n - 1$，所以$S_n - n$是上鞅。两者都不是鞅。
2. $\mathbb{E}[S_{n+1}^4 \mid \mathcal{F}_n] = S_n^4 + 6 S_n^2 + 1$和$\mathbb{E}[S_{n+1}^2 \mid \mathcal{F}_n] = S_n^2 + 1$。所以该过程在时刻$n + 1$的条件期望为$S_n^4 + 6 S_n^2 + 1 - 6(n + 1)(S_n^2 + 1) + 3(n + 1)^2 + 2(n + 1)$，即$S_n^4 - 6n S_n^2 + 3n^2 + 2n$。它是一个鞅。
3. $\max_{k \le n + 1} S_k \ge \max_{k \le n} S_k$，且两者都以$n + 1$为上界。因此它是下鞅。
4. $\mathbb{E}[e^{S_{n+1}} \mid \mathcal{F}_n] = e^{S_n} \cosh 1 \ge e^{S_n}$，所以$e^{S_n}$是下鞅。@prop:mart-examples的第3部分结合因子$e^{\xi_k} / \cosh 1$使$e^{S_n} / \cosh(1)^n$成为鞅。
:::

::: solution exr:mart-hit-time
1. $\{\tau + \sigma = n\} = \bigcup_{k \le n} \{\tau = k\} \cap \{\sigma = n - k\}$，且每个集合都在$\mathcal{F}_n$中。
2. $\{\lambda = 0\}$是随机游走到时间$10$前未返回$0$的事件。它包含一条十步上行的路径，概率为$2^{-10}$，且避开$\{S_2 = 0\}$，概率为$\frac12$。因此其概率既不是$0$也不是$1$，且不属于$\mathcal{F}_0 = \{\emptyset, \Omega\}$。
:::

::: solution exr:mart-ruin-numbers
这里 $\rho = \frac{19}{18}$。

1. $r_{10} = 0.6320$ 和 $k_{10} = 97.66$。
2. $r_{50} = 0.9372$ 和 $k_{50} = 1617.7$。
3. 这是$i = 1$和$N = 2$时的游戏：$r_1 = \frac{\rho - \rho^2}{1 - \rho^2} = \frac{\rho}{1 + \rho} = \frac{19}{37} = 0.5135$。每轮平均使她损失赌注的$\frac{1}{37}$。大胆下注使庄家优势起作用的轮数更少，并降低了破产概率。
:::

::: solution exr:mart-likelihood
1. 因子$g(X_k)/f(X_k) \ge 0$是独立同分布的，均值为$\int (g/f) f \, dx = \int g \, dx = 1$。@prop:mart-examples的第3部分适用。
2. $g(x)/f(x) = e^{\theta x - \theta^2/2}$，所以 $L_n = \exp(\theta S_n - n\theta^2/2)$。
3. 由强大数定律（@thm:slaw-kolmogorov），$\frac1n \log L_n = \theta \frac{S_n}{n} - \frac{\theta^2}{2} \to -\frac{\theta^2}{2} < 0$几乎必然成立。所以$L_n \to 0$几乎必然成立，而对每个$n$有$\mathbb{E}[L_n] = 1$。
:::

::: solution exr:mart-transform-l2
乘积$H_k (X_k - X_{k-1})$由柯西-施瓦茨不等式可积，因此$H \cdot X$是适应的且可积。对可积乘积，提取已知量（@thm:cexp-properties）是有效的，由此得到$\mathbb{E}[H_{n+1} (X_{n+1} - X_n) \mid \mathcal{F}_n] = H_{n+1} \, \mathbb{E}[X_{n+1} - X_n \mid \mathcal{F}_n] = 0$。
:::

::: solution exr:mart-polya
由$n$次抽取组成、其中$k - 1$次为红色、$n - k + 1$次为蓝色的序列，每种顺序的概率都是$\frac{(k - 1)! \, (n - k + 1)!}{(n + 1)!}$，因为分子依次取$1, \ldots, k - 1$和$1, \ldots, n - k + 1$，分母依次取$2, \ldots, n + 1$。共有$\binom{n}{k - 1}$种顺序，因此有$\mathbb{P}(R_n = k) = \frac{n!}{(n + 1)!} = \frac{1}{n + 1}$。于是$\mathbb{E}[R_n] = \frac{n + 2}{2}$和$\operatorname{Var}(R_n) = \frac{(n + 1)^2 - 1}{12} = \frac{n(n + 2)}{12}$。分别除以$n + 2$和$(n + 2)^2$。当$n = 1000$时，精确值$0.5$和$0.08317$与运行结果一致，即$0.50021$和$0.08296$。
:::

::: solution exr:mart-ruin-drift
1. 设$\rho = q/p > 1$，并设$\tau$为首次到达$b$的时刻。鞅$\rho^{S_{\tau \wedge n}}$取值于$(0, \rho^b]$。在$\{\tau < \infty\}$上，它趋于$\rho^b$。在$\{\tau = \infty\}$上，由强大数定律有$S_n / n \to p - q < 0$，所以$S_n \to -\infty$且$\rho^{S_n} \to 0$。有界收敛给出$1 = \rho^b \, \mathbb{P}(\tau < \infty)$。
2. 设$\sigma$为首次到达$-1$的时刻。由于$S_n - (p - q)n$是鞅且$S_{\sigma \wedge n} \ge -1$，由@thm:mart-optional-stopping的第1部分得$(q - p) \, \mathbb{E}[\sigma \wedge n] = -\mathbb{E}[S_{\sigma \wedge n}] \le 1$。单调收敛给出$\mathbb{E}[\sigma] < \infty$。再由@thm:mart-wald得$-1 = (p - q) \, \mathbb{E}[\sigma]$。
:::

::: solution exr:mart-lundberg
$M_k = e^{R W_k}$是独立同分布因子$e^{R Z_j} \ge 0$的乘积，其均值为$1$；由@prop:mart-examples的第3部分，它是一个鞅，且$M_0 = 1$。令$\tau = \min\{k : W_k > u\}$。在@thm:mart-optional-stopping的第1部分中取有界时间$\tau \wedge n$，得到
$$ 1 = \mathbb{E}[M_{\tau \wedge n}] \ge \mathbb{E}\big[M_\tau \mathbf{1}\{\tau \le n\}\big] \ge e^{Ru} \, \mathbb{P}(\tau \le n) , $$
由于$M \ge 0$和$M_\tau > e^{Ru}$。设$n \to \infty$。
:::

::: solution exr:mart-azuma-lcs
$L_n$是$2n$个独立字母的函数。若改变一个字母，长度为$L$的公共子序列至多失去一对匹配项，因此新的$L_n$至少为$L - 1$。由对称性，$L_n$的变化至多为$1$。取$2n$个坐标和$c_k = 1$，由@prop:mart-azuma的第2部分对每个尾部得到$e^{-s^2/(4n)}$。
:::

::: solution exr:mart-doob-l1
1. $\sup_n M_n \ge m$当且仅当从$1$出发的游走先到达$m$而不是$0$时发生；由@prop:mart-gambler-ruin，该事件概率为$\frac1m$。由于$\sup_n M_n$取整数值，$\mathbb{E}[\sup_n M_n] = \sum_{m \ge 1} \frac1m = \infty$。
2. $M_n \ge 0$和$\mathbb{E}[M_n] = 1$对每一个$n$成立。由单调收敛$\mathbb{E}[\max_{k \le n} M_k] \to \infty$，因此没有常数$C$对所有$n$都成立。
:::

::: solution exr:mart-mcdiarmid
1. 由于$\mathbb{E}[D_k \mid \mathcal{F}_{k-1}] = 0$，我们几乎必然有$A_k \le 0 \le A_k + c_k$。对$x \in [A_k, A_k + c_k]$，由凸性得$e^{\theta x} \le \frac{A_k + c_k - x}{c_k} e^{\theta A_k} + \frac{x - A_k}{c_k} e^{\theta (A_k + c_k)}$。令$x = D_k$并对$\mathbb{E}[\,\cdot \mid \mathcal{F}_{k-1}]$取条件期望。右边变为Hoeffding引理证明中对每个$A_k$的值以$e^{\theta^2 c_k^2/8}$为上界的函数。由@prop:mart-azuma归纳得$\mathbb{E}[e^{\theta(M_n - M_0)}] \le e^{\theta^2 v/8}$，其中$v = \sum_k c_k^2$。在Markov不等式中取$\theta = 4s/v$得$e^{-2s^2/v}$。
2. 设$A_k = \min_y g_k(\xi_1, \ldots, \xi_{k-1}, y) - M_{k-1}$，它是有穷多个可测函数的最小值。则$D_k = g_k(\xi_1, \ldots, \xi_k) - M_{k-1}$取值于$[A_k, A_k + c_k]$，因为$g_k$在仅坐标$k$不同的两点处的取值之差至多为$c_k$。应用第1部分。
:::

::: solution exr:mart-exponential-hitting
1. $M_n = e^{\theta S_n} / \cosh(\theta)^n$是根据@prop:mart-examples的第3部分得到的鞅。由于$S_{\tau \wedge n} \le 1$，有$0 < M_{\tau \wedge n} \le e^\theta$。在$\{\tau < \infty\}$上，有$M_{\tau \wedge n} \to e^\theta \cosh(\theta)^{-\tau}$。在$\{\tau = \infty\}$上，有$M_n \le e^\theta \cosh(\theta)^{-n} \to 0$。有界收敛定理给出$\mathbb{E}[\cosh(\theta)^{-\tau}] = e^{-\theta}$，其中$s^\infty = 0$。令$s = 1/\cosh \theta$。于是$e^\theta = \frac{1 + \sqrt{1 - s^2}}{s}$，且$e^{-\theta} = \frac{1 - \sqrt{1 - s^2}}{s}$。
2. 设$s \uparrow 1$：单调收敛定理给出$\mathbb{P}(\tau < \infty) = 1$。并且$\frac{1 - s^\tau}{1 - s} = 1 + s + \cdots + s^{\tau - 1}$递增趋于$\tau$。其均值为$\frac{1}{s}\Big(\sqrt{\frac{1 + s}{1 - s}} - 1\Big)$，趋于$\infty$。
:::

::: solution exr:mart-ville1939
1. 维尔的鞅是一个赌徒的资本。他以公平的赔率对下一次抛掷下注，下注额取决于过去的抛掷结果，并且从不负债。抛掷$n$次后的资本，等于下一次抛掷后两种可能取值的平均值。这是公平抛掷的自然滤子下的非负鞅。
2. 令$\tau = \min\{n : M_n \ge \lambda\}$。超鞅的@thm:mart-optional-stopping的第1部分，以及$M \ge 0$，给出$\mathbb{E}[M_0] \ge \mathbb{E}[M_{\tau \wedge n}] \ge \lambda \, \mathbb{P}(\tau \le n)$。令$n \to \infty$。
3. 维尔取任意一族可数的选择规则。他构造了一个由$0$和$1$组成的序列：在每个被选中的子序列上，$1$的频率趋于$\frac12$，但在每个初始段中至少为$\frac12$。这样的序列构成概率为$0$的事件，而在该事件上，赌博于$1$的鞅无界增长。因此，赌注可变的投注系统比选择规则更能检验随机性。
:::

::: solution exr:mart-doob1953
1. 杜布的“半鞅”满足$\mathbb{E}[X_{n+1} \mid \mathcal{F}_n] \ge X_n$，因而是本章所说的下鞅。他的“下半鞅”就是本章所说的超鞅。
2. 对于有界停时，杜布定理是第1部分。对于无界停时，他要求$X_\tau$可积，并且$\liminf_n \mathbb{E}\big[\lvert X_n \rvert \mathbf{1}\{\tau > n\}\big] = 0$。第2部分的两个条件都保证这一点。在条件（b）下，在$\{\tau > n\}$上有$\lvert X_n \rvert \le K$。在条件（a）下，在$\{\tau > n\}$上有$\lvert X_n \rvert \le \lvert X_0 \rvert + c\tau$，且可以用控制收敛定理。
3. 杜布不等式为$\lambda \, \mathbb{P}(\max_{k \le n} X_k \ge \lambda) \le \mathbb{E}[X_n \mathbf{1}\{\max_{k \le n} X_k \ge \lambda\}]$，与@thm:mart-doob-maximal相同，并且他像@thm:mart-doob-lp中那样由它推出$L^p$不等式。
:::

::: solution exr:mart-waiting-compute
1. HHH 和 TTT：$14$。HTH 和 THT：$10$。HHT、HTT、THH 和 TTH：$8$。
2. GATTACA 只有重叠$7$，因此均值为$4^7 = 16\,384$。
3. HHHHH 和 TTTTT 的重叠是$1, \ldots, 5$，均值为$62$。有十二个单词（其中包括 HHHHT 和 HHTHT）只有重叠$5$，均值最小，为$32$。
:::

::: solution exr:mart-lean-optional
关于$X$的下鞅不等式给出一个方向。另一个方向只需把它用于$-X$，再把负号移到积分外面。

```lean
open MeasureTheory

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} {τ σ : Ω → WithTop ℕ}
    (hX : Martingale X 𝒢 μ) (hτ : IsStoppingTime 𝒢 τ) (hσ : IsStoppingTime 𝒢 σ)
    (hle : τ ≤ σ) {N : ℕ} (hbdd : ∀ ω, σ ω ≤ N) :
    ∫ ω, stoppedValue X τ ω ∂μ = ∫ ω, stoppedValue X σ ω ∂μ := by
  apply le_antisymm (hX.submartingale.expected_stoppedValue_mono hτ hσ hle hbdd)
  have h := hX.neg.submartingale.expected_stoppedValue_mono hτ hσ hle hbdd
  have e : ∀ ρ : Ω → WithTop ℕ, stoppedValue (-X) ρ = -stoppedValue X ρ := fun ρ => rfl
  simp only [e, Pi.neg_apply, integral_neg] at h
  linarith
```
:::
