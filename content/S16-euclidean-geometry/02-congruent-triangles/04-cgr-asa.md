---
title: ASA判定
---

三角形的两个角有一条公共边。在三角形$ABC$中，顶点$A$和$B$处的两个角都以$AB$为一条边。我们把$AB$叫做角$\angle A$和角$\angle B$的**夹边**。

假设你知道三角形的一条边和这条边两端处的角。画出这条边，再在它的同一侧画出这两个角。两条另外的边会相交于一点，这就是第三个顶点。所以看起来，再次是这些条件决定了三角形。这一次，我们可以用SAS来证明。

::: theorem thm:cgr-asa (角边角)
设$ABC$和$DEF$为三角形，
$$ \angle A = \angle D, \qquad AB = DE, \qquad \angle B = \angle E. $$
那么$\triangle ABC \cong \triangle DEF$。
:::

证明的思路在于@fig:cgr-asa。我们不知道$AC = DF$，因此我们构造一个点$C'$，使其具有这一性质，然后我们证明$C'$就是点$F$。

::: figure fig:cgr-asa {fig=s16-cgr-asa width=0.87}
ASA的证明。(a) 已知：边$AB$和它两端的角。(b) 射线$DF$上的点$C'$，且$DC' = AC$。证明会说明$C'$不可能像图中那样落在$F$之外：$C' = F$。
:::

::: proof
看@fig:cgr-asa。

| 命题 | 原因 |
| --- | --- |
| 1. 射线$DF$上有一点$C'$使$DC' = AC$ | 尺规公理，@def:prf-axiom-ruler |
| 2. $\angle EDC' = \angle EDF = \angle BAC$ | $C'$在射线$DF$上；已知 |
| 3. $DE = AB$ | 已知 |
| 4. $\triangle ABC \cong \triangle DEC'$ | SAS，@def:cgr-axiom-sas，用1、2和3 |
| 5.$\angle DEC' = \angle ABC = \angle DEF$ | 4 的对应部分；已知 |
| 6.$C'$和$F$位于直线$DE$的同侧 | 它们位于$D$引出的一条射线上，@lem:prf-ray-one-side |
| 7. 射线$EC'$和射线$EF$是同一条射线 | 5 和 6：在直线$DE$的一侧，从$E$出发只有一条射线与$ED$构成这个角，@def:prf-axiom-protractor |
| 8.$C' = F$ | $C'$和$F$位于直线$DF$上，也位于直线$EF$上，而这两条直线只交于一点，@thm:prf-lines-meet-once |
| 9. $\triangle ABC \cong \triangle DEF$ | 4 和 8 |
:::

第8行中，直线$DF$和$EF$是不同的直线，因为$D$、$E$和$F$是三角形的三个顶点。

所以，SAS连同第1章的公理一起证明了ASA。从现在起，我们可以像用SAS一样放心地用ASA。

::: example ex:cgr-river
一名士兵站在河岸上的点$S$，想知道到对岸点$T$的距离$ST$。他没有工具。他站直身体，眼睛在$S$上方的点$E$。他歪着头，直到帽檐落在通往$T$的视线上。然后他转过身，保持头部倾斜度不变，记下沿帽檐方向看去时，自己这岸上的点$U$。他步测距离$SU$。这就是河的宽度。

为什么这有效？地面是平的，士兵站得笔直，所以$\angle EST = \angle ESU = 90^\circ$。他倾斜的角度相同，所以$\angle SET = \angle SEU$。边$ES$是公共边，并且它是顶点$E$和$S$处两个角的夹边。由ASA，$\triangle EST \cong \triangle ESU$，对应关系是$E \to E$、$S \to S$和$T \to U$。所以$ST = SU$。
:::

还有第四种判定法AAS（角角边），用的是两个角和其中一条边的对角（即这条边不在两角之间）。它也成立，但证明需要三角形的内角和定理，这要到第3章才证明。现在，边不在两角之间还不够用。

::: check chk:cgr-asa
1. 在三角形$KLM$中，指出角$\angle K$和角$\angle M$的夹边。
2. 在三角形$ABC$和$PQR$中，已知$\angle B = \angle Q$、$BC = QR$和$\angle C = \angle R$。写出ASA给出的全等关系。
3. 在ASA的证明中，为什么$C'$要取在射线$DF$上，而不能取在直线$DF$上的任意一点？
:::
