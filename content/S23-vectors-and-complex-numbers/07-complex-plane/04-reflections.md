---
title: 共轭作为反射，以及第一次旋转
---

## 三个镜像

$z = a + bi$的共轭是$\overline{z} = a - bi$。点$(a, b)$变到点$(a, -b)$，所以$\overline{z}$是$z$关于实轴的镜像。同样，$-z = -a - bi$是点$(-a, -b)$，即$z$绕0的半周旋转像。而$-\overline{z} = -a + bi$是$z$关于虚轴的镜像（@fig:plane-reflections）。

::: figure fig:plane-reflections {fig=s23-plane-reflections width=0.62}
数$z = 3 + 2i$和它的三个像。共轭$\overline{z}$是关于实轴的镜像，$-\overline{z}$是关于虚轴的镜像，$-z$是绕0的半周旋转像。这四个点是一个以0为中心的矩形的顶点。
:::

图说明了第6章中的共轭规则。反射保持距离，所以$|\overline{z}| = |z|$。在反射下位置不变的点就是镜面上的点：$\overline{z} = z$当且仅当$z$是实数（@prop:cx-conj-rules（d））。同样，$\overline{z} = -z$当且仅当$z$在虚轴上。$z$和$\overline{z}$的中点是$\frac{z + \overline{z}}{2} = \operatorname{Re} z$，它是镜面上的一个点。

## 共轭对

由@thm:cx-quadratic可知，实系数二次方程当$D < 0$时，有两个互为共轭的复数解。在平面上，它们是关于实轴的对称点。@fig:plane-root-pairs画出了$z^2 - 2z + c = 0$的解随$c$变化的情形。两个解的和总是 2，所以它们的中点总是 1。当$c < 1$时，两个解为实轴上的$1 \pm \sqrt{1 - c}$，并向彼此靠近。当$c = 1$时，它们在 1 处重合。当$c > 1$时，两个解为$1 \pm i\sqrt{c - 1}$，它们作为一对对称点，分别向上、向下离开实轴。

::: figure fig:plane-root-pairs {fig=s23-plane-root-pairs width=0.5}
$z^2 - 2z + c = 0$的两个解对应于$c = -3, 0, 1, 2, 5, 10$。对于$c < 1$，它们位于实轴上；对于$c = 1$，它们在 1 处相交；对于$c > 1$，它们是关于直线$\operatorname{Re} z = 1$的共轭复数。标签标在上侧的解上；每个下侧的解是其镜像。
:::

## 乘以$i$是四分之一转

将$z = a + bi$乘以$i$：
$$ iz = ai + bi^2 = -b + ai. $$
点$(a, b)$变为点$(-b, a)$。在第三章中我们看到，向量$(-b, a)$是向量$(a, b)$逆时针旋转$90^\circ$得到的。

::: proposition prop:plane-i-turn (乘以$i$)
对于每一个复数$z$，点$iz$是点$z$绕0点逆时针旋转$90^\circ$得到的。点$-z$是$z$绕$180^\circ$旋转得到的，点$-iz$是$z$绕$90^\circ$顺时针旋转得到的。
:::

::: proof
对于$z = a + bi$，有$iz = -b + ai$，即点$(-b, a)$。@sec:angle表明，$(-b, a)$是把$(a, b)$逆时针旋转$90^\circ$得到的。然后，$-z = i(iz)$是把$z$旋转两次$90^\circ$，即旋转$180^\circ$得到的；而$-iz = i(-z)$是把$z$逆时针旋转$270^\circ$得到的，相当于顺时针旋转$90^\circ$。
:::

::: lean prop:plane-i-turn
:::

用@rem:plane-dot验证：$\overline{z} \cdot iz = i|z|^2$是纯虚数，所以$z$和$iz$的箭头互相垂直（@fig:plane-turn(a)），并且$|iz| = |i|\,|z| = |z|$。

::: figure fig:plane-turn {fig=s23-plane-turn width=0.85}
(a) $iz = -b + ai$的箭头是把$z = a + bi$的箭头绕 0 旋转$90^\circ$得到的。(b) 把图形$H$的每个点都乘以$i$：图形旋转$90^\circ$。四次四分之一转后回到原处，因为$i^4 = 1$。
:::

现在规则$i^2 = -1$有了图示。乘以$-1$相当于平面的一次半转，乘以$i$相当于平面的一次四分之一转。两次四分之一转等于一次半转（@fig:plane-opening）。第六章的谜题是一个在数轴上的数，其平方是$-1$。这个数在数轴上不存在，但在平面上存在，位于数轴外一步。

如果我们将形状上的每一个点乘以$i$，整个图形会绕点0旋转$90^\circ$（见@fig:plane-turn(b)）。绕另一个点$c$的旋转也同样简单：点$z$会移动到$c + i(z - c)$，因为$z - c$是从$c$指向$z$的向量。

::: example ex:plane-square
点$A = 1 + i$和点$B = 4 + 2i$是正方形$ABCD$中相邻的两个顶点，按逆时针顺序排列。求$C$和$D$。

从$A$指向$B$的箭头是$B - A = 3 + i$。从$B$指向$C$的箭头是这个箭头逆时针旋转了$90^\circ$，即$i(3 + i) = -1 + 3i$。所以
$$ C = B + (-1 + 3i) = 3 + 5i, \qquad D = A + (-1 + 3i) = 4i. $$
验证：$|C - B| = |-1 + 3i| = \sqrt{10} = |B - A|$，对角线中点均为$\frac{A + C}{2} = 2 + 3i = \frac{B + D}{2}$。
:::

第八章说明，任何非零复数与平面相乘都会使平面发生旋转和伸缩。旋转的角度是该数的辐角，伸缩的程度是它的模。这引出了复数的极坐标形式。

::: check chk:plane-reflections
1. 设 $z = -2 + 5i$。给出 $\overline{z}$、$-z$、$iz$，以及 $z$关于虚轴的镜像。
2. 将正方形的四个顶点$0$、$1$、$1 + i$和$i$分别乘以$i$。画出这个正方形及其像。
3. 当你将点$5$绕点$2$逆时针旋转$90^\circ$时，会得到哪个点？
:::
