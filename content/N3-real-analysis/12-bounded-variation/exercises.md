---
title: 练习
---

::: exercise exr:bv-variations {level=1}
求每个函数的总变差。

1. $f(x) = \sin x + \cos x$在$[0, 2\pi]$上。
2. 小数部分函数$f(x) = x - \lfloor x \rfloor$，定义在$[0, 3]$上。
3. $[-1, 1]$上的符号函数，在$0$处取值为$0$。
4. 有理数在$[0, 1]$上的示性函数。
5. 函数定义在$[0, 1]$上，满足$f(1/n) = 1/n^2$（$n = 1, 2, 3, \dots$），而在其他所有点处$f(x) = 0$。
:::

::: exercise exr:bv-rs-examples {level=1}
利用@prop:bv-step-integrator、@prop:bv-smooth-integrator以及积分运算的线性性质，计算每个积分。

1. $\int_0^2 x^2 \, d(x^3)$.
2. $\int_0^3 x \, d(\lfloor x \rfloor + x)$.
3. $\int_{-1}^{1} e^x \, d|x|$.
4. $\int_0^2 x^2 \, d(x - \lfloor x \rfloor)$.
:::

::: exercise exr:bv-jumps-example {level=1}
1. 令 $f(x) = x$ 在 $[0, 1)$ 上，$f(1) = 2$ 和 $f(x) = x + 2$ 在 $(1, 2]$ 上。求 $f$ 的跳跃，其跳跃函数 $J$ 以及连续部分 $f - J$。
2. 让 $r_1, r_2, r_3, \dots$ 列出 $(0, 1]$ 中的有理数，让 $f(x) = \sum_{k \colon r_k \le x} 2^{-k}$ 在 $[0, 1]$ 上。证明 $f$ 是递增的，$f$ 在 $r_k$ 处跳跃 $2^{-k}$，且 $f$ 在每个无理点处连续。求 $f - J$。
:::

::: exercise exr:bv-algebra {level=1}
设$f, g \in BV[a, b]$。

1. 证明 $V_a^b(f g) \le \lVert f \rVert_\infty V_a^b(g) + \lVert g \rVert_\infty V_a^b(f)$，因此 $f g \in BV[a, b]$。
2. 设对所有$x$都有$|g(x)| \ge m > 0$。证明$V_a^b(1/g) \le V_a^b(g)/m^2$。
3. 证明 $\max(f, g) \in BV[a, b]$。提示：$\max(f, g) = \frac12 (f + g + |f - g|)$。
4. 证明函数$x \sin(1/x)$（见@ex:bv-xsin）是$BV[0, 1]$中函数列的一致极限。因此$BV[0, 1]$在$C[0, 1]$中不闭合。
:::

::: exercise exr:bv-lipschitz-composition {level=2}
1. 设$f \in BV[a, b]$，并设$\varphi$在包含$f$的取值的一个区间上满足利普希茨条件，常数为$L$。证明$V_a^b(\varphi \circ f) \le L \, V_a^b(f)$。由此推出$|f|$和$f^2$有界变差。
2. 设 $f(x) = x^2 \sin(1/x^2)$ 对于 $x \ne 0$ 和 $f(0) = 0$。证明 $f$ 在 $[0, 1]$ 的每一点可导，但 $f \notin BV[0, 1]$。
3. 设 $g(x) = x^2 \sin^2(1/x)$ 对于 $x \ne 0$ 和 $g(0) = 0$，且设 $h(y) = \sqrt{y}$。证明 $g$ 和 $h$ 在 $[0, 1]$ 上有界变差，但 $h \circ g$ 没有。
:::

::: exercise exr:bv-jordan-examples {level=2}
对每个函数，求变差函数$v$及@eq:bv-jordan中的函数$p$和$n$。

1. $f(x) = |x|$在$[-1, 1]$上。
2. $f(x) = x^3 - 3x$在$[-2, 2]$上。
3. 函数定义在$[-1, 1]$上，满足$f(0) = 1$和$f(x) = 0$（$x \ne 0$）。$p$和$n$连续吗？
:::

::: exercise exr:bv-power-sine {level=2}
设 $a > 0$，且设 $f_a(x) = x^a \sin(1/x)$ 对于 $0 < x \le 1$ 和 $f_a(0) = 0$。

1. 证明 $f_a \notin BV[0, 1]$ 对于 $a \le 1$。
2. 证明当$a > 1$时$V_0^1(f_a) \le 2 + 1/(a - 1)$。提示：估计$\int_\varepsilon^1 |f_a'| \, dx$。
3. 证明$f_a$在$[0, 1]$上不是利普希茨函数，其中$1 < a < 2$。因此，类$BV$即使在$(0, 1]$上的可导函数中，也比利普希茨函数的类更大。
:::

