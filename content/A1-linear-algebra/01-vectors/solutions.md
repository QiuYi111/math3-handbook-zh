---
title: 答案与解法
---

## 自我检测

::: answer chk:arrows-and-lists
1. $(5 - 2, 3 - (-1)) = (3, 4)$.
2. 在$(1 + 4, 1 - 2) = (5, -1)$。
3. 不对。第一个在$\mathbb{R}^2$，第二个在$\mathbb{R}^3$，具有不同条目的向量永远不相等。
:::

::: answer chk:sums-and-multiples
1. $(3, -3, 6) - (0, 2, 2) = (3, -5, 4)$.
2. $2\mathbf{x} = (5, 0) - (1, 4) = (4, -4)$，所以 $\mathbf{x} = (2, -2)$。
3. $(-3, -\tfrac32) = -\tfrac32 (2, 1)$，$c = -\tfrac32$的倍数。
:::

::: answer chk:linear-combinations
1. $a(2, 1) + b(1, 3) = (5, 5)$给出$2a + b = 5$和$a + 3b = 5$，因此得到$a = 2$和$b = 1$：$(5, 5) = 2(2, 1) + (1, 3)$。
2. 不对。$a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$，而$a = 1$、$b = 1$得$(1, 1, 2) \neq (1, 1, 1)$。
3. $(-3, 3) = -3(1, -1)$，所以张是$(1, -1)$的张：直线$y = -x$。
:::

::: answer chk:dot-product
1. $3 + 0 + 8 = 11$。两个长度分别是$\sqrt{1 + 4 + 4} = 3$和$\sqrt{9 + 0 + 16} = 5$。
2. $\tfrac13 (1, -2, 2) = (\tfrac13, -\tfrac23, \tfrac23)$.
3. $\cos\theta = -1 / (1 \cdot \sqrt2)$，所以 $\theta = 135^\circ$，或 $3\pi/4$。
4. $3h - 12 = 0$，所以 $h = 4$。
:::

::: answer chk:lines-and-planes
1. 方向是$(3, 1, 0) - (1, 0, 2) = (2, 1, -2)$，所以$\mathbf{x} = (1, 0, 2) + t(2, 1, -2)$。
2. 是的，$1 - 2 + 1 = 0$。法向量是$(1, -2, 1)$。
3. $|0 - 9| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$.
:::

::: answer chk:cross-product
1. $(0 \cdot 1 - 0 \cdot 0,\; 0 \cdot 0 - 1 \cdot 1,\; 1 \cdot 0 - 0 \cdot 0) = (0, -1, 0)$。四指沿$x$轴，弯向$z$轴：拇指指向$y$轴的反方向。
2. $(1, 2, 0) \times (3, 1, 0) = (0, 0, -5)$。平行四边形面积为5，所以三角形面积为$\tfrac52$。
3. 是的。$(0, 1, 1) \times (1, 0, -1) = (-1, 1, -1)$和$(1, 1, 0) \cdot (-1, 1, -1) = 0$。事实上$(1, 1, 0) = (0, 1, 1) + (1, 0, -1)$。
:::

::: answer chk:r-n
1. $\sqrt{1 + 1 + 1 + 1 + 4} = \sqrt8 = 2\sqrt2$.
2. 是的：$2 + 0 - 2 + 0 = 0$。
3. 18个苹果或2块奶酪共得9.00；面包和牛奶不行，因为$9 / 2.00$和$9 / 1.25$不是整数。最少的件数：$(0, 0, 2, 0)$。
:::

## 练习题

::: solution exr:vector-arithmetic
$\mathbf{u} + \mathbf{v} = (4, 2, 1)$和$2\mathbf{u} - 3\mathbf{v} = (2, 4, -2) - (9, 0, 6) = (-7, 4, -8)$。接着，$\mathbf{u} \cdot \mathbf{v} = 3 + 0 - 2 = 1$，$\lVert \mathbf{u} \rVert = \sqrt{1 + 4 + 1} = \sqrt6$和$\lVert \mathbf{v} \rVert = \sqrt{9 + 0 + 4} = \sqrt{13}$。
:::

::: solution exr:angles-given
1. 点积为1，且两个向量的长度都是$\sqrt2$，因此$\cos\theta = \tfrac12$和$\theta = 60^\circ$。
2. 点积是 $-2 + 2 = 0$，所以 $\theta = 90^\circ$。
3. $(-4, 2) = -2(2, -1)$。点积为$-10$，两个长度分别为$\sqrt5$和$2\sqrt5$，所以$\cos\theta = -1$，$\theta = 180^\circ$：两个箭头方向相反。
:::

::: solution exr:unit-vectors
1. $\lVert (3, 4, 12) \rVert = \sqrt{9 + 16 + 144} = 13$，所以单位向量是 $(\tfrac{3}{13}, \tfrac{4}{13}, \tfrac{12}{13})$。
2. $\lVert (1, -2, 2) \rVert = 3$。反方向的单位向量是$-\tfrac13 (1, -2, 2)$，它的两倍是$(-\tfrac23, \tfrac43, -\tfrac43)$。
:::

