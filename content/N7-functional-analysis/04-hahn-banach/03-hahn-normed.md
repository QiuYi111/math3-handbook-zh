---
title: 赋范空间中的结果
---

在赋范空间中，我们对@thm:hahn-dominated取范数的倍数作为次线性泛函。由此得到范数相同的延拓，以及在某给定向量上达到其范数的泛函。

## 相同范数的扩张

::: theorem thm:hahn-norming (延拓与范数化泛函)
设$X$为赋范空间。

1. 设$M$是$X$的子空间，且设$f \in M^*$。则存在一个$F \in X^*$，在$M$上满足$F = f$且满足$\lVert F \rVert = \lVert f \rVert$。
2. 设 $x_0 \in X$ 与 $x_0 \ne 0$。则存在一个 $f \in X^*$，满足 $\lVert f \rVert = 1$ 和 $f(x_0) = \lVert x_0 \rVert$。
:::

::: proof
1. 设$p(x) = \lVert f \rVert \lVert x \rVert$。则$p$是次线性的，且对$m \in M$，$f(m) \le |f(m)| \le p(m)$。由@thm:hahn-dominated，存在$X$上的线性$F$，使得在$M$上$F = f$，且$F \le p$。则$-p(-x) \le F(x) \le p(x)$，所以$|F(x)| \le \lVert f \rVert \lVert x \rVert$。因此$F$有界，且$\lVert F \rVert \le \lVert f \rVert$。又有$\lVert F \rVert \ge \lVert f \rVert$，因为$F$延拓了$f$。
2. 设$M = \mathbb{R} x_0$和$g(t x_0) = t \lVert x_0 \rVert$。则$|g(t x_0)| = \lVert t x_0 \rVert$，所以$\lVert g \rVert = 1$。第 1 部分把$g$延拓为$f \in X^*$，满足$\lVert f \rVert = 1$，且$f(x_0) = g(x_0) = \lVert x_0 \rVert$。
:::

::: lean thm:hahn-norming
:::

如同第2部分所述，函数$f$是$x_0$的范数化泛函。几何上，超平面$f = \lVert x_0 \rVert$在$x_0$处与以$0$为球心、半径为$\lVert x_0 \rVert$的闭球相切，且该球位于半空间$f \le \lVert x_0 \rVert$内。图@fig:hahn-supporting展示了$\mathbb{R}^2$中的一个例子。

::: figure fig:hahn-supporting {fig=n7-hahn-supporting width=0.55}
$\mathbb{R}^2$中半径为$\lVert x \rVert_3$的$\lVert \cdot \rVert_3$球，取$x = (1, 0.8)$，以及对应于范数化泛函$f(y) = (x_1^2 y_1 + x_2^2 y_2)/\lVert x \rVert_3^2$的直线$f = \lVert x \rVert_3$。该直线在$x$处与球相切，球整体位于直线的一侧。
:::

图@fig:hahn-supporting中的泛函来自@thm:bop-dual-ellp证明中的测试向量。在$\ell^p$中，当$1 < p < \infty$时，向量$x \ne 0$的范数化泛函为
$$ f(y) = \frac{1}{\lVert x \rVert_p^{p-1}} \sum_k \operatorname{sgn}(x_k) |x_k|^{p-1} y_k . $$
事实上$f(x) = \lVert x \rVert_p^p / \lVert x \rVert_p^{p-1} = \lVert x \rVert_p$，且系数序列在$\ell^q$中的范数为$1$，因为$(p - 1) q = p$。在一般空间中，尚不知道有这样的公式，而@thm:hahn-norming给出了范数化泛函。

## 足够多的泛函

::: corollary cor:hahn-separates-points (对偶能区分点)
设$X \ne \{0\}$为赋范空间。

1. 对偶$X^*$不是$\{0\}$。
2. 若$x, y \in X$且$x \ne y$，则存在某个$f \in X^*$，使$f(x) \ne f(y)$。
3. 对于每一个$x \in X$，
$$ \lVert x \rVert = \max \{ |f(x)| : f \in X^*, \ \lVert f \rVert \le 1 \} , $$
并且最大值可以达到。
:::

