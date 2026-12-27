---
title: 全等
---

第三组公理包含两个未定义的关系：线段的全等和角的全等。两者均写作$\cong$。我们用$AB \cong CD$表示线段，用$\angle ABC \cong \angle DEF$表示角。

::: definition def:hax-congruence (全等公理)
全等的公理是以下六个陈述。

- C1：对每条线段$AB$和每条以$C$为顶点的射线$r$，在$r$上恰有一点$D \ne C$，使$AB \cong CD$。
- C2：线段的全等是一种等价关系。
- C3：如果$B$在$A$和$C$之间，$E$在$D$和$F$之间，也在$AB \cong DE$和$BC \cong EF$之间，则$AC \cong DF$。
- C4：设$\angle BAC$为一个角，$r$是一条以$D$为顶点的射线，$H$是直线$r$的一边。则存在唯一一条以$D$为顶点且位于边$H$上的射线$s$，使得射线$r$与$s$所成的角与$\angle BAC$全等。
- C5：角的合同关系是等价关系。
- C6（SAS）：如果$AB \cong DE$、$AC \cong DF$和$\angle BAC \cong \angle EDF$，那么也具有$BC \cong EF$、$\angle ABC \cong \angle DEF$和$\angle ACB \cong \angle DFE$。
:::

::: lean def:hax-congruence
:::

C1 和 C4 表明，我们可以在一个射线上截取一段线段或一个角，且结果是唯一的。C3 增加了关于线段的内容。两个三角形 $ABC$ 和 $DEF$ 在以下条件下全等，$ABC \cong DEF$：它们的三组对应边和三组对应角分别相等且顺序一致。因此，C6 表明，两边及其夹角可以唯一确定一个三角形，如图 @fig:hax-sas 所示。

::: figure fig:hax-sas {fig=g2-hax-sas width=1}
SAS公理。标记显示$AB \cong DE$、$AC \cong DF$和$\angle BAC \cong \angle EDF$。该公理则得出$BC \cong EF$，以及另外两对角的全等。
:::

欧几里得通过将一个三角形移动到另一个三角形上证明了边角边（SAS）定理。希尔伯特将其作为公理提出，而@sec:hax-cartesian表明这一点是必要的：在边角边不成立的平面中，其他公理依然成立。

::: definition def:hax-hilbert-plane (希尔伯特平面)
**希尔伯特平面** 是一种具有顺序关系和两个全等关系的射影几何，满足公理 I1 到 I3、B1 到 B4 以及 C1 到 C6。
:::

::: lean def:hax-hilbert-plane
:::

在希尔伯特平面中，许多初等几何命题需要证明，而其中一些证明较长。我们使用以下这些结论，并参考@hartshorne2000第2章获取其证明。角度可以相加和比较，就如同线段可以相加和比较一样。当点$D$位于$\angle BAC$的内部时，角度$\angle \alpha$小于角度$\angle BAC$当且仅当$\angle \alpha \cong \angle BAD$。对于两个角度，要么其中一个较小，要么它们全等。如果两个角构成一条直线，例如$\angle ABD$和$\angle DBC$，且$B$位于$A$与$C$之间，则这两个角互为补角；全等角的补角也全等，对顶角全等。一个直角是与它的补角全等的角。每条线段都有一个中点，且从任意一点可以作一条垂直于给定直线的直线@hartshorne2000第10节。

## 全等判定

::: theorem thm:hax-isosceles (等腰三角形)
在一个三角形$ABC$中，$AB \cong AC$处的两个角相等。三角形$B$和$C$处的角相等。
:::

::: proof
将三角形$ABC$与同一个三角形逆读为$ACB$。我们有$AB \cong AC$，$AC \cong AB$，且$\angle BAC$与$\angle CAB$是同一个角。因此，SAS得出$\angle ABC \cong \angle ACB$。
:::

::: lean thm:hax-isosceles
:::

欧几里得在本命题I.5的证明中需要额外的线条和更多的三角形。上述证明是将三角形与自身进行比较。

::: theorem thm:hax-asa (角边角（ASA）) {lean="none: the proof is long and is left to a later pass"}
如果$\angle BAC \cong \angle EDF$，$AB \cong DE$和$\angle ABC \cong \angle DEF$，那么三角形$ABC$和$DEF$全等。
:::

::: proof
由C1可知，射线从$D$经$F$上存在一点$F'$，满足$DF' \cong AC$。三角形$ABC$与$DEF'$满足SAS，因为$\angle EDF'$是角$\angle EDF$。所以$\angle DEF' \cong \angle ABC \cong \angle DEF$。点$F$与$F'$位于直线$DE$的同侧，因为它们在从$D$出发的一条射线上。由C4中的唯一性可知，从$E$经$F$和经$F'$的两条射线相等。因此，点$F'$在直线$EF$上，也在直线$DF$上。这两条直线仅交于点$F$，所以$F' = F$，且$DF \cong AC$。现在SAS可推出其余结论。
:::

