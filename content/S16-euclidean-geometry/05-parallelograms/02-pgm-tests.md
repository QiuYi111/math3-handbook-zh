---
title: 平行四边形的判定条件
---

@thm:pgm-properties从平行四边形出发，证明它的性质。它的逆命题则从这些性质出发。如果一个四边形的对边相等，它是平行四边形吗？这样的逆命题是一种判定方法：它让我们根据长度或角度的事实，证明两对直线分别平行。我们已经从@pit:prf-converse-used知道，逆命题需要单独证明。

::: theorem thm:pgm-tests (平行四边形的判定条件)
一个四边形$ABCD$是平行四边形，如果下列条件之一成立：

（a）$ABCD$是凸的，且两组对边分别相等：$AB = CD$和$BC = DA$；

（b）$ABCD$是凸的，且两组对角分别相等：$\angle A = \angle C$和$\angle B = \angle D$；

(c) 对角线互相平分：它们相交于一点$O$，且$AO = OC$和$BO = OD$；

（d）$ABCD$是凸的，且一对对边相等且平行：$AB = CD$和$AB \parallel DC$。
:::

@fig:pgm-tests显示了(c)和(d)的证明中所用的三角形。

::: figure fig:pgm-tests {fig=s16-pgm-tests width=0.83}
(a) 判定条件(c)：对角线互相平分，三角形$AOB$和$COD$全等。(b) 判定条件(d)：一对边相等且平行，对角线$AC$给出两个全等的三角形。
:::

::: proof
(c) 观察@fig:pgm-tests(a)。角$\angle AOB$和$\angle COD$是对顶角，所以由@thm:prf-vertical-angles知它们相等。结合$AO = CO$和$BO = DO$，SAS（@def:cgr-axiom-sas）得出$\triangle AOB \cong \triangle COD$。所以$\angle OAB = \angle OCD$，即$\angle CAB = \angle ACD$。线段$BD$与直线$AC$相交于$O$，所以由公理3(a)知，$B$和$D$位于直线$AC$的两侧。因此$\angle CAB$和$\angle ACD$是直线$AB$和$DC$被截线$AC$所截得的内错角，并且它们相等。由@thm:pll-alternate-parallel得$AB \parallel DC$。同样地，三角形$AOD$和$COB$全等，且$AD \parallel BC$。

(a) 由@lem:pgm-diagonals知，$B$和$D$位于直线$AC$的两侧。由SSS（@thm:cgr-sss），结合$AB = CD$、$BC = DA$和公共边$AC$，得到$\triangle ABC \cong \triangle CDA$。所以$\angle BAC = \angle DCA$和$\angle BCA = \angle DAC$。这是两对内错角分别相等，因此由@thm:pll-alternate-parallel得$AB \parallel DC$和$BC \parallel AD$。

(b) 设$\angle A = \angle C = \alpha$和$\angle B = \angle D = \beta$。凸四边形的内角和为$360^\circ$（@thm:pll-polygon-sum），所以$2\alpha + 2\beta = 360^\circ$且$\alpha + \beta = 180^\circ$。现在，$AB$是直线$AD$和$BC$的截线，并且由凸性知，$C$和$D$位于$AB$的同侧。因此$\angle A$和$\angle B$是同旁内角，其和为$180^\circ$，且由@cor:pll-corresponding-parallel得$AD \parallel BC$。同样地，$\angle A + \angle D = 180^\circ$得$AB \parallel DC$。

(d) 观察@fig:pgm-tests(b)。由@lem:pgm-diagonals知，$B$和$D$位于直线$AC$的两侧，所以$\angle BAC$和$\angle DCA$是平行线$AB$和$DC$被截得的内错角。由@thm:pll-parallel-alternate知它们相等。结合$AB = CD$和公共边$AC$，SAS得出$\triangle BAC \cong \triangle DCA$。所以$\angle BCA = \angle DAC$，由这些内错角相等，根据@thm:pll-alternate-parallel得$BC \parallel AD$。
:::

