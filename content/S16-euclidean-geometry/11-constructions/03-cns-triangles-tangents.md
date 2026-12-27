---
title: 三角形与切线
---

## 由数据确定一个三角形

@prop:cns-sss-exists由三条边构造一个三角形。另外两组数据也能确定一个三角形，第二、三章的全等判定说明，所构造的三角形在全等意义下是唯一的。

::: proposition prop:cns-sas-asa (由 SAS 和 ASA 作三角形)
(a) 设$b, c > 0$，并设$0^\circ < \alpha < 180^\circ$。存在三角形$ABC$，满足$AC = b$、$AB = c$和$\angle A = \alpha$。任意两个这样的三角形都全等。

(b) 设$a > 0$，并设$\beta, \gamma > 0$，其中$\beta + \gamma < 180^\circ$。存在三角形$ABC$，满足$BC = a$、$\angle B = \beta$和$\angle C = \gamma$。任意两个这样的三角形都全等。
:::

::: proof
(a) 画一条射线$AX$，对大小为$\alpha$的已知角使用@prop:cns-copy-angle，作角$\angle XAY = \alpha$。在射线$AX$上标出点$B$，使$AB = c$；在射线$AY$上标出点$C$，使$AC = b$。于是三角形$ABC$具有所需的各部分。根据SAS（@def:cgr-axiom-sas），任意两个这样的三角形全等。

（b）作一条长度为$a$的线段$BC$，在直线$BC$的同侧作射线$BX$和$CY$，使$\angle CBX = \beta$和$\angle BCY = \gamma$。直线$BC$是直线$BX$和$CY$的截线，这一侧的同旁内角之和为$\beta + \gamma < 180^\circ$。根据欧几里得第五公设（@thm:pll-euclid-fifth），两条直线在这一侧相交于点$A$。于是三角形$ABC$具有所要求的部分。这样的两个三角形根据ASA（@thm:cgr-asa）全等。
:::

若$\beta + \gamma \ge 180^\circ$，则由三角形内角和可知，不存在这样的三角形。现在设已知两边及其一边的对角。这时，由第三边确定的圆与一条直线可能有两个交点、一个交点或没有交点，三角形的个数也随之变化。

::: example ex:cns-ssa (两边及另一角)
作三角形$ABC$，使$\angle A = 30^\circ$、$AB = 10$、$BC = 7$。在顶点$A$处作角$30^\circ$，并在其中一条边上取点$B$，使$AB = 10$。点$C$必定在另一条边上，且到$B$的距离为7。因此，以$B$为圆心、7为半径作圆（@fig:cns-ssa）。

设$F$为从$B$向另一条边所引垂线的垂足。三角形$ABF$的角为$30^\circ$、$60^\circ$、$90^\circ$，斜边长为10，因此由@prop:pyt-special得$BF = 5$。由于$5 < 7$，圆与直线$AF$相交于两点$C_1$和$C_2$（@prop:cir-line-distance），并且$FC_1 = FC_2 = \sqrt{49 - 25} = \sqrt{24} \approx 4.9$。又因$AF = 5\sqrt3 \approx 8.7$，所以这两点都在该边上，到$A$的距离分别为$AC_1 \approx 3.8$和$AC_2 \approx 13.6$。有两个三角形$ABC_1$和$ABC_2$，它们不全等。

当$BC = 4$时，没有三角形，因为$4 < 5$。当$BC = 5$时，有一个三角形，直角在$C$处。当$BC = 12$时，又只有一个，因为圆的第二个交点在边的反向射线上。
:::

::: figure fig:cns-ssa {fig=s16-cns-ssa width=0.65}
在$A$处作角$30^\circ$，使$AB = 10$。以$B$为圆心、7为半径作圆，它与另一条边相交于$C_1$和$C_2$，因为距离$BF = 5$小于7。
:::

这是第二章@pit:cgr-ssa的构造：已知两边及其中一边的对角，并不能总是确定一个三角形。

## 过三点的圆

设$A$、$B$和$C$是三个不共线的点。由@prop:cir-three-points可知，$AB$和$BC$的垂直平分线相交于过这三点的唯一圆的圆心$O$。因此，这个圆的作法分三步：先用@prop:cns-perp-bisector作两条垂直平分线，再以$O$为圆心作过$A$的圆。第九章对每个三角形都用到这个圆。

## 切线

在圆心为$O$的圆上一点$T$处，切线是过$T$且垂直于$OT$的直线（@thm:cir-tangent-radius）。我们利用@prop:cns-perpendiculars来作这条切线（a）。从圆外一点可以作两条切线。第八章已经证明这两条切线相等，而它们的存在性留到本章证明。

::: theorem thm:cns-tangents (从一个外部点引出的切线)
设$P$是圆心为$O$、半径为$r$的圆外一点，设$M$是$OP$的中点。以$OP$为直径的圆与已知圆恰好交于两点$T_1$和$T_2$。直线$PT_1$和$PT_2$都是这个圆的切线，并且是过$P$的全部切线（@fig:cns-tangents）。
:::

::: figure fig:cns-tangents {fig=s16-cns-tangents width=0.6}
直径为$OP$（虚线）的圆与已知圆相交于$T_1$和$T_2$。$T_1$和$T_2$处的角是直角，因此$PT_1$和$PT_2$是从$P$引出的切线。
:::

::: proof
以$OP$为直径的圆，圆心为$M$，半径为$\frac12 OP$，两圆心之间的距离为$OM = \frac12 OP$。设$p = OP$，则$p > r$。我们来检验半径$r$和$\frac12 p$与距离$\frac12 p$是否满足公理8的条件：$\frac12 p < r + \frac12 p$成立，$\frac12 p - r < \frac12 p$成立，而$r - \frac12 p < \frac12 p$成立，因为$r < p$。由@prop:cns-two-circles可知，这两个圆恰好有两个公共点$T_1$和$T_2$。

点$T_1$在以$OP$为直径的圆上，且不同于$O$和$P$，所以由@cor:cir-semicircle（a）得$\angle O T_1 P = 90^\circ$。因此直线$P T_1$在端点处垂直于半径$O T_1$，由@thm:cir-tangent-radius（a）可知它是切线。$T_2$也是如此。

反过来，设过$P$的切线在$T$处与圆相切。由@thm:cir-tangent-radius（b），$\angle OTP = 90^\circ$；再由@cor:cir-semicircle（b），$T$在以$OP$为直径的圆上。因此$T$是这两个圆的公共点，于是$T = T_1$或$T = T_2$。
:::

所以从@thm:cir-equal-tangents出发的两条切线始终存在，而且没有别的切线。由该定理得$PT_1 = PT_2$，再由三角形$O T_1 P$中的勾股定理知，每条切线段的长度都是$\sqrt{OP^2 - r^2}$。

::: check chk:cns-triangles-tangents
1. 构造一个三角形，其边长为$BC = 6$、$\angle B = 100^\circ$和$\angle C = 85^\circ$。会出什么问题？
2. 在@ex:cns-ssa中，有多少个三角形具有$BC = 10$？
3. 点$P$到圆心距离为13 cm，圆的半径为5 cm。从$P$引出的切线段有多长？
:::
