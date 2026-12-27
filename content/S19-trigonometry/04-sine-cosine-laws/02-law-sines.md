---
title: 面积与正弦定理
---

在三角形$ABC$中，我们用$a$、$b$和$c$表示角$A$、$B$和$C$的对边。所以$a = BC$、$b = CA$、$c = AB$。用这种记法，本章公式好读也好记：每条边和它的对角用同一个字母。

## 用两边和夹角求面积

三角形的面积等于底乘高的一半（@thm:ara-triangle）。用正弦，高可由一边和一角求出。

::: proposition prop:law-area (用正弦求面积)
三角形$ABC$的面积是
$$ \frac12 ab \sin C = \frac12 bc \sin A = \frac12 ca \sin B . $$
:::

::: proof
设$H$是从$A$到直线$BC$的垂线$h$的垂足。我们证明$h = b \sin C$。看@fig:law-area。若$C$为锐角，则三角形$AHC$的直角在$H$，斜边是$CA = b$，在$C$处有角$C$，所以$h = b \sin C$。若$C = 90^\circ$，则$H = C$和$h = b = b \sin 90^\circ$。若$C$为钝角，$H$落在$BC$过$C$的延长线上。三角形$AHC$在$C$处有角$180^\circ - C$，所以由@prop:law-supplement得$h = b \sin(180^\circ - C) = b \sin C$。每种情况下，面积都是$\frac12 a h = \frac12 ab \sin C$。另外两个形式同理可得，只需分别从$B$和$C$作高。
:::

::: figure fig:law-area {fig=s19-law-area width=1}
高$h$从$A$出发。(a) 若$C$为锐角，垂足$H$在边$CB$上，且$h = b \sin C$。(b) 若$C$为钝角，$H$在$BC$的延长线上，且$h = b \sin(180^\circ - C) = b \sin C$。
:::

用文字说：面积等于两边与它们夹角的正弦的乘积的一半。

::: example ex:law-area (已知两边及其夹角)
一个三角形的两边分别为 7 和 10，它们之间的夹角是 $120^\circ$。它的面积是
$$ \frac12 \cdot 7 \cdot 10 \cdot \sin 120^\circ = 35 \cdot \frac{\sqrt3}{2} = \frac{35\sqrt3}{2} \approx 30.31 . $$
:::

::: example ex:law-octagon (一个正八边形)
一个正八边形的八个顶点位于一个半径为1的圆上。从圆心到各个顶点的连线将它分成八个三角形。每个三角形有两条边长为1，夹角为$\frac{360^\circ}{8} = 45^\circ$。因此，八边形的面积是$8 \cdot \frac12 \sin 45^\circ = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 \approx 2.83$。圆的面积是$\pi \approx 3.14$，略大一些。
:::

## 正弦定理

三个面积公式相等。这个简单的事实给出了第一条定理。

::: theorem thm:law-sines (正弦定理)
在任意三角形$ABC$中，
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} . $$ {#eq:law-sines}
:::

::: proof
由@prop:law-area得$\frac12 bc \sin A = \frac12 ca \sin B = \frac12 ab \sin C$。将每一项除以$\frac12 abc$，得到$\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c}$。这些数都是正数，所以可以取倒数。
:::

**正弦定理**指出，三角形各边与它所对角的正弦之比相等。正如S16所证明的（@thm:iso-larger-side），角越大，对边越长，但边长之比并不等于角度之比。边长之比等于这些角的正弦之比。

::: example ex:law-asa (两个角和一条边)
在三角形中，$A = 40^\circ$，$B = 65^\circ$和$c = 12$。求其他边长。

第三个角是 $C = 180^\circ - 40^\circ - 65^\circ = 75^\circ$。根据正弦定理，
$$ a = \frac{c \sin A}{\sin C} = \frac{12 \sin 40^\circ}{\sin 75^\circ} \approx 7.99, \qquad b = \frac{c \sin B}{\sin C} = \frac{12 \sin 65^\circ}{\sin 75^\circ} \approx 11.26 . $$
:::

::: example ex:law-river (河的宽度)
河岸一侧的两点$A$和$B$相距200米。另一侧有一棵树$T$。在近岸测得角度$TAB = 52^\circ$和$TBA = 71^\circ$。河流宽度是多少？

$T$处的角是$180^\circ - 52^\circ - 71^\circ = 57^\circ$。在三角形$ABT$中，根据正弦定理，得$AT = \frac{200 \sin 71^\circ}{\sin 57^\circ} \approx 225.48$米。宽度是从$T$到河岸的高。如同第3章所述，它是$AT \sin 52^\circ \approx 177.68$米。
:::

## 公比与外接圆

公比$\frac{a}{\sin A}$具有意义。每一个三角形都有一个外接圆，即通过其三个顶点的圆（@def:ctr-circumcentre）。设$R$为其半径。

::: theorem thm:law-sines-circle (公比是直径)
在每一个三角形$ABC$中，设外接圆半径为$R$，则
$$ \frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} = 2R . $$
:::

::: proof
由@thm:law-sines可知，只需证明$a = 2R \sin A$。设$O$为外接圆的圆心，设$BD$为过$B$的直径，因此$BD = 2R$（@fig:law-circum）。

若$A = 90^\circ$，则$BC$是直径（@cor:cir-semicircle），且$a = 2R = 2R \sin 90^\circ$。

若$A \ne 90^\circ$，则$D \ne C$，且角$BCD$所对的是直径$BD$，因此它是直角（@cor:cir-semicircle）。在直角三角形$BCD$中，$a = BC = BD \sin \angle BDC = 2R \sin \angle BDC$。

若$A$和$D$位于$BC$同侧，则角$BAC$与角$BDC$对同弧，故$\angle BDC = A$（@cor:cir-same-arc）。若位于异侧，则$ABDC$为圆内接四边形，故$\angle BDC = 180^\circ - A$（@thm:cir-cyclic）。两种情形下，由@prop:law-supplement均得$\sin \angle BDC = \sin A$，且$a = 2R \sin A$。
:::

::: figure fig:law-circum {fig=s19-law-circum width=0.5}
外接圆的直径$BD$。角$BCD$是直角，角$D$等于角$A$。所以$a = 2R \sin A$。
:::

::: example ex:law-radius (外接圆半径)
一个三角形有$a = 6$和$A = 30^\circ$。无论其他部分怎样，它的外接圆半径都是$R = \frac{a}{2 \sin A} = \frac{6}{2 \cdot \frac12} = 6$。所有这些三角形都在同一个半径为6的圆内，边$a$是该圆的一条固定弦。
:::

::: check chk:law-sines
1. 求一个三角形的面积，其边长为$b = 6$、$c = 9$和$A = 150^\circ$。
2. 在三角形中，$A = 35^\circ$，$C = 100^\circ$和$a = 10$。求$b$。
3. 一个三角形的三个角分别为$30^\circ$、$60^\circ$和$90^\circ$，其外接圆半径为5。求它的三边。
:::
