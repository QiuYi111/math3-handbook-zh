---
title: 单位球的形状
---

取平面中的$x = (1, 0)$和$y = (0, 1)$。在范数$\lVert \cdot \rVert_1$下，二者都是单位向量，其中点$m = (\frac12, \frac12)$也是单位向量。在范数$\lVert \cdot \rVert_2$下，中点的范数为$\frac12 \sqrt2 \approx 0.707$，远在球内部。@fig:bsp-convexity展示了这两种情形。单位球面的一段平直部分能让中点仍留在球面上，本节说明它也会破坏最近点的存在性。

::: figure fig:bsp-convexity {fig=n7-bsp-convexity width=0.7}
平面中$\lVert \cdot \rVert_1$和$\lVert \cdot \rVert_2$的单位球面，以及$x = (1, 0)$、$y = (0, 1)$和它们的中点$m = \frac12 (x + y)$。在$\ell^1$中，连接$x$和$y$的线段位于球面上。在$\ell^2$中，中点位于球内部。
:::

::: definition def:bsp-uniformly-convex (严格凸空间和一致凸空间)
设$X$为赋范空间。

1. $X$是**严格凸空间**，如果$\lVert x \rVert = \lVert y \rVert = 1$和$x \ne y$推出$\lVert \frac12 (x + y) \rVert < 1$。
2. 若对每个$\varepsilon \in (0, 2]$，都存在$\delta > 0$，使得$\lVert x \rVert \le 1$、$\lVert y \rVert \le 1$和$\lVert x - y \rVert \ge \varepsilon$推出$\lVert \frac12 (x + y) \rVert \le 1 - \delta$，则称$X$是**一致凸**的。
:::

::: lean def:bsp-uniformly-convex
:::

一致凸空间是严格凸的：对单位向量$x \ne y$，取$\varepsilon = \lVert x - y \rVert$。

::: proposition prop:bsp-not-strictly-convex (平直的单位球面)
空间$\ell^1$、$\ell^\infty$、$c_0$、$C[0, 1]$和$L^1[0, 1]$都不是严格凸的。
:::

::: proof
在每一处我们给出单位向量 $x \ne y$ 与 $\lVert \frac12 (x + y) \rVert = 1$。在 $\ell^1$ 中，取 $e_1$ 和 $e_2$。在 $\ell^\infty$ 和 $c_0$ 中，取 $e_1 + e_2$ 和 $e_1 - e_2$，其中中点为 $e_1$。在 $C[0, 1]$ 中，取常数 $1$ 和函数 $t \mapsto t$，其中中点为 $t \mapsto \frac12 (1 + t)$，其最大值为 $1$，出现在 $t = 1$。在 $L^1[0, 1]$ 中，取 $2 \cdot \mathbf{1}_{[0, 1/2]}$ 和 $2 \cdot \mathbf{1}_{[1/2, 1]}$，其中中点为 $1$。
:::

::: lean prop:bsp-not-strictly-convex
:::

::: example ex:bsp-l2-uniformly-convex (希尔伯特空间)
$L^2(\mu)$的范数满足平行四边形法则$\lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2$。对于$\lVert x \rVert, \lVert y \rVert \le 1$和$\lVert x - y \rVert \ge \varepsilon$它给出
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 \le 1 - \frac{\varepsilon^2}{4} , \qquad \delta = 1 - \sqrt{1 - \varepsilon^2/4} . $$
所以$L^2(\mu)$，以及随之而来的$\ell^2$，是均匀凸的。在每个具有内积的空间中也是如此（第二章）。
:::

## 克拉克森不等式

对于$p \ne 2$，平行四边形法则失效，但克拉克森发现了起同样作用的不等式。

::: proposition prop:bsp-clarkson (克拉克森)
当$1 < p < \infty$时，对每个测度$\mu$，空间$L^p(\mu)$都是一致凸的。特别地，$\ell^p$是一致凸的。
:::

::: proof
设 $\lVert f \rVert_p, \lVert g \rVert_p \le 1$ 和 $\lVert f - g \rVert_p \ge \varepsilon$。对于 $p \ge 2$，@exr:lsp-clarkson的第2部分给出
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^p + \Big\lVert \frac{f - g}{2} \Big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big) \le 1 . $$
所以$\lVert \frac12 (f + g) \rVert_p^p \le 1 - (\varepsilon/2)^p$，因此$\delta = 1 - (1 - (\varepsilon/2)^p)^{1/p}$可取。对于$1 < p < 2$，我们不加证明地给出克拉克森第二不等式[@clarkson1936]。令$q = p/(p - 1)$，它可写为
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^q + \Big\lVert \frac{f - g}{2} \Big\rVert_p^q \le \Big( \frac12 \lVert f \rVert_p^p + \frac12 \lVert g \rVert_p^p \Big)^{q - 1} , $$
同样的步骤得到$\delta = 1 - (1 - (\varepsilon/2)^q)^{1/q}$。
:::

::: lean prop:bsp-clarkson
:::

