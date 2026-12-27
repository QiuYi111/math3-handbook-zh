---
title: 基本作图及其证明
---

本节中的每项构造在S12中都是一个图形。现在，每一项都是一条命题：先给出步骤，再给出结论，最后给出证明。证明分为两部分。第一部分：步骤中所用的每一个点都必须存在，为此我们使用公理8或@prop:cir-line-distance。第二部分：结果必须具有所要求的性质，为此我们使用第2至第4章的定理。

要把线段$AB$复制到以端点$E$为起点的射线上，作以$E$为圆心、$AB$为半径的圆。根据尺规公理，这条射线上恰好存在一个点$X$，满足$EX = AB$，且此点在圆上。因此，这个圆与射线恰好有一个公共点，故$EX = AB$。

## 复制一个角

::: proposition prop:cns-copy-angle (作一个角)
设$\angle ABC$为一个角，$ED$为一条射线，取一个半径$r > 0$。以$B$为圆心、半径为$r$的圆与射线$BA$和$BC$分别相交于点$P$和$Q$。以$E$为圆心、半径为$r$的圆与射线$ED$相交于点$X$。以$X$为圆心、半径为$PQ$的圆与以$E$为圆心的圆相交于直线$ED$两侧各一点$Y$，且
$$ \angle XEY = \angle ABC . $$
步骤如@fig:cns-copy-angle所示。
:::

::: figure fig:cns-copy-angle {fig=s16-cns-copy-angle width=0.85}
（a）以$B$为圆心的弧与角的两边分别相交于点$P$和$Q$。（b）以$E$为圆心的同样大小的弧与射线$ED$相交于点$X$，以$X$为圆心、以$PQ$为半径的弧与这条射线相交于点$Y$。三角形$BPQ$和$EXY$全等。
:::

::: proof
根据尺规公理，点$P$、$Q$和$X$存在，这与复制线段时相同。接下来，我们检验公理8关于两圆的条件：以$E$为圆心、半径为$r$的圆，与以$X$为圆心、半径为$PQ$的圆。两圆心之间的距离是$EX = r$。点$P$、$B$、$Q$不共线，因此在三角形$BPQ$中，根据三角不等式，
$$ PQ < BP + BQ = 2r . $$
所以$PQ - r < r$，并且$r - PQ < r$和$r < r + PQ$也成立，因为$PQ > 0$。这就是条件$|r - PQ| < r < r + PQ$，公理8给出直线$ED$两侧各一点$Y$。

三角形$BPQ$和$EXY$满足$BP = EX = r$，$BQ = EY = r$和$PQ = XY$。根据SSS（@thm:cgr-sss），$\triangle BPQ \cong \triangle EXY$，对应关系为$B \to E$，$P \to X$，$Q \to Y$。所以$\angle XEY = \angle PBQ$。因为$P$在射线$BA$上，$Q$在射线$BC$上，故$\angle PBQ = \angle ABC$。
:::

## 平分一条线段和一个角

::: proposition prop:cns-perp-bisector (垂直平分线)
设$AB$为一条线段。以$A$和$B$为圆心、半径为$AB$的两个圆相交于两点$P$和$Q$，这两点分别位于直线$AB$的两侧。直线$PQ$是$AB$的垂直平分线。它与$AB$相交于$AB$的中点$M$（图@fig:cns-bisect (a)）。
:::

::: figure fig:cns-bisect {fig=s16-cns-bisect width=0.85}
(a) 以$A$和$B$为圆心、半径为$AB$的两个圆相交于$P$和$Q$，$PQ$是$AB$的垂直平分线。(b) 以$A$为圆心作弧，得到$AB = AC$。以$B$和$C$为圆心、半径为$BC$的两条弧相交于$BC$之外的点$D$，射线$AD$平分这个角。
:::

::: proof
因为$d = AB$，且两个半径都等于$d$，所以公理8的条件$0 < d < 2d$成立。因此根据@prop:cns-two-circles，恰好有两个公共点$P$和$Q$，分别位于$AB$的两侧。每个点都到$A$和$B$等距：$PA = AB = PB$和$QA = QB$都成立。根据@thm:iso-perp-bisector，这两个点都在$AB$的垂直平分线上。它们是不同的点，所以直线$PQ$就是这条垂直平分线（@cor:iso-two-points）。根据定义，它经过$AB$的中点$M$。
:::

任何大于$\frac12 AB$的半径都同样适用，因为此时$0 < AB < 2r$。不要取小于或等于$\frac12 AB$的半径：此时两圆不相交，或只在$M$处相切。

::: proposition prop:cns-angle-bisector (角的平分线)
设$\angle BAC$为一个角，且$AB = AC$。要作这个角的平分线，以顶点$A$为圆心画一个圆，圆与角的两边分别交于点$B$和$C$。以$B$和$C$为圆心、以$BC$为半径的两个圆有一个公共点$D$，它位于直线$BC$不包含点$A$的一侧。射线$AD$平分$\angle BAC$。
:::

