---
title: 高斯映射
---

平面在每一点处都有相同的单位法向量。在曲面上，点移动时法向量会转动，转动的快慢衡量曲面弯曲的程度。高斯把这一转动的快慢作为理论的起点：他把每个法向量平移到原点，使其末端落在单位球面上。

## 定义

设$S$为带单位法向量场$\mathbf{N}$（@def:rsf-unit-normal-field，@def:rsf-orientable）的定向正则曲面。每个$\mathbf{N}(\mathbf{p})$都是单位向量，因此是单位球面$S^2 = \{ \mathbf{y} \in \mathbb{R}^3 : \lVert \mathbf{y} \rVert = 1 \}$上的一个点。

::: definition def:gmap-gauss-map (高斯映射)
**高斯映射**是定向曲面 $S$ 的映射 $\mathbf{N} \colon S \to S^2$，将每个点 $\mathbf{p}$ 映到其单位法向量 $\mathbf{N}(\mathbf{p})$。
:::

::: lean def:gmap-gauss-map
:::

高斯映射是光滑的。在定向与曲面一致的坐标图$\mathbf{x}$中，$\mathbf{N} \circ \mathbf{x} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$由@eq:rsf-chart-normal给出。分子是光滑的，分母是光滑且为正的。即使曲面不可定向，它在每个坐标图上仍有一个高斯映射，只是符号可能不同，而本章的所有结果都是局部的。因此我们在一个坐标图的像上讨论，取法向量$\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$，称之为坐标图法向量。在坐标图中，我们记$\mathbf{N}(u, v)$为$\mathbf{N}(\mathbf{x}(u, v))$和$\mathbf{N}_u$，$\mathbf{N}_v$为它的偏导数。

## 五个例子

1. 过点$\mathbf{p}_0$、单位法向量为$\mathbf{a}$的平面，在每一点处都有$\mathbf{N} = \mathbf{a}$。高斯映射的像是一个点。
2. 以$\mathbf{0}$为中心、半径为$r$的球面，其单位法向量为$\pm\mathbf{p}/r$。取外法向量$\mathbf{N}(\mathbf{p}) = \mathbf{p}/r$时，高斯映射是按$1/r$的缩放，映到$S^2$上。取内法向量时，高斯映射是先作这一缩放，再作对径映射。
3. 圆柱面$x^2 + y^2 = 1$的外法向量为$\mathbf{N}(x, y, z) = (x, y, 0)$。整个圆柱面映到$S^2$的赤道上，每条母线映到一个点。
4. 抛物面$z = (x^2 + y^2)/2$用坐标图$(x, y) \mapsto (x, y, (x^2 + y^2)/2)$时，有$\mathbf{x}_x \times \mathbf{x}_y = (-x, -y, 1)$。所以$\mathbf{N} = (-x, -y, 1)/\sqrt{1 + x^2 + y^2}$，其像为$S^2$中开的上半球面$z > 0$。
5. 马鞍面$z = xy$有$\mathbf{x}_x \times \mathbf{x}_y = (-y, -x, 1)$，所以$\mathbf{N} = (-y, -x, 1)/\sqrt{1 + x^2 + y^2}$。它的像仍是开的上半球面。

抛物面与双曲面具有相同的像，但它们的映射方式不同。取一个围绕原点的小闭合曲线$t \mapsto (\varepsilon\cos t, \varepsilon\sin t)$。在抛物面上，$\mathbf{N}$的前两个坐标是$(-\cos t, -\sin t)$的正倍数。这是将曲线$\pi$旋转后的结果，它顺时针绕北极运行，如同该曲线本身。而在双曲面上，它们是$(-\sin t, -\cos t)$的正倍数，其方向为逆时针。因此，抛物面的高斯映射保持了小闭合曲线的旋转方向，而双曲面则反转了这一方向。@fig:gmap-images展示了这三个像。

::: figure fig:gmap-images {fig=g3-gmap-images width=1.0}
顶部：一个带平行线和母线的圆柱面、一个抛物面和一个马鞍面，每个曲面上都有一个绕原点的小闭曲线。底部：它们的高斯像。圆柱面映到赤道上，母线映到一个点。抛物面和马鞍面的圆盘$x^2 + y^2 \le 1$都映到一个球冠，抛物面的像曲线旋转方向不变，马鞍面的像曲线旋转方向相反。
:::

## 高斯映射的微分

@def:rsf-differential的微分$d\mathbf{N}_{\mathbf{p}}$把$T_{\mathbf{p}}S$映到$S^2$在$\mathbf{N}(\mathbf{p})$处的切平面上。这个切平面是过$\mathbf{0}$且垂直于$\mathbf{N}(\mathbf{p})$的平面，也就是$T_{\mathbf{p}}S$。不用球面也能看出这一点。设$\boldsymbol{\alpha}$是$S$上的曲线，且$\boldsymbol{\alpha}(0) = \mathbf{p}$，$\boldsymbol{\alpha}'(0) = \mathbf{w}$。则对所有$t$都有$\langle \mathbf{N}(\boldsymbol{\alpha}(t)), \mathbf{N}(\boldsymbol{\alpha}(t)) \rangle = 1$，在$t = 0$处求导得到
$$ 2 \, \langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{N}(\mathbf{p}) \rangle = 0 . $$
所以$d\mathbf{N}_{\mathbf{p}}(\mathbf{w})$与$\mathbf{N}(\mathbf{p})$正交，$d\mathbf{N}_{\mathbf{p}}$是平面$T_{\mathbf{p}}S$到自身的线性映射。在坐标图中，沿坐标曲线用链式法则得到$d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_u) = \mathbf{N}_u$和$d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_v) = \mathbf{N}_v$。

在例子中，平面上$d\mathbf{N} = 0$，球面取外法向量时$d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$。在圆柱面上，$d\mathbf{N}$把竖直方向$(0, 0, 1)$映到$\mathbf{0}$，因为$\mathbf{N}$沿母线不变。它把水平单位切向量$(-y, x, 0)$映到自身，因为在平行线$t \mapsto (\cos t, \sin t, z_0)$上法向量为$(\cos t, \sin t, 0)$，其速度与点的速度相同。平面不弯曲，球面各方向弯曲相同，圆柱面只在一个方向弯曲。线性映射$d\mathbf{N}_{\mathbf{p}}$记录了这一切。

::: check chk:gmap-gauss-map
1. 求平面$z = 2x - y + 3$的高斯映射，取法向量的$z$坐标为正。
2. 在例4的抛物面上，求圆$x^2 + y^2 = 3$在高斯映射下的像。
:::
