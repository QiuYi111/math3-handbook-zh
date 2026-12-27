---
title: 两个相等的角
---

要证明两个三角形相似，不必找出放大变换和平移。和第五章判断全等一样，只要一个简短的判定方法就够了。对相似三角形来说，这个判定方法只需两个角。

## AA 判定法

::: theorem thm:simf-aa (AA 判定法)
设$ABC$和$DEF$为三角形，
$$
\angle A = \angle D, \qquad \angle B = \angle E.
$$
那么$ABC \sim DEF$。所以$\angle C = \angle F$，并且
$$
\frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA}.
$$
:::

AA 的意思是“角、角”。@thm:simf-aa中的结论就是 **AA 判定法**。@fig:simf-aa-proof展示了证明的两个步骤：先放大到合适的大小，再用第五章的 ASA 判定法。

::: figure fig:simf-aa-proof {fig=s12-simf-aa-proof width=0.85}
AA 判定法的证明。以$A$为中心、相似比为$k = DE \div AB$的放大变换把$ABC$变到$AB_1C_1$，且$AB_1 = DE$。那么$AB_1C_1$和$DEF$有一条对应边相等，且这条边两端的两个角对应相等，所以它们全等。
:::

::: proof
设 $k = DE \div AB$。以 $A$ 为位似中心、相似比为 $k$ 的放大变换，将 $B$ 变换到 $B_1$，并将 $C$ 变换到 $C_1$。则 $AB_1 = k \times AB = DE$。

$AB_1C_1$在$A$处的角与$ABC$在$A$处的角有相同的边，因为$B_1$在射线$AB$上，且$C_1$在射线$AC$上。所以它等于$\angle A$，也等于$\angle D$。由@prop:simf-basic可知，$B_1$处的角等于$\angle B$，也等于$\angle E$。

所以$AB_1C_1$和$DEF$有$AB_1 = DE$，且这些边两端的角相等。由@thm:cng-asa得$AB_1C_1 \cong DEF$。一系列平移、翻转和旋转将$AB_1C_1$映射到$DEF$。先放大，再进行这一系列操作，将$ABC$映射到$DEF$，所以$ABC \sim DEF$。其余部分由@prop:simf-parts得出。
:::

第二章的角和说明了为什么两个角就够了。如果一个三角形的两个角分别等于另一个三角形的两个角，那么由@cor:asum-third-angle可知，第三个角也相等。所以AA判定法说：三个角分别相等的三角形相似。对于两个直角三角形，再有一对角相等就够了。

与@sec:simf-similar比较。对于四边形，角相等并不能使图形相似。对于三角形则可以。三角形在保持角度不变时无法改变形状，而正方形会变成矩形。

## 利用影子测高度

太阳很远，因此它的光线是平行的。在某一时刻，这些光线在平地上形成的角度处处相同。@fig:simf-shadow展示了一棵树和一根棍子在阳光下的情形。

::: figure fig:simf-shadow {fig=s12-simf-shadow width=0.85}
同一时刻，平地上的树和一根木棍。木棍高1.5米，影子长2米。树的影子长12米。太阳的光线平行，所以这两个直角三角形有相同的角。
:::

::: example ex:simf-shadow (一棵树的高度)
一根1.5米高的木棍直立着，影子长2米。同一时刻，一棵树的影子长12米。这棵树有多高？

第一步：木棍和树竖直立着，因此它们与地面都形成直角。

第二步：太阳的光线是平行的，地面是一条截线。因此，光线与地面之间的夹角是同位角，根据@prop:apl-corresponding它们相等。

第3步：由@thm:simf-aa可知，树构成的三角形与木棍构成的三角形相似。两条影子的边是对应边，因此相似比为$k = 12 \div 2 = 6$。

第4步．树的高度是 $6 \times 1.5 = 9$ 米。
:::

你也可以将答案写成一个比例方程。如果$h$是树的高度，那么
$$
\frac{h}{1.5} = \frac{12}{2}, \qquad h = 1.5 \times 6 = 9.
$$

## 河的宽度

现在我们回到 Mai 和开头的那条河。@fig:simf-river显示了她的四根木棍。

::: figure fig:simf-river {fig=s12-simf-river width=0.55}
从上方看到的 Mai 的木棍。$A$和$C$处的角是直角，$B$处的两个角是对顶角。所以三角形$ABT$和$CBD$相似，且$AT \div CD = AB \div CB$。
:::

::: example ex:simf-river (河对岸)
木棍$A$正对着树$T$。Mai 测得$AB = 12$、$BC = 4$和$CD = 5$。角$A$和$C$是直角，$T$、$B$和$D$在同一条直线上。这条河有多宽？

第一步：角$ABT$和角$CBD$是对顶角，因此它们相等（依据@thm:apl-vertically-opposite）。

步骤2. $A$和$C$处的角是直角。由@thm:simf-aa得$ABT \sim CBD$。

第3步：边$AB$与边$CB$对应，因此从$CBD$到$ABT$的相似比是$12 \div 4 = 3$。

第4步：边$AT$与边$CD$对应，所以$AT = 3 \times 5 = 15$米。河宽15米。
:::

在第五章，一位测量员用两个全等三角形测出了河的宽度。那种方法需要离开河岸走出一段与河宽相等的距离。Mai 只离开河岸走了 5 米，因为她可以把$BC$做得很短，再乘以相似比。

::: check chk:simf-two-angles
1. 一个三角形的角是$50^\circ$和$60^\circ$。另一个三角形的角是$60^\circ$和$70^\circ$。它们相似吗？
2. 一根2米高的杆子投下3米长的影子。同一时刻，一栋楼投下18米长的影子。这栋楼有多高？
3. 两个直角三角形各自都有一个角为$30^\circ$。它们相似吗？为什么？
:::
