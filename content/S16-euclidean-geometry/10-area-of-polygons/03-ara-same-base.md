---
title: 同底边上的三角形
---

把一个三角形的顶点沿平行于底边的直线移动。三角形的形状会改变，也可能倾斜得很厉害，但面积保持不变。欧几里得在《几何原本》第一卷第37命题中证明了这一点，在第39命题中证明了它的逆命题@joyce1996c。两者都可以由@thm:ara-triangle很快推出。

::: theorem thm:ara-same-base (同底边且在平行线之间的三角形)
设$AB$为一条线段，$m$是一条平行于直线$AB$的直线。所有以$P$在$m$上的三角形$ABP$面积相同。
:::

::: proof
由@cor:pgm-parallel-segments，直线$m$上每一点到直线$AB$的距离都是$h$。所以，以$P$为顶点、底边$AB$在$m$上的每个三角形$ABP$，其高都是$h$，由@thm:ara-triangle得它的面积为$\tfrac12 \cdot AB \cdot h$（@fig:ara-same-base(a)）。
:::

::: figure fig:ara-same-base {fig=s16-ara-same-base width=0.9}
(a) 三角形$ABP$、$ABQ$、$ABR$的顶点都在与$AB$平行的直线$m$上，所以它们的面积相等。(b) 过$C$作$BD$的平行线，与直线$AB$交于$E$。三角形$AED$与四边形$ABCD$的面积相等。
:::

同样的证明也适用于在同一条直线上、底边相等的三角形，因为面积公式中只用到底边的长度。对于平行四边形，@thm:ara-parallelogram给出了欧几里得的第35命题：同底边且夹在两条平行线之间的平行四边形面积相等。

::: theorem thm:ara-same-base-converse (同底上的等面积)
设点$P$和$Q$在直线$AB$的同侧。如果$\operatorname{area}(ABP) = \operatorname{area}(ABQ)$，那么$PQ \parallel AB$或$P = Q$。
:::

::: proof
设$h$和$k$是以$AB$为底的两个三角形的高。面积相等，得$\tfrac12 \cdot AB \cdot h = \tfrac12 \cdot AB \cdot k$，所以$h = k$。设$m$是过$P$且平行于$AB$的直线（@cor:pll-parallel-exists）。设$F$是从$Q$到直线$AB$的垂足。直线$QF$垂直于$AB$，因此不平行于$m$，它与$m$交于一点$Q'$。点$Q'$到$AB$的距离是$h$，且它与$P$在$AB$的同一侧，因为$m$不与直线$AB$相交。现在，$Q$和$Q'$都在从$F$朝这一侧出发的射线上，到$F$的距离都是$h$。由公理2，它们是同一个点。所以，$Q$在$m$上，而且$PQ \parallel AB$；除非$P = Q$。
:::

两个点必须在直线$AB$的同一侧。如果$P$和$Q$位于直线两侧，且到直线的距离相等，两个三角形仍然面积相等，但$PQ$会与直线$AB$相交。@exr:ara-opposite-sides表明，此时直线$AB$平分线段$PQ$。

::: example ex:ara-quad-to-triangle (把四边形化成三角形)
设$ABCD$为凸四边形，如图@fig:ara-same-base(b)所示。过$C$作一条平行于对角线$BD$的直线，与直线$AB$相交于点$E$。三角形$BCD$和$BED$有相同的底边$BD$，顶点$C$和$E$都在平行于$BD$的直线上。由@thm:ara-same-base可知，这两个三角形面积相等。四边形$ABCD$由三角形$ABD$和$BCD$组成，三角形$AED$由三角形$ABD$和$BED$组成。所以
$$ \operatorname{area}(AED) = \operatorname{area}(ABD) + \operatorname{area}(BED) = \operatorname{area}(ABD) + \operatorname{area}(BCD) = \operatorname{area}(ABCD) . $$
同样的步骤将一个有$n$条边的多边形变为一个有$n - 1$条边且面积相同的多边形。重复此操作，任意凸多边形都可以仅用直尺和三角板变为一个面积相同的三角形（@exr:ara-pentagon）。
:::

::: check chk:ara-same-base
1. 在平行四边形$ABCD$中，设$P$为边$DC$上的任意一点。为什么三角形$ABP$的面积是平行四边形面积的一半？
2. 三角形$ABP$和$ABQ$的面积都是12 cm²，点$P$和$Q$在$AB$的同一侧。关于直线$PQ$，你能得出什么结论？
3. 在@ex:ara-quad-to-triangle中，公理7的哪一部分给出了方程$\operatorname{area}(ABCD) = \operatorname{area}(ABD) + \operatorname{area}(BCD)$？
:::
