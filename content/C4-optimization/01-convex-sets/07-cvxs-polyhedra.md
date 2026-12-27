---
title: 多面体及其极点
---

@fig:cvxs-opening的饮食区域由五个不等式围成，最便宜的饮食方案在它的四个顶点之一。本节研究$\mathbb{R}^n$中的这类集合，并证明可以从不等式找出顶点，不必事先给出点的列表。

::: definition def:cvxs-polyhedron (多面体与多胞体)
**多面体**是集合$P = \{ x \in \mathbb{R}^n : Ax \le b \}$，其中$m \times n$矩阵$A$和$b \in \mathbb{R}^m$，它是有限多个闭半空间的交。**多胞体**是有限多个点的凸包。
:::

::: lean def:cvxs-polyhedron
:::

多面体是闭的、凸的。它可以是空集，也可以无界，就像饮食区域那样。由@prop:cvxs-hull-compact，多胞体是紧的。立方体$[0, 1]^3$两者都是：它由六个不等式$0 \le x_i \le 1$围成，又是它八个顶点的凸包。本节末的闵可夫斯基-韦伊定理说明，对有界集合，这一结论总成立。在平面上，有非空内部的有界多面体是凸多边形。我们把$A$的行写成$a_1^{\mathsf T}, \dots, a_m^{\mathsf T}$，于是$P = \{ x : a_i^{\mathsf T} x \le b_i , \ i = 1, \dots, m \}$。

## 极值点

::: definition def:cvxs-extreme-point (极点)
设$C$是凸集。点$x \in C$是$C$的**极点**，如果它不是$C$中某条线段的内点：若$x = (1 - t) y + t z$，其中$y, z \in C$且$0 < t < 1$，则$y = z = x$。我们用$\operatorname{ext} C$表示极点的集合。
:::

::: lean def:cvxs-extreme-point
:::

多边形的极点是它的顶点，圆的极点是圆周上的点。半平面、直线和开圆盘没有极点。多面体的极点也叫顶点。为了找出它们，若$a_i^{\mathsf T} x = b_i$，就称约束$i$在$x \in P$处积极，并记$I(x)$为积极约束的集合。

::: proposition prop:cvxs-extreme-active (多面体的极点) {lean="none: the rank condition on the active constraints needs linear algebra on polyhedra that Mathlib does not have"}
设$P = \{ x \in \mathbb{R}^n : Ax \le b \}$，$x \in P$。则$x$是$P$的极点，当且仅当满足$i \in I(x)$的行$a_i$中有$n$个线性无关的行。特别地，$P$至多有$\binom{m}{n}$个极点。
:::

::: proof
设积极行中有$n$个线性无关的行，并设$x = (1 - t) y + t z$，其中$y, z \in P$且$0 < t < 1$。对$i \in I(x)$，
$$ b_i = a_i^{\mathsf T} x = (1 - t) \, a_i^{\mathsf T} y + t \, a_i^{\mathsf T} z , $$
并且$a_i^{\mathsf T} y$和$a_i^{\mathsf T} z$都不超过$b_i$。所以二者都等于$b_i$。于是$x$、$y$和$z$解同一个方程组$a_i^{\mathsf T} w = b_i$，$i \in I(x)$，其矩阵的秩为$n$。这个方程组只有一个解，所以$y = z = x$。

反过来，设积极行张成的子空间维数小于$n$。则存在$d \ne 0$，使得对所有$i \in I(x)$都有$a_i^{\mathsf T} d = 0$。对$i \notin I(x)$，松弛量$b_i - a_i^{\mathsf T} x$为正，所以存在$\varepsilon > 0$，使得对所有这些$i$都有$\varepsilon \, |a_i^{\mathsf T} d| \le b_i - a_i^{\mathsf T} x$。于是$x + \varepsilon d$和$x - \varepsilon d$都在$P$中，而$x$是它们的中点，所以$x$不是极点。