::: proof
对于第2部分，将@thm:hahn-norming应用于$x_0 = x - y \ne 0$。泛函$f$满足$f(x) - f(y) = \lVert x - y \rVert \ne 0$。第1部分由第2部分推出，因为$X$有两个不同的点。对于第3部分，每个满足$\lVert f \rVert \le 1$的$f$都有$|f(x)| \le \lVert x \rVert$。当$x \ne 0$时，@thm:hahn-norming的范数化泛函达到这个上界；当$x = 0$时，泛函$0$达到该上界。
:::

::: lean cor:hahn-separates-points
:::

第一部分完成了第三章的论证。在第三章中，我们需要一个定义在$X$上的函数$\varphi \ne 0$，以证明$B(X, Y)$完备当且仅当$Y$完备。第一部分为每个赋范空间$X \ne \{0\}$给出了这样的函数。因此，对于$X \ne \{0\}$，$B(X, Y)$是巴拿赫空间当且仅当$Y$是巴拿赫空间。

## 到子空间的距离

赋范空间$X$的子空间$M$的零化子是$M^0 = \{ f \in X^* : f = 0 \text{ on } M \}$。它就是A2中的零化子（@def:dual-annihilator），只是用对偶空间$X^*$代替了所有线性泛函组成的对偶空间。

::: proposition prop:hahn-distance (到子空间的距离)
设$M$是赋范空间$X$的一个子空间，且$x_0 \in X$。则
$$ \operatorname{dist}(x_0, M) = \max \{ f(x_0) : f \in M^0, \ \lVert f \rVert \le 1 \} , $$
并且最大值可以达到。
:::

::: proof
设$d = \operatorname{dist}(x_0, M)$。对满足$\lVert f \rVert \le 1$的$f \in M^0$以及每个$m \in M$，有$f(x_0) = f(x_0 - m) \le \lVert x_0 - m \rVert$。对$m$取下确界，得$f(x_0) \le d$。

若$d = 0$，则$f = 0$取值$d$。设$d > 0$。则$x_0 \notin M$，所以$N = M + \mathbb{R} x_0$中的每个向量都有唯一的形式$m + t x_0$。在$N$上定义$g(m + t x_0) = t d$。当$t \ne 0$时，有$-m/t \in M$，所以
$$ |g(m + t x_0)| = |t| \, d \le |t| \, \lVert x_0 + m/t \rVert = \lVert m + t x_0 \rVert . $$
当$t = 0$时，不等式$|g(m)| \le \lVert m \rVert$也成立。所以$\lVert g \rVert \le 1$。由@thm:hahn-norming，$g$有延拓$f \in X^*$，满足$\lVert f \rVert \le 1$。于是$f = 0$在$M$上成立，并且$f(x_0) = d$。
:::

::: lean prop:hahn-distance
:::

有两个结论经常用到。向量$x_0$属于闭包$\overline{M}$，当且仅当每个$f \in M^0$都满足$f(x_0) = 0$，因为两者都表示$\operatorname{dist}(x_0, M) = 0$。特别地，$M$在$X$中稠密，当且仅当$M^0 = \{0\}$。

::: example ex:hahn-dist-c0 (到$c_0$的距离)
设$X = \ell^\infty$，$M = c_0$，$x \in c$，极限为$L$。序列$x - L \mathbf{1}$属于$c_0$，所以$\operatorname{dist}(x, c_0) \le \lVert L \mathbf{1} \rVert_\infty = |L|$。对于另一个上界，该极限是$c$上的泛函，范数为$1$，并且在$c_0$上等于$0$。由@thm:hahn-norming，它有延拓$f \in (\ell^\infty)^*$，满足$\lVert f \rVert = 1$。于是$\pm f \in M^0$，且$\pm f(x) = \pm L$。所以由@prop:hahn-distance得$\operatorname{dist}(x, c_0) = |L|$。
:::

## 有限维子空间是可补的

第一章定义了巴拿赫空间的可补子空间（@def:bsp-complemented），并证明了有限余维的闭子空间是可补的。它预告了有限维子空间也有同样的结论。

