---
title: 答案与解法
---

## 自我检测

::: answer chk:plane-points
1. 点$2 - 3i$向右2、向下3，点$-1 + i$向左1、向上1。数$-4$在实轴上，数$3i$在虚轴上。
2. $z + w = 1 + 4i$，$w - z = -3 + 2i$和$3z = 6 + 3i$。
3. 第四角是$(1 + 2i) + (3 + i) = 4 + 3i$。
:::

::: answer chk:plane-modulus
1. $10$，$7$，$5$和$\sqrt{13}$。
2. $|3 - 4i|^3 = 125$和$\frac{|1 + i|}{|1 - i|} = \frac{\sqrt{2}}{\sqrt{2}} = 1$。
3. $|(2 - i) - (-1 + 3i)| = |3 - 4i| = 5$.
4. 是的，$(2 - i)(-1 + 2i) = -2 + 4i + i - 2i^2 = 5i$是纯虚数。点积$2 \cdot (-1) + 1 \cdot 2 = 0$也相符。
:::

::: answer chk:plane-circles
1. 圆心为$3 - i$，半径为4。第二个方程是$2|z - 2| = 6$，即$|z - 2| = 3$：圆心为2，半径为3。
2. $|(1 + 2i) - (4 + 6i)| = |-3 - 4i| = 5$，所以该点在圆上。
3. 到$-i$和$i$距离相等的点：连接$-i$与$i$的线段的垂直平分线，即实轴。
:::

::: answer chk:plane-reflections
1. $\overline{z} = -2 - 5i$，$-z = 2 - 5i$，$iz = -2i + 5i^2 = -5 - 2i$，以及关于虚轴的镜像为$-\overline{z} = 2 + 5i$。
2. 角分别对应$0$、$i$、$-1 + i$和$-1$。图像为这个正方形绕0点旋转了$90^\circ$。
3. $2 + i(5 - 2) = 2 + 3i$.
:::

## 练习题

::: solution exr:plane-draw
$z = 1 + 3i$，$\overline{z} = 1 - 3i$，$-z = -1 - 3i$，$iz = -3 + i$，$2z = 2 + 6i$和$z - 4 = -3 + 3i$。
:::

::: solution exr:plane-modulus-compute
(a) $\sqrt{144 + 25} = 13$. (b) $6$. (c) $\sqrt{3 + 1} = 2$. (d) $\sqrt{\frac{9}{25} + \frac{16}{25}} = 1$. (e) $|2 - i|\,|2 + i| = \sqrt{5}\sqrt{5} = 5$；确实，其乘积为 $5$。
:::

::: solution exr:plane-distance-compute
(a) $|3 + 4i| = 5$. (b) $|5 - 12i| = 13$. (c) $|2i| = 2$.
:::

::: solution exr:plane-sum-draw
$z + w = 5 + i$和$z - w = -1 + 3i$。箭头$z - w$从点$w$指向点$z$。
:::

::: solution exr:plane-circle-read
(a) 圆心$4i$，半径 3。(b) 圆心$-2 - 5i$，半径 1。(c) $3|z - 2| = 9$，所以圆心为 2，半径为 3。(d) $z - 1 + i = z - (1 - i)$，所以圆心为$1 - i$，半径为$\sqrt{2}$。这个圆经过 0。
:::

::: solution exr:plane-reflect
在实轴上：$\overline{z} = 4 + 3i$。在虚轴上：$-\overline{z} = -4 - 3i$。旋转：$iz = 4i - 3i^2 = 3 + 4i$。
:::

::: solution exr:plane-fourth-corner
设$A = 1$、$B = 3 + 2i$和$C = -1 + 3i$。第四个顶点与三个点中的一个相对，且等于两个邻点之和减去对角点。与$C$相对：$A + B - C = 5 - i$。与$B$相对：$A + C - B = -3 + i$。与$A$相对：$B + C - A = 1 + 5i$。
:::

::: solution exr:plane-modulus-rules
(a) $5^5 = 3125$. (b) $(\sqrt{2})^{10} = 32$. (c) $\frac{(\sqrt{5})^3}{(\sqrt{5})^2} = \sqrt{5}$. (d) $|1 + i\sqrt{3}| = 2$ 和 $|1 - i| = \sqrt{2}$，所以 $|z| = \frac{2^4}{(\sqrt{2})^6} = \frac{16}{8} = 2$。
:::

::: solution exr:plane-regions-draw
(a) 以$-2i$为圆心、半径为 2 的圆的内部；边界画成虚线。(b) 以 1 为圆心、半径分别为 2 和 3 的两个圆之间的圆环；内圆画成虚线，外圆画成实线。(c) 圆盘$|z| \le 2$的右半部分，边界画成实线，包括从$-2i$到$2i$的线段。(d) 直线$y = -1$和$y = 1$之间的水平带状区域，边界画成虚线。
:::

