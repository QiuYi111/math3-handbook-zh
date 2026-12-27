---
title: 答案与解法
---

## 自我检测

::: answer chk:mconv-polya
1. 先是红色，概率为$\frac23$；接着从$(3, 1)$中抽到蓝色，概率为$\frac14$；然后从$(3, 2)$中抽到红色，概率为$\frac35$。因此该序列的概率为$\frac23 \cdot \frac14 \cdot \frac35 = \frac{1}{10}$。取$r = 2$、$b = 1$、$n = 3$和$k = 2$，代入单个序列的公式，得到$B(4, 2) / B(2, 1) = \frac{1}{20} / \frac12 = \frac{1}{10}$。三种顺序合起来得到$\mathbb{P}(R_3 = 4) = \frac{3}{10}$，与@eq:mconv-beta-binomial一致。
2. $M_2 = \frac12$表示两份中有一份是红色的，因此$\mathbb{P}(R_2 = 2) = \frac13$。
3. 每次抽取都会改变瓮中的球。对于$r = b = 1$，若第一次抽到红球，则第二次抽到红球的概率是$\frac23$；但总体来看，第二次抽到红球的概率是$\frac12$。
:::

::: answer chk:mconv-upcrossings
1. 路径从$0$上升到$2$，下降到$-1$，上升到$1$，下降到$0$，再上升到$3$。那是$3$次上穿。
2. 这里$b - a = 1$和$(X_n + \frac12)^+ \le \frac32$，所以$\mathbb{E}\big[U_n[-\frac12, \frac12]\big] \le \frac32$对每个$n$。
3. 在最后一段尚未平仓的交易中，$X$可能远低于$a$，而且这种损失没有上界。对于$Y$，尚未平仓的交易已经获得了$Y_n \ge 0$，所以该界成立，且没有损失项。
:::

::: answer chk:mconv-doob
1. 不收敛。$\mathbb{E}\lvert S_n \rvert$的增长阶为$\sqrt{2n / \pi}$，所以它无界。这个随机游走不收敛，因为每一步都会使它改变$1$。
2. $(X_n)$是一个非负鞅（@prop:mart-examples），因此由@prop:mconv-supermartingale可知它在几乎必然的意义下收敛。由于$\log x \le x - 1$，且仅在$x = 1$处取等号，而$\xi_1$不是常数，所以$\mathbb{E}[\log \xi_1] < \mathbb{E}[\xi_1] - 1 = 0$，其中允许取值为$-\infty$。设$Y_k = \max(\log \xi_k, -K)$。$Y_1$随着$K$的增大而递减到$\log \xi_1$，并且都不超过$\xi_1 - 1$，因此当$K$取得足够大时，由单调收敛定理可得$\mathbb{E}[Y_1] < 0$。强大数定律给出$\frac1n \sum_{k \le n} Y_k \to \mathbb{E}[Y_1]$，并且$\log X_n \le \sum_{k \le n} Y_k$。所以$\log X_n \to -\infty$且$X_n \to 0$。
3. 这个随机游走几乎必然到达$1$，所以$X_\infty = 1$且$\mathbb{E}[X_\infty] = 1 \ne 0$。但收敛不是在$L^1$中。那些尚未停止的路径远低于$0$，正是它们把均值维持在$0$。
:::

::: answer chk:mconv-ui
1. $X_n = 2^n$以概率$2^{-n}$成立，否则为$X_n = 0$。因此$X_n \to 0$几乎必然成立，而$\mathbb{E}[X_n] = 1$。收敛不是在$L^1$中，所以由@thm:mconv-ui可知，该鞅不是一致可积的，也不是闭鞅。
2. 若$\lvert X_n \rvert \le c$，则$\mathbb{E}[\lvert X_n \rvert ; \lvert X_n \rvert > K] = 0$对$K \ge c$成立。因此该鞅是一致可积的，并且在$L^1$中收敛，依据@thm:mconv-ui。
3. 三个命题都不成立。$X_n \to 1$几乎必然成立，但$\mathbb{E}[X_n] = 0$，所以第2个命题不成立。由于这三个命题等价，第1个和第3个命题也不成立。
:::

