---
title: 答案与解法
---

## 自我检测

::: answer chk:iso-converse
1. $\angle X = \angle Z$，所以它们所对的边相等：$YZ = XY$。$\angle Y = 180^\circ - 144^\circ = 36^\circ$。
2. $180^\circ - 2 \cdot 35^\circ = 110^\circ$.
3. $4x + 40 = 180$，所以 $x = 35$，且角度为 $70^\circ$、$70^\circ$ 和 $40^\circ$。两个角相等，所以三角形是等腰三角形，依据 @thm:iso-converse。
4. 由@prop:iso-apex-line可知，$\angle A$的角平分线是经过$BC$中点且垂直于$BC$的直线。因此，$BD = 5$厘米，$\angle ADB = 90^\circ$。
:::

::: answer chk:iso-larger-side
1. $\angle C = 180^\circ - 72^\circ - 54^\circ = 54^\circ$。最大的角是$\angle A$，所以最长的边是$BC$。因为$\angle B = \angle C$，边$AC$和$AB$相等。
2. 长度为8的边所对的角。
3. $KL = LM$，所以$\angle M = \angle K$（$KL$和$LM$所对的角相等）。最长边是$KM = 9$，所以最大的是$\angle L$。
:::

::: answer chk:iso-triangle-inequality
1. 可以：$6 + 7 = 13 > 12$。不可以：$6 + 7 = 13$不大于13。
2. $7 - 3 < x < 7 + 3$，所以$x$是5、6、7、8或9。
3. $AB + BC = AC$，所以这三个点共线，且$B$在$A$与$C$之间。
:::

::: answer chk:iso-shortest
1. 不能：由@thm:iso-shortest可知，从$P$到直线$\ell$的每条线段至少长5厘米。不能：只有垂线段长5厘米，其余的都更长。
2. 是的，由 RHS（@thm:iso-rhs）可得。
3. 是的，根据SAS：直角位于两条直角边之间。将一个三角形的直角边5与另一个三角形的直角边5对应起来。
:::

::: answer chk:iso-perp-bisector
1. $MA = 5$厘米，且由@thm:iso-perp-bisector得$\angle PMA = 90^\circ$。
2. 圆心为$O$、半径为3厘米的圆。
3. $90^\circ$，因为直线 $PQ$是$AB$的垂直平分线（@cor:iso-two-points）。
:::

::: answer chk:iso-angle-bisector
1. 4 厘米，由 @thm:iso-angle-bisector(a) 得出。
2. $35^\circ$。这个角小于$90^\circ$，所以垂足在角的两边上（@exr:iso-feet-on-arms），由@thm:iso-angle-bisector(b)，$P$在平分线上。
3. 要说明垂足位于边上的情况：一个三角形不能同时有一个直角和一个钝角。
:::

## 练习题

::: solution exr:iso-find-angles
（a）$\angle R = 180^\circ - 40^\circ - 70^\circ = 70^\circ = \angle Q$。与$Q$和$R$相对的边相等：$PR = PQ$（@thm:iso-converse）。

(b) $2\angle C + 2\angle C + \angle C = 180^\circ$，所以 $\angle C = 36^\circ$ 和 $\angle A = \angle B = 72^\circ$。与 $A$ 和 $B$ 相对的边相等：$BC = AC$。

（c）$\angle X = 180^\circ - 120^\circ = 60^\circ$（邻补角），所以$\angle Z = 60^\circ$。三个角都相等，由@cor:iso-equilateral可知三角形是等边三角形。
:::

::: solution exr:iso-order-sides
（a）$\angle C = 70^\circ$。由@thm:iso-larger-side可知，边的大小顺序与它们所对角的大小顺序相同：$BC < AC < AB$。

（b）$DE$所对的角是$\angle F$，$EF$所对的角是$\angle D$，$DF$所对的角是$\angle E$。所以$\angle F < \angle D < \angle E$。
:::

::: solution exr:iso-which-lengths
（a）不能，$4 + 5 < 10$。不存在这样的三个点，因为对任意三点都有$AB + BC \ge AC$。（b）能，$6 + 6 > 11$。（c）不能，$1.5 + 2.5 = 4$：三点共线，到另两点距离分别为1.5和2.5的那个点在这两点之间。（d）能，$7 + 24 > 25$。
:::

::: solution exr:iso-isosceles-third
由@cor:iso-difference得$9 < x < 21$，所以$x$是10到20之间的11个整数之一。若三角形是等腰三角形，则$x$为6或15，但只有15符合条件。周长为$6 + 15 + 15 = 36$厘米。
:::

::: solution exr:iso-locus-words
（a）这些点位于线段$AB$的垂直平分线上，并且在以$A$为圆心、半径为5厘米的圆上。这样的点有两个，分别位于$AB$的两侧，每个点到$AB$中点的距离为4厘米（由勾股定理得$\sqrt{25 - 9} = 4$）。

