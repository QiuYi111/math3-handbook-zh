---
title: 答案与解法
---

## 自我检查

::: answer chk:dot-work
1. $8 - 18 = -10$ 和 $2 - 15 = -13$。
2. 第一个是数：两个数的乘积。第二个没有意义：$\mathbf{v} \cdot \mathbf{w}$是一个数，而数不能加到向量$\mathbf{u}$上。
3. $(6, 8) \cdot (3, 0) = 18$ J.
:::

::: answer chk:dot-rules
1. $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 4 + 6 + 25 = 35$ 和 $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = 4 - 25 = -21$。
2. $2\,\mathbf{u} \cdot \mathbf{w} - \mathbf{v} \cdot \mathbf{w}$.
3. 我们需要$w_1 + w_2 = 5$，例如$\mathbf{w} = (5, 0)$或$(2, 3)$。
:::

::: answer chk:dot-angle
1. $\cos\theta = -1/\sqrt{2}$，所以 $\theta = 135^\circ$。
2. $3k - 12 = 0$，所以 $k = 4$。
3. $5 - 6 = -1 < 0$，所以这个角是钝角。
4. $(5, 2)$.
:::

::: answer chk:dot-projection
1. $\mathbf{u} \cdot \mathbf{v} = 6$和$\mathbf{v} \cdot \mathbf{v} = 2$，所以投影是$3(1, 1) = (3, 3)$。
2. $(5, 0)$ 和 $(0, -3)$。
3. 指向相反方向的是$\mathbf{v}$：@eq:dot-projection中$\mathbf{v}$前面的数是负数。
:::

## 练习题

::: solution exr:dot-compute
(a) $8 - 3 = 5$. (b) $-5 + 5 = 0$. (c) $0 - 14 = -14$. (d) $9 + 16 = 25 = \lVert (3, 4) \rVert^2$.
:::

::: solution exr:dot-number-or-vector
(a) 一个数：$3 - 2 = 1$。

(b) 一个向量：$1 \cdot (2, 2) = (2, 2)$。

(c) 没有意义：$\mathbf{v} \cdot \mathbf{w}$是一个数，而$\mathbf{u}$不能与一个数作点积。

(d) 没有意义：数$\mathbf{u} \cdot \mathbf{v}$不能加到向量$\mathbf{w}$上。

(e) 一个数：$(4, 1) \cdot (2, 2) = 10$。

(f) 一个向量：$\sqrt{5}\,(3, -1)$。

(g) 点积把两个乘积$3$和$-2$相加，得到单个的数$1$；它不是把乘积列成列表。
:::

::: solution exr:dot-angles
（a）$\cos\theta = 1/\sqrt{2}$，所以 $\theta = 45^\circ$。

(b) 点积是$-1 + 3 = 2$，两个向量的长度都是2，所以$\cos\theta = \tfrac{1}{2}$，$\theta = 60^\circ$。

(c) $(-4, 2) = -2(2, -1)$，所以两个向量方向相反，$\theta = 180^\circ$。验证：$\cos\theta = -10/(\sqrt{5}\sqrt{20}) = -1$。
:::

::: solution exr:dot-perpendicular-k
（a）$2k - 12 = 0$，所以 $k = 6$。

（b）$k^2 - 16 = 0$，所以 $k = 4$ 或 $k = -4$。
:::

::: solution exr:dot-projection-basic
在$(1, 0)$上的投影：$(5, 0)$。在$(0, 1)$上的投影：$(0, 1)$。在$(1, 1)$上的投影：$\tfrac{6}{2}(1, 1) = (3, 3)$。
:::

::: solution exr:dot-expand-rules
(a) $9 - 4 = 5$.

（b）$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 9 - 2 + 4 = 11$，所以 $\lVert \mathbf{u} + \mathbf{v} \rVert = \sqrt{11}$。

