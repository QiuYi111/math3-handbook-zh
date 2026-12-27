---
title: 练习
---

::: exercise exr:dot-compute {level=1}
计算点积。

(a) $(2, 3) \cdot (4, -1)$ (b) $(-1, 5) \cdot (5, 1)$ (c) $(0, 7) \cdot (3, -2)$ (d) $(3, 4) \cdot (3, 4)$
:::

::: exercise exr:dot-number-or-vector {level=1}
设 $\mathbf{u} = (1, 2)$、$\mathbf{v} = (3, -1)$ 和 $\mathbf{w} = (2, 2)$。对于每一个表达式，说明它是数值、向量还是无意义的。计算那些有意义的表达式。

(a) $\mathbf{u} \cdot \mathbf{v}$ (b) $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ (c) $\mathbf{u} \cdot (\mathbf{v} \cdot \mathbf{w})$ (d) $\mathbf{u} \cdot \mathbf{v} + \mathbf{w}$ (e) $(\mathbf{u} + \mathbf{v}) \cdot \mathbf{w}$ (f) $\lVert \mathbf{u} \rVert\,\mathbf{v}$

本写了$\mathbf{u} \cdot \mathbf{v} = (3, -2)$。用一句话向本解释错误。
:::

::: exercise exr:dot-angles {level=1}
求两个向量之间的夹角。

(a) $(1, 0)$ 和 $(1, 1)$ (b) $(1, \sqrt{3})$ 和 $(-1, \sqrt{3})$ (c) $(2, -1)$ 和 $(-4, 2)$
:::

::: exercise exr:dot-perpendicular-k {level=1}
(a) 求$k$，使得$(k, 3)$与$(2, -4)$互相垂直。

(b) 求所有 $k$，使得 $(k, 2)$ 与 $(k, -8)$ 垂直。
:::

::: exercise exr:dot-projection-basic {level=1}
设 $\mathbf{u} = (5, 1)$。求 $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ 对于 $\mathbf{v} = (1, 0)$、对于 $\mathbf{v} = (0, 1)$ 和 对于 $\mathbf{v} = (1, 1)$。画出三个投影。
:::

::: exercise exr:dot-expand-rules {level=2}
设 $\lVert \mathbf{u} \rVert = 3$、$\lVert \mathbf{v} \rVert = 2$ 和 $\mathbf{u} \cdot \mathbf{v} = -1$。计算

(a) $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$; (b) $\lVert \mathbf{u} + \mathbf{v} \rVert$; (c) $(2\mathbf{u} - \mathbf{v}) \cdot (\mathbf{u} + 3\mathbf{v})$.

为(c)中的每一步给出@prop:dot-rules的规则。
:::

::: exercise exr:dot-triangle-angles {level=2}
求顶点为$A = (0, 0)$、$B = (4, 0)$和$C = (1, 3)$的三角形的三个角，精确到0.1°。检验它们相加是否为$180^\circ$。
:::

::: exercise exr:dot-rhombus {level=2}
菱形有四条相等的边。设从一个顶点出发的两条边为$\mathbf{u}$和$\mathbf{v}$，且满足$\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$。证明其对角线互相垂直。
:::

::: exercise exr:dot-sled-work {level=2}
用绳子以与地面成$25^\circ$的角拉着雪橇，在平坦的雪地上前进40 m，拉力为60 N。求功：先用$\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$计算，再用分量计算。两个结果必须一致。
:::

::: exercise exr:dot-unit-perpendicular {level=2}
求两个与$(3, 4)$垂直的单位向量。
:::

::: exercise exr:dot-split {level=2}
将$\mathbf{u} = (1, 7)$写成$\mathbf{p} + \mathbf{q}$，其中$\mathbf{p}$平行于$\mathbf{v} = (1, 2)$，且$\mathbf{q}$垂直于$\mathbf{v}$。验证这两个条件。
:::

::: exercise exr:dot-same-product {level=2}
设 $\mathbf{u} = (1, 1)$。

（a）找出两个不同的向量 $\mathbf{v}$ 和 $\mathbf{w}$，满足 $\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w} = 4$。

(b) 描述所有满足$\mathbf{u} \cdot \mathbf{x} = 4$的向量$\mathbf{x} = (x, y)$：它们从$O$出发的箭头终点在哪里？
:::

::: exercise exr:dot-median-length {level=3}
在三角形$ABC$中，设$M$为$BC$的中点，设$a = BC$、$b = CA$和$c = AB$。使用@ex:dot-diagonals证明
$$ AM^2 = \frac{2b^2 + 2c^2 - a^2}{4}. $$
求中线$AM$的长度，当$a = 6$、$b = 5$和$c = 7$已知时。
:::

::: exercise exr:dot-sum-of-squares {level=3}
将@rem:dot-bound应用于$\mathbf{u} = (a, b)$和$\mathbf{v} = (1, 1)$，证明对所有数$a$和$b$成立$(a + b)^2 \le 2(a^2 + b^2)$。等号在什么情况下成立？
:::

::: exercise exr:dot-bisector {level=3}
设$\mathbf{u}$和$\mathbf{v}$是不等于$\mathbf{0}$且不平行的向量，设$\mathbf{w} = \lVert \mathbf{v} \rVert\,\mathbf{u} + \lVert \mathbf{u} \rVert\,\mathbf{v}$。证明$\mathbf{w}$与$\mathbf{u}$的夹角等于$\mathbf{w}$与$\mathbf{v}$的夹角。因此，$\mathbf{w}$指向$\mathbf{u}$与$\mathbf{v}$夹角的平分线方向。
:::

::: exercise exr:dot-square-midpoints {level=3}
设$ABCD$为一个正方形，设$M$为$BC$的中点，设$N$为$CD$的中点。证明线段$AM$与线段$BN$互相垂直。
:::

::: exercise exr:dot-triangle-inequality {level=3}
利用@eq:dot-square-sum和@rem:dot-bound，证明对所有向量$\mathbf{u}$和$\mathbf{v}$有$\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$。并与第1章的@pit:sum-of-lengths比较。
:::

::: exercise exr:dot-altitudes {level=4 source=coxeter1967}
三角形的三条高线分别是经过一个顶点且垂直于对边的三条直线。用点积证明：每个三角形的三条高线交于一点。
:::

## 谈谈它

1. 有些书先用$\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$来定义点积，再证明与分量有关的公式。本章的顺序与此相反。讨论两种顺序下各自必须证明什么，以及哪种定义对十个分量的向量也适用。
2. 向朋友解释：一个向量与自己的点积为什么不会是负数，而两个不同向量的点积却可能是负数。
3. 朋友说：“如果$\mathbf{u} \cdot \mathbf{v} = 0$，那么$\mathbf{u} = \mathbf{0}$或$\mathbf{v} = \mathbf{0}$，就像数一样。”找一个反例，并一起确定正确的说法。
4. 项目：把一根绳子系在玩具车上，用弹簧秤以不同角度、沿相同距离拉车。记录弹簧秤的读数和拉力与地面的夹角，比较不同角度下的乘积$\lVert \mathbf{F} \rVert \cos\theta$。
