---
title: 答案与解法
---

## 自我检测

::: answer chk:vector-equation
1. $\mathbf{r} = (1, -2) + t(3, 5)$中，$t = -1$给出$(-2, -7)$。
2. 方向为$(2, 0) - (0, 4) = (2, -4)$：$x = 2t$和$y = 4 - 4t$。点$(1, 2)$具有$t = \tfrac{1}{2}$。
3. 是的。$(-2, 2) = -2(1, -1)$，以及$(3, -1) = (1, 1) + 2(1, -1)$，所以@prop:line-same-line适用。
4. 距离为$2\sqrt{5} \approx 4.47$千米，因为$t$从0变到2，而且$\lVert \mathbf{d} \rVert = \sqrt{5}$。
:::

::: answer chk:normal-vector
1. 法向量是 $(5, -2)$，方向向量是 $(2, 5)$。
2. 法向量是 $(3, -1)$，且 $c = (3, -1) \cdot (2, -1) = 7$。因此，直线是 $3x - y = 7$。
3. 平行。第二条线的法向量是$(3, -2)$，因此其方向向量是$(2, 3)$。点$(0, 0)$不在第二条线上，所以这两条线不同。
4. 方向 $(1, 1)$ 和 $(1, 0)$：$\cos\theta = 1 / \sqrt{2}$，所以 $\theta = 45^\circ$。
:::

::: answer chk:intersections
1. 由$t = 4 - s$和$t = s$可得$t = s = 2$，所以该点是$(2, 2)$。
2. 不。方向平行，因为$(-4, 2) = -2(2, -1)$。点$(0, 3)$不在第一条线上：$x = 0$需要$t = -\tfrac{1}{2}$，然后$y = \tfrac{1}{2}$。
3. 将$x = t$和$y = 2 + t$代入方程：$t + 6 + 3t = 10$，得$t = 1$，因此该点为$(1, 3)$。
:::

::: answer chk:distance
1. $|4 \cdot 2 - 3 \cdot 3 - 5| / 5 = 6/5$.
2. $t_0 = (1, 2) \cdot (0, 5) / 5 = 2$，所以 $F = (2, 4)$。验证：$(0, 5) - (2, 4) = (-2, 1)$垂直于 $(1, 2)$。
3. $P$ 在直线上。
:::

## 练习题

::: solution exr:line-points-on
（a）$(2, -1)$、$(5, 1)$和$(-4, -5)$。

(b) $(8, 3)$：由$2 + 3t = 8$得$t = 2$，进而得$-1 + 2 \cdot 2 = 3$。所以$(8, 3)$在$\ell$上。$(5, 2)$：由$2 + 3t = 5$得$t = 1$，进而得$y = 1 \ne 2$。所以$(5, 2)$不在$\ell$上。
:::

::: solution exr:line-through-two
$\mathbf{b} - \mathbf{a} = (2, -6)$，所以 $\mathbf{r} = (1, 4) + t(2, -6)$，即 $x = 1 + 2t$ 和 $y = 4 - 6t$。中点具有 $t = \tfrac{1}{2}$；它是 $(2, 1)$。值 $t = 2$ 给出 $(5, -8)$。
:::

::: solution exr:line-normal-read
法向量是 $(2, -5)$。方向向量是 $(5, 2)$，因为 $(2, -5) \cdot (5, 2) = 0$。点 $(1, -1)$ 在直线上，因为 $2 + 5 = 7$。所以 $\mathbf{r} = (1, -1) + t(5, 2)$。其他答案也正确，由 @prop:line-same-line得出。
:::

::: solution exr:line-to-normal-form
(a) 法向量是 $(1, 3)$，且 $c = (1, 3) \cdot (1, 2) = 7$：直线是 $x + 3y = 7$。

(b) 法向量是$(4, -1)$，且$c = (4, -1) \cdot (0, -2) = 2$；因此直线是$4x - y = 2$。
:::

