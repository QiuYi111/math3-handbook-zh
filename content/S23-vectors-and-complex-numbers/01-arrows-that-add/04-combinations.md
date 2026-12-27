---
title: 两个向量之和
---

在带街道网格的城市地图上，你可以用两种走法到达每一个路口：向东走若干格、向北走若干格。有些步子会往回走，即向西或向南，这些算作负的。两个不平行的向量在整个平面上起着相同的作用。用这样两个向量的和与倍数，你可以到达每一个点，而且到达每个点的方式恰好只有一种。

## 两个方向，覆盖所有向量

和$a\mathbf{u} + b\mathbf{v}$是$\mathbf{u}$与$\mathbf{v}$的线性组合，其中$a$和$b$是实数。@fig:combination-grid画出了由$\mathbf{u}$和$\mathbf{v}$的倍数构成的斜网格，以及网格上的向量$\mathbf{w} = 2\mathbf{u} + 1.5\mathbf{v}$。

::: figure fig:combination-grid {fig=s23-combination-grid width=0.65}
两个不平行的向量$\mathbf{u}$和$\mathbf{v}$张成一个斜网格。向量$\mathbf{w} = 2\mathbf{u} + 1.5\,\mathbf{v}$是以$2\mathbf{u}$和$1.5\,\mathbf{v}$为邻边的平行四边形的对角线。
:::

