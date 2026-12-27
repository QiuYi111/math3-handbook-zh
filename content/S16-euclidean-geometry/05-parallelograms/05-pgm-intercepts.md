---
title: 相等截距与中点平行四边形
---

一张横格纸上有等距的平行线。把直尺斜放在线上，这些线就把尺子的边缘分成相等的段。把尺子斜得更多一些，这些段会变长，但彼此仍然相等。直线在截线上截出的段叫作截距。本节证明：一条截线上相等的截距，在每条截线上也都相等。

::: theorem thm:pgm-equal-intercepts (相等截距)
设$\ell_1$、$\ell_2$和$\ell_3$为三条平行线。一条截线$t$分别与它们相交于$A_1$、$A_2$和$A_3$，且满足$A_1 A_2 = A_2 A_3$；另一条截线$s$分别与它们相交于$B_1$、$B_2$和$B_3$。则$B_1 B_2 = B_2 B_3$。
:::

@fig:pgm-intercepts展示了证明中使用的线条和额外的线段。

::: figure fig:pgm-intercepts {fig=s16-pgm-intercepts width=0.6}
三条平行线从$t$上截出的段相等，所以它们从$s$上截出的段也相等。线段$A_1 B_3$在$\ell_2$处被穿过，穿过的那点是其中点$X$。
:::

::: proof
若$B_3 = A_3$，则$A_2$是三角形$A_1 B_1 A_3$边$A_1 A_3$的中点，且$\ell_2$是过$A_2$平行于$A_1 B_1$的直线。由@thm:pgm-midpoint-converse知，$\ell_2$与$B_1 B_3$相交于其中点，即为$B_2$。情形$B_1 = A_1$相同。若$s$平行于$t$，则四边形$A_1 A_2 B_2 B_1$和$A_2 A_3 B_3 B_2$为平行四边形，且由@thm:pgm-properties得$B_1 B_2 = A_1 A_2 = A_2 A_3 = B_2 B_3$。

在其他情形下，连接 $A_1$ 和 $B_3$。先证明线段 $A_1 B_3$ 与 $\ell_2$ 相交。因为 $A_2$ 在 $A_1$ 和 $A_3$ 之间，所以这两点分居 $\ell_2$ 两侧。又因为线段 $A_3 B_3$ 在 $\ell_3$ 上，而这条直线与 $\ell_2$ 不相交，所以 $A_3$ 和 $B_3$ 在 $\ell_2$ 的同一侧。由此可知，$A_1$ 和 $B_3$ 分居 $\ell_2$ 两侧。根据公理 3（b），线段 $A_1 B_3$ 与 $\ell_2$ 交于一点 $X$。

在三角形$A_1 A_3 B_3$中，点$A_2$是$A_1 A_3$的中点，且$\ell_2$是过$A_2$且平行于$A_3 B_3$的直线。由@thm:pgm-midpoint-converse可知，$\ell_2$与$A_1 B_3$相交于其中点，因此$X$是$A_1 B_3$的中点。现在在三角形$B_3 B_1 A_1$中，点$X$是$B_3 A_1$的中点，且$\ell_2$是过$X$且平行于$A_1 B_1$的直线。由@thm:pgm-midpoint-converse可知，$\ell_2$与$B_3 B_1$相交于其中点。该点在$\ell_2$上，也在$s$上，因此是$B_2$。所以$B_1 B_2 = B_2 B_3$。
:::

该定理可以推广到任意多条平行线。如果直线$\ell_1, \ell_2, \dots, \ell_n$互相平行，并在一条截线上截出相等的线段$A_1 A_2 = A_2 A_3 = \dots = A_{n-1} A_n$，就对每三条相邻的直线应用一次该定理。另一条截线上的每段都与相邻的一段相等，所以所有线段都相等。第六章用这种形式证明：平行线把截线分成相同的比。

::: example ex:pgm-divide
我们用直尺和圆规将线段 $AB$ 分成三等分。观察 @fig:pgm-divide。

