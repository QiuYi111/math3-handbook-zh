---
title: 练习
---

::: exercise exr:bmc-moments {level=1}
设$B$为布朗运动，并设$\alpha > 0$。

1. 增量$B_t - B_s$的特征函数为$e^{-\lvert t - s \rvert u^2/2}$。由其幂级数读出四阶矩和六阶矩。
2. 证明 $\mathbb{E} \lvert B_t - B_s \rvert^3 = 2 \sqrt{2/\pi} \; \lvert t - s \rvert^{3/2}$。
3. 对于哪些$\alpha$，存在某个$\beta > 0$使得$\mathbb{E} \lvert B_t - B_s \rvert^\alpha$满足@eq:bmc-moment？由此得到哪些赫尔德阶数？
:::

::: exercise exr:bmc-rational-shift {level=1}
设$B$为一条路径连续的布朗运动，设$V$在$[0, 1]$上均匀分布且与$B$独立，若$t - V$为有理数，则取$B'_t = B_t + 1$，否则取$B'_t = B_t$。

1. 证明$B'$是$B$的修正。
2. 证明$B'$的每条路径在任意时刻都不连续。
:::

::: exercise exr:bmc-planar-angle {level=1}
设$B$为平面布朗运动，$\theta$为一个角，且
$$ W^1_t = B^1_t \cos \theta - B^2_t \sin \theta , \qquad W^2_t = B^1_t \sin \theta + B^2_t \cos \theta . $$

1. 计算$W^1$与$W^2$的协方差，并得出$W$是平面布朗运动。
2. 对于哪些$\theta$，过程$W^1$与$B^1$独立？
3. 求点$B_1$位于单位圆盘内的概率。
:::

::: exercise exr:bmc-small-index {level=1}
设$X$为指标$H = 0.1$的分数布朗运动。

1. 使@thm:bmc-kolmogorov-chentsov给出连续修正的最小偶数阶矩是哪个？它给出哪些阶数？
2. 要得到阶数$0.05$，需要哪个偶数阶矩？
3. 一个$[0, 1]^2$上的中心化高斯场满足$\mathbb{E}(X_t - X_s)^2 = \lvert t - s \rvert^{0.2}$。对它回答第一个问题。
:::

::: exercise exr:bmc-left-limits {level=2}
设$N$为速率$1$的泊松过程，其路径是右连续的分段常数函数，具有无穷多个跳跃，且$N_{t-} = \lim_{s \uparrow t} N_s$对$t > 0$和$N_{0-} = N_0 = 0$成立。

1. 证明$(N_{t-})$是$N$的一个修正，并且这两个过程不是不可区分的。
2. 设$X$和$Y$在$[0, \infty)$上互为修正，且两者的几乎所有路径在$(0, \infty)$上左连续。证明它们不可区分。哪一步用到了时间$0$？
:::

::: exercise exr:bmc-scaling {level=2}
设$0 < \gamma < \frac12$，设$B$的每条路径都连续，并设$L_T$为$\lvert B_t - B_s \rvert / \lvert t - s \rvert^\gamma$在$0 \le s < t \le T$上的上确界。

1. 证明$L_T$的分布与$T^{1/2 - \gamma} L_1$相同。
2. 证明：几乎必然地，$B$在整个$[0, \infty)$上都不具有$\gamma$阶的霍尔德连续性。
:::

::: exercise exr:bmc-linear-image {level=2}
设$B$为$d$维布朗运动，$A$为$k \times d$矩阵。

1. 证明$AB$具有独立增量，并证明$A B_t - A B_s \sim N(0, (t - s) A A^{\mathsf T})$。何时$AB$是$k$维布朗运动？
2. 对$\rho \in [-1, 1]$，在同一个空间上找出两个布朗运动$X$和$Y$，满足$\operatorname{Cov}(X_s, Y_t) = \rho \min(s, t)$。
3. 证明过程$(\lvert x + B_t \rvert)_{t \ge 0}$的分布只通过$\lvert x \rvert$依赖于$x \in \mathbb{R}^d$。
:::

::: exercise exr:bmc-path-functions {level=2}
设$C = C[0, \infty)$，其上赋予度量@eq:bmc-path-metric。

