---
title: 曲面与曲面积分
---

空间中的曲线是区间在映射$\boldsymbol{\gamma}(t)$下的像。曲面是平面区域在含两个参数的映射$\mathbf{r}(u, v)$下的像。半径为$a$的球面是矩形$[0, \pi] \times [0, 2\pi]$在球坐标下的像，柱面是矩形在柱坐标下的像。函数$f(x, y)$的图像是其定义域在$(x, y) \mapsto (x, y, f(x, y))$下的像。

在第三章中，我们计算曲线的长度为$\int \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$：速度将区间的一个小段$dt$拉伸成曲线的一个小段$\lVert \boldsymbol{\gamma}' \rVert \, dt$。对于曲面而言，两个偏导数$\mathbf{r}_u$和$\mathbf{r}_v$起着速度的作用。定义域中的一个小矩形$du \, dv$变成曲面上的一个弯曲部分，它接近于由$\mathbf{r}_u \, du$和$\mathbf{r}_v \, dv$构成的平行四边形，如@fig:surf-area-element所示。根据A1，该平行四边形的面积是叉积$\mathbf{r}_u \times \mathbf{r}_v$的长度。因此，曲面的面积是
$$ \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv . $$

::: figure fig:surf-area-element {fig=n2-surface-area-element width=0.95}
面积元。左侧是参数域中边长为$\Delta u$和$\Delta v$的一个小矩形。右侧是该小矩形在曲面上的像，是一个有角点$\mathbf{r}(u_0, v_0)$的弯曲部分，以及在切平面内的由$\Delta u \, \mathbf{r}_u$和$\Delta v \, \mathbf{r}_v$构成的平行四边形。该平行四边形的面积是$\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, \Delta u \, \Delta v$。
:::

叉积$\mathbf{r}_u \times \mathbf{r}_v$也垂直于曲面，它的方向为曲面选定一侧。用它定义向量场通过曲面的通量：单位时间内穿过曲面的流体量。通量需要选定一侧，我们看到有些曲面，如莫比乌斯带，无法连续地选定一侧。最后我们证明，面积和通量只依赖于曲面及其选定的一侧，与参数化无关。

本章为第15章作准备。斯托克斯定理将穿过曲面的旋度通量化为沿曲面边界的线积分。高斯定理将穿过闭曲面的通量化为内部立体的三重积分。

## 目标

学完本章后，你可以：

- 参数化函数图像、球面、柱面、锥面、环面以及旋转曲面，并判断参数化是否为正则的；
- 计算参数曲面的法向量$\mathbf{r}_u \times \mathbf{r}_v$和切平面；
- 计算曲面的面积，并解释为什么内接多面体的面积不能用来定义曲面面积；
- 计算函数的曲面积分，例如薄壳的质量和质心；
- 给曲面定向，计算向量场通过曲面的通量，并解释为什么莫比乌斯带不能定向；
- 证明面积和通量与参数化无关。

## 预备知识

从A1部分，你需要掌握叉积、叉积长度作为平行四边形的面积，以及混合积（@def:cross-product、@prop:cross-rules、@prop:cross-orthogonal、@prop:triple-product）。从第3章，你需要掌握参数曲线及其长度（@def:parametrized-curve、@thm:arc-length-integral）。从第4章和第5章，你需要掌握偏导数、$C^1$类函数、函数图像的切平面、链式法则以及球坐标（@def:partial-derivative、@def:class-c1-rn、@def:tangent-plane、@thm:chain-rule-rn、@def:spherical-map）。

从第10章你需要区域上的积分（@def:integral-over-region，@thm:fubini-region）。从第11章你需要变量替换定理和极坐标（@def:diffeomorphism，@thm:change-of-variables，@thm:polar-integral）。从第12章你需要向量场（@def:vector-field）。