::: answer chk:mconv-levy-upward
1. $\mathcal{D}_1$在$[0, \frac12)$和$[\frac12, 1)$处有两个原子。在第一个原子处，$\mathbb{E}[U^2 \mid \mathcal{D}_1] = 2 \int_0^{1/2} u^2 \, du = \frac{1}{12}$。在第二个原子处，值是$2 \int_{1/2}^1 u^2 \, du = \frac{7}{12} = 0.583333$，也就是在$U = 0.7$处的值。
2. 然后 $\mathcal{F}_\infty = \mathcal{F}_0$，定理指出常数序列 $\mathbb{E}[X \mid \mathcal{F}_0]$收敛于其自身。这并无新意。
3. 考虑$f$：它们在每个长度为$2^{-N}$的二进制区间上（除一个零测集外）为常数。这些$f$对$\mathcal{D}_N$可测。
:::

::: answer chk:mconv-zero-one
1. 抽到一个蓝球后，瓮中有$1$个红球和$2$个蓝球，因此$M_\infty$的密度为$\beta_{1,2}(\theta) = 2(1 - \theta)$。于是$\mathbb{P}(A \mid \mathcal{F}_1) = \int_{1/2}^1 2(1 - \theta) \, d\theta = \frac14$。
2. 否。$A$是尾事件，因此它与$\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$独立。于是$\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A)$，而它只能是$0$或$1$。
3. 这里$\mathcal{F}_\infty = \sigma(X_1)$，并且对每个$n$都有$\mathbb{P}(A \mid \mathcal{F}_n) = \mathbb{P}(A \mid X_1)$。这恰好等于$1_A$，当且仅当$A$几乎必然与$\sigma(X_1)$中的一个事件一致：$\emptyset$，$\Omega$，$\{X_1 = 1\}$或$\{X_1 = 0\}$。
:::

::: answer chk:mconv-backward
1. 出现$S_3 = 1$的结果有$100$、$010$和$001$，每个结果的概率为$\frac18$。$X_1 = 1$出现在其中一种情形中，所以$\mathbb{E}[X_1 \mid S_3 = 1] = \frac13$。
2. 逆向鞅是$X_n = \mathbb{E}[X_0 \mid \mathcal{G}_n]$，由它的首项作为闭鞅，因此@prop:mconv-cexp-ui适用。正向鞅未必有一个能使它成为闭鞅的变量，在$1$处停止的随机游走就是例子。
3. 在命题$(X_k, S_n)$和$(X_1, S_n)$同分布的说法中，当$X_k$相互独立且同分布时，交换$X_1$与$X_k$不改变该序列的分布。
:::

::: answer chk:mconv-likelihood
1. $g_k(1) = 1 + 2\varepsilon_k$和$g_k(0) = 1 - 2\varepsilon_k$，所以$\rho_k = \frac12 \sqrt{1 + 2\varepsilon_k} + \frac12 \sqrt{1 - 2\varepsilon_k} = 1 - \frac12 \varepsilon_k^2 + O(\varepsilon_k^4)$。因此$\prod_k \rho_k > 0$当且仅当$\sum_k \varepsilon_k^2 < \infty$。
2. 每一个$g_k = 1$，所以$L_n = 1$和$L_\infty = 1$。
3. $M_n \to 0$ 几乎必然成立但不在 $L^1$ 中，因此 $(M_n)$ 不是一致可积的。其期望值位于 $M_n$ 较大的稀有路径上。Fatou 引理仅能得出 $\mathbb{E}[M_\infty] \le 1$。
:::

## 练习题

::: solution exr:mconv-urn-one-two
1. 由@prop:mconv-polya可知，$M_\infty$的密度为$\beta_{1,2}(\theta) = 2(1 - \theta)$，因此$\mathbb{E}[M_\infty] = \int_0^1 2\theta(1 - \theta) \, d\theta = \frac13$。
2. $\int_{1/2}^1 2(1 - \theta) \, d\theta = \frac14$.
3. 直接地，$\frac13 \cdot \frac24 = \frac16$。由@eq:mconv-mixture可知，概率为$\int_0^1 \theta^2 \cdot 2(1 - \theta) \, d\theta = 2\big(\frac13 - \frac14\big) = \frac16$。
:::

