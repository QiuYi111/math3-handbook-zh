---
title: 答案与解法
---

## 自我检测

::: answer chk:three-axes
1. 盒子的边长沿$x$轴为2，沿$y$轴为5，沿$z$轴为1。其顶点$(0, 5, 0)$位于$y$轴上。
2. $\sqrt{4 + 9 + 36} = 7$。差是$(2, 4, 4)$，所以距离是$\sqrt{4 + 16 + 16} = 6$。
3. 是的。按照通常的命名，新的坐标轴依次是旧的$z$轴、$x$轴和$y$轴。这是原来的顺序循环轮换得到的，所以右手定则给出相同的结果。
:::

::: answer chk:dot-product-in-space
1. $2 - 4 + 3 = 1$这不是 0，所以这些向量不垂直。
2. $3 + k - 2 = 0$，所以 $k = -1$。
3. $\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$，所以 $\theta = 60^\circ$。
:::

::: answer chk:lines-in-space
1. 方向是$(3, 1, -1) - (1, 0, 2) = (2, 1, -3)$，所以$\mathbf{r} = (1, 0, 2) + t(2, 1, -3)$。是的：$t = 3$得出$(7, 3, -7)$。
2. 平行且不同。方向平行，因为$(-2, -4, -6) = -2(1, 2, 3)$。点$(1, 0, 0)$不在第一条直线上，因为$x = 1$需要$t = 1$，然后$y = 2$。
3. 例如，从$(1, 0, 1)$到$(1, 1, 1)$的边，以及从$(0, 0, 0)$到$(0, 0, 1)$的边。第一条边满足$x = 1$，第二条边满足$x = 0$，因此它们不相交。它们的方向$\mathbf{e}_2$和$\mathbf{e}_3$不平行。
:::

::: answer chk:planes
1. $2(x - 1) + 0(y - 2) - (z - 3) = 0$，即 $2x - z = -1$。
2. 在$(8, 0, 0)$、$(0, 4, 0)$和$(0, 0, 2)$处。
3. $|0 - 9| / \sqrt{4 + 1 + 4} = 9/3 = 3$.
4. 不。在直线上，对每个$t$都有$x - 2y + z = (1 + t) - 2t + t = 1$，而$1 \ne 5$。这条直线与平面平行，因为$(1, -2, 1) \cdot (1, 1, 1) = 0$。
:::

## 练习题

::: solution exr:space-plot-points
顶点是$(0, 0, 0)$、$(3, 0, 0)$、$(0, 1, 0)$、$(0, 0, 2)$、$(3, 1, 0)$、$(3, 0, 2)$、$(0, 1, 2)$和$(3, 1, 2)$。每个坐标要么是0，要么是$P$的相应坐标。位于坐标轴上的顶点是$O$、$(3, 0, 0)$、$(0, 1, 0)$和$(0, 0, 2)$。
:::

::: solution exr:space-lengths
（a）$\sqrt{4 + 9 + 36} = 7$和$\sqrt{1 + 16 + 64} = 9$。

（b）$\overrightarrow{AB} = (2, -3, 6)$，所以 $AB = 7$。

(c) $\tfrac{1}{7}(2, 3, 6) = (\tfrac{2}{7}, \tfrac{3}{7}, \tfrac{6}{7})$.
:::

::: solution exr:space-dot
$\mathbf{u} \cdot \mathbf{v} = 2 + 2 - 4 = 0$、$\mathbf{u} \cdot \mathbf{w} = 2 - 4 + 2 = 0$和$\mathbf{v} \cdot \mathbf{w} = 4 - 2 - 2 = 0$。每个向量的长度为$\sqrt{1 + 4 + 4} = 3$。
:::

::: solution exr:space-line-eq
$\overrightarrow{AB} = (2, 3, 2)$，所以$\mathbf{r} = (2, 0, -1) + t(2, 3, 2)$，即$x = 2 + 2t$，$y = 3t$和$z = -1 + 2t$。$t = 3$得到$(8, 9, 5)$，因此这个点在直线上。当$t = \tfrac{1}{2}$时，直线与$z = 0$相交，交点为$(3, \tfrac{3}{2}, 0)$。
:::

::: solution exr:space-plane-read
法向量是$(3, -1, 2)$。对$(2, 2, 1)$：$6 - 2 + 2 = 6$。平面与坐标轴的交点分别是$(2, 0, 0)$、$(0, -6, 0)$和$(0, 0, 3)$。
:::

