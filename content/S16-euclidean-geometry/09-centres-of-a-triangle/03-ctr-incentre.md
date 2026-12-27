---
title: 内心
---

一位农民有一块三角形田地，想在里面挖一个最大的圆形池塘。池塘的圆心必须到三条边的距离相等。根据第四章的角平分线定理（@thm:iso-angle-bisector），到两条边距离相等的点在它们夹角的平分线上。所以我们要问：三角形的三条角平分线是否相交（@fig:ctr-incentre）？第四章曾在@ex:iso-incentre-preview中开始证明这一点，但留下了一步没完成：定理(b)部分中关于垂足的条件。

::: theorem thm:ctr-incentre (角平分线交于一点)
三角形$ABC$三个角的平分线相交于三角形内部的一点$I$。从$I$到直线$BC$、$CA$、$AB$所作垂线的垂足$X$、$Y$、$Z$分别在边$BC$、$CA$、$AB$上，并且$IX = IY = IZ$。
:::

::: figure fig:ctr-incentre {fig=s16-ctr-incentre width=0.57}
角平分线（虚线）相交于$I$。从$I$向各边所作垂线的垂足分别为$X$、$Y$、$Z$，以$I$为圆心、经过这些垂足的圆，与每条边相切于一点。
:::

::: proof
一个三角形最多只有一个角不是锐角（@cor:pll-one-obtuse）。我们把顶点命名为$\angle A < 90^\circ$。这毫无影响，因为无论怎样命名，该命题都保持不变。

$\angle B$的角平分线是位于$\angle ABC$内部的一条射线，所以它与边$AC$交于点$D$，该点在$A$和$C$之间（@lem:ctr-crossbar）。同样，$\angle C$的角平分线与边$AB$交于点$E$，该点在$A$和$B$之间。由@lem:ctr-cevians-cross，线段$BD$和$CE$相交于点$I$，它在$\angle BAC$内部，在$B$和$D$之间，也在$C$和$E$之间。

点$I$在$\angle B$和$I \ne B$的角平分线上。由@thm:iso-angle-bisector(a)可知，足$Z$位于射线$BA$上，足$X$位于射线$BC$上，且$IZ = IX$。同样地，在顶点$C$处，足$X$位于射线$CB$上，足$Y$位于射线$CA$上，且$IX = IY$。因此$IY = IZ$。

现在看顶点$A$。点$I$在$\angle BAC$内部，并且$\angle BAC < 90^\circ$。由@exr:iso-feet-on-arms，垂足$Z$和$Y$分别在射线$AB$和$AC$上，且不同于$A$。这正是@thm:iso-angle-bisector(b)的条件，又因为$IY = IZ$，所以$I$在$\angle A$的角平分线上。

最后，$X$位于射线$BC$和射线$CB$上，因此它在线段$BC$上。同样地，$Y$位于边$CA$上，$Z$位于边$AB$上。点$I$在$B$和$D$之间，所以它在包含$A$（@lem:prf-ray-one-side）的边$BC$的一侧，同样地，对于另外两边也是如此：$I$在三角形内部。
:::

证明中的命名步骤，用到了第四章的注记（@rem:iso-feet）。对于钝角，它内部一点向两边作垂线，垂足可能落在两边之外。三角形中有两个角是锐角，证明只在锐角处用到(b)部分。

::: definition def:ctr-incentre (内心和内切圆)
@thm:ctr-incentre中的点$I$是三角形$ABC$的**内心**。以$I$为圆心、$r = IX$为半径的圆是三角形的**内切圆**，$r$是内切圆半径。
:::

内切圆与每条边相切于一点，其余部分在圆外。取边$BC$。其点$X$在圆上。对于直线$BC$上的任意其他点$P$，有$IP > IX$由@thm:iso-shortest得出，因此$P$在圆外。所以直线$BC$与内切圆仅有一个交点：它是圆的切线（@def:cir-tangent）。内切圆回答了农民的问题：没有更大的圆能放入三角形中（@exr:ctr-largest-circle）。

## 内切圆半径与面积

内切圆圆心把三角形分成三个三角形$IBC$、$ICA$和$IAB$。它们各自以三角形$ABC$的一条边为底，高都是$r$，因为垂足$X$、$Y$、$Z$落在这三条边上。记$a = BC$、$b = CA$、$c = AB$。三角形$ABC$的面积是这三个三角形面积之和（S7；第10章由面积公理证明这一点），所以
$$ \operatorname{area}(ABC) = \tfrac{1}{2} a r + \tfrac{1}{2} b r + \tfrac{1}{2} c r = \tfrac{1}{2} (a + b + c)\, r . $$
用半周长$s = \tfrac{1}{2}(a + b + c)$表示，可写成$\operatorname{area}(ABC) = r s$。

::: example ex:ctr-inradius (直角三角形的内切圆半径)
边长为3厘米、4厘米和5厘米的三角形，边长3和4之间有一个直角，因此它的面积是$\tfrac{1}{2} \cdot 3 \cdot 4 = 6\ \text{cm}^2$。它的半周长是$s = 6$厘米，所以$r = 6 / 6 = 1$厘米。内切圆的直径是2厘米。
:::

::: example ex:ctr-angle-bic (内切圆圆心处的角)
在三角形$ABC$中，设$\angle A = 50^\circ$。在三角形$IBC$中，$B$和$C$处的角分别为$\tfrac{1}{2} \angle B$和$\tfrac{1}{2} \angle C$，所以
$$ \angle BIC = 180^\circ - \tfrac{1}{2} (\angle B + \angle C) = 180^\circ - \tfrac{1}{2} (180^\circ - 50^\circ) = 115^\circ . $$
对于每一个三角形，相同的步骤得到$\angle BIC = 90^\circ + \tfrac{1}{2} \angle A$。
:::

::: check chk:ctr-incentre
1. 一个三角形的面积是$30\ \text{cm}^2$，周长为30厘米。求它的内切圆半径。
2. 在证明@thm:ctr-incentre时，为何要选择顶点$A$使得$\angle A < 90^\circ$？
3. 若 $\angle A = 80^\circ$，求 $\angle BIC$。
4. 三角形的内切圆与外接圆：哪一个经过顶点，哪一个与边相切？
:::
