---
title: 余弦定理
---

正弦定理需要一个角及其对边。在@fig:law-opening所示的湖中，我们知道两条边及它们之间的夹角，但没有一条边与已知角相对。因此，正弦定理用不上。我们需要一个能联系三边和一个角的定理。

## 带修正项的勾股定理

::: theorem thm:law-cosines (余弦定理)
在每一个三角形$ABC$中，
$$ c^2 = a^2 + b^2 - 2ab \cos C . $$ {#eq:law-cosines}
同样地，$a^2 = b^2 + c^2 - 2bc \cos A$和$b^2 = c^2 + a^2 - 2ca \cos B$。
:::

::: proof
将三角形放在坐标平面上，使$C$位于原点，$B = (a, 0)$在正$x$轴上，且$A$在$x$轴上方（@fig:law-cosines）。角$C$的顶点在原点，一条边沿正$x$轴，其另一条边上的点$A$到原点的距离为$b$。因此，由@def:law-obtuse可知，对$A = (x, y)$有$\cos C = \frac{x}{b}$和$\sin C = \frac{y}{b}$。即$A = (b \cos C, b \sin C)$。这对锐角、直角或钝角$C$都成立。由距离公式（@cor:pyt-distance）可得，
$$ c^2 = (b \cos C - a)^2 + (b \sin C)^2 = b^2 \cos^2 C - 2ab \cos C + a^2 + b^2 \sin^2 C . $$
由于$\cos^2 C + \sin^2 C = 1$，这是$a^2 + b^2 - 2ab \cos C$。
:::

::: figure fig:law-cosines {fig=s19-law-cosines width=1}
顶点$C$在原点，顶点$B = (a, 0)$。顶点$A$是点$(b \cos C, b \sin C)$。（a）若角$C$为锐角，其第一个坐标为正。（b）若角$C$为钝角，其第一个坐标为负。
:::

**余弦定理**包含勾股定理。若$C = 90^\circ$，则$\cos C = 0$，且$c^2 = a^2 + b^2$。对于其他角度，项$-2ab \cos C$修正和$a^2 + b^2$。若$C$是锐角，则$\cos C > 0$，且$c^2$小于$a^2 + b^2$。若$C$是钝角，则$\cos C < 0$，且$c^2$大于$a^2 + b^2$。这就是S16中关于锐角、直角和钝角三角形的检验（@thm:pyt-acute-obtuse），现在能算出精确的数值。

::: example ex:law-lake (横跨湖面)
在@fig:law-opening中，设$a = CB = 320$m，$b = CA = 250$m，$C = 72^\circ$。则
$$ c^2 = 320^2 + 250^2 - 2 \cdot 320 \cdot 250 \cos 72^\circ \approx 102400 + 62500 - 49442.7 = 115457.3 , $$
所以横跨湖面的距离是$c \approx 339.8$m。
:::

## 由三边求角度

由@eq:law-cosines解$\cos C$：

::: corollary cor:law-cos-angle (边所形成的角)
在每一个三角形中 $ABC$，
$$ \cos C = \frac{a^2 + b^2 - c^2}{2ab}, \qquad \cos A = \frac{b^2 + c^2 - a^2}{2bc}, \qquad \cos B = \frac{c^2 + a^2 - b^2}{2ca} . $$
:::

由@prop:law-cosine-fixes可知，余弦确定了角度。因此，三条边确定了三个角，这正如S16中的SSS判定所说的（@thm:cgr-sss）。现在我们可以把它们算出来。

::: example ex:law-sss (边长为 4、5 和 6 的三角形)
设$a = 4$、$b = 5$和$c = 6$。则
$$ \cos C = \frac{16 + 25 - 36}{40} = \frac18, \qquad \cos A = \frac{25 + 36 - 16}{60} = \frac34 . $$
所以$C \approx 82.82^\circ$和$A \approx 41.41^\circ$，以及$B = 180^\circ - A - C \approx 55.77^\circ$。最大的角是锐角，因此这个三角形是锐角三角形。看这些数字：$C$是$A$的两倍。@exr:law-double证明了这一点。
:::

::: example ex:law-walk (一个三角形中的旅程)
在@ex:hgt-two-legs中，一个步行者沿$030^\circ$的方位走10 km到$T$，再沿$110^\circ$的方位走6 km到$E$。在$T$处，回到起点$S$的方位是$210^\circ$（@prop:hgt-back），到$E$的方位是$110^\circ$。所以角$STE$是$210^\circ - 110^\circ = 100^\circ$。根据余弦定理，
$$ SE^2 = 10^2 + 6^2 - 2 \cdot 10 \cdot 6 \cos 100^\circ \approx 136 + 20.84 = 156.84 , $$
而$SE \approx 12.52$km，与第三章相同。这里钝角的余弦为负，所以修正项是加到$136$上的。
:::

::: pitfall pit:law-order (按正确顺序计算)
在$a^2 + b^2 - 2ab \cos C$中，先乘后减。一个常见错误计算出$(a^2 + b^2 - 2ab) \cos C$。用$C = 90^\circ$检验：正确公式得到$a^2 + b^2$，错误公式得到0。
:::

::: check chk:law-cosines
1. 一个三角形有$b = 5$、$c = 8$和$A = 60^\circ$。求$a$的精确值。
2. 求边长为7、8和13的三角形中最大的角。
3. 边长为6、9和11的三角形是锐角三角形、直角三角形还是钝角三角形？
:::