::: example ex:bsp-delta-numbers (当$\varepsilon = 1$时，$\delta$的值)
取$\varepsilon = 1$。在$L^2(\mu)$中，@ex:bsp-l2-uniformly-convex给出$\delta = 1 - \sqrt3/2 \approx 0.134$。在$L^4(\mu)$中，上述证明给出$\delta = 1 - (15/16)^{1/4} \approx 0.0160$，它更小但仍为正。在$\ell^4$中，单位向量$e_1$和$e_2$满足$\lVert e_1 - e_2 \rVert_4 = 2^{1/4} \ge 1$和$\lVert \frac12 (e_1 + e_2) \rVert_4 = 2^{-3/4} \approx 0.595$，远低于$1 - \delta$。在$\ell^1$中，没有$\delta > 0$能成立。单位向量$x = e_1$和$y = \frac12 (e_1 + e_2)$满足$\lVert x - y \rVert_1 = 1$，它们的中点$(\frac34, \frac14, 0, \ldots)$的范数为$1$。
:::

## 最近点

::: theorem thm:bsp-nearest-point (最近点)
设$X$是一致凸的巴拿赫空间，$C$是非空闭凸子集，且$x \in X$。恰有一个$c \in C$满足$\lVert x - c \rVert = \inf_{z \in C} \lVert x - z \rVert$。
:::

::: proof
把$C$换成$C - x$；于是$x = 0$。令$d = \inf_{z \in C} \lVert z \rVert$。若$d = 0$，则$0$是$C$中点的极限，所以$0 \in C$，且范数为$0$的点只有$0$一个。令$d > 0$，取$c_n \in C$满足$\lVert c_n \rVert \to d$。

1. 数列 $(c_n)$ 是一个柯西数列。设 $0 < \varepsilon \le 2$，且 $\delta$ 属于 $\varepsilon/(d + 1)$ 在 @def:bsp-uniformly-convex 中。取 $N$，使其满足 $\lVert c_n \rVert < \min(d + 1, d/(1 - \delta))$ 对于 $n \ge N$。设 $m, n \ge N$ 和 $r = \max(\lVert c_m \rVert, \lVert c_n \rVert)$。假设 $\lVert c_m - c_n \rVert \ge \varepsilon$。则 $c_m/r$ 和 $c_n/r$ 位于单位球内，且距离至少为 $\varepsilon/r \ge \varepsilon/(d + 1)$。因此 $\lVert \frac12 (c_m + c_n) \rVert \le r (1 - \delta) < d$。但 $\frac12 (c_m + c_n) \in C$，因为 $C$ 是凸集，且其范数至少为 $d$。所以 $\lVert c_m - c_n \rVert < \varepsilon$。
2. $X$是完备的，且$C$是闭的，所以$c_n \to c \in C$，且$\lVert c \rVert = d$。
3. 若$c' \in C$还满足$\lVert c' \rVert = d$和$c' \ne c$，则对$c/d$和$c'/d$应用严格凸性，得到$\lVert \frac12 (c + c') \rVert < d$，同时有$\frac12 (c + c') \in C$。这不可能成立，所以$c$是唯一的。
:::

::: lean thm:bsp-nearest-point
:::

对于希尔伯特空间 $X$，这是 @thm:lsp-projection 的第一部分。没有一致凸性，该定理不成立。在 $\lVert \cdot \rVert_1$ 所定义的平面上，每个点 $(t, t)$ 满足 $0 \le t \le 1$，到 $(1, 0)$ 的距离为 $1$，且它在通过 $(1, 1)$（@exr:bsp-l1-nearest）的直线上距离最近。在 $c_0$ 中，甚至存在性都失效。

::: example ex:bsp-no-nearest (在$c_0$中没有最近点)
在$c_0$中，设$\varphi(x) = \sum_{k \ge 1} 2^{-k} x_k$和$C = \{ x \in c_0 : \varphi(x) = 1 \}$。由于$|\varphi(x)| \le \lVert x \rVert_\infty$，$\varphi$有界，且$C$是闭凸的。每个$x \in C$都满足$\lVert x \rVert_\infty > 1$。事实上，$1 = \varphi(x) \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$，而第二步取等号需要$|x_k| = \lVert x \rVert_\infty$对每个$k$都成立。这并不成立，因为$x \ne 0$且$x_k \to 0$。但点$x^{(n)}$的前$n$项等于$t_n = 1/(1 - 2^{-n})$，其余项为$0$，它属于$C$，且$\lVert x^{(n)} \rVert_\infty = t_n \to 1$。因此，从$0$到$C$的距离为$1$，而$C$中没有任何点达到这个距离。
:::

::: check chk:bsp-convexity
1. 对于平面中的$x = (1, 0)$和$y = (0, 1)$，求$\lVert \frac34 x + \frac14 y \rVert_4$，并将其与$\lVert \frac34 x + \frac14 y \rVert_1$比较。
2. 求$\varepsilon = \frac12$在$\ell^2$和$\ell^4$中的$\delta$。
3. 证明@thm:bsp-nearest-point的过程中，哪一步使用了$C$的凸性？
:::
