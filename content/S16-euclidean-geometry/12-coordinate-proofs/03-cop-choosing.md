---
title: 选择坐标轴
---

现在我们用坐标来证明定理。这项工作分两步：先把图形放到坐标轴上，再计算。坐标轴选得好，计算就短；选得不好，计算就长，或者证明不出定理的全部内容。

::: definition def:cop-coordinate-proof (坐标证明)
定理的**坐标证明**，就是先选好坐标轴，用字母给图形中各点的坐标，再用@sec:cop-axes和@sec:cop-lines的公式计算，从而证明该命题。
:::

## 我们可以选择坐标轴

在@def:cop-axes中，$x$轴、点$O$以及坐标轴上的对应关系都是自由选择的。因此，在证明过程中，我们可以将原点置于图形的任意一点，且让$x$轴沿通过该点的任意一条直线放置。我们还可以选择每条$O$轴上哪一侧被赋予正数（@def:prf-axiom-ruler(c)）。本书中的定理涉及长度、角度、平行线和中点，而这些内容均不依赖于坐标轴。坐标轴只是我们像摆放尺子一样，根据需要将其放置在图形上的工具。

下面四条规则很有帮助：

1. 将坐标原点置于多个条件交汇的点上，例如顶点或中点，并将坐标轴沿图形的一条线放置。
2. 用字母表示坐标，不用数字。用数字证明，只能证明一个图形的结论。
3. 若证明需要中点，就将$a$改为$2a$。这样得到的中点坐标就不会有分数。
4. 数一数字母，如同@pit:cop-special-position下面所示。

## 平行四边形与中点

::: example ex:cop-parallelogram (平行四边形的对角线互相平分)
我们用坐标证明平行四边形的对角线互相平分，如@thm:pgm-properties所示。设$ABCD$为平行四边形。把$A$放在原点，$x$轴沿$AB$放置，且$B$在正半轴上，于是$A = (0, 0)$，$B = (a, 0)$，其中$a > 0$（@fig:cop-placing(a)）。设$D = (b, c)$；则$c \ne 0$，因为$D$不在直线$AB$上。设$C = (p, q)$。

边$DC$平行于$AB$，后者是水平的，因此$DC$是水平的（@thm:cop-parallel），且$q = c$。边$BC$平行于$AD$。若$b \ne 0$，则直线$AD$的斜率为$\frac{c}{b}$，直线$BC$的斜率为$\frac{c}{p - a}$，所以$p - a = b$。若$b = 0$，则直线$AD$是垂直的，因此$BC$也是垂直的，且$p = a = a + b$。在两种情况下
$$ C = (a + b,\ c) . $$
由@cor:cop-midpoint可知，$AC$的中点是$\left( \frac{a + b}{2}, \frac{c}{2} \right)$，而$BD$的中点也是$\left( \frac{a + b}{2}, \frac{c}{2} \right)$。因此对角线相交于同一个中点，且互相平分。距离公式可直接得出其他性质：$AB = DC = a$和$AD^2 = BC^2 = b^2 + c^2$。
:::

::: figure fig:cop-placing {fig=s16-cop-placing width=0.85}
(a) 一个顶点 $A$ 在原点、边 $AB$ 在 $x$ 轴上的平行四边形。(b) 一个顶点 $B$ 在原点、边 $BC$ 在 $x$ 轴上的三角形；坐标有一个系数 2，所以中点 $M$ 和 $N$ 都不是分数。
:::

::: example ex:cop-midpoint-theorem (中点定理)
设$M$和$N$分别为三角形$ABC$的边$AB$和$AC$的中点。我们再次证明@thm:pgm-midpoint：$MN \parallel BC$和$MN = \frac12 BC$。

将$B$置于原点，使$x$轴沿$BC$方向，取$B = (0, 0)$、$C = (2c, 0)$和$A = (2a, 2b)$，其中$c > 0$和$b \ne 0$（见@fig:cop-placing(b)）。然后
$$ M = (a, b) , \qquad N = (a + c,\ b) . $$
两个点的$y$坐标都是$b$，所以$MN$是水平的，与$BC$平行，且$MN \parallel BC$，因为$b \ne 0$。由@prop:cop-level-distance，$MN = (a + c) - a = c$，$BC = 2c$。
:::

