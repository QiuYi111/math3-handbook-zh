---
title: 练习
---

::: exercise exr:cop-midpoints {level=1}
设 $A = (-2, 3)$ 和 $B = (6, -1)$。

（a）求$AB$的中点。

(b) 求长度 $AB$。

(c) 求线段 $AB$ 上的点 $P$，该点满足 $AP : PB = 1 : 3$。
:::

::: exercise exr:cop-slopes-classify {level=1}
判断下列两条直线是平行、垂直，还是既不平行也不垂直。

（a）$y = 3x - 2$和$6x - 2y = 7$。

（b）$y = -\frac14 x + 1$和$y = 4x$。

（c）$2x + 3y = 6$和$3x - 2y = 1$。

（d）$y = 2x$和$y = -2x$。
:::

::: exercise exr:cop-circle-centre {level=1}
（a）写出圆心为$(-1, 2)$、半径为 3 的圆的方程。

(b) 求圆 $x^2 + y^2 - 10y = 0$的圆心和半径。

点$(4, 1)$在圆$x^2 + y^2 - 4x + 2y - 4 = 0$内部、圆上，还是圆外？
:::

::: exercise exr:cop-right-check {level=1}
用两种方法证明顶点为$(1, 1)$、$(5, 3)$和$(3, 7)$的三角形有一个直角：第一次使用勾股定理的逆定理，第二次使用斜率。该三角形也是等腰三角形吗？
:::

::: exercise exr:cop-tangent-line {level=1}
求圆 $x^2 + y^2 = 25$ 在点 $(3, -4)$ 及点 $(-5, 0)$ 处的切线。
:::

::: exercise exr:cop-centroid-numbers {level=1}
（a）求顶点为$(0, 0)$、$(6, 0)$和$(0, 9)$的三角形的重心。

（b）一个三角形$ABC$有$A = (2, 5)$，$B = (-1, 1)$和重心$G = (1, 2)$。求$C$。
:::

::: exercise exr:cop-parallelogram-fourth {level=2}
点$A = (1, 2)$、$B = (5, 3)$和$C = (6, 7)$是平行四边形$ABCD$的三个顶点。求$D$，并用斜率验证答案。
:::

::: exercise exr:cop-rhombus-diagonals {level=2}
用坐标法证明菱形的对角线互相垂直。采用@ex:cop-parallelogram中的放法，使$a^2 = b^2 + c^2$。
:::

::: exercise exr:cop-rectangle-diagonals {level=2}
用坐标法证明：对角线相等的平行四边形是矩形。
:::

::: exercise exr:cop-parallelogram-law {level=2}
证明：在每个平行四边形$ABCD$中，
$$ AC^2 + BD^2 = 2\,AB^2 + 2\,AD^2 . $$
然后用第二种方法证明：在三角形$ABD$中利用@thm:cop-apollonius。
:::

::: exercise exr:cop-isosceles-medians {level=2}
用坐标法证明：在三角形$ABC$中，若$AB = AC$，则从$B$和从$C$引出的中线相等。为什么这里可以采用$A = (0, 2h)$、$B = (-2b, 0)$、$C = (2b, 0)$的放法，而@pit:cop-special-position却提醒不要用这种放法？
:::

::: exercise exr:cop-perp-bisector-equation {level=2}
求连接$A = (1, 2)$与$B = (5, 4)$的线段的垂直平分线方程。用两种方法：一种用中点和斜率，另一种用条件$PA^2 = PB^2$（其中$P = (x, y)$）。
:::

::: exercise exr:cop-centres-numbers {level=2}
对于三角形$A = (0, 4)$、$B = (-2, 0)$、$C = (6, 0)$，用@sec:cop-centres中的公式求垂心$H$、外心$O$和重心$G$。验证$OA = OB = OC$，并验证$G$把$HO$按比例$2 : 1$分成两段。
:::

::: exercise exr:cop-enlargement {level=2}
设$E$是@prop:cop-enlargement的放大变换$(x, y) \mapsto (3x, 3y)$。

（a）求直线 $y = 2x + 1$的像。

(b) 求圆 $x^2 + y^2 = 4$的像。
:::

::: exercise exr:cop-line-circle {level=2}
(a) 求圆 $x^2 + y^2 = 10$ 与直线 $y = 2x - 5$ 的公共点。

（b）对于哪些数值$k$，直线$y = 2x + k$是圆$x^2 + y^2 = 5$的切线？用圆心到直线的距离验证你的答案。
:::

::: exercise exr:cop-trapezoid-midsegment {level=2}
梯形$ABCD$中，$AB \parallel DC$。设$M$、$N$分别是$AD$、$BC$的中点。用坐标法证明$MN \parallel AB$和$MN = \frac12 (AB + DC)$。你的放置需要用到几个字母？
:::

