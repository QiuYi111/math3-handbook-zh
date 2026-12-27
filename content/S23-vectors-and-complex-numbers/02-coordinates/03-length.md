---
title: 长度与距离
---

向量的长度$\lVert \mathbf{v} \rVert$是其每个箭头的长度（第一章）。用分量时，可借助勾股定理计算它。

::: proposition prop:coord-length (分量中的长度)
设 $\mathbf{v} = (a, b)$。则
$$ \lVert \mathbf{v} \rVert = \sqrt{a^2 + b^2}. $$ {#eq:coord-length}
:::

::: proof
从$O$到点$V = (a, b)$画向量$\mathbf{v}$的箭头，并令$V_1 = (a, 0)$。如果$a$和$b$都不为 0，那么$O V_1 V$是一个直角三角形，直角在$V_1$处（@fig:coord-length）。它的两条直角边长分别为$|a|$和$|b|$，斜边就是这条箭头。由勾股定理，$\lVert \mathbf{v} \rVert^2 = |a|^2 + |b|^2 = a^2 + b^2$。如果$a = 0$或$b = 0$，那么箭头落在坐标轴上，它的长度是$|b|$或$|a|$，这同样是$\sqrt{a^2 + b^2}$。
:::

::: lean prop:coord-length
:::

::: figure fig:coord-length {fig=s23-coord-length width=0.55}
向量$(4, 3)$是直角三角形的斜边，两条直角边分别为4和3。它的长度是$\sqrt{4^2 + 3^2} = 5$。
:::

平方使各分量的符号消失：$\lVert (-4, 3) \rVert = \sqrt{16 + 9} = 5$也是如此。向左移动与向右移动同样的距离，长度相同。

::: corollary cor:coord-distance (两点之间的距离)
$A = (a_1, a_2)$与$B = (b_1, b_2)$之间的距离是
$$ AB = \lVert \overrightarrow{AB} \rVert = \sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2}. $$ {#eq:coord-distance}
:::

::: proof
距离$AB$是箭头从$A$到$B$的长度，且$\overrightarrow{AB} = (b_1 - a_1, b_2 - a_2)$乘以@thm:coord-arrow。应用@prop:coord-length。
:::

::: lean cor:coord-distance
:::

::: example ex:coord-triangle-sides
设 $A = (1, 1)$、$B = (5, 3)$ 和 $C = (0, 3)$。则 $\overrightarrow{AB} = (4, 2)$、$\overrightarrow{AC} = (-1, 2)$ 和 $\overrightarrow{BC} = (-5, 0)$。所以
$$ AB = \sqrt{20}, \qquad AC = \sqrt{5}, \qquad BC = 5. $$
由于$AB^2 + AC^2 = 20 + 5 = 25 = BC^2$，勾股定理的逆定理说明$A$处的角是直角。第三章给出了判断直角的更简便方法。
:::

## 单位向量

长度为1的向量称为单位向量。向量$\mathbf{e}_1$和$\mathbf{e}_2$是单位向量，还有许多其他的例子。要构造一个指向向量$\mathbf{v} \ne \mathbf{0}$方向的单位向量，只需将$\mathbf{v}$除以其长度：
$$ \frac{1}{\lVert \mathbf{v} \rVert}\,\mathbf{v}. $$ {#eq:coord-unit}
由第一章的@eq:length-of-multiple，它的长度是$\frac{1}{\lVert \mathbf{v} \rVert}\lVert \mathbf{v} \rVert = 1$；它指向$\mathbf{v}$的方向，因为数$1/\lVert \mathbf{v} \rVert$是正的。这一步通常称为把该向量标准化。

::: example ex:coord-unit
设 $\mathbf{v} = (3, 4)$。则 $\lVert \mathbf{v} \rVert = 5$，方向为 $\mathbf{v}$ 的单位向量是 $\left(\tfrac{3}{5}, \tfrac{4}{5}\right)$。验证：$\tfrac{9}{25} + \tfrac{16}{25} = 1$。同一方向长度为 10 的向量是 $10\left(\tfrac{3}{5}, \tfrac{4}{5}\right) = (6, 8)$。
:::

所有单位向量的箭头都从$O$出发，终点落在以$O$为圆心、半径为1的圆上，即单位圆（@fig:coord-unit）。

::: figure fig:coord-unit {fig=s23-coord-unit width=0.55}
单位向量的终点都在单位圆上。向量$(4, 3)$和$(-1, 2)$缩短为其方向上的单位向量$(0.8, 0.6)$和$(-1/\sqrt{5}, 2/\sqrt{5})$。
:::

## 长度与方向

与$x$轴成角$\theta$（逆时针度量）的单位向量，终点在单位圆上的点$(\cos\theta, \sin\theta)$。因此，该方向上长度为$r$的向量是
$$ \mathbf{v} = r \begin{bmatrix} \cos\theta \\ \sin\theta \end{bmatrix} = \begin{bmatrix} r\cos\theta \\ r\sin\theta \end{bmatrix}. $$ {#eq:coord-polar}
物理与导航常以长度和方向给出一个向量，而@eq:coord-polar将该向量转换为分量。

::: example ex:coord-two-forces
两根绳子拉一个柱子。第一根绳子以$30^\circ$方向施加10牛的力，方向在$x$轴上方；第二根绳子以$120^\circ$方向施加8牛的力。求总力。

由@eq:coord-polar，这两个力是
$$ \mathbf{F}_1 = 10\begin{bmatrix} \cos 30^\circ \\ \sin 30^\circ \end{bmatrix} \approx \begin{bmatrix} 8.66 \\ 5 \end{bmatrix}, \qquad \mathbf{F}_2 = 8\begin{bmatrix} \cos 120^\circ \\ \sin 120^\circ \end{bmatrix} \approx \begin{bmatrix} -4 \\ 6.93 \end{bmatrix}. $$
总力为$\mathbf{F}_1 + \mathbf{F}_2 \approx (4.66, 11.93)$，单位为$\sqrt{4.66^2 + 11.93^2} \approx 12.8$N。两个方向相差$90^\circ$，因此勾股定理给出相同的长度：$\sqrt{10^2 + 8^2} = \sqrt{164} \approx 12.8$。@fig:coord-angle展示了这些力。
:::

::: figure fig:coord-angle {fig=s23-coord-angle width=0.55}
@ex:coord-two-forces中的力。每个力有分量$r\cos\theta$和$r\sin\theta$。总力是这两个力所张成的矩形的对角线。
:::

要从分量还原长度和方向，用@eq:coord-length求$r$，并由$\cos\theta = a/r$和$\sin\theta = b/r$求$\theta$。第八章会仔细研究这个角，因为它在复数中起着主要作用。

::: pitfall pit:coord-length-sum (长度不是各分量的和。)
$\lVert (3, 4) \rVert$是5，不是$3 + 4 = 7$。另外，$\sqrt{a^2 + b^2}$不是$a + b$：用$a = 3$和$b = 4$来检验。负分量按平方计算：$\lVert (-6, 8) \rVert = \sqrt{36 + 64} = 10$，而不是$\sqrt{-36 + 64}$。
:::

::: check chk:coord-length
1. 求$\lVert (-5, 12) \rVert$，以及$(2, 7)$与$(-1, 3)$之间的距离。
2. 求方向为$(1, -1)$的单位向量。
3. 写出长度为6、方向为$60^\circ$的向量的分量。
:::