::: solution exr:plane-bisector
对于$z = x + yi$：$(x + 1)^2 + y^2 = x^2 + (y - 3)^2$，所以$2x + 1 = -6y + 9$，且$x + 3y = 4$。这是从$-1$到$3i$的线段的垂直平分线。验证：中点$-\frac{1}{2} + \frac{3}{2}i$满足$-\frac{1}{2} + \frac{9}{2} = 4$。
:::

::: solution exr:plane-lattice
我们需要整数解$a^2 + b^2 = 25$。不超过25的平方数是$0, 1, 4, 9, 16, 25$，和为25的数对是$0 + 25$和$9 + 16$。因此$z$是$\pm 5$、$\pm 5i$、$\pm 3 \pm 4i$和$\pm 4 \pm 3i$之一：共12个数。
:::

::: solution exr:plane-sqrt-modulus
对于$15 + 8i$：$x^2 - y^2 = 15$和$x^2 + y^2 = |15 + 8i| = 17$，所以$x^2 = 16$和$y^2 = 1$。由于$2xy = 8 > 0$，根为$\pm(4 + i)$。检验：$(4 + i)^2 = 16 + 8i - 1 = 15 + 8i$。

对于$-3 - 4i$：$x^2 - y^2 = -3$和$x^2 + y^2 = 5$，所以$x^2 = 1$和$y^2 = 4$。由于$2xy = -4 < 0$，根为$\pm(1 - 2i)$。检验：$(1 - 2i)^2 = 1 - 4i - 4 = -3 - 4i$。
:::

::: solution exr:plane-perpendicular
(a) $\overline{z}w = (3 - 2i)(-2 + 3i) = -6 + 9i + 4i - 6i^2 = 13i$，是纯虚数：垂直。(b) $\overline{z}w = (1 + 2i)(-3 + 6i) = -3 + 6i - 6i + 12i^2 = -15$，是实数：平行。事实上$w = -3z$。(c) $\overline{z}w = (2 - i)(1 + 3i) = 2 + 6i - i - 3i^2 = 5 + 5i$：既不是垂直，也不是平行。
:::

::: solution exr:plane-apollonius
对于$z = x + yi$：$(x - 4)^2 + y^2 = 9(x^2 + y^2)$，所以$8x^2 + 8x + 8y^2 = 16$和$x^2 + x + y^2 = 2$。配方法：$\left(x + \frac{1}{2}\right)^2 + y^2 = \frac{9}{4}$。这个集合是中心为$-\frac{1}{2}$、半径为$\frac{3}{2}$的圆。验证：$z = 1$代入得$|1 - 4| = 3 = 3|1|$，$z = -2$代入得$|-6| = 6 = 3|-2|$。
:::

::: hint exr:plane-diagonals
写出$|z + w|^2$和$|z - w|^2$，如同在@thm:plane-triangle的证明中所示。
:::

::: solution exr:plane-diagonals
(a) 如同@thm:plane-triangle的证明，
$$ |z + w|^2 = |z|^2 + |w|^2 + 2\operatorname{Re}(\overline{z}w), \qquad |z - w|^2 = |z|^2 + |w|^2 - 2\operatorname{Re}(\overline{z}w). $$
将两条直线相加。

（b）顶点为$0$、$z$、$w$和$z + w$的平行四边形，有两条边长为$|z|$，两条边长为$|w|$，对角线分别为$|z + w|$和$|z - w|$。因此，两条对角线的平方和等于四条边的平方和。
:::

::: hint exr:plane-reverse-triangle
写$z = (z - w) + w$并使用@thm:plane-triangle。然后交换$z$和$w$。
:::

::: solution exr:plane-reverse-triangle
由@thm:plane-triangle、$|z| = |(z - w) + w| \le |z - w| + |w|$，得$|z| - |w| \le |z - w|$。交换$z$与$w$：得$|w| - |z| \le |w - z| = |z - w|$。数$\big||z| - |w|\big|$是$|z| - |w|$与$|w| - |z|$之一，因此至多为$|z - w|$。

在顶点为$0$、$z$和$w$的三角形中，三边长度分别为$|z|$、$|w|$和$|z - w|$。该不等式说明，任意一边的长度至少等于其他两边长度之差。
:::

::: hint exr:plane-apollonius-general
两边平方，合并项，再除以 $1 - k^2 \ne 0$。令 $m = \frac{k^2}{k^2 - 1}$，配方法。
:::

