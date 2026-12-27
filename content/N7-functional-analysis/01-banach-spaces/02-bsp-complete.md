---
title: 完备性
---

Banach空间是其中每一个柯西序列都收敛的赋范空间（@def:nsp-banach-space）。N3证明了$C(K)$、$\ell^1$、$\ell^2$和$\ell^\infty$都是Banach空间（@thm:nsp-ck-banach）。它还给出了一个比柯西序列更容易使用的判据：赋范空间是完备的，当且仅当每一个绝对收敛的级数都收敛，且此时$\lVert \sum x_k \rVert \le \sum \lVert x_k \rVert$（@thm:nsp-absolute-series）。

::: example ex:bsp-geometric-series (一个级数在$C[0, 1]$)
设对于$k \ge 0$，有$u_k(x) = (x/2)^k$。则$\lVert u_k \rVert_\infty = 2^{-k}$，且$\sum 2^{-k} = 2$，所以级数在$C[0, 1]$中绝对收敛。其和为$f(x) = 2/(2 - x)$。@thm:nsp-absolute-series的尾部界给出部分和$s_n = \sum_{k \le n} u_k$的估计$\lVert f - s_n \rVert_\infty \le \sum_{k > n} 2^{-k} = 2^{-n}$。在$x = 1$处，$f(1) - s_n(1) = 2^{-n}$，因此该界是精确的。@fig:bsp-absolute-series展示了$s_3$中的$s_0$。
:::

::: figure fig:bsp-absolute-series {fig=n7-bsp-absolute-series width=0.7}
部分和$s_n(x) = \sum_{k = 0}^n (x/2)^k$（$n = 0, 1, 2, 3$）及其在$[0, 1]$上的极限$f(x) = 2/(2 - x)$。差值$f - s_n$在$x = 1$处最大，其值为$2^{-n}$。
:::

## 空间 $\ell^p$

::: theorem thm:bsp-ellp-complete ($\ell^p$空间是完备的)
对于$1 \le p \le \infty$，$\ell^p$是巴拿赫空间。子空间$c_0$和$c$在$\ell^\infty$中是闭的，因此它们也是巴拿赫空间。
:::

::: proof
设 $1 \le p < \infty$；N3 证明了情形 $p = \infty$。设 $x^{(n)} \in \ell^p$，且满足 $\sum_n \lVert x^{(n)} \rVert_p < \infty$。我们使用 @thm:nsp-absolute-series。

1. 每个位置$k$，$|x^{(n)}_k| \le \lVert x^{(n)} \rVert_p$。因此级数$\sum_n x^{(n)}_k$在$\mathbb{R}$内收敛。设$y_k$为其和，且设$s^N = \sum_{n \le N} x^{(n)}$。
2. 固定$K$和$N < L$。$\mathbb{R}^K$中的闵可夫斯基不等式给出
$$ \Big( \sum_{k \le K} \Big| \sum_{N < n \le L} x^{(n)}_k \Big|^p \Big)^{1/p} \le \sum_{N < n \le L} \lVert x^{(n)} \rVert_p \le t_N , \qquad t_N = \sum_{n > N} \lVert x^{(n)} \rVert_p . $$
3. 设 $L \to \infty$，然后得到 $K \to \infty$。这得出 $\lVert y - s^N \rVert_p \le t_N$。对于 $N = 0$，它表明 $y \in \ell^p$。由于 $t_N \to 0$，该级数在 $\ell^p$中收敛于 $y$。

N3 证明了 $c_0$ 在 $\ell^\infty$ 中是闭合的（@exr:nsp-c0-closed）。对于 $c$，设 $x^{(n)} \in c$ 在 $\ell^\infty$ 中收敛于 $x$。界 $|x_j - x_k| \le 2 \lVert x - x^{(n)} \rVert_\infty + |x^{(n)}_j - x^{(n)}_k|$ 表明 $x$ 是一组数的柯西序列。巴拿赫空间的闭子空间是完备的（@thm:cmpl-closed-subspace）。
:::

::: lean thm:bsp-ellp-complete
:::

