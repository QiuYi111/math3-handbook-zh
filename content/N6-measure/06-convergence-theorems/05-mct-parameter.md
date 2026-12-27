---
title: 含参数的积分
---

许多函数通过积分定义，例如 N1 的伽马函数 $\Gamma(s) = \int_0^\infty x^{s - 1} e^{-x} \, dx$，或
$$ F(t) = \int_0^\infty e^{-tx} \, \frac{\sin x}{x} \, dx \qquad (t > 0). $$ {#eq:mct-sinc-laplace}
@fig:mct-parameter展示了在几个$t$值下，该积分中的函数及其所给出的函数$F$。$F$是连续的吗？我们可以对积分号下取导数吗？这两个问题都涉及积分的极限，因此占优收敛定理可以回答它们。

::: figure fig:mct-parameter {fig=n6-mct-parameter width=0.95}
左边：函数$x \mapsto e^{-tx} \frac{\sin x}{x}$在$t = 0.2, 0.5, 1$上的$(0, 12]$。较大的$t$会使波更快衰减。右边：函数@eq:mct-sinc-laplace在$0 < t \le 4$上的积分$F(t)$，其@prop:mct-sinc-laplace表现为$\frac{\pi}{2} - \arctan t$。
:::

本节中$T$是度量空间，例如区间$\mathbb{R}$，$f : T \times X \to \mathbb{R}$是函数，使得对每一个$t \in T$，$f(t, \cdot)$是可测的。

## 连续性

::: theorem thm:mct-parameter-continuity (含参数的积分的连续性)
设 $t_0 \in T$。假设 $t \mapsto f(t, x)$在几乎每一个 $x$处于 $t_0$连续，且存在一个可积函数 $g$，满足 $|f(t, x)| \le g(x)$对所有 $t \in T$及几乎每一个 $x$成立。则 $F(t) = \int f(t, x) \, d\mu(x)$在每一个 $t$处有定义，并在 $t_0$处连续。
:::

::: proof
每一个$f(t, \cdot)$都是可积的，因为$|f(t, \cdot)| \le g$。设$t_n \to t_0$。那么对于几乎每一个$x$，有$f(t_n, x) \to f(t_0, x)$，其包络为$g$，因此由@thm:mct-dominated得$F(t_n) \to F(t_0)$。在度量空间中，一个保持序列极限的函数在$t_0$处连续。
:::

## 微分

::: theorem thm:mct-parameter-derivative (积分号下的微分)
设$T$为开区间，且对每一个$t \in T$，$f(t, \cdot)$可积。假设在所有$t \in T$和$x$处，偏导数$\partial_t f(t, x)$存在，且存在一个可积函数$g$，使得$|\partial_t f(t, x)| \le g(x)$对所有$t$和$x$成立。则$F(t) = \int f(t, x) \, d\mu(x)$在$T$上可导，且
$$ F'(t) = \int \partial_t f(t, x) \, d\mu(x) . $$ {#eq:mct-derivative}
:::

::: proof
固定 $t \in T$，令 $h_n \to 0$ 且 $h_n \ne 0$ 和 $t + h_n \in T$。差商
$$ q_n(x) = \frac{f(t + h_n, x) - f(t, x)}{h_n} $$
都是可测的，并且趋于 $\partial_t f(t, x)$，因此由 @thm:mfn-limits可知其是可测的。由中值定理（@thm:mean-value）知，$q_n(x) = \partial_t f(c, x)$对某个位于 $t$与 $t + h_n$之间的 $c$成立，所以 $|q_n| \le g$。由 @thm:mct-dominated知，
$$ \frac{F(t + h_n) - F(t)}{h_n} = \int q_n \, d\mu \to \int \partial_t f(t, x) \, d\mu(x) . $$
这对每一条序列$h_n \to 0$都成立，因此$F'(t)$存在，且由@eq:mct-derivative给出。
:::

包络只需在每一点附近起作用。如果每个$t_0 \in T$在$T$中都有一个开区间$J \ni t_0$，以及一个在$J \times X$上可积的$g_J$，且满足$|\partial_t f| \le g_J$，则在每个$J$上应用该定理。

## $e^{-tx} \sin x / x$的积分

::: proposition prop:mct-sinc-laplace
对于每一个$t > 0$，函数$F$的@eq:mct-sinc-laplace是
$$ F(t) = \frac{\pi}{2} - \arctan t . $$
:::

::: proof
设 $f(t, x) = e^{-tx} \frac{\sin x}{x}$ 对于 $x > 0$。由于 $|\sin x| \le x$，我们有 $|f(t, x)| \le e^{-tx}$，因此 $F(t)$ 被定义且满足 $|F(t)| \le \int_0^\infty e^{-tx} \, dx = \frac1t$。偏导数为 $\partial_t f(t, x) = -e^{-tx} \sin x$。在区间 $J = (\delta, \infty)$ 上，当满足 $\delta > 0$ 时，其包络为 $e^{-\delta x}$，该函数可积。由 @thm:mct-parameter-derivative，对 $t > 0$，
$$ F'(t) = -\int_0^\infty e^{-tx} \sin x \, dx = -\frac{1}{1 + t^2} , $$
其中最后一个积分通过两次分部积分得到。因此$F(t) = C - \arctan t$对于常数$C$成立。当$t \to \infty$、$|F(t)| \le \frac1t \to 0$和$\arctan t \to \frac{\pi}{2}$时，有$C = \frac{\pi}{2}$。
:::

如 $t \to 0$、$F(t) \to \frac{\pi}{2}$。函数 $\frac{\sin x}{x}$ 在 $(0, \infty)$（@prop:lint-sinc）上不是勒贝格可积的，因此在 $t = 0$ 附近不存在包络。但 @exr:mct-sinc-limit 表明 $F(t)$ 趋于广义黎曼积分 $\int_0^\infty \frac{\sin x}{x} \, dx$，因此该积分是 $\frac{\pi}{2}$。

## 伽马函数

::: example ex:mct-gamma
伽马函数在$(0, \infty)$上可导，且
$$ \Gamma'(s) = \int_0^\infty x^{s - 1} \ln x \, e^{-x} \, dx . $$
设 $0 < a < b$。对于 $s \in (a, b)$ 和 $x > 0$，我们有 $x^{s - 1} \le x^{a - 1} + x^{b - 1}$，因为 $x^{s - 1} \le x^{a - 1}$ 对于 $x \le 1$，且 $x^{s - 1} \le x^{b - 1}$ 对于 $x \ge 1$。所以 $\partial_s (x^{s - 1} e^{-x}) = x^{s - 1} \ln x \, e^{-x}$ 有包络线
$$ g(x) = (x^{a - 1} + x^{b - 1}) \, |\ln x| \, e^{-x} . $$
在 $0$ 附近，对每个 $\varepsilon > 0$ 有 $|\ln x| \le C_\varepsilon x^{-\varepsilon}$，并且借助 $\varepsilon = \frac{a}{2}$，函数 $g$ 至多是 $x^{a/2 - 1}$ 的常数倍，而该量在 $(0, 1]$ 上可积。在 $\infty$ 附近，$e^{-x}$ 胜过任何幂和对数。所以 $g$ 可积，并且 @thm:mct-parameter-derivative 在 $(a, b)$ 上适用。
:::

::: check chk:mct-parameter
1. 设 $F(t) = \int_0^1 e^{tx} \, dx$。由 @eq:mct-derivative求 $F'(0)$，并用 $F(t) = \frac{e^t - 1}{t}$验证之。
2. 在证明@prop:mct-sinc-laplace时，为何包络$e^{-\delta x}$不能在整个$(0, \infty)$上成立？
3. 设$f(t, x) = \mathbf{1}_{[0, t]}(x)$在$[0, 1]$上。$F(t) = \int_0^1 f(t, x) \, dx$连续吗？@thm:mct-parameter-continuity是否在$t_0 = \frac12$处成立？
:::
