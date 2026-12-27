---
title: 答案与解法
---

## 自我检测

::: answer chk:coord-components
1. $(4 - 1, 2 - 5) = (3, -3)$：向右3步，向下3步。
2. $\mathbf{u} + 2\mathbf{v} = (3 - 2, -2 + 10) = (1, 8)$和$3\mathbf{u} - \mathbf{v} = (9 + 1, -6 - 5) = (10, -11)$。
3. $x + 1 = 3$和$4 = 2y$，所以$x = 2$和$y = 2$。
:::

::: answer chk:coord-position
1. $\overrightarrow{PQ} = (-3 - 2, 4 - (-1)) = (-5, 5)$.
2. 在$(1 + 2, -1 + 5) = (3, 4)$处。
3. 是的：$4 \cdot 9 - (-6)(-6) = 36 - 36 = 0$。事实上，$(-6, 9) = -\tfrac{3}{2}(4, -6)$。
:::

::: answer chk:coord-length
1. $\sqrt{25 + 144} = 13$，以及$\sqrt{3^2 + 4^2} = 5$。
2. $\left(\tfrac{1}{\sqrt{2}}, -\tfrac{1}{\sqrt{2}}\right)$.
3. $6(\cos 60^\circ, \sin 60^\circ) = (3, 3\sqrt{3})$.
:::

::: answer chk:coord-dividing
1. $(1, 2)$.
2. $\mathbf{p} = \tfrac{1}{4}\mathbf{a} + \tfrac{3}{4}\mathbf{b} = (6, 0)$.
3. $\left(1, 3\right)$，因为$\tfrac{1 + 5 - 3}{3} = 1$且$\tfrac{2 - 1 + 8}{3} = 3$。
4. $t = \tfrac{1}{2}$.
:::

## 练习题

::: solution exr:coord-triangle-arrows
（a）$\overrightarrow{AB} = (3, 4)$、$\overrightarrow{BC} = (-6, -2)$和$\overrightarrow{CA} = (3, -2)$。