::: solution exr:plane-apollonius-general
（a）对于 $z = x + yi$：$x^2 + y^2 = k^2\left((x - 1)^2 + y^2\right)$，所以 $(1 - k^2)(x^2 + y^2) + 2k^2 x - k^2 = 0$。除以 $1 - k^2$，并使用 $m = \frac{k^2}{k^2 - 1}$：
$$ x^2 + y^2 - 2mx + m = 0, \qquad \text{so} \qquad (x - m)^2 + y^2 = m^2 - m. $$
这里 $m^2 - m = m(m - 1) = \frac{k^2}{(k^2 - 1)^2} > 0$。因此这个集合是中心为 $\frac{k^2}{k^2 - 1}$、半径为 $\frac{k}{|k^2 - 1|}$的圆。对于 $k = 2$：中心为 $\frac{4}{3}$、半径为 $\frac{2}{3}$。它与实轴的交点为 $2$ 和 $\frac{2}{3}$，确实如此 $|2| = 2|2 - 1|$ 和 $\frac{2}{3} = 2 \cdot \frac{1}{3}$。

（b）对于$k = 1$，这些点到0和1的距离相等。它们构成垂直平分线，即直线$\operatorname{Re} z = \frac{1}{2}$。
:::

::: hint exr:plane-unit-circle
对于 (a)，用$|z|^2 = z\overline{z}$。对于 (b)，满足$\overline{w} = -w$的数$w$，实部为$\frac{w + \overline{w}}{2} = 0$。对于 (c)，从$1$到$z$的箭头和从$-1$到$z$的箭头分别是$z - 1$和$z + 1$的向量。
:::

::: solution exr:plane-unit-circle
（a）如果$|z| = 1$，那么$z\overline{z} = 1$和$z \ne 0$，因此$\overline{z} = \frac{1}{z}$。如果$\overline{z} = \frac{1}{z}$，那么$|z|^2 = z\overline{z} = 1$，因此$|z| = 1$。

(b) 设$w = \frac{z + 1}{z - 1}$。由 (a)，
$$ \overline{w} = \frac{\overline{z} + 1}{\overline{z} - 1} = \frac{\frac{1}{z} + 1}{\frac{1}{z} - 1} = \frac{1 + z}{1 - z} = -w. $$
所以$\operatorname{Re} w = \frac{w + \overline{w}}{2} = 0$。又因为$z \ne -1$，有$w \ne 0$。所以$w$是纯虚数。

（c）设$u = z - 1$和$v = z + 1$。则$\overline{u}v = |u|^2 \frac{v}{u} = |u|^2 w$是纯虚数。由@rem:plane-dot可知，从$1$到$z$以及从$-1$到$z$的箭头互相垂直。因此，顶点为$-1$、$1$和$z$的三角形在$z$处有一个直角。这是直径所对的圆周角（@thm:dot-thales）：从$-1$到$1$的线段是圆$|z| = 1$的直径。
:::

::: hint exr:plane-square-turn
对于（a），将第一个角指向第二个角的箭头在每个方向上都按$90^\circ$进行移动，如图@ex:plane-square所示。对于（b），将四边形的每一边与下一边进行比较。
:::

::: solution exr:plane-square-turn
（a）设$A = 2 + i$和$B = 5 + 3i$，所以$B - A = 3 + 2i$。逆时针旋转：$i(3 + 2i) = -2 + 3i$，得到角点$B + (-2 + 3i) = 3 + 6i$和$A + (-2 + 3i) = 4i$。顺时针旋转：$-i(3 + 2i) = 2 - 3i$，得到$7$和$4 - 2i$。

（b）第一条边上的箭头，从$z$指向$iz$，是$iz - z$。第二条边上的箭头是$-z - iz = i(iz - z)$，它是第一条箭头旋转了$90^\circ$。同样地，$-iz + z = i(-z - iz)$和$z + iz = i(z - iz)$也是如此，每一条边都是前一条边旋转了$90^\circ$。因此，四个边长度相等，每个角都是直角，这个四边形是正方形。

（c）对于$z = a + bi$，$i\overline{z} = i(a - bi) = b + ai$。点$(a, b)$变为$(b, a)$，交换坐标即是关于直线$y = x$的反射。
:::

::: hint exr:plane-equilateral
证明 $|z_1 - z_2|^2 = 2 - 2\operatorname{Re}(\overline{z_1}z_2)$。然后用 $|z_1 + z_2| = |-z_3| = 1$ 求出 $\operatorname{Re}(\overline{z_1}z_2)$。可算出每条边的长度都是 $\sqrt{3}$。
:::