::: solution exr:combination-2d
$a(1, 2) + b(3, -1) = (5, 3)$给出$a + 3b = 5$和$2a - b = 3$。由第一式得$a = 5 - 3b$；于是$10 - 7b = 3$，所以$b = 1$，$a = 2$：$(5, 3) = 2(1, 2) + (3, -1)$。同样，$a + 3b = 0$和$2a - b = 7$给出$b = -1$和$a = 3$：$(0, 7) = 3(1, 2) - (3, -1)$。第二条路是沿$(3, -1)$反方向走。
:::

::: solution exr:line-plane-equations
1. 方向是$(4, 0, 1) - (2, -1, 3) = (2, 1, -2)$，所以$\mathbf{x} = (2, -1, 3) + t(2, 1, -2)$。
2. $c = (3, -1, 4) \cdot (1, 0, 2) = 11$，所以该平面是 $3x - y + 4z = 11$。
:::

::: solution exr:cross-compute
$(1, 2, 3) \times (4, 5, 6) = (12 - 15,\; 12 - 6,\; 5 - 8) = (-3, 6, -3)$。然后$(-3, 6, -3) \cdot (1, 2, 3) = -3 + 12 - 9 = 0$，$(-3, 6, -3) \cdot (4, 5, 6) = -12 + 30 - 18 = 0$。面积为$\lVert (-3, 6, -3) \rVert = \sqrt{54} = 3\sqrt6$。
:::

::: solution exr:plane-through-points
取$P = (1, 0, 0)$，指向另两点的向量是$(-1, 1, 0)$和$(0, 1, 1)$。一个法向量是$(-1, 1, 0) \times (0, 1, 1) = (1, 1, -1)$，并且$c = (1, 1, -1) \cdot P = 1$。平面是$x + y - z = 1$。检验：$(0, 1, 0)$得1，$(1, 1, 1)$得1。点$(2, 3, 4)$给出$2 + 3 - 4 = 1$，所以它在平面上。
:::

::: solution exr:distances
1. 由@prop:point-plane-distance与$\mathbf{n} = (1, 1, -1)$、$c = 1$及$\mathbf{q} = (2, 1, 3)$得：$\mathbf{n} \cdot \mathbf{q} - c = 2 + 1 - 3 - 1 = -1$，所以距离为$1 / \sqrt3$。
2. 点$(3, 0, 0)$在第一个平面上。它到第二个平面的距离是$|3 - 12| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$。第一个平面上的每个点到第二个平面的距离都是这个值，因为沿$\mathbf{n}$连接两个平面的向量对每个点都相同。
:::

::: solution exr:span-a-plane
$(0, 1, 1) \times (2, h, 1) = (1 - h, 2, -2)$，混合积为$(1, 2, 0) \cdot (1 - h, 2, -2) = 5 - h$。它等于0恰好当$h = 5$。此时$a(1, 2, 0) + b(0, 1, 1) = (2, 5, 1)$由第一分量得$a = 2$，由第三分量得$b = 1$，第二分量也成立：$4 + 1 = 5$。所以$(2, 5, 1) = 2(1, 2, 0) + (0, 1, 1)$。若$h \neq 5$，混合积不为0，三个向量是一个长方体的三条棱，体积为$|5 - h|$。
:::

::: solution exr:point-line-distance
最近的点是$\mathbf{q} = (4, 1)$在$\mathbf{d} = (1, 2)$上的投影，如@sec:dot-length-angle中那样：$t = (\mathbf{q} \cdot \mathbf{d}) / (\mathbf{d} \cdot \mathbf{d}) = 6 / 5$，所以这个点是$(\tfrac65, \tfrac{12}{5})$。差$\mathbf{q} - t\mathbf{d} = (\tfrac{14}{5}, -\tfrac75)$与$\mathbf{d}$垂直，其长度为$\tfrac75 \sqrt{4 + 1} = 7 / \sqrt5$，这就是距离。直线上的任何其他点$s\mathbf{d}$都更远，远@prop:pythagoras，如@prop:point-plane-distance的证明所示。
:::

