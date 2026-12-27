---
title: 练习
---

::: exercise exr:vector-arithmetic {level=1}
设 $\mathbf{u} = (1, 2, -1)$ 和 $\mathbf{v} = (3, 0, 2)$。计算 $\mathbf{u} + \mathbf{v}$、$2\mathbf{u} - 3\mathbf{v}$、$\mathbf{u} \cdot \mathbf{v}$、$\lVert \mathbf{u} \rVert$ 和 $\lVert \mathbf{v} \rVert$。
:::

::: exercise exr:angles-given {level=1}
求每组两个向量之间的夹角。

1. $(1, 1, 0)$ 和 $(0, 1, 1)$。
2. $(1, 2)$ 和 $(-2, 1)$。
3. $(2, -1)$ 和 $(-4, 2)$。
:::

::: exercise exr:unit-vectors {level=1}
1. 求与$(3, 4, 12)$同方向的单位向量。
2. 求长度为 2 且与$(1, -2, 2)$方向相反的向量。
:::

::: exercise exr:combination-2d {level=1}
把$(5, 3)$和$(0, 7)$写成$(1, 2)$和$(3, -1)$的线性组合。把这两种组合分别画成箭头组成的路线。
:::

::: exercise exr:line-plane-equations {level=1}
1. 求出过$(2, -1, 3)$和$(4, 0, 1)$的直线的参数方程。
2. 求出过$(1, 0, 2)$且法向量为$(3, -1, 4)$的平面的法式方程。
:::

::: exercise exr:cross-compute {level=1}
计算 $(1, 2, 3) \times (4, 5, 6)$。验证结果与两个因子都正交，并求由 $(1, 2, 3)$ 和 $(4, 5, 6)$ 张成的平行四边形的面积。
:::

::: exercise exr:plane-through-points {level=2}
求过点 $(1, 0, 0)$、$(0, 1, 0)$ 和 $(1, 1, 1)$ 的平面的法式方程。点 $(2, 3, 4)$ 在这个平面上吗？
:::

::: exercise exr:distances {level=2}
1. 求点$(2, 1, 3)$到平面$x + y - z = 1$的距离。
2. 平面$x + 2y + 2z = 3$和$x + 2y + 2z = 12$具有相同的法向量。求它们之间的距离。
:::

::: exercise exr:span-a-plane {level=2}
当数$h$取什么值时，向量$(1, 2, 0)$、$(0, 1, 1)$和$(2, h, 1)$位于一个过原点的平面内？对这个$h$，把$(2, h, 1)$写成另外两个向量的线性组合。
:::

::: exercise exr:point-line-distance {level=2}
求出直线$\{\, t(1, 2) : t \in \mathbb{R} \,\}$上离$(4, 1)$最近的点，以及$(4, 1)$到这条直线的距离。画出图形。
:::

::: exercise exr:triangle-equality-case {level=2}
设$\mathbf{u}$和$\mathbf{v}$是$\mathbb{R}^n$中的向量。证明$\lVert \mathbf{u} + \mathbf{v} \rVert = \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$成立当且仅当其中一个向量是另一个向量的$c$倍，且$c \geq 0$。
:::

::: exercise exr:rhombus-diagonals {level=2}
设$\mathbf{u}$和$\mathbf{v}$为平行四边形的两边，其对角线分别为$\mathbf{u} + \mathbf{v}$和$\mathbf{u} - \mathbf{v}$。证明对角线互相垂直当且仅当$\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$，即该平行四边形为菱形。
:::

::: exercise exr:cs-discriminant {level=3 lean=true}
给出@thm:cauchy-schwarz的另一种证明。设$\mathbf{u}$和$\mathbf{v}$是$\mathbb{R}^n$中的向量，且$\mathbf{v} \neq \mathbf{0}$。考虑实数$t$的函数$f(t) = \lVert \mathbf{u} + t\mathbf{v} \rVert^2$。把$f(t)$写成关于$t$的二次式，并利用对每个$t$都有$f(t) \geq 0$这一事实。
:::