::: solution exr:mconv-upcrossing-list
按$0$编号各项。对于$[0, 2]$，上穿的时刻对是$(1, 2)$、$(3, 4)$和$(5, 7)$，因此共有$3$个。对于$[-1, 3]$，上穿的时刻对是$(1, 2)$和$(5, 7)$，因此共有$2$个。
:::

::: solution exr:mconv-bounded
1. 这个家庭由常数$K$主导，因此是一致可积的（@prop:pexp-bounded-lp-ui）。@thm:mconv-ui同时给出了这两个结论。
2. 由@thm:mconv-doob可知，$X_n$几乎必然收敛于一个有限极限。收敛的整数序列从某个下标起恒为常数。
:::

::: solution exr:mconv-urn-hit
1. $(M_n)$有界，因此是一致可积的，而@prop:mconv-ui-stopping的第2部分给出$\mathbb{E}[M_\tau] = \mathbb{E}[M_\infty] = \mathbb{E}[M_0] = \frac12$。在$\{\tau < \infty\}$、$M_\tau \ge \frac34$以及在$\{\tau = \infty\}$上，有$M_\tau = M_\infty \ge 0$。所以$\frac12 \ge \frac34 \, \mathbb{P}(\tau < \infty)$。
2. 在$\{M_\infty > \frac34\}$上，$M_n > \frac34$对每个大的$n$成立，因此$\tau < \infty$。由于$M_\infty$是均匀的，故$\mathbb{P}(\tau < \infty) \ge \mathbb{P}(M_\infty > \frac34) = \frac14$。
:::

::: solution exr:mconv-branching-l2
1. 给定$\mathcal{F}_n$，$Z_{n+1}$是$Z_n$个独立后代数量的和，因此$\mathbb{E}[Z_{n+1}^2 \mid \mathcal{F}_n] = \sigma^2 Z_n + m^2 Z_n^2$。除以$m^{2n+2}$。
2. 取平均值：$\mathbb{E}[W_{n+1}^2] = \mathbb{E}[W_n^2] + \sigma^2 m^n / m^{2n+2} = \mathbb{E}[W_n^2] + \sigma^2 m^{-n-2}$。用$W_0 = 1$和$\mathbb{E}[W_n] = 1$，
$$ \operatorname{Var}(W_n) = \sum_{k=0}^{n-1} \sigma^2 m^{-k-2} = \frac{\sigma^2 (1 - m^{-n})}{m (m - 1)} . $$
3. 所以$\mathbb{E}[W_n^2] \le 1 + \sigma^2 / (m(m - 1))$，由@prop:mconv-lp得$W_n \to W$在$L^2$中收敛，因而也在$L^1$中收敛。于是$\mathbb{E}[W] = \lim_n \mathbb{E}[W_n] = 1$，又由$W \ge 0$，所以$\mathbb{P}(W > 0) > 0$。
4. 这里 $m = \frac54$ 和 $\sigma^2 = \frac94 - \frac{25}{16} = \frac{11}{16}$，所以 $\operatorname{Var}(W) = \frac{11}{16} \big/ \frac{5}{16} = \frac{11}{5}$。然后 $\operatorname{Var}(W_{30}) = \frac{11}{5}(1 - 0.8^{30}) = 2.1973$，与 $2.2266$ 在比赛中相悖。
:::

::: solution exr:mconv-double-or-nothing
1. 一旦有某个$\xi_k = 0$成立，就有$M_n = 0$，且$\mathbb{P}(\xi_1, \ldots, \xi_n \ne 0) = 2^{-n} \to 0$。所以$M_n \to 0$几乎必然成立，而$\mathbb{E}[M_n] = 1$成立。在$L^1$中不收敛，因此由@thm:mconv-ui可知该族不是一致可积的。
2. $\rho_k = \frac12 \sqrt{2} = 0.7071$，所以 $\prod_k \rho_k = 0$，而@thm:mconv-kakutani的第二部分给出 $M_\infty = 0$，如同第一部分所示。
3. 如果它一致可积，那么@thm:mconv-ui会给出$M_n \to M_\infty$在$L^1$中收敛，以及$\mathbb{E}[M_\infty] = \mathbb{E}[M_0] = 1$。
:::

