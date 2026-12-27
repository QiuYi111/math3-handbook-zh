---
title: 用面积证明
---

面积是证明的工具，也能用来证明不涉及面积的定理。@cor:ara-heights的思路很典型：用两种方法计算同一个面积，再进行比较。本节给出更多例子。

## 中线与同高

::: proposition prop:ara-median (中线平分面积)
设$M$为三角形$ABC$的边$BC$的中点。则中线$AM$将三角形分成两个面积相等的三角形。
:::

::: proof
三角形$ABM$和$AMC$的底边$BM$和$MC$都在直线$BC$上，且顶点同为$A$。所以它们的高相同，都是$h$，即从$A$到直线$BC$的距离。因为$BM = MC$，由@thm:ara-triangle可得$\operatorname{area}(ABM) = \tfrac12 \cdot BM \cdot h = \tfrac12 \cdot MC \cdot h = \operatorname{area}(AMC)$。
:::

一般而言，这两部分并不全等，如图@fig:ara-median(a)所示。面积相等不要求全等。同样地，三条中线把三角形分成六个面积相等的三角形（@exr:ctr-six-triangles）。

::: figure fig:ara-median {fig=s16-ara-median width=0.95}
(a) 中线$AM$把三角形分成两个面积相等但不全等的部分。(b) 三角形$ADE$和$ABC$共用$A$处的角。(c) 等边三角形内的一点$P$及其到三边的距离。
:::

@prop:ara-median的证明是第六章中@lem:smr-same-height的一个特例：顶点相同、底边位于同一直线上的三角形，其面积之比等于底边之比。该引理使用了三角形面积公式，而这一公式现在基于公理7。通过两步推导，可得具有公共角的三角形的面积关系。

::: proposition prop:ara-common-angle (有公共角的三角形)
设$D$为射线$AB$上的一点，$E$为射线$AC$上的一点，都不是$A$。则
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABC)} = \frac{AD \cdot AE}{AB \cdot AC} . $$
:::

::: proof
看图@fig:ara-median(b)。三角形$ADE$和$ABE$有共同的顶点$E$，底边$AD$和$AB$都在直线$AB$上。三角形$ABE$和$ABC$有共同的顶点$B$，底边$AE$和$AC$都在直线$AC$上。由@lem:smr-same-height，
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} , \qquad \frac{\operatorname{area}(ABE)}{\operatorname{area}(ABC)} = \frac{AE}{AC} . $$
把两个等式相乘。$ABE$的面积约掉了。
:::

::: example ex:ara-parallelogram-four (四个全等三角形)
平行四边形的对角线$ABCD$相交于$O$，即每条对角线的中点（@thm:pgm-properties）。在三角形$ABC$中，线段$BO$是中线，因此$\operatorname{area}(ABO) = \operatorname{area}(CBO)$。同样地，三角形$BCD$的中线$CO$和三角形$CDA$的中线$DO$分别得到$\operatorname{area}(BCO) = \operatorname{area}(DCO)$和$\operatorname{area}(CDO) = \operatorname{area}(ADO)$。所以对角线将平行四边形分成四个面积相等的三角形，每个三角形的面积是整个图形的四分之一。
:::

## 距离之和

::: proposition prop:ara-viviani (维维亚尼定理)
对等边三角形内的任意一点$P$，从$P$到三边的距离之和等于这个三角形的高。
:::

::: proof
设三角形$ABC$的边长为$s$，高为$h$。设$x$、$y$和$z$分别是点$P$到直线$BC$、$CA$和$AB$的距离（@fig:ara-median(c)）。线段$PA$、$PB$和$PC$把三角形分成三个三角形$PBC$、$PCA$和$PAB$，它们互不重叠。每个三角形都以$ABC$的一条边为底，长度为$s$。由公理7(c)和@thm:ara-triangle，
$$ \tfrac12 sh = \operatorname{area}(ABC) = \tfrac12 sx + \tfrac12 sy + \tfrac12 sz = \tfrac12 s (x + y + z) . $$
除以$\tfrac12 s$。
:::

维维亚尼是伽利略的学生。这个证明比定理本身说得更多。如果三角形不是等边三角形，而点在内部，同样的计算会得到$a x + b y + c z = 2 \operatorname{area}(ABC)$，其中三边分别是$a$、$b$、$c$。

## 再看相似三角形

在@sec:ara-formulas之后，第六章和第七章的结论又可以用上了。借助这些结论，可以从面积求出长度。

::: example ex:ara-half-area (把三角形面积二等分的一条截线)
平行于三角形$ABC$的边$BC$的直线分别与$AB$、$AC$交于$D$、$E$。要使三角形$ADE$的面积是$ABC$的一半，$D$应取在哪里？三角形$ADE$和$ABC$由@lem:smr-parallel-similar相似，相似比为$k = AD / AB$。由@thm:smr-area-ratio，面积比为$k^2$。所以$k^2 = \tfrac12$，$AD = AB / \sqrt2 \approx 0.707 \cdot AB$。不在中点：中位线只截出四分之一的面积。用$AE / AC = AD / AB = k$，@prop:ara-common-angle也得出同样的答案。
:::

::: remark rem:ara-pythagoras (再用面积证明勾股定理)
把四个直角边为$a$和$b$、斜边为$c$的直角三角形，放进一个边长为$a + b$的正方形中，如图@fig:pyt-garfield(b)所示。三角形的两个锐角之和为$90^\circ$（@thm:pll-angle-sum），所以四条斜边围成一个四边形，它有四个直角，四条边长都是$c$：一个正方形。由公理7(c)、(d)和@thm:ara-triangle可得$(a + b)^2 = 4 \cdot \tfrac12 ab + c^2$，进而得到$a^2 + b^2 = c^2$。在S12中，这个证明依赖于从图中看出的面积事实。现在每一步都以公理为依据，欧几里得对@thm:pyt-euclid的证明也以同样的方式以这些公理为依据。
:::

::: check chk:ara-proofs
1. 一个三角形的面积是30 cm²。一条中线把它分成的两个三角形的面积分别是多少？
2. 在三角形$ABC$中，点$D$位于$AB$上且满足$AD = \tfrac13 AB$，$E$是$AC$的中点。$\operatorname{area}(ADE)$是$\operatorname{area}(ABC)$的几分之几？
3. 一个等边三角形的高是9 cm。内部有一点到两条边的距离分别是2 cm和3 cm。它到第三条边的距离是多少？
:::
