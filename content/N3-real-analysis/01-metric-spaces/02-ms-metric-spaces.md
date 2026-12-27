---
title: 度量空间
---

定义只采用@sec:ms-distances中的三条规则，不附加其他条件。该集合可以是任意集合，其元素可以是数、球面上的点、序列、函数或单词。

::: definition def:ms-metric-space (度量空间)
设$X$为一个集合。$X$上的一个**度量**是函数$d \colon X \times X \to \mathbb{R}$，满足以下三个性质，对任意$x$、$y$和$z$∈$X$：

1. （非负性）$d(x, y) \ge 0$，且当且仅当$x = y$时为$d(x, y) = 0$；
2. （对称性）$d(x, y) = d(y, x)$；
3. （三角不等式）$d(x, z) \le d(x, y) + d(y, z)$

**度量空间**是一个对$(X, d)$，由一个集合$X$和$d$上的度量$X$组成。数$d(x, y)$是$x$与$y$之间的距离。
:::

::: lean def:ms-metric-space
:::

度量也称为**距离函数**。当度量在上下文中明确时，我们用$X$表示度量空间$(X, d)$。一个集合可以带有多种度量，因此我们必须命名该度量：具有$d_1$的平面和具有$d_2$的平面是同一集合上的两个不同的度量空间。

直线$\mathbb{R}$配备$d(x, y) = |x - y|$构成一个度量空间，当我们称$\mathbb{R}$为一个度量空间时，指的是这个度量。空间$\mathbb{R}^n$配备$d_1$，或配备$d_2$，或配备$d_\infty$，都是一个度量空间，依据@prop:ms-euclidean-triangle以及之前所述的论证。当我们提及$\mathbb{R}^n$作为没有指定度量的度量空间时，指的是$d_2$。

::: example ex:ms-metric-from-injection (一个来自单射函数的度量)
设$f \colon X \to \mathbb{R}$是定义在集合$X$（@def:injective）上的单射函数，并令$d_f(x, y) = |f(x) - f(y)|$。这是$X$上的一个度量。对称性与三角不等式来自直线性质。正定性需要单射性：$d_f(x, y) = 0$意味着$f(x) = f(y)$，这迫使$x = y$。

例如，$d(x, y) = |\arctan x - \arctan y|$是$\mathbb{R}$上的一个度量。在这个度量中，任意两个实数之间的距离都小于$\pi$，并且随着$n$增大，数$n$和$n + 1$会越来越接近。因此，同一个集合可以有两个度量，它们对“远”的理解不同。如果没有单射性，第一条规则就不成立：$|x^2 - y^2|$在$x = 1$和$y = -1$时为0。
:::

## 离散度量

每个集合上都有一个度量，它不考虑集合中的任何结构。

::: example ex:ms-discrete-metric (离散度量)
设$X$为任意集合，当$x = y$时令$d(x, y) = 0$，当$x \ne y$时令$d(x, y) = 1$。这就是$X$上的**离散度量**。正定性和对称性由定义直接成立。为验证三角不等式，设$x \ne z$，则左边$d(x, z)$等于1。此时$y$与$x$或$z$不同，所以右边至少有一项为1。
:::

离散度量是检验关于所有度量空间的命题的好例子。在离散度量中，任意两个不同的点之间的距离都是1，所以由不同点构成的序列不可能趋近于某一点。

## 子空间

::: definition def:ms-subspace-metric (子空间)
设$(X, d)$为度量空间，$Y \subseteq X$。把$d$限制到$Y \times Y$上，就得到$Y$上的一个度量，称为**子空间度量**。集合$Y$配备这个度量后，是$X$的一个**度量子空间**，或简称**子空间**。
:::

::: lean def:ms-subspace-metric
:::

三条规则对$Y$中的点成立，因为它们对$X$中的所有点都成立。因此，有理数集$\mathbb{Q}$、区间$[0, 1]$和整数集$\mathbb{Z}$都是$\mathbb{R}$的子空间。单位圆$\{x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1\}$是平面的一个子空间。它的子空间度量量的是圆上两点间的弦长，而不是弧长。弧长给出另一种度量，下一节的球面就是这样的例子。

## 大圆距离

单位球面$S^2$是$u = (u_1, u_2, u_3)$所满足的$\mathbb{R}^3$的点的集合；这些点还满足$u_1^2 + u_2^2 + u_3^2 = 1$。在地球表面，两地之间的最短路线沿着大圆走；大圆是用过球心的平面截球面所得的圆。

