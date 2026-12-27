---
title: 平行四边形、三角形和梯形
---

本节由公理7证明 S7 第7章的三个公式。证明只用第1到第5章的内容。不使用相似三角形、截线定理和勾股定理，因为第6章和第7章中对这些事实的证明用到了这里要证的公式。

## 底和高

设$ABCD$为一个平行四边形，以边$AB$作为底边。对边$DC$位于与$AB$平行的一条直线上。由@cor:pgm-parallel-segments可知，所有垂直于直线$AB$且两端分别在两条直线上的线段长度相等。此长度即为以底边$AB$为底的平行四边形的高。它是直线$DC$上任意一点到直线$AB$的距离（@def:iso-distance-to-line）。

对于一个三角形$ABC$，以$AB$为底边时，高是从对顶点$C$到直线$AB$的垂直距离。当三角形在$A$或$B$处有钝角时，垂足可能落在线段$AB$之外。每条边都可以作为底边，因此一个三角形有三条高。

## 平行四边形

::: theorem thm:ara-parallelogram (平行四边形的面积)
底边为$b$、高为$h$的平行四边形，面积为$bh$。
:::

::: proof
设$ABCD$为底边为$AB = b$的平行四边形。若其在$A$处的角为直角，则它是矩形，由公理7(d)得面积为$bh$。否则，$A$和$B$处的角中有一个是锐角，我们将顶点命名使得$A$处的角为锐角，如图@fig:ara-parallelogram所示。

设$D'$和$C'$分别为点$D$和$C$向直线$AB$所作垂线的垂足。线段$DD'$和$CC'$长度为$h$，且互相平行，因为它们都垂直于直线$AB$（@thm:pll-alternate-parallel）。所以$D'C'CD$是有一个直角在$D'$和$C'$的平行四边形，即矩形，其边$D'C'$等于$DC = AB = b$（@thm:pgm-properties）。直角三角形$AD'D$和$BC'C$具有$AD = BC$（@thm:pgm-properties）和$DD' = CC' = h$，因此根据RHS（@thm:iso-rhs）准则，二者全等。由公理7（b）可知，它们面积相等，记为$t$。