::: solution exr:line-parallel-perp
方向向量：$\ell_1$具有$(2, 3)$；$\ell_2$具有法向量$(3, -2)$，因此方向为$(2, 3)$；$\ell_3$具有$(-3, 2)$；$\ell_4$具有法向量$(2, 3)$，因此方向为$(-3, 2)$。所以$\ell_1$与$\ell_2$平行，$\ell_3$与$\ell_4$平行。由于$(2, 3) \cdot (-3, 2) = 0$，$\ell_1$和$\ell_2$均垂直于$\ell_3$和$\ell_4$。没有两条直线重合：$(0, 1)$不在$\ell_2$上，且$(4, 0)$不在$\ell_4$上。
:::

::: solution exr:line-distance-compute
(a) $|5 - 24 - 6| / \sqrt{25 + 144} = 25 / 13$.

(b) $|0 + 0 - 4| / \sqrt{2} = 4 / \sqrt{2} = 2\sqrt{2}$.
:::

::: solution exr:line-meet-compute
方程是$1 + t = s$和$2t = 5 - s$。由此得$2t = 5 - 1 - t$，所以$t = \tfrac{4}{3}$且$s = \tfrac{7}{3}$。交点是$(1, 0) + \tfrac{4}{3}(1, 2) = (\tfrac{7}{3}, \tfrac{8}{3})$。检验：$(0, 5) + \tfrac{7}{3}(1, -1) = (\tfrac{7}{3}, \tfrac{8}{3})$。
:::

::: solution exr:line-same-or-not
（a）方向$(-4, 2) = -2(2, -1)$平行，$(5, -1) = (1, 1) + 2(2, -1)$位于$\ell$上。由@prop:line-same-line可知，这是$\ell$。

（b）方向是平行的。点$(3, 1)$不在$\ell$上：$x = 3$需要$t = 1$，然后$y = 0$。因此这条直线与$\ell$平行但不相同。

（c）方向$(2, -1)$和$(1, 1)$不平行，因此两条直线相交于一点。由$1 + 2t = 3 + s$和$1 - t = 1 + s$可得$s = -t$和$t = \tfrac{2}{3}$。该点为$(\tfrac{7}{3}, \tfrac{1}{3})$。
:::

::: solution exr:line-angle-compute
设直线的法向量为$\mathbf{n}$和$\mathbf{m}$。则$\mathbf{d} = (-n_2, n_1)$和$\mathbf{e} = (-m_2, m_1)$是方向向量，具有$\lVert \mathbf{d} \rVert = \lVert \mathbf{n} \rVert$、$\lVert \mathbf{e} \rVert = \lVert \mathbf{m} \rVert$和$\mathbf{d} \cdot \mathbf{e} = n_2 m_2 + n_1 m_1 = \mathbf{n} \cdot \mathbf{m}$。因此@eq:line-angle给出的$\cos\theta$与法向量相同，也与方向向量相同。

对于两条直线，$\mathbf{n} = (1, -2)$和$\mathbf{m} = (3, 1)$，所以$\cos\theta = |3 - 2| / (\sqrt{5}\,\sqrt{10}) = 1 / \sqrt{50} \approx 0.141$和$\theta \approx 81.9^\circ$。
:::

::: solution exr:line-ship-speed
(a) 14:30时，$t = 2.5$，由此得$(2, -1) + 2.5(3, 4) = (9.5, 9)$。

（b）$\lVert (3, 4) \rVert = 5$，所以是 5 公里/小时。

(c) 由$-1 + 4t = 11$得$t = 3$。所以15:00时，在点$(11, 11)$。

单位向量$\tfrac{1}{5}(3, 4) = (0.6, 0.8)$给出$\mathbf{r} = (2, -1) + s(0.6, 0.8)$，其中$s$是起点出发的距离（公里）。
:::

