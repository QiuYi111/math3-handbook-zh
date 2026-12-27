---
title: 梯度与切平面
---

对于取值在 $\mathbb{R}$ 中的函数 $f \colon U \to \mathbb{R}$，其雅可比矩阵是一行 $n$ 个数。通常更宜将这一行视为一个 $\mathbb{R}^n$ 向量，因为这样导数就变成了点积，而点积的几何性质来自 A1。

## 梯度

::: definition def:gradient (梯度)
设$f \colon U \to \mathbb{R}$在$\mathbf{a} \in U$处的所有偏导数均存在。函数$f$在$\mathbf{a}$处的**梯度**是向量
$$ \nabla f(\mathbf{a}) = \big( \partial_1 f(\mathbf{a}), \dots, \partial_n f(\mathbf{a}) \big) \in \mathbb{R}^n . $$ {#eq:tot-gradient}
:::

::: lean def:gradient
:::

符号$\nabla$读作“ nabla ”或“ del ”。当$f$在$\mathbf{a}$可微时，@thm:jacobian-represents-derivative给出$Df(\mathbf{a})\mathbf{h} = \nabla f(\mathbf{a}) \cdot \mathbf{h}$，且@eq:tot-remainder变为
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \lVert \mathbf{h} \rVert \, \varepsilon(\mathbf{h}) , \qquad \varepsilon(\mathbf{h}) \to 0 . $$

::: proposition prop:directional-from-gradient (用梯度表示方向导数)
设$f \colon U \to \mathbb{R}$在$\mathbf{a}$处可微。那么对每个$\mathbf{u} \in \mathbb{R}^n$
$$ D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \sum_{i=1}^n \partial_i f(\mathbf{a}) \, u_i . $$ {#eq:tot-directional-gradient}
:::

::: proof
由@prop:tot-directional-linear和@thm:jacobian-represents-derivative得$D_{\mathbf{u}} f(\mathbf{a}) = Df(\mathbf{a})\mathbf{u} = J_f(\mathbf{a})\mathbf{u}$。行$J_f(\mathbf{a})$与列$\mathbf{u}$的乘积就是右边的和。
:::

::: lean prop:directional-from-gradient
:::

对于@ex:tot-directional-example的$f(x, y) = xy^2$，梯度为$(y^2, 2xy)$，在$(1, 2)$处为$(4, 4)$。该函数是多项式，因此由@thm:c1-implies-differentiable可知它可微。再有@eq:tot-directional-gradient给出$D_{\mathbf{u}} f(1, 2) = 4 \cdot \tfrac{3}{5} + 4 \cdot \tfrac{4}{5} = \tfrac{28}{5}$，这正是我们用定义算出的值。该命题需要$f$的可微性。对于@ex:tot-all-directions的函数$g$，在原点处的梯度为$(0, 0)$，而$D_{(1, 1)} g(0, 0) = 1$。

## 最陡上升方向

::: theorem thm:gradient-steepest (梯度指向坡上方向。)
设$f \colon U \to \mathbb{R}$在$\mathbf{a}$处可导，且$\nabla f(\mathbf{a}) \ne \mathbf{0}$，定义$\mathbf{w} = \nabla f(\mathbf{a}) / \lVert \nabla f(\mathbf{a}) \rVert$。对每个单位向量$\mathbf{u}$，
$$ -\lVert \nabla f(\mathbf{a}) \rVert \le D_{\mathbf{u}} f(\mathbf{a}) \le \lVert \nabla f(\mathbf{a}) \rVert . $$
上界仅在$\mathbf{u} = \mathbf{w}$时取等，下界仅在$\mathbf{u} = -\mathbf{w}$时取等。此外，$D_{\mathbf{u}} f(\mathbf{a}) = 0$当且仅当$\mathbf{u}$与$\nabla f(\mathbf{a})$正交。
:::

::: proof
由@prop:directional-from-gradient，$D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \lVert \nabla f(\mathbf{a}) \rVert \, (\mathbf{w} \cdot \mathbf{u})$。对于单位向量$\mathbf{u}$和$\mathbf{w}$，
$$ \lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w} , \qquad \lVert \mathbf{u} + \mathbf{w} \rVert^2 = 2 + 2\,\mathbf{u} \cdot \mathbf{w} . $$
左边两式都不小于0，所以$-1 \le \mathbf{u} \cdot \mathbf{w} \le 1$。右边的等号仅在$\mathbf{u} - \mathbf{w} = \mathbf{0}$时成立，左边的等号仅在$\mathbf{u} + \mathbf{w} = \mathbf{0}$时成立。最后一条结论成立，是因为$\lVert \nabla f(\mathbf{a}) \rVert \ne 0$。
:::

::: lean thm:gradient-steepest
:::

梯度指向$f$增长最快的方向，其长度就是这个最大增长速率。函数在相反方向上下降最快，在梯度方向上一阶变化为零。一位想快速登高的山中行者会沿着梯度行走。一位希望保持高度的行者则会垂直于梯度行走。@fig:tot-steepest-ascent展示了多个方向上的变化率$D_{\mathbf{u}} f(\mathbf{a})$。

::: figure fig:tot-steepest-ascent {fig=n2-steepest-ascent width=0.6}
函数$f(x, y) = x^2 + 2y^2$在$\mathbf{a} = (1, 0.5)$处，具有$\nabla f(\mathbf{a}) = (2, 2)$，其通过$\mathbf{a}$的等值线。从$\mathbf{a}$出发，有一条长度为$D_{\mathbf{u}} f(\mathbf{a})$的箭头，方向为$\mathbf{u}$，对应15个单位向量$\mathbf{u}$，满足$D_{\mathbf{u}} f(\mathbf{a}) > 0$。最长的箭头是梯度。这些箭头的末端位于虚线圆上，该圆的直径从$\mathbf{a}$到$\mathbf{a} + \nabla f(\mathbf{a})$，因为$\nabla f(\mathbf{a}) \cdot \mathbf{u}$是梯度在$\mathbf{u}$上的投影的长度。
:::

## 梯度与等值线

二元函数的等值集$\{f = c\}$是一条曲线，就像地形图上的等高线。设$\boldsymbol{\gamma}$是等值集里的一条曲线，且$\boldsymbol{\gamma}(0) = \mathbf{a}$。那么对每个$t$都有$f(\boldsymbol{\gamma}(t)) = c$，所以$f$沿$\boldsymbol{\gamma}$的变化率为零。第五章的链式法则把它化为
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 , $$
而@exr:tot-gradient-level现在就证明了它。因此梯度与等值集正交：它与等值集中每条曲线的切向量都正交。@fig:tot-gradient-field对一整族等值曲线展示了这一点。

::: figure fig:tot-gradient-field {fig=n2-gradient-field width=0.75}
等高线$x^2 + 2y^2 = c$对应$c = 0.25, 0.5, 1, 1.5, 2$，梯度$\nabla f = (2x, 4y)$在网格点处绘制，并放大0.12倍。每条箭头垂直穿过等高线，指向数值更大的方向。箭头越长，表示等高线越密集。
:::

## 切平面

在N1中，函数$f$的图像在$a$处的切线，是线性近似$x \mapsto f(a) + f'(a)(x - a)$的图像。对于二元函数，它的图像是$\mathbb{R}^3$中的一个曲面，而它的线性近似则以一个平面为图像。

::: definition def:tangent-plane (切平面)
设$f \colon U \to \mathbb{R}$，其中$U \subseteq \mathbb{R}^2$，且函数在$(a, b)$处可微。图像$z = f(x, y)$在点$(a, b, f(a, b))$处的**切平面**是平面
$$ z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b) . $$ {#eq:tot-tangent-plane}
:::

::: lean def:tangent-plane
:::

平面包含图中的点 $(a, b, f(a, b))$，且具有法向量 $(f_x(a, b), \, f_y(a, b), \, -1)$。该平面包含 @fig:tot-partial-slices 所对应的两条截线的切线，因为其在 $x$ 和 $y$ 方向上的斜率分别为 $f_x$ 和 $f_y$。更一般地，其在每个方向 $\mathbf{u}$ 上的斜率均为 $D_{\mathbf{u}} f(a, b)$，依据 @prop:directional-from-gradient。根据 @def:total-derivative，图象到该平面的竖直距离相对于距离 $\lVert (x - a, y - b) \rVert$ 来说非常小。根据 @thm:total-derivative-unique，不存在其他通过该点的平面具有这一性质。@fig:tot-tangent-plane 展示了一个切平面。

对于$f \colon U \to \mathbb{R}$与$U \subseteq \mathbb{R}^n$，$\mathbf{x} \mapsto f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot (\mathbf{x} - \mathbf{a})$的图形是$\mathbb{R}^{n+1}$中的一个超平面，按照@def:hyperplane的意义而言。它是$f$图形的切超平面。

::: example ex:tot-tangent-plane-sphere (球面的切平面)
设$f(x, y) = \sqrt{9 - x^2 - y^2}$在开圆盘$x^2 + y^2 < 9$上。其图形是围绕原点、半径为3的球的上半部分。在$(1, 2)$处得到$f = 2$，$f_x = -x/f = -1/2$和$f_y = -y/f = -1$。切平面是
$$ z = 2 - \tfrac{1}{2}(x - 1) - (y - 2) , \qquad \text{or} \qquad x + 2y + 2z = 9 . $$
它的法向量$(1, 2, 2)$指向点$(1, 2, 2)$处的半径方向。因此，球面的切平面与半径垂直，如同初等几何中所述。
:::

::: check chk:tot-gradient
设$f(x, y) = x^2 + 2y^2$。在点$(1, 0.5)$处求最陡上升方向和最大变化率。再求函数$f$的图像在点$(1, 0.5)$正上方的切平面。
:::