::: solution exr:mconv-dyadic-square
1. 用$h = 2^{-n}$，平均值是$\frac1h \int_{jh}^{(j+1)h} u^2 \, du = \frac{h^2}{3} \big(3j^2 + 3j + 1\big)$。
2. $U^2$和平均值都落在$[(jh)^2, ((j+1)h)^2]$中，该区间长度为$(2j + 1) h^2 \le 2h$，因为$(j + 1) h \le 1$。对于$U = 0.7$和$n = 8$，$j = 179$，平均值为$96\,661 / 196\,608 = 0.491643$，误差$0.001643$小于$2^{-7} = 0.0078$。
:::

::: solution exr:mconv-l2-cauchy
1. 对于$m < n$，增量的正交性给出$\mathbb{E}[(X_n - X_m)^2] = \sum_{k=m+1}^n \mathbb{E}[D_k^2]$。由@eq:mconv-orthogonal可知级数$\sum_k \mathbb{E}[D_k^2]$收敛，因此其余项趋于$0$。
2. $X_n = \sum_{k \le n} \varepsilon_k / k$是一个鞅，其满足$\mathbb{E}[X_n^2] = \sum_{k \le n} k^{-2} \le \frac{\pi^2}{6}$。由@prop:mconv-lp可知，它几乎必然收敛且在$L^2$中收敛。该和的期望为$0$，方差为$\frac{\pi^2}{6}$。
:::

::: solution exr:mconv-polya-general
设$R_n$和$T_n = r + b + nc$分别为红球的数量和总数，以及$M_n = R_n / T_n$。则
$$ \mathbb{E}[R_{n+1} \mid \mathcal{F}_n] = R_n + c M_n = R_n \frac{T_n + c}{T_n} , $$
所以$(M_n)$是一个有界的鞅，且几乎必然收敛。连续抽取$n$次，其中出现$k$次红色的概率为
$$ \frac{\prod_{i<k} (r + ic) \, \prod_{i<n-k} (b + ic)}{\prod_{i<n} (r + b + ic)} = \frac{B(r/c + k, \, b/c + n - k)}{B(r/c, \, b/c)} , $$
将每个因子除以$c$。这就是@sec:mconv-polya中的公式，其中$r/c$和$b/c$代替了$r$和$b$，而@prop:mconv-polya的证明对实数参数也成立。所以极限的密度为贝塔分布$\beta_{r/c, \, b/c}$的密度。
:::

::: solution exr:mconv-levy-borel-cantelli
1. $M_n$是可积的，且$\mathbb{E}[1_{A_{n+1}} - p_{n+1} \mid \mathcal{F}_n] = 0$由$p_{n+1}$的定义得出。
2. 每个$p_k$都是$\mathcal{F}_{k-1}$-可测的，因此$\{\tau = n\}$由这些$\mathcal{F}_n$-可测的$p_1, \ldots, p_{n+1}$决定。到时间$\tau \wedge n$为止，各个$p_k$之和至多为$K$，所以$M_{\tau \wedge n} \ge -\sum_{k \le \tau \wedge n} p_k \ge -K$。
3. 停时鞅$-M_{\tau \wedge n}$满足$(-M_{\tau \wedge n})^+ \le K$，因此由@thm:mconv-doob可知它几乎必然收敛。在$\{\sum_n p_n \le K\}$上，$\tau = \infty$成立，所以$M_n$收敛，且$\sum_{k \le n} 1_{A_k} = M_n + \sum_{k \le n} p_k$保持有界。对$K = 1, 2, \ldots$取并集。
:::