(b) 两条与$\ell$平行的直线，分别位于其两侧，每条距离为 2 厘米。

(c) 直角的角平分线（不含顶点），由@thm:iso-angle-bisector和@exr:iso-feet-on-arms构成。
:::

::: solution exr:iso-true-false
(a) 对：两角相等（@thm:iso-converse）。(b) 对：$AB$是$\angle C$的对角，$AC$是$\angle B$的对角（@thm:iso-larger-side）。(c) 对，由@cor:iso-longest-side即知。(d) 错：最大的角所对的边是最长的边，即5。
:::

::: solution exr:iso-distance-numbers
（a）否：从$P$到$\ell$的每条线段，长度都至少为6厘米（@thm:iso-shortest）。长为6厘米的只有一点，即垂足$F$。长为10厘米的有两点，分别位于$F$的两侧（@ex:iso-rhs-use表明它们到$F$的距离相等）。

(b) $FQ = \sqrt{10^2 - 6^2} = 8$厘米。
:::

::: solution exr:iso-apex-bisector
设$X$在$AB$的反向射线上，使$\angle XAC$是$A$处的外角。设$AY$是这个外角的平分线，且$AY \parallel BC$。那么$\angle YAC = \angle C$（内错角），$\angle XAY = \angle B$（同位角），依据是@thm:pll-parallel-alternate。由$\angle XAY = \angle YAC$得$\angle B = \angle C$，再由@thm:iso-converse得$AB = AC$。
:::

::: solution exr:iso-equal-altitudes
三角形$BEC$和$CFB$分别在$E$和$F$处有直角，共用斜边$BC$，且$BE = CF$。由@thm:iso-rhs，对应关系为$B \leftrightarrow C$、$E \leftrightarrow F$、$C \leftrightarrow B$，可知它们全等。因此$\angle ECB = \angle FBC$。由于$E$在线段$AC$上，$F$在线段$AB$上，这说明$\angle C = \angle B$，再由@thm:iso-converse得$AB = AC$。
:::

::: solution exr:iso-converse-alt
设$\angle B = \angle C$，并假设$AB \ne AC$；设$AC > AB$（另一种情况是将$B$和$C$互换）。由@thm:iso-larger-side(a)，得$\angle B > \angle C$，矛盾。所以$AB = AC$。

@thm:iso-larger-side(a) 的证明用到了公理2、底角定理、外角不等式和公理4(c)，没有用到@thm:iso-converse，因此新的证明不是循环论证。
:::

::: solution exr:iso-hypotenuse
由@cor:iso-longest-side得$AB > AC$和$AB > BC$。$AB < AC + BC$是三角不等式。把$AC < AB$和$BC < AB$相加，得$AC + BC < 2AB$。
:::

::: solution exr:iso-cevian-shorter
角$\angle ADB$和角$\angle ADC$构成一个邻补角，因此其中一个至少为$90^\circ$。若$\angle ADB \ge 90^\circ$，则它是$\triangle ADB$中的最大角，所以$AB > AD$由@cor:iso-longest-side（或@thm:iso-larger-side，如果它是$90^\circ$）。若$\angle ADC \ge 90^\circ$，那么同样地$AC > AD$，且$AB > AC > AD$。
:::

::: solution exr:iso-quadrilateral-diagonals
在三角形$OAB$、$OBC$、$OCD$和$ODA$中，由三角不等式得$AB < OA + OB$、$BC < OB + OC$、$CD < OC + OD$和$DA < OD + OA$。相加得$p < 2(OA + OC) + 2(OB + OD) = 2(AC + BD)$，因为$O$在线段$A$$C$上，也在线段$B$$D$上。

在三角形$ABC$、$ACD$、$ABD$和$BCD$中：$AC < AB + BC$，$AC < CD + DA$，$BD < AB + DA$，$BD < BC + CD$。相加得$2(AC + BD) < 2p$。
:::

::: solution exr:iso-half-perimeter
在三角形$PAB$、$PBC$和$PCA$中，由三角不等式得$PA + PB > AB$、$PB + PC > BC$和$PC + PA > CA$。相加得$2(PA + PB + PC) > AB + BC + CA$。
:::

::: solution exr:iso-three-villages
假设有两个不同的点$P \ne Q$，它们到$A$、$B$和$C$的距离分别相等。由@cor:iso-two-points，直线$PQ$是$AB$的垂直平分线，也是$BC$的垂直平分线。所以直线$AB$和$BC$都垂直于$PQ$，并且都经过$B$。由@thm:pll-perpendicular-exists，这样的直线只有一条，因此$A$、$B$和$C$在同一条直线上。这与已知条件矛盾。
:::