::: exercise exr:bv-floor-integral {level=2}
设$n \ge 1$为一个整数。

1. 证明 $\int_0^n x \, d\lfloor x \rfloor = n (n + 1)/2$。
2. 利用@eq:bv-parts推出$\int_0^n \lfloor x \rfloor \, dx = n (n - 1)/2$，并直接验证。
3. 用两种方法计算$\int_0^n x^2 \, d\lfloor x \rfloor$，一次用@prop:bv-step-integrator，一次用@eq:bv-parts，并推出$\sum_{k = 1}^{n} k^2 = n (n + 1)(2n + 1)/6$。
:::

::: exercise exr:bv-cantor-integrals {level=2}
设$c$为康托函数，设$m_k = \int_0^1 x^k \, dc$。

1. 证明$m_1 = \frac12$，利用@eq:bv-parts以及@chk:bv-jumps的对称性$c(1 - x) = 1 - c(x)$。
2. 证明 $c(x/3) = c(x)/2$ 和 $c(\frac23 + \frac{x}{3}) = \frac12 + \frac12 c(x)$ 对于 $x \in [0, 1]$ 成立。
3. 将$[0, 1]$分成三等份，利用@prop:bv-change-variables证明$m_2 = \frac{1}{18} m_2 + \frac{1}{18} (4 + 4 m_1 + m_2)$。推出$m_2 = \frac38$。
:::

::: exercise exr:bv-compute {level=2 compute=true}
使用@alg:bv-rs-sum中的程序`stieltjes`，或自己编写程序。

1. 对于@ex:bv-mixed-distribution在$[-1, 2]$上的分布函数$F$，计算$\int x \, dF$的和，其中$n = 300, 3000, 30000$为等份数，标签为$t_i = x_{i-1} + \theta (x_i - x_{i-1})$，$\theta = 0, \frac12, 1$。证明误差为$(\theta - \frac34) h$，其中$h = 3/n$。
2. 从数字计算康托函数（@prop:bv-cantor-function的第3部分），并计算@exr:bv-cantor-integrals中$m_1$和$m_2$的和，其中$n = 3^4, 3^6, 3^8$为等份数。哪些标签恰好给出$m_1$？
3. 计算 $H_N - \ln N - \gamma$ 对 $N = 10, 100, 1000$，以 $\gamma = 0.5772156649$为条件，并将其与 @ex:bv-harmonic的界 $1/N$进行比较。
:::

::: exercise exr:bv-lean {level=2 lean=true}
在 Mathlib 中，函数`f`在集合`s`上的变差是`eVariationOn f s`，取值于$[0, \infty]$，且`BoundedVariationOn f s`表示`eVariationOn f s ≠ ∞`。用 Lean 表述并证明：

1. 一个在$[a, b]$上单调的函数在$[a, b]$上有界变差；
2. 它的变差是`ENNReal.ofReal (f b - f a)`；
3. 在$[a, b]$上满足利普希茨条件的函数，在$[a, b]$上有界变差。

使用`MonotoneOn.locallyBoundedVariationOn`、`MonotoneOn.eVariationOn_eq`和`LipschitzOnWith.locallyBoundedVariationOn`，以及`LocallyBoundedVariationOn`的定义。
:::

::: lean exr:bv-lean
:::

::: exercise exr:bv-jordan-minimal {level=3}
设$f \in BV[a, b]$，其中函数$p$和$n$来自@thm:bv-jordan。设$f = g - h$，其中$g$和$h$均递增。

1. 证明$g - p$和$h - n$是递增的。提示：对于$x < y$，将$V_x^y(f)$与$(g(y) - g(x)) + (h(y) - h(x))$进行比较。
2. 推出：$V_a^b(f)$是所有这样的数对中$\big( g(b) - g(a) \big) + \big( h(b) - h(a) \big)$的最小值。
:::

::: exercise exr:bv-common-discontinuity {level=3}
在$[0, 2]$上，设$f = 0$在$[0, 1]$上、$f = 1$在$(1, 2]$上，并设$\alpha = 0$在$[0, 1)$上、$\alpha = 1$在$[1, 2]$上。

1. 证明$\int_0^2 f \, d\alpha$在@def:bv-rs-integral的意义下不存在。
2. 证明：对每一个包含点$1$的分割$P$，以及每一种标签的选取，都有$S(f, \alpha, P, t) = 0$。因此，当分割通过细化越来越细时，积分存在，且等于$0$。
3. 证明：若积分在@def:bv-rs-integral的意义下存在，则它在细化的意义下也存在，且取值相同。
:::

::: exercise exr:bv-cantor-holder {level=3}
设$c$为康托函数，设$s = \ln 2 / \ln 3$。

