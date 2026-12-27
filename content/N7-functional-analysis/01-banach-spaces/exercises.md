---
title: 练习
---

::: exercise exr:bsp-harmonic {level=1}
设$x = (1, \frac12, \frac13, \ldots)$。求$\lVert x \rVert_2$和$\lVert x \rVert_\infty$。说明为什么$x \notin \ell^1$。对于哪些$p$，有$x \in \ell^p$？
:::

::: exercise exr:bsp-pnorm-limit {level=1}
利用@alg:bsp-pnorm的界$1 \le s \le n$，证明对$x \in \mathbb{R}^n$有$\lVert x \rVert_\infty \le \lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$。由此推出当$p \to \infty$时，$\lVert x \rVert_p \to \lVert x \rVert_\infty$。求$p = 1, 2, 4$时的$\lVert (3, 4) \rVert_p$。
:::

::: exercise exr:bsp-faber-parabola {level=1}
求$f(x) = x (1 - x)$在第$0$级和第$1$级的Faber-Schauder系数，以及值$f(0)$和$f(1) - f(0)$。猜测第$j$级的系数。
:::

::: exercise exr:bsp-quotient-axis {level=1}
在赋范为最大范数的平面上，设$M$是第一坐标轴。求$(1, 2)$所在的类的商范数。再对范数$\lVert \cdot \rVert_1$做同样的计算。
:::

::: exercise exr:bsp-l1-dense-l2 {level=2}
证明$\ell^1$是$\ell^2$的稠密子空间，但不是闭的。由此推出$\lVert \cdot \rVert_1$和$\lVert \cdot \rVert_2$不是$\ell^1$上的等价范数。给出序列$x$，使$\lVert x \rVert_1 / \lVert x \rVert_2$任意大。
:::

::: exercise exr:bsp-c1-norm {level=2}
在$C^1[0, 1]$上令$N(f) = |f(0)| + \lVert f' \rVert_\infty$。