::: solution exr:line-foot-compute
这里 $\mathbf{p} - \mathbf{a} = (5, -1)$ 和 $\mathbf{d} = (1, 1)$，所以 $t_0 = 4 / 2 = 2$ 和 $F = (2, 3)$。然后 $\overrightarrow{FP} = (3, -3)$，它垂直于 $(1, 1)$，且 $PF = \sqrt{18} = 3\sqrt{2}$。根据公式：法向量是 $(1, -1)$，且 $c = (1, -1) \cdot (0, 1) = -1$，所以直线是 $x - y = -1$。距离是 $|5 - 0 + 1| / \sqrt{2} = 6 / \sqrt{2} = 3\sqrt{2}$。
:::

::: solution exr:line-parallel-distance
（a）点$(2, -1)$在第一条线上，因为$6 - 4 = 2$。它到第二条线的距离是$|6 - 4 - 17| / 5 = 3$。

(b) 设$P$为第一条直线上的一个点，因此$\mathbf{n} \cdot \mathbf{p} = c_1$。由@thm:distance-point-line可知，它到第二条直线的距离为$|\mathbf{n} \cdot \mathbf{p} - c_2| / \lVert \mathbf{n} \rVert = |c_1 - c_2| / \lVert \mathbf{n} \rVert$，对每一个点$P$都相同。
:::

::: solution exr:line-reflect
由@exr:line-foot-compute可知，直线$x - y = -1$是该题的直线，点$P$向该直线所作的垂足为$F = (2, 3)$。然后$\overrightarrow{FP} = (3, -3)$，且$\mathbf{p}' = \mathbf{f} - (3, -3) = (-1, 6)$。验证：$-1 - 6 = -7$，因此$P'$在另一侧距离为$|-7 + 1| / \sqrt{2} = 3\sqrt{2}$的位置。
:::

::: hint exr:line-two-ships
对于（a），为两条路径使用两个不同的参数。对于（c），考察时间$t$时船1到船2的向量。它对两个固定向量而言是$\mathbf{w}_0 + t\mathbf{v}$，因此其终点在一条直线上，你要求这条直线到原点的最近点。
:::

::: solution exr:line-two-ships
（a）解 $(3t, t) = (6 + s, -2 + 3s)$。第二个分量给出 $t = -2 + 3s$，第一个分量给出 $3(-2 + 3s) = 6 + s$，因此得 $s = \tfrac{3}{2}$ 和 $t = \tfrac{5}{2}$。路径在 $(7.5, 2.5)$ 处相交。

(b) 不是。船1在14时30分到达交叉点，船2在13时30分到达。

（c）从船1指向船2的向量是 $(6, -2) + t(-2, 2)$。通过 @prop:line-foot 与 $\mathbf{a} = (6, -2)$、$\mathbf{d} = (-2, 2)$ 和 $\mathbf{p} = \mathbf{0}$ 的运算，最短时间是 $t_0 = (-2, 2) \cdot (-6, 2) / 8 = 16/8 = 2$。在14:00时，两船分别位于 $(6, 2)$ 和 $(8, 4)$，距离为 $\lVert (2, 2) \rVert = 2\sqrt{2} \approx 2.83$ 公里。
:::

::: hint exr:line-bisectors
将$x$轴写作$0x + 1y = 0$，并设@thm:distance-point-line的两个距离相等。方程$|u| = |v|$表示$u = v$或$u = -v$。
:::

::: solution exr:line-bisectors
一个点$(x, y)$到第一条直线的距离为$|3x + 4y - 12| / 5$，到$x$轴的距离为$|y|$。当$3x + 4y - 12 = 5y$或$3x + 4y - 12 = -5y$时，两者相等，即该点位于直线$3x - y = 12$或直线$x + 3y = 4$上。两条法线$(3, -1)$和$(1, 3)$的点积为$3 - 3 = 0$，因此这两条直线互相垂直。它们交于点$(4, 0)$，也就是两条已知直线的交点。
:::

