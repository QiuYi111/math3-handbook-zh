---
title: 外心
---

三个村庄想合挖一口井，使井到三个村庄的距离都相等。该挖在哪里？到两个村庄$A$和$B$距离相等的点，在$AB$的垂直平分线上（依据@thm:iso-perp-bisector）。所以井必须在三角形$ABC$三条边的垂直平分线上。第八章找过其中两条的交点，也就是经过$A$、$B$和$C$的圆的圆心（@prop:cir-three-points）。这个定理补上了第三条线：三条垂直平分线总是有一个公共点。

::: theorem thm:ctr-circumcentre (垂直平分线交于一点)
三角形$ABC$三条边的垂直平分线相交于一点$O$，并且$OA = OB = OC$。它是到$A$、$B$和$C$距离相等的唯一一点。
:::

::: proof
设$m$是$AB$的垂直平分线，$n$是$BC$的垂直平分线。点$A$、$B$、$C$不共线，所以由@prop:cir-three-points，直线$m$和$n$相交于一点$O$。

因为$O$在$m$上，所以$OA = OB$；因为$O$在$n$上，所以$OB = OC$（@thm:iso-perp-bisector）。因此$OA = OC$，同样由这个定理，$O$在$CA$的垂直平分线上。所以三条垂直平分线相交于$O$。

若一点$P$有$PA = PB = PC$，则$P$在$m$上且在$n$上。两条不同的直线至多有一个交点（@thm:prf-lines-meet-once），所以$P = O$。
:::

以点$O$为圆心、$OA$为半径的圆经过$A$、$B$和$C$。

::: definition def:ctr-circumcentre (外心和外接圆)
@thm:ctr-circumcentre中的点$O$是三角形$ABC$的**外心**。以$O$为圆心、经过三个顶点的圆是三角形的**外接圆**，它的半径$R = OA$是外接圆半径。
:::

这个词源自拉丁语 *circum*，意为“周围”：外接圆围绕着三角形。由@prop:cir-three-points可知，它是经过三角形三个顶点的唯一圆。

三个共线的点不能同时在同一个圆上，因为一条直线与一个圆最多有两个交点（@cor:cir-line-twice；@exr:ctr-collinear给出了另一种证明）。如果三个点几乎在一条直线上，那么经过它们的圆的半径会非常大。

::: example ex:ctr-well (三个村庄)
三个村庄$A$、$B$和$C$在一个三角形的三个顶点处，三边长分别为$AB = 10$千米、$BC = 8$千米和$CA = 6$千米。因为$6^2 + 8^2 = 10^2$，所以$C$处的角是直角（勾股定理的逆定理，见S12）。到三个村庄距离相等的井所在的位置是外心。由下面的@prop:ctr-right-triangle可知，它是$AB$的中点，井到每个村庄都是5千米。
:::

## 外心在哪里？

@fig:ctr-circumcentre展示了三个三角形的外心。对于锐角三角形，外心位于内部；对于直角三角形，外心位于最长边上；对于钝角三角形，外心位于外部。

::: figure fig:ctr-circumcentre {fig=s16-ctr-circumcentre width=0.98}
各边的垂直平分线（虚线）相交于外心$O$。（a）锐角三角形：$O$在三角形内部。（b）直角在$C$的直角三角形：$O$是$AB$的中点。（c）钝角在$C$的钝角三角形：$O$在三角形外，与$C$相比，它位于$AB$的另一侧。
:::

我们借助中点定理证明直角三角形的情形。

::: proposition prop:ctr-right-triangle (直角三角形的外心)
设三角形$ABC$在$C$处为直角，$M$是斜边$AB$的中点。那么$M$是外心：$MA = MB = MC$。
:::

::: proof
以$AB$为直径的圆，圆心是$M$，由@cor:cir-semicircle(b)可知它经过$C$。所以$MA = MB = MC$。

下面用中点定理再证一次。设$N$是$BC$的中点。在三角形$BAC$中，由中点定理（@thm:pgm-midpoint），直线$MN$平行于$AC$。直线$BC$垂直于$AC$，所以它也垂直于$MN$（@cor:pll-perp-to-parallel）。因此，$MN$是过$BC$的中点$N$且垂直于$BC$的直线，也就是$BC$的垂直平分线，并且$MB = MC$（@thm:iso-perp-bisector）。又因为$M$是$AB$的中点，所以$MA = MB$。
:::

所以在直角三角形中，斜边上的中线等于斜边的一半。反过来也成立。如果三角形的外心在边$AB$上，那么$AB$是外接圆的直径，由@cor:cir-semicircle(a)可知$C$处的角是直角。@exr:ctr-right-converse不借助圆又证明了这一点。用圆周角定理（@thm:cir-inscribed）也可以证明@fig:ctr-circumcentre中的情形(a)和(c)（@exr:ctr-circumcentre-position）。

::: check chk:ctr-circumcentre
1. 一个直角三角形的两条直角边长分别为5厘米和12厘米。求它的外接圆半径。
2. 证明@thm:ctr-circumcentre使用了第八章的哪个结果，以及用于哪一步？
3. 为什么我们不需要证明第三条垂直平分线与$m$和$n$相交？
4. 点$A$、$B$、$C$位于以$P$为圆心的圆上。说明为何$P$位于$AC$的垂直平分线上。
:::
