---
title: 正多面体
---

立方体有六个正方形面，每个顶点处有三个面。它的每个面、每条棱、每个顶点的情形都相同。还有四个多面体具有这一性质，而且只有这四个。欧几里得在《几何原本》的末尾给出了这一事实 [@heath1908]。本节用欧拉公式证明它，并用坐标构造这五个多面体。

凸多面体是有限个闭半空间的有界交集，并且含有内点。它的边界由凸多边形组成，这些凸多边形叫作面。两个面要么相交于一条棱，要么相交于一个顶点，要么不相交；每条棱恰好位于两个面上。两个有公共棱的面所成的角叫作该棱处的二面角。

::: definition def:isp-regular-polyhedron (正多面体) {lean="none: the definition uses the faces and dihedral angles of a convex polyhedron, which this library has not defined yet"}
一个**正多面体**是满足以下条件的凸多面体：所有面都是全等的正多边形，每个顶点处相交的面数相同，并且所有二面角都相等。正多面体也叫**柏拉图立体**。
:::

::: definition def:isp-schlafli (施莱夫利符号) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
一个正多面体，如果它的面是正$p$边形，且每个顶点处有$q$个面，那么它的**施莱夫利符号**是$\{p, q\}$。
:::

每个面至少有$3$条边，每个顶点至少是$3$个面的顶点，所以$p \ge 3$且$q \ge 3$。立方体的符号是$\{4, 3\}$。路德维希·施莱夫利用这些符号表示各维空间中的正图形 [@schlafli1901]。

::: proposition prop:isp-schlafli-inequality (施莱夫利不等式）{lean=“none: Lean 证明了公式和 (p - 2)(q - 2)) < 4 only for numbers V, E and F that are assumed to satisfy Euler's formula and the counts qV = 2E and pF = 2E; Lean has no polyhedra"}
正多面体$\{p, q\}$若有$V$个顶点、$E$条棱和$F$个面，则
$$\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}, \qquad V = \frac{2E}{q}, \qquad F = \frac{2E}{p}.$$
特别是 $(p - 2)(q - 2) < 4$。
:::

::: proof
数一数（面，该面的棱）这样的对。每个面有$p$条棱，每条棱属于$2$个面，所以$pF = 2E$。用同样的方法数（顶点，该顶点处的棱）这样的对。每个顶点处有$q$条棱，每条棱有$2$个端点，所以$qV = 2E$。把$V = 2E/q$和$F = 2E/p$代入欧拉公式$V - E + F = 2$，该公式@thm:sph-legendre-euler对每个凸多面体都成立。两边除以$2E$：
$$\frac{1}{q} - \frac{1}{2} + \frac{1}{p} = \frac{1}{E}.$$
右边为正，所以 $1/p + 1/q > 1/2$。乘以 $2pq$：$2q + 2p > pq$，即 $(p - 2)(q - 2) < 4$。
:::

满足$p, q \ge 3$和$(p - 2)(q - 2) < 4$的有序对$(p, q)$是$(3, 3)$、$(3, 4)$、$(4, 3)$、$(3, 5)$和$(5, 3)$。对每一对，公式给出$E$，然后给出$V$和$F$。

| 符号 | 名称 | $V$ | $E$ | $F$ |
|---|---|---|---|---|
| $\{3, 3\}$ | 四面体 | $4$ | $6$ | $4$ |
| $\{4, 3\}$ | 立方体 | $8$ | $12$ | $6$ |
| $\{3, 4\}$ | 八面体 | $6$ | $12$ | $8$ |
| $\{5, 3\}$ | 十二面体 | $20$ | $30$ | $12$ |
| $\{3, 5\}$ | 二十面体 | $12$ | $30$ | $20$ |

这个不等式还有另一种看法，这是欧几里得的看法。正$p$边形的一个内角是$(1 - 2/p)\pi$。在凸多面体的一个顶点处，各个面角之和小于$2\pi$，因为这些面是从平面折起来的。所以$q(1 - 2/p)\pi < 2\pi$，这又等价于$(p - 2)(q - 2) < 4$。@fig:isp-schlafli展示了五种情况。六个正三角形、四个正方形或三个正六边形恰好填满$2\pi$的角，所以它们保持平坦，能铺满平面，如第四章所述。

::: figure fig:isp-schlafli {fig=g2-isp-schlafli width=1}
把一个顶点处的面展开到平面上。对于$\{3, 3\}$、$\{3, 4\}$、$\{3, 5\}$、$\{4, 3\}$和$\{5, 3\}$，会留下一个缺口，把缺口合拢就把这些面折成一个顶点。三个正六边形$\{6, 3\}$不留缺口，保持平坦。
:::