1. 证明$m(w) = \max_{0 \le t \le 1} w(t)$在$C$上连续。
2. 对于$a > 0$，令$T_a(w) = \inf \{t \ge 0 : w(t) = a\}$，其中$\inf \emptyset = \infty$。证明$T_a$在$\{w : w(0) = 0\}$上是$\mathcal{C}$-可测的，并且在该点不连续。
3. 设$H_\gamma$为$w \in C$中在$[0, 1]$上$\gamma$阶霍尔德连续的函数的集合。证明$H_\gamma$是可数个闭集的并。对不同的$\gamma > 0$，$\mathbb{W}(H_\gamma)$分别是什么？
:::

::: exercise exr:bmc-sheet-boxes {level=2}
设$X$是定义在$[0, 1]^2$上的布朗片，其路径连续。

1. 对$x \le x'$和$y \le y'$，令$\Delta = X_{(x', y')} - X_{(x, y')} - X_{(x', y)} + X_{(x, y)}$。证明$\Delta$服从分布$N(0, (x' - x)(y' - y))$。证明对于内部不相交的矩形，这些变量相互独立。
2. 证明：对布朗运动$B$，$u \mapsto X_{(u, u)}$在$[0, 1]$上的分布与$u \mapsto B_{u^2}$的分布相同。
:::

::: exercise exr:bmc-coefficients {level=2}
设$B$是定义在$[0, 1]$上的布朗运动，其每条路径均连续。设$\xi_0 = B_1$和$\xi_k = \sqrt2 \, k \pi \int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$对$k \ge 1$成立。

1. 证明$\xi_0, \xi_1, \ldots$是相互独立的$N(0, 1)$随机变量。可以使用如下结论：高斯向量在分布意义下的极限仍是高斯的。
2. 证明：由这些系数构成的维纳级数几乎必然收敛到$B$。
:::

::: exercise exr:bmc-holder-moments {level=3}
设$X$在$[0, 1]$上满足@eq:bmc-moment，常数为$C$，令$0 < \gamma < \beta/\alpha$，并设$L$为$\tilde X$在$[0, 1]$上的$\gamma$阶最小霍尔德常数。

1. 证明 $\mathbb{E}[L^\alpha] \le A \, C$，其中 $A$仅依赖于 $\alpha$、$\beta$ 和 $\gamma$。
2. 设$X = B$和$\gamma < \frac12$。证明对每个$p > 0$，有$\mathbb{E}[L^p] < \infty$，并由此推出$\max_{0 \le t \le 1} \lvert B_t \rvert$的各阶矩都有限。
:::

::: exercise exr:bmc-fbm-rough {level=3}
设$X$为指标为$H \in (0, 1)$、路径连续的分数布朗运动。

1. 固定$a \ge 0$、$\gamma > H$和$L > 0$。证明当$h \downarrow 0$时，$\lvert X_{a+h} - X_a \rvert \le L h^\gamma$的概率趋于$0$。
2. 证明：几乎必然地，路径在任何正长度区间上都不具有高于$H$阶的霍尔德连续性。当$H = \frac12$时，与@prop:bmc-not-holder的证明作比较。
3. 设$Q_n$为网格$D_n$上$[0, 1]$内各步长的平方和。求$\mathbb{E}[Q_n]$。当$n \to \infty$时，它会怎样？
:::

::: exercise exr:bmc-series-speed {level=3}
设$S_m(t)$为维纳级数取$m$个正弦项时的部分和，$\lVert \cdot \rVert$为$[0, 1]$上的上确界。

1. 设$\gamma < \frac12$。证明：几乎必然地，对所有充分大的$m$，$\lVert B - S_m \rVert \le m^{-\gamma}$成立。提示：在证明的第2步和第3步中使用水平$2^{-n \delta}$，其中$\gamma < \delta < \frac12$。
2. 设$\gamma > \frac12$。证明：几乎必然地，对无穷多个$m$，这个上界不成立。考察$t = \frac12$。
:::

::: exercise exr:bmc-log-field {level=3}
设$d \ge 2$，设$U$在$[0, 1]^d$上均匀分布，并对$0 < r \le \sqrt d$设$\varphi(r) = \ln(1 + \ln(\sqrt d / r))$。对$t \ne U$令$X_t = \varphi(\lvert t - U \rvert)$，并设$X_U = 0$。这个随机场表明，在@thm:bmc-chentsov-fields中不能去掉$\beta > 0$。