::: solution exr:mconv-tail-zero-one
1. 路径$1, -1, 1, -1, \ldots$对每个偶数$n$都有$S_n = 0$。把它的第一步改为$-1$。于是每个$S_n$减少$2$，所以对$n \ge 1$有$S_n \in \{-1, -2\}$，新路径不在$A$中。两条路径从第二步起相同，所以$A \notin \sigma(X_2, X_3, \ldots)$。
2. 对$X_1, \ldots, X_n$作排列不会改变$S_m$（对$m \ge n$而言），因此也不会改变$A$。@thm:indep-hewitt-savage适用。
3. 固定 $k \ge 1$，并令 $\tau_k = \min\{n : S_n = k\}$。停时随机游走 $S_{\tau_k \wedge n}$ 是一个鞅（@prop:mart-stopped），其取值至多为 $k$，因此由 @thm:mconv-doob可知它几乎必然收敛。在 $\tau_k$ 之前，它的步长为 $\pm 1$，所以 $\tau_k < \infty$。由对称性，该游走也会到达 $-k$。因此 $\limsup_n S_n = \infty$ 和 $\liminf_n S_n = -\infty$ 几乎必然成立。在正数值与之后的负数值之间，步长为 $\pm 1$ 的随机游走必经过 $0$。所以 $\mathbb{P}(A) = 1$。
:::

::: solution exr:mconv-doob1953
1. 多布要求$\sup_n \mathbb{E}\lvert x_n \rvert < \infty$，这是@thm:mconv-doob的条件。
2. 当$n \to -\infty$时，他无需任何条件就证明了收敛，因为最高指标处的值使鞅闭合。对鞅而言，收敛在$L^1$中也成立。这就是@thm:mconv-backward。
3. 对于一个可积的 $x$ 和一个单调的 σ-代数族，他求出了 $\mathbb{E}[x \mid \mathcal{F}_n]$ 的极限：对于递增族，极限是 $\mathbb{E}[x \mid \mathcal{F}_\infty]$；对于递减族，极限是给定交集的条件期望。这些分别称为 @thm:mconv-levy-upward 和 @thm:mconv-backward。
:::

::: solution exr:mconv-kakutani1948
1. $\int (\sqrt{g} - 1)^2 \, d\mu = \int g \, d\mu - 2 \int \sqrt{g} \, d\mu + 1 = 2 - 2\rho$.
2. 对$x \in (0, 1]$使用$1 - x \le -\log x$，对$x \in [\frac12, 1]$使用$-\log x \le 2(1 - x)$。若$\prod_k \rho_k > 0$，则$\sum_k (1 - \rho_k) \le -\sum_k \log \rho_k < \infty$。若$\sum_k (1 - \rho_k) < \infty$，则对每个足够大的$k$有$\rho_k \ge \frac12$，而第二个界给出$-\sum_k \log \rho_k < \infty$。
3. 角谷证明了：对于等价的因子，当$\prod_k \rho(\mu_k, \nu_k) > 0$时无限积测度等价，当$0$时正交。这就是@prop:mconv-kakutani-measures。他直接使用积分$\rho$，而不使用鞅。
:::

::: solution exr:mconv-ks-compute
1. 种子$1$到$5$给出$0.00597$、$0.00292$、$0.00258$、$0.00333$和$0.00210$。它们的大小为$1/\sqrt{10^5} = 0.0032$，与抽样误差相当。$M_{1000}$本身的分布与均匀分布的距离为$1/1002$。
2. 当种子为$3$时，与$\beta_{1,2}$的距离为$0.00261$，与均匀分布的距离为$0.25074$。精确值为$\max_\theta \big((2\theta - \theta^2) - \theta\big) = \max_\theta \theta(1 - \theta) = \frac14$。
3. $M_{10}$对$k = 0, \ldots, 10$取值$(k + 1)/12$，每个值的概率为$\frac{1}{11}$（@exr:mart-polya）。在端点处，它与均匀分布的距离为$\frac{1}{12}$，五个种子都给出$0.08333$。一般地，距离为$1/(n + 2)$。
:::

::: solution exr:mconv-lean-convergence
用$R$作为范数上确界的界，它有限，并对下鞅$X$应用 Mathlib 定理。

```lean
open MeasureTheory Filter Topology
open scoped ENNReal NNReal

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} (hX : Martingale X 𝒢 μ) (R : ℝ≥0)
    (hbdd : ∀ n, eLpNorm (X n) 1 μ ≤ R) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => X n ω) atTop (𝓝 c) := by
  have h : ⨆ n, eLpNorm (X n) 1 μ < ∞ := lt_of_le_of_lt (iSup_le hbdd) ENNReal.coe_lt_top
  filter_upwards [hX.submartingale.ae_tendsto_limitProcess h] with ω hω
  exact ⟨_, hω⟩
```
:::
