---
title: 函数的大小
---

本章中，$(X, \mathcal{A}, \mu)$是测度空间，函数指定义在$X$上、取值于$[-\infty, \infty]$的可测函数。函数$f$的“大小”有$\int |f|$和$(\int f^2)^{1/2}$两种度量方式（@fig:lsp-opening）。同样的做法适用于任意$p \ge 1$。

## 范数 $\lVert f \rVert_p$

::: definition def:lsp-norm ($L^p$范数)
设 $1 \le p < \infty$。函数 $f$ 的 **$L^p$范数** 是
$$ \lVert f \rVert_p = \Big( \int |f|^p \, d\mu \Big)^{1/p} , $$
它是$[0, \infty]$中的一个数，且$\infty^{1/p} = \infty$。
:::

对于@fig:lsp-opening中的函数$f$，$\int |f|^p = \frac14 2^p + \frac34$。所以$\lVert f \rVert_1 = 1.25$，$\lVert f \rVert_2 \approx 1.323$，$\lVert f \rVert_4 \approx 1.476$，$\lVert f \rVert_{10} \approx 1.742$。随着$p$增大，$|f|$的大值越来越受重视，范数不断上升，趋近于高度$2$（@exr:lsp-limit-infinity）。

高度不应受零测集影响，因为零测集不改变积分值。所以我们只在差一个零测集的意义下衡量高度。

::: definition def:lsp-ess-sup (本质上确界)
函数$f$的**本质上确界**是
$$ \lVert f \rVert_\infty = \operatorname*{ess\,sup} |f| = \inf \{ M \ge 0 : |f| \le M \text{ almost everywhere} \} , $$
用$\inf \varnothing = \infty$。
:::

下确界是能达到的，即$|f| \le \lVert f \rVert_\infty$几乎处处成立。事实上，若$M = \lVert f \rVert_\infty < \infty$，则集合$\{|f| > M\}$是零测集$\{|f| > M + \frac1k\}$的并，其中$k \ge 1$取遍所有正整数。例如，指示函数$\mathbf{1}_{\mathbb{Q}}$在$\mathbb{R}$上的上确界为$1$，但$\lVert \mathbf{1}_{\mathbb{Q}} \rVert_\infty = 0$，因为$\mathbb{Q}$是零测集。

## 计数测度与单位球

设$\mu$为$\{1, 2\}$上的计数测度。一个函数就是$(x, y)$这样的数组，且
$$ \lVert (x, y) \rVert_p = \big( |x|^p + |y|^p \big)^{1/p}, \qquad \lVert (x, y) \rVert_\infty = \max(|x|, |y|) , $$
因为唯一的零测集是$\varnothing$。当$p = 2$时，这就是平面向量的长度。@fig:lsp-unit-balls画出了单位球$\{\lVert (x, y) \rVert_p \le 1\}$。

::: figure fig:lsp-unit-balls {fig=n6-lsp-unit-balls width=0.7}
平面的单位球$\lVert (x, y) \rVert_p \le 1$取$p = 1, 1.5, 2, 4$和$\infty$时（从内到外）。$p = 1$时球是转 45° 的正方形，$p = 2$时是圆盘，$p = \infty$时是正方形$[-1, 1]^2$。球随$p$增大而变大。
:::

$\{1, \dots, n\}$上的计数测度给出$\mathbb{R}^n$上的范数，N2 用它们处理$p = 1$和$p = \infty$。$\mathbb{N}$上的计数测度给出序列空间：有$\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$，如同 N3 中的$\ell^p$空间；还有$\lVert x \rVert_\infty = \sup_k |x_k|$。

## 空间 $L^p$

::: definition def:lsp-space ($L^p$空间)
设$1 \le p \le \infty$。若两个函数几乎处处相等，就称它们等价。**$L^p$空间** $L^p(\mu)$是所有满足$\lVert f \rVert_p < \infty$的函数$f$的等价类构成的集合。
:::

等价函数的范数相同：当$p < \infty$时，由@prop:lint-zero-ae用于$|f|^p$可得；当$p = \infty$时，因为集合$\{|f| > M\}$只差一个零测集。如同 N3 对$L^1[a, b]$所做的那样，我们把等价类当作函数，并记$f \in L^p$。我们用$L^p(\mathbb{R}^n)$表示$\mathbb{R}^n$上的勒贝格测度$m$，用$L^p(E)$表示可测集$E$上的$m$。于是$L^1(\mu)$是可积函数构成的空间（@def:lint-integrable），其范数为$\lVert f \rVert_1 = \int |f| \, d\mu$。

函数$f \in L^p$几乎处处有限：当$p < \infty$时，由@prop:lint-finite-ae用于$|f|^p$可知；当$p = \infty$时，因为$|f| \le \lVert f \rVert_\infty$几乎处处成立。所以的两个$L^p$中函数的和$f + g$几乎处处有定义。其结论属于$L^p$：当$p < \infty$时，
$$ |f + g|^p \le \big( 2 \max(|f|, |g|) \big)^p \le 2^p \big( |f|^p + |g|^p \big) , $$ {#eq:lsp-sum-bound}
对于$p = \infty$，$|f + g| \le \lVert f \rVert_\infty + \lVert g \rVert_\infty$几乎处处成立。也成立$\lVert c f \rVert_p = |c| \, \lVert f \rVert_p$。因此$L^p(\mu)$是向量空间。最后，$\lVert f \rVert_p = 0$当且仅当$f = 0$几乎处处成立（@prop:lint-zero-ae），即当$f$是$L^p$的零元时成立。三角不等式是尚缺的一个范数性质。@sec:lsp-holder证明了它，于是$L^p(\mu)$是一个赋范空间（@def:nsp-normed-space）。

::: check chk:lsp-norms
1. 求 $f(x) = x$ 在 $[0, 1]$ 上的三个范数 $\lVert f \rVert_1$、$\lVert f \rVert_2$ 和 $\lVert f \rVert_\infty$。
2. 对于 $\{1, 2\}$ 上的计数测度，求出三个范数 $\lVert (3, 4) \rVert_1$、$\lVert (3, 4) \rVert_2$ 和 $\lVert (3, 4) \rVert_\infty$。
3. 将 $[0, 1]$ 上的 $f(x) = x$ 在 $x = \frac12$ 处的值改为 $5$。为什么 $\lVert f \rVert_\infty$ 仍为 $1$？
:::
