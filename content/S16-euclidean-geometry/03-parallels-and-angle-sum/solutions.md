---
title: 答案与解法
---

## 自我检测

::: answer chk:pll-exterior
1. 由@thm:pll-exterior-inequality可知，每个不相邻的内角都小于$70^\circ$。同一顶点处的内角与外角构成邻补角，所以它等于$180^\circ - 70^\circ = 110^\circ$。
2. 不对。两个角的和为$185^\circ$，而由@cor:pll-two-angles可知，三角形任意两个角的和小于$180^\circ$。
3. 三角形$CEM$与它有相同的对应角，对应关系为$A \leftrightarrow C$、$B \leftrightarrow E$、$M \leftrightarrow M$。
:::

::: answer chk:pll-alternate
1. 是的，相等的对应角可推出平行线，由@cor:pll-corresponding-parallel可知。
2. $\angle QPR$在$Q$处的内错角位于$t$的与$R$相对的另一侧。要给这个角命名，需要这条线另一侧$m$上的一个点，而$S$就是这样的点。当$Q$位于$R$与$S$之间时，射线$QS$是边$RQ$的延长线，所以$\angle SQP$是三角形$PQR$的一个外角。
3. 由作图可知，点$Q$位于$\ell$的与$P$相对的另一侧。由@def:prf-axiom-plane可知，连接直线两侧两点的线段会与该直线相交。
:::

::: answer chk:pll-postulate
1. 过一条直线外一点，至多有一条直线与该直线平行。@cor:pll-parallel-exists说明至少存在一条，且仅需公理1到公理5。因此，恰好有一条。
2. 如果$73^\circ$角位于$\ell$与$m$之间，那么$m$处同侧的同旁内角是$180^\circ - 73^\circ = 107^\circ$，依据@thm:pll-parallel-alternate。
3. 它们一定相交，因为$85^\circ + 92^\circ = 177^\circ < 180^\circ$。由@thm:pll-euclid-fifth可知，它们在这两个角所在的截线一侧相交。
:::

::: answer chk:pll-angle-sum
1. 第三个角是 $180^\circ - 38^\circ - 57^\circ = 85^\circ$。外角等于 $180^\circ$ 减去每个内角：$142^\circ$、$123^\circ$ 和 $95^\circ$。
2. $90^\circ - 24^\circ = 66^\circ$，由@cor:pll-angle-facts（a）得出。
3. 第2步和第3步使用了@thm:pll-parallel-alternate。第1步使用了@cor:pll-parallel-exists，第4步使用了量角器公理，因此它们不需要使用公理6。
4. 不对。第一个理由：两个底角相等，所以都会是$90^\circ$，而@cor:pll-one-obtuse禁止三角形有两个这样的角。第二个理由：由内角和可知第三个角是$180^\circ - 90^\circ - 90^\circ = 0^\circ$，而三角形的每个角都大于$0^\circ$。第一个理由不需要公理6。
:::

::: answer chk:pll-polygons
1. 内角和是$6 \cdot 180^\circ = 1080^\circ$，正八边形的每个内角是$1080^\circ / 8 = 135^\circ$。
2. 正多边形若有$n$条边，则每个外角为$360^\circ / n$。对于$25^\circ$，需要$n = 360/25 = 14.4$，这不是整数，所以不行。对于$24^\circ$，是$n = 15$，所以可以。
3. 我们用它来知道，每一条对角线$A_1 A_k$位于多边形在$A_1$处的角内部，也位于$A_k$处的角内部。然后，三角形的角恰好加总为多边形的角，由角的叠加性质可知。
:::

::: answer chk:pll-aas
1. 是的，依据AAS。边$AB$与角$C$相对，而$DE$与对应角$F$相对。对应关系为$A \leftrightarrow D$、$B \leftrightarrow E$、$C \leftrightarrow F$。
2. 不对。点$B$到直线$AC$的距离是$3.5$，等于$AB$的一半，因为$A$处的角是$30^\circ$。半径5大于$3.5$且小于$AB = 7$。所以以$B$为圆心、半径为5的圆与从$A$出发的射线相交两次，如图@fig:pll-ssa。存在两个三角形，分别为$AC \approx 9.6$和$AC \approx 2.5$。
3. 放大保持所有角度并改变长度。例如，边长为1和2的等边三角形具有相同的三个角度，$60^\circ$每个角，且它们不全等。
:::