(c) 用规则(b)展开，左因子用规则(a)写成2\mathbf{u}-\mathbf{v}，两个括号都展开：$2\mathbf{u} \cdot \mathbf{u} + 2\mathbf{u} \cdot 3\mathbf{v} - \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot 3\mathbf{v}$。用规则(c)把数移到外面，再用规则(a)得到$\mathbf{v} \cdot \mathbf{u} = \mathbf{u} \cdot \mathbf{v}$。所以结果是$18 - 6 + 1 - 12 = 1$。
:::

::: solution exr:dot-triangle-angles
在$A$处：$(4, 0) \cdot (1, 3) = 4$，所以$\cos A = 4/(4\sqrt{10})$，$A \approx 71.6^\circ$。在$B$处：$(-4, 0) \cdot (-3, 3) = 12$，所以$\cos B = 12/(4 \cdot 3\sqrt{2}) = 1/\sqrt{2}$，$B = 45^\circ$。在$C$处：$(-1, -3) \cdot (3, -3) = 6$，所以$\cos C = 6/(\sqrt{10} \cdot 3\sqrt{2}) = 1/\sqrt{5}$，$C \approx 63.4^\circ$。加起来是$71.6^\circ + 45^\circ + 63.4^\circ = 180^\circ$。
:::

::: solution exr:dot-rhombus
两条对角线是$\mathbf{u} + \mathbf{v}$和$\mathbf{u} - \mathbf{v}$。由@eq:dot-square-difference得$(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2 = 0$。两条对角线都不是$\mathbf{0}$，因为$\mathbf{u}$和$\mathbf{v}$不平行。所以由@cor:dot-perpendicular知它们互相垂直。
:::

::: solution exr:dot-sled-work
$60 \cdot 40 \cos 25^\circ \approx 2175$J。用分量算：$\mathbf{F} \approx (54.38, 25.36)$，$\mathbf{d} = (40, 0)$，所以$\mathbf{F} \cdot \mathbf{d} \approx 54.38 \cdot 40 \approx 2175$J。
:::

::: solution exr:dot-unit-perpendicular
把$(3, 4)$旋转$90^\circ$得到$(-4, 3)$和$(4, -3)$，长度都是5。单位向量是$(-0.8, 0.6)$和$(0.8, -0.6)$。与$(3, 4)$垂直的向量$(x, y)$满足$3x + 4y = 0$，所以它是$(-4, 3)$的倍数，而这两个是仅有的单位向量。
:::

::: solution exr:dot-split
$\mathbf{u} \cdot \mathbf{v} = 1 + 14 = 15$，$\mathbf{v} \cdot \mathbf{v} = 5$，所以$\mathbf{p} = 3(1, 2) = (3, 6)$，$\mathbf{q} = (1, 7) - (3, 6) = (-2, 1)$。验证：$\mathbf{p} = 3\mathbf{v}$平行于$\mathbf{v}$，而且$\mathbf{q} \cdot \mathbf{v} = -2 + 2 = 0$。
:::

::: solution exr:dot-same-product
(a) 例如$\mathbf{v} = (4, 0)$和$\mathbf{w} = (1, 3)$。

(b) 条件是$x + y = 4$。从$O$出发的箭头落在直线$x + y = 4$上，这条直线与$\mathbf{u}$垂直，并且经过$(2, 2)$。
:::

::: hint exr:dot-median-length
设$\mathbf{u} = \overrightarrow{AB}$和$\mathbf{v} = \overrightarrow{AC}$。则$\overrightarrow{AM} = \tfrac{1}{2}(\mathbf{u} + \mathbf{v})$和$\overrightarrow{BC} = \mathbf{v} - \mathbf{u}$。
:::

::: solution exr:dot-median-length
根据提示，$4AM^2 = \lVert \mathbf{u} + \mathbf{v} \rVert^2$和$a^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$。由@ex:dot-diagonals得$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2c^2 + 2b^2 - a^2$。除以4。对于$a = 6$、$b = 5$、$c = 7$：$AM^2 = (50 + 98 - 36)/4 = 28$，因此$AM = 2\sqrt{7} \approx 5.29$。
:::

::: hint exr:dot-sum-of-squares
$\mathbf{u} \cdot \mathbf{v} = a + b$、$\lVert \mathbf{u} \rVert = \sqrt{a^2 + b^2}$和$\lVert \mathbf{v} \rVert = \sqrt{2}$。将不等式两边平方。
:::

::: solution exr:dot-sum-of-squares
由@rem:dot-bound，得$|a + b| \le \sqrt{a^2 + b^2}\,\sqrt{2}$。两边均非负，因此可以平方：$(a + b)^2 \le 2(a^2 + b^2)$。当$\cos\theta = \pm 1$或$\mathbf{u} = \mathbf{0}$时取等，即当$(a, b)$是$(1, 1)$的倍数时：恰好当$a = b$。直接地：$2(a^2 + b^2) - (a + b)^2 = (a - b)^2 \ge 0$。
:::

::: hint exr:dot-bisector
计算$\mathbf{w} \cdot \mathbf{u}$和$\mathbf{w} \cdot \mathbf{v}$，再用@eq:dot-angle求出两个余弦值。分别除以$\mathbf{u}$和$\mathbf{v}$的长度后，两个余弦值的分子相同。
:::

::: solution exr:dot-bisector
写出$a = \lVert \mathbf{u} \rVert$和$b = \lVert \mathbf{v} \rVert$。然后写出$\mathbf{w} \cdot \mathbf{u} = b a^2 + a\,\mathbf{u} \cdot \mathbf{v} = a(ab + \mathbf{u} \cdot \mathbf{v})$，同样地写出$\mathbf{w} \cdot \mathbf{v} = b(ab + \mathbf{u} \cdot \mathbf{v})$。向量$\mathbf{w}$不是$\mathbf{0}$，因为$\mathbf{u}$和$\mathbf{v}$不平行。所以向量$\mathbf{w}$与$\mathbf{u}$之间夹角的余弦是$\frac{a(ab + \mathbf{u} \cdot \mathbf{v})}{\lVert \mathbf{w} \rVert\, a} = \frac{ab + \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{w} \rVert}$。向量$\mathbf{w}$与$\mathbf{v}$之间夹角的余弦是同一个数。相等的余弦值意味着向量$0^\circ$与$180^\circ$之间的夹角相等。
:::

::: hint exr:dot-square-midpoints
放入$A = (0, 0)$、$B = (2, 0)$、$C = (2, 2)$和$D = (0, 2)$。任意大小的正方形都是这个正方形经过缩放得到的，而缩放不会改变角度。
:::

::: solution exr:dot-square-midpoints
提示下，$M = (2, 1)$和$N = (1, 2)$。然后$\overrightarrow{AM} = (2, 1)$和$\overrightarrow{BN} = (-1, 2)$，以及$\overrightarrow{AM} \cdot \overrightarrow{BN} = -2 + 2 = 0$。由@cor:dot-perpendicular可知，这些线段互相垂直。在边长为$s$的正方形中，向量是$\tfrac{s}{2}$倍的这些向量，而点积仍为0。
:::

::: hint exr:dot-triangle-inequality
证明$\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$，然后两边开平方。
:::

::: solution exr:dot-triangle-inequality
由@eq:dot-square-sum和@rem:dot-bound可知，
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2. $$
两边都是长度，因此不会为负数，我们可以开平方。@pit:sum-of-lengths指出长度不会相加。这个不等式说明，一个和的长度永远不会超过各个长度的和。
:::

::: hint exr:dot-altitudes
设$H$为从$A$和$B$引出的高线的交点，即$(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) = 0$与$(\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) = 0$。展开并验证向量和$(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) + (\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) + (\mathbf{h} - \mathbf{c}) \cdot (\mathbf{a} - \mathbf{b})$对所有向量都为0。说明为什么两条高线必然相交。
:::