::: solution exr:iso-find-error
第一句话让$m$经过$P$。这正是我们要证明的，所以这个证明是循环论证（@pit:prf-circular）。而且这个证明只说明了$PA = PB$，这是已知条件。正确的证明是@thm:iso-perp-bisector的证明的后半部分：连接$P$与中点$M$，用 SSS 证明$\triangle PMA \cong \triangle PMB$，从而得出$PM \perp AB$。
:::

::: solution exr:iso-feet-on-arms
因为$P$在角的内部，由公理4(c)得$\angle AOP < \angle AOB \le 90^\circ$。若$F = O$，则$\angle AOP = 90^\circ$，这是不成立的。若$F$在$OA$的反向射线上，则$\angle POF = 180^\circ - \angle AOP > 90^\circ$，并且$\triangle POF$在$F$处有直角，在$O$处有钝角，这与@thm:pll-angle-sum矛盾。所以$F$在射线$OA$上，且$F \ne O$。
:::

::: hint exr:iso-two-lines-locus
设$F$和$G$分别是$\ell_1$和$\ell_2$上的垂足。先证明当$PF = PG$时，$F \ne O$和$G \ne O$都成立。再在三角形$OFP$和$OGP$中运用RHS。
:::

::: solution exr:iso-two-lines-locus
设$F$和$G$分别是点$P$到$\ell_1$和$\ell_2$所作垂线的垂足。

设直线$OP$平分四个角中的一个。直线$OP$由两条反向射线组成。若其中一条射线平分一个角，由@thm:prf-vertical-angles，另一条射线平分它的对顶角。所以射线$OP$平分四个角中的一个，由@thm:iso-angle-bisector(a)得$PF = PG$。

反过来，设$PF = PG$。点$P$不在任一条直线上：若$P$在$\ell_1$上，则$PF = 0 = PG$和$P$都在两条直线上，从而$P = O$。所以$P$在四个角中某一个角的内部。设它两边上的射线分别是$r_1$（在$\ell_1$上）和$r_2$（在$\ell_2$上），设它的度数为$\theta$，设$a$是$r_1$与射线$OP$的夹角。由公理4(c)，射线$OP$与$r_2$的夹角是$\theta - a$。若$F$在$r_1$上，则$\angle FOP = a$；若$F$在反向射线上，则$\angle FOP = 180^\circ - a$（邻补角）。同理，$\angle GOP$等于$\theta - a$或$180^\circ - \theta + a$。

垂足不同于$O$：若$F = O$，则$PG = PF = PO$；由@thm:iso-shortest得$G = O$，于是两条直线都在$O$处垂直于$OP$，这与@thm:prf-perpendicular-unique矛盾。所以直角三角形$OFP$和$OGP$都存在。它们有公共斜边$OP$，且$PF = PG$，因此由@thm:iso-rhs知它们全等，且$\angle FOP = \angle GOP$。四种情况中，有两种推出$\theta = 180^\circ$，这是错的。另外两种推出$a = \theta - a$和$180^\circ - a = 180^\circ - \theta + a$。两者都表明$\theta = 2a$，所以射线$OP$平分$r_1$与$r_2$的夹角。
:::

::: hint exr:iso-inside-point
两次使用三角不等式，分别在$\triangle PDC$和$\triangle BAD$中。
:::

::: solution exr:iso-inside-point
在$\triangle PDC$中，$PC < PD + DC$。所以
$$PB + PC < PB + PD + DC = BD + DC,$$
因为 $P$ 介于 $B$ 和 $D$ 之间。在 $\triangle BAD$ 中，$BD < BA + AD$。所以
$$BD + DC < BA + AD + DC = AB + AC,$$
因为$D$在$A$与$C$之间。合起来，$PB + PC < AB + AC$。这就是欧几里得第一卷第21命题。
:::

::: hint exr:iso-ssa-larger
若$AC < DF$，在射线$DF$上取$G$满足$DG = AC$，观察$\triangle EGF$。
:::

::: solution exr:iso-ssa-larger
若$AC = DF$，则这两个三角形由SAS全等。假设$AC \ne DF$，设$AC < DF$（另一种情况只是交换两个三角形，同理）。在射线$DF$上取点$G$，使$DG = AC$；则$G$在$D$与$F$之间。由SAS，$\triangle ABC \cong \triangle DEG$，所以$EG = BC = EF$。在等腰三角形$\triangle EGF$中，底角$\angle EGF$和$\angle EFG$相等，且它们的和小于$180^\circ$，所以$\angle EGF < 90^\circ$。因此$\angle EGD = 180^\circ - \angle EGF > 90^\circ$；而在三角形$\triangle DEG$中，这条角所对的边$DE$最长（@cor:iso-longest-side），即$DE > EG$。这就推出$AB > BC$，与$BC \ge AB$矛盾。所以$AC = DF$。
:::