（b）和为$(3 - 6 + 3, 4 - 2 - 2) = (0, 0)$。三角形法则也预见到这一点：$\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$，以及$\overrightarrow{AC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$。
:::

::: solution exr:coord-compute
(a) $(1 + 3 + 2, -2 + 0 - 5) = (6, -7)$.

(b) $(3 - 6, -6 - 0) = (-3, -6)$.

(c) $\tfrac{1}{2}(1, 5) = (0.5, 2.5)$.

（d）$2\mathbf{u} - 2\mathbf{w} + 2\mathbf{w} = 2\mathbf{u} = (2, -4)$。用第一章的规则可以省去计算。
:::

::: solution exr:coord-point-or-vector
（a）终点的位置向量是$(4, 1) + (2, -3) = (6, -2)$。

（b）汤姆用了从$O$出发的$\mathbf{v}$的箭头，但题目中的箭头从$P$出发。

（c）点$(2, -3)$。从$O$出发的箭头和从$P$到$(6, -2)$的箭头平行，长度相等，方向相同。
:::

::: solution exr:coord-lengths
（a）$\sqrt{36 + 64} = 10$、$\sqrt{4 + 4} = 2\sqrt{2}$、$\sqrt{25 + 144} = 13$和$7$。

（b）两点间的向量是$(4, -3)$，所以距离为5。第二个向量是$(0, 8)$，距离为8。
:::

::: solution exr:coord-unit-vectors
（a）$\lVert (-8, 6) \rVert = 10$，所以单位向量是$(-0.8, 0.6)$。$\lVert (2, 2) \rVert = 2\sqrt{2}$，所以单位向量是$\left(\tfrac{1}{\sqrt{2}}, \tfrac{1}{\sqrt{2}}\right)$。

（b）$\lVert (3, -4) \rVert = 5$，所以该向量是$\tfrac{15}{5}(3, -4) = (9, -12)$。
:::

::: solution exr:coord-solve-combination
我们需要$2a - b = 4$和$a + 3b = 9$。第一个方程给出$b = 2a - 4$。代入得$a + 6a - 12 = 9$，所以$a = 3$和$b = 2$。检验：$3(2, 1) + 2(-1, 3) = (6 - 2, 3 + 6) = (4, 9)$。
:::

::: solution exr:coord-no-combination
(a) $\mathbf{v} = -2\mathbf{u}$.

（b）这两个方程是$a - 2b = 1$和$2a - 4b = 0$。第二个方程的左边是第一个方程左边的两倍，所以它应等于2，而不是0。没有数能同时满足两个方程。

（c）每个组合都是$a\mathbf{u} + b\mathbf{v} = (a - 2b)\mathbf{u}$，即$\mathbf{u}$的倍数。这些向量对应的箭头从$O$出发，终点在经过$O$和$(1, 2)$的直线上。
:::

::: solution exr:coord-three-parallelograms
第四个顶点$D$与三个已知点中的一个相对。与$B$相对时：$\mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (-1, 2)$。与$C$相对时：$\mathbf{d} = \mathbf{a} + \mathbf{b} - \mathbf{c} = (3, -2)$。与$A$相对时：$\mathbf{d} = \mathbf{b} + \mathbf{c} - \mathbf{a} = (5, 4)$。这三个点构成一个三角形，它的边是“三个答案构成的三角形”的中位线。
:::

::: solution exr:coord-collinear-k
取$A = (1, 2)$，则$\overrightarrow{AB} = (2, k - 2)$和$\overrightarrow{AC} = (6, 9)$。由@eq:coord-parallel，得$2 \cdot 9 - (k - 2) \cdot 6 = 0$，所以$k - 2 = 3$和$k = 5$。
:::

::: solution exr:coord-ratio
(a) $\mathbf{p} = \tfrac{3\mathbf{a} + 2\mathbf{b}}{5} = \left(\tfrac{-3 + 18}{5}, \tfrac{12 - 2}{5}\right) = (3, 2)$.

(b) $\mathbf{q} = \tfrac{2\mathbf{a} + 3\mathbf{b}}{5} = \left(\tfrac{-2 + 27}{5}, \tfrac{8 - 3}{5}\right) = (5, 1)$.

（c）两个中点都是$(4, 1.5)$。一般情况下，$\mathbf{p} + \mathbf{q} = \tfrac{5\mathbf{a} + 5\mathbf{b}}{5} = \mathbf{a} + \mathbf{b}$，所以中点$\tfrac{1}{2}(\mathbf{p} + \mathbf{q})$和$\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$相等。
:::

::: solution exr:coord-isosceles
$\overrightarrow{AB} = (4, 2)$、$\overrightarrow{AC} = (1, 3)$和$\overrightarrow{CB} = (3, -1)$。所以$AB = \sqrt{20}$、$AC = \sqrt{10}$和$CB = \sqrt{10}$。这是一个等腰三角形，因为$AC = CB$。另外，$AC^2 + CB^2 = 20 = AB^2$，所以根据勾股定理的逆定理，直角在$C$。
:::

::: solution exr:coord-balance
$\mathbf{F}_3 = -(\mathbf{F}_1 + \mathbf{F}_2) = -(-2, 6) = (2, -6)$。它的大小为$\sqrt{4 + 36} = 2\sqrt{10} \approx 6.3$N。
:::

::: hint exr:coord-midpoint-triangle
用中点公式写出$\mathbf{d}$、$\mathbf{e}$和$\mathbf{f}$，然后相加。
:::

::: solution exr:coord-midpoint-triangle
有$\mathbf{d} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$、$\mathbf{e} = \tfrac{1}{2}(\mathbf{c} + \mathbf{a})$和$\mathbf{f} = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$。所以$\mathbf{d} + \mathbf{e} + \mathbf{f} = \mathbf{a} + \mathbf{b} + \mathbf{c}$。两边除以3：重心$\tfrac{1}{3}(\mathbf{d} + \mathbf{e} + \mathbf{f})$和$\tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c})$相等。
:::

::: hint exr:coord-equidistant
用@eq:coord-distance写出$PA^2 = PB^2$。平方项$x^2$和$y^2$相消。
:::

::: solution exr:coord-equidistant
（a）取$P = (0, y)$：$4 + (y - 1)^2 = 36 + (y - 5)^2$。展开得$y^2 - 2y + 5 = y^2 - 10y + 61$，所以$8y = 56$和$y = 7$。该点是$(0, 7)$。