判定条件(c)不需要假设四边形是凸的，因为已给出交点$O$。其余三个判定条件都假设四边形是凸的，下一个陷阱说明(a)需要这一假设。

::: pitfall pit:pgm-crossed (四根杆可以相交)
取四根杆，两根长为5，两根长为3。把它们首尾相连成一个环，使两根长杆相对，如图@fig:pgm-crossed(a)所示。框架$ABCD$满足$AB = CD$和$BC = DA$，是一个平行四边形。但同样四根杆也能组成图@fig:pgm-crossed(b)的框架，其中长边$AB$和$CD$相交。它的对边也相等，但$AB$和$CD$不平行，因为它们相交。(a)的证明在第一步就失效了：这里$B$和$D$位于直线$AC$的同侧，相等的角不是内错角。因此，“对边相等”只对凸四边形成立，或者只对这样的四边形成立：它的对角线$AC$使$B$和$D$位于两侧。
:::

::: figure fig:pgm-crossed {fig=s16-pgm-crossed width=0.75}
相同的四根杆，两根长为5，两根长为3。（a）一个平行四边形。（b）一个交叉框架，包含$AB = CD$和$BC = DA$。边$AB$和$CD$相交，因此它不是平行四边形。
:::

判定条件与性质合起来说明：凸四边形是平行四边形，当且仅当它的对边相等，并且当且仅当它的对角相等。任何四边形是平行四边形，当且仅当它的对角线互相平分。这些条件中的每一条都可以作为平行四边形的定义，有些书就采用其中一个。

::: example ex:pgm-same-midpoint
两条不在同一条直线上的线段$AC$和$BD$有相同的中点$O$。则由判定条件(c)，$ABCD$是平行四边形。这给出了一种用尺规画平行四边形的方法：画两条在同一点互相平分、即相交于各自中点的线段，再把端点依次连起来。这也给出了已知$A$、$B$和$C$时，求平行四边形$ABCD$的第四个顶点$D$的方法。画出$AC$的中点$O$，并把$BO$从$O$向外延长它自身的长度。
:::

::: example ex:pgm-points-on-diagonal
在平行四边形$ABCD$中，点$E$和$F$位于对角线$AC$上且满足$AE = CF$。我们证明$EBFD$是平行四边形。

$ABCD$的对角线相交于$O$，且由@thm:pgm-properties(c)知$AO = OC$和$BO = OD$。假设$E$位于$A$和$O$之间。则$F$位于$O$和$C$之间，且$OE = AO - AE = CO - CF = OF$。所以线段$EF$和$BD$有相同的中点$O$，判定条件(c)表明$EBFD$是平行四边形。若$E$位于$O$和$C$之间，交换$E$和$F$后，同样的减法仍然成立。
:::

::: example ex:pgm-lamp
台灯通过一个由四根杆组成的框架，使灯头保持水平。两根等长的杆固定在灯臂上，另外两根等长的杆连接这两根杆的端点。各关节可以转动，所以框架的角度随灯臂移动而改变。框架始终保持凸，并且它的对边始终相等，因此由判定条件(a)，它在任何位置都是平行四边形。所以灯头处的杆始终与底座处的杆平行，灯头不会倾斜。许多折叠机构也使用同样的原理：有滑出托盘的工具箱、一些汽车千斤顶，以及用来放大图纸的缩放仪。
:::

::: check chk:pgm-tests
1. 在四边形$KLMN$中，对角线相交于$X$，形成$KX = 4$、$XM = 4$、$LX = 3$和$XN = 5$。$KLMN$是否是平行四边形（依据检验法c）？
2. 一个凸四边形有 $\angle A = \angle C = 75^\circ$。它必须是平行四边形吗？
3. 哪个判定条件不需要假设四边形是凸的？为什么？
:::