::: hint exr:iso-polygon-inequality
对$n$进行归纳。对任意三点，使用不等式$AB + BC \ge AC$。
:::

::: solution exr:iso-polygon-inequality
当$n = 2$时，两边都是$A_1A_2$。假设结论对$n$个点成立，再取$n + 1$个点。由结论对$A_1, \ldots, A_n$成立，
$$A_1A_n \le A_1A_2 + \cdots + A_{n-1}A_n.$$
对任意三个点，$A_1A_{n+1} \le A_1A_n + A_nA_{n+1}$：三点不共线时，这就是三角不等式；三点共线时，由叠合公理（公理2）可得。所以
$$A_1A_{n+1} \le A_1A_2 + \cdots + A_{n-1}A_n + A_nA_{n+1}.$$
:::

::: hint exr:iso-heron-reflection
作$B$关于$\ell$的对称点：设$H$是自$B$所作垂线的垂足，$B'$是$HB$的反向射线上的点，且$HB' = HB$。那么对$\ell$上每个$X$，都有$XB = XB'$。
:::

::: solution exr:iso-heron-reflection
设$H$和$B'$如提示中所取。直线$\ell$在$H$处垂直于$BB'$，所以它是$BB'$的垂直平分线；由@thm:iso-perp-bisector，对$\ell$上每个$X$，都有$XB = XB'$。点$A$和$B'$位于$\ell$的两侧，所以线段$AB'$与$\ell$交于一点$X_0$（公理3）。对$\ell$上任一$X$，
$$AX + XB = AX + XB' \ge AB' = AX_0 + X_0B' = AX_0 + X_0B,$$
而且只有当$X$在线段$AB'$上，即$X = X_0$时，不等式中才取等号。所以$X_0$是最佳点。在$X_0$处，直线$X_0A$和$X_0B$与$\ell$所成的角相等：入射角等于反射角。
:::

::: hint exr:iso-median-half-sum
延长线段$AM$，经过$M$到$D$，使$MD = AM$，再比较$\triangle AMB$与$\triangle DMC$。
:::

::: solution exr:iso-median-half-sum
在$MA$的反向射线上取点$D$，使$MD = MA$。三角形$AMB$和$DMC$满足$MA = MD$、$MB = MC$，且$M$处的角相等（对顶角，@thm:prf-vertical-angles）。由SAS，它们全等，所以$DC = AB$。点$C$不在直线$AD$上，因为这条直线与直线$BC$只交于$M$。在$\triangle ACD$中，$AD < AC + CD$，即$2AM < AC + AB$。
:::

::: hint exr:iso-hinge
把$\triangle DEF$复制到$AB$上：在$AB$与$C$同侧取点$G$，使$\angle BAG = \angle EDF$和$AG = AC$。再让$\angle GAC$的平分线与$BC$交于$K$，证明$KG = KC$。
:::

::: solution exr:iso-hinge
由公理4(b)和公理2，在直线$AB$与$C$所在一侧取点$G$，使$\angle BAG = \angle D$和$AG = DF = AC$。因为$\angle BAG < \angle BAC$，射线$AG$在$\angle BAC$内部，且$G \ne C$。由SAS，$\triangle ABG \cong \triangle DEF$，所以$BG = EF$。

$\angle GAC$的角平分线位于$\angle BAC$的内部，因此与线段$BC$相交于点$K$。三角形$AGK$和$ACK$有$AG = AC$，公共边$AK$，且在$A$处的角相等，所以根据SAS准则它们全等，且$KG = KC$。然后
$$BC = BK + KC = BK + KG \ge BG = EF.$$
若取等号，则需要$K$在线段$BG$上。这样$G$就在直线$BC$上、在射线$KC$上，且$KG = KC$，于是$G = C$，这是错误的。所以$BC > EF$。

逆命题：如果$AB = DE$，$AC = DF$，且$BC > EF$，那么$\angle A > \angle D$。如果$\angle A = \angle D$，由 SAS 得$BC = EF$；如果$\angle A < \angle D$，由定理得$BC < EF$。两种情况都与$BC > EF$矛盾。
:::

::: hint exr:iso-steiner-lehmus
假设$\angle B > \angle C$。在$\triangle DBC$和$\triangle ECB$中，用@exr:iso-hinge得到$CD > BE$。然后选取$F$，使$BDFE$是平行四边形（第5章），从而$DF = BE$，$EF = BD = CE$。比较三角形$CEF$和$CDF$在$C$处和$F$处的角，用@thm:iso-larger-side得到$CD < DF = BE$，矛盾。
:::
