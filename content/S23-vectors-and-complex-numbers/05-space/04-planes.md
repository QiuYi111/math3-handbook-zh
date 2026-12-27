---
title: 平面
---

建造工人用垂线检查桌面是否水平。当垂线的细绳垂直于桌面时，桌面就是水平的。这是第四章第二节的思想，但在三维空间中提升了一个维度。在那节中，一个点和一个法向量可以确定平面内的一条直线。在这里，一个点和一个法向量可以确定空间中的一个平面。

## 平面的方程

从几何学中我们用一个事实。设$A$为一点，$\mathbf{n}$为一个非零向量。所有满足$\overrightarrow{AP}$垂直于$\mathbf{n}$的点$P$，连同$A$，构成一个平面：过$A$且垂直于$\mathbf{n}$的平面。我们称$\mathbf{n}$为该平面的法向量。过$A$且沿$\mathbf{n}$的垂线，垂直于过$A$的平面内的每一条直线。

::: proposition prop:space-plane-equation (平面的方程)
设$A$为一点，$\mathbf{n} = (n_1, n_2, n_3)$为一个非零向量。点$P$位于过点$A$且法向量为$\mathbf{n}$的平面上，当且仅当
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:space-plane}
由$\mathbf{p} = (x, y, z)$和$c = \mathbf{n} \cdot \mathbf{a}$可得方程$n_1 x + n_2 y + n_3 z = c$。反之，对每一个非零的$\mathbf{n}$和每一个数$c$，满足$n_1 x + n_2 y + n_3 z = c$的点构成一个法向量为$\mathbf{n}$的平面。
:::

::: proof
第一部分是几何中的一个事实：$\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$垂直于$\mathbf{n}$当且仅当点积为$0$，依据@prop:space-angle，对于$P = A$，点积也为$0$。在分量形式下，$\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y + n_3 z$，因此@eq:space-plane可写成$n_1 x + n_2 y + n_3 z = \mathbf{n} \cdot \mathbf{a} = c$。

反过来，找出一个点$A$满足$\mathbf{n} \cdot \mathbf{a} = c$。$\mathbf{n}$的某个分量不为$0$，不妨设为$n_1$；则$A = (c / n_1, 0, 0)$成立，其他情况类似。方程$\mathbf{n} \cdot \mathbf{p} = c$于是变为$\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$，即@eq:space-plane。由第一部分可知，其上的点构成过$A$且法向量为$\mathbf{n}$的平面。
:::

::: lean prop:space-plane-equation
:::

@fig:space-plane-normal展示了一个平面及其法向量。如同在平面中一样，你可以从方程中读出法向量：平面$2x - y + 3z = 6$的法向量是$(2, -1, 3)$。

::: figure fig:space-plane-normal {fig=s23-space-plane-normal width=0.55}
一个过$A$且法向量为$\mathbf{n}$的平面。对于平面内的每一个点$P$，$\overrightarrow{AP}$垂直于$\mathbf{n}$。
:::

::: example ex:space-plane-intercepts
平面$2x + 3y + 6z = 12$与$x$轴相交于$y = z = 0$，即$(6, 0, 0)$处。同样地，它与$y$轴相交于$(0, 4, 0)$，与$z$轴相交于$(0, 0, 2)$。这三个点可以快速画出该平面（@fig:space-plane-intercepts）。一个法向量是$(2, 3, 6)$，长度为$\sqrt{4 + 9 + 36} = 7$。
:::

::: figure fig:space-plane-intercepts {fig=s23-space-plane-intercepts width=0.55}
平面$2x + 3y + 6z = 12$分别与三个坐标轴相交于$(6, 0, 0)$、$(0, 4, 0)$和$(0, 0, 2)$。阴影三角形是平面位于三个坐标平面前面的部分；虚线部分的坐标轴位于其后方。
:::

::: pitfall pit:space-equation-is-plane (空间中的一个方程是一个平面)
在平面中，$x = 2$是一条直线。在空间中，$x = 2$是一个平面：所有点$(2, y, z)$的集合，即一堵平行于$yz$平面的墙。同样地，$y = 3x$在空间中不是一条直线，而是一个竖直平面，因为$z$可以取任意值。画方程之前，先问自己是在平面中还是在空间中工作。
:::