关于这个界：极点是$n$个线性无关的积极行所给出的$n$个方程的惟一解。所以每个极点由一组$n$行确定，这样的行组共有$\binom{m}{n}$组。
:::

所以可以通过枚举找出多面体的极点。对每组$n$行，解$n$个方程。如果这些行线性无关，而且解满足全部$m$个不等式，它就是顶点。

::: algorithm alg:cvxs-vertices (通过枚举积极集求多面体的顶点) {lean="none: the routine enumerates vertices with floating point linear solves, and Mathlib has no specification for its output"}
1. $V \leftarrow$空列表
2. 对$A$中每组$n$行组成的集合$J$：
3. | 如果行$a_i$（$i \in J$）线性无关：
4. | | 解$a_i^{\mathsf T} x = b_i$得$i \in J$
5. | | 如果$Ax \le b$且$x \notin V$：把$x$添加到$V$
6. 返回 $V$
:::

`convex`包中的函数`Vertices`在精确有理数运算下对整数数据运行这个算法，每个方程组都用高斯-约旦消元法。运算量为$\binom{m}{n}$次小规模求解，所以这种方法只适合小的多面体。第5章改为从顶点走到顶点，只访问其中少数几个。对饮食区域，$m = 5$和$n = 2$，测试`TestVerticesDiet`在$\binom52 = 10$组行对中找出四个顶点$(0, 4)$、$(1, 2)$、$(\frac32, \frac32)$和$(6, 0)$。对立方体$[-1, 1]^3$，测试`TestVerticesCube`在$\binom63 = 20$组三元组中找出8个顶点，每个顶点有3个积极约束。

一个多面体可能根本没有极点。一个半平面就是例子，原因是它包含一条直线。这就是唯一的障碍。

::: proposition prop:cvxs-pointed (不含直线的多面体有极点) {lean="none: the link between lines in a polyhedron and its vertices needs polyhedral theory that Mathlib does not have"}
设$P = \{ x : Ax \le b \}$非空，且假设$P$中不含直线$\{ x + t d : t \in \mathbb{R} \}$满足$d \ne 0$。则$P$有极点。
:::

::: proof
选取$x \in P$，使积极行张成的子空间维数$r$最大。假设$r < n$，并选取$d \ne 0$，使对所有$i \in I(x)$都有$a_i^{\mathsf T} d = 0$。如果对其他所有$i$也有$a_i^{\mathsf T} d = 0$，那么每个点$x + td$都满足$Ax \le b$，于是$P$含有一条直线。所以存在某个$i \notin I(x)$，使$a_i^{\mathsf T} d \ne 0$。如有必要，把$d$换成$-d$，使对某个这样的$i$有$a_i^{\mathsf T} d > 0$；令$t > 0$为满足$x + td \in P$的最大数。它等于所有满足$a_i^{\mathsf T} d > 0$的$i$中$(b_i - a_i^{\mathsf T} x)/(a_i^{\mathsf T} d)$的最小值。在$x + td$处，$I(x)$的约束仍然积极，因为对它们有$a_i^{\mathsf T} d = 0$，并且多了一个积极约束$k$。它的行$a_k$不在$I(x)$各行的张成空间中，因为$a_k^{\mathsf T} d > 0$，而那些行都与$d$正交。所以在$x + td$处积极行张成的子空间维数是$r + 1$，与$x$的选取矛盾。因此$r = n$，由@prop:cvxs-extreme-active，$x$是极点。
:::

如果$A$的列线性无关，则$Ad = 0$只在$d = 0$时成立，所以$P$不含直线。凡约束为$x \ge 0$的多面体都如此，比如第5章中的约束$Ax = b$、$x \ge 0$。所以这类非空多面体有顶点。

## 闵可夫斯基定理

::: theorem thm:cvxs-minkowski (闵可夫斯基定理) {lean="none: Mathlib has the Krein Milman theorem only with a closure, and not the exact finite dimensional form"}
每一个紧凸集$K \subseteq \mathbb{R}^n$都是其极点的凸包。
:::