## 练习题

::: solution exr:pll-eight-angles
在$72^\circ$角的交点处，其对顶角是$72^\circ$（@thm:prf-vertical-angles），另外两个角是$180^\circ - 72^\circ = 108^\circ$（直线对，@eq:pll-linear-pair）。这两条线平行，因此在另一个交点处的每个角等于第一个交点处的对应角，依据是@thm:pll-parallel-alternate。所以七个角中有三个是$72^\circ$，四个是$108^\circ$。
:::

::: solution exr:pll-exterior-numbers
由@cor:pll-exterior-angle可知，另一个内对角是$125^\circ - 50^\circ = 75^\circ$。外角顶点处的角是$180^\circ - 125^\circ = 55^\circ$。验证：$50^\circ + 75^\circ + 55^\circ = 180^\circ$。
:::

::: solution exr:pll-ratio-angles
设角为$x$、$2x$和$3x$。则$6x = 180^\circ$，所以$x = 30^\circ$，且这些角为$30^\circ$、$60^\circ$和$90^\circ$。这是一个直角三角形。
:::

::: solution exr:pll-polygon-numbers
(a) $(10 - 2) \cdot 180^\circ = 1440^\circ$.

(b) $1440^\circ / 10 = 144^\circ$.

（c）由@cor:pll-exterior-sum可知，外角和为$360^\circ$，所以边数是$360 / 24 = 15$。
:::

::: solution exr:pll-which-parallel
（a）是的，因为$100^\circ + 80^\circ = 180^\circ$，由@cor:pll-corresponding-parallel。

（b）不对，它们不平行。如果平行，由@thm:pll-parallel-alternate可知，内错角应相等。

（c）是的，由@cor:pll-corresponding-parallel可知，相等的同位角可推出平行线。
:::

::: solution exr:pll-isosceles-apex
两个底角都等于$34^\circ$，由@thm:cgr-base-angles得出。两腰之间的夹角是$180^\circ - 2 \cdot 34^\circ = 112^\circ$。该顶点的外角是$180^\circ - 112^\circ = 68^\circ$，也等于$34^\circ + 34^\circ$，正如@cor:pll-exterior-angle所述。
:::

::: solution exr:pll-zigzag
设$k$为过$X$且平行于过$U$（@cor:pll-parallel-exists）的直线。由@cor:pll-transitive知，$k$也平行于过$V$的直线。设$Y$是$k$上位于$U$与$V$之间的一点，如图所示。直线$k$位于两条平行线之间，因此$U$与$V$分别在$k$的两侧，射线$XY$位于角$\angle UXV$内部。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle UXY = a$ | 两条平行线被截线$UX$所截得的内错角，@thm:pll-parallel-alternate |
| 2. $\angle YXV = b$ | 两条平行线被截线$VX$所截得的内错角，@thm:pll-parallel-alternate |
| 3. $x = \angle UXY + \angle YXV$ | $Y$在$\angle UXV$内部；角的加法 |
| 4. $x = a + b$ | 1、2 和 3 |
:::

::: solution exr:pll-co-interior-columns
设截线$t$与平行线$\ell$相交于$P$，与平行线$m$相交于$Q$。设$\alpha$为$P$处位于两线之间的一个角，$\beta$为$Q$处与它同旁内配对的角。设$\gamma$为$Q$处位于两线之间的另一个角。

| 命题 | 原因 |
| --- | --- |
| 1. $\ell$与$m$平行 | 已知 |
| 2. $\gamma = \alpha$ | $\alpha$和$\gamma$是内错角；依据1和@thm:pll-parallel-alternate |
| 3. $\beta + \gamma = 180^\circ$ | $\beta$和$\gamma$构成邻补角，@eq:pll-linear-pair |
| 4. $\alpha + \beta = 180^\circ$ | 2和3 |
:::

::: solution exr:pll-isosceles-parallel
设点$F$在$AB$的反向延长线上，使$\angle CAF$为$A$处的外角。设点$E$为$\ell$上位于直线$AC$与$B$相对一侧的点。那么射线$AE$在$\angle CAF$内部。