对$u$和$w$都在$S^2$中，令$u \cdot w = u_1 w_1 + u_2 w_2 + u_3 w_3$。由@lem:ms-cauchy-schwarz-sums，$|u \cdot w| \le 1$，因此可以定义
$$ d(u, w) = \arccos (u \cdot w) \in [0, \pi] . $$ {#eq:ms-great-circle}
这个数是连接$u$与$w$的两条半径之间的夹角。在单位球面上，大圆弧的圆心角为$\theta$时，弧长为$\theta$。所以$d(u, w)$是经过$u$和$w$（@fig:ms-great-circle）的大圆上较短弧的长度。

::: figure fig:ms-great-circle {fig=n3-ms-great-circle width=0.55}
单位球面上的两个点$u$和$w$，以及经过它们的大圆。粗弧的长度为$d(u, w)$，它是半径$Ou$与$Ow$之间的夹角。虚线弦的欧几里得长度为$\lVert u - w \rVert$，比粗弧短。
:::

::: proposition prop:ms-great-circle (大圆距离)
由@eq:ms-great-circle定义的函数$d$是$S^2$上的一个度量。
:::

::: proof
对称性成立，因为$u \cdot w = w \cdot u$。关于正定性，$d(u, w) \ge 0$，而$d(u, w) = 0$意味着$u \cdot w = 1$。这时$u - w$的坐标平方和等于$1 - 2\, u \cdot w + 1 = 0$，所以$u = w$。

为验证三角不等式，取$u$、$v$和$w$都在$S^2$中，并令$a = d(u, v)$和$b = d(v, w)$。我们要证明$d(u, w) \le a + b$。若$a + b \ge \pi$，由$d(u, w) \le \pi$可知它成立。若$a = 0$，则$u = v$，结论变为$d(v, w) \le b$。因此设$0 < a$和$a + b < \pi$；则$\sin a > 0$。令
$$ p = \frac{u - (\cos a)\, v}{\sin a} . $$
由于$u \cdot v = \cos a$和$u \cdot u = v \cdot v = 1$，我们得到$p \cdot v = 0$和$p \cdot p = (1 - 2\cos^2 a + \cos^2 a)/\sin^2 a = 1$。所以$u = (\cos a)\, v + (\sin a)\, p$，其中$p$是垂直于$v$的单位向量。同样，$w = (\cos b)\, v + (\sin b)\, q$，其中$q$是垂直于$v$的单位向量；当$b = 0$时，取$q = p$。展开乘积，
$$ u \cdot w = \cos a \cos b + \sin a \sin b \, (p \cdot q) \ge \cos a \cos b - \sin a \sin b = \cos(a + b) , $$
因为由@lem:ms-cauchy-schwarz-sums和$\sin a \sin b \ge 0$可知$p \cdot q \ge -1$。反余弦函数在$[-1, 1]$上递减，且$a + b$在$[0, \pi]$内。所以$d(u, w) = \arccos(u \cdot w) \le a + b$。
:::

证明还说明了等号何时成立：当$p \cdot q = -1$时，即当$v$位于从$u$到$w$的较短弧上时。这是球面上@fig:ms-triangle(b) 的对应结论。大圆距离与弦长很接近，如@exr:ms-chord-arc所示。

## 道路与网络

道路地图给出了另一种度量。取一个有限的城镇集合$X$，用长度为正的道路相连，使每个城镇都能到达其他每个城镇。设$d(x, y)$是从$x$到$y$的路线的最小总长度，且$d(x, x) = 0$。把一条路线倒过来走就是返回的路线，所以$d$是对称的；两个不同城镇之间的路线长度为正。先走从$x$到$y$的最短路线，再走从$y$到$z$的最短路线，就得到一条从$x$到$z$的路线，这给出三角不等式。当所有道路长度都是1时，这就是图中的距离，D1 将研究它。

度量空间中的三角不等式也给出了另一个方向的界限。

::: proposition prop:ms-reverse-triangle (反三角不等式)
在度量空间$(X, d)$中，对所有$x$、$y$和$z$，
$$ |d(x, z) - d(y, z)| \le d(x, y) . $$
:::

::: proof
三角不等式给出$d(x, z) \le d(x, y) + d(y, z)$，所以$d(x, z) - d(y, z) \le d(x, y)$。交换$x$和$y$并利用对称性，得到$d(y, z) - d(x, z) \le d(x, y)$。两个不等式合起来就是结论。
:::

::: lean prop:ms-reverse-triangle
:::

反三角不等式是函数$x \mapsto d(x, z)$连续的第一个迹象，而@sec:ms-balls证明了到一个集合的距离也具有连续性。

::: check chk:ms-metric-spaces
1. 判断$d(x, y) = (x - y)^2$是否为$\mathbb{R}$上的度量。用$x = 0$、$y = 1$和$z = 2$检验三角不等式。
2. 计算北极$(0, 0, 1)$与赤道上的点$(1, 0, 0)$之间的大圆距离，以及它们之间的弦长。
3. 设$d$是集合$X$上的离散度量，且设$Y \subseteq X$。描述$Y$上的子空间度量。
:::
