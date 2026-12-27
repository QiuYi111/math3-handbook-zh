---
title: 答案与解法
---

## 自我检测

::: answer chk:cop-axes
1. $\left( \frac{-3 + 7}{2}, \frac{5 - 1}{2} \right) = (2, 2)$.
2. 由@eq:cop-section及$m = 2$与$n = 1$得：$\left( \frac{0 + 2 \cdot 9}{3}, \frac{0 + 2 \cdot 6}{3} \right) = (6, 4)$。
3. 垂足可由@thm:pll-perpendicular-exists得到。@thm:cop-coordinates的证明借助@cor:pll-perp-to-parallel使用平行公设：一条垂直于$y$轴的直线与每条竖直线相交，并且垂直于它。
:::

::: answer chk:cop-lines
1. 斜率是$\frac{-4 - 4}{3 - (-1)} = -2$，直线是$y - 4 = -2(x + 1)$，或$y = -2x + 2$。
2. 第二条线是$y = -\frac32 x + \frac52$。两条直线的斜率乘积是$\frac23 \cdot \left( -\frac32 \right) = -1$，因此这两条直线互相垂直。
3. 如果$m_1 = m_2$，两条直线平行或重合，它们不一定相交。这个证明需要一个公共点$P$。
:::

::: answer chk:cop-choosing
1. 选定坐标轴后，矩形由两条相邻边确定，所以需要2个字母，例如$A = (0, 0)$、$B = (a, 0)$、$C = (a, c)$、$D = (0, c)$。正方形需要1个字母。
2. 这个放置方式只用2个字母，并且在$A$处有直角。所以学生只证明了矩形的情形。
3. 由@eq:cop-median，$AD^2 = \frac{2 \cdot 16 + 2 \cdot 36 - 64}{4} = 10$，所以$AD = \sqrt{10} \approx 3.16$。
4. $p = 4$，$q = 1$，$u = 1$，$v = 3$，所以面积是$\frac12 |12 - 1| = \frac{11}{2}$。
:::

::: answer chk:cop-centres
1. $\left( \frac{-2 + 4 + 1}{3}, \frac{1 - 3 + 8}{3} \right) = (1, 2)$.
2. $H = \left( 0, -\frac{(-1) \cdot 4}{2} \right) = (0, 2)$、$O = \left( \frac32, \frac{4 - 4}{4} \right) = \left( \frac32, 0 \right)$和$G = \left( 1, \frac23 \right)$。然后$\frac13 (0 + 3) = 1$和$\frac13 (2 + 0) = \frac23$。这里$H = A$和$O$是$BC$的中点：三角形在$A$处有一个直角。
3. 直线$BC$是$x$轴，因此过$A$且垂直于它的直线，是过$A$的竖直线，也就是$y$轴。
:::

::: answer chk:cop-circles
1. $(x + 4)^2 + (y - 1)^2 = 16 + 1 - 8 = 9$，所以圆心是 $(-4, 1)$，半径是 3。
2. 由@eq:cop-tangent，$x - 3y = 10$。
3. 代入$y = 4 - x$：由$x^2 + (4 - x)^2 = 4$得$x^2 - 4x + 6 = 0$，判别式为$16 - 24 < 0$。因此直线与圆不相交。
:::

::: answer chk:cop-compare
1. 答案很多。例如，瓦罗定理用坐标法更好，因为证明只有两行，而且适用于所有四边形。圆周角定理用综合法更好，因为它研究的是角。
2. 本章的工具只能通过斜率检验一个角是不是直角，不能比较两个非直角的大小。
3. 第3章曾用它证明@thm:cop-coordinates（通过@cor:pll-perp-to-parallel），所以此后每个结论也都用到它。
:::

## 练习题

::: solution exr:cop-midpoints
(a) $(2, 1)$.

(b) $AB = \sqrt{8^2 + 4^2} = \sqrt{80} = 4\sqrt5 \approx 8.94$.

（c）$AP = \frac14 AB$，所以$t = \frac14$在@prop:cop-section中：$P = (-2 + 2, 3 - 1) = (0, 2)$。
:::

::: solution exr:cop-slopes-classify
（b）第二条直线是$y = 3x - \frac72$。两条直线的斜率都是 3，因此它们平行。

