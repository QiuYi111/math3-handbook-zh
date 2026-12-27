---
title: 瑞斯-弗雷歇定理
---

从平面开始。线性函数$f(x) = 3 x_1 + 4 x_2$是与$y = (3, 4)$的内积$\langle y, x \rangle$。由柯西-施瓦茨不等式，$|f(x)| \le 5 \lVert x \rVert$，而$x = y / 5$得出$f(x) = 5$。因此，$f$作为有界线性映射（@sec:nsp-operators）的范数是$\lVert y \rVert = 5$。图@fig:hilb-riesz-vector的左图显示了$f$的核，是一条垂直于$y$的直线，以及水平线$f = 5$和$f = 10$。$\mathbb{K}^n$上的每一个线性泛函都有这样的向量$y$。本节说明，希尔伯特空间上的每一个有界线性泛函也都有这样的向量。

::: figure fig:hilb-riesz-vector {fig=n7-hilb-riesz-vector width=0.95}
左图：函数$f(x) = 3 x_1 + 4 x_2$在$\mathbb{R}^2$上的表现，其向量$y = (3, 4)$、核以及等值线$f = 5$和$f = 10$，均与$y$正交。右图：点评估$f \mapsto f(a)$在$H_0^1$上的向量$G_a$对于$a = \frac14, \frac12, \frac34$而言。每个$G_a$都像一个帐篷，其顶点$a (1 - a)$位于$x = a$。
:::

## 定理

一个赋范空间上的线性泛函$X$在$\mathbb{K}$上是线性映射$f : X \to \mathbb{K}$（@def:dual-functional）。若存在$|f(x)| \le A \lVert x \rVert$使得对所有$x$有$A$，则称该泛函有界。满足此条件的最小$A$称为其范数$\lVert f \rVert$。对于每个$y \in H$，泛函$x \mapsto \langle y, x \rangle$是线性的，因为内积在第二个变量上是线性的。由柯西-施瓦茨不等式可知，它是有界的，其范数至多为$\lVert y \rVert$。

::: theorem thm:hilb-riesz-frechet (Riesz-Fréchet 定理)
设$H$为定义在$\mathbb{K}$上的希尔伯特空间，设$f : H \to \mathbb{K}$为有界线性泛函。则存在唯一的$y \in H$使得
$$ f(x) = \langle y, x \rangle \qquad \text{for all } x \in H , $$
和 $\lVert f \rVert = \lVert y \rVert$。
:::

::: proof
对于$\mathbb{K} = \mathbb{R}$的存在性与唯一性是@prop:lsp-l2-functional。其证明需对$\mathbb{K} = \mathbb{C}$作一处修改。若$f = 0$，取$y = 0$。否则，$f$的核$M$是闭子空间，因为$f$连续，且$M \ne H$。由@thm:hilb-decomposition可知，存在向量$z \ne 0$属于$M^\perp$。对每一个$x$，向量$f(x) z - f(z) x$属于$M$，因为$f$将其映射到$0$。因此它与$z$正交：
$$ 0 = \langle z, f(x) z - f(z) x \rangle = f(x) \lVert z \rVert^2 - f(z) \langle z, x \rangle . $$
填入$y = \overline{f(z)} \, z / \lVert z \rVert^2$。内积在第一个位置是共轭线性的，因此$\langle y, x \rangle = f(z) \langle z, x \rangle / \lVert z \rVert^2 = f(x)$。如果$y$和$y'$都表示$f$，那么对所有$x$有$\langle y - y', x \rangle = 0$，而$x = y - y'$得出$y = y'$。

对于范数，柯西-施瓦茨不等式给出$|f(x)| \le \lVert y \rVert \lVert x \rVert$，所以$\lVert f \rVert \le \lVert y \rVert$。又有$f(y) = \langle y, y \rangle = \lVert y \rVert^2$，因此当$y \ne 0$时，$\lVert f \rVert \ge \lVert y \rVert$。
:::

::: lean thm:hilb-riesz-frechet
:::

这是**Riesz-Fréchet定理**。我们称$y$为$f$的向量。在平面中，$3 x_1 + 4 x_2$的核是由$(4, -3)$张成的直线，向量$z = (3, 4)$与之正交，且$f(z) = 25 = \lVert z \rVert^2$，因此$y = z$。

定理中的向量$y$位于第一个位置，内积在这一位置是共轭线性的。在$\mathbb{C}^2$中，泛函$f(z) = i z_1 + z_2$的向量是$y = (-i, 1)$，因为$\langle y, z \rangle = \overline{-i} \, z_1 + z_2 = i z_1 + z_2$。

