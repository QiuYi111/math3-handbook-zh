---
title: 重心
---

从硬纸板上剪下一个三角形，尝试把它平衡在铅笔尖上。它会有一个平衡点。本节将用几何方法找出这个点。

::: definition def:ctr-median (三角形的中线)
**三角形的中线**是從一個頂點到對邊中點的線段。
:::

三角形$ABC$有三条中线。本节中，$D$、$E$和$F$分别是$BC$、$CA$和$AB$的中点，所以三条中线是$AD$、$BE$和$CF$（@fig:ctr-centroid）。在统计学中，一组数的中位数是另一个概念，只是名称相同。

::: theorem thm:ctr-centroid (中线共点)
三角形的三条中线$ABC$相交于一点$G$。这一点将每条中线按比例$2 : 1$从顶点分割：
$$ AG = 2\,GD , \qquad BG = 2\,GE , \qquad CG = 2\,GF . $$
:::

::: figure fig:ctr-centroid {fig=s16-ctr-centroid width=0.57}
中线$AD$、$BE$和$CF$相交于$G$。中位线$FE$平行于$BC$且长度为一半，阴影三角形$GFE$和$GCB$相似，相似比为$1 : 2$。
:::

::: proof
点$E$在$A$与$C$之间，且$F$在$A$与$B$之间。由@lem:ctr-cevians-cross可知，中线$BE$和$CF$相交于一点$G$，该点位于$B$与$E$之间，也位于$C$与$F$之间。

根据中点定理（@thm:pgm-midpoint），$FE \parallel BC$和$FE = \tfrac{1}{2} BC$。比较三角形$GFE$和$GCB$。角$\angle FGE$和$\angle CGB$是对顶角，因此相等（@thm:prf-vertical-angles）。角$\angle GFE$和$\angle GCB$是平行线$FE$和$BC$被直线$CF$截得的内错角。点$E$和$B$位于$CF$的两侧，因为线段$BE$与$CF$相交于$G$。所以这两个角相等（@thm:pll-parallel-alternate）。由AA判别法（@thm:smr-aa），$\triangle GFE \sim \triangle GCB$，其比值为
$$ \frac{GE}{GB} = \frac{GF}{GC} = \frac{FE}{CB} = \frac{1}{2} . $$
所以$BG = 2\,GE$和$CG = 2\,GF$。特别地，$G$是线段$BE$上的点，且具有$BG = \tfrac{2}{3} BE$。

现在也用中线$BE$和$AD$来做同样的事。它们相交于线段$BE$上的一个点$G'$，且该点满足$BG' = 2\,G'E$，所以$BG' = \tfrac{2}{3} BE$。根据尺规公理（@def:prf-axiom-ruler），线段$BE$上距离$B$为$\tfrac{2}{3} BE$的点是唯一的。因此$G' = G$，中线$AD$经过点$G$，同样的论证也得出$AG = 2\,GD$。
:::

::: definition def:ctr-centroid (重心)
三点中线相交于点$G$，该点是三角形的重心。
:::

这个证明找到的点$G$位于从每个顶点到对边中点的连线的三分之二处。只要知道一条中线，就能在这条中线上确定$G$，不需要另外两条中线。

::: remark rem:ctr-balance (为什么卡片在质心处平衡)
将卡片三角形沿平行于$BC$的方向剪成细条。中线$AD$根据第六章的截线定理（@exr:ctr-median-strips），在每条细条的中点处相交。因此，每条细条都以中线为支点保持平衡，整个三角形也以直线$AD$为支点保持平衡。同样地，它也以$BE$和$CF$为支点保持平衡，因此在三条直线的交点$G$处达到平衡。阿基米德在他的《平面图形的平衡》一书中给出了这个论证（@heath1897）。在N2中，该点表现为通过积分计算出的质心。
:::

::: example ex:ctr-median-numbers (中线上的长度)
三角形$ABC$的中线$AD$长12厘米。那么$AG = 8$厘米，$GD = 4$厘米。若$BG = 7$厘米，则中线$BE$长$7 + 3.5 = 10.5$厘米。
:::

::: example ex:ctr-centroid-coordinates (坐标中的质心)
设$A = (0, 0)$、$B = (6, 0)$和$C = (0, 9)$。线段$BC$的中点是$D = (3, 4.5)$。从$A$到$D$的三分之二处是点$G = (2, 3)$。它的坐标是三个顶点坐标的平均值：$\tfrac{1}{3}(0 + 6 + 0) = 2$和$\tfrac{1}{3}(0 + 0 + 9) = 3$。@exr:ctr-centroid-mean表明这对任意三角形都成立。
:::

::: check chk:ctr-centroid
1. 三角形的中线$CF$为9厘米。求$CG$和$GF$。
2. 在证明@thm:ctr-centroid时，哪个定理得出$FE \parallel BC$？
3. 为什么中线$BE$和$CF$会相交于一点？
4. 三角形的顶点是 $(1, 2)$、$(5, 2)$ 和 $(3, 8)$。求其重心。
:::
