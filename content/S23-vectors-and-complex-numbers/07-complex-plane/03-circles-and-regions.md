---
title: 圆与区域
---

关于$z$的方程或不等式表示复平面上的一个点集。由于$|z - c|$是$z$到$c$的距离，许多这样的点集很容易看出。

## 圆

::: proposition prop:plane-circle (圆)
设$c = p + qi$为一个复数，$r > 0$为一个实数。点$z$满足
$$ |z - c| = r $$ {#eq:plane-circle}
构成以$c$为圆心、$r$为半径的圆。对于$z = x + yi$，方程为$(x - p)^2 + (y - q)^2 = r^2$。
:::

::: proof
由@eq:plane-distance，$|z - c|$是$z$与$c$之间的距离。所以@eq:plane-circle恰好对到$c$的距离为$r$的点成立，这些点就是圆上的点。$|z - c|$和$r$都不为负，所以@eq:plane-circle恰好当$|z - c|^2 = r^2$时成立，即$(x - p)^2 + (y - q)^2 = r^2$。
:::

::: lean prop:plane-circle
:::

所以方程 $|z - (2 + i)| = 2$表示以 $2 + i$为圆心、半径为 2 的圆（见 @fig:plane-circle(a)）。在坐标形式中为 $(x - 2)^2 + (y - 1)^2 = 4$。复数形式更简洁，且能直接显示圆心和半径。

::: pitfall pit:plane-centre-sign (圆心的符号)
圆$|z + 1 - 2i| = 1$的圆心不是$1 - 2i$。先把方程写成形式@eq:plane-circle：$z + 1 - 2i = z - (-1 + 2i)$。所以圆心是$-1 + 2i$（@fig:plane-circle（b））。同样，$|z + 3| = 2$是以$-3$为圆心的圆。
:::

::: figure fig:plane-circle {fig=s23-plane-circle width=0.8}
（a）圆$|z - (2 + i)| = 2$：上面每一点$z$到圆心$2 + i$的距离都是2。（b）圆$|z + 1 - 2i| = 1$的圆心是$-1 + 2i$。点$1 - 2i$是相对的点，这是常见的错误答案。
:::

有些方程需要先做一步。由@prop:plane-modulus-rules（c），方程$|2z - 6i| = 4$即$2|z - 3i| = 4$，所以它是圆$|z - 3i| = 2$。

## 区域

如果等号变为不等式，我们就得到一个区域：

- $|z - c| < r$是圆的内部，是一个[圆盘]{.idx}；
- $|z - c| \le r$是圆盘连同它的边缘圆周；
- $|z - c| > r$是圆的外部。

对部分的限制给出半平面和带状区域。例如，$\operatorname{Re} z > 1$是竖直线$x = 1$右侧的半平面，而$-1 \le \operatorname{Im} z \le 1$是水平带状区域。在图中，边属于该区域时画成实线，不属于时画成虚线（@fig:plane-regions）。

::: figure fig:plane-regions {fig=s23-plane-regions width=0.9}
三个区域。（a）圆盘$|z - 1 - i| \le 1$，包括它的边缘。（b）以0为圆心的两个圆之间的圆环$1 \le |z| \le 2$。（c）半平面$\operatorname{Re} z > 1$；它的边界画成虚线，因为满足$\operatorname{Re} z = 1$的点不属于它。
:::

## 等距

::: example ex:plane-bisector
求满足$|z - 2| = |z - 2i|$的点$z$。

这些点到$2$和$2i$的距离相等。在几何中，它们构成从$2$到$2i$的线段的[垂直平分线]{.idx}。我们用坐标来验证。设$z = x + yi$，两边平方：
$$ (x - 2)^2 + y^2 = x^2 + (y - 2)^2. $$
展开并消去$x^2$和$y^2$：$-4x + 4 = -4y + 4$，所以$y = x$。这个集合是直线$y = x$（@fig:plane-loci（a））。它经过线段的中点$1 + i$，并与线段垂直。
:::

如果两个距离的比值不是1，则该集合是一个圆。

::: example ex:plane-apollonius
求满足$|z - 3| = 2|z|$的点$z$。

对于$z = x + yi$，两边平方：$(x - 3)^2 + y^2 = 4(x^2 + y^2)$。展开：$x^2 - 6x + 9 + y^2 = 4x^2 + 4y^2$，因此得到$3x^2 + 6x + 3y^2 = 9$和$x^2 + 2x + y^2 = 3$。配方法：
$$ (x + 1)^2 + y^2 = 4. $$
这个集合是圆$|z + 1| = 2$，中心为$-1$，半径为2（见@fig:plane-loci(b)）。验证两个点：当代入$z = 1$时，得到$|1 - 3| = 2 = 2|1|$；当代入$z = -3$时，得到$|-6| = 6 = 2|-3|$。
:::

这样的圆叫做[阿波罗尼斯圆]{.idx}。对于点 0 和 1，@exr:plane-apollonius-general表明每个不等于 1 的比值都给出一个圆。

::: figure fig:plane-loci {fig=s23-plane-loci width=0.9}
(a) 满足$|z - 2| = |z - 2i|$的点组成直线$y = x$，它是连接 2 和$2i$的线段的垂直平分线。(b) 满足$|z - 3| = 2|z|$的点组成以$-1$为圆心、半径为 2 的圆。对于标出的点$z = -1 + 2i$，两个距离分别是$\sqrt{20}$和$\sqrt{5}$。
:::

::: check chk:plane-circles
1. 给出$|z - 3 + i| = 4$和$|2z - 4| = 6$的圆心和半径。
2. 点$1 + 2i$在圆$|z - 4 - 6i| = 5$内部、圆上，还是圆外？
3. 哪些点$z$满足$|z + i| = |z - i|$？
:::