过三个不共线的点$A$、$B$和$C$的平面的法向量必须垂直于$\overrightarrow{AB}$和$\overrightarrow{AC}$。因此它满足两个方程，可以手动求解（@exr:space-plane-normal）。在《A1 线性代数》中，叉积可一步得到这样的法向量。

## 直线与平面的交点

将直线的参数方程@eq:space-line代入平面方程。这得到一个关于$t$的方程，形式如第4章中的@ex:line-meet-normal。

::: example ex:space-line-meets-plane
直线$\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$与平面$x - y + 2z = 4$的交点在哪里？将$x = 1 + t$、$y = 1 + t$和$z = 2t$代入方程：
$$ (1 + t) - (1 + t) + 4t = 4, \qquad t = 1. $$
交点是$(2, 2, 2)$（@fig:space-line-plane）。
:::

::: figure fig:space-line-plane {fig=s23-space-line-plane width=0.55}
直线$\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$在点$(2, 2, 2)$处穿过平面$x - y + 2z = 4$，其中$t = 1$。直线的虚线部分位于平面后方。
:::

关于$t$的方程总是形如$(\mathbf{n} \cdot \mathbf{d})\,t = c - \mathbf{n} \cdot \mathbf{a}$。若$\mathbf{n} \cdot \mathbf{d} \ne 0$，则恰有一个解，直线穿过平面。若$\mathbf{n} \cdot \mathbf{d} = 0$，方向沿平面方向。此时若$A$成立，直线就在平面内；否则直线与平面没有公共点。

## 点到平面的距离

第四章中点到直线距离的公式在空间中也有对应的公式。证明方法相同，只是有三个分量。

::: theorem thm:space-distance-plane (点到平面的距离)
设$\Pi$为平面$n_1 x + n_2 y + n_3 z = c$，其中$\mathbf{n} \ne \mathbf{0}$，并设$P = (x_0, y_0, z_0)$。点$P$到$\Pi$的距离，即点$P$到平面$\Pi$上各点的最短距离，是
$$ \frac{|n_1 x_0 + n_2 y_0 + n_3 z_0 - c|}{\sqrt{n_1^2 + n_2^2 + n_3^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:space-distance-plane}
:::

::: proof
令$k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$，并设$F$为满足$\mathbf{f} = \mathbf{p} - k\mathbf{n}$的点。则$\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$，所以$F$在$\Pi$上。对$\Pi$上的每个点$Q$，有$\mathbf{n} \cdot \mathbf{q} = c$，因此
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
三角形$PFQ$在$F$处有一个直角，且$PQ^2 = PF^2 + FQ^2 \ge PF^2$。因此距离为$PF = |k| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$。
:::

::: lean thm:space-distance-plane
:::

上面的框中给出了证明助手Lean所表述的该定理。

证明中的点$F$是从$P$向平面所作垂线的垂足。从$P$沿法向量方向走，就到了这个点。

::: example ex:space-distance-plane
求点$P = (3, 3, 3)$到平面$-x + 2y + 2z = 0$的距离。这里$\mathbf{n} = (-1, 2, 2)$的长度为3，且$\mathbf{n} \cdot \mathbf{p} = -3 + 6 + 6 = 9$。因此距离为$9 / 3 = 3$。在证明中，$k = 9 / 9 = 1$，垂足是$F = (3, 3, 3) - (-1, 2, 2) = (4, 1, 1)$。验证：$-4 + 2 + 2 = 0$，所以$F$在平面上（@fig:space-plane-distance）。
:::

::: figure fig:space-plane-distance {fig=s23-space-plane-distance width=0.55}
从$P = (3, 3, 3)$到平面$-x + 2y + 2z = 0$的距离沿法线$\mathbf{n} = (-1, 2, 2)$测量。垂足是$F = (4, 1, 1)$，且$PF = 3$。
:::

::: check chk:planes
1. 写出经过$(1, 2, 3)$且法向量为$(2, 0, -1)$的平面方程。
2. 平面$x + 2y + 4z = 8$与三个坐标轴的交点在哪里？
3. 求原点到平面$2x - y + 2z = 9$的距离。
4. 直线$\mathbf{r} = (1, 0, 0) + t(1, 1, 1)$是否与平面$x - 2y + z = 5$相交？
:::
