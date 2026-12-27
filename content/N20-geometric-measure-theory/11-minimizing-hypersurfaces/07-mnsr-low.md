---
title: 低维
---

对哪些 $k$，$\mathbb{R}^k$ 含有奇异极小化锥？这里排除 $k = 2$ 和 $k = 3$。第一个工具是比较两个相切的极小化子。

## 两个相切的极小化子

::: proposition prop:mnsr-maximum-principle (强极大值原理) {lean="none: Mathlib has no sets of finite perimeter"}
设 $E \subset F$ 是 $U$ 中的极小化子，且 $x \in U \cap \partial E \cap \partial F$ 是两个集合的正则点。则存在 $r > 0$，满足 $\partial E \cap B(x, r) = \partial F \cap B(x, r)$。
:::

::: proof
$E$ 和 $F$ 在 $x$ 处的爆破是两个半空间 $\{ y \cdot \nu_E(x) < 0 \} \subset \{ y \cdot \nu_F(x) < 0 \}$。所以两个法向量都是同一个向量 $\nu$。在 $B(x, r)$ 中，两个集合关于 $\nu$ 的超出量当 $r \to 0$ 趋于 $0$。由 @thm:mnsr-epsilon，存在一个柱体 $Z$，在其中 $E$ 和 $F$ 都是同一圆盘 $D$ 上两个光滑函数 $u$ 和 $v$ 的图像下方的部分。由 $E \subset F$，两个函数都满足最小曲面方程 $u \le v$，并且在中心处 $u = v$（@fig:mnsr-touching）。当 $n \ge 3$ 时，@thm:eql-comparison 的第二部分在 $D$ 中给出 $u = v$。当 $n = 2$ 时，函数在一个区间上是仿射的，且 $v - u \ge 0$ 在内部点处为 $0$，所以再次有 $u = v$。
:::

::: figure fig:mnsr-touching {fig=n20-mnsr-touching width=0.95}
(a) 两个边界在 $x$ 处相切，且 $E \subset F$。(b) 两个函数的差 $v - u$。它非负，且在内部点处为零。对最小曲面方程的两个解，这迫使 $v = u$。所以 (a) 中至少有一个集合不是极小化子。
:::

@thm:eql-comparison 的证明表明 $w = v - u$ 满足一个不含 $0$ 阶项的线性椭圆方程，然后用 @thm:emx-strong。我们需要两个集合在 $x$ 处都正则。若 $x$ 对其中一个集合是奇点，证明就不适用。Miranda 在 [@miranda1971] 中研究了极小边界的这一原理。

对整个边界段能得出什么？设 $M$ 是 $\operatorname{reg}(E)$ 的一个连通分支，包含 $x$。考虑 $M$ 中位于 $\operatorname{reg}(F)$ 内的点、且在这些点附近 $\partial E = \partial F$ 的点所成的集合；它在 $M$ 中是开的。若 $\operatorname{sing}(F) \cap M = \emptyset$，则该集合在 $M$ 中也是闭的，因为这样的点的极限仍在 $\partial E \cap \partial F$ 中。所以此时 $M \subset \partial F$。当 $n \le 3$ 时，由 @cor:mnsr-low，这个条件总成立。

## 平面和空间中的锥

::: proposition prop:mnsr-cones-low (低维中的极小化锥) {lean="none: Mathlib has no sets of finite perimeter"}
$\mathbb{R}^2$ 和 $\mathbb{R}^3$ 中的每个极小化锥都是半空间。
:::

::: proof
设 $C$ 是 $\mathbb{R}^n$ 中的极小化锥。则 $\partial C \ne \{ 0 \}$。否则，连通集 $\mathbb{R}^n \setminus \{ 0 \}$ 不含边界点，于是 $C$ 或其补集是零测集，这与 $0 \in \partial C$ 矛盾。

*平面。* 由@lem:mnsr-split可知，每个满足$p \in \partial C$和$p \ne 0$的点都是正则的。因此，$\partial C$在$p$附近是一条光滑曲线。它包含经过$p$的射线，所以在$p$附近它就是这条射线。因此集合$\partial C \cap \partial B(0, 1)$没有极限点。它是紧的，所以是有限的。边界由$k \ge 1$条射线组成，且$C$位于每条射线的一侧。因此，射线之间的扇形区域交替地属于$C$和它的补集，且$k$是偶数。若$k = 2$且这些射线两两方向相反，则$C$是一个半平面。在其他所有情况下，其中一个扇形的角为$\theta < 180°$。由于补集也是极小化者，我们可以假设它位于$C$内。第11.1节中在该扇形顶点处的切割是一个竞争图形，由@eq:mnsr-saved可知，它把周长减少了$s(\theta) \, t > 0$。因此$C$不是极小化者。

