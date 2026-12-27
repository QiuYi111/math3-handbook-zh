---
title: 叶状结构
---

弗罗贝尼乌斯定理给出了每个点附近的积分流形。以$0$为中心的球面展示了把这些球面粘合起来时的情形。每个球面都是平面$p^\perp$的积分流形，无法再扩大，并且这些球面互不重叠地填满$\mathbb{R}^3 \setminus \{0\}$。@fig:frb-spheres画出了它们。本节研究这类流形的分解。

::: figure fig:frb-spheres {fig=g4-frb-spheres width=1.0}
$\mathbb{R}^3 \setminus \{0\}$用球面作成的叶状结构。（a）三个以$0$为中心的球面，切开后，在中球上的点处画出平面$p^\perp$。（b）以经度$u$、纬度$v$和半径$r$为坐标的平坦坐标图：它把三个球面的一部分变成三个平行的平面。
:::

## 叶子

::: definition def:frb-foliation (叶状结构) {lean="none: this library has no foliations yet"}
$M$的一个$k$维**叶状结构**是一族互不相交、连通、非空的$k$维浸入子流形，称为**叶状结构的叶**，它们的并是$M$，并具有以下性质：对于$M$的每一点，存在坐标图$(U, (x^i))$，使每个叶与$U$的交是若干片$x^{k+1} = c^{k+1}, \dots, x^n = c^n$的并为。
:::

叶的切平面构成一个分布。该定义中的坐标图对它而言是平坦的，因此由@thm:frb-frobenius可知它是可积的。其逆命题需要最大的积分流形。

::: definition def:frb-leaf (分布的叶) {lean="none: this library has no leaves of distributions yet"}
设$\mathcal{D}$是定义在$M$上的分布。$\mathcal{D}$的一个叶是$\mathcal{D}$的一个连通积分流形，它包含所有与之相交的$\mathcal{D}$的连通积分流形。
:::

::: theorem thm:frb-global-frobenius (整体弗罗贝尼乌斯定理) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
设$\mathcal{D}$是$M$上的秩为$k$的对合分布。通过$M$中每一点恰好有一个$\mathcal{D}$的叶。这些叶是$M$的一个$k$维叶状结构的叶，其切平面为$\mathcal{D}$。每个叶与每个平坦坐标图至多相交于可数个片。
:::

我们不加证明地陈述此定理；参见@lee2013，定理19.21。经过$p$的叶是由与$\mathcal{D}$相切的分段光滑曲线连接到$p$的所有点组成的集合。任务在于利用平坦坐标图，给这个集合赋予拓扑和光滑结构。叶是一个浸入子流形，如@sec:sie-immersed中那样，但它不一定是嵌入的。可数性来自$M$的第二可数拓扑。

::: proposition prop:frb-spheres-foliation (球体) {lean="none: the statement uses foliations, which this library has not defined yet"}
平面$\mathcal{D}_p = p^\perp$在$\mathbb{R}^3 \setminus \{0\}$上的叶是球面$S_r = \{ \lvert x \rvert = r \}$，$r > 0$。它们构成一个$2$维叶状结构。
:::

::: proof
函数$F(x) = \lvert x \rvert$的微分是$dF_p(v) = p \cdot v / \lvert p \rvert$，因此它是一个淹没，满足$\ker dF_p = \mathcal{D}_p$。由@thm:sie-regular-level-set可知，每个$S_r$都是嵌入子流形，且$T_pS_r = \mathcal{D}_p$，是积分流形，并且是连通的。设$L$是经过$p \in S_r$的叶。由于$dF$在$\mathcal{D}$上恒为零，$F$沿$L$的导数为$0$；又因为$L$是连通的，所以$F$在$L$上是常数，即$L \subseteq S_r$。由于$S_r$是连通的积分流形且与$L$相交，故$S_r \subseteq L$。由秩定理，$F$在每点附近都是某个坐标图的最后一个坐标，而该坐标图是平坦的。
:::

::: proposition prop:frb-kronecker-leaves (克罗内克叶状结构) {lean="none: the statement uses the leaves of a distribution, which this library has not defined yet"}
设$\alpha \in \mathbb{R}$，并设$\mathcal{D}$是$T^2$上的分布，由$X = \partial/\partial u + \alpha \, \partial/\partial v$张成，即$dv - \alpha \, du$的核。它的叶是曲线@eq:vff-kronecker的像。

