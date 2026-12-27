---
title: 最佳逼近
---

开头的问题是：在$[-1, 1]$上，哪个二次函数最接近$f(x) = |x|$。本节给出两个答案，然后汇总本章的希尔伯特空间。

## 两个最佳的二次函数

@fig:hilb-opening展示了$f$中的两个二次函数。第一个函数$q(x) = x^2 + \frac18$在上确界范数下表现最佳。第二个函数$p(x) = \frac{3}{16} + \frac{15}{16} x^2$在$L^2[-1, 1]$的范数下表现最佳。右图显示了误差$f - q$和$f - p$。

::: example ex:hilb-sup-best (在上确界范数意义下的最佳二次函数)
设$e = f - q$。在$[0, 1]$上，$e(x) = x - x^2 - \frac18$，它从$x = 0$处的$-\frac18$上升到$x = \frac12$处的$\frac18$，再回落到$x = 1$处的$-\frac18$。因为$e$是偶函数，所以$[-1, 1]$上$|e| \le \frac18$，且$e$在$-1, -\frac12, 0, \frac12, 1$处取值$-\frac18, \frac18, -\frac18, \frac18, -\frac18$。

假设次数不超过$2$的多项式$r$在$[-1, 1]$上满足$|f - r| < \frac18$。那么$r - q = (f - q) - (f - r)$在五个点处的符号与$f - q$相同。所以$r - q$变号四次，有四个零点。次数不超过$2$且有四个零点的多项式是$0$，但$r - q$在五个点处都不等于$0$。所以不存在这样的$r$，$\lVert f - q \rVert_\infty = \frac18$是最小的上确界误差。
:::

这个论证没有说明如何求其他函数。对$L^2$的答案来自一种方法。令$\lVert g \rVert_2 = \big( \int_{-1}^{1} |g|^2 \big)^{1/2}$，则$\lVert f - p \rVert_2^2$是$p$的三个系数的二次函数，其最小值在某个线性方程组的解处取得。@ex:hilb-best-quadratic解这个方程组，并得到
$$ \lVert f - p \rVert_2 = \frac{1}{\sqrt{96}} \approx 0.1021 , \qquad \lVert f - q \rVert_2 = \sqrt{\frac{7}{480}} \approx 0.1208 . $$
$p$的上确界误差是$\frac{3}{16} = 0.1875$，在$x = 0$处取得。每个二次函数都在各自的范数下最优。对$p$的方法有效，是因为$L^2$的范数来自内积$\langle g, h \rangle = \int_{-1}^{1} \overline{g} h$，而最佳$p$是$f$在二次函数空间上的正交投影。

## 希尔伯特空间

内积空间是带有一个内积的向量空间。内积可以是实数情形，如A1（@def:inner-product-space），也可以是复数情形，如A2（@def:cip-hermitian-inner-product）。它的范数是$\lVert x \rVert = \langle x, x \rangle^{1/2}$，并且满足柯西-施瓦茨不等式$|\langle x, y \rangle| \le \lVert x \rVert \lVert y \rVert$（@thm:cip-cauchy-schwarz）。希尔伯特空间是关于此范数完备的内积空间，如N6第8.7节所述。本章的例子如下。

1. $\mathbb{K}^n$与$\langle x, y \rangle = \sum_{k=1}^{n} \overline{x_k} y_k$。它是完备的，因为每个柯西序列的坐标都是柯西序列。
2. $\ell^2$，由标量构成的序列$x = (x_1, x_2, \ldots)$，满足$\sum |x_k|^2 < \infty$，且满足$\langle x, y \rangle = \sum_{k \ge 1} \overline{x_k} y_k$。它通过@thm:bsp-ellp-complete而完备，其证明对复数标量同样成立。
3. $L^2(\mu)$ 对于一个测度 $\mu$，具有 $\langle f, g \rangle = \int \overline{f} g \, d\mu$。它由 @thm:lsp-riesz-fischer 可知是完备的。空间 $\ell^2$ 是在 $\{1, 2, \ldots\}$ 上的计数测度的情形。

并非每一个内积空间都是完备的。有限序列空间$c_{00}$，配备内积$\ell^2$，在$\ell^2$中是稠密的，但不等于它，因此它不完整。@sec:hilb-riesz说明了此类空间中会出现的问题。

## 带导数的函数空间