| 命题 | 原因 |
| --- | --- |
| 1. $\angle EAC = \angle ACB$ | 截线$AC$的同位角@thm:pll-parallel-alternate |
| 2. $\angle FAE = \angle ABC$ | 截线$BF$的同位角@thm:pll-parallel-alternate |
| 3. $\angle ABC = \angle ACB$ | $AB = AC$和@thm:cgr-base-angles |
| 4. $\angle FAE = \angle EAC$ | 1、2 和 3 |

所以$\ell$平分$A$处的外角。
:::

::: solution exr:pll-median-right
| 陈述 | 理由 |
| --- | --- |
| 1. $MA = MB = MC$ | 已知，且$M$是$BC$的中点 |
| 2. $\angle MAB = \angle B$ | 1, 三角形 $MAB$ 和 @thm:cgr-base-angles |
| 3. $\angle MAC = \angle C$ | 1, 三角形 $MAC$ 和 @thm:cgr-base-angles |
| 4. $\angle BAC = \angle MAB + \angle MAC$ | $M$位于$B$与$C$之间，因此它在$\angle BAC$内部；角的加法 |
| 5. $\angle BAC = \angle B + \angle C$ | 2, 3 和 4 |
| 6. $\angle B + \angle C + \angle BAC = 180^\circ$ | @thm:pll-angle-sum |
| 7. $2\angle BAC = 180^\circ$，所以 $\angle BAC = 90^\circ$ | 5 和 6 |
:::

::: solution exr:pll-quadrilateral-sum
| 陈述 | 理由 |
| --- | --- |
| 1. $C$在$\angle DAB$内部，且$A$在$\angle BCD$内部 | $ABCD$是凸的；@def:pll-convex之后的事实 |
| 2. $\angle DAB = \angle DAC + \angle CAB$ | 1 和角的加法 |
| 3. $\angle BCD = \angle BCA + \angle ACD$ | 1 和角的加法 |
| 4. $\angle CAB + \angle B + \angle BCA = 180^\circ$ | 三角形 $ABC$, @thm:pll-angle-sum |
| 5. $\angle DAC + \angle ACD + \angle D = 180^\circ$ | 三角形 $ACD$, @thm:pll-angle-sum |
| 6. $\angle DAB + \angle B + \angle BCD + \angle D = 360^\circ$ | 把 4 和 5 相加，然后使用 2 和 3 |

凸性用于第1步。没有它，对角线$AC$可能位于四边形之外，如@exr:pll-dart所示。
:::

::: solution exr:pll-find-error
证明使用了@thm:pll-polygon-sum，而该定理的证明又使用了@thm:pll-angle-sum。因此，“证明”假设了它必须证明的内容。这是循环论证，如同@pit:pll-circular所示。还存在一个更小的漏洞：它没有证明$ABDC$是凸的，而@thm:pll-polygon-sum需要这一点。
:::

::: solution exr:pll-aas-use
比较三角形$ABD$和$ACD$。它们有$\angle ABD = \angle ACD$（已知），$\angle ADB = \angle ADC = 90^\circ$，以及公共边$AD$。在两个三角形中，边$AD$位于角$B$或$C$的对侧。由AAS可知，@thm:pll-aas，对应部分为$B \leftrightarrow C$，$D \leftrightarrow D$，$A \leftrightarrow A$，因此两个三角形全等，所以$BD = CD$。ASA不能直接应用，因为已知边$AD$并不在两个已知角之间。
:::

::: solution exr:pll-ssa-numbers
以$B$为圆心、4厘米为半径的圆与角的第二边相交于$A$两点。两个三角形的边长分别为$AC \approx 6.2$厘米和$AC \approx 1.4$厘米。当$BC = 6$厘米时，点$A$在以$B$为圆心、6厘米为半径的圆内部，因为$AB = 5 < 6$。假设从$A$出发的射线上的两点$C$和$C'$满足$BC = BC' = 6$，且$C$位于$A$与$C'$之间。三角形$BCC'$是等腰三角形，所以$\angle BCC'$是锐角（由@cor:pll-one-obtuse）。那么$\angle BCA$，作为其邻补角，是钝角。第四章证明：三角形中较大角所对的边更长，因此在三角形$ABC$中得到$AB > BC$，即$5 > 6$。这与事实矛盾，故只有一个三角形。
:::

