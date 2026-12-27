---
title: 等角对等边
---

在第二章中，我们证明了等腰三角形的底角相等（@thm:cgr-base-angles）。它的逆命题是：有两个角相等的三角形有两条边相等。在第一章中我们看到，逆命题可能是假的，所以需要单独证明。这里逆命题成立，证明用的思想和帕普斯证明底角定理时一样：把三角形与自身对应。

::: theorem thm:iso-converse (等角对等边)
如果一个三角形的两个角相等，那么它们所对的边也相等。用符号表示：在$\triangle ABC$中，若$\angle B = \angle C$，则$AC = AB$。
:::

证明把三角形与自身按另一种顺序对应，如@fig:iso-converse所示。

::: figure fig:iso-converse {fig=s16-iso-converse width=0.7}
(a) 一个三角形，其中$\angle B = \angle C$。(b) 同一个三角形，按$A$、$C$、$B$的顺序命名。对应关系$A \leftrightarrow A$、$B \leftrightarrow C$、$C \leftrightarrow B$符合角边角条件，所以第一个三角形的边$AB$与第二个三角形的边$AC$对应。
:::

::: proof
已知：$\triangle ABC$中$\angle B = \angle C$，如@fig:iso-converse所示。求证：$AB = AC$。

我们把$\triangle ABC$与$\triangle ACB$比较。这是同一个三角形，只是按另一种顺序读。

| 命题 | 理由 |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | 已知 |
| 2. $BC = CB$ | 同一条线段 |
| 3. $\angle ACB = \angle ABC$ | 由1交换左右次序得到 |
| 4. $\triangle ABC \cong \triangle ACB$ | 由1、2、3和ASA（@thm:cgr-asa），对应关系为$A \leftrightarrow A$、$B \leftrightarrow C$、$C \leftrightarrow B$ |
| 5. $AB = AC$ | 4：全等三角形的对应边相等 |

第4行中，第一个三角形$B$处的角与第二个三角形$C$处的角对应，而且两个角都夹着边$BC$。这正是ASA的条件。
:::

如果第4行的对应关系看起来奇怪，可以在描图纸上临摹一个三角形，翻面后叠在第一个三角形上。副本的顶点$B$落在$C$上，$C$落在$B$上。这个证明不用纸也能说明同样的事实。

底角定理和它的逆定理合在一起，得到一条“当且仅当”的结论。

::: corollary cor:iso-iff (等腰，当且仅当两个角相等)
一个三角形有两条相等的边，当且仅当它有两个相等的角。相等的角分别对着相等的边。
:::

::: corollary cor:iso-equilateral (等边与等角)
一个三角形是等边三角形，当且仅当它的三个角相等。这时每个角都是$60^\circ$。
:::

::: proof
如果$AB = BC = CA$，则$\angle C = \angle A$因为$AB = BC$，且$\angle A = \angle B$因为$BC = CA$，由@thm:cgr-base-angles。如果$\angle A = \angle B = \angle C$，则$BC = CA$和$CA = AB$由@thm:iso-converse。在两种情况下，三个角相等且总和为$180^\circ$由@thm:pll-angle-sum，所以每个角是$60^\circ$。
:::

## 从顶点引出的线

在等腰三角形$ABC$中，$AB = AC$，两条等边的公共顶点$A$叫顶角，$BC$叫底边。经过$A$的四条线各有名称。$\angle A$的平分线把这个角分成两半。从$A$引出的中线连到$BC$的中点$M$。从$A$引出的高是经过$A$且垂直于$BC$的直线。$BC$的垂直平分线经过$M$，且垂直于$BC$。一般的三角形中，这四条线互不相同。等腰三角形中，它们是同一条线。

::: proposition prop:iso-apex-line (从顶点引出的一条线)
设$AB = AC$，设$M$为$BC$的中点。则直线$AM$平分$\angle BAC$且垂直于$BC$。因此，顶角的角平分线、从顶点引出的中线、从顶点引出的高线以及底边的垂直平分线都是同一条直线。
:::

::: proof
第一句话是@cor:cgr-isosceles-half，在第二章用SSS证明。所以$AM$平分$\angle BAC$，并且在$BC$的中点处垂直于它。这四条线各自唯一：角平分线的唯一性由@exr:prf-bisector-unique保证，中线的唯一性由公理1保证，高的唯一性由@thm:pll-perpendicular-exists保证，垂直平分线的唯一性由@thm:prf-perpendicular-unique保证。直线$AM$同时具有这四个性质，所以它既是这四条线。
:::

::: example ex:iso-angles (等腰三角形的角)
（a）一个等腰三角形的顶角是$40^\circ$。两个底角相等，三个角的和是$180^\circ$，所以每个底角是$\frac{180^\circ - 40^\circ}{2} = 70^\circ$。

（b）在$\triangle PQR$中，$\angle P = 50^\circ$，$\angle Q = 80^\circ$。那么$\angle R = 180^\circ - 50^\circ - 80^\circ = 50^\circ = \angle P$。由@thm:iso-converse可知，与$P$和$R$相对的边相等：$QR = PQ$。这个三角形是等腰三角形，尽管没有给出任何边长。
:::

::: example ex:iso-two-column (逆命题的证明)
已知：在$\triangle ABC$中$AB = AC$，点$D$在$AB$上，点$E$在$AC$上，且$\angle ADE = \angle ABC$，$\angle AED = \angle ACB$。求证：$AD = AE$。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | 已知$AB = AC$，以及@thm:cgr-base-angles |
| 2. $\angle ADE = \angle AED$ | 已知和第1条 |
| 3. $AD = AE$ | 由第2条，以及@thm:iso-converse在$\triangle ADE$中 |

这个证明在一个三角形中用了底角定理，在另一个三角形中用了它的逆定理。这种模式很常见。
:::

::: pitfall pit:iso-wrong-sides (相等的边对着相等的角)
在$\triangle ABC$中，已知$\angle B = \angle C$，一名学生写道：“所以$AB = BC$。”相等的边是相等的角所对的边：$AC$对着$B$，$AB$对着$C$。所以$AC = AB$。要找某个角的对边，就取该角的顶点以外的两个字母。
:::

::: check chk:iso-converse
1. 在$\triangle XYZ$中，$\angle X = \angle Z = 72^\circ$。哪两条边相等？求$\angle Y$。
2. 一个等腰三角形的一个底角是$35^\circ$。求它的顶角。
3. 一个三角形的三个角分别是$(2x)^\circ$、$(x + 35)^\circ$和$(x + 5)^\circ$。求$x$，并说明该三角形是否为等腰三角形。
4. 在$\triangle ABC$中，$AB = AC$。$\angle A$的平分线交$BC$于点$D$，$BC = 10$厘米。求$BD$和$\angle ADB$。
:::