::: proof
根据公理8，点$D$存在：两圆半径都等于$BC$，与@prop:cns-perp-bisector中的情况相同。于是$DB = DC = BC$和$AB = AC$。点$A$和$D$在$BC$的两侧，所以$A \ne D$。根据@cor:iso-two-points，直线$AD$是$BC$的垂直平分线。因此直线$AD$与直线$BC$相交于$BC$的中点$M$，并且只交于此（@thm:prf-lines-meet-once）。

线段$AD$与直线$BC$相交，根据公理3，因为$A$和$D$位于不同侧。这个公共点在两条线上，所以是$M$。因此$M$在$A$和$D$之间，射线$AD$是射线$AM$。由@cor:cgr-isosceles-half可知，$AM$平分$\angle BAC$，在等腰三角形$ABC$中。
:::

这个证明也解决了第二章的@exr:cgr-bisect-construction，那里曾不得不假定两圆相交。把$D$取在$BC$之外，能让证明更简短。点$D$取在$A$的与$A$不同的那一侧，也同样成立（@exr:cns-same-side）。

## 垂线与平行线

::: proposition prop:cns-perpendiculars (垂线)
设$\ell$为一条直线，$P$为一个点。

（a）若$P$在$\ell$上，取$\ell$上的点$A \ne P$。以$P$为圆心、过$A$的圆再次与$\ell$相交于点$B$。线段$AB$的垂直平分线是过$P$且垂直于$\ell$的直线。

(b) 如果$P$不在$\ell$上，取$\ell$上的点$X$和半径$r > PX$。以$P$为圆心、$r$为半径的圆与$\ell$相交于两点$A$和$B$。线段$AB$的垂直平分线是$P$到$\ell$的垂线（见@fig:cns-perp-parallel(a)）。
:::

::: figure fig:cns-perp-parallel {fig=s16-cns-perp-parallel width=0.85}
(a) 以$P$为圆心的圆与$\ell$交于$A$和$B$，$AB$的垂直平分线$PQ$是从$P$到$\ell$的垂线。(b) 直线$m$垂直于$\ell$，且$n$在$P$处垂直于$m$。那么$n$平行于$\ell$。
:::

::: proof
（a）根据尺规公理，与射线$PA$相反的射线上有某点$B$，满足$PB = PA$。因此$P$是$AB$的中点。线段$AB$的垂直平分线经过$P$，且垂直于$AB$，即垂直于$\ell$。由@thm:prf-perpendicular-unique可知，它是过$P$且垂直于$\ell$的垂线。

(b) 点$X$在$\ell$的内部，因为$PX < r$。所以根据@prop:cir-line-distance，直线$\ell$与该圆相交于两点$A$和$B$（图@fig:cns-perp-parallel (a)）。于是$PA = PB = r$，因此$P$在线段$AB$的垂直平分线上（@thm:iso-perp-bisector）。这条直线经过$P$，且垂直于$\ell$。根据@thm:pll-perpendicular-exists，它就是$P$到$\ell$的垂线。
:::

在（b）中，我们用@prop:cns-perp-bisector作$AB$的垂直平分线。其两个交点$P$和$Q$之一可能恰好是给定的点$P$；直线相同。

::: proposition prop:cns-parallel (过一点作一条平行线)
设$\ell$为一条直线，$P$为不在$\ell$上的一个点。通过@prop:cns-perpendiculars(b)构造从$P$到$\ell$的垂线$m$，再通过@prop:cns-perpendiculars(a)在$P$处作$m$的垂线$n$。则$n$是经过$P$且平行于$\ell$的直线。
:::

::: proof
直线$m$是$\ell$和$n$的一条截线，并且与它们都成直角（@fig:cns-perp-parallel(b)）。所以$m$处的内错角都是$90^\circ$，它们相等。根据@thm:pll-alternate-parallel，$n$平行于$\ell$。由平行公理，过$P$且与$\ell$平行的直线只有这一条。
:::

S12 用另一种方法作平行线：复制经过$P$的直线与$\ell$所成的角，使两条直线形成相等的同位角。它的证明与平行线判定定理（@cor:pll-corresponding-parallel）相同，只是用@prop:cns-copy-angle代替垂线。

::: check chk:cns-basic
1. 在@prop:cns-copy-angle中，哪个定理说明复制的角大小相同？
2. 要平分一条 6 厘米长的线段，能否使用半径为 3 厘米的圆？能否使用半径为 4 厘米的圆？
3. 为什么@prop:cns-parallel的直线$n$与$\ell$平行？为什么经过$P$没有其他平行线？
:::
