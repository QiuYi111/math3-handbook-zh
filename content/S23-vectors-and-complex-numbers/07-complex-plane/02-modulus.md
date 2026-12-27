---
title: 模长
---

点$z = a + bi$到0的距离为$\sqrt{a^2 + b^2}$，由勾股定理（@prop:coord-length）可得。此距离是复数的模。

::: definition def:plane-modulus (模)
复数$z = a + bi$的**模**是一个实数
$$ |z| = \sqrt{a^2 + b^2}. $$
它是从$0$到点$z$的距离，也是向量$(a, b)$的长度。
:::

::: lean def:plane-modulus
:::

例如$|3 + 4i| = \sqrt{9 + 16} = 5$（@fig:plane-modulus（a）），$|-5 + 12i| = 13$，$|-2i| = 2$和$|1 + i| = \sqrt{2}$。对于实数$a = a + 0i$，其模为$\sqrt{a^2}$，即$a$的绝对值。因此，当$z$为实数时，符号$|z|$的含义与以前相同。

::: pitfall pit:plane-modulus-i (根号下没有$i$)
$|3 + 4i|$不等于$\sqrt{3^2 + (4i)^2} = \sqrt{9 - 16}$。该公式使用了虚部，虚部是实数4（@pit:cx-imaginary-part）。模值永远不会为负数，且仅当$z = 0$时为0。
:::

复数没有顺序（@pit:cx-no-order），但它们的模是实数且有顺序。因此$|1 + 2i| < |3 + 4i|$有意义：点$1 + 2i$更靠近0。许多数具有相同的模。所有满足$|z| = 5$的点位于以0为圆心、半径为5的圆上。

## 模的运算规则

::: proposition prop:plane-modulus-rules (模的运算规则)
对所有复数$z$和$w$：

(a) $|z|^2 = z\overline{z}$;

（b）$|\overline{z}| = |z|$和$|-z| = |z|$；

(c) $|zw| = |z|\,|w|$;

（d）若$w \ne 0$，则$\left|\frac{z}{w}\right| = \frac{|z|}{|w|}$；

（e）$|\operatorname{Re} z| \le |z|$和$|\operatorname{Im} z| \le |z|$。
:::

::: proof
设 $z = a + bi$。（a）由 @prop:cx-conj-rules（b）得，$z\overline{z} = a^2 + b^2 = |z|^2$。（b）由 $\overline{z} = a - bi$ 和 $-z = -a - bi$，以及 $\pm a$ 和 $\pm b$ 的平方分别是 $a^2$ 和 $b^2$。

（c）由（a）和@prop:cx-conj-rules（c），得$|zw|^2 = zw\,\overline{zw} = z\overline{z}\,w\overline{w} = |z|^2 |w|^2$。$|zw|$和$|z|\,|w|$都不为负，所以它们相等。

（d）由（c），$|w| \left|\frac{z}{w}\right| = \left|w \cdot \frac{z}{w}\right| = |z|$。除以$|w| > 0$。

（e）$a^2 \le a^2 + b^2$和$b^2 \le a^2 + b^2$。开平方。
:::

::: lean prop:plane-modulus-rules
:::

规则（c）可以节省计算步骤。不展开的情况下，$|(1 + 2i)^4| = |1 + 2i|^4 = (\sqrt{5})^4 = 25$。验证：$(1 + 2i)^2 = -3 + 4i$和$(-3 + 4i)^2 = -7 - 24i$，以及$\sqrt{49 + 576} = 25$。根据规则（d），$\left|\frac{3 + 4i}{5 - 12i}\right| = \frac{5}{13}$。

::: example ex:plane-sqrt
求 $8 - 6i$ 的平方根。

设 $(x + yi)^2 = 8 - 6i$。各部分给出 $x^2 - y^2 = 8$ 和 $2xy = -6$。规则（c）给出第三个方程：$|x + yi|^2 = |8 - 6i| = 10$，因此 $x^2 + y^2 = 10$。相加相减得：$x^2 = 9$ 和 $y^2 = 1$。由于 $xy = -3 < 0$，$x$ 和 $y$ 符号相反。平方根为 $3 - i$ 和 $-3 + i$。检验：$(3 - i)^2 = 9 - 6i - 1 = 8 - 6i$。
:::

这就是@sec:quadratics所承诺的更快方法：模运算直接给出$x^2 + y^2$，无需解四次方程。

## 距离

