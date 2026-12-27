---
title: 大圆与距离
---

单位球是长度为$1$的向量组成的集合$S^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = 1 \}$。其点是我们几何中的点，其直线来自通过$0$的平面。

## 大圆

一个通过$0$的平面将球截得一个半径为$1$的圆。

::: definition def:sph-great-circle (大圆)
**大圆**是$S^2$与一个通过$0$的平面的交线。对于单位向量$n$，以$n$为极点的大圆是集合$C_n = \{ x \in S^2 : \langle n, x \rangle = 0 \}$。
:::

::: lean def:sph-great-circle
:::

向量$n$和$-n$对应同一个大圆，因此每个大圆有两个极点。赤道是极点为$(0, 0, \pm 1)$的大圆，经线是通过这两个极点的大圆。其他纬线不是大圆。

::: definition def:sph-antipodal (对径点)
$x$和$-x$是$S^2$的**对径点**。$-x$是$x$的对径点，映射$x \mapsto -x$是对径映射。
:::

::: lean def:sph-antipodal
:::

如果$x$位于一个大圆上，则$-x$也位于该大圆上，因为$\langle n, -x \rangle = -\langle n, x \rangle$。因此，每个大圆都是对径点对的并集。

::: proposition prop:sph-great-circles-meet (大圆与点) {lean="none: this library has not stated it yet"}
1. 两个不同的恰好相交于两个点，且这两个点互为对径点。
2. $S^2$上满足$y \ne \pm x$的两个点$x$和$y$恰好位于一个大圆上。它的极点是$(x \times y) / |x \times y|$。
3. 两个对径点位于无穷多个大圆上。
:::

::: proof
（1）设极点为$n$和$m$，其中$m \ne \pm n$。两个平面不同，因此它们相交于一条过$0$的直线。叉积$n \times m$垂直于$n$和$m$，且不为$0$，因此它张成这条直线。该直线与球面相交于两点$\pm u$，且满足$u = (n \times m) / |n \times m|$。

(2) 向量$x$和$y$线性无关，因此它们恰好张成通过$0$的一个平面。向量$x \times y$与该平面正交，且不为$0$。

(3) 每个包含由$x$张成的直线的平面都包含$x$和$-x$，且这样的平面有无穷多个。
:::

由第（1）部分可知，任意两条直线都会相交，因此不存在平行线。第（3）部分表明，@def:hax-incidence-geometry中的关联公理I1在球面上不成立。我们在@sec:sph-elliptic中修正这一点。@fig:sph-great-circles展示了第（1）和（2）部分。

::: figure fig:sph-great-circles {fig=g2-sph-great-circles width=1}
(a) 以$n$和$m$为极的大圆相交于$u$及其对径点$-u$，后者被球挡住了。(b) $x$与$y$的距离，就是它们在球心$0$处所张的角$d$。
:::

## 球面距离

::: definition def:sph-distance (球面距离)
两个点$x$和$y$在$S^2$上的**球面距离**是$d(x, y) = \arccos \langle x, y \rangle$，它是$[0, \pi]$中的一个数。
:::

::: lean def:sph-distance
:::

当且仅当 $x = y$ 时，距离为 $0$，并且当且仅当 $y = -x$ 时，它为 $\pi$。它也是一个长度。设 $y \ne \pm x$，并设 $u$ 为沿 $y - \langle x, y \rangle x$ 方向的单位向量，$y$ 中与 $x$ 正交的部分。由 $d = d(x, y)$ 我们得到 $y = \cos d \, x + \sin d \, u$。曲线

$$\gamma(t) = \cos t \, x + \sin t \, u, \quad 0 \le t \le d,$$

沿经过$x$和$y$的大圆从$x$走到$y$。它的速度是$|\gamma'(t)| = |-\sin t \, x + \cos t \, u| = 1$，因此长度是$d$。$\gamma$的像是该大圆上从$x$到$y$的较短弧$xy$。在地球上，半径为$6371$公里时，以公里计的距离是$6371 \, d(x, y)$。

## 三角不等式

::: theorem thm:sph-triangle-inequality (三角不等式)
对于$S^2$上的任意三个点$x$、$y$、$z$，
$$d(x, z) \le d(x, y) + d(y, z).$$
当$d(x, y) + d(y, z) \le \pi$时，等号成立当且仅当$y$位于弧$xz$上。
:::

::: proof
设$a = d(x, y)$和$b = d(y, z)$。如果$a + b \ge \pi$，则由$d(x, z) \le \pi$可知不等式成立。如果$a = 0$或$b = 0$，则等号成立。因此设$0 < a$，$0 < b$和$a + b < \pi$。如上，写出
$$x = \cos a \, y + \sin a \, u, \qquad z = \cos b \, y + \sin b \, v,$$
，其中单位向量$u$和$v$都与$y$正交。则
$$\langle x, z \rangle = \cos a \cos b + \sin a \sin b \, \langle u, v \rangle \ge \cos a \cos b - \sin a \sin b = \cos(a + b),$$
因为$\langle u, v \rangle \ge -1$且$\sin a \sin b > 0$。函数 arccos 在$[-1, 1]$上递减，所以$d(x, z) \le a + b$。

等号成立当且仅当 $\langle u, v \rangle = -1$，即当 $v = -u$时。则 $x$、$y$ 和 $z$ 位于通过 $y$ 的大圆上，该大圆在 $y$ 和 $u$ 所在的平面内。点 $x$ 在 $y$ 的一侧，角度为 $a$，而点 $z$ 在另一侧，角度为 $b$，因此 $y$ 位于弧 $xz$ 上。
:::

::: lean thm:sph-triangle-inequality
:::

所以$(S^2, d)$是一个度量空间，大圆弧是其中的最短路径。它们相当于平面中的线段。

::: check chk:sph-great-circles
1. 分别对$x = (1, 0, 0)$和$y = (1, 1, 0)/\sqrt{2}$，以及$x = (0, 0, 1)$和$y = (0, 0, -1)$计算$d(x, y)$。
2. 求经过$(1, 0, 0)$和$(0, 0, 1)$的大圆的一个极点。这个圆上坐标$0$的值是多少？
3. 大圆$x_3 = 0$和$x_1 = 0$在哪里相交？
:::