现在看图中的梯形$AC'CD$。线段$BC$把它分成平行四边形$ABCD$和三角形$BC'C$。线段$DD'$把它分成三角形$AD'D$和矩形$D'C'CD$。这些部分互不重叠，所以由公理7(c)可得
$$ \operatorname{area}(ABCD) + t = \operatorname{area}(AC'CD) = t + bh , $$
和 $\operatorname{area}(ABCD) = bh$。
:::

::: figure fig:ara-parallelogram {fig=s16-ara-parallelogram width=0.9}
平行四边形$ABCD$与三角形$BC'C$拼成梯形$AC'CD$，长方形$D'C'CD$与全等三角形$AD'D$也拼成同一个梯形。(a) 略微倾斜的平行四边形。(b) 倾斜较大的平行四边形：$D'$落在$B$之外，两个三角形重叠，证明不变。
:::

这个证明把S7中剪下、移动的图用文字仔细写了出来。在S7中，剪下三角形$AD'D$，移到另一端。这个图只在$D'$落在$A$和$B$之间时成立。这里我们不移动三角形，而是添加一个三角形，因此@fig:ara-parallelogram(b)的情形不需要另外处理。

## 三角形

::: theorem thm:ara-triangle (三角形的面积)
一个底边为$b$、高为$h$的三角形，其面积为$\tfrac12 bh$。
:::

::: proof
设$ABC$为以$AB = b$为底边的三角形，$M$为$BC$的中点。延长中线$AM$经过$M$到点$D$，使得$MD = AM$（公理2），如图@fig:ara-triangle(a)所示。四边形$ABDC$的对角线$AD$和$BC$在点$M$互相平分，所以由@thm:pgm-tests(c)可知，$ABDC$是平行四边形。它的边$CD$平行于$AB$，所以以$AB$为底边时，它的高是点$C$到直线$AB$的距离，即$h$。由@thm:ara-parallelogram可知，它的面积是$bh$。

由@lem:pgm-convex和@lem:pgm-diagonals可知，$A$和$D$在直线$BC$的两侧，所以对角线$BC$把平行四边形分成三角形$ABC$和$DCB$，这两个三角形不重叠。它们全等，因为$AB = DC$与$AC = DB$（@thm:pgm-properties），且$BC$是公共边；这可以由SSS判定。根据公理7(b)和(c)，每个三角形的面积都是平行四边形面积的一半，即$\tfrac12 bh$。
:::

::: figure fig:ara-triangle {fig=s16-ara-triangle width=0.85}
(a) 三角形$ABC$是平行四边形$ABDC$的一半，后者的两条对角线在$M$互相平分。(b) 在顶点$B$处有钝角的三角形中，底边$AB$上的高落在边$AB$的延长线上。证明中完全用不到高的垂足。
:::

一个三角形有三个底边和三条高，该定理对每一对都成立。一个数的三种表达方式必须相等，由此得到一个看似与面积无关的长度关系。

::: corollary cor:ara-heights (边长与高)
在一个三角形中，三边分别为$a$、$b$、$c$，对应边上的高分别为$h_a$、$h_b$、$h_c$。
$$ a h_a = b h_b = c h_c . $$
所以最长的边对应最短的高。
:::

::: example ex:ara-heights (三条高线)
一个三角形的三边长分别为$AB = 10$厘米、$BC = 8$厘米和$CA = 6$厘米，从$C$到$AB$的高是$4.8$厘米。它的面积是$\tfrac12 \cdot 10 \cdot 4.8 = 24$平方厘米。以$BC$为底边的高是$2 \cdot 24 / 8 = 6$厘米，以$CA$为底边的高是$2 \cdot 24 / 6 = 8$厘米。以$BC$为底边的高等于边$CA$，以$CA$为底边的高等于边$BC$。这个三角形在$C$处有一个直角。
:::

## 梯形

::: theorem thm:ara-trapezoid (梯形的面积)
有一个梯形，其平行边为$a$和$c$，它们之间的距离为$h$，其面积为$\tfrac12 (a + c) h$。
:::

::: proof
设$ABCD$为梯形，其中$AB \parallel DC$，$AB = a$，$DC = c$。边不相交的梯形是凸的；这一点从图中可以看出。因此由@lem:pgm-diagonals可知，对角线$AC$把它分成三角形$ABC$和$ACD$，这两个三角形不重叠（@fig:ara-trapezoid）。三角形$ABC$以$AB = a$为底边，它的高是点$C$到直线$AB$的距离，即$h$。三角形$ACD$以$DC = c$为底边，它的高是点$A$到直线$DC$的距离，也是$h$（@cor:pgm-parallel-segments）。由@thm:ara-triangle和公理7(c)，
$$ \operatorname{area}(ABCD) = \tfrac12 ah + \tfrac12 ch = \tfrac12 (a + c) h . $$
:::

::: figure fig:ara-trapezoid {fig=s16-ara-trapezoid width=0.5}
对角线$AC$将梯形分成两个三角形，其底边分别为$a$和$c$，且高为$h$。
:::

平行四边形是$c = a$的梯形，所以公式给出$\tfrac12 (a + a) h = ah$。三角形是极限情形$c = 0$，这时公式给出$\tfrac12 ah$。$\tfrac12 (a + c)$是两条平行边的平均值。它也是梯形中位线的长度（@exr:pgm-trapezoid-midsegment），所以面积等于中位线长乘以高。

::: proposition prop:ara-diagonals (垂直的对角线)
一个对角线互相垂直且长度分别为$d_1$和$d_2$的凸四边形，其面积为$\tfrac12 d_1 d_2$。特别地，这适用于每一个菱形和每一个凸筝形。
:::

::: proof
设对角线$AC = d_1$和$BD = d_2$相交于$O$（@lem:pgm-diagonals）。对角线$AC$将四边形分成两个三角形$ABC$和$ACD$，它们以$AC$为公共底边。这两个三角形相对于此底边的高分别为$BO$和$OD$，因为$BD$垂直于$AC$。所以面积为$\tfrac12 d_1 \cdot BO + \tfrac12 d_1 \cdot OD = \tfrac12 d_1 (BO + OD) = \tfrac12 d_1 d_2$。
:::

::: remark rem:ara-promise (第六和第七章的承诺)
本节的证明只用到了公理7和第1至第5章，没有用到别的。因此，第6章中依赖于@thm:ara-triangle的截线定理的证明，现在只依赖于公理。第7章中欧几里得和加菲尔德的证明也是如此：@sec:pyt-euclid列出的四条结论分别是公理7的(b)、(c)、(d)和@thm:ara-triangle，而加菲尔德的证明还用到@thm:ara-trapezoid。从现在起，我们可以像以前一样自如地使用相似三角形和勾股定理的面积证法。
:::

::: check chk:ara-formulas
1. 一个平行四边形的两条边长分别为10厘米和6厘米，以10厘米的边为底边时，高是4厘米。求它的面积，以及以6厘米的边为底边时的高。
2. 一个梯形的两条平行边长分别为7厘米和13厘米，面积是60平方厘米。这两条平行边之间的距离是多少？
3. 在证明@thm:ara-triangle时，哪个事实表明三角形$ABC$和$DCB$不重叠？
:::