::: corollary cor:hilb-dual (希尔伯特空间的泛函)
设$H$为希尔伯特空间，令$J$将$y \in H$映射为泛函$J y = \langle y, \cdot \rangle$。则$J$是从$H$到$H$上有界线性泛函的双射。它是共轭线性的，$J(a y + b y') = \overline a \, J y + \overline b \, J y'$，且对所有$y$有$\lVert J y \rVert = \lVert y \rVert$。
:::

::: proof
由定理可知，$J$是满射且单射，并且保持范数。共轭线性来自内积在第一个位置上的共轭线性。
:::

::: lean cor:hilb-dual
:::

第三章把这样由泛函组成的空间称为$H$的对偶。所以希尔伯特空间的对偶是该空间的一个副本；当$\mathbb{K} = \mathbb{C}$时，标量取共轭。

## 泛函的延拓

闭子空间上的一个泛函可以延拓到整个空间，且范数不变；这样的延拓只有一个。

::: proposition prop:hilb-extension (保范延拓)
设$M$为希尔伯特空间$H$的闭子空间，$g$为$M$上的有界线性泛函。则$H$上恰有一个有界线性泛函$F$，在$M$上满足$F = g$，且$\lVert F \rVert = \lVert g \rVert$。它就是$F = g \circ P_M$。
:::

::: proof
$M$在完备空间中是闭的，因此是希尔伯特空间。设$y \in M$为$g$在$M$中的向量。则$F(x) = \langle y, x \rangle$在$M$上与$g$一致，且$\lVert F \rVert = \lVert y \rVert = \lVert g \rVert$。由于$y \in M$，有$\langle y, x \rangle = \langle y, P_M x \rangle$，所以$F = g \circ P_M$。设$F'$是另一个保范延拓，$w$为它在$H$中的向量。则对所有$m \in M$有$\langle w - y, m \rangle = 0$，所以$w - y \in M^\perp$。由@thm:hilb-decomposition得$\lVert w \rVert^2 = \lVert y \rVert^2 + \lVert w - y \rVert^2$。由于$\lVert w \rVert = \lVert y \rVert$，得到$w = y$。
:::

::: lean prop:hilb-extension
:::

例如，设$M$为$\mathbb{R}^2$中由$(1, 1)$张成的直线，并设$g(t, t) = t$。由于$\langle y, (t, t) \rangle = t$，$g$在$M$中的向量是$y = (\frac12, \frac12)$。所以$\lVert g \rVert = \frac{1}{\sqrt 2}$，延拓为$F(x) = \frac12 (x_1 + x_2)$。延拓$x \mapsto x_1$在$M$上也与$g$一致，但其范数为$1$。

## $H_0^1$中的点值

由@prop:hilb-h01可知，泛函$\delta_a(f) = f(a)$在$H_0^1$上有界，且$\lVert \delta_a \rVert \le \sqrt{a (1 - a)}$。所以它有向量$G_a \in H_0^1$。我们求出这个向量，并由此得到$\delta_a$的范数。

::: example ex:hilb-green (点值的向量)
固定$a \in (0, 1)$，令$G_a(x) = \min(x, a) - a x$。这个帐篷函数在$[0, a]$上等于$(1 - a) x$，在$[a, 1]$上等于$a (1 - x)$，所以$G_a \in H_0^1$，且在$(0, a)$上$G_a' = 1 - a$，在$(a, 1)$上$G_a' = -a$。对$f \in H_0^1$，
$$ \langle G_a, f \rangle = (1 - a) \int_0^a f' - a \int_a^1 f' = (1 - a) f(a) + a f(a) = f(a) . $$
所以$G_a$是$\delta_a$的向量，且$\lVert \delta_a \rVert = \lVert G_a \rVert$。由于$\lVert G_a \rVert^2 = \langle G_a, G_a \rangle = G_a(a) = a (1 - a)$，@prop:hilb-h01的界在$f = G_a$时取等号。当$a = \frac12$时，$\lVert \delta_{1/2} \rVert = \frac12$。
:::

同样的想法可以把积分表示成向量。设$\ell(v) = \int_0^1 v$定义在$H_0^1$上。由@prop:hilb-h01和$L^2$中的柯西-施瓦茨不等式，$|\ell(v)| \le \lVert v \rVert_{L^2} \le \frac{1}{\sqrt 6} \lVert v \rVert$，所以$\ell$有界。令$u(x) = \frac12 x (1 - x)$。则$u' = \frac12 - x$，而分部积分给出
$$ \langle u, v \rangle = \int_0^1 \Big( \frac12 - x \Big) v'(x) \, dx = \Big[ \Big( \frac12 - x \Big) v(x) \Big]_0^1 + \int_0^1 v = \ell(v) . $$
所以$u$是$\ell$的向量，且$\lVert \ell \rVert = \lVert u \rVert = \big( \int_0^1 (\frac12 - x)^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{12}} \approx 0.289$。函数$u$在$u(0) = u(1) = 0$下满足$-u'' = 1$。

这并非偶然。设$f$是定义在$L^2[0, 1]$上的实值函数，设$\ell_f(v) = \int_0^1 f v$，并设$u$为$\ell_f$的向量。由于$H_0^1$是实希尔伯特空间，其内积具有对称性，且@ex:hilb-green给出
$$ u(x) = \langle G_x, u \rangle = \langle u, G_x \rangle = \ell_f(G_x) = \int_0^1 \big( \min(x, t) - x t \big) f(t) \, dt . $$
右边是$K f$，其中$K$是@sec:bsp-examples中琴弦的算子，核为$\min(x, t) - x t$。当$f = 1$时，它再次给出$u = \frac12 x (1 - x)$。@sec:hilb-lax-milgram把这一想法用于方程$-u'' + u = f$。

## 完备性不可缺少

在$c_{00}$中取$\ell^2$的内积时，由柯西-施瓦茨不等式，$|f(x)| \le \frac{1}{\sqrt 3} \lVert x \rVert$，故泛函$f(x) = \sum_k 2^{-k} x_k$有界。要成为$f$的向量，$y$需要对所有$k$满足$y_k = \overline{f(e_k)} = 2^{-k}$，但这样的$y$不在$c_{00}$中。

::: check chk:hilb-riesz
1. 求向量$y$及$f(x) = 2 x_1 - x_2 + 2 x_3$在$\mathbb{R}^3$上的范数。
2. 求$f(z) = z_1 + (1 + i) z_2$在$\mathbb{C}^2$上的向量，并求$\lVert f \rVert$。
3. 在$H_0^1$中求$\lVert \delta_{1/3} \rVert$，并求满足$\lVert f \rVert = 1$、且$f(\frac13)$最大的函数$f \in H_0^1$。
:::