与第五章的证明相比，后者需要一个额外的平行四边形，并需仔细考察线段的边长。而在这里，工作集中在@sec:cop-axes和@sec:cop-lines上，证明本身仅几行。

::: pitfall pit:cop-special-position (一种会漏掉情况的坐标轴选法)
一个学生证明了关于所有顶点为$A = (0, a)$、$B = (-b, 0)$和$C = (b, 0)$的三角形的定理。计算过程简短且正确。但在这个三角形$AB = AC = \sqrt{a^2 + b^2}$中，它是等腰三角形，因此该证明仅适用于等腰三角形。

数一数字母就能发现错误。在坐标轴选定的情况下，三角形由三个数确定，例如它的三条边（@thm:cgr-sss）。所以一般三角形的放置需要三个字母。@ex:cop-midpoint-theorem的放置用了三个字母：$a$、$b$和$c$，而上面的放置只用了两个。一般地，$n$个点有$2n$个坐标，选坐标轴可以固定其中三个：原点的两个坐标和$x$轴的方向。所以由$n$个自由点组成的图形需要$2n - 3$个字母。平行四边形由它的三个顶点确定，所以需要$2 \cdot 3 - 3 = 3$个字母，如@ex:cop-parallelogram所示。四边形需要5个字母。
:::

## 任意四边形的瓦里尼翁定理

下一个引理说明四个点构成平行四边形的条件。它考察从一个点到下一个点的步骤：两个坐标的改变量。

::: lemma lem:cop-same-steps (相等的平移得到平行四边形)
设$P$、$Q$、$R$、$S$为点，使得$P$、$Q$、$R$不共线，且
$$ x_Q - x_P = x_R - x_S , \qquad y_Q - y_P = y_R - y_S . $$
则$PQRS$是平行四边形，且$PQ = SR$。
:::

::: proof
由这些方程得$x_P + x_R = x_Q + x_S$和$y_P + y_R = y_Q + y_S$。由@cor:cop-midpoint知，线段$PR$和$QS$有同一个中点$M$。点$Q$不在直线$PR$上，所以两条对角线是不同的线段，它们在$M$处互相平分。由@thm:pgm-tests中的判定(c)知，$PQRS$是平行四边形。由@eq:cop-distance得$PQ^2 = (x_Q - x_P)^2 + (y_Q - y_P)^2 = SR^2$。
:::

::: theorem thm:cop-varignon (用坐标证明瓦里尼翁定理)
设$A$、$B$、$C$、$D$为四个点，设$P$、$Q$、$R$、$S$分别为$AB$、$BC$、$CD$、$DA$的中点。若$P$、$Q$、$R$不共线，则$PQRS$是平行四边形。它的边$PQ$和$SR$的斜率与$AC$相同或像$AC$一样竖直，且$PQ = SR = \frac12 AC$。
:::

::: proof
由@cor:cop-midpoint，
$$ x_Q - x_P = \frac{x_B + x_C}{2} - \frac{x_A + x_B}{2} = \frac{x_C - x_A}{2} , \qquad x_R - x_S = \frac{x_C + x_D}{2} - \frac{x_D + x_A}{2} = \frac{x_C - x_A}{2} , $$
同样的结论适用于$y$坐标。由@lem:cop-same-steps知，$PQRS$是平行四边形。从$P$到$Q$的步骤是从$A$到$C$的步骤的一半，因此这两条直线要么斜率相同，要么都竖直，且由@eq:cop-distance得$PQ^2 = \frac14 AC^2$。
:::

第五章对凸四边形证明了瓦里尼翁定理（@thm:pgm-varignon），证明中需谨慎处理直线的两侧。坐标法无需如此谨慎：它也适用于箭头形和交叉四边形（@fig:cop-varignon）。关于$P$、$Q$、$R$的条件只在特殊情况下不成立，而@exr:cop-varignon-line发现了这一特殊情况。这是坐标法的优点：计算不取决于点在直线上的顺序，也不取决于直线的哪一侧。@sec:cop-compare表明，同样的结论也可能隐去某些情形。