::: hint exr:line-triangle-area
对于（b），直线$AB$的法向量为$(u_2, -u_1)$。使用@eq:distance-point-line的形式$|\mathbf{n} \cdot (\mathbf{c} - \mathbf{a})| / \lVert \mathbf{n} \rVert$。
:::

::: solution exr:line-triangle-area
（a）$\overrightarrow{AB} = (4, 1)$，所以$AB = \sqrt{17}$。直线$AB$的法线是$(1, -4)$，且$c = 1 - 4 = -3$，因此该直线是$x - 4y = -3$。点$C$到该直线的距离是$|2 - 24 + 3| / \sqrt{17} = 19 / \sqrt{17}$。面积是$\tfrac{1}{2} \sqrt{17} \cdot 19 / \sqrt{17} = \tfrac{19}{2}$。

(b) 用$\mathbf{n} = (u_2, -u_1)$，它具有$\lVert \mathbf{n} \rVert = \lVert \overrightarrow{AB} \rVert$，从$C$到的高度是$|u_2 v_1 - u_1 v_2| / \lVert \overrightarrow{AB} \rVert$。面积等于底乘以高的一半，即$\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$。对于(a)，$u = (4, 1)$和$v = (1, 5)$得到$\tfrac{1}{2}|20 - 1| = \tfrac{19}{2}$。
:::

::: hint exr:line-sides
线段$PQ$是$0 \le t \le 1$满足$\mathbf{r} = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$的部分。证明$(1 - t)g(0) + t\,g(1)$等于$g(t) = \mathbf{n} \cdot \mathbf{r} - c$。
:::

::: solution exr:line-sides
根据提示，$g(t) = \mathbf{n} \cdot \mathbf{p} - c + t\,\mathbf{n} \cdot (\mathbf{q} - \mathbf{p}) = (1 - t)g(0) + t\,g(1)$，其中 $g(0) = \mathbf{n} \cdot \mathbf{p} - c$ 和 $g(1) = \mathbf{n} \cdot \mathbf{q} - c$。两者都不为0，因为 $P$ 和 $Q$ 都不在$\ell$上。若它们同号，则对任意$0 \le t \le 1$，$g(t)$是两项之和，每一项为0或与该同号，且不会两项同时为0。因此$g(t) \ne 0$，线段与$\ell$不相交。若它们异号，则$t = g(0) / (g(0) - g(1))$在0和1之间，使$g(t) = 0$。因此线段与$\ell$相交。
:::

::: hint exr:line-perp-bisector
$PA = PB$等于$\lVert \mathbf{r} - \mathbf{a} \rVert^2 = \lVert \mathbf{r} - \mathbf{b} \rVert^2$。利用点积的规则展开两边。
:::

::: solution exr:line-perp-bisector
展开得$\mathbf{r} \cdot \mathbf{r} - 2\mathbf{a} \cdot \mathbf{r} + \mathbf{a} \cdot \mathbf{a} = \mathbf{r} \cdot \mathbf{r} - 2\mathbf{b} \cdot \mathbf{r} + \mathbf{b} \cdot \mathbf{b}$，即$2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$。由于$\mathbf{b} - \mathbf{a} \ne \mathbf{0}$，由@prop:line-normal-equation可知这是法向量为$\mathbf{b} - \mathbf{a}$的直线，因此它垂直于$AB$。中点$\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$满足该式，因为$(\mathbf{b} - \mathbf{a}) \cdot (\mathbf{a} + \mathbf{b}) = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$。取$A = (1, 2)$和$B = (5, 4)$：$2(4x + 2y) = 41 - 5$，即$2x + y = 9$。中点$(3, 3)$在该直线上。
:::

::: hint exr:bisectors-meet
利用@exr:line-perp-bisector写出边$AB$和$BC$的方程。这两条直线不平行，因此相交于点$M$。将两个方程相加，再与边$CA$的方程比较。
:::