::: solution exr:space-right-handed
（a）右手系。顺序$y$、$z$、$x$是顺序$x$、$y$、$z$循环轮换得到的，手定则也随之轮换。你可以用手验证：将手指从旧的$y$轴弯向旧的$z$轴，拇指指向旧的$x$轴方向。

（b）左手系。这是@fig:space-axes（b）所示的坐标系。

（c）左手系。从$\mathbf{e}_1$到$\mathbf{e}_2$的转向相同，但右手的拇指朝上，而新的$z$轴朝下。
:::

::: solution exr:space-face-diagonals
$\overrightarrow{VA} = (0, -1, -1)$和$\overrightarrow{VB} = (-1, 0, -1)$。它们的点积是1，且每个向量的长度是$\sqrt{2}$。所以$\cos\theta = \tfrac{1}{2}$和$\theta = 60^\circ$。不用向量：$VA$、$VB$和$AB$都是面的对角线，长度都是$\sqrt{2}$。因此三角形$AVB$是等边三角形，每个角都是$60^\circ$。
:::

::: solution exr:space-lines-classify
（a）它们相交。由$1 + t = 2 + s$和$2 = 3 - s$得到$s = 1$和$t = 2$。然后第三个方程$t = 2s$也成立。交点是$(3, 2, 2)$。

（b）平行且不同。$(-4, 2, -2) = -2(2, -1, 1)$，且$(0, 1, 0)$不在第一条直线上：$x = 0$需要$t = -\tfrac{1}{2}$，然后$y = \tfrac{1}{2}$。

（c）异面直线。方向$(1, 2, 0)$和$(0, 1, 1)$不平行。方程$t = 1$、$2t = s$和$1 = s$给出$s = 2$和$s = 1$，这是不可能的。因此两条直线不相交。
:::

::: solution exr:space-distance-plane-compute
由@thm:space-distance-plane可知，距离为$|2 - 2 + 6 - 1| / 3 = 5/3$。最近点是$F = P - \tfrac{5}{9}(2, -1, 2) = (-\tfrac{1}{9}, \tfrac{23}{9}, \tfrac{17}{9})$。验证：$-\tfrac{2}{9} - \tfrac{23}{9} + \tfrac{34}{9} = 1$。
:::

::: solution exr:space-line-plane-parallel
在$\ell$上，对每个$t$都有$x + y + z = (1 + t) + 2 + (3 - t) = 6$。因此，$\ell$上的每个点都在平面$x + y + z = 6$上，而$\ell$上没有点在$x + y + z = 0$上。对于第三个平面，$(1 + t) + 4 + 3(3 - t) = 14 - 2t = 8$给出$t = 3$，交点是$(4, 2, 0)$。
:::

::: solution exr:space-direction-cosines
（a）$\lVert \mathbf{v} \rVert = 3$，所以$\cos\alpha = \tfrac{1}{3}$，$\cos\beta = \tfrac{2}{3}$和$\cos\gamma = \tfrac{2}{3}$。这些角大约是$70.5^\circ$、$48.2^\circ$和$48.2^\circ$。

（b）对于$\mathbf{v} = (x, y, z)$，有$\cos\alpha = \mathbf{v} \cdot \mathbf{e}_1 / \lVert \mathbf{v} \rVert = x / \lVert \mathbf{v} \rVert$；同样，对于$y$和$z$也是如此。所以平方和是$(x^2 + y^2 + z^2) / \lVert \mathbf{v} \rVert^2 = 1$。
:::

::: solution exr:space-sphere
$(x - 1)^2 + (y + 2)^2 + (z - 2)^2 = 9$。对于原点，$1 + 4 + 4 = 9$。在$z$轴上，$x = y = 0$，所以$(z - 2)^2 = 4$，从而$z = 0$或$z = 4$。这些点是$(0, 0, 0)$和$(0, 0, 4)$。
:::

::: solution exr:space-shadow
（a）$\operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (\mathbf{v} \cdot \mathbf{e}_3)\mathbf{e}_3 = (0, 0, z)$，因为$\mathbf{e}_3 \cdot \mathbf{e}_3 = 1$。所以$\mathbf{v} - \operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (x, y, 0) = \mathbf{s}$，且$\mathbf{s} \cdot \mathbf{e}_3 = 0$。

（b）用 $\mathbf{n} = (1, 1, 1)$：$\operatorname{proj}_{\mathbf{n}} \mathbf{v} = \tfrac{6}{3}(1, 1, 1) = (2, 2, 2)$，所以影子是 $(-1, 0, 1)$。它位于平面内，因为 $-1 + 0 + 1 = 0$。
:::

