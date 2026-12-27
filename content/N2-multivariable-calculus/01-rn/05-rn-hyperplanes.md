---
title: 直线、平面与超平面
---

在N1中，函数$f(x) = x^2$的图像在$(1, 1)$处的切线是$y = 1 + 2(x - 1)$。在平面上看，这条直线有两种描述方式。它是所有点$(1, 1) + t(1, 2)$的集合，其中$t$为实数：一个点和一个方向。它也是方程$2x - y = 1$的解集：一个线性方程。系数向量$(2, -1)$与方向$(1, 2)$正交。后续章节会遇到曲线的切线、曲面的切平面和多变量函数的水平集，它们都是这种平坦的对象。本节汇总这些内容。

## 由方向确定的直线和平面

A1把过$\mathbf{p}$、方向为$\mathbf{d} \ne \mathbf{0}$的直线定义为点$\mathbf{p} + t\mathbf{d}$的集合（@def:line）。映射$t \mapsto \mathbf{p} + t\mathbf{d}$是第三章意义下曲线的第一个例子：它沿直线以恒定速度$\mathbf{d}$移动。同样，若两个向量$\mathbf{u}$和$\mathbf{v}$互不成倍数，则点
$$ \mathbf{p} + s\mathbf{u} + t\mathbf{v} , \qquad s, t \in \mathbb{R} , $$
在每个 $\mathbb{R}^n$ 中，过 $\mathbf{p}$ 作一个经过 $n \ge 2$ 的平面。第14章就是这样用参数 $s$ 和 $t$ 写出一个曲面的。一个集合 $\mathbf{p} + V$ 含有一个维数为 $k$ 的子空间 $V$，它是维数为 $k$ 的[仿射子空间]{.idx}：当 $k = 0$ 时是一个点，当 $k = 1$ 时是一条直线，当 $k = 2$ 时是一个平面。

## 超平面

在$\mathbb{R}^3$中，一个线性方程$ax + by + cz = d$表示一个平面（@def:plane）。在$\mathbb{R}^n$中，一个方程给出的集合维数为$n - 1$。

::: definition def:hyperplane (超平面)
设$\mathbf{a}$是$\mathbb{R}^n$中的非零向量，$b$是一个数。集合
$$ H = \{ \mathbf{x} \in \mathbb{R}^n : \mathbf{a} \cdot \mathbf{x} = b \} $$
是$\mathbb{R}^n$的一个**超平面**，法向量为$\mathbf{a}$。
:::

::: lean def:hyperplane
:::