::: proof
由于$K$是凸集，$\operatorname{conv}(\operatorname{ext} K) \subseteq K$。我们通过维度$d$的归纳法证明另一包含关系，其中$K$是$\operatorname{aff} K$的维度。若$K$为空集或是一个点，则无需证明。设$d \ge 1$，并令$x \in K$。

首先设 $x$ 是 $K$ 的一个不在相对内部的点。在仿射集 $\operatorname{aff} K$ 中，它是 $\mathbb{R}^d$ 的一个副本，点 $x$ 不是 $K$ 的内点。由 @thm:cvxs-supporting，在 $\operatorname{aff} K$ 中使用，存在一个向量 $a$，平行于 $\operatorname{aff} K$ 且不为 0，使得对所有 $z \in K$ 都有 $\langle a, z \rangle \le \langle a, x \rangle$。设 $H = \{ z : \langle a, z \rangle = \langle a, x \rangle \}$。集合 $F = K \cap H$ 是紧的且凸的，它包含 $x$，并且其仿射包包含于 $H \cap \operatorname{aff} K$ 中，其维数为 $d - 1$。由归纳法，$x \in \operatorname{conv}(\operatorname{ext} F)$。$F$ 的每个极点 $w$ 都是 $K$ 的极点：令 $w = (1 - t) y + t z$，其中 $y, z \in K$ 且 $0 < t < 1$。则 $\langle a, y \rangle$ 和 $\langle a, z \rangle$ 至多为 $\langle a, x \rangle$，并且它们的加权平均是 $\langle a, w \rangle = \langle a, x \rangle$，所以两者都等于它。因此 $y, z \in F$，并且 $y = z = w$，因为 $w$ 是 $F$ 中的极点。因此 $x \in \operatorname{conv}(\operatorname{ext} K)$。

现在设$x \in \operatorname{ri} K$。在$\operatorname{aff} K$内作一条经过$x$的直线。由于$K$是紧致凸集，这条直线与$K$相交于一个线段$[y, z]$，且该线段包含$x$。端点$y$和$z$不在相对内部，因为这条直线上超出这两点的部分不在$K$中。由第一种情形$y, z \in \operatorname{conv}(\operatorname{ext} K)$，$x$也成立。
:::

该定理由H. 闵可夫斯基提出[@minkowski1896]。紧性是必要的：闭半平面没有极点，开圆盘也没有极点。结合@thm:cvxs-caratheodory，该定理说明：$\mathbb{R}^n$中紧凸集的每个点都是至多$n + 1$个极点的凸组合。

::: proposition prop:cvxs-minkowski-weyl-bounded (闵可夫斯基与魏尔关于有界集合的结果) {lean="none: Mathlib has no proof that a bounded polyhedron is the convex hull of finitely many points"}
有界多面体是围成体，围成体也是有界多面体。
:::

::: proof
设$P$为有界多面体。它是闭且有界的，因此是紧的；由@thm:cvxs-minkowski可知，它是其极点的凸包。由@prop:cvxs-extreme-active可知，它的极点只有有限个。所以$P$是一个围成体。

反过来，设$Q = \operatorname{conv} \{ v_1, \dots, v_N \}$。我们简述其证明[@rockafellar1970，第19节]。当$x \notin Q$时，方程组$\sum_j \lambda_j v_j = x$、$\sum_j \lambda_j = 1$、$\lambda \ge 0$无解，于是@thm:cvxs-farkas给出$(a, \beta)$，使得$\langle a, v_j \rangle \le \beta$对所有$j$成立，且$\langle a, x \rangle > \beta$。所有数对$(a, \beta)$，若满足$\langle a, v_j \rangle \le \beta$对所有$j$成立，并且$\max_i \lvert a_i \rvert \le 1$和$\beta \le \max_j \lVert v_j \rVert_1$成立，则它们在$\mathbb{R}^{n+1}$中构成一个有界多面体；而对于每个$x \notin Q$，对应的数对经缩放并在必要时降低$\beta$后，都落在该多面体中。由第一部分可知，这个有界多面体是有限多个点的凸包，而这些点对应的不等式恰好刻画$Q$。
:::