::: solution exr:space-reflect-plane
过$P$且沿法向量$(2, -1, -2)$的直线是$\mathbf{r} = (1, 1, 3) + t(2, -1, -2)$。它与平面相交于$2(1 + 2t) - (1 - t) - 2(3 - 2t) = -5 + 9t = 4$，所以$t = 1$，交点是中点$(3, 0, 1)$。镜像点满足$t = 2$：$P' = (5, -1, -1)$。
:::

::: hint exr:space-cube-diagonals-angle
使用单位立方体。两条经过其中心的长对角线分别沿$(1, 1, 1)$和$(-1, 1, 1)$。
:::

::: solution exr:space-cube-diagonals-angle
四条长对角线分别沿$(1, 1, 1)$、$(-1, 1, 1)$、$(1, -1, 1)$和$(1, 1, -1)$方向。每条长度都是$\sqrt{3}$。两条不同对角线的点积是$1 + 1 - 1 = 1$或$-1$，因为它们恰好在一个或两个分量上符号相反。因此两条直线之间的夹角满足$\cos\theta = \tfrac{1}{3}$，即$\theta \approx 70.5^\circ$。当点积是$-1$时，两个向量之间的夹角是$180^\circ - 70.5^\circ$，而两条直线之间的夹角仍是$70.5^\circ$。
:::

::: hint exr:space-plane-normal
$\overrightarrow{AB} = (1, 1, 0)$ 和 $\overrightarrow{AC} = (0, 2, 2)$。写出 $\mathbf{n} = (a, b, c)$，并选择 $a = 1$。
:::

::: solution exr:space-plane-normal
方程是 $a + b = 0$ 和 $2b + 2c = 0$。由 $a = 1$ 得到 $b = -1$ 和 $c = 1$，所以 $\mathbf{n} = (1, -1, 1)$。然后 $c = \mathbf{n} \cdot \mathbf{a} = 1 + 1 = 2$，平面是 $x - y + z = 2$。检验：$A$ 得到 $1 - 0 + 1 = 2$，$B$ 得到 $2 - 1 + 1 = 2$，$C$ 得到 $1 - 2 + 3 = 2$。
:::

::: hint exr:space-line-foot
如同@prop:line-foot，$F = \mathbf{a} + t_0\mathbf{d}$结合$t_0 = \overrightarrow{AP} \cdot \mathbf{d} / (\mathbf{d} \cdot \mathbf{d})$。第二部分使用@pit:space-many-perpendicular。
:::

::: solution exr:space-line-foot
$\overrightarrow{AP} = (4, 0, 1)$和$\mathbf{d} = (1, 1, 2)$，所以$t_0 = 6/6 = 1$和$F = (2, 2, 2)$。验证：$\overrightarrow{FP} = (3, -1, -1)$和$\overrightarrow{FP} \cdot \mathbf{d} = 3 - 1 - 2 = 0$。距离是$\lVert \overrightarrow{FP} \rVert = \sqrt{11}$。@thm:distance-point-line的公式用到平面内直线的一个法向量。在空间中，一条直线有许多垂直方向，因此不存在唯一的法向量。求垂足$F$只用方向$\mathbf{d}$和点积，这在空间中也适用。
:::

::: hint exr:space-two-planes-angle
法向量是$(1, 1, 0)$和$(0, 1, 1)$。交线的方向同时与两个法向量垂直。
:::

::: solution exr:space-two-planes-angle
$\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$，所以$\theta = 60^\circ$。这条直线位于第一个平面内，所以由@prop:space-plane-equation可知，它的方向$\mathbf{d}$垂直于第一个法向量。同理，$\mathbf{d}$垂直于第二个法向量。令$d_1 = 1$，解$d_1 + d_2 = 0$和$d_2 + d_3 = 0$：$\mathbf{d} = (1, -1, 1)$。验证：点$(3, 0, 5)$在两个平面上，而且对每个$t$，点$(3, 0, 5) + t(1, -1, 1)$也在两个平面上。
:::

::: hint exr:space-skew-distance
写出$\overrightarrow{PQ} = (1 - s, t - s, -s)$，并将其与$(1, 1, 1)$及与$(0, 1, 0)$的点积设为0。对于最短距离，将任意$\overrightarrow{P'Q'}$表示为$\overrightarrow{P'P} + \overrightarrow{PQ} + \overrightarrow{QQ'}$，并使用勾股定理。
:::
