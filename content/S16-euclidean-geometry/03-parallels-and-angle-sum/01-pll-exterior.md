---
title: 外角不等式
---

在本节和下一节中，我们只使用公理1到公理5。这里证明的一切，都不依赖任何关于平行线的公理。公理1到公理5构成的几何有一个名字，叫*中立几何*，因为它对平行线问题不偏袒任何一方。

设$ABC$是一个三角形。把边$BC$经过$C$延长到点$D$，使$C$在$B$和$D$之间。角$\angle ACD$在三角形外，挨着三角形在$C$处的角。

::: definition def:pll-exterior-angle (外角与不相邻的内角)
设$ABC$为一个三角形，设$D$为一点，且$C$位于$B$与$D$之间。角$\angle ACD$是三角形在$C$处的外角。三角形在另外两个顶点处的角$\angle A$和$\angle B$是这个外角的**不相邻内角**。
:::

角$\angle ACB$和角$\angle ACD$构成一个邻补角，因此由@def:prf-axiom-protractor可得
$$ \angle ACB + \angle ACD = 180^\circ. $$ {#eq:pll-linear-pair}
每个顶点都有两个外角，分居两侧，它们是对顶角。因此由@thm:prf-vertical-angles可知它们相等，取哪一个都一样。

S12 表明外角等于两个不相邻内角之和。这个命题需要平行公设，我们在@sec:pll-angle-sum中证明。没有平行公设，我们仍能证明一个不等式。它源于欧几里得《几何原本》第一卷命题16@heath1908。

::: theorem thm:pll-exterior-inequality (外角不等式)
三角形的一个外角大于它的每个不相邻内角。
:::

证明思路见@fig:pll-exterior-proof。借助$AC$的中点$M$，把$A$处的角复制到顶点$C$，可以看出复制出的角完全落在外角内。

::: figure fig:pll-exterior-proof {fig=s16-pll-exterior-proof width=0.6}
外角不等式的证明。$M$是$AC$的中点，$E$在射线$BM$上，且$ME = BM$。三角形$ABM$和$CEM$全等，所以两个涂色角相等，而$C$处的涂色角是外角$\angle ACD$的一部分。
:::

::: proof
我们证明$\angle ACD > \angle A$。设$M$为$AC$的中点，设$E$为射线$BM$上位于$M$之外的点，且$ME = BM$。这两个点的存在性由@def:prf-axiom-ruler保证。

| 步骤 | 理由 |
| --- | --- |
| 1. $AM = CM$ | $M$是$AC$的中点 |
| 2. $BM = EM$ | $E$的选择 |
| 3. $\angle AMB = \angle CME$ | 对顶角，@thm:prf-vertical-angles |
| 4. $\triangle AMB \cong \triangle CME$ | 1, 3, 2 和 SAS，@def:cgr-axiom-sas |
| 5. $\angle BAM = \angle ECM$ | 由 4，全等三角形的对应部分相等 |
| 6. $E$在角$\angle ACD$内部 | 见下文 |
| 7. $\angle ACD = \angle ACE + \angle ECD$ | 由 6 和角的加法，@def:prf-axiom-protractor |
| 8. $\angle ACD > \angle ACE = \angle A$ | 由 7、5，以及$\angle ECD > 0$ |

第6步需要一个理由，因为图形可能会误导我们。线段$BE$与直线$AC$相交于$M$，所以$B$和$E$位于该直线$AC$的两侧。线段$BD$与直线$AC$相交于$C$，因此$B$和$D$也位于该直线的两侧。由@def:prf-axiom-plane可知，$E$和$D$在直线$AC$的同一侧。接下来，线段$AM$不与直线$BC$相交，因为直线$AC$仅与直线$BC$相交于$C$，且$C$不在$A$与$M$之间。因此，$M$与$A$在直线$BC$的同一侧。线段$ME$也不与直线$BC$相交，因为直线$BM$仅与直线$BC$相交于$B$，且$B$不在线段$ME$上。因此，$E$与$M$在同一侧，即$A$所在的一侧。位于$CA$一侧且与$D$同侧、同时位于$CD$一侧且与$A$同侧的点，在角$\angle ACD$内部。

对于另一个不相邻的内角$\angle B$，用外角$\angle BCF$，其中$F$在$CA$的反向延长线上。同样的证明，改用$BC$的中点为中点，得到$\angle BCF > \angle B$。角$\angle BCF$和$\angle ACD$是对顶角，所以$\angle ACD > \angle B$也成立。
:::

这个不等式有两个直接的推论。

::: corollary cor:pll-two-angles (一个三角形的两个角)
任意两个角的和小于$180^\circ$。
:::

::: proof
取三角形$ABC$在$A$和$C$处的角，以及$C$处的外角$\angle ACD$。由@thm:pll-exterior-inequality得$\angle A < \angle ACD$。两边同加$\angle ACB$，并利用@eq:pll-linear-pair：$\angle A + \angle ACB < \angle ACD + \angle ACB = 180^\circ$。三角形的任意两个角，都是某个顶点处的角与该顶点外角的一个不相邻内角，所以同样的论证适用于每一对角。
:::

::: corollary cor:pll-one-obtuse (至多一个不是锐角的角)
一个三角形至多有一个直角或钝角。特别地，等腰三角形的底角是锐角。
:::

::: proof
如果两个角都大于或等于$90^\circ$，那么它们的和至少为$180^\circ$，与@cor:pll-two-angles相矛盾。等腰三角形的底角相等由@thm:cgr-base-angles可知。如果它们不是锐角，那么三角形将有两个角大于或等于$90^\circ$。
:::

::: example ex:pll-point-on-side
设$D$为三角形$ABC$的边$BC$上的一点，位于$B$与$C$之间。我们证明$\angle ADC > \angle ABC$。在三角形$ABD$中，点$C$在射线$BD$上，位于$D$之外。所以$\angle ADC$是三角形$ABD$在$D$处的外角，而$\angle ABD = \angle ABC$是它的一个不相邻内角。由@thm:pll-exterior-inequality得$\angle ADC > \angle ABC$。
:::

::: example ex:pll-no-two-perpendiculars
我们证明：过直线$\ell$外一点$P$，垂直于$\ell$的直线只有一条。假设两条这样的直线分别与$\ell$交于$F$和$G$两点。那么三角形$PFG$在$F$和$G$处有两个直角。这与@cor:pll-one-obtuse矛盾。我们在@sec:pll-alternate中还会用到这个事实。
:::

::: pitfall pit:pll-inequality-not-sum (更大不等于和)
外角不等式说明$\angle ACD$大于$\angle A$，也大于$\angle B$。它并没有说明$\angle ACD = \angle A + \angle B$。这个等式成立，但它的证明需要公理6。在@sec:pll-angle-sum之前，证明中只能使用不等式。
:::

::: remark rem:pll-sphere (在球面上该不等式不成立)
在地球表面，把“直线”看作大圆，例如赤道和过两极的圆。取一个三角形，一个顶点在北极，另两个顶点在赤道上，相距四分之一圈。它的三个角都是$90^\circ$，所以赤道上任一顶点处的外角是$90^\circ$，它不大于赤道上另一个顶点处的内角。上述证明失效，是因为两条大圆相交于球面上相对的两点，公理1在这里不成立。这样证明中的点$E$就可能落在错误的一侧。
:::

::: check chk:pll-exterior
1. 一个三角形的外角是$70^\circ$。关于两个远端内角，你能说些什么？同一顶点的内角是多少？
2. 一个三角形可以有角$95^\circ$和角$90^\circ$吗？请根据定理回答。
3. 在@fig:pll-exterior-proof中，哪个三角形与$\triangle ABM$全等？写出对应顶点的匹配关系。
:::