1. 如果$\alpha$是有理数，则每片叶都是嵌入的圆。
2. 若$\alpha$是无理数，则每片叶在$T^2$中稠密。它是$\mathbb{R}$的一个单射浸入的像，且不是嵌入子流形。
:::

::: proof
极大积分曲线$\gamma$（$X$的）的像$L$是连通的积分流形。设$S$是连通积分流形，且与$L$相交。场$X$与$S$相切，因此它是$S$上没有零点的场，并且它在$S$中的积分曲线就是$X$在$T^2$上的积分曲线。所以$S$在$L$上的点集在$S$中是开集，它的补集也是开集。由于$S$连通，故$S \subseteq L$。所以$L$是一个叶。若$\alpha = a/b$为最简分数，则$\gamma$的周期为$2\pi b$，并给出圆$\mathbb{R}/2\pi b\mathbb{Z}$的单射浸入。它的定义域是紧的，所以它是嵌入。其余部分是@prop:vff-kronecker，以及经过尺度变换$t \mapsto 2\pi t$之后的@prop:sie-dense-line。
:::

对于无理斜率，经过$p$的叶会无限次地回到$p$附近。在$p$处的平坦坐标图与它相交于无穷多个片，这是一个可数集，正如@thm:frb-global-frobenius所允许的那样。

## 里布叶状结构

在实心圆柱$\{ x^2 + y^2 \le 1 \} \times \mathbb{R}$上，令$r^2 = x^2 + y^2$，取$1$-形式
$$ \theta = (1 - r^2)^2 \, dz - 2 (x \, dx + y \, dy) . $$ {#eq:frb-reeb-form}
它没有零点：在$r = 1$处第二项为$-2r \, dr \ne 0$。在$d\theta = -4(1 - r^2)(x \, dx + y \, dy) \wedge dz$下，$\theta \wedge d\theta$的每一项都含有$dz$或$x \, dx + y \, dy$，因此$\theta \wedge d\theta = 0$，并且$\ker\theta$是对合的。在圆柱内部，$\theta$是$dz - d\big( 1/(1 - r^2) \big)$的倍数。所以内部的叶是图形
$$ z = \frac{1}{1 - r^2} + c , \qquad r < 1 , $$ {#eq:frb-reeb-leaves}
杯状曲面，在靠近筒壁处无限升高。在筒壁上，$\ker\theta$是圆柱的切平面，它是一个叶。

该形式在$z \mapsto z + 1$下不变，因此可以传递到实心环面$D^2 \times S^1$，其中$z$按模$1$理解。这是实心环面的**里布叶状结构**。边界环面是一个叶。其他每个叶都是一个开圆盘的副本，即一个平面，它在趋近边界叶时无限次地绕环面卷绕。@fig:frb-reeb画出了这些叶。

::: figure fig:frb-reeb {fig=g4-frb-reeb width=1.0}
里布叶状结构。（a）实心圆柱的截面$y = 0$：若干$c$对应的曲线$z = 1/(1 - x^2) + c$，以及筒壁的两条线，筒壁是一个叶。（b）实心圆柱中作为曲面的两个叶@eq:frb-reeb-leaves，切开一半，筒壁画成网格。高度按缩小的比例画出。在实心环面中，这些杯状曲面绕行并趋近边界环面。
:::

球面$S^3$是$\mathbb{C}^2$中的两个实心环面$\lvert z_1 \rvert \le \lvert z_2 \rvert$和$\lvert z_1 \rvert \ge \lvert z_2 \rvert$的并，它们沿环面$\lvert z_1 \rvert = \lvert z_2 \rvert$粘合在一起。在每个实心环面上取适当的函数$1/(1 - r^2)$作里布叶状结构，粘合后得到$S^3$的一个由曲面构成的叶状结构。里布在他的博士论文@reeb1952中发现了它。它的叶是一个环面和若干平面。

::: check chk:frb-foliations
1. $\ker dz$在$\mathbb{R}^3 \setminus \{0\}$上的叶子是什么？
2. 对于$\alpha = 1/2$，一片@prop:frb-kronecker-leaves的叶在$u$方向上绕行多少次后才会闭合？
3. 验证@eq:frb-reeb-form中的$\theta$在筒壁$r = 1$上消去场$-y \, \partial/\partial x + x \, \partial/\partial y$和$\partial/\partial z$。
:::