$\mathbb{R}^2$的超平面是一条直线，$\mathbb{R}^3$的超平面是一个平面。若$\mathbf{p}$是$H$上的一个点，则$\mathbf{a} \cdot \mathbf{p} = b$，$H$的方程变为
$$ \mathbf{a} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$ {#eq:rn-hyperplane-point}
所以$H$就是所有满足“向量$\mathbf{x} - \mathbf{p}$与$\mathbf{a}$正交”的点$\mathbf{x}$组成的集合，如@fig:rn-hyperplane-normal所示。这些向量构成$1 \times n$矩阵$\mathbf{a}^{\mathsf T}$的零空间，根据A1中的秩-零度定理（@thm:rank-nullity-maps），它是维数为$n - 1$的子空间。A1也把这样的子空间称为超平面（@exr:hyperplanes）；但在本卷中，超平面不一定经过原点。当$b = 0$时，它经过原点。

::: figure fig:rn-hyperplane-normal {fig=n2-hyperplane-normal width=0.65}
平面$x + 2y + 2z = 6$在$\mathbb{R}^3$中，是一个法向量为$\mathbf{a} = (1, 2, 2)$的超平面，经过点$\mathbf{p} = (2, 1, 1)$。对于平面上的每一个点$\mathbf{x}$，向量$\mathbf{x} - \mathbf{p}$位于该平面内，并且与$\mathbf{a}$垂直。
:::

集合$\{\mathbf{a} \cdot \mathbf{x} < b\}$和$\{\mathbf{a} \cdot \mathbf{x} > b\}$是$H$两侧的两个开半空间。法向量指向第二个半空间：对 $\mathbf{x} = \mathbf{p} + t\mathbf{a}$，我们得到$\mathbf{a} \cdot \mathbf{x} = b + t \lVert \mathbf{a} \rVert^2$；当$t > 0$时，它大于$b$。$\mathbf{a} \cdot \mathbf{q} - b$的符号表明点$\mathbf{q}$位于$H$的哪一侧。

::: example ex:rn-graph-hyperplane (仿射函数的图像)
设$\ell(\mathbf{x}) = c + \mathbf{m} \cdot \mathbf{x}$是定义在$\mathbb{R}^n$上的[仿射函数]{.idx}，其中$\mathbf{m}$是一个向量，$c$是一个数。它的图像是$\mathbb{R}^{n + 1}$中满足$z = c + \mathbf{m} \cdot \mathbf{x}$的点$(\mathbf{x}, z)$的集合，即
$$ m_1 x_1 + \dots + m_n x_n - z = -c . $$
这是$\mathbb{R}^{n + 1}$的一个超平面，法向量为$(m_1, \dots, m_n, -1)$。当$n = 1$时，它是平面上斜率为$m_1$的一条直线，法向量为$(m_1, -1)$，就像上面的切线那样。当$n = 2$时，它是空间中的一个平面。第4章把$f(x, y)$的图像的切平面，定义为在某点附近最能近似$f$的仿射函数的图像。
:::

## 一点到超平面的距离

A1 用投影求出了$\mathbb{R}^3$中一点到平面的距离（@prop:point-plane-distance）。在$\mathbb{R}^n$中，柯西-施瓦茨不等式一行就能给出同样的公式。

::: proposition prop:rn-distance-hyperplane (点到超平面的距离)
设$H$是$\mathbb{R}^n$中的超平面$\mathbf{a} \cdot \mathbf{x} = b$，$\mathbf{q}$是$\mathbb{R}^n$中的一点。令
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{a} \cdot \mathbf{q} - b}{\lVert \mathbf{a} \rVert^2} \, \mathbf{a} . $$
则$\mathbf{f}$在$H$上，并且对$H$的每一点$\mathbf{x}$，有
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \ge \frac{|\mathbf{a} \cdot \mathbf{q} - b|}{\lVert \mathbf{a} \rVert} = \lVert \mathbf{q} - \mathbf{f} \rVert . $$ {#eq:rn-distance-hyperplane}
当且仅当$\mathbf{x} = \mathbf{f}$时取等号。
:::

::: proof
令$s = (\mathbf{a} \cdot \mathbf{q} - b) / \lVert \mathbf{a} \rVert^2$。则$\mathbf{a} \cdot \mathbf{f} = \mathbf{a} \cdot \mathbf{q} - s \lVert \mathbf{a} \rVert^2 = b$，所以$\mathbf{f}$在$H$上，且$\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{a} \rVert$，这正是@eq:rn-distance-hyperplane的中间项。设$\mathbf{x}$在$H$中。则$\mathbf{a} \cdot \mathbf{q} - b = \mathbf{a} \cdot (\mathbf{q} - \mathbf{x})$，由柯西-施瓦茨不等式得
$$ |\mathbf{a} \cdot \mathbf{q} - b| = |\mathbf{a} \cdot (\mathbf{q} - \mathbf{x})| \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{q} - \mathbf{x} \rVert . $$
两边除以$\lVert \mathbf{a} \rVert$，就得到不等式。若取到等号且$\mathbf{q} \notin H$，则由等号条件，$\mathbf{q} - \mathbf{x}$是$t\mathbf{a}$的倍数形式，而$\mathbf{a} \cdot (\mathbf{q} - t\mathbf{a}) = b$迫使$t = s$，因此$\mathbf{x} = \mathbf{f}$。若$\mathbf{q} \in H$，则两边都只在$\mathbf{x} = \mathbf{q} = \mathbf{f}$时为 0。
:::

::: lean prop:rn-distance-hyperplane
:::

点$\mathbf{f}$是点$\mathbf{q}$到$H$所作垂线的垂足，数$|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$是点$\mathbf{q}$到$H$的距离。@fig:rn-distance-point-plane画出了平面中的图形。如果$\mathbf{a}$是单位向量，距离就是$|\mathbf{a} \cdot \mathbf{q} - b|$本身。

::: figure fig:rn-distance-point-plane {fig=n2-distance-point-plane width=0.7}
直线$H \colon 3x + 4y = 12$过点$\mathbf{q} = (4, 3)$，法向量为$\mathbf{a} = (3, 4)$。垂足为$\mathbf{f} = (2.56, 1.08)$，距离为$|12 + 12 - 12| / 5 = 2.4$。$H$上的其他任意点$\mathbf{x}$离$\mathbf{q}$都更远。
:::

::: example ex:rn-distance-r4 ($\mathbb{R}^4$中的一个距离)
设$H$为$\mathbb{R}^4$中的超平面$x_1 + x_2 + x_3 + x_4 = 2$，其中$\mathbf{a} = (1, 1, 1, 1)$，$\lVert \mathbf{a} \rVert = 2$。原点到$H$的距离是$|0 - 2| / 2 = 1$，垂足为$\mathbf{0} + \tfrac24 \mathbf{a} = (\tfrac12, \tfrac12, \tfrac12, \tfrac12)$。对于$\mathbf{q} = (1, 2, 3, 4)$，$\mathbf{a} \cdot \mathbf{q} - 2 = 8$，因此距离是$8/2 = 4$，垂足为$\mathbf{q} - 2\mathbf{a} = (-1, 0, 1, 2)$。这两点位于$H$的两侧，因为$-2 < 0 < 8$。
:::

::: check chk:rn-hyperplanes
1. 给出$\mathbb{R}^4$中超平面$2x_1 - x_3 + x_4 = 4$的一个法向量和一个点。
2. 写出经过$(1, 0, 0)$、$(0, 1, 0)$和$(0, 0, 1)$的平面，分别用法向式方程和两个方向向量表示。
3. 求点$(1, 1, 1)$到平面$x + 2y + 2z = 6$的距离，以及垂足。
:::
