---
title: 球、有界集合与直径
---

在N1中，极限是用区间定义的：$a_n \to L$是指对每个区间$(L - \varepsilon, L + \varepsilon)$，当$n$足够大时，$a_n$都落在其中。区间是到$L$的距离小于$\varepsilon$的数的集合。在度量空间中，同一个集合就是一个球。

::: definition def:ms-ball (开球与闭球)
设$(X, d)$是度量空间，$x \in X$，$r > 0$。以$x$为中心、半径为$r$的**开球**是
$$ B(x, r) = \{ y \in X : d(x, y) < r \} , $$
以及以$x$为中心、半径为$r$的**闭球**是
$$ \overline{B}(x, r) = \{ y \in X : d(x, y) \le r \} . $$
:::

::: lean def:ms-ball
:::

每个球都包含它的中心$x$，因为$d(x, x) = 0 < r$。在$\mathbb{R}$中，开球$B(x, r)$是区间$(x - r, x + r)$，闭球是$[x - r, x + r]$。在平面中，以原点为中心、半径为1的球有三个集合，分别如@fig:ms-opening所示，每个对应度量$d_1$、$d_2$和$d_\infty$之一。若$Y$是$X$的子空间，则$y$在$Y$中的球，就是$X$中的球截到$Y$上，即$B(y, r) \cap Y$。例如，把$[0, 1]$看作$\mathbb{R}$的子空间，以$0$为中心、半径为$\tfrac12$的开球是$[0, \tfrac12)$。

## 球的图集

::: example ex:ms-ball-gallery (几种度量下的球)
1. 在离散度量中，当$r \le 1$时$B(x, r) = \{x\}$，当$r > 1$时$B(x, r) = X$。闭球$\overline{B}(x, 1)$是整个$X$，而同样半径的开球是$\{x\}$。
2. 在$\mathbb{Z}$的3进距离中，开球$B(0, 1)$是所有满足$|n|_3 < 1$的整数$n$，即3的倍数。它包含$-6$、$-3$、0、3和6，但不包含这些整数之间的整数。
:::

再举一个例子，想象一个国家，每条铁路线都经过首都，正如人们曾说法国的铁路线都穿过巴黎一样。将首都放在平面的原点$P$，并记点$x$的欧几里得长度为$\lVert x \rVert$。若两点$x$和$y$位于同一条经过$P$的直线上，则火车可直接从一个点驶向另一个点，距离为$\lVert x - y \rVert$；否则，行程需经由首都，距离为$\lVert x \rVert + \lVert y \rVert$。这称为[法国铁路度量]{.idx}，而@exr:ms-railway证明了它是一个度量。

设点$x$满足$\lVert x \rVert = 1$，取半径$r = 2$。不在过$P$和$x$的直线上的点$y$，当$1 + \lVert y \rVert < 2$时属于$B(x, 2)$，也就是当$\lVert y \rVert < 1$时。该直线上的点属于球，当$\lVert y - x \rVert < 2$时。所以，这个球是以$P$为中心、半径为1的开圆盘，再加上一条线段；线段从$P$后方距离1处延伸到其前方距离3处，如图@fig:ms-balls-gallery(b)所示。

::: figure fig:ms-balls-gallery {fig=n3-ms-balls-gallery width=0.95}
三种度量下的开球。(a) 在平面上的离散度量中，$B(x, 1)$是点$x$，$B(x, 2)$是整个平面$X$。(b) 在以$P$为枢纽的法国铁路度量中，以$x$为中心、半径为$\lVert x \rVert = 1$的球$B(x, 2)$是以$P$为中心的开圆盘，再加上过$P$和$x$的直线段。两端的空心点不在球内。(c) 在$\mathbb{Z}$的3进距离中，球$B(0, 1)$是集合$3\mathbb{Z}$，即3的倍数。
:::

## 有界集合与直径

::: definition def:ms-bounded (有界集合)
一个集合$A$在度量空间$X$中被称为**有界集合**，当它位于某个球内：存在一点$x \in X$和一个半径$r > 0$，使得$A \subseteq B(x, r)$成立。空集是有界的。
:::

::: lean def:ms-bounded
:::

因此，若存在一点，它到集合$A$中各点的距离都有一个上界，就称集合$A$是**有界的**。选哪个点都没有关系。如果$A \subseteq B(x, r)$，$z$是任意另一点，那么对每个$a \in A$都有$d(z, a) \le d(z, x) + d(x, a) < d(z, x) + r$，所以$A \subseteq B(z, r + d(z, x))$。在$\mathbb{R}$中，有界集就是 N1 中既有下界又有上界的集合（@def:reals-bounded）。

一个有界集合是否有界，取决于所用的度量。直线$\mathbb{R}$在通常度量下无界。在度量$|\arctan x - \arctan y|$下，根据@ex:ms-metric-from-injection，它位于以0为中心、半径为4的球内，所以有界。在离散度量下，每个集合都有界。一个集合与中心无关的大小，就是它的直径。

::: definition def:ms-diameter (直径)
度量空间的一个非空集合$A$的**直径**是
$$ \operatorname{diam} A = \sup \{ d(x, y) : x, y \in A \} , $$
一个非负数或$\infty$。空集的直径是0。
:::

::: lean def:ms-diameter
:::