1. 证明$c$在$C_n$的每一个$2^n$区间上增加$2^{-n}$，且$c$在每个长度为$3^{-n}$的区间上变化至多$2 \cdot 2^{-n}$。
2. 推出：对所有$x, y \in [0, 1]$，$|c(x) - c(y)| \le 4 |x - y|^s$。
3. 证明对所有$x, y$，不存在有界$|c(x) - c(y)| \le K |x - y|^r$满足$r > s$。提示：$c(3^{-n})$。
:::

::: exercise exr:bv-helly-convergence {level=3}
设$\alpha_n, \alpha \colon [a, b] \to \mathbb{R}$，对所有$n$有$V_a^b(\alpha_n) \le M$，并对每个$x$设$\alpha_n(x) \to \alpha(x)$。

1. 证明 $V_a^b(\alpha) \le M$。
2. 设$f$连续，$P$是网格为$\delta$的分割，标签为$t$。证明：对每个$\beta \in BV[a, b]$，$\big| \int_a^b f \, d\beta - S(f, \beta, P, t) \big| \le \omega(\delta) V_a^b(\beta)$，其中$\omega$是$f$的连续性模。
3. 推导出 $\int_a^b f \, d\alpha_n \to \int_a^b f \, d\alpha$ 对每个 $f \in C[a, b]$ 成立。
4. 证明变差上的界是必要的：找$\alpha_n \to 0$在$[0, 1]$上逐点成立，以及连续函数$f$，使得对所有$n$有$\int_0^1 f \, d\alpha_n = 1$。
:::

::: exercise exr:bv-helly {level=3}
证明赫利选择定理：若$|f_n(a)| \le M$且对所有$n$有$V_a^b(f_n) \le M$，则$(f_n)$有一个子列在$[a, b]$的每一点收敛到函数$f$，且$V_a^b(f) \le M$。

1. 设$g_n$递增且$0 \le g_n \le M$。利用@prop:asc-diagonal找出一个子列，它在$D = (\mathbb{Q} \cap [a, b]) \cup \{a, b\}$的每一点收敛到$D$上的递增函数$\varphi$。
2. 设 $G(x) = \sup \{ \varphi(d) : d \in D, d \le x \}$。证明子列在每个点 $x$ 处收敛于 $G(x)$，其中 $G$ 连续。
3. 使用@prop:monotone-discontinuities-countable和对角线论证再次可得在每一点上的收敛性。
4. 利用@thm:bv-jordan证明该定理。
:::

::: exercise exr:bv-riesz {level=4 source=riesz1909}
本题使积分器@thm:bv-riesz唯一。若$\alpha(a) = 0$且$\alpha$在$(a, b)$的每一点处从右连续，则称$\alpha \in BV[a, b]$为正规化的。

1. 设$\gamma \in BV[a, b]$，对每个$f \in C[a, b]$有$\int_a^b f \, d\gamma = 0$。证明$\gamma(b) = \gamma(a)$，且对每个$t \in [a, b)$有$\gamma(t^+) = \gamma(a)$。提示：将@eq:bv-parts应用于@eq:bv-riesz-ramp中的函数$h_{t, n}$，并证明$\int_a^b \gamma \, dh_{t, n} = -n \int_t^{t + 1/n} \gamma \, dx$。
2. 推导出：若两个归一化的积分器产生相同的泛函，则它们相等。
3. 证明函数$\alpha$的@prop:bv-riesz-positive是归一化的。
4. 推出：在$C[a, b]$上的每个有界线性泛函$\Lambda$恰有一个归一化积分器$\alpha$，且$V_a^b(\alpha) = \lVert \Lambda \rVert$。
:::

::: exercise exr:bv-young {level=4 source=young1936}
L. C. Young 把积分推广到了一些不具有有界变差的积分器。设$f, g \colon [0, 1] \to \mathbb{R}$满足$|f(x) - f(y)| \le K |x - y|^\beta$和$|g(x) - g(y)| \le K |x - y|^\eta$，其中$\beta + \eta > 1$。设$x_i = i 2^{-n}$，并设$S_n = \sum_{i = 1}^{2^n} f(x_{i-1}) \big( g(x_i) - g(x_{i-1}) \big)$。

1. 证明 $S_{n+1} - S_n = \sum_{i} \big( f(u_i) - f(x_{i-1}) \big) \big( g(x_i) - g(u_i) \big)$，其中 $u_i$是 $[x_{i-1}, x_i]$的中点。
2. 推出$|S_{n+1} - S_n| \le K^2 2^{-n(\beta + \eta - 1)}$，并证明$S_n$收敛。
3. 设 $f = g$ 和 $\beta > \frac12$。证明 $S_n \to \frac12 \big( f(1)^2 - f(0)^2 \big)$。
4. 设$T$为高木函数（@def:fs-takagi）。利用@exr:fs-takagi-modulus证明$f = g = T$的和式$S_n$收敛于$0$。
:::
