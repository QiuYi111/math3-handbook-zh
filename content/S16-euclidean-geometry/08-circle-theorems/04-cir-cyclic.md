---
title: 圆内接四边形
---

由@prop:cir-three-points可知，每个三角形的三个顶点共圆。四点未必如此：通过其中三点的圆可能不经过第四点。若一个四边形的四个顶点共圆，则具有一个特殊性质。

::: definition def:cir-cyclic (圆内接四边形)
**圆内接四边形** 是一个四个顶点共圆的凸四边形。
:::

::: theorem thm:cir-cyclic (圆内接四边形的对角)
圆内接四边形$ABCD$中，对角之和为$180^\circ$：
$$\angle A + \angle C = 180^\circ \quad \text{and} \quad \angle B + \angle D = 180^\circ.$$
:::

@fig:cir-cyclic(a) 画出了一个圆内接四边形，并标出了$A$和$C$处的角。

::: figure fig:cir-cyclic {fig=s16-cir-cyclic width=0.85}
(a) 圆内接四边形$ABCD$：$\angle A + \angle C = 180^\circ$。(b) 逆定理的证明。过$A$、$B$和$D$的圆与直线$AC$再次相交于$C'$，$C$在该圆外。于是$\angle BC'D > \angle BCD$。
:::

::: proof
四边形是凸的，因此由@lem:pgm-diagonals可知，顶点$A$和$C$位于直线$BD$的两侧。若中心$O$在直线$BD$上，则$BD$为直径，且由@cor:cir-semicircle可知$\angle A = \angle C = 90^\circ$。否则，$O$位于两个顶点之一的侧边；将顶点命名使得它位于$C$的侧边。由@thm:cir-inscribed可知，$\angle C = \angle BCD = \tfrac{1}{2}\angle BOD$和$\angle A = \angle BAD = 180^\circ - \tfrac{1}{2}\angle BOD$。因此，$\angle A + \angle C = 180^\circ$成立。凸四边形的四个角之和为$360^\circ$（@thm:pll-polygon-sum），所以$\angle B + \angle D = 180^\circ$也成立。
:::

证明只用到了关于$A$和$C$的一个事实：它们是圆上位于直线$BD$两侧的两点。因此，对任意这样的两点，都有$\angle BAD + \angle BCD = 180^\circ$。定理的另一种形式：圆内接四边形的外角等于它对面顶点的内角。事实上，顶点$A$处的外角等于$180^\circ - \angle A$，而它等于$\angle C$。

逆定理是判断四个点共圆的判别方法。

::: theorem thm:cir-cyclic-converse (一个圆内接四边形的判别方法)
如果一个凸四边形$ABCD$具有$\angle A + \angle C = 180^\circ$，那么它是圆内接四边形。
:::

::: proof
过点$A$、$B$和$D$（@prop:cir-three-points）的圆，其圆心为$O$。我们证明$C$在该圆上。由@lem:pgm-diagonals知，两条对角线交于一点$M$，该点位于$A$与$C$之间，且位于$B$与$D$之间。由@lem:cir-inside知，点$M$在圆内。因此，直线$AC$是割线（@prop:cir-line-distance），并与圆相交于点$A$和另一点$C'$，其中$M$位于$A$与$C'$之间。点$C$和$C'$均在从$M$出发、与$MA$相反方向的射线上，因此由@lem:prf-ray-one-side知，它们位于直线$BD$的与$A$相对一侧。

点$A$和点$C'$在圆上，并且位于直线$BD$的两侧，因此如同证明@thm:cir-cyclic一样，$\angle BC'D = 180^\circ - \angle A = \angle BCD$。

假设$C \ne C'$。两点都在从$M$出发的同一条射线上，所以其中一点在$M$和另一点之间。不妨设$C'$在$M$和$C$之间，如图@fig:cir-cyclic(b) 所示。角$\angle BC'M$是三角形$BC'C$的外角，所以由@thm:pll-exterior-inequality知，它大于不相邻的内角$\angle BCC'$。同样，$\angle DC'M > \angle DCC'$。点$M$在$B$和$D$之间，所以它在角$\angle BC'D$和角$\angle BCD$的内部。两式相加得
$$\angle BC'D = \angle BC'M + \angle MC'D > \angle BCM + \angle MCD = \angle BCD.$$
这与$\angle BC'D = \angle BCD$矛盾。如果$C$位于$M$和$C'$之间，将$C$与$C'$互换后同样的论证得到$\angle BCD > \angle BC'D$，又是一个矛盾。所以$C = C'$成立，且$C$在圆上。
:::