::: figure fig:cop-varignon {fig=s16-cop-varignon width=0.8}
（a）箭头形四边形（即在$C$处有一个大于$180^\circ$的角的四边形）和（b）交叉四边形的边的中点$P$、$Q$、$R$、$S$。在两种情况下，$PQRS$都是平行四边形，其边分别与虚线对角线$AC$和$BD$平行。
:::

## 中线的长度

::: theorem thm:cop-apollonius (阿波罗尼奥斯定理)
设$D$为三角形$ABC$的边$BC$的中点。则
$$ AB^2 + AC^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

::: proof
令$D$在原点，$x$轴沿$BC$：$B = (-d, 0)$，$C = (d, 0)$，其中$d > 0$，以及$A = (p, q)$，其中$q \ne 0$。这是一个三角形所需的三个字母。由@eq:cop-distance，
$$ AB^2 + AC^2 = (p + d)^2 + q^2 + (p - d)^2 + q^2 = 2(p^2 + q^2) + 2d^2 = 2\,AD^2 + 2\,BD^2 . $$
:::

由边长$a = BC$、$b = CA$和$c = AB$，定理给出中线的长度：$BD = \frac{a}{2}$，所以
$$ AD^2 = \frac{2b^2 + 2c^2 - a^2}{4} . $$ {#eq:cop-median}

::: example ex:cop-median (由三边求中线)
一个三角形的三边为$AB = 5$、$AC = 7$和$BC = 6$。由@eq:cop-median，从$A$引出的中线满足$AD^2 = \frac{50 + 98 - 36}{4} = 28$，所以$AD = 2\sqrt7 \approx 5.29$。
:::

## 由坐标求面积

本部分使用三角形面积公式$\frac12 \cdot \text{base} \cdot \text{height}$，该公式在第十章由面积公理证明。

::: proposition prop:cop-triangle-area (由顶点求三角形的面积)
设$A = (x_A, y_A)$、$B = (x_B, y_B)$和$C = (x_C, y_C)$为三角形的顶点。记$p = x_B - x_A$，$q = y_B - y_A$，$u = x_C - x_A$，$v = y_C - y_A$。则
$$ \operatorname{area}(ABC) = \tfrac12\,|pv - qu| . $$ {#eq:cop-triangle-area}
:::

::: proof
直线$AB$的方程是$qx - py = q x_A - p y_A$。点$A$满足该方程，点$B$也满足，因为$q(x_A + p) - p(y_A + q) = q x_A - p y_A$。由@exr:cop-distance-line(b)，从$C$引出的高是
$$ h = \frac{|q x_C - p y_C - q x_A + p y_A|}{\sqrt{p^2 + q^2}} = \frac{|qu - pv|}{\sqrt{p^2 + q^2}} , $$
且底边是$AB = \sqrt{p^2 + q^2}$。所以面积是$\frac12 \cdot AB \cdot h = \frac12 |pv - qu|$。
:::

如果我们把$pv - qu$展开，得到
$$ (x_A y_B - x_B y_A) + (x_B y_C - x_C y_B) + (x_C y_A - x_A y_C) . $$
同样的规律给出了边不相交的多边形$P_1 P_2 \dots P_n$的面积：它是$x_i y_{i+1} - x_{i+1} y_i$这些数之和的绝对值的$\frac12$，其中$P_{n+1}$表示$P_1$。这称为鞋带公式。这里我们不证明一般情形，即$n > 3$；@exr:cop-shoelace在第十章的一个例子中进行了验证。

::: check chk:cop-choosing
1. 一般矩形的放置需要几个字母？正方形呢？
2. 一名学生用$A = (0, 0)$、$B = (a, 0)$、$C = (a, c)$和$D = (0, c)$证明了一个关于所有平行四边形的结论。这名学生证明了什么？
3. 一个三角形的三边分别为$AB = 4$、$AC = 6$和$BC = 8$。求从$A$引出的中线的长度。
4. 求顶点为$(1, 1)$、$(5, 2)$和$(2, 4)$的三角形的面积。
:::
