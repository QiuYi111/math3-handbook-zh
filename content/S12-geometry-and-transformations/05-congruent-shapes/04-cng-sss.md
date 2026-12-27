---
title: 三条边，以及不成立的判定方法
---

本章开头表明，三根杆搭成的三角形能保持形状。三条边确定一个三角形。下面我们证明这一点，并用它解释第三章的作图。

## 三条边

::: theorem thm:cng-sss (SSS判定法)
设$ABC$和$DEF$是三角形，且
$$
AB = DE, \qquad BC = EF, \qquad CA = FD.
$$
那么$ABC \cong DEF$。
:::

@thm:cng-sss的内容就是**SSS判定法**。它的证明用到@thm:cng-equidistant，所以排在等腰三角形之后。@fig:cng-sss-proof画出了证明的思路。

::: figure fig:cng-sss-proof {fig=s12-cng-sss-proof width=0.85}
（a）两个各有三对相等边的三角形。（b）移动之后，$A$在$D$上，$B$在$E$上。如果$C'$不等于$F$，直线$DE$就会是$C'F$的垂直平分线，但图中的虚线平分线不经过$D$和$E$。
:::

::: proof
完成@thm:cng-sas证明的第1到第3步。这些步骤只用到$AB = DE$。现在$A$在$D$上，$B$在$E$上，$C$落在点$C'$处，与$F$在直线$DE$的同一侧。移动保持长度，所以
$$
DC' = AC = DF, \qquad EC' = BC = EF.
$$
假设$C' \ne F$。那么$D$到$C'$和到$F$的距离相等，所以根据@thm:cng-equidistant，$D$在$C'F$的垂直平分线上。同样，$E$也在这条线上。两个不同的点确定一条直线，所以直线$DE$是$C'F$的垂直平分线。但线段$C'F$与其垂直平分线相交于它的中点，所以$C'$和$F$在直线$DE$的两侧。这与事实不符，所以$C' = F$。和@thm:cng-sas的证明一样，这些变换把$ABC$变到$DEF$上。
:::

::: example ex:cng-rigid (为何三角形框架能保持其形状)
在本章开头，三根杆搭成的框架保持了形状，四根杆搭成的框架却不能。用SSS判定法解释这一点。

第一步：这些杆固定了三角形的三条边。框架能变成的任何形状都有这三条边。

步骤2. 根据@thm:cng-sss，每一个这样的形状都与第一个形状全等。因此角度不会改变，框架保持其形状。

第三步：四条边不能确定一个四边形。本章开头的正方形和被推歪的菱形有四条相同的边，但角不同。沿一条对角线加一根杆，就把框架分成两个三角形，每个三角形都保持形状。所以建筑工人会在大门和屋顶框架中加对角线支撑杆。
:::

## 为何这些作图有效

第三章给出了几项作图，并承诺给出证明。本章的判定法就能给出这些证明。

@ex:ruc-copy-angle中的复制角作图中，三角形$OAB$和$PA'B'$有三条相等的边。由@thm:cng-sss可知它们全等，由@prop:cng-parts可知$P$处的角等于$O$处的角。这就证明了@prop:ruc-copy-angle。

@ex:ruc-angle-bisector中的角平分线作图得到三角形$OAC$和$OBC$，它们满足$OA = OB$、$AC = BC$，且有公共边$OC$。由@thm:cng-sss得$OAC \cong OBC$，所以角$AOC$和$BOC$相等。射线$OC$把这个角平分。

@ex:ruc-perp-bisector中的垂直平分线作图得到两个点$P$和$Q$，它们到$A$的距离都等于到$B$的距离。由@thm:cng-equidistant可知两点都在垂直平分线上，所以直线$PQ$就是垂直平分线。

@prop:mov-find-centre中求旋转中心的方法依据的是@prop:ruc-equidistant。现在@thm:cng-equidistant证明了这个命题，所以这个方法也得到了证明。

## 不成立的判定方法

三角形的三个元素并不总能确定它。@fig:cng-not-tests画出了两种情况。

::: figure fig:cng-not-tests {fig=s12-cng-not-tests width=0.9}
（a）两个三角形的角都是$40^\circ$、$60^\circ$和$80^\circ$，但大小不同。（b）三角形$ABC$和$ABC'$满足$AB = 6$、$\angle A = 30^\circ$和$BC = BC' = 4$，但它们不全等。
:::

三个角相等不能判定两个三角形全等。把一个三角形放大后，各角不变，但边变长了。第6章研究这样的三角形对：它们形状相同，但大小不同。

两边及其中一边所对的角不能判定全等。在@fig:cng-not-tests(b)中，以$B$为圆心、半径为4的圆与角的一边相交于$A$两点。所以有两个不同的三角形满足给定的条件。你在@fig:ruc-ssa中见过这种情况。

两个角及其中一边所对的边可以判定全等。根据第二章的@thm:asum-triangle-sum，三角形的三个内角之和为$180^\circ$。所以，如果一个三角形的两个角等于另一个三角形的两个角，那么它们的第三个角也相等。此时，已知的边在两个相等的角之间，因此@thm:cng-asa适用。我们称这个判定方法为AAS。

::: pitfall pit:cng-ssa (SSA 并不是一项测试。)
一名学生看到$AB = DE$、$BC = EF$和$\angle A = \angle D$，就写下“由SAS得三角形全等”。但角$A$不在边$AB$和$BC$之间。这个角必须是两条已知边的夹角。
:::

上表归纳了这些判定方法。

| 已知相等的部分 | 全等？ | 理由 |
| --- | --- | --- |
| 三条边（SSS） | 是 | @thm:cng-sss |
| 两边及它们的夹角（SAS） | 是 | @thm:cng-sas |
| 一边及其两端的角（ASA） | 是 | @thm:cng-asa |
| 两个角及另一条非夹边（AAS） | 是 | 三角形内角和与ASA |
| 三个角（AAA） | 不一定 | @fig:cng-not-tests(a) |
| 两边及其中一边所对的角（SSA） | 不一定 | @fig:cng-not-tests(b) |

::: check chk:cng-sss
1. 两个三角形的边长都是5、6、7，它们全等吗？适用哪种判定方法？
2. 在三角形$ABC$和$DEF$中，$\angle A = \angle D = 50^\circ$，$\angle B = \angle E = 70^\circ$且$BC = EF$。它们全等吗？为什么？
3. 画两个内角分别为$90^\circ$、$45^\circ$和$45^\circ$但互不全等的三角形。
:::
