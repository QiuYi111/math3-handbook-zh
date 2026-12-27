---
title: 类能切出的集合
---

对于一个集合类$\mathcal{A}$，@thm:vcu-symmetrization的带符号和只取决于集合$A \cap \{X_1, \ldots, X_N\}$。即使$\mathcal{A}$是不可数的，这样的集合也至多有$2^N$个。对于半直线和$N$个不同的点，这样的集合只有$N + 1$个。这个数决定了最大误差的大小。

::: definition def:vcu-dimension (破碎、增长函数、VC维数) {lean="none: Mathlib has Finset.Shatters and Finset.vcDim for finite families only; the tie is planned"}
设$\mathcal{A}$是非空集合$S$的非空子集类。

1. $\mathcal{A}$从有限集合$F \subset S$中剪出子集$B$，当且仅当$B = A \cap F$对某个$A \in \mathcal{A}$成立。集合$F$是**破碎集合**，如果$\mathcal{A}$能剪出其所有的$2^{\lvert F \rvert}$子集。
2. **一个类的生长函数**是$\Pi(N)$，即当$x_1, \ldots, x_N \in S$取遍所有选择时，满足$A \in \mathcal{A}$的不同向量$(\mathbf{1}_A(x_1), \ldots, \mathbf{1}_A(x_N))$的最大个数。
3. $\mathcal{A}$的**VC 维**是能被其打散的最大集合的大小；若存在任意大小的可打散集合，则为$\infty$。
:::

名称源自 Vladimir Vapnik 和 Alexey Chervonenkis。空集总是被打碎的，所以维数至少为$0$。只有成员数为 1 的类，其维数才为$0$，因为两个不同的集合$A$和$A'$能打碎$A \mathbin{\triangle} A'$中的每个点。被打碎的集合的任意子集也被打碎。因此，对于不超过维数的$N$，$\Pi(N) = 2^N$成立；超过维数时，$\Pi(N) < 2^N$成立。

::: example ex:vcu-classes (四个类)
*半直线* $(-\infty, t]$的维数是$1$。当$x < y$时，没有半直线能截出$\{y\}$。

*有界区间*的维数是$2$。它们能打碎两个点。当$x < y < z$时，没有区间能截出$\{x, z\}$。

平面中的*矩形*$[a, b] \times [c, d]$的维数是$4$。@fig:vcu-rectangles展示了四个被打碎的点。如果有五个点，就取其中最靠左、最靠右、最高和最低的各一个点。包含这四个点（至多四个）的矩形，也包含全部五个点。

平面中的*紧凸集*的维数是$\infty$。在圆上取$N$个点，并取其中任意一个子集$B$。集合$B$的凸包与圆只在$B$处相交（@fig:vcu-convex）。
:::

::: figure fig:vcu-rectangles {fig=p8-vcu-rectangles width=0.85 panels=2}
(a) 矩形能打碎的四个点。图中画出的矩形分别截出一个单点、两个点对和三个点。(b) 包围外面四个点的最小矩形包含第五个点（空心点），所以没有矩形能截出外面的四个点。
:::

::: figure fig:vcu-convex {fig=p8-vcu-convex width=0.4}
圆上有十二个点，其中五个点（实心点）围成一个多边形。其余七个点（空心点）都不在这个多边形内。
:::

半空间是线性决策规则所依据的类。@fig:vcu-half-planes表明半平面可以打碎三个点。

::: proposition prop:vcu-half-spaces (半空间) {lean="none: planned for the line; Mathlib has no VC dimension of an infinite class"}
$\mathbb{R}^n$中的半空间$\{x : \langle a, x \rangle \le b\}$，其中$a \in \mathbb{R}^n$且$b \in \mathbb{R}$，其VC维为$n + 1$。满足$b = 0$的半空间，其VC维为$n$。将$\le$换成$<$后，这两个结论仍然成立。
:::

::: figure fig:vcu-half-planes {fig=p8-vcu-half-planes width=0.95 panels=8}
八个由三个点（实心点）构成的子集，每个子集对应一个半平面（灰色）。
:::

这个上界是线性代数的一个事实，对许多其他类也成立。

::: proposition prop:vcu-linear (线性空间的正集) {lean="none: Mathlib has no VC dimension of an infinite class"}
设$L$是$S$上实值函数的有限维$k$线性空间，则集合$\{f > 0\}$组成的类（其中$f \in L$）的VC维为$k$。
:::

思路：在$k + 1$个点上，向量$(f(x_1), \ldots, f(x_{k+1}))$不能张满$\mathbb{R}^{k+1}$，所以存在一个非零向量$v \ne 0$与它们都正交。于是，$v$的符号形成一种任何$f$都无法给出的模式。@exr:vcu-linear要求给出证明。对于线性空间的一部分，维数可能更小，这时$k$只是一个上界。

::: proof (@prop:vcu-half-spaces的证明)
$\{x : \langle a, x \rangle \le b\}$的补集是$\{f > 0\}$，其中$f(x) = \langle a, x \rangle - b$。这些函数$f$构成一个维数为$n + 1$的线性空间；当$b = 0$时，维数为$n$。由@prop:vcu-linear可知，这些补集的VC维为$n + 1$或$n$，而且一个类与它的补集类打碎相同的集合（@exr:vcu-complement）。集合$\{x : \langle a, x \rangle < b\}$本身也具有$\{f > 0\}$的形式。
:::

对于半平面，这得到$3$。@fig:vcu-four-points展示了没有三点共线的四个点的两种可能位置。

::: figure fig:vcu-four-points {fig=p8-vcu-four-points width=0.8 panels=2}
平面上的四个点。 (a) 实心点是两个相对的顶点，连接它们的线段与连接两个空心点的线段相交。 (b) 实心点是围绕空心点构成的三角形的三个顶点。在两种情况下，包含实心点的半平面都包含空心点的凸包中的一个点，因此也包含一个空心点。
:::

一个类的参数个数不能说明它的维数。

::: example ex:vcu-sine (一个参数与无限维)
当$m = 1, 2, 3, \ldots$时，令$A_m = \{x \in \mathbb{R} : \sin(\pi m x) > 0\}$。对每个$N$，这个类都打碎点$x_i = 2^{-i}$，$i = 1, \ldots, N$。对于子集$B$，若$x_i \in B$，则令$y_i = 1$，否则令$y_i = 0$，并取$m = 1 + \sum_{i=1}^N (1 - y_i) 2^i$。则$\sin(\pi m x_j) > 0$当且仅当$y_j = 1$（@exr:vcu-sine）。例如，取$N = 3$和$B = \{\frac12, \frac18\}$时得到$m = 5$，三个正弦值分别为$1$、$-0.71$和$0.92$。
:::

::: check chk:vcu-dimension
1. 分别求半直线和$\mathbb{R}$中有界区间（包括空区间）的$\Pi(N)$。
2. 两个类满足$\mathcal{A} \subset \mathcal{B}$。比较它们的维数。
3. 哪一组函数 $L$ 在 @prop:vcu-linear 的作用下，给出了平面中所有圆盘类 $\{x : \lvert x - c \rvert^2 < r^2\}$ 的维数的上界？这个上界是多少？
:::