::: solution exr:triangle-equality-case
由@eq:expand-square、$\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$和$(\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2 = \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2$可知。两者长度均为$\geq 0$，因此它们相等当且仅当它们的平方相等，即当$\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$时。

设 $\mathbf{v} = c\mathbf{u}$ 与 $c \geq 0$。则 $\mathbf{u} \cdot \mathbf{v} = c\lVert \mathbf{u} \rVert^2$ 和 $\lVert \mathbf{v} \rVert = c\lVert \mathbf{u} \rVert$ 由 @prop:length-rules 得出，两边相等。情形 $\mathbf{u} = c\mathbf{v}$ 的情况名称互换后相同。

反之，设 $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$。若 $\mathbf{u} = \mathbf{0}$，则 $\mathbf{u} = 0\mathbf{v}$。设 $\mathbf{u} \neq \mathbf{0}$。在 @thm:cauchy-schwarz中取等号，故一个向量是另一个的倍数，且由于 $\mathbf{u} \neq \mathbf{0}$，可写成 $\mathbf{v} = t\mathbf{u}$。则 $t\lVert \mathbf{u} \rVert^2 = \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert = |t| \, \lVert \mathbf{u} \rVert^2$，所以 $t = |t| \geq 0$。

检查时应考虑两个方向、情形$\mathbf{u} = \mathbf{0}$，以及从平方相等推出长度相等这一步，这一步要求两边都$\geq 0$。
:::

::: solution exr:rhombus-diagonals
由@prop:dot-product-rules，$(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} - \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2$。所以对角线垂直恰好当$\lVert \mathbf{u} \rVert^2 = \lVert \mathbf{v} \rVert^2$。又因两边的长度$\geq 0$，这恰好当$\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$。
:::

::: hint exr:cs-discriminant
$f(t) = \lVert \mathbf{v} \rVert^2 t^2 + 2(\mathbf{u} \cdot \mathbf{v}) t + \lVert \mathbf{u} \rVert^2$. 一个$a > 0$的二次式$at^2 + bt + c$如果从不为负，就有$b^2 - 4ac \leq 0$：它在$t = -b / (2a)$处的值是$c - b^2 / (4a)$。等号成立时，$b^2 = 4ac$表示$f$有根$t_0$，而$f(t_0) = 0$表示$\mathbf{u} + t_0 \mathbf{v} = \mathbf{0}$。别忘了$\mathbf{v} = \mathbf{0}$的情形。Lean 中的陈述在 math3-lean 的`Exercises`库里。
:::

::: hint exr:parallelogram-norms
1. 展开两个平方项@eq:expand-square并相减。
2. 试一试$\mathbf{u} = (1, 0)$和$\mathbf{v} = (0, 1)$。对于$N_1$，定律左边是$4 + 4 = 8$，右边是$2 + 2 = 4$。对$N_\infty$也做同样的处理。
3. 令$\mathbf{u} = \mathbf{v} = \mathbf{0}$，得到$N(\mathbf{0}) = 0$。令$\mathbf{u} = \mathbf{0}$，得到$N(-\mathbf{v}) = N(\mathbf{v})$；令$\mathbf{u} = \mathbf{v}$，得到$N(2\mathbf{u}) = 2N(\mathbf{u})$。对于最后一条法则，分别写出$\mathbf{u} + \mathbf{v}$与$\mathbf{w}$、以及$\mathbf{u} - \mathbf{v}$与$\mathbf{w}$这两对的法则，再相减。再多做几步，并假设$N$连续，就可以证明$\langle \cdot, \cdot \rangle$满足@prop:dot-product-rules的全部法则。第 10 章会再讲这一点。
:::

::: hint exr:lagrange-cs
拉格朗日恒等式给出 $\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 \geq 0$。当且仅当 $\mathbf{u} \times \mathbf{v} = \mathbf{0}$时取等。为完成证明，需说明 $\mathbf{u} \times \mathbf{v} = \mathbf{0}$与 $\mathbf{u} \neq \mathbf{0}$使得 $\mathbf{v}$是 $\mathbf{u}$的倍数。若 $u_1 \neq 0$，则 $\mathbf{u} \times \mathbf{v}$的第3项和第2项分别给出 $v_2 = (v_1 / u_1) u_2$和 $v_3 = (v_1 / u_1) u_3$。
:::

::: hint exr:double-cross
1. 比较两边的第1个分量。左边是$u_2 (v_1 w_2 - v_2 w_1) - u_3 (v_3 w_1 - v_1 w_3)$。加上再减去$u_1 v_1 w_1$，就能看出右边。第2个和第3个分量同理，或者循环轮换各位置即可。
2. 写出第一项的三个部分。六个项成对抵消。
3. $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = (\mathbf{e}_1 \cdot \mathbf{e}_2)\mathbf{e}_1 - (\mathbf{e}_1 \cdot \mathbf{e}_1)\mathbf{e}_2 = -\mathbf{e}_2$.
:::

::: hint exr:cube-diagonals
两条主对角线的方向分别是$\mathbf{c}$和$\mathbf{c}'$，其分量都是$\pm 1$。若它们有$k$处不同，则$\mathbf{c} \cdot \mathbf{c}' = n - 2k$且$\cos\theta = 1 - 2k/n$，其中$1 \leq k \leq n - 1$。成直角需要$n = 2k$。最小的非零角满足$k = 1$，且$\arccos(1 - 2/n)$趋于 0。对角线与棱的夹角由@sec:r-n得到，为$\arccos(1/\sqrt{n})$，并且趋于$90^\circ$。[@hefferon2020，One.II] 要求求出对角线与坐标轴之间的夹角。
:::

::: hint exr:heron
三角形的面积是平行四边形面积的一半，所以 $4A^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 = a^2 b^2 - (\mathbf{u} \cdot \mathbf{v})^2$。将 $c^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$ 展开得到 $2\mathbf{u} \cdot \mathbf{v} = a^2 + b^2 - c^2$。然后 $16A^2 = (2ab)^2 - (a^2 + b^2 - c^2)^2$，两次使用 $x^2 - y^2 = (x - y)(x + y)$ 得到该公式。海伦本人的证明见于 [@heath1921]。
:::