一个非空集合有界当且仅当它的直径是有限的。如果$A \subseteq B(x, r)$，那么对$a$和$b$在$A$中，都有$d(a, b) \le d(a, x) + d(x, b) < 2r$，所以$\operatorname{diam} A \le 2r$。反之，如果$\operatorname{diam} A = D$是有限的且$a \in A$，那么$A$中的每个点到$a$的距离至多为$D$，所以$A \subseteq B(a, D + 1)$。

::: example ex:ms-diameters (直径)
1. 在$\mathbb{R}^n$中取度量$d_2$时，球$B(x, r)$的直径为$2r$：取单位向量$e$，令$x \pm t\,e$，其中$t < r$，则这些点之间的距离为$2t$，它可以任意接近$2r$。开区间$(a, b)$的直径是$b - a$，尽管它的任意两点都不达到这个距离。
2. 在度量$d_2$下，正方形$[0, 1]^2$的直径是$\sqrt{2}$；在度量$d_1$下是$2$；在度量$d_\infty$下是$1$。每个直径都由两个相对的顶点达到。
3. 在离散度量中，至少有两个点的集合直径为1。特别地，$B(x, 2) = X$的直径为1，远小于它的半径的两倍。
4. 在超度量空间中，$\operatorname{diam} \overline{B}(x, r) \le r$，因为球内的两点$y$和$z$具有$d(y, z) \le \max(d(y, x), d(x, z)) \le r$。
:::

## 一点到一个集合的距离

一点到一个集合的距离是该点到集合中某点的最小距离，若这样的最小距离存在的话。

::: definition def:ms-distance-to-set (点到集合的距离)
设 $A$ 是度量空间 $X$ 中的一个非空集合，$x \in X$。点 $x$ 到集合 $A$ 的**距离**是
$$ d(x, A) = \inf \{ d(x, a) : a \in A \} . $$
:::

::: lean def:ms-distance-to-set
:::

下确界存在，因为距离至少为 0（@def:reals-infimum）。数 $d(x, A)$ 是以 $x$ 为中心、不包含 $A$ 的最大开球的半径。球 $B(x, d(x, A))$ 不包含 $A$ 中的任何点，因为每个 $a \in A$ 都有 $d(x, a) \ge d(x, A)$。每个更大的球 $B(x, r)$，其半径为 $r > d(x, A)$，都包含 $A$ 中的一个点，因为 $r$ 不是距离的下界（@fig:ms-distance-to-set）。

::: figure fig:ms-distance-to-set {fig=n3-ms-distance-to-set width=0.65}
点$x$到平面上的集合$A$的距离$d(x, A)$。虚线圆是以$x$为圆心、不与$A$相交的虚球中最大的那个球的边界，它在最近的点$a$处与$A$相接。第二个点$y$满足$d(y, A) \le d(y, x) + d(x, A)$：从$y$经$x$到$A$的任何路线都不比最短路线短。
:::

::: example ex:ms-distance-to-set (到集合的距离)
1. 在$\mathbb{R}$中，$d(x, \mathbb{Z})$是从$x$到最近整数的距离。因此，$d(2.3, \mathbb{Z}) = 0.3$和$d(2.5, \mathbb{Z}) = 0.5$。
2. 在$\mathbb{R}$中，$d(\sqrt{2}, \mathbb{Q}) = 0$，因为以$\sqrt 2$为中心的每个区间都含有有理数，尽管$\sqrt{2}$不在$\mathbb{Q}$中。同样地，$d(0, (0, 1]) = 0$。所以$d(x, A) = 0$不能推出$x \in A$，下确界未必是最小值。第二章把满足$d(x, A) = 0$的点称为$A$的闭包。
:::

点移动时，到一个集合的距离变化缓慢。

::: proposition prop:ms-distance-to-set-lipschitz (点到集合的距离是利普希茨函数)
设$A$是度量空间$X$的非空子集。对$X$中任意$x$和$y$，
$$ |d(x, A) - d(y, A)| \le d(x, y) . $$
:::

::: proof
对于每一个$a \in A$，三角不等式给出$d(x, A) \le d(x, a) \le d(x, y) + d(y, a)$。所以$d(x, A) - d(x, y)$是数$d(y, a)$的下界，且满足$a \in A$。下确界是最大的下界，因此$d(x, A) - d(x, y) \le d(y, A)$，即$d(x, A) - d(y, A) \le d(x, y)$。交换$x$与$y$可得$d(y, A) - d(x, A)$的界。
:::

::: lean prop:ms-distance-to-set-lipschitz
:::

对于$A = \{z\}$而言，这是@prop:ms-reverse-triangle。在N1语言中，函数$x \mapsto d(x, A)$满足 Lipschitz 条件，常数为1。

::: check chk:ms-balls
1. 描述度量空间$\mathbb{R}$（度量为$|\arctan x - \arctan y|$）中的开球$B(0, 1)$。
2. 计算集合$\{(0, 0), (3, 0), (0, 4)\}$分别在$d_1$、$d_2$和$d_\infty$下的直径。
3. 在度量$d_2$下的平面中，计算点$(3, 4)$到闭圆盘$\overline{B}(0, 1)$的距离，以及到以原点为圆心、半径为 1 的圆的距离。
:::