斜率的乘积是 $-1$，因此它们互相垂直。

斜率分别是 $-\frac23$ 和 $\frac32$，其乘积为 $-1$，因此它们互相垂直。

（d）斜率是$2$和$-2$，乘积为$-4$。两条直线既不平行，也不垂直。
:::

::: solution exr:cop-circle-centre
(a) $(x + 1)^2 + (y - 2)^2 = 9$.

（b）$x^2 + (y - 5)^2 = 25$：圆心是$(0, 5)$，半径是 5。

（c）圆的方程是$(x - 2)^2 + (y + 1)^2 = 9$。代入$(4, 1)$，左边是$4 + 4 = 8 < 9$，所以该点到圆心的距离小于 3，它在圆内。
:::

::: solution exr:cop-right-check
设$P = (1, 1)$、$Q = (5, 3)$和$R = (3, 7)$。则$PQ^2 = 16 + 4 = 20$、$QR^2 = 4 + 16 = 20$和$PR^2 = 4 + 36 = 40$。由于$PQ^2 + QR^2 = PR^2$，由@thm:pyt-converse可知$Q$处是直角。再看斜率：$PQ$的斜率是$\frac{2}{4} = \frac12$，$QR$的斜率是$\frac{4}{-2} = -2$，乘积为$-1$（@thm:cop-perpendicular）。因为$PQ = QR$，这个三角形还是等腰三角形。
:::

::: solution exr:cop-tangent-line
由@eq:cop-tangent得$3x - 4y = 25$，切点是$(3, -4)$；又由$-5x = 25$得$x = -5$，切点是$(-5, 0)$。
:::

::: solution exr:cop-centroid-numbers
(a) $(2, 3)$.

（b）$x_C = 3 \cdot 1 - 2 + 1 = 2$和$y_C = 3 \cdot 2 - 5 - 1 = 0$，所以$C = (2, 0)$。
:::

::: solution exr:cop-parallelogram-fourth
对角线$AC$和$BD$的中点相同，所以$x_D = x_A + x_C - x_B = 2$和$y_D = y_A + y_C - y_B = 6$，即$D = (2, 6)$。验证：$AB$和$DC$的斜率是$\frac14$，$BC$和$AD$的斜率是 4。
:::

::: solution exr:cop-rhombus-diagonals
取$A = (0, 0)$、$B = (a, 0)$、$D = (b, c)$和$C = (a + b, c)$，条件$AB = AD$就是$a^2 = b^2 + c^2$。若$b = a$或$b = -a$，则$c = 0$，这不成立。所以$AC$的斜率是$\frac{c}{a + b}$，$BD$的斜率是$\frac{c}{b - a}$。乘积为$\frac{c^2}{b^2 - a^2} = \frac{c^2}{-c^2} = -1$，所以$AC \perp BD$。
:::

::: solution exr:cop-rectangle-diagonals
用同样的放置方式，有$AC^2 = (a + b)^2 + c^2$和$BD^2 = (b - a)^2 + c^2$。当$4ab = 0$时两者相等，所以$b = 0$（因为$a > 0$）。于是$D = (0, c)$和$C = (a, c)$。边$AB$和$DC$是水平的，边$AD$和$BC$是竖直的，所以四个角都是直角（@thm:cop-perpendicular），$ABCD$是矩形。这就再次证明了@thm:pgm-rectangle-rhombus(a)。
:::

::: solution exr:cop-parallelogram-law
用同样的放置方式，$AC^2 + BD^2 = (a + b)^2 + c^2 + (b - a)^2 + c^2 = 2a^2 + 2(b^2 + c^2) = 2\,AB^2 + 2\,AD^2$。第二种方法：两条对角线在$M$处互相平分，所以$AM$是三角形$ABD$的中线，$AM = \frac12 AC$，$BM = \frac12 BD$。由@thm:cop-apollonius得$AB^2 + AD^2 = 2 \cdot \frac14 AC^2 + 2 \cdot \frac14 BD^2$。两边乘以 2。
:::