该陈述的前半部分可追溯到闵可夫斯基，后半部分则归功于H. 魏尔[@weyl1935]。对于无界集合，该陈述变为：多面体是一个围成体与一个有限生成锥的和。第五章既用到了有界情形，也用到了@prop:cvxs-extreme-active的顶点。

## 三个围成体

该定理给出了围成体的两种描述：一种用顶点，一种用面。对于维数为$n$的围成体，一个面是维数为$n - 1$的集合$P \cap \{ x : a_i^{\mathsf T} x = b_i \}$，这些面对应于不能省去的不等式。这两种描述所含元素的个数相差很大。

1. 立方体$[-1, 1]^n$有$2n$个面$x_i = \pm 1$和$2^n$个顶点$(\pm 1, \dots, \pm 1)$。每个顶点处有$n$个起作用约束，每个坐标对应一个。
2. 交叉围成体$\{ x : \lVert x \rVert_1 \le 1 \} = \operatorname{conv} \{ \pm e_1, \dots, \pm e_n \}$有$2n$个顶点$\pm e_i$和$2^n$个面$s_1 x_1 + \dots + s_n x_n \le 1$，每种符号选择$s_i = \pm 1$对应一个面。当$n = 3$时，它是正八面体，有 6 个顶点和 8 个三角形面。
3. 单纯形$\operatorname{conv} \{ 0, e_1, \dots, e_n \} = \{ x : x \ge 0 , \ x_1 + \dots + x_n \le 1 \}$有$n + 1$个顶点和$n + 1$个面。

立方体与交叉围成体互为对偶：一个的顶点对应另一个的面。在$\mathbb{R}^3$中，欧拉公式$V - E + F = 2$把顶点数、棱数和面数联系起来。用平面$x + y + z = \frac52$切割立方体$[0, 1]^3$，并保留满足$x + y + z \le \frac52$的部分。角点$(1, 1, 1)$被切掉，原处换成了一个以$(1, 1, \frac12)$、$(1, \frac12, 1)$和$(\frac12, 1, 1)$为顶点的三角形。所以切过的立方体有 7 个面和$7 + 3 = 10$个顶点。用测试`TestVerticesCutCube`在$\binom73 = 35$组行三元组中找出这 10 个顶点。它有 15 条棱，且$10 - 15 + 7 = 2$。图@fig:cvxs-polytope展示了切过的立方体及其两种描述。

::: figure fig:cvxs-polytope {fig=c4-cvxs-polytope width=0.95}
单位立方体被不等式$x + y + z \le \frac52$切割后，由 7 个不等式给出。(a) 解出所有 35 个三元方程组，得到它的 10 个顶点；图中还画出了它的 15 条棱。切口处增加了顶点$(1, 1, \frac12)$、$(1, \frac12, 1)$和$(\frac12, 1, 1)$。(b) 它有 7 个面：三个正方形、三个五边形和切口形成的三角形。这里$V - E + F = 10 - 15 + 7 = 2$。
:::

::: check chk:cvxs-polyhedra
1. 在点$(0, 0)$、$(1, 0)$和$(\frac12, \frac12)$中，哪些是三角形$x \ge 0$、$y \ge 0$、$x + y \le 1$的极点？在每个点处数一数起作用的约束有多少个。
2. 这个多面体$\{ (x, y) : x + y \le 1 , \ x - y \le 1 \}$有极点吗？$\{ (x, y) : x + y \le 1 \}$呢？
3. 立方体$[-1, 1]^4$有多少个顶点和面？$\mathbb{R}^4$中的交叉围成体又有多少个？
:::
