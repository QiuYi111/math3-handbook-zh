---
title: 练习
---

::: exercise exr:mct-hypotheses {level=1}
对每个序列，求极限$f$，求$\lim_n \int f_n$，并说明单调收敛定理和控制收敛定理中哪些适用。

1. $f_n = \mathbf{1}_{[0, n]}$在$[0, \infty)$上。
2. $f_n(x) = x^n$在$[0, 1]$上。
3. $f_n(x) = e^{-nx}$在$[0, \infty)$上。
:::

::: exercise exr:mct-nxn {level=1}
设 $f_n(x) = n x^n$在 $[0, 1]$上。求 $\int_0^1 f_n \, dx$以及 $f_n$几乎处处的极限。质量向哪个方向移动？证明 $\sup_n f_n$不可积。
:::

::: exercise exr:mct-decreasing {level=2}
设$f_1 \ge f_2 \ge \cdots \ge 0$可测且满足$f_n \to f$，并设$\int f_1 < \infty$。证明$\int f_n \to \int f$。将@thm:mct-monotone应用于$f_1 - f_n$。然后证明条件$\int f_1 < \infty$是必需的，其中$f_n = \mathbf{1}_{[n, \infty)}$。
:::

::: exercise exr:mct-dct-example {level=2}
求$\lim_n \int_0^\infty \big(1 + \frac{x}{n}\big)^{-n} \sin \frac{x}{n} \, dx$。利用$(1 + \frac{x}{n})^n$随$n$增大而增大（$x \ge 0$）。
:::

::: exercise exr:mct-gaussian-derivative {level=2}
设$t > 0$时$F(t) = \int_0^\infty e^{-t x^2} \, dx = \frac12 \sqrt{\pi / t}$。在每个区间$(\delta, \infty)$上，在积分号下求导，并给出一个控制函数，求出$\int_0^\infty x^2 e^{-x^2} \, dx$。然后求出$\int_0^\infty x^4 e^{-x^2} \, dx$。
:::

::: exercise exr:mct-fatou-strict {level=2}
设在$[0, 1]$上，当$n$为偶数时$f_n = 1 + \mathbf{1}_{[0, 1/2]}$，当$n$为奇数时$f_n = 1 + \mathbf{1}_{(1/2, 1]}$。求$\liminf_n f_n$，并证明Fatou不等式取严格不等号。是否存在序列$f_n \ge 0$，满足$\int \liminf_n f_n = 1$和$\liminf_n \int f_n = \infty$？
:::

::: exercise exr:mct-density-chain {level=2}
设$g, h \ge 0$可测，设$\nu = g \cdot \mu$且设$\rho = h \cdot \nu$。利用@eq:mct-density证明$\rho = (hg) \cdot \mu$。对于$\mu = m$、$g = 2 \cdot \mathbf{1}_{[0, 1]}$和$h(x) = x$，求$\rho([0, \frac12])$。
:::

::: exercise exr:mct-series-limit {level=2}
设$a_{n, k}$为具有$a_{n, k} \to a_k$作为$n \to \infty$的每个$k$的数，且$|a_{n, k}| \le b_k$具有$\sum_k b_k < \infty$。使用@thm:mct-dominated在$\mathbb{N}$上的计数测度来证明$\sum_k a_{n, k} \to \sum_k a_k$。然后证明$\sum_{k=0}^{n} \binom{n}{k} n^{-k} \to e$。
:::

::: exercise exr:mct-second-dream {level=2 compute=true}
证明$\int_0^1 x^x \, dx = \sum_{n=1}^{\infty} (-1)^{n + 1} n^{-n}$（@cor:mct-series-signed）。然后用交错级数的部分和与误差界，把和求到八位数字。
:::

::: exercise exr:mct-lean {level=2 lean=true}
在Lean中使用Mathlib，证明博雷尔-坎特利定理的第一个引理（@prop:mct-borel-cantelli）。对于满足`s : ℕ → Set α`的集合`∑' i, μ (s i) ≠ ∞`，证明`μ (Filter.limsup s Filter.atTop) = 0`。使用`MeasureTheory.measure_limsup_atTop_eq_zero`。
:::

::: exercise exr:mct-sinc-limit {level=3}
设$F$如@prop:mct-sinc-laplace所述，并设$I = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx$。

1. 设$h > 0$在$[R, S]$上单调递减，且具连续导数。通过分部积分法证明$\big| \int_R^S h(x) \sin x \, dx \big| \le 2 h(R)$。
2. 由此推出$I$存在，并且对所有$t > 0$和$R > 0$，$\big| F(t) - \int_0^R e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$。
3. 证明当$t \to 0$时$\int_0^R e^{-tx} \frac{\sin x}{x} \, dx \to \int_0^R \frac{\sin x}{x} \, dx$，并得出$I = \frac{\pi}{2}$。
:::

::: exercise exr:mct-vitali-converse {level=3}
设$\mu(X) < \infty$，$f_n$和$f$可积，且$\int |f_n - f| \to 0$。证明$(f_n)$是一致可积的。利用积分的绝对连续性（@thm:lint-absolute-continuity）和马尔可夫不等式（@prop:lint-markov）。
:::

::: exercise exr:mct-ui-equivalent {level=3}
设 $\mu(X) < \infty$。证明可积函数族 $\mathcal{F}$ 是一致可积的，当且仅当以下两个条件成立：

1. $\sup_{f \in \mathcal{F}} \int |f| < \infty$;
2. 对每个$\varepsilon > 0$，存在$\delta > 0$，使得对所有$f \in \mathcal{F}$和对所有满足$\mu(A) < \delta$的$A$，都有$\int_A |f| < \varepsilon$。
:::

::: exercise exr:mct-densities-converge {level=3}
设$f_n \ge 0$和$f \ge 0$可积，且几乎处处有$f_n \to f$，并有$\int f_n \to \int f$。证明$\int |f_n - f| \to 0$。将@thm:mct-dominated应用于$(f - f_n)^+ \le f$，并使用$|f_n - f| = 2 (f - f_n)^+ + (f_n - f)$。为什么这不与@sec:mct-escape中的尖峰相矛盾？
:::

::: exercise exr:mct-levi {level=2}
Beppo Levi于1906年针对非负可积函数的级数陈述了单调收敛定理@levi1906。证明他的形式：若$g_k \ge 0$可积且$\sum_k \int g_k < \infty$，则$\sum_k g_k$几乎处处有限并可积。然后说明积分上的条件不能去掉：找出$[0, 1]$上的$g_k \ge 0$，满足$\int g_k \to 0$但在一个正测度集上$\sum_k g_k = \infty$。
:::