1. 设$h = \lvert t - s \rvert > 0$。证明在$\{\lvert s - U \rvert \ge 2h\}$上有$\lvert X_t - X_s \rvert \le 2h / \big(R \, (1 + \ln(\sqrt d / R))\big)$，其中$R = \lvert s - U \rvert$。
2. 设$r = \min(3h, \sqrt d)$。证明：在$\{\lvert s - U \rvert < 2h\}$上几乎必然地，$X_s$和$X_t$都介于$\varphi(r)$与$\varphi(r) + \ln(r / r')$之间，其中$r'$是$\lvert s - U \rvert$和$\lvert t - U \rvert$中的较小者。
3. 由此得出：对所有$s, t$，$\mathbb{E} \lvert X_t - X_s \rvert^d \le C \lvert t - s \rvert^d$成立；且$X$的任何修正都没有连续路径。
:::

::: exercise exr:bmc-chentsov1956 {level=4 source=chentsov1956}
这是路径整体在分布意义下收敛的一个矩准则。设$X, X^1, X^2, \ldots$是$[0, 1]$上路径连续的过程。假设$X^n$的有限维分布弱收敛于$X$的有限维分布，并且存在$\alpha, \beta, C > 0$，使得对所有$s, t$和$n$，$\mathbb{E} \lvert X^n_t - X^n_s \rvert^\alpha \le C \lvert t - s \rvert^{1 + \beta}$成立。

1. 使用@exr:bmc-holder-moments，对每个$\varepsilon > 0$找出一个紧集$F \subseteq C[0, 1]$，使得对所有$n$，$\mathbb{P}(X^n \in F) \ge 1 - \varepsilon$成立。
2. 证明$X^n$在$C[0, 1]$上的分布弱收敛于$X$的分布。
3. 设$\zeta_1, \zeta_2, \ldots$相互独立同分布，具有均值$0$、方差$1$且满足$\kappa = \mathbb{E}[\zeta_1^4] < \infty$。设$X^n_{k/n} = n^{-1/2} (\zeta_1 + \cdots + \zeta_k)$，并用直线连接这些点。证明$X^n$在$C[0, 1]$中弱收敛于布朗运动。
:::

::: exercise exr:bmc-paley1933 {level=4 source=paley1933b}
帕莱、维纳和齐格蒙德证明，几乎所有的布朗运动路径在任何时刻都没有导数。本题研究所有高于$\frac12$阶的导数。设$\gamma > \frac12$，并选取一个整数$m$满足$m (\gamma - \frac12) > 1$。

1. 设 $L, \delta > 0$。假设在某个 $t \in [0, 1]$ 处，一条路径满足对所有 $s \in [t, t + \delta]$ 成立的 $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert^\gamma$。证明：对于每个足够大的 $n$，网格的网格尺寸为 $\frac1n$ 时，存在连续 $m$ 步，其绝对值均不超过 $2L ((m+1)/n)^\gamma$，其中第一步始于 $[0, 1]$。
2. 对第1部分中的事件，在固定$n$的情况下，给出其概率的上界。证明该概率趋于$0$。
3. 几乎必然地，不存在时间 $t \ge 0$ 和不存在 $\gamma > \frac12$、$L$、$\delta > 0$，使得 $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert^\gamma$ 对所有 $s \in [t, t + \delta]$ 成立。为何这包含了导数定理？
:::

::: exercise exr:bmc-compute {level=2 compute=true}
模拟三条具有 $2^{20}$ 步的布朗运动路径，于 $[0, 1]$ 上。

1. 对$\gamma = 0.3, 0.4, 0.5, 0.6, 0.7$和$n = 4, 8, 12, 16, 20$，计算$K_n(\gamma)$在@eq:bmc-dyadic-quotient处的值。
2. 当$\gamma$取何值时它停止增长？在$n = 20$处，比较$\gamma \ge \frac12$时的值与$2^{n(\gamma - 1/2)} \sqrt{2 n \ln 2}$。
:::

::: exercise exr:bmc-lean {level=2 lean=true}
Mathlib 把具有布朗运动有限维分布的过程称为预布朗运动。它的时间是类型为`ℝ≥0`的数$t \ge 0$。证明均值为$0$、协方差为$\min(s, t)$的高斯过程是预布朗运动，并证明其增量的方差等于$\lvert s - t \rvert$，后者在 Lean 中写作`nndist s t`。

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (X : ℝ≥0 → Ω → ℝ) (hX : IsGaussianProcess X P)
    (hmean : ∀ t, ∫ ω, X t ω ∂P = 0) (hcov : ∀ s t, cov[X s, X t; P] = min s t) :
    IsPreBrownianReal X P := by
  sorry

example (X : ℝ≥0 → Ω → ℝ) (hX : IsPreBrownianReal X P) (s t : ℝ≥0) :
    HasLaw (X s - X t) (gaussianReal 0 (nndist s t)) P := by
  sorry
```
:::