::: exercise exr:cop-shoelace {level=2}
（a）使用@eq:cop-triangle-area求顶点为$(2, 1)$、$(7, 3)$和$(4, 8)$的三角形的面积。

（b）用@sec:cop-choosing中的鞋带公式，求顶点依次为$(1, 1)$、$(7, 2)$、$(6, 6)$、$(2, 5)$的四边形的面积。第10章用割补矩形的方法求过这个面积，请比较两种方法。
:::

::: exercise exr:cop-thales-converse {level=2}
用坐标法证明@cor:cir-semicircle(b)。设$A = (-r, 0)$，$B = (r, 0)$，设点$P$满足$\angle APB = 90^\circ$。证明$P$在圆$x^2 + y^2 = r^2$上。
:::

::: exercise exr:cop-outside {level=3}
设$A = (x_1, y_1)$和$B = (x_2, y_2)$是不同的点，且$t > 1$。设
$$ P = \bigl( x_1 + t(x_2 - x_1),\ y_1 + t(y_2 - y_1) \bigr) . $$

（a）证明：$P$在直线$AB$上；$AP = t \cdot AB$和$BP = (t - 1) \cdot AB$；$B$在$A$与$P$之间。

（b）求直线AB上满足$AP = 3\,AB$且$B$在$A$与$P$之间的点$P$，其中$A = (1, 1)$，$B = (3, 2)$。
:::

::: exercise exr:cop-varignon-line {level=3}
在@thm:cop-varignon中，设$A \ne C$，$B \ne D$。证明：中点$P$、$Q$、$R$共线，当且仅当直线$AC$与$BD$平行或重合。举例说明：给出四个点$A$、$B$、$C$、$D$，其中任意三点都不共线，且符合上述情形。
:::

::: exercise exr:cop-distance-line {level=3}
（a）设$\ell$为直线$px + qy = r$，其中$p$和$q$不同时为0。证明：从原点$O$向$\ell$所作的垂线的垂足为
$$ F = \left( \frac{pr}{p^2 + q^2},\ \frac{qr}{p^2 + q^2} \right) , $$
且$O$到$\ell$的距离为$\frac{|r|}{\sqrt{p^2 + q^2}}$。

（b）平移原点，证明点$(x_0, y_0)$到$\ell$的距离为$\frac{|p x_0 + q y_0 - r|}{\sqrt{p^2 + q^2}}$。用@ex:cop-foot来检验。
:::

::: exercise exr:cop-line-points {level=3}
设$\ell$是经过$P = (p, q)$的一条直线。如果$\ell$的斜率为$m$，就取$u = \frac{1}{\sqrt{1 + m^2}}$和$v = \frac{m}{\sqrt{1 + m^2}}$。如果$\ell$是竖直的，就取$u = 0$和$v = 1$。对每个数$t$，设$X_t = (p + tu, q + tv)$。证明：$u^2 + v^2 = 1$；每个$X_t$都在$\ell$上，且满足$P X_t = |t|$；$\ell$上的每个点都是唯一一个$t$对应的$X_t$。
:::

::: exercise exr:cop-euler-isosceles {level=3}
采用@sec:cop-centres中$A = (0, a)$、$B = (b, 0)$、$C = (c, 0)$的放法。证明：$AB = AC$当且仅当$b + c = 0$；此时$O$、$G$、$H$都在$y$轴上。非等边的等腰三角形的欧拉线是什么？
:::

::: exercise exr:cop-incentre {level=3}
设 $A = (0, 0)$、$B = (4, 0)$ 和 $C = (0, 3)$。

（a）内心$I$在三角形内部，且到三边的距离相等。说明为什么对某个$s > 0$，有$I = (s, s)$，并用@exr:cop-distance-line求出$s$。

(b) 逐坐标验证$I = \frac{a A + b B + c C}{a + b + c}$成立，其中$a = BC$、$b = CA$和$c = AB$。该公式对每个三角形都成立。为什么这会使@thm:ctr-incentre的坐标证明变得冗长？
:::

::: exercise exr:cop-nine-point {level=4}
采用@sec:cop-centres中点的位置，并令$N$为$OH$的中点。

（a）证明 $N = \left( \frac{b + c}{4}, \frac{a^2 - bc}{4a} \right)$。

（b）证明$N$到$BC$的中点$D$、到从$A$引出的高线的垂足$(0, 0)$，以及到$AH$的中点的距离相等。

(c) 证明这个距离是外接圆半径$R = OB$的一半。

（d）说明（b）和（c）为何能证明@rem:ctr-nine-point中的九个点位于以$N$为圆心、$\frac12 R$为半径的圆上。
:::