1. 从$A$画出一条射线，该射线不在直线$AB$上。
2. 用圆规在射线$AP_1 = P_1 P_2 = P_2 P_3$上标出点$P_1$、$P_2$和$P_3$。
3. 连接 $P_3$ 与 $B$。
4. 过$P_1$和$P_2$分别画平行于$P_3 B$的直线。画平行线的方法是，把$P_3$处的角分别复制到$P_2$和$P_1$处，如S12第1章所示。由@cor:pll-corresponding-parallel可知，同位角相等则两直线平行。
5. 这两条直线分别交$AB$于$Q_1$和$Q_2$。于是$AQ_1 = Q_1 Q_2 = Q_2 B$。

为什么：再画一条过$A$且平行于$P_3 B$的直线。四条平行线从射线上截得相等的线段，因此由@thm:pgm-equal-intercepts可知，它们也从$AB$上截得相等的线段。同样的方法可以将一条线段分成任意数目的相等部分。
:::

::: figure fig:pgm-divide {fig=s16-pgm-divide width=0.57}
把$AB$三等分。过$P_1$和$P_2$的直线平行于$P_3 B$。
:::

## 中点平行四边形

现在我们可以回答@fig:pgm-opening中的问题了。皮埃尔·瓦里农在1731年出版的一本书中给出了这个定理；这本书是在他去世后出版的[@oconnor2007v]。

::: theorem thm:pgm-varignon (瓦里农定理)
设$ABCD$为一个凸四边形，$P$、$Q$、$R$和$S$分别为边$AB$、$BC$、$CD$和$DA$的中点。则$PQRS$是平行四边形。它的边分别与$ABCD$的对角线平行且长度为一半：$PQ = SR = \tfrac{1}{2} AC$和$QR = PS = \tfrac{1}{2} BD$。
:::

@fig:pgm-varignon展示了证明的思想：沿对角线剪裁$ABCD$。

::: figure fig:pgm-varignon {fig=s16-pgm-varignon width=0.53}
瓦里农定理的证明。对角线$AC$把$ABCD$分成三角形$ABC$和$ACD$。这两个三角形的中位线$PQ$和$SR$都平行于$AC$。
:::

::: proof
在三角形$ABC$中，$PQ$是中位线，所以由@thm:pgm-midpoint得$PQ \parallel AC$和$PQ = \tfrac{1}{2} AC$。在三角形$ADC$中，$SR$是中位线，所以$SR \parallel AC$和$SR = \tfrac{1}{2} AC$。同样地，由对角线$BD$得$QR \parallel BD$、$PS \parallel BD$和$QR = PS = \tfrac{1}{2} BD$。

直线$PQ$和$SR$是不同的直线。确实，由@lem:pgm-diagonals可知，$B$和$D$位于直线$AC$的两侧。点$P$在射线$AB$上，所以由@lem:prf-ray-one-side可知，它在$B$的一侧；而$S$在$D$的一侧。直线$PQ$不与直线$AC$相交，所以它的所有点都在$P$的一侧，因此直线$SR$在$S$的一侧。所以这两条直线没有公共点。它们都平行于$AC$，由@cor:pll-transitive可知，它们互相平行。同理可得$QR \parallel PS$。所以$PQRS$是平行四边形。
:::

该定理对有凹陷的四边形也成立，如图@fig:pgm-opening(b)。这时有一条对角线在外部，在证明中我们必须选择用哪一条来得到边所在的直线；@exr:pgm-varignon-dent要求给出细节。平行四边形$PQRS$的周长也可以简单表示：$PQ + QR + RS + SP = AC + BD$，即$ABCD$的两条对角线长度之和。

::: remark rem:pgm-varignon-family
根据定理，$PQRS$的形状只取决于$ABCD$的对角线。因此，由@sec:pgm-special的结果，当$AC = BD$时$PQRS$是菱形，当$AC \perp BD$时是矩形。例如，矩形各边的中点构成菱形，筝形各边的中点构成矩形。
:::

::: check chk:pgm-intercepts
1. 四条平行线把一条截线分成三段，每段2厘米。它们与第二条截线分别相交于$B_1$、$B_2$、$B_3$和$B_4$，其中$B_1 B_4 = 12$厘米。求$B_1 B_2$。
2. 一个凸四边形的两条对角线长分别为10和16。求它的中点平行四边形的周长。
3. 将正方形各边的中点连接起来，形成的图形是什么？
:::