第三个例子的范数度量的是导数。设$H_0^1$为所有绝对连续（@def:ldiff-absolutely-continuous）的函数$f : [0, 1] \to \mathbb{R}$构成的集合，满足$f' \in L^2[0, 1]$和$f(0) = f(1) = 0$。在$H_0^1$上定义
$$ \langle f, g \rangle = \int_0^1 f'(x) g'(x) \, dx , \qquad \lVert f \rVert = \Big( \int_0^1 f'(x)^2 \, dx \Big)^{1/2} . $$
该积分存在，因为$f'$和$g'$位于$L^2[0, 1]$内。

::: example ex:hilb-h01-tent ($H_0^1$中的两个函数)
设 $f(x) = x (1 - x)$。则 $f'(x) = 1 - 2x$ 和 $\lVert f \rVert^2 = \int_0^1 (1 - 2x)^2 \, dx = \frac13$。设 $g(x) = \sin \pi x$。则 $g'(x) = \pi \cos \pi x$，所以 $\lVert g \rVert^2 = \frac{\pi^2}{2}$，且 $\langle f, g \rangle = \int_0^1 \pi (1 - 2x) \cos \pi x \, dx = \frac{4}{\pi}$。这接近于 $\lVert f \rVert \lVert g \rVert = \frac{\pi}{\sqrt6} \approx 1.283$，所以两个函数方向几乎相同。
:::

$H_0^1$的范数控制着$f$的值。对于$f = x(1 - x)$，下面的界给出$\frac14 = f(\frac12) \le \frac{1}{2 \sqrt3} \approx 0.289$。

::: proposition prop:hilb-h01 (空间$H_0^1$)
1. 形式$\langle f, g \rangle = \int_0^1 f' g'$是$H_0^1$上的一个内积。
2. 对每一个$f \in H_0^1$和$a \in [0, 1]$，$|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$，以及$\int_0^1 f^2 \le \frac16 \lVert f \rVert^2$。
3. $H_0^1$是完备的，因此是一个实希尔伯特空间。
:::

::: proof
由@thm:ldiff-ftc可知，每一个$f \in H_0^1$都满足$f(x) = \int_0^x f'$，因为$f(0) = 0$。

1. 这个形式是双线性的且对称的，且$\langle f, f \rangle \ge 0$。若$\langle f, f \rangle = 0$，则$f' = 0$几乎处处成立，因此$f(x) = \int_0^x f' = 0$对所有$x$成立。
2. 我们有 $f(a) = \int_0^a f'$ 和 $f(a) = -\int_a^1 f'$。在 $L^2$ 中应用柯西-施瓦茨不等式得到 $f(a)^2 \le a \int_0^a f'^2$ 和 $f(a)^2 \le (1 - a) \int_a^1 f'^2$。对于 $0 < a < 1$，将第一个界除以 $a$，将第二个界除以 $1 - a$，然后相加：
$$ f(a)^2 \Big( \frac1a + \frac{1}{1 - a} \Big) \le \int_0^1 f'^2 , \qquad \text{so} \qquad f(a)^2 \le a (1 - a) \lVert f \rVert^2 . $$
当$a = 0$和$a = 1$时，两边都是$0$。将不等式在$a \in [0, 1]$上对积分，使用$\int_0^1 a (1 - a) \, da = \frac16$。
3. 设$(f_n)$是$H_0^1$中的柯西序列。则$(f_n')$是$L^2[0, 1]$中的柯西序列，由@thm:lsp-riesz-fischer可知它收敛于$g$。由于$L^2[0, 1] \subseteq L^1[0, 1]$，可令$f(x) = \int_0^x g$。柯西-施瓦茨不等式给出$|f_n(x) - f(x)| \le \int_0^1 |f_n' - g| \le \lVert f_n' - g \rVert_2$，因此$f_n \to f$一致成立，且$f(1) = \lim f_n(1) = 0$。由@thm:ldiff-ftc知，$f$绝对连续，且在$f' = g$几乎处处成立。所以$f \in H_0^1$，且$\lVert f_n - f \rVert = \lVert f_n' - g \rVert_2 \to 0$。
:::

::: lean prop:hilb-h01
:::

第2部分中的点估计是最优的：@sec:hilb-riesz对每个$a$都能找到一个使等号成立的函数。

## 从$\mathbb{C}^n$到无限维

在$\mathbb{C}^n$中，每个子空间都是闭的，每个线性泛函都是有界的，且每个正交归一列都可以扩充为一个正交归一基。在无限维情形下，闭子空间、有界泛函和完备正交归一系取代了它们，向量成为级数的和。A2第14.6节预告过这一步。其谱定理在第10章给出。

::: check chk:hilb-examples
1. 求$\ell^2$中的$\lVert x \rVert$，其中$x = (2^{-k})_{k \ge 1}$；再求$y = (1, 0, 0, \ldots)$，其中$\langle x, y \rangle$。
2. 求$H_0^1$中的$\lVert f \rVert$，其中$f(x) = x$定义在$[0, \frac12]$上，$f(x) = 1 - x$定义在$[\frac12, 1]$上。检查@prop:hilb-h01第2部分的不等式在$a = \frac12$处是否成立。
3. 为什么$f(x) = x$不在$H_0^1$中？
:::