（b）$PA = PB$与$PA^2 = PB^2$相同，即$(x - 2)^2 + (y - 1)^2 = (x - 6)^2 + (y - 5)^2$。展开并约去$x^2$和$y^2$：得$-4x + 4 - 2y + 1 = -12x + 36 - 10y + 25$。因此$8x + 8y = 56$，即$x + y = 7$。每一步都可以反过来读，所以这两个条件等价。

（c）中点是$(4, 3)$，且$4 + 3 = 7$。它一定满足这个方程，因为它到$A$和$B$的距离相等。
:::

::: hint exr:coord-area
矩形的面积是$a_1 b_2$。减去三个直角三角形的面积@fig:coord-area。
:::

::: solution exr:coord-area
三个直角三角形的直角边分别是$a_1$和$a_2$，$b_1$和$b_2$，以及$a_1 - b_1$和$b_2 - a_2$。所以$OAB$的面积是
$$ a_1 b_2 - \tfrac{1}{2}a_1 a_2 - \tfrac{1}{2}b_1 b_2 - \tfrac{1}{2}(a_1 - b_1)(b_2 - a_2). $$
最后一个乘积是$a_1 b_2 - a_1 a_2 - b_1 b_2 + a_2 b_1$。代入后，$a_1 a_2$和$b_1 b_2$这两项相互抵消，面积为$\tfrac{1}{2}a_1 b_2 - \tfrac{1}{2}a_2 b_1$。
:::

::: hint exr:coord-parallelogram-cut
将$A$置于原点，写出$\mathbf{b}$和$\mathbf{d}$作为$B$和$D$的位置向量。然后$\mathbf{c} = \mathbf{b} + \mathbf{d}$。将$AM$的点表示为$s\mathbf{m}$，将$BD$的点表示为$(1 - u)\mathbf{b} + u\mathbf{d}$，并使用@thm:two-directions。
:::

::: solution exr:coord-parallelogram-cut
以$A$为原点，$\mathbf{m} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) = \tfrac{1}{2}\mathbf{b} + \mathbf{d}$。点$P$在两条线段上，因此对某些数$s$和$u$，有$s(\tfrac{1}{2}\mathbf{b} + \mathbf{d}) = (1 - u)\mathbf{b} + u\mathbf{d}$成立。向量$\mathbf{b}$与$\mathbf{d}$不平行，所以由@thm:two-directions可以比较这些数：$\tfrac{s}{2} = 1 - u$和$s = u$。因此$\tfrac{u}{2} = 1 - u$和$u = \tfrac{2}{3}$。由@prop:coord-segment得$BP = \tfrac{2}{3} BD$，所以$BP : PD = 2 : 1$。
:::

::: hint exr:coord-plane-wind
$060^\circ$的方位角是东方向上方$30^\circ$，因此使用@eq:coord-polar，其中$\theta = 30^\circ$。最后，把东方向上方的角度换算回方位角。
:::

::: solution exr:coord-plane-wind
（a）在空中：$500(\cos 30^\circ, \sin 30^\circ) \approx (433.0, 250)$。风：$(80, 0)$。

（b）相对地面的速度约为$(513.0, 250)$。速率为$\sqrt{513.0^2 + 250^2} \approx 571$千米/小时。东方向上方的角度满足$\tan\theta = 250 / 513.0$，所以$\theta \approx 26^\circ$，方位角为$90^\circ - 26^\circ = 064^\circ$。
:::

::: hint exr:coord-stewart
以$A$为原点，设$\mathbf{p} = (p_1, p_2)$和$\mathbf{q} = (q_1, q_2)$分别是$B$和$C$的位置向量，因此$\lVert \mathbf{p} \rVert = c$和$\lVert \mathbf{q} \rVert = b$。由@eq:coord-section，$D$的位置向量是$\frac{n\mathbf{p} + m\mathbf{q}}{a}$。用坐标计算$d^2$。交叉项$p_1 q_1 + p_2 q_2$也出现在$a^2 = (q_1 - p_1)^2 + (q_2 - p_2)^2$中，因此可以替换。对于中线有$m = n = 3$，答案为$2\sqrt{7}$。
:::
