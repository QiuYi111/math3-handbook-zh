---
title: 练习
---

::: exercise exr:ldiff-indicator-maximal {level=1}
设 $f = \mathbf{1}_{[0, 1]}$ 在 $\mathbb{R}$ 上。求出每一个 $x$ 对应的 $Mf(x)$。验证 $Mf$ 是下半连续的，且 $Mf$ 不可积。
:::

::: exercise exr:ldiff-step-points {level=1}
设$f = \sum_{i=1}^{k} c_i \mathbf{1}_{[t_{i-1}, t_i)}$为一个分段常数函数，且具有$t_0 < t_1 < \dots < t_k$。求$f$的所有勒贝格点。
:::

::: exercise exr:ldiff-square-corner {level=1}
设$E = [0, 1]^2$在$\mathbb{R}^2$中。求$m(E \cap B(x, r)) / m(B(x, r))$在角点$x = (0, 0)$和边上的点$x = (\frac12, 0)$处当$r \to 0$时的极限。
:::

::: exercise exr:ldiff-sqrt {level=1}
证明$F(x) = \sqrt{x}$在$[0, 1]$上绝对连续，但并不 Lipschitz 连续。
:::

::: exercise exr:ldiff-maximal-log {level=2}
设当$0 < x < \frac12$时$f(x) = \frac{1}{x \log^2 x}$，其他处$f = 0$。证明$f \in L^1(\mathbb{R})$，且当$0 < x < \frac14$时$Mf(x) \ge \frac{1}{2x \lvert \log x \rvert}$。由此推出$Mf$不是局部可积的。
:::

::: exercise exr:ldiff-two-indicators {level=2}
设$f = \mathbf{1}_{[0, 1]} + \mathbf{1}_{[2, 3]}$。求$Mf(\frac32)$，并求当$x \ge 3$时的$Mf(x)$。当$0 < \alpha \le \frac14$时，求$m\{Mf > \alpha\}$，并与@thm:ldiff-maximal-inequality中的界比较。
:::

::: exercise exr:ldiff-window-average {level=2}
设$\varphi = \frac12 \mathbf{1}_{[-1, 1]}$在$\mathbb{R}$和$\varphi_\varepsilon(x) = \varepsilon^{-1} \varphi(x / \varepsilon)$上。证明$f * \varphi_\varepsilon(x) = A_\varepsilon f(x)$。对于$f = \mathbf{1}_{[0, 1]}$，求$f * \varphi_\varepsilon(0)$当$\varepsilon \to 0$时的极限。
:::

::: exercise exr:ldiff-ac-bv {level=2}
证明在$[a, b]$上绝对连续的函数具有有界变差。然后找出在$[0, 1]$上有界变差但不绝对连续的函数。
:::

::: exercise exr:ldiff-half-density {level=2}
设$E \subseteq \mathbb{R}$可测，且对每一个有界开区间$I$，都有$\frac{m(E \cap I)}{m(I)} \le \frac12$。证明$m(E) = 0$。
:::

::: exercise exr:ldiff-jump-derivative {level=2}
设 $J(x) = \sum_{k} d_k \mathbf{1}_{[x_k, \infty)}(x)$与$d_k > 0$、$\sum_k d_k < \infty$及不同的点$x_k$。使用@prop:ldiff-measure-derivative证明$J' = 0$几乎处处成立。
:::

::: exercise exr:ldiff-vitali-proof {level=3}
证明@thm:ldiff-vitali-lemma的第2部分。设$R < \infty$为半径的上确界。将球按半径属于$(2^{-j-1} R, 2^{-j} R]$分类。依次在每一类中选取一个最大不相交子族，并证明每个球$B$都与某个选定的球$B'$相交，且满足$B \subseteq 5B'$。
:::

::: exercise exr:ldiff-dyadic-maximal {level=3}
对$f \in L^1(\mathbb{R})$，令$M_d f(x)$为$\lvert f \rvert$在包含$x$的二进制区间$[j 2^{-k}, (j + 1) 2^{-k})$上的平均值的上确界，其中$k \in \mathbb{Z}$。证明$m\{M_d f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$。使用平均值大于$\alpha$的极大二进制区间。
:::

::: exercise exr:ldiff-lp-points {level=3}
设$1 \le p < \infty$，且$f$可测，满足$\lvert f \rvert^p \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$。证明对几乎每个$x$，当$r \to 0$时$A_r(\lvert f - f(x) \rvert^p)(x) \to 0$。对每个有理数$q$，把@thm:ldiff-lebesgue-differentiation用于$\lvert f - q \rvert^p$。
:::

::: exercise exr:ldiff-ftc-proof {level=3}
设$F$在$[a, b]$上绝对连续。证明$V_a^b(F) = \int_a^b \lvert F' \rvert$，它推广了@eq:bv-variation-integral。使用@thm:ldiff-ftc的证明中的变分函数$v$。
:::

::: exercise exr:ldiff-hardylittlewood1930 {level=4 source=hardylittlewood1930}
哈代和利特尔伍德[@hardylittlewood1930]对一端为$x$的区间取平均。设$M^+ f(x) = \sup_{h > 0} \frac1h \int_x^{x + h} \lvert f \rvert$。对$f \in L^1(\mathbb{R})$和$\alpha > 0$，证明$m\{M^+ f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$，常数为$1$。把F. 里斯（F. Riesz）的升日引理用于$G(x) = \int_0^x \lvert f \rvert - \alpha x$。
:::

::: exercise exr:ldiff-vitali1908 {level=4 source=vitali1908}
维塔利[@vitali1908]证明了维塔利覆盖的覆盖定理：若族$\mathcal{V}$由正长度的闭区间组成，且每个$x \in E$都落在$\mathcal{V}$中任意小长度的区间内。设$E \subseteq \mathbb{R}$有界。证明存在$\mathcal{V}$中两两不交的$I_1, I_2, \dots$，满足$m(E \setminus \bigcup_k I_k) = 0$。选取$I_{k+1}$，使其长度大于仍可能的最大长度的一半，并用$5 I_k$。
:::

::: exercise exr:ldiff-compute {level=2 compute=true}
使用 Go 包 `maximal`，该包实现 @alg:ldiff-maximal，取零一序列 `Sparse(1000, 0.01, 1)`。以 $Ma > \alpha$ 对 $\alpha = 0.05$、$0.1$、$0.25$ 和 $0.5$ 进行计点。将计数与离散界限 $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$ 比较。
:::

::: exercise exr:ldiff-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，证明常数在$\mathbb{R}$中的球$B(x, r)$上关于$r > 0$的平均值等于该常数。然后写出@thm:ldiff-lebesgue-differentiation关于 Vitali 族的陈述。
:::