::: theorem thm:hax-sss (边边边（SSS）) {lean="none: the proof is long and is left to a later pass"}
如果$AB \cong DE$，$BC \cong EF$和$CA \cong FD$，那么三角形$ABC$和$DEF$全等。
:::

::: proof
在不包含$C$的直线$AB$一侧，C4 和 C1 给出一个点$G$，该点满足$\angle BAG \cong \angle EDF$和$AG \cong DF$。由SAS可知$ABG \cong DEF$，因此$BG \cong EF \cong BC$和$AG \cong DF \cong AC$。线段$CG$与直线$AB$相交于一点$H$。我们考虑$H$位于$A$与$B$之间的情形；其他情形需要相同的步骤，只是将角度的和替换为角度的差@hartshorne2000，见第10节。

三角形$ACG$和$BCG$是等腰三角形，因此@thm:hax-isosceles得出$\angle ACG \cong \angle AGC$和$\angle BCG \cong \angle BGC$。点$H$在$\angle ACB$和$\angle AGB$的内部，所以这些角是全等角对的和，因而$\angle ACB \cong \angle AGB$成立。由三角形$ACB$和$AGB$的SAS准则，得到$\angle CAB \cong \angle GAB \cong \angle EDF$。再由三角形$ABC$和$DEF$的SAS准则完成证明。
:::

## 外角定理

设$ABC$为一个三角形，设$D$为一点，且$C$位于$B$与$D$之间。角$\angle ACD$是三角形的外角，角$A$和角$B$是它的两个远端内角。

::: theorem thm:hax-exterior-angle (外角定理) {lean="none: the proof is long and is left to a later pass"}
三角形的一个外角大于任何一个与它不相邻的内角。
:::

::: proof
设$E$为$AC$的中点。由B2和C1，存在一点$F$，使得$E$在$B$与$F$之间，且满足$EF \cong BE$。角$\angle AEB$与角$\angle CEF$是对顶角，因此由SAS可得$AEB \cong CEF$，以及$\angle BAC \cong \angle ECF$。

点$F$在$\angle ACD$的内部。它位于通过$D$的直线$AC$的一侧，因为$B$位于该直线的另一侧，与两者相对。事实上，线段$BF$与直线$AC$相交于$E$，线段$BD$与它相交于$C$。它位于通过$A$的直线$CD$的一侧，因为线段$FE$和$EA$均不与该直线相交。所以$\angle ACF$与$\angle BAC$全等，小于$\angle ACD$。对于$B$处的角，取$BC$的中点以及$\angle ACD$的对顶角；同样的步骤适用。
:::

这个[外角定理]{.idx}就是欧几里得的命题I.16，上面的证明就是他的证明。它没有用到第五公设。它有两个推论，我们经常用到。

::: proposition prop:hax-alternate-angles (内错角) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
设直线$t$与直线$\ell$和$m$分别交于不同的点$P$和$Q$。如果直线$t$与直线$\ell$和$m$所形成的内错角全等，那么$\ell \parallel m$。所以，过直线外任意一点，都有一条与该直线平行的直线。
:::

::: proof
如果$\ell$和$m$相交于点$R$，那么$PQR$就是一个三角形，其中两个内错角里一个是外角，另一个是与它不相邻的内角。它们全等，这与@thm:hax-exterior-angle矛盾。对于第二个命题，设$P$不在$\ell$上，$Q$是$\ell$上的一点。由C4可知，可以在$P$处、在直线$PQ$的另一侧，复制出$\ell$与$PQ$所成的角，新直线与$\ell$平行。
:::

::: proposition prop:hax-two-angles (一个三角形的两个角) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
三角形的每个角都小于其他每个角的补角。特别地，一个三角形至多有一个直角。
:::

::: proof
$C$处的角的补角就是$C$处的外角。应用@thm:hax-exterior-angle。直角的补角是直角，所以如果还有第二个直角，它就会小于直角。
:::

::: check chk:hax-congruence
1. 哪个公理能给出射线上的点$D$，使$CD \cong AB$成立？对于这样的点有多少个，它说明了什么？
2. 在三角形$ABC$中，如果$AB \cong AC$，设$M$为$BC$的中点。证明$ABM \cong ACM$。
3. 用@thm:hax-exterior-angle证明：在三角形$ABC$中，如果$C$处是直角，那么$A$处的角小于直角。
:::