::: solution exr:cop-isosceles-medians
$AC$的中点是$(b, h)$，所以从$B$出发的中线长度的平方是$(3b)^2 + h^2$。$AB$的中点是$(-b, h)$，所以从$C$出发的中线长度的平方也是$(3b)^2 + h^2$。这种放置是允许的，因为这个定理只讨论等腰三角形。任何等腰三角形都可以这样放置：把$BC$放在$x$轴上，原点放在$BC$的中点。这样，$A$在$BC$的垂直平分线上（@thm:iso-perp-bisector），而这条垂直平分线就是$y$轴。
:::

::: solution exr:cop-perp-bisector-equation
中点是 $(3, 3)$，$AB$的斜率是 $\frac12$。因此角平分线的斜率是 $-2$：$y - 3 = -2(x - 3)$，或 $2x + y = 9$。另一种方法：$(x - 1)^2 + (y - 2)^2 = (x - 5)^2 + (y - 4)^2$得 $-2x - 4y + 5 = -10x - 8y + 41$，所以 $8x + 4y = 36$，或 $2x + y = 9$。
:::

::: solution exr:cop-centres-numbers
这里$a = 4$、$b = -2$和$c = 6$。所以$H = \left( 0, \frac{12}{4} \right) = (0, 3)$、$O = \left( 2, \frac{16 - 12}{8} \right) = \left( 2, \frac12 \right)$和$G = \left( \frac43, \frac43 \right)$。于是$OA^2 = 4 + \frac{49}{4}$、$OB^2 = 16 + \frac14$和$OC^2 = 16 + \frac14$，都等于$\frac{65}{4}$。同时$\frac13 (0 + 4) = \frac43$和$\frac13 (3 + 1) = \frac43$。
:::

::: solution exr:cop-enlargement
（a）设像上的点$(X, Y)$对应$(3x, 3y)$，其中$y = 2x + 1$。所以$\frac{Y}{3} = 2 \cdot \frac{X}{3} + 1$，即$Y = 2X + 3$。像就是直线$y = 2x + 3$，它与第一条直线平行。

（b）同样地，$\left( \frac{X}{3} \right)^2 + \left( \frac{Y}{3} \right)^2 = 4$，所以像是圆$x^2 + y^2 = 36$，半径是 6。
:::

::: solution exr:cop-line-circle
（a）由$x^2 + (2x - 5)^2 = 10$得$5x^2 - 20x + 15 = 0$，即$x^2 - 4x + 3 = 0$。所以$x = 1$或$x = 3$，这些点是$(1, -3)$和$(3, 1)$。

（b）由$x^2 + (2x + k)^2 = 5$得$5x^2 + 4kx + k^2 - 5 = 0$。判别式是$16k^2 - 20(k^2 - 5) = 100 - 4k^2$。当$k = 5$或$k = -5$时，判别式为 0。验证：由@exr:cop-distance-line可知，原点到$2x - y = -k$的距离是$\frac{|k|}{\sqrt5} = \sqrt5$，正好是半径。
:::

::: solution exr:cop-trapezoid-midsegment
取$A = (0, 0)$、$B = (2a, 0)$、$D = (2c, 2h)$和$C = (2b, 2h)$，其中$a > 0$，$h \ne 0$，$b > c$。于是$DC$是水平的，所以$DC \parallel AB$。中点分别是$M = (c, h)$和$N = (a + b, h)$。所以$MN$是水平的，与$AB$平行，且$MN = a + b - c = \frac12 (2a + (2b - 2c)) = \frac12 (AB + DC)$。这种放置用了 4 个字母：4 个点需要$2 \cdot 4 - 3 = 5$，条件$AB \parallel DC$又去掉一个。
:::

::: solution exr:cop-shoelace
（a）$p = 5$，$q = 2$，$u = 2$，$v = 7$，所以面积是$\frac12 |35 - 4| = \frac{31}{2}$。

（b）四个数$x_i y_{i+1} - x_{i+1} y_i$是$2 - 7 = -5$、$42 - 12 = 30$、$30 - 12 = 18$和$2 - 5 = -3$。它们的和是40，所以面积是20。
:::

::: solution exr:cop-thales-converse
设$P = (x, y)$。则$P \ne A$和$P \ne B$。若$PA$是竖直的，由@thm:cop-perpendicular可知$PB$是水平的，于是$y = 0$和$x = -r$，从而$P = A$，这是错的。所以$PA$不是竖直的。同理，$PB$也不是竖直的。由@thm:cop-perpendicular，
$$ \frac{y}{x + r} \cdot \frac{y}{x - r} = -1 , $$
所以$y^2 = r^2 - x^2$，从而$x^2 + y^2 = r^2$。
:::