::: theorem thm:two-directions (两个方向就够了)
设$\mathbf{u}$和$\mathbf{v}$是非零向量，且不平行。对任意向量$\mathbf{w}$，都存在实数$a$和$b$，使得
$$ \mathbf{w} = a\mathbf{u} + b\mathbf{v}, $$ {#eq:two-directions}
这两个数是唯一的。
:::

::: proof
计划：要找出$a$和$b$，我们从对角线出发，逆向作@fig:combination-grid的平行四边形。为证明唯一性，我们说明两组不同的数会使$\mathbf{u}$和$\mathbf{v}$平行。

从同一点$O$画出三个向量：$\mathbf{u} = \overrightarrow{OU}$、$\mathbf{v} = \overrightarrow{OV}$和$\mathbf{w} = \overrightarrow{OW}$。设$\ell$是直线$OU$，$m$是直线$OV$。这两条直线不平行，因为$\mathbf{u}$和$\mathbf{v}$不平行。因此，过点$W$且平行于$m$的直线与$\ell$恰好交于一点$P$。由于$P$在$\ell$上，@prop:collinear-points给出一个数$a$，使$\overrightarrow{OP} = a\mathbf{u}$成立。从$P$到$W$的箭头落在一条平行于$m$的直线上，所以从$O$到该箭头的箭头落在$m$上，于是@prop:collinear-points给出一个数$b$，使$\overrightarrow{PW} = b\mathbf{v}$成立（若$P = W$，则$b = 0$）。根据三角形法则，$\mathbf{w} = \overrightarrow{OP} + \overrightarrow{PW} = a\mathbf{u} + b\mathbf{v}$。

现在假设还有$\mathbf{w} = a'\mathbf{u} + b'\mathbf{v}$。把两个等式相减：$(a - a')\mathbf{u} = (b' - b)\mathbf{v}$。如果$a \ne a'$，那么$\mathbf{u} = \frac{b' - b}{a - a'}\mathbf{v}$，于是$\mathbf{u}$与$\mathbf{v}$平行（或等于零），但事实并非如此。所以$a = a'$。于是$(b' - b)\mathbf{v} = \mathbf{0}$，它的长度$|b' - b| \, \lVert \mathbf{v} \rVert$等于$0$；又因为$\lVert \mathbf{v} \rVert > 0$，所以$b = b'$。
:::

::: lean thm:two-directions
:::

$a$和$b$就是$\mathbf{w}$在斜网格上的坐标。在下一章里，这两个向量分别是一步向东和一步向北，这两个数就成为$\mathbf{w}$的分量。

唯一性给出了一个我们常用的方法：如果对两个不平行的向量$\mathbf{u}$和$\mathbf{v}$有$a\mathbf{u} + b\mathbf{v} = c\mathbf{u} + d\mathbf{v}$，那么$a = c$且$b = d$。就像比较两个多项式的系数一样，比较$\mathbf{u}$前面的数和$\mathbf{v}$前面的数。

::: example ex:parallelogram-midpoint
设$OACB$是平行四边形，其中$\overrightarrow{OA} = \mathbf{u}$，$\overrightarrow{OB} = \mathbf{v}$，设$M$是$AC$的中点。那么$\overrightarrow{AC} = \overrightarrow{OB} = \mathbf{v}$，$\overrightarrow{AM} = \tfrac{1}{2}\mathbf{v}$，所以
$$ \overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM} = \mathbf{u} + \tfrac{1}{2}\mathbf{v}. $$
同样地，$\overrightarrow{BM} = \overrightarrow{BO} + \overrightarrow{OM} = -\mathbf{v} + \mathbf{u} + \tfrac{1}{2}\mathbf{v} = \mathbf{u} - \tfrac{1}{2}\mathbf{v}$。
:::

::: pitfall pit:parallel-directions-fail (两个平行的方向还不够)
@thm:two-directions要求$\mathbf{u}$和$\mathbf{v}$不平行。如果$\mathbf{v} = 2\mathbf{u}$，那么每个组合$a\mathbf{u} + b\mathbf{v} = (a + 2b)\mathbf{u}$都落在同一条直线上，而这条直线外的向量根本无法表示成组合。这条直线上的向量可以有很多种表示方式：$2\mathbf{u} = 2\mathbf{u} + 0\mathbf{v} = 0\mathbf{u} + 1\mathbf{v}$。在比较数之前，先检查两个方向是否不平行。
:::

## 中点与三角形的中心

选一个点$O$作为固定起点。这样每个点$A$都有一条从$O$出发的箭头，即向量$\overrightarrow{OA}$，我们就可以用这些箭头来计算点的位置。

::: proposition prop:midpoint-vector (中点)
设$A$和$B$为两点，中点为$M$，设$O$为任意一点。则
$$ \overrightarrow{OM} = \tfrac{1}{2}\left(\overrightarrow{OA} + \overrightarrow{OB}\right). $$ {#eq:midpoint}
:::

::: proof
因为$M$是中点，所以$\overrightarrow{AM} = \overrightarrow{MB}$，因此$\overrightarrow{BM} = -\overrightarrow{AM}$。由三角形法则，$\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM}$，$\overrightarrow{OM} = \overrightarrow{OB} + \overrightarrow{BM} = \overrightarrow{OB} - \overrightarrow{AM}$。把两个等式相加：$2\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{OB}$。两边同乘$\tfrac{1}{2}$。
:::

::: lean prop:midpoint-vector
:::

在图中，@eq:midpoint说明$\overrightarrow{OM}$是由$\overrightarrow{OA}$和$\overrightarrow{OB}$张成的平行四边形的对角线$\overrightarrow{OC}$的一半，因为平行四边形的对角线互相平分（@fig:midpoint）。

::: figure fig:midpoint {fig=s23-midpoint width=0.5}
从$O$到$AB$的中点$M$的箭头，是平行四边形$OACB$的对角线$\overrightarrow{OC} = \overrightarrow{OA} + \overrightarrow{OB}$的一半。
:::

三角形的[中线]{.idx}连接一个顶点和对边的中点。你可能在几何中见过，三条中线交于一点。用向量来证明，只需很短的几步计算（@fig:centroid）。

::: theorem thm:medians-meet (中线相交)
设$ABC$是三角形，$M_A$、$M_B$和$M_C$分别是$BC$、$CA$和$AB$的中点。设$O$是任意一点，设$G$是满足下式的点：
$$ \overrightarrow{OG} = \tfrac{1}{3}\left(\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC}\right). $$ {#eq:centroid}
那么$\overrightarrow{AG} = \tfrac{2}{3}\overrightarrow{AM_A}$，$\overrightarrow{BG} = \tfrac{2}{3}\overrightarrow{BM_B}$，$\overrightarrow{CG} = \tfrac{2}{3}\overrightarrow{CM_C}$。所以三条中线都经过$G$，并且$G$在从每个顶点到对边中点的三分之二处。
:::

::: proof
写出$\mathbf{a} = \overrightarrow{OA}$，$\mathbf{b} = \overrightarrow{OB}$，$\mathbf{c} = \overrightarrow{OC}$。由@eq:midpoint，$\overrightarrow{OM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$。由@eq:difference，
$$ \overrightarrow{AM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}, \qquad \overrightarrow{AG} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}) - \mathbf{a} = \tfrac{1}{3}(\mathbf{b} + \mathbf{c}) - \tfrac{2}{3}\mathbf{a}. $$
最后一个向量是$\tfrac{2}{3}\left(\tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}\right) = \tfrac{2}{3}\overrightarrow{AM_A}$。由@prop:collinear-points，$G$在直线$AM_A$上，位于从$A$到对边中点的三分之二处。把字母$A$、$B$、$C$互换时，公式@eq:centroid不变，所以同样的计算也适用于$B$和$C$。
:::