*空间。* 设$p \in \partial C$且$p \ne 0$。在$p$处的爆破锥是$C' \times \mathbb{R}$，其中$C'$是$\mathbb{R}^2$中的极小锥。这是一个半平面，所以由@lem:mnsr-split可知$p$是正则的。选取坐标，使$p = (|p|, 0, 0)$成立，并让在$p$处的切平面为$\{ t = 0 \}$。在$p$附近，边界是满足极小曲面方程的光滑函数$t = u(z_1, z_2)$的图像。在$z = (|p|, 0)$处有$\nabla u = 0$，方程给出$u_{11} + u_{22} = 0$。集合$\partial C$在伸缩下不变，所以在此点附近，$u$是$1$次齐次的，且$\nabla u$是$0$次齐次的。因此，在经过$p$的射线上有$\partial_1 \nabla u = 0$，即
$$ u_{11} = u_{12} = 0 , \qquad u_{22} = -u_{11} = 0 . $$ {#eq:mnsr-flat}
所以$u$在该点的所有二阶导数都为零，且$\nu_C$沿$\partial C$的导数在$p$处为零。

点$p$是任意的。所以$\nu_C$在曲面$\partial C \setminus \{ 0 \}$的每个连通分支$M$上取常值。该曲面包含经过其每个点$y$的射线，所以$y \cdot \nu_C(y) = 0$。因此$M$位于以$M$的常法向量$\nu$为法向的平面$\nu^\perp$内。在$\nu^\perp \setminus \{ 0 \}$中，集合$M$是开的，并且也是闭的，因为$\partial C$是闭的。去掉一个点的平面是连通的，所以$M = \nu^\perp \setminus \{ 0 \}$。经过$0$的两个不同平面交于一条直线，但两个分支互不相交。因此只有一个分支，$\partial C$是平面，且$C$是半空间。
:::

在$\mathbb{R}^3$中，该方程排除了弯曲的锥面。在高维中存在弯曲的极小锥面。哪些是极小化者，这是第12章要讨论的问题。

::: corollary cor:mnsr-low (低维中的极小化者) {lean="none: Mathlib has no sets of finite perimeter"}
设$E$是开集$U \subset \mathbb{R}^n$中的极小化者。

1. 若 $n = 2$ 或 $n = 3$，则 $\operatorname{sing}(E) = \emptyset$。若 $n = 4$，则 $\operatorname{sing}(E)$ 在 $U$ 中没有极限点。若 $n \ge 5$，则其维数至多为 $n - 4$。
2. 若$U = \mathbb{R}^2$或$U = \mathbb{R}^3$，则$E$为半空间，或$E$及其补集为零测集。
3. 若函数$u \in C^2(\mathbb{R}^2)$满足极小曲面方程，则它是仿射的。
:::

::: proof
由@prop:mnsr-cones-low可知，当$N = 4$时@thm:mnsr-dimension-reduction成立。这是第1部分。在第2部分中设$\partial E \ne \emptyset$。由@thm:mnsr-cones的第3部分，$E$的爆破是一个极小锥，其边界包含$0$。所以它是半空间，因此由@cor:mnsr-regular-cone可知$E$是半空间。在第3部分中，由@thm:mnsr-graph-minimizes可知，$u$图像下方的区域是$\mathbb{R}^3$中的极小化者。由第2部分，它的边界即该图像是一个平面。
:::

第3部分是伯恩斯坦定理@bernstein1915。从正则性推出该定理的思路归功于弗莱明@fleming1962：*任意整体最小面积曲面，从远处看都是锥面*。该方案在每个$\mathbb{R}^n$中都适用，只要其中每个极小锥都是半空间。对于$\mathbb{R}^4$到$\mathbb{R}^7$，我们还没有答案。第12章通过面积的二阶变分找到了答案。

::: check chk:mnsr-low
1. 条带$\{ 0 < x_2 < 1 \}$位于半平面$\{ x_2 < 1 \}$内，且两者的边界在一条直线上重合。这是否与@prop:mnsr-maximum-principle矛盾？
2. 在证明$\mathbb{R}^2$时，为什么射线的数目是偶数？
3. 对哪些$n$，@cor:mnsr-low仍允许极小化者恰有一个奇点？
:::