::: hint exr:cop-outside
（a）用@eq:cop-distance得$AP = t \cdot AB$、$BP = (t - 1) \cdot AB$，所以$AB + BP = AP$。这些点满足@prop:cop-line中直线$AB$的方程。然后用@def:prf-between。（b）$P = (1 + 3 \cdot 2, 1 + 3 \cdot 1) = (7, 4)$。
:::

::: hint exr:cop-varignon-line
从$P$到$Q$的这一步，是从$A$到$C$那一步的$\frac12$；从$Q$到$R$的这一步，是从$B$到$D$那一步的$\frac12$。三点$P$、$Q$、$R$（$P \ne Q$）共线，当且仅当两个位移都竖直，或者斜率相等（@prop:cop-line）。例如取$A = (0, 0)$、$B = (0, 1)$、$C = (1, 0)$和$D = (1, 1)$：则$P$、$Q$、$R$、$S$都在直线$y = \frac12$上。
:::

::: hint exr:cop-distance-line
（a）验证$F$满足$\ell$的方程，且$OF \perp \ell$：若$p$和$q$都不为 0，则斜率分别是$\frac{q}{p}$和$-\frac{p}{q}$。于是$OF^2 = \frac{(p^2 + q^2) r^2}{(p^2 + q^2)^2}$。由@thm:iso-shortest可知，$OF$就是距离。（b）在以$(x_0, y_0)$为原点、方向不变的坐标轴中，新坐标是$X = x - x_0$和$Y = y - y_0$，而$\ell$对应的直线是$pX + qY = r - p x_0 - q y_0$。对于@ex:cop-foot，直线$2x - y = 1$和点$(6, 1)$给出$\frac{|12 - 1 - 1|}{\sqrt5} = 2\sqrt5$。
:::

::: hint exr:cop-line-points
因为 $tv = m \cdot tu$，所以 $X_t$ 在 $\ell$ 上。于是 $P X_t^2 = t^2 (u^2 + v^2) = t^2$。$\ell$ 上 $x$ 坐标为 $x$ 的点是 $X_t$ 对应于 $t = \frac{x - p}{u}$，而对其他任何 $t$ 都不是。
:::

::: hint exr:cop-euler-isosceles
$AB^2 = a^2 + b^2$和$AC^2 = a^2 + c^2$，以及$b^2 = c^2$与$b \ne c$，意味着$c = -b$。于是$x_O = x_G = x_H = 0$。欧拉线是三角形的对称轴，即经过$A$和$BC$中点的直线。
:::

::: hint exr:cop-incentre
（a）点$(x, y)$到$x$轴的距离是$|y|$，到$y$轴的距离是$|x|$。第三条边是直线$3x + 4y = 12$，所以$\frac{|7s - 12|}{5} = s$。因为$I$在三角形内部，$7s < 12$，故$s = 1$。（b）$a = 5$，$b = 3$，$c = 4$，$\frac{5 \cdot (0, 0) + 3 \cdot (4, 0) + 4 \cdot (0, 3)}{12} = (1, 1)$。一般地，由距离公式，$a$、$b$和$c$都是平方根，带它们的计算很冗长。
:::

::: hint exr:cop-nine-point
（a）求$O$和$H$的坐标的平均值，其中$y_H = -\frac{2bc}{2a}$。（b）这三个点是$D = \left( \frac{b + c}{2}, 0 \right)$、$(0, 0)$和$\left( 0, \frac{a^2 - bc}{2a} \right)$。对每个点，它与$N$的坐标之差是$\pm\frac{b + c}{4}$和$\pm\frac{a^2 - bc}{4a}$。（c）证明$R^2 - 4\,ND^2 = \frac{(c - b)^2 - (b + c)^2}{4} + \frac{(a^2 + bc)^2 - (a^2 - bc)^2}{4a^2} = -bc + bc = 0$。（d）点$N$和数$R$与坐标轴的选择无关。依次把每条边放在$x$轴上。
:::