::: proposition prop:hahn-finite-complemented (有限维子空间)
设$X$为赋范空间，$M$是$n$维子空间，基为$e_1, \dots, e_n$。存在$f_1, \dots, f_n \in X^*$，使得当$i = j$时$f_i(e_j) = 1$，否则$0$。映射$P x = \sum_i f_i(x) e_i$是$X$到$M$的有界投影。若$X$是巴拿赫空间，则$M$是可补的。
:::

::: proof
每个$m \in M$都有唯一的形式$m = \sum_j t_j e_j$。坐标泛函$g_i(m) = t_i$在$M$上是线性的。它们是有界的，因为有限维赋范空间上的每个线性映射都是有界的（@cor:nsp-finite-dim）。由@thm:hahn-norming，每个$g_i$都有延拓$f_i \in X^*$，且当$i = j$时$f_i(e_j) = g_i(e_j)$等于$1$，否则等于$0$。

映射$P$是线性的，且$\lVert P x \rVert \le \big( \sum_i \lVert f_i \rVert \lVert e_i \rVert \big) \lVert x \rVert$。它的值域包含于$M$，并且对每个$j$都有$P e_j = e_j$，所以对$m \in M$有$P m = m$。因此$P^2 = P$，且值域为$M$。核$N = \{ x : P x = 0 \}$是闭的；由@cor:nsp-finite-dim，$M$是闭的；并且$x = P x + (x - P x)$，满足$P x \in M$和$x - P x \in N$。若$x \in M \cap N$，则$x = P x = 0$。所以当$X$是巴拿赫空间时，$M$是可补的。
:::

::: lean prop:hahn-finite-complemented
:::

例如，设$M$为$C[0, 1]$中常数函数构成的直线，基为$e_1 = \mathbf{1}$。泛函$f_1(u) = u(0)$满足$f_1(\mathbf{1}) = 1$，且$P u = u(0) \mathbf{1}$是范数为$1$的投影。它的核是$u$中满足$u(0) = 0$的闭子空间。

## 可分对偶

::: proposition prop:hahn-dual-separable (可分对偶)
设$X$为赋范空间。若$X^*$可分，则$X$可分。
:::

::: proof
不妨设$X \ne \{0\}$。$X^*$的单位球面$S$是可分度量空间的子集，所以它有稠密序列$(f_n)$。对每个$n$，选取$x_n \in X$，使得$\lVert x_n \rVert \le 1$且$f_n(x_n) \ge \frac12$。这是可行的，因为$\lVert f_n \rVert = 1$。设$M$为$x_n$张成空间的闭包。$x_n$的有理系数有限线性组合在$M$中稠密，所以$M$可分。

假设$M \ne X$，并设$x_0 \in X$满足$x_0 \notin M$。则$\operatorname{dist}(x_0, M) > 0$，因为$M$是闭的。由@prop:hahn-distance，存在$f \in M^0$满足$f(x_0) > 0$，所以$f \ne 0$，且$f/\lVert f \rVert$属于$S \cap M^0$。因此不妨设$f \in S$。选取$n$满足$\lVert f - f_n \rVert < \frac12$。则$f(x_n) = 0$，且
$$ \tfrac12 \le f_n(x_n) = (f_n - f)(x_n) \le \lVert f_n - f \rVert \lVert x_n \rVert < \tfrac12 . $$
这是错误的，所以$M = X$，从而$X$可分。
:::

::: lean prop:hahn-dual-separable
:::

逆命题不成立。空间$\ell^1$是可分的，但其对偶空间$\ell^\infty$（@thm:bop-dual-ell1）不可分（@prop:bsp-ellinfty-nonseparable）。

::: check chk:hahn-normed
1. 在$\mathbb{R}^2$中赋以范数$\lVert \cdot \rVert_\infty$，求$x_0 = (1, 1)$和$x_0 = (1, 0)$的所有范数化泛函。
2. 对于哪些$a \in \ell^1$，$c_0$上的泛函$\varphi_a(x) = \sum_k a_k x_k$会在某个满足$\lVert x \rVert_\infty \le 1$的$x$处达到其范数？
3. 设$M$是赋范空间$X$的一个子空间。证明$M^0 = (\overline{M})^0$。
:::