空间$\ell^p$是$L^p$在$\mathbb{N}$上的计数测度，因此@thm:bsp-ellp-complete也是 Riesz-Fischer 定理（@thm:lsp-riesz-fischer）的一个情形。该定理说明，每一个满足$1 \le p \le \infty$的$L^p(\mu)$都是 Banach 空间，正如 N3 第 13 章所预告的那样。空间$c_{00}$在$\ell^\infty$中不闭：它的闭包是$c_0$（@exr:nsp-c0-closed）。

## 完备化

一个不完备的赋范空间稠密地嵌入到一个巴拿赫空间中，正如$\mathbb{Q}$嵌入在$\mathbb{R}$中一样。

::: theorem thm:bsp-completion (赋范空间的完备化)
设$X$为赋范空间。存在一个巴拿赫空间$\widehat{X}$和一个线性映射$\iota \colon X \to \widehat{X}$，使得对所有$x$都有$\lVert \iota x \rVert = \lVert x \rVert$，且$\iota(X)$在$\widehat{X}$中稠密。若$(Y, j)$是另一这样的数对，则存在唯一的线性双射$\varphi \colon \widehat{X} \to Y$，满足$\lVert \varphi z \rVert = \lVert z \rVert$和$\varphi \circ \iota = j$。
:::

::: lean thm:bsp-completion
:::

证明从@thm:cmpl-completion-exists给出的度量完备化开始，其点是$X$的柯西序列的等价类。和与数乘按$(x_n) + (y_n) = (x_n + y_n)$逐项定义，$(x_n)$所在等价类的范数为$\lim \lVert x_n \rVert$。要证明的是：这些运算不依赖于等价类中代表元的选取，并且@thm:cmpl-completion-exists中的唯一性映射是线性的。@exr:bsp-completion-proof要求写出细节。

如果$X$是巴拿赫空间$Y$的稠密子空间，那么$Y$连同包含映射是$X$的一个完备化。例如，$[0, 1]$上带一致范数的多项式空间$P$不完备（@exr:nsp-polynomials-incomplete）。由魏尔斯特拉斯逼近定理（@thm:weierstrass-approximation），$P$在巴拿赫空间$C[0, 1]$中稠密，所以$P$的完备化是$C[0, 1]$。同样，带范数$\lVert \cdot \rVert_1$的$C[0, 1]$的完备化是$L^1[0, 1]$（@prop:cmpl-l1-incomplete）。事实上，把$f \in L^1[0, 1]$用$0$延拓到$\mathbb{R}$，取一个紧支集的连续函数$g$，使其在$L^1(\mathbb{R})$中接近它（@thm:lsp-dense），再把$g$限制到$[0, 1]$。

::: example ex:bsp-c00-completion ($c_{00}$在$\ell^1$中的完备化)
给有限序列的空间$c_{00}$赋予范数$\lVert \cdot \rVert_1$。令$x^{(n)} = (1, \frac14, \frac19, \ldots, \frac1{n^2}, 0, 0, \ldots)$。对于$m > n$，
$$ \lVert x^{(m)} - x^{(n)} \rVert_1 = \sum_{k = n + 1}^{m} \frac1{k^2} < \sum_{k = n + 1}^{\infty} \frac1{k (k - 1)} = \frac1n , $$
所以$(x^{(n)})$是一个柯西序列。在$\ell^1$中，它收敛到$x = (1/k^2)_k$，且满足$\lVert x - x^{(n)} \rVert_1 < 1/n$。$x$的每一项均非零，因此$x \notin c_{00}$，且该序列在$c_{00}$中没有极限。每个$y \in \ell^1$都是其截断项的极限，因为$\sum_{k > n} |y_k| \to 0$。所以$c_{00}$在Banach空间$\ell^1$中是稠密的，其完备化为$\ell^1$。
:::

::: check chk:bsp-complete
1. 设 $u_k(x) = x^k / k!$在 $[0, 1]$上。证明 $\sum u_k$在 $C[0, 1]$上绝对收敛，并给出 $\lVert e^x - s_n \rVert_\infty$的一个界。
2. $c_{00}$带有范数$\lVert \cdot \rVert_2$是否完备？它的完备化是什么？
3. 在证明@thm:bsp-ellp-complete时，为何先设$L \to \infty$再设$K \to \infty$？
:::