从点$w$到点$z$的箭头是向量$z - w$（第1节）。它的长度是两点间的距离。因此，对于$z = a + bi$和$w = c + di$，
$$ \text{the distance between } z \text{ and } w = |z - w| = \sqrt{(a - c)^2 + (b - d)^2}. $$ {#eq:plane-distance}
这是第二章的距离公式（@eq:coord-distance）。由$|w - z| = |-(z - w)| = |z - w|$可知，顺序无关。

::: figure fig:plane-modulus {fig=s23-plane-modulus width=0.85}
（a）$z = 3 + 4i$的模是两条直角边分别为3和4的直角三角形的斜边。（b）$z = 1 + 4i$与$w = 5 + i$之间的距离为$|z - w| = |-4 + 3i| = 5$。
:::

## 三角不等式

三个点$0$、$z$和$z + w$是一个三角形的三个顶点，三边长分别为$|z|$、$|w|$和$|z + w|$（@fig:plane-triangle）。三角形的一边不大于另外两边之和，正如第一章在向量中提到的那样。用复数，我们可以通过计算来证明这一点。

::: theorem thm:plane-triangle (三角不等式)
对于所有复数 $z$ 和 $w$，
$$ |z + w| \le |z| + |w|. $$ {#eq:plane-triangle}
当$z = 0$，或当$w = tz$对某个实数$t \ge 0$成立时，等号成立。
:::

::: proof
由@prop:plane-modulus-rules（a）和@prop:cx-conj-rules（c），
$$ |z + w|^2 = (z + w)(\overline{z} + \overline{w}) = |z|^2 + |w|^2 + \overline{z}w + z\overline{w}. $$
数$z\overline{w}$是$\overline{z}w$的共轭，所以最后两项相加得$2\operatorname{Re}(\overline{z}w)$。由规则（e）、（c）和（b），$\operatorname{Re}(\overline{z}w) \le |\overline{z}w| = |z|\,|w|$。所以
$$ |z + w|^2 \le |z|^2 + |w|^2 + 2|z|\,|w| = (|z| + |w|)^2, $$
开平方得@eq:plane-triangle。等号成立当且仅当$\operatorname{Re}(\overline{z}w) = |\overline{z}w|$，即当$\overline{z}w$是实数$s \ge 0$时。若$z \ne 0$，将$\overline{z}w = s$乘以$z$：于是$|z|^2 w = sz$，所以$w = tz$，其中$t = \frac{s}{|z|^2} \ge 0$。反之，若$w = tz$且$t \ge 0$，则$\overline{z}w = t|z|^2 \ge 0$。
:::

::: lean thm:plane-triangle
:::

::: figure fig:plane-triangle {fig=s23-plane-triangle width=0.8}
（a）对于$z = 3 + i$和$w = 1 + 2i$，边$|z + w| = 5$比$|z| + |w| = \sqrt{10} + \sqrt{5} \approx 5.40$短。（b）对于$w = 2z$，三角形是扁平的，且$|z + w| = |z| + |w|$。
:::

::: example ex:plane-triangle
设$|z| = 2$。$|z + 3 - 4i|$可以有多大、多小？

由@thm:plane-triangle，$|z + (3 - 4i)| \le |z| + |3 - 4i| = 2 + 5 = 7$。又因为$3 - 4i = (z + 3 - 4i) + (-z)$，所以$5 \le |z + 3 - 4i| + 2$，且$|z + 3 - 4i| \ge 3$。两个界限都能达到：$z = \frac{2}{5}(3 - 4i)$给出7，$z = -\frac{2}{5}(3 - 4i)$给出3。
:::

::: remark rem:plane-dot (乘积中的点积)
设 $z = a + bi$ 和 $w = c + di$。则
$$ \overline{z}w = (a - bi)(c + di) = (ac + bd) + (ad - bc)i. $$
实部$ac + bd$是向量$(a, b)$与$(c, d)$的点积（第三章）。所以$z \ne 0$与$w \ne 0$的箭头互相垂直，当且仅当$\overline{z}w$是纯虚数。虚部$ad - bc$是@eq:coord-parallel中的数，所以两个箭头平行，当且仅当$\overline{z}w$是实数。
:::

::: check chk:plane-modulus
1. 计算 $|6 - 8i|$、$|-7|$、$|5i|$ 和 $|2 + 3i|$。
2. 计算 $|(3 - 4i)^3|$ 和 $\left|\frac{1 + i}{1 - i}\right|$，不展开。
3. 求$2 - i$与$-1 + 3i$之间的距离。
4. $2 + i$和$-1 + 2i$的箭头垂直吗？
:::
