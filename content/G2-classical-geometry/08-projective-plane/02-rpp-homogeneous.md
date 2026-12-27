---
title: 齐次坐标
---

过原点的直线模型对任意域上的任意向量空间都适用。设$F$是一个域，$V$是$F$上的有限维向量空间。

::: definition def:rpp-projective-space (射影空间)
**射影空间**$\mathbf{P}(V)$是$V$中维数为$1$的子空间的集合。它的点就是这些子空间。它的直线是维数为$2$的子空间，一个点在某条直线上，就是它包含于其中。若$V$的维数是$n + 1$，则$\mathbf{P}(V)$的维数是$n$，且$\mathbf{P}^n(F)$是$\mathbf{P}(F^{n+1})$。
:::

::: lean def:rpp-projective-space
:::

$\mathbf{P}^2(F)$中的一个点是某个非零向量$v = (x, y, z)$的倍向量$\lambda v$的集合。我们把它记作$[x : y : z]$。这些是 A1（@def:homogeneous-coordinates）的齐次坐标，但现在是在任意域上。它们只确定到一个公共因子：$[x : y : z] = [\lambda x : \lambda y : \lambda z]$对每个$\lambda \ne 0$成立，而$[0 : 0 : 0]$不是点。实射影平面$\mathbb{RP}^2$是$\mathbf{P}^2(\mathbb{R})$，即@sec:rpp-perspective的模型。

## 作为对偶空间中的点的直线

$F^3$的维数为$2$的子空间是一个方程$ax + by + cz = 0$的解集，其中$(a, b, c) \ne 0$。两个方程给出同一个子空间，当且仅当其中一个方程是另一个的倍数。因此$\mathbf{P}^2(F)$中的一条直线也有齐次坐标$[a : b : c]$，而点$[x : y : z]$位于直线$[a : b : c]$上，当
$$ax + by + cz = 0.$$
这个条件是对称的：$\mathbf{P}^2(F)$中的直线构成第二个射影平面，即$F^3$的对偶中的点。@sec:rpp-duality回到这种对称性。

A1（@def:cross-product）的叉积在每个域上都由相同的公式定义。它在@prop:cross-rules中的规则是多项式恒等式，所以在每个域上都成立。特别地，$u \cdot (u \times v) = v \cdot (u \times v) = 0$，并且$u \times v = 0$当且仅当$u$和$v$线性相关。第二个事实在每个域上都成立。若$u \ne 0$，比如$u_1 \ne 0$，且$u \times v = 0$，则由三个方程$u_i v_j = u_j v_i$得到$v = (v_1 / u_1) u$。

::: theorem thm:rpp-join-meet (连线与交点) {lean="none: this library has not stated it yet"}
设$P = [u]$和$Q = [v]$是$\mathbf{P}^2(F)$上的两个不同点。过$P$和$Q$的直线是$[u \times v]$。同样地，两条不同直线$[l]$和$[m]$的公共点是$[l \times m]$。
:::

::: proof
由于$P \ne Q$，向量$u$和$v$线性无关，所以$u \times v \ne 0$。它垂直于$u$和$v$，所以直线$[u \times v]$包含$P$和$Q$。由$u$和$v$张成的子空间维数为$2$，所以它是唯一一条经过$P$和$Q$的直线。第二个结论是把角色互换后的同样计算：$[l \times m]$在两条直线上，而$F^3$中两个不同的$2$维子空间恰好交于一个$1$维子空间。
:::

::: example ex:rpp-join-meet (一次连线与一次求交)
经过$[1 : 0 : 1]$和$[0 : 1 : 1]$的直线是$[1 : 0 : 1] \times [0 : 1 : 1] = [-1 : -1 : 1]$，即直线$x + y = z$。在坐标图$z = 1$中，它是$x + y = 1$。直线$y = 0$和$y = z$，也就是$[0 : 1 : 0]$和$[0 : 1 : -1]$，交于$[0 : 1 : 0] \times [0 : 1 : -1] = [-1 : 0 : 0] = [1 : 0 : 0]$。这两条直线在坐标图中是平行的，它们交于水平线的无穷远点。
:::

::: theorem thm:rpp-collinear-det (共线点) {lean="none: this library has not stated it yet"}
$\mathbf{P}^2(F)$中的三个点$[u]$、$[v]$、$[w]$共线，当且仅当以$u$、$v$、$w$为行的行列式等于$0$。对偶地，三条直线$[l]$、$[m]$、$[n]$共点，当且仅当以$l$、$m$、$n$为行的行列式等于$0$。
:::

::: proof
行列式等于$0$当且仅当$u$、$v$、$w$线性相关，即它们位于一个维数为$2$的子空间中。这样的子空间是一条包含这三个点的直线。第二个结论是对偶平面中的第一个结论。
:::

当$u$和$v$相互独立时，行列式等于三重积$(u \times v) \cdot w$，如@prop:triple-product所示。因此该判据说明$w$位于直线$u \times v$上。

## 仿射坐标图

满足$z \ne 0$的点$[x : y : z]$有唯一一个满足$z = 1$的代表元。它们构成$F^2$的一个副本，其余的点构成直线$z = 0$。

::: definition def:rpp-affine-chart (仿射坐标图)
**仿射坐标图** $z \ne 0$ 为 $\mathbf{P}^2(F)$ 的映射 $F^2 \to \mathbf{P}^2(F)$，$(x, y) \mapsto [x : y : 1]$。其像为去掉直线 $z = 0$ 的部分，该直线是该坐标图中的无穷线。坐标图 $x \ne 0$ 和 $y \ne 0$ 定义方式相同。
:::

::: lean def:rpp-affine-chart
:::

坐标图把$F^2$中的直线$ax + by + c = 0$映到直线$[a : b : c]$，这条直线在无穷远处多了一个点$[b : -a : 0]$。$F^2$中的平行线具有成比例的$(a, b)$，所以它们共有这个点。因此平面$\mathbf{P}^2(F)$是$F^2$从@def:rpp-point-at-infinity扩充得到的扩充平面。三个坐标图覆盖$\mathbf{P}^2(F)$，因为每个点至少有一个非零坐标，所以$\mathbf{P}^2(F)$中的点没有特殊的。

::: example ex:rpp-chart-change (两个坐标图中的圆锥曲线)
在坐标图$z \ne 0$中，双曲线$xy = 1$的齐次方程是$xy = z^2$。它与直线$z = 0$在$xy = 0$处相交，交点为$[1 : 0 : 0]$和$[0 : 1 : 0]$。这些是它两条渐近线的无穷远点。在坐标图$x \ne 0$中，用$x = 1$，同一条曲线是$y = z^2$，是一条经过点$(y, z) = (0, 0)$的抛物线。
:::

::: check chk:rpp-homogeneous
1. 求$\mathbf{P}^2(\mathbb{Q})$中经过$[1 : 2 : 3]$和$[1 : 1 : 1]$的直线。
2. 点$[1 : 0 : 1]$、$[2 : 1 : 3]$和$[0 : 1 : 1]$共线吗？
3. 在坐标图$z \ne 0$中，求直线$2x - 3y + 5 = 0$的无穷远点。
:::