::: lean thm:medians-meet
:::

::: figure fig:centroid {fig=s23-centroid width=0.55}
三角形的三条中线交于一点$G$。在每条中线上，$G$都在从顶点到对边中点的三分之二处。
:::

@fig:centroid中的点$G$叫做三角形的[重心]{.idx}。从硬纸板上剪下的三角形，在$G$处用针一顶就能平衡。证明还说明了另一件事：点$G$与$O$的选取无关。它在中线$AM_A$的三分之二处，而这个说法并没有提到$O$。

## 那艘抵达对岸的船

现在我们可以回答开头提出的问题了。船在静水中的速度是每小时4公里，河水流速是每小时3公里。船应当朝哪个方向行驶，才能到达正对岸的$P$点？

::: example ex:river-heading
设$\mathbf{c}$是一小时内水流的位移，即顺流3公里。设$\mathbf{h}$是船在静水中一小时内的位移，方向为船头所指的方向，所以$\lVert \mathbf{h} \rVert = 4$。实际上船移动了$\mathbf{h} + \mathbf{c}$，而它必须正对河岸。所以$\mathbf{h} + \mathbf{c}$垂直于$\mathbf{c}$，三个箭头$\mathbf{h}$、$\mathbf{c}$和$\mathbf{h} + \mathbf{c}$首尾相接，构成一个以$\mathbf{h}$为斜边的直角三角形（@fig:river-upstream）。根据勾股定理，
$$ \lVert \mathbf{h} + \mathbf{c} \rVert = \sqrt{4^2 - 3^2} = \sqrt{7} \approx 2.65. $$
$\mathbf{h}$与上游河岸之间的夹角$\theta$满足$\cos\theta = \tfrac{3}{4}$，所以$\theta \approx 41.4^\circ$。船必须以与河岸约成$41^\circ$的角度向上游行驶。这样它过河的速度约为2.65 km/h，比@ex:boat-speed中的5 km/h慢，但它会到达正对岸的$P$。
:::

::: figure fig:river-upstream {fig=s23-river-upstream width=0.6}
要到达正对岸，船应当朝上游行驶。航向$\mathbf{h}$与水流$\mathbf{c}$相加，得到正对河岸的位移$\mathbf{h} + \mathbf{c}$，长度为$\sqrt{7}$。
:::

如果水流比船快，那么无论朝哪个方向都不行：$\lVert \mathbf{c} \rVert > \lVert \mathbf{h} \rVert$意味着不存在以$\mathbf{h}$为斜边、以$\mathbf{c}$为直角边的直角三角形。@exr:swimmer-drift问的是，这时最好的航向是什么。

::: check chk:combinations
1. 在@fig:combination-grid中，把从$\mathbf{u}$终点到$\mathbf{w}$终点的向量表示成$\mathbf{u}$和$\mathbf{v}$的线性组合。
2. 向量$\mathbf{u}$和$\mathbf{v}$不平行且$(a - 1)\mathbf{u} + 2\mathbf{v} = 3\mathbf{u} + b\mathbf{v}$。求$a$和$b$。
3. 设$A$、$B$和$C$各有从$O$出发的箭头$\mathbf{a}$、$\mathbf{b}$和$\mathbf{c}$。求$BC$的中点$M$对应的$\overrightarrow{OM}$。
4. 一只船在静水中速度为 5 km/h，河水速度为 3 km/h。要使船到达出发点的正对岸，船应以什么速度过河？
:::