::: exercise exr:parallelogram-norms {level=3}
1. 证明对所有$\mathbf{u} \cdot \mathbf{v} = \tfrac14 \left( \lVert \mathbf{u} + \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 \right)$、$\mathbf{u}$、$\mathbf{v}$在$\mathbb{R}^n$中成立。因此长度决定了点积。
2. 函数$N_1(x, y) = |x| + |y|$和$N_\infty(x, y) = \max(|x|, |y|)$也给出了$\mathbb{R}^2$中向量大小的一种度量。证明它们都不满足@prop:parallelogram-law中的平行四边形法则。
3. 设$N$是从$\mathbb{R}^2$到非负数$\geq 0$的函数，且对所有$\mathbf{u}$、$\mathbf{v}$都满足$N(\mathbf{u} + \mathbf{v})^2 + N(\mathbf{u} - \mathbf{v})^2 = 2N(\mathbf{u})^2 + 2N(\mathbf{v})^2$。定义$\langle \mathbf{u}, \mathbf{v} \rangle = \tfrac14 \left( N(\mathbf{u} + \mathbf{v})^2 - N(\mathbf{u} - \mathbf{v})^2 \right)$。证明$N(\mathbf{0}) = 0$，证明$\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$，证明$\langle \mathbf{u}, \mathbf{u} \rangle = N(\mathbf{u})^2$，以及证明$\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle + \langle \mathbf{u} - \mathbf{w}, \mathbf{v} \rangle = 2\langle \mathbf{u}, \mathbf{v} \rangle$。
:::

::: exercise exr:lagrange-cs {level=3}
利用拉格朗日恒等式，即@prop:cross-orthogonal的第2部分，给出$\mathbb{R}^3$中向量的@thm:cauchy-schwarz的另一种证明，并说明等号成立的情况。
:::

::: exercise exr:double-cross {level=3}
设$\mathbf{u}$、$\mathbf{v}$、$\mathbf{w}$为$\mathbb{R}^3$中的向量。

1. 证明 $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$。
2. 推导出 $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0}$。
3. 用第 1 部分解释@sec:cross-product中不满足结合律的例子。
:::

::: exercise exr:cube-diagonals {level=4 source=hefferon2020}
立方体$[-1, 1]^n$在$\mathbb{R}^n$中有$2^n$个顶点，这些顶点的坐标分量全为$1$或$-1$。一条体对角线连接一个顶点$\mathbf{c}$到其相对的顶点$-\mathbf{c}$。

1. 求两条主对角线之间所形成的角，作为$n$的函数。
2. 证明两条体对角线可以互相垂直当且仅当$n$是偶数。
3. 求当$n$增大时，两条体对角线之间最小的非零夹角的极限，以及一条体对角线与一条棱之间夹角的极限。
:::

::: exercise exr:heron {level=4 source=heath1921}
一个三角形的三边长分别为$a$、$b$、$c$，面积为$A$。把一个顶点放在原点，另两个顶点放在$\mathbb{R}^3$中的$\mathbf{u}$和$\mathbf{v}$处，其中$\lVert \mathbf{u} \rVert = a$、$\lVert \mathbf{v} \rVert = b$和$\lVert \mathbf{u} - \mathbf{v} \rVert = c$。利用@prop:cross-orthogonal证明海伦公式
$$ 16A^2 = (a + b + c)(-a + b + c)(a - b + c)(a + b - c) . $$
:::

## 说一说

- 向朋友解释：为什么向量$(1, 2)$和$(2, 4)$不能到达平面上的每一个点，而$(1, 2)$和$(2, 3)$可以。画图说明，不用公式。
- 和同伴讨论：在$\mathbb{R}^{100}$中画不出角。为什么两个向量之间的夹角在那里仍然有意义？这需要本章的哪条定理？
- 用你自己的话，把点积当成“长度乘投影”，讲给别人听。然后请他们用一个价格表计算两份购物清单的点积，并聊一聊这个数表示什么。
- 一个小项目：编写一个程序，读入两列长度相同的数，输出它们的点积、长度和夹角。用它处理一张你关心的表格中的两行，比如两周每天的步数或成绩，并把结果展示给别人。
