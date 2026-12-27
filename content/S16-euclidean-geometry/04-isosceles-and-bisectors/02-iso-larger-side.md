---
title: 较大的边和较大的角
---

相等的边所对的角相等。如果两条边不相等呢？画一个又长又窄的三角形，最大的角对着最长的边。本节证明这一点及其逆命题。这个证明来自欧几里得（第一卷，命题18和19 [@heath1908]），主要步骤是第三章的外角不等式。

::: theorem thm:iso-larger-side (较大的边对着较大的角)
设$ABC$是一个三角形。

（a）如果$AC > AB$，那么$\angle B > \angle C$。

（b）如果 $\angle B > \angle C$，那么 $AC > AB$。
:::

用文字说：三角形的两条边中，较长的一条对着较大的角；两个角中，较大的一个对着较长的边。@fig:iso-larger-side展示了（a）的证明思路。

::: figure fig:iso-larger-side {fig=s16-iso-larger-side width=0.5}
$AC > AB$，所以$AC$上满足$AD = AB$的点$D$在$A$和$C$之间。三角形$ABD$是等腰三角形，$\angle ADB$是$\triangle BDC$的外角。
:::

::: proof
（a）已知$AC > AB$。在射线$AC$上有点$D$，使$AD = AB$（公理2）。因为$AD = AB < AC$，点$D$在$A$和$C$之间，如@fig:iso-larger-side所示。我们来比较三个角。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle ABD = \angle ADB$ | 在$\triangle ABD$中$AB = AD$，以及@thm:cgr-base-angles |
| 2. $\angle ADB > \angle C$ | $\angle ADB$是$\triangle BDC$的外角，$C$是它的不相邻内角：@thm:pll-exterior-inequality |
| 3. $D$在$\angle ABC$的内部 | $D$在$A$和$C$之间 |
| 4. $\angle ABC = \angle ABD + \angle DBC > \angle ABD$ | 3，以及公理 4 (c) |
| 5. $\angle ABC > \angle ADB > \angle C$ | 由4、1和2 |

所以 $\angle B > \angle C$。

（b）已知$\angle B > \angle C$。我们用反证法证明$AC > AB$，所以假设$AC \le AB$。分两种情况。如果$AC = AB$，那么由@thm:cgr-base-angles得$\angle B = \angle C$。如果$AC < AB$，那么由（a）得$\angle C > \angle B$，把$B$和$C$互换。两种情况都与$\angle B > \angle C$矛盾。所以$AC > AB$。
:::

第3行需要一点说明。由@lem:prf-ray-one-side，$A$和$C$之间的点在直线$BA$的与$C$同侧，也在直线$BC$的与$A$同侧。以后我们用到关于三角形内部的这类事实时，不再说明。

第（b）部分展示了一种证明逆命题的常见方法。两条线段有三种可能的关系：较短、相等或较长。如果其中两种情况导致矛盾，那么第三种情况必然成立。这种方法在后续章节中也用于证明逆命题。

::: corollary cor:iso-longest-side (最长的边)
在直角三角形中，斜边比两条直角边都长。在钝角三角形中，钝角所对的边是最长的边。
:::

::: proof
由@thm:pll-angle-sum，三个角的和是$180^\circ$。如果其中一个角是$90^\circ$或更大，那么另外两个角的和至多是$90^\circ$，所以它们都小于$90^\circ$，也都小于第一个角。由@thm:iso-larger-side(b)，第一个角所对的边比另外两条边都长。
:::

::: example ex:iso-order (给边和角排序)
（a）三角形$PQR$中，$\angle P = 35^\circ$，$\angle Q = 65^\circ$。那么$\angle R = 80^\circ$。角按从小到大排列为$P$、$Q$、$R$，所以边按从小到大排列为它们所对的边：$QR < PR < PQ$。

（b）一个三角形的三边长分别为$AB = 5$、$BC = 7$和$CA = 9$。最长边$CA$对着$B$，最短边$AB$对着$C$。所以$\angle C < \angle A < \angle B$。
:::

::: example ex:iso-inside-base (从顶点到底边的线段)
在$\triangle ABC$中，$AB = AC$，点$D$在$B$和$C$之间。我们证明$AD < AB$。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle ADB > \angle C$ | $\angle ADB$是$\triangle ADC$的外角：@thm:pll-exterior-inequality |
| 2. $\angle C = \angle B$ | $AB = AC$，以及@thm:cgr-base-angles |
| 3. $\angle ADB > \angle B$ | 1 和 2 |
| 4. $AB > AD$ | 由3，以及$\triangle ABD$中的@thm:iso-larger-side(b) |

所以，从顶点到底边内部一点的每条线段，都比两条相等的边短。@exr:iso-cevian-shorter要求在任何三角形中证明同样的事实。
:::

::: pitfall pit:iso-proportional (更大，但不成比例)
@thm:iso-larger-side比较大小。它并未说明边与角成比例。沿从顶点到对边中点的线段将等边三角形切成两半。每一半的角分别为$30^\circ$、$60^\circ$和$90^\circ$（@cor:iso-equilateral和@prop:iso-apex-line）。其最长边是等边三角形的一条边，最短边是其中一条边的一半，因此最长边是最短边的两倍。但最大的角是最小角的三倍。该定理仅给出顺序，除此之外无更多内容。
:::

::: check chk:iso-larger-side
1. 在$\triangle ABC$、$\angle A = 72^\circ$和$\angle B = 54^\circ$中。哪条边最长？哪两条边相等？
2. 一个三角形的三条边长为4、6和8。根据对边的长度，说出最大的角。
3. 在$\triangle KLM$、$KL = 7$、$LM = 7$和$KM = 9$中。哪些角相等？哪个角最大？
:::