::: solution exr:pll-star
我们需要命名五个交点。设$P$为$AC$与$BE$的交点，$Q$为$AD$与$BE$的交点。则$P$位于$A$与$C$之间，$Q$位于$A$与$D$之间，且$P$、$Q$均位于$B$与$E$之间，其中$P$更靠近$B$。

在三角形$PCE$中，$C$处的角是顶角$\angle ACE$，$E$处的角是顶角$\angle CEB$。角$\angle APE$是这个三角形在$P$处的外角，因此由@cor:pll-exterior-angle可知，$\angle APQ = \angle APE = \angle C + \angle E$。同样地，在三角形$QDB$中，$D$和$B$处的角分别是该三角形的顶角，故有$\angle AQP = \angle AQB = \angle D + \angle B$。现在，三角形$APQ$的内角和为$180^\circ$：
$$ \angle A + (\angle C + \angle E) + (\angle D + \angle B) = 180^\circ. $$
:::

::: hint exr:pll-bisectors-angle
在三角形$BIC$中，$B$和$C$处的角分别是$\tfrac12 \angle B$和$\tfrac12 \angle C$。分别对$BIC$和$ABC$使用角的和定理两次。
:::

::: hint exr:pll-exterior-bisectors
在$B$和$C$处的外角分别是$180^\circ - \angle B$和$180^\circ - \angle C$。在三角形$BJC$中，$B$和$C$处的角是这些角度的一半。那么$\angle BJC = 180^\circ - \tfrac12 (360^\circ - \angle B - \angle C) = \tfrac12(\angle B + \angle C)$。
:::

::: hint exr:pll-proclus
第一部分，假设一条直线$n$与$\ell$相交于$P$，且不与$m$相交。则$\ell$和$n$是过$P$且平行于$m$的两条平行线。第二部分，假设$\ell$和$\ell'$是过$P$且平行于$m$的两条平行线。则$\ell'$与$\ell$相交，且不等于$\ell$，因此S说$\ell'$与$m$相交。
:::

::: hint exr:pll-dart
延长$BD$至$D$外的点$E$。在三角形$ABD$和$CBD$中，由@cor:pll-exterior-angle得$\angle ADE = \angle DAB + \angle ABD$和$\angle EDC = \angle DCB + \angle DBC$。把它们相加，证明$\angle ADC = \angle DAB + \angle ABC + \angle BCD$。再加上优角$360^\circ - \angle ADC$。
:::

::: hint exr:pll-aas-neutral
设$G$为射线$BA$上的点，且满足$BG = ED$。由SAS可知$\triangle GBC \cong \triangle DEF$，因此$\angle BGC = \angle D = \angle A$成立。若$G$位于$B$与$A$之间，则$\angle BGC$是三角形$AGC$的外角，而$\angle A$是其一个内对角。若$A$位于$B$与$G$之间，则互换角色。两种情形均与@thm:pll-exterior-inequality矛盾。
:::

::: hint exr:pll-saccheri
(a) 用SAS证明$\triangle DAB \cong \triangle CBA$，所以$BD = AC$。再用SSS证明$\triangle ADC \cong \triangle BCD$。(b) 直线$AD$和$BC$都垂直于$AB$，所以由@cor:pll-corresponding-parallel它们平行。以$DC$为截线，$D$和$C$处的角是同旁内角，所以由@thm:pll-parallel-alternate它们之和为$180^\circ$。由(a)知它们相等。
:::

::: hint exr:pll-legendre
设$M$为$BC$的中点，$E$是射线$AM$上在$M$之外且满足$ME = AM$的点。则$\triangle AMB \cong \triangle EMC$由SAS判定。证明三角形$AEC$的角和等于$ABC$，且其在$A$和$E$处的两个角之和为$\angle A$，因此其中一个角至多为$\tfrac12 \angle A$。重复$n$次，得到一个至多为$\angle A / 2^n$的角。若角和为$180^\circ + \varepsilon$，则选取$n$满足$\angle A / 2^n < \varepsilon$。此时另两个角之和将超过$180^\circ$，与@cor:pll-two-angles矛盾。
:::