1. 证明$N$是一个范数，它等价于@prop:nsp-derivative-limit上的范数$\lVert \cdot \rVert_{C^1}$。
2. 给$\mathbb{R} \times C[0, 1]$赋予范数$|a| + \lVert g \rVert_\infty$。证明$f \mapsto (f(0), f')$是把赋范空间$C^1[0, 1]$（范数为$N$）到该空间的等距同构。由此再推出$C^1[0, 1]$是完备的。
:::

::: exercise exr:bsp-basis-c {level=2}
证明$\mathbf{1} = (1, 1, \ldots)$后面接着$e_1, e_2, \ldots$是$c$的Schauder基。求$x \in c$的系数。
:::

::: exercise exr:bsp-c-c0-norms {level=2}
设$T \colon c \to c_0$是@prop:bsp-c-c0证明中的同构。

1. 对于$a > 0$，令$T_a x = (a L, x_1 - L, x_2 - L, \ldots)$，其中$L = \lim x_n$，所以$T_1 = T$。证明$T_a$是从$c$到$c_0$的同构，且$\lVert T_a \rVert = \max(a, 2)$、$\lVert T_a^{-1} \rVert = 1 + 1/a$。
2. 证明$\lVert T_a \rVert \, \lVert T_a^{-1} \rVert \ge 3$，当且仅当$a = 2$时取等号。由此推出$d(c, c_0) \le 3$。
3. 设$S$是从$c$到$c_0$的任意同构。证明$\lVert S \rVert \, \lVert S^{-1} \rVert > 1$。
:::

::: exercise exr:bsp-dist-c0 {level=2}
证明$\ell^\infty$中$x$到$c_0$的距离是$\limsup_n |x_n|$。因此，这正是$\ell^\infty / c_0$中$[x]$的商范数。
:::

::: exercise exr:bsp-quotient-open {level=2}
设$M$是赋范空间$X$的闭子空间。证明商映射$\pi$把$X$的开单位球映到$X/M$的开单位球上。由此推出$\pi$把开集映为开集。
:::

::: exercise exr:bsp-completion-proof {level=3}
证明@thm:bsp-completion。

1. 在$X$的Cauchy序列类上，证明和、数乘以及范数$\lim \lVert x_n \rVert$不依赖于类中代表元的选择。
2. 证明$\widehat{X}$是赋范空间，由@thm:cmpl-completion-exists知它完备，且$\iota x$（常数列所在的类）保持范数。
3. 证明@thm:cmpl-completion-exists中的映射$\varphi$是线性的。
:::

::: exercise exr:bsp-quotient-proof {level=3}
证明@thm:bsp-quotient-banach。补全陈述之后的各步：选择$x_k$、$\sum x_k$的收敛性，以及极限$\sum \xi_k = \pi x$。
:::

::: exercise exr:bsp-faber-rates {level=3}
设$f \in C[0, 1]$，并设$a_{j,k}$为其Faber-Schauder系数。

1. 若$|f(s) - f(t)| \le L |s - t|$对所有$s, t$成立，证明$|a_{j,k}| \le L 2^{-j-1}$和$\lVert f - L_n f \rVert_\infty \le L 2^{-n-1}$。
2. 若$f$具有连续的二阶导数，证明$\lVert f - L_n f \rVert_\infty \le \lVert f'' \rVert_\infty 4^{-n} / 8$，当$f(x) = x^2$时取等号。
:::

::: exercise exr:bsp-l1-nearest {level=3}
在平面上赋范数为$\lVert \cdot \rVert_1$时，求过$(1, 1)$且离$(1, 0)$最近的直线上的所有点。说明为什么这样的点有很多，以及为什么@thm:bsp-nearest-point不适用。再用$\lVert \cdot \rVert_2$和$\lVert \cdot \rVert_\infty$分别求最近点。
:::

::: exercise exr:bsp-banach-1922 {level=4 source=banach1922}
巴拿赫的论文 [@banach1922] 以实向量空间的法则、范数和完备性作为公理。接着研究可加且连续的操作。设$X$和$Y$为赋范空间，$F \colon X \to Y$满足对所有$x, y$有$F(x + y) = F(x) + F(y)$。

1. 证明对每个有理数$r$，$F(r x) = r F(x)$。
2. 若$\lVert F(x) \rVert \le B$对$\lVert x \rVert \le 1$成立，证明$F$连续。
3. 若$F$连续，证明$F$是线性的。由此推出：一个在单位球上有界的可加映射是有界线性映射。
:::

::: exercise exr:bsp-clarkson-1936 {level=4 source=clarkson1936}
Clarkson [@clarkson1936] 定义了均匀凸空间，并证明了当$1 < p < \infty$时$L^p$是均匀凸空间。本题说明这一条件比严格凸性更强。

1. 证明有限维的严格凸赋范空间是均匀凸的。
2. 在$\ell^1$上令$N(x) = \lVert x \rVert_1 + \lVert x \rVert_2$。证明$N$是与$\lVert \cdot \rVert_1$等价的范数，并且是严格凸的。
3. 证明$\ell^1$在$N$下不是均匀凸的。使用$x = \frac1n (e_1 + \dots + e_n)$和$y = \frac1n (e_{n+1} + \dots + e_{2n})$。
:::

::: exercise exr:bsp-compute {level=2 compute=true}
使用@alg:bsp-faber，求$x^2$和$e^x$到$12$层为止的Faber-Schauder系数。对每个$n \le 12$，求$\lVert f - L_n f \rVert_\infty$，以及相邻两层两个误差之比。与@exr:bsp-faber-rates比较。
:::

::: exercise exr:bsp-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，令`p : ℝ≥0∞`，并给定`[Fact (1 ≤ p)]`。证明`CompleteSpace (lp (fun _ : ℕ => ℝ) p)`，即@thm:bsp-ellp-complete中的实数序列情形。
:::