::: example ex:cir-rectangle-cyclic (哪些四边形是圆内接四边形？)
一个矩形有$\angle A + \angle C = 90^\circ + 90^\circ = 180^\circ$，因此它是圆内接四边形（由@thm:cir-cyclic-converse可知）。它的外接圆以对角线的交点为圆心。一个不是正方形的菱形有$\angle A = \angle C \ne 90^\circ$，所以$\angle A + \angle C \ne 180^\circ$，并且由@thm:cir-cyclic可知它不是圆内接四边形。平行四边形只有在是矩形时才是圆内接四边形（@exr:cir-parallelogram）。
:::

## 切线与弦之间的夹角

让圆上的一个点$B$向一个固定点$A$移动。直线$AB$发生转动，越来越接近点$A$处的切线。因此我们可以猜测，点$A$处切线与一条弦$AB$之间的夹角，其行为类似于$AB$上的圆周角。这个猜测是正确的。

::: theorem thm:cir-tangent-chord (切线与弦之间的夹角)
设$AB$为圆的一条弦，设$T$为过$A$的切线上的一个点，且不同于$A$。设$C$为圆上位于直线$AB$另一侧于$T$的点。则$\angle TAB = \angle ACB$。
:::

@fig:cir-tangent-chord展示了两个相等的角。

::: figure fig:cir-tangent-chord {fig=s16-cir-tangent-chord width=0.5}
切线$A$与弦$AB$构成角$\angle TAB$。该角等于在$AB$另一侧的圆周角$\angle ACB$。两者皆为$90^\circ - z$，其中$z$是等腰三角形$OAB$的一个底角。
:::

::: proof
由@thm:cir-tangent-radius知，$\angle TAO = 90^\circ$。由@rem:cir-one-side知，$B$与$O$在切线同侧。

如果$AB$是直径，那么$\angle TAB = 90^\circ$，且$\angle ACB = 90^\circ$由@cor:cir-semicircle得出。

否则三角形$OAB$是等腰三角形；设$z$为其底角，因此有$\angle OAB = z$和$\angle AOB = 180^\circ - 2z$。

假设$O$位于$AB$的$C$所在一侧，如@fig:cir-tangent-chord所示。射线$AB$和$AO$在切线的同侧，因此其中一条射线在另一条射线与$AT$所成的角的内部。如果射线$AO$在角$\angle TAB$内部，那么点$O$就位于直线$AB$的$T$所在一侧。所以射线$AB$在角$\angle TAO$内部，且$\angle TAB = 90^\circ - z$成立。由@thm:cir-inscribed(a)得$\angle ACB = \tfrac{1}{2}(180^\circ - 2z) = 90^\circ - z$。

假设$O$在$AB$的$T$所在一侧。则$O$在角$\angle TAB$内部：它在$AB$的$T$所在一侧，并在切线的$B$所在一侧。所以$\angle TAB = 90^\circ + z$。由@thm:cir-inscribed(b)得$\angle ACB = 180^\circ - \tfrac{1}{2}(180^\circ - 2z) = 90^\circ + z$。

在每种情况下都有$\angle TAB = \angle ACB$。
:::

欧几里得在《几何原本》第三卷第32命题中证明了这个定理。用弧来表述：切线与弦之间的夹角等于该角所截取的弧的一半。

::: check chk:cir-cyclic
1. 在圆内接四边形$ABCD$中，已知$\angle A = 75^\circ$和$\angle B = 110^\circ$。求$\angle C$和$\angle D$。
2. 一个风筝形四边形$ABCD$中，$AB = AD$，$CB = CD$，且在$B$和$D$处为直角。它是圆内接四边形吗？
3. 点$A$处的切线与弦$AB$所成的角为$40^\circ$。求弦$AB$另一侧的圆周角，以及同侧的圆周角。
:::