## 五个立体存在

::: theorem thm:isp-five-solids (五种正多面体) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
正多面体的施莱夫利符号是$\{3, 3\}$、$\{4, 3\}$、$\{3, 4\}$、$\{5, 3\}$和$\{3, 5\}$之一。每一个这样的符号都对应一个正多面体。
:::

::: proof
第一个断言是@prop:isp-schlafli-inequality及其后的列表。对于第二个断言，令$\varphi = (1 + \sqrt{5})/2$，于是$\varphi^2 = \varphi + 1$。取这些点的凸包。

1. 四面体：顶点$(1, 1, 1)$、$(1, -1, -1)$、$(-1, 1, -1)$、$(-1, -1, 1)$。
2. 立方体：$8$个点 $(\pm 1, \pm 1, \pm 1)$。
3. 正八面体：$6$个点$(\pm 1, 0, 0)$、$(0, \pm 1, 0)$、$(0, 0, \pm 1)$。
4. 二十面体：$12$个点 $(0, \pm 1, \pm\varphi)$，$(\pm 1, \pm\varphi, 0)$，$(\pm\varphi, 0, \pm 1)$。
5. 十二面体：$8$个点 $(\pm 1, \pm 1, \pm 1)$和$12$个点 $(0, \pm\varphi, \pm\varphi^{-1})$、$(\pm\varphi^{-1}, 0, \pm\varphi)$、$(\pm\varphi, \pm\varphi^{-1}, 0)$。

每种情形下，面和面的数量都可以手工检验，而@exr:isp-icosahedron-edges检验了二十面体。每个模型也都是正的。在@sec:isp-solid-groups中，对每个模型，我们找到一个旋转群，它把模型映到自身，并把每条有向棱映到任意一条有向棱。旋转保持长度和角。因此，所有面全等，每个顶点处相交的面数相同，所有二面角相等。这些面是正多边形，因为绕面中心的旋转会把它的各边循环地映来映去。
:::

::: example ex:isp-icosahedron
在二十面体中，取顶点$a = (0, 1, \varphi)$。利用$\varphi^2 = \varphi + 1$，从$a$到$(1, \varphi, 0)$的距离的平方是$1 + (\varphi - 1)^2 + \varphi^2 = 4$。与$a$距离为$2$的五个顶点是$(0, -1, \varphi)$、$(\pm 1, \varphi, 0)$和$(\pm\varphi, 0, 1)$，其余六个更远。棱长是$2$，有五条棱在$a$相交，它们的另一端连成正五边形。有五个三角形在$a$相交，正如$\{3, 5\}$所述。
:::

章节开头的@fig:isp-opening展示了这五个模型。该定理并没有说明唯一性。具有相同符号的两个正多面体是相似的，@exr:isp-five-solids-unique要求证明这一点。证明逐个面地构造这个多面体：一个顶点处的各个面由$p$和$q$确定到等距变换为止，接着它们旁边的面也随之确定 [@coxeter1948]。

## 对偶

在立方体每个面的中心处标一个点，这六个点构成一个八面体。在该八面体每个面的中心处标一个点，这八个点构成一个更小的立方体。

::: definition def:isp-dual (对偶多面体) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
正多面体$P$的**对偶多面体**是它的各面中心组成的凸包，记作$P$。
:::

如果$P$的符号是$\{p, q\}$，那么它的对偶是$\{q, p\}$。$P$的一个面对应对偶的一个顶点；$P$的某个顶点处的$q$个面对应对偶的一个有$q$条边的面。因此，四面体的对偶是四面体，立方体和八面体互为对偶，十二面体和二十面体互为对偶。@fig:isp-duals展示了这三组对偶。

::: example ex:isp-cube-dual
立方体$(\pm 1, \pm 1, \pm 1)$各面的中心是$(\pm 1, 0, 0)$、$(0, \pm 1, 0)$和$(0, 0, \pm 1)$。它们是@thm:isp-five-solids的八面体的顶点。该八面体的面$x + y + z = 1$的中心是$(1/3, 1/3, 1/3)$，所以这个八面体的对偶是顶点为$(\pm 1/3, \pm 1/3, \pm 1/3)$的立方体。
:::

::: figure fig:isp-duals {fig=g2-isp-duals width=1}
三组对偶。每个立体图形内都画有它的对偶，对偶的顶点是各面的中心。（a）四面体及其对偶四面体。（b）立方体和八面体。（c）十二面体和二十面体。
:::

::: check chk:isp-platonic
1. 使用@prop:isp-schlafli-inequality求$\{3, 5\}$的$E$。
2. $\{5, 3\}$的对偶符号是什么？
3. 为何不存在面为六边形的正多面体？
:::
