---
title: 紧致曲面
---

环面在某些点处有$K > 0$，在某些点处有$K < 0$，球面处处有$K > 0$。柱面有$K = 0$，双曲面在中心附近有$K < 0$，但两者都不是紧致的。本节说明，紧致曲面在$\mathbb{R}^3$中总存在一个点，使得$K > 0$成立。

## 最远的点

::: theorem thm:gcv-compact-elliptic (一个紧致曲面有一个椭圆点)
设$S$为一个紧致的正则曲面，$\mathbf{p}_0$是$S$上离原点最远的点，距离为$r > 0$。则$K(\mathbf{p}_0) \ge 1/r^2$。特别地，$S$上存在一点使得$K > 0$成立。
:::

::: proof
函数$f(\mathbf{q}) = \lVert \mathbf{q} \rVert^2$在紧集$S$上连续，因此在某点$\mathbf{p}_0$（@thm:extreme-value-rn）取得最大值$r^2$。表面还有不同于$\mathbf{0}$的点，所以$r > 0$。

设$\boldsymbol{\alpha}$是$S$上的一条曲线，以单位速度参数化，且$\boldsymbol{\alpha}(0) = \mathbf{p}_0$，并设$g(t) = \lVert \boldsymbol{\alpha}(t) \rVert^2$。则$g$在$0$处取得局部最大值。因此$g'(0) = 2\langle \boldsymbol{\alpha}'(0), \mathbf{p}_0 \rangle = 0$，且$\mathbf{p}_0$垂直于$\mathbf{p}_0$处的每个切向量。在$\mathbf{p}_0$附近选取单位法向量，使$\mathbf{N}(\mathbf{p}_0) = \mathbf{p}_0/r$。此外
$$ g''(0) = 2\big( \lVert \boldsymbol{\alpha}'(0) \rVert^2 + \langle \boldsymbol{\alpha}''(0), \mathbf{p}_0 \rangle \big) = 2\big( 1 + r\,k_n \big) \le 0 , $$
其中$k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}_0) \rangle$是$\boldsymbol{\alpha}$（@def:gmap-normal-curvature）的法曲率。因此$k_n \le -1/r$。$\mathbf{p}_0$处的每个单位切向量都是这样一条曲线的切向量，所以$k_1 \le -1/r$和$k_2 \le -1/r$。从而$K(\mathbf{p}_0) = k_1k_2 \ge 1/r^2$。
:::

半径为$r$的球体以原点为中心，包含$S$，且在$\mathbf{p}_0$处与之相切。在$\mathbf{p}_0$附近，该曲面位于此球体内，因此在各个方向上都至少像这个球体一样弯曲。@fig:gcv-compact展示了一个带有凸起的曲面，其最远点以及对应的球体。

::: figure fig:gcv-compact {fig=g3-gcv-compact width=1.0}
左图：一个闭合曲面，即带光滑凸起的单位球面，以及包含它的、以原点为球心、半径为$r = 1.4$的球面；后者由它的两个截圆画出。二者在最远点$\mathbf{p}_0$处相切。右图：由过原点、$\mathbf{p}_0$和竖直轴的平面截得的截面。在$\mathbf{p}_0$附近，该截面位于半径为$r$的圆内。
:::

该证明只用到曲面的曲线在$S$上的二阶导数。因此，该定理对每个$C^2$类紧致曲面都成立；其中形状算子和$K$的定义与光滑曲面的情形相同。

## 两个推论

::: corollary cor:gcv-no-compact-nonpositive (紧致曲面上不可能处处有 K ≤ 0)
在$\mathbb{R}^3$中不存在处处具有$K \le 0$的紧致正则曲面。特别地，没有紧致曲面处处具有$K = 0$。
:::

因此，一个处处有$K = 0$的平坦环面不能是$\mathbb{R}^3$中的光滑曲面。第七章说明，把对边粘合的正方形，其第一基本形式满足$K = 0$；第十二章将再次讨论如何把它嵌入。

::: corollary cor:gcv-no-compact-minimal (紧致曲面上不可能处处有 H = 0)
在$\mathbb{R}^3$中不存在处处具有$H = 0$的紧致正则曲面。
:::

::: proof
在@thm:gcv-compact-elliptic的证明中，$k_1 \le -1/r$和$k_2 \le -1/r$在$\mathbf{p}_0$处成立。所以$H(\mathbf{p}_0) \le -1/r$；取另一侧法向量时$H(\mathbf{p}_0) \ge 1/r$。两种情形下都有$H(\mathbf{p}_0) \ne 0$。
:::

所有点处具有$H = 0$的曲面是第11章的最小曲面。由 wires 张成的肥皂膜是一个实例。推论说明：肥皂膜需要其边界线；它无法闭合成一个无边界的紧致曲面。

::: check chk:gcv-compact
1. 设$a > b > c > 0$。求椭球面$x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$上离原点最远的点，并利用@thm:gcv-compact-elliptic求出该点处$K$的上界。将该上界与公式$K = a^2/(b^2c^2)$在该点给出的值比较。
2. 求@eq:gmap-torus中环面的最远点，并用@eq:gcv-torus检验@thm:gcv-compact-elliptic的界。
:::
