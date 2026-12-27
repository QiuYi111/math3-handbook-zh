---
title: 函数代数
---

从现在开始，$K$是一个紧度量空间，$C(K)$是定义在$K$上的连续实值函数的巴拿赫空间，配备最大范数$\lVert f \rVert_\infty$（@thm:nsp-ck-banach）。在$[a, b]$上的多项式之和、乘积以及常数倍仍然是多项式，且多项式$x$在不同点上取不同的值。马歇尔·斯通曾问：在$K$上具有这些性质的函数集合，哪些在$C(K)$中是稠密的？

## C(K) 的子代数

::: definition def:sw-subalgebra (函数的代数运算)
一个集合$A \subseteq C(K)$是$K$上的**函数代数**，或$C(K)$的子代数，当它是$C(K)$的线性子空间，并且对所有$f, g \in A$满足$fg \in A$。
:::

::: lean def:sw-subalgebra
:::

::: example ex:sw-algebras (函数代数)
1. 多项式作为在$[a, b]$上的函数。在$[-1, 1]$上的偶多项式，满足$p(-x) = p(x)$。
2. 函数$f \in C[0, 1]$具有$f(0) = 0$。没有常数项的多项式。
3. 在$K$上的利普希茨函数（@def:mcont-lipschitz）。对于具有利普希茨常数$L_f$和$L_g$的$f$与$g$，
$$ |f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)| \le \big( \lVert f \rVert_\infty L_g + \lVert g \rVert_\infty L_f \big) d(x, y) . $$
4. $\sum_{k=0}^{n} c_k e^{-kx}$在$[0, 1]$上的函数，因为$e^{-jx} e^{-kx} = e^{-(j + k)x}$。
:::

$[-1, 1]$ 上的奇多项式构成一个线性子空间，但 $x \cdot x = x^2$ 不是奇的，因此它们不构成一个代数。函数代数的交集仍然是一个函数代数。因此，对于每个集合 $S \subseteq C(K)$，都存在一个包含 $S$ 的最小代数。它由 $S$ 中有限个元素的不含常数项的多项式构成。

::: proposition prop:sw-closure-algebra (一个代数的闭包)
如果$A$是$C(K)$的子代数，则其在$C(K)$中的闭包$\overline A$是$C(K)$的子代数。
:::

::: proof
设$f, g \in \overline A$和$c \in \mathbb{R}$，并选取$f_n, g_n \in A$，使其具有$f_n \to f$和$g_n \to g$，均匀地。则$f_n + g_n \to f + g$和$c f_n \to c f$，因此$\overline A$是线性子空间。范数$\lVert f_n \rVert_\infty$有界，设其不超过$B$，且
$$ \lVert f_n g_n - f g \rVert_\infty \le \lVert f_n \rVert_\infty \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty \le B \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty . $$
这趋近于$0$，所以$fg$是元素$f_n g_n$的极限，属于$A$和$fg \in \overline A$。
:::

::: lean prop:sw-closure-algebra
:::

## 两个必要条件

什么时候子代数$A$在$C(K)$中是稠密的？假设$K$中的两个点$x \ne y$对所有$f \in A$满足$f(x) = f(y)$。函数集$h$满足$h(x) = h(y)$在$C(K)$中是闭集，因为一致极限保持这一等式。因此它包含$\overline A$。函数$h = d(\cdot, x)$是连续的，且具有$h(x) = 0 \ne h(y)$，所以$h$不在$\overline A$中，因而$A$不是稠密的。同样地，如果某个点$x$对所有$f \in A$满足$f(x) = 0$，那么$\overline A$中仅包含在$x$处为零的函数，常数函数$1$不在$\overline A$中。

::: definition def:sw-separates-points (分离点)
定义在$K$上的函数集$A$**分离点**，是指：$K$中的任意两点$x \ne y$，都存在$f \in A$使$f(x) \ne f(y)$。集合$A$在$K$中处处不为零，是指：对每个$x \in K$，都存在$f \in A$使$f(x) \ne 0$。
:::

::: lean def:sw-separates-points
:::

所以，稠密子代数既分离点又不恒为零。@sec:sw-theorem的石魏尔斯特拉斯定理是其逆命题。包含常数项的代数不恒为零。包含一个单射函数的代数能分离点，例如多项式在$[a, b]$上对$x$具有这种性质。

代数是否分离点取决于$K$。@fig:sw-separation显示了偶次多项式。在$[-1, 1]$上，它们在$a$和$-a$处取相同的值。在$[0, 1]$上，偶次多项式$x^2$是单射的，因此在该处偶次多项式可以分离点。

::: figure fig:sw-separation {fig=n3-sw-separation width=0.85}
(a) 在$[-1, 1]$上，偶多项式$x^2$和$x^4 - x^2 + \frac12$在$-a$与$a$处取值相等，所有偶多项式都如此。它们不能分离这两个点。(b) 在$[0, 1]$上，偶多项式$x^2$递增，它在任意两点$x_1 < x_2$处取不同的值。
:::

## 两点处的两个值

::: lemma lem:sw-two-points (两点插值)
设$A$是$C(K)$的一个子代数，且分离点并处处不恒为零。设$x_1 \ne x_2$为$K$中的点，且设$c_1, c_2 \in \mathbb{R}$。则存在某个$f \in A$，使其满足$f(x_1) = c_1$和$f(x_2) = c_2$。
:::

::: proof
选择$g, h, k \in A$与$g(x_1) \ne g(x_2)$、$h(x_1) \ne 0$和$k(x_2) \ne 0$。放置
$$ u = g k - g(x_1) k , \qquad v = g h - g(x_2) h . $$
这些位于$A$中，因为$A$在乘积和线性组合下封闭。它们满足$u(x_1) = 0$、$u(x_2) = \big(g(x_2) - g(x_1)\big) k(x_2) \ne 0$、$v(x_2) = 0$和$v(x_1) = \big(g(x_1) - g(x_2)\big) h(x_1) \ne 0$。函数
$$ f = \frac{c_1}{v(x_1)} v + \frac{c_2}{u(x_2)} u $$
位于$A$，在$x_1$处取值为$c_1$，在$x_2$处取值为$c_2$。
:::

::: lean lem:sw-two-points
:::

证明在$A$中无需常数项。对于$[1, 2]$中没有常数项的多项式，结合$g = h = k = x$，可得$u = x^2 - x_1 x$和$v = x^2 - x_2 x$。

::: check chk:sw-algebras
1. $x^3$中的多项式是否分离了$[-1, 1]$中的点？这种不含常数的代数是否在任何点都不消失？
2. 函数$f \in C[0, 1]$与函数$f(0) = f(1)$构成一个代数吗？它们能分离点吗？
3. 使用@lem:sw-two-points的证明方法，找出一个没有常数项、以$f(1) = 0$和$f(2) = 1$为变量的多项式$f$。
:::
