---
title: 练习
---

::: exercise exr:mfn-three-values {level=1}
设$f = 2 \cdot \mathbf{1}_{[0, 1)} - \mathbf{1}_{[1, 2)}$在$\mathbb{R}$上，因此$f$取三个值$2$、$-1$和$0$。

1. 求每个实数$t$对应的$\{f > t\}$。
2. 求所有集合$f^{-1}(B)$，其中$B$取遍博雷尔集。一共有多少个？
:::

::: exercise exr:mfn-cantor-indicator {level=1}
设$C$为康托尔集。证明$\mathbf{1}_C$是博雷尔可测的，并且几乎处处等于$0$。求函数$\mathbf{1}_C$的连续点集合。
:::

::: exercise exr:mfn-standard-form {level=1}
把$\mathbb{R}$上的$\varphi = \mathbf{1}_{[0, 3]} - \mathbf{1}_{[1, 2]} + 2 \cdot \mathbf{1}_{[2, 4]}$写成标准形式。
:::

::: exercise exr:mfn-rational-test {level=2}
设$f : X \to \overline{\mathbb{R}}$是定义在可测空间$(X, \mathcal{A})$上的函数。

1. 证明：若对每个有理数$q$，都有$\{f > q\} \in \mathcal{A}$，则$f$是可测的。
2. 证明：若对每个实数$t$，有$\{f \ge t\} \in \mathcal{A}$，则$f$是可测的。
:::

::: exercise exr:mfn-abs-not-enough {level=2}
设$A \subseteq \mathbb{R}$是一个勒贝格不可测集，例如维塔利集，且设$f = \mathbf{1}_A - \mathbf{1}_{\mathbb{R} \setminus A}$。证明$|f|$和$f^2$是博雷尔可测的，但$f$不是勒贝格可测的。
:::

::: exercise exr:mfn-convergence-set {level=2}
设$f_1, f_2, \dots : X \to \mathbb{R}$可测。

1. 证明集合$\{x : \lim_n f_n(x) \text{ exists in } \mathbb{R}\}$可测。用$\limsup_n f_n$和$\liminf_n f_n$表示它。
2. 证明同一个集合等于$\bigcap_{k} \bigcup_{N} \bigcap_{m, n \ge N} \{|f_m - f_n| \le \frac1k\}$，其中$k, N, m, n \ge 1$。
:::

::: exercise exr:mfn-exp-image {level=2}
设$T(x) = e^x$定义在$[0, 1]$上，并配以勒贝格测度$m$。求$T_*m([1, t])$（$1 \le t \le e$），并求出密度$h$，使$T_*m([a, b]) = \int_a^b h(y) \, dy$对$1 \le a < b \le e$成立。
:::

::: exercise exr:mfn-distribution-jumps {level=2}
设$\mu$为有限测度，$f$为可测函数。证明$\lambda_f(t-) - \lambda_f(t) = \mu\{|f| = t\}$对$t > 0$成立，其中$\lambda_f(t-)$表示左极限。证明$\lambda_f$至多有可数个跳跃点。
:::

::: exercise exr:mfn-egorov-sharp {level=2}
1. 设$f_n(x) = x^n$定义在$[0, 1]$上。证明不存在零测集$Z$，使得$f_n \to \mathbf{1}_{\{1\}}$在$[0, 1] \setminus Z$上一致成立。因此，叶戈罗夫定理中的小集合的测度不能为$0$。
2. 设$f_n = \mathbf{1}_{[n, \infty)}$定义在$\mathbb{R}$上。证明$f_n \to 0$在每一点成立，并证明$f_n \to 0$在任何集合$E$上都不一致成立，其中$m(\mathbb{R} \setminus E) < \infty$。
:::

::: exercise exr:mfn-staircase-compute {level=2 compute=true}
对$f(x) = 1/x$在$(0, 1]$上运行@alg:mfn-staircase中的阶梯程序，网格取$10^5$个中点。

1. 验证在每个网格点处$\varphi_n \le \varphi_{n+1} \le f$对$n \le 12$成立，并且在$f < n$成立处$f - \varphi_n \le 2^{-n}$成立。
2. 估计$m\{f - \varphi_n > 2^{-n}\}$对$n = 2, 4, 8$的值，并证明精确值为$1/(n + 2^{-n})$。
:::

::: exercise exr:mfn-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，用两种方法证明映射`fun x : ℝ => x ^ 2 + Real.sin x`是`Measurable`：一是使用`Measurable.add`、`measurable_id.pow_const`和`Real.measurable_sin`，二是使用策略`fun_prop`。
:::

::: exercise exr:mfn-composition-lebesgue {level=3}
设$\varphi$、$W$和$A = \varphi^{-1}(W)$如@exr:omeas-non-borel所述，且设$\psi = \varphi^{-1} : [0, 2] \to [0, 1]$。证明$\mathbf{1}_A$是勒贝格可测的，$\psi$是连续的，而$\mathbf{1}_A \circ \psi = \mathbf{1}_W$不是勒贝格可测的。
:::

::: exercise exr:mfn-incomplete-limit {level=3}
设$m$是限制在$\mathbb{R}$的博雷尔集上的勒贝格测度。找出博雷尔可测函数$f_n$和一个不是博雷尔可测的函数$f$，使得$f_n \to f$几乎处处成立（关于$m$）。因此，@prop:mfn-ae-change的第 2 部分需要完备测度。
:::

::: exercise exr:mfn-lusin-converse {level=3}
设$f : \mathbb{R} \to \mathbb{R}$。假设对每个$\varepsilon > 0$，存在闭集$F$，满足$m(\mathbb{R} \setminus F) < \varepsilon$，且$f$在$F$上的限制是连续的。证明$f$是勒贝格可测的。
:::

::: exercise exr:mfn-egoroff-1911 {level=4 source=egoroff1911}
Egoroff 在一篇三页的札记中证明了他的定理 [@egoroff1911]。对勒贝格测度证明如下形式的定理：若在 $[a, b]$ 上几乎处处有 $f_n \to f$，其中 $f_n$ 勒贝格可测且 $\varepsilon > 0$，则存在闭集 $F \subseteq [a, b]$，满足 $m([a, b] \setminus F) < \varepsilon$，且在该闭集上 $f_n \to f$ 一致成立。将你的命题与该札记中的命题作比较。
:::

::: exercise exr:mfn-lusin-1912 {level=4 source=lusin1912}
卢津的短文[@lusin1912]证明了：可测函数在测度接近满的闭集上是连续的。按以下步骤，用叶戈罗夫定理给出@thm:mfn-lusin的第二个证明，其中$f$定义在$[0, 1]$上。

1. 对勒贝格可测集$A \subseteq [0, 1]$，找出连续函数$g_n$，使得$g_n \to \mathbf{1}_A$几乎处处成立。利用闭集$F_n \subseteq A$和开集$U_n \supseteq A$，其中$m(U_n \setminus F_n) < 2^{-n}$。
2. 由此推出：每一个勒贝格可测函数$f$在$[0, 1]$上都是连续函数序列的几乎处处极限。
3. 应用@exr:mfn-egoroff-1911并完成证明。
:::
