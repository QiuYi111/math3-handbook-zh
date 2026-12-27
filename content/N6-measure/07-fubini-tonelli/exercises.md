---
title: 练习
---

::: exercise exr:fub-disc {level=1}
设$E$为$\mathbb{R}^2$中的闭单位圆盘。求截面$E_x$和$E^y$，并由@eq:fub-cavalieri求得$m_2(E)$。
:::

::: exercise exr:fub-xy-triangle {level=1}
在单位正方形上以及在三角形$\{0 \le y \le x \le 1\}$上，分别计算$\int x y \, dm_2$，每次按两种顺序进行。
:::

::: exercise exr:fub-dirac-product {level=1}
设 $a \in X$ 和 $b \in Y$。证明 $\delta_a \otimes \delta_b = \delta_{(a, b)}$。对于一个 σ-可数的 $\nu$ 和可测的 $f \ge 0$，证明 $\int f \, d(\delta_a \otimes \nu) = \int f(a, y) \, d\nu(y)$。
:::

::: exercise exr:fub-rectangle-algebra {level=2}
证明可测矩形的有限不相交并构成集合$X \times Y$的一个子集代数。
:::

::: exercise exr:fub-bad-cube {level=2}
设$f(x, y) = \dfrac{x - y}{(x + y)^3}$在$(0, 1]^2$上。证明两个迭代积分分别为$\frac12$和$-\frac12$。Fubini定理的哪个条件不成立？
:::

::: exercise exr:fub-power-log {level=2}
对于$0 \le a < b$，证明$\displaystyle\int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \ln \frac{1 + b}{1 + a}$。将被积函数写成$x^y$在$y \in [a, b]$上的积分。
:::

::: exercise exr:fub-sinc {level=2}
设 $R > 0$。将 Fubini 定理应用于 $e^{-xy} \sin x$ 在 $(0, R) \times (0, \infty)$ 上，以证明
$$ \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \int_0^\infty e^{-Ry} \, \frac{y \sin R + \cos R}{1 + y^2} \, dy . $$
推出：当$R \to \infty$时，$\int_0^R \frac{\sin x}{x} \, dx \to \frac{\pi}{2}$。这是@exr:mct-sinc-limit的第二种证明。
:::

::: exercise exr:fub-layer-exp {level=2}
对$[0, \infty)$上的$f(x) = e^{-x}$，验证层饼公式@eq:fub-layer-cake。
:::

::: exercise exr:fub-layer-powers {level=2}
设$\mu$为σ-有限的，$f$可测，且$0 < p < \infty$。证明$\int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt$。
:::

::: exercise exr:fub-uniform-pair {level=2}
设$X$和$Y$相互独立，且在$[0, 1]$上均匀分布。利用@thm:fub-tonelli，求$\mathbb{E}[|X - Y|]$，并利用@def:fub-convolution求$X + Y$的密度。
:::

::: exercise exr:fub-graph-null {level=2}
设$f : \mathbb{R} \to \mathbb{R}$为Borel可测函数。证明其图形$\{(x, f(x)) : x \in \mathbb{R}\}$是Borel集，且具有$m_2$-测度$0$。
:::

::: exercise exr:fub-complete-proof {level=3}
分两步证明@thm:fub-complete。

1. 设$E$为$\lambda$-零集。证明对几乎每个$x$，$E_x$都是$\nu$-可测的，且$\nu(E_x) = 0$。
2. 设$f$为$\lambda$-可测函数。取一个$\mathcal{A} \otimes \mathcal{B}$-可测函数$g$，使它在某个$\lambda$-零集之外处处满足$f = g$，并完成证明。
:::

::: exercise exr:fub-lebesgue-completion {level=3}
证明勒贝格测度$m_2$在勒贝格集$\mathbb{R}^2$上，是$m \otimes m$在$\mathcal{L} \otimes \mathcal{L}$上的完备化。
:::

::: exercise exr:fub-parts {level=3}
设$F$和$G$都右连续且单调递增，对应的测度为$\mu_F$和$\mu_G$（@def:omeas-stieltjes），并设$a < b$。记$F(y-)$为左极限。证明
$$ \int_{(a, b]} G \, d\mu_F + \int_{(a, b]} F(y-) \, d\mu_G(y) = F(b) G(b) - F(a) G(a) . $$
把$\mu_F \otimes \mu_G$的一方块$(a, b]^2$按对角线分成两部分来计算。对$F = G = \mathbf{1}_{[0, \infty)}$、$a = -1$和$b = 1$，检验该公式。
:::

::: exercise exr:fub-normal {level=3}
固定一个底数 $b \ge 2$。证明在底数$b$下，$x \in [0, 1)$的各位数字在$m$条件下相互独立且在$\{0, \dots, b - 1\}$上均匀分布。然后证明，对于几乎每一个$x$，每个长度为$j$的块$w$在前$n$位中出现的频率趋于$b^{-j}$。将位置按模$j$的余数划分为$j$类，使得同一类中的块不重叠。
:::

::: exercise exr:fub-fubini-1907 {level=4 source=fubini1907}
Fubini的注记[@fubini1907]证明，二重勒贝格积分等于迭代积分。设$f$在$Q = [0, 1]^2$上勒贝格可积。

1. 使用@thm:fub-complete证明$\int_Q f \, dm_2 = \int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$，其中内层积分对几乎每一个$x$存在。
2. 设$V \subseteq [0, 1]$为一个维塔利集，且$f = \mathbf{1}_{\{1/2\} \times V}$。证明$f$在$Q$上勒贝格可积，但$f_{1/2}$不是勒贝格可测的。因此，“几乎每一个$x$”不能等同于“每一个$x$”。
:::

::: exercise exr:fub-tonelli-1909 {level=4 source=tonelli1909}
Tonelli的论文[@tonelli1909]表明，对$f \ge 0$的函数，无需任何可积性条件。利用这一点证明：若$\mu$和$\nu$是σ-有限的，$f$在$X \times Y$上可测，且$\int_X \big(\int_Y |f(x, y)| \, d\nu\big) d\mu < \infty$，则$f$可积，且@eq:fub-fubini成立。将其应用于$(0, \infty)^2$上的$f(x, y) = \frac{e^{-y} \sin(xy)}{1 + x^2}$，并求出$\int f$。
:::

::: exercise exr:fub-compute {level=2 compute=true}
使用@alg:fub-digits中的程序，生成$10\,000$个样本$U_0, \dots, U_3$，每个样本由$b = 30$个数字组成，并令$X_i = -\ln(1 - U_i)$。

1. 求每个$X_i$的平均值以及$X_0 X_1$的平均值。它们应该是什么？
2. 绘制$X_0$的运行均值，如@fig:fub-strong-law所示。
:::

::: exercise exr:fub-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，设 `μ` 和 `ν` 为 s-有限测度，`f : α → β → ℝ≥0∞` 且 `Measurable (Function.uncurry f)`。证明 `∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν` 与 `MeasureTheory.lintegral_lintegral_swap`。
:::
