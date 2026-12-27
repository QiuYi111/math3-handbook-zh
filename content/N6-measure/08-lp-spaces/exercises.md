---
title: 练习
---

::: exercise exr:lsp-indicator {level=1}
设$\mu(A) > 0$，$c$为一个数。对$1 \le p \le \infty$，求$\lVert c \mathbf{1}_A \rVert_p$。当$\mu(A) = \infty$时，对哪些$p$，$\mathbf{1}_A$属于$L^p(\mu)$？
:::

::: exercise exr:lsp-conjugate {level=1}
求$p = \frac32$、$2$和$3$的共轭。证明：当$p, q \in (1, \infty)$共轭时，$(p - 1)(q - 1) = 1$且$q = \frac{p}{p - 1}$。
:::

::: exercise exr:lsp-inverse-sqrt {level=1}
设$a > 0$。对哪些$p \in [1, \infty]$，$x^{-a}$属于$L^p(0, 1)$？属于$L^p(1, \infty)$？证明它不属于任何$L^p(0, \infty)$。
:::

::: exercise exr:lsp-decay {level=2}
证明$(1 + |x|)^{-1}$属于$L^p(\mathbb{R})$当且仅当$1 < p \le \infty$。设$1 \le p < r < \infty$。利用这个函数和$x^{-1} \mathbf{1}_{(0, 1)}$各自的幂，证明$L^p(\mathbb{R})$和$L^r(\mathbb{R})$互不包含。
:::

::: exercise exr:lsp-ell-p {level=2}
设 $1 \le p < r \le \infty$。证明 $(k^{-1/p})_{k \ge 1}$ 在 $\ell^r$ 中但不在 $\ell^p$ 中，因此 @prop:lsp-inclusions 的包含关系是严格的。
:::

::: exercise exr:lsp-typewriter {level=1}
设$f_n$为@fig:lsp-typewriter的打字机。证明$f_n \to 0$在$L^p$中成立，对$p < \infty$成立，并且在依测度意义下成立，但在$L^\infty$中不成立。找出一个子列，它几乎处处收敛于$0$，正如@prop:lsp-riesz-subsequence所保证的。
:::

::: exercise exr:lsp-three-holder {level=2}
设 $p, q, r \in (1, \infty)$ 与 $\frac1p + \frac1q + \frac1r = 1$。证明 $\int |f g h| \, d\mu \le \lVert f \rVert_p \lVert g \rVert_q \lVert h \rVert_r$。
:::

::: exercise exr:lsp-limit-infinity {level=2}
设$f \in L^r(\mu)$，其中$r < \infty$。证明当$p \to \infty$时，$\lVert f \rVert_p \to \lVert f \rVert_\infty$。取集合$\{|f| > t\}$，对$t < \lVert f \rVert_\infty$给出下界；再用$|f|^p \le \lVert f \rVert_\infty^{p - r} |f|^r$给出上界。
:::

::: exercise exr:lsp-interpolation {level=2}
设$1 \le p_0 < p < p_1 < \infty$和$\frac1p = \frac{\theta}{p_0} + \frac{1 - \theta}{p_1}$满足$0 < \theta < 1$。证明$\lVert f \rVert_p \le \lVert f \rVert_{p_0}^\theta \lVert f \rVert_{p_1}^{1 - \theta}$。
:::

::: exercise exr:lsp-escape {level=1}
设$f_k = \mathbf{1}_{[k, k + 1]}$，定义在$\mathbb{R}$上。证明$f_k \to 0$在每一点成立，但不依测度收敛，且在任何$L^p$中都不成立。@prop:lsp-modes第 2 部分的哪个条件不满足？
:::

::: exercise exr:lsp-nearest-step {level=2}
设$V_n \subseteq L^2(0, 1)$是每个区间$(\frac{j - 1}{n}, \frac{j}{n})$上取常值的函数。证明$f$在$V_n$上的投影（@thm:lsp-projection）在每个区间上取$f$的平均值。求$f(x) = x$到$V_n$的距离。
:::

::: exercise exr:lsp-mollify-error {level=2}
设$\varphi$是$\mathbb{R}$上的偶光滑化子，且$0 < \varepsilon \le \frac12$。证明$\lVert \mathbf{1}_{[0, 1]} * \varphi_\varepsilon - \mathbf{1}_{[0, 1]} \rVert_1 = 2 \varepsilon \int |y| \varphi(y) \, dy$。
:::

::: exercise exr:lsp-compute {level=2 compute=true}
对$p = \frac32, 2, 3, 6$，画出$10\,000$对随机分量的向量$a, b \in \mathbb{R}^{10}$。求比值$H = \frac{\lVert a b \rVert_1}{\lVert a \rVert_p \lVert b \rVert_q}$和$M = \frac{\lVert a + b \rVert_p}{\lVert a \rVert_p + \lVert b \rVert_p}$的最大值。再找出两个满足$H = 1$的向量和两个满足$M = 1$的向量。
:::

::: exercise exr:lsp-lean {level=2 lean=true}
在 Lean 的 Mathlib 中，$f$的$L^p$范数是`eLpNorm f p μ`，取值于$[0, \infty]$。对`1 ≤ p`，证明`eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ`形式的闵可夫斯基不等式（@thm:lsp-minkowski），其中`MeasureTheory.eLpNorm_add_le`。
:::

::: exercise exr:lsp-dominated-measure {level=3}
设$1 \le p < \infty$，$f_k \to f$依测度收敛，且$|f_k| \le g$，其中$g \in L^p(\mu)$。证明$f_k \to f$在$L^p$中成立。对子列使用@prop:lsp-riesz-subsequence。
:::

::: exercise exr:lsp-clarkson {level=3}
设$2 \le p < \infty$。

1. 对于实数 $a$ 和 $b$，证明 $|a + b|^p + |a - b|^p \le 2^{p - 1} (|a|^p + |b|^p)$。与 $(a + b, a - b)$ 的 $\ell^2$ 范数比较。
2. 由此推出$\big\lVert \frac{f + g}{2} \big\rVert_p^p + \big\lVert \frac{f - g}{2} \big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big)$。
3. 设 $\lVert f \rVert_p = \lVert g \rVert_p = 1$ 和 $\lVert f - g \rVert_p \ge \delta$。证明 $\lVert \frac{f + g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$。
:::

::: exercise exr:lsp-riesz-dual {level=4}
设$1 < p \le 2$，设$q$为$p$的共轭，设$\Lambda$是$L^p[0, 1]$上的线性泛函，满足$|\Lambda f| \le C \lVert f \rVert_p$。证明存在$g \in L^q[0, 1]$，使得$\lVert g \rVert_q \le C$，且对所有$f \in L^p$，$\Lambda f = \int f g$成立 [@riesz1910]。

1. 使用$L^2 \subseteq L^p$和@prop:lsp-l2-functional求得$g \in L^2$。
2. 用$f = |g|^{q - 1} \operatorname{sign}(g) \mathbf{1}_{\{|g| \le N\}}$检验$\Lambda$。
3. 把公式从有界函数推广到整个$L^p$。
:::

::: exercise exr:lsp-kr-converse {level=4}
设$1 \le p < \infty$，且设$\mathcal{F} \subseteq L^p(\mathbb{R}^n)$完全有界。证明$\mathcal{F}$具有@thm:lsp-kolmogorov-riesz的三个性质。使用一个有限的$\delta$-网，并对它的每个点应用@prop:lsp-translation和控制收敛定理 [@hancheolsen2010]。
:::
