---
title: 练习
---

::: exercise exr:rsf-ellipsoid {level=1}
设$a, b, c > 0$，设$E$为椭球体$x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$。

1. 设$\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$在@eq:rsf-spherical的集合$U$上。证明$\mathbf{x}_u \times \mathbf{x}_v = \cos v\,(bc\cos v\cos u, \ ac\cos v\sin u, \ ab\sin v)$，且它在$U$上不是$\mathbf{0}$。
2. 设 $L(x, y, z) = (ax, by, cz)$。证明 $L \circ \mathbf{y}$是 $E$关于 $\mathbf{y}$的坐标图，对 $S^2$的每一个坐标图成立。找出两个覆盖 $E$的坐标图。
:::

::: exercise exr:rsf-graph-tangent {level=1}
猴鞍面是函数$f(x, y) = x^3 - 3xy^2$的图像。求点$(1, 1, -2)$处的切平面及两个单位法向量，以及原点处的切平面。
:::

::: exercise exr:rsf-level-normal {level=1}
设$A > R > 0$，设$T$为带有图表$\mathbf{x}(u, v) = \big( (A + R\cos v)\cos u, \ (A + R\cos v)\sin u, \ R\sin v \big)$的@sec:rsf-gallery的环面。它是$F = R^2$的水平集$F = \big( \sqrt{x^2 + y^2} - A \big)^2 + z^2$。

1. 证明在点 $\mathbf{x}(u, v)$处的 $\nabla F = 2R\,(\cos v\cos u, \ \cos v\sin u, \ \sin v)$。
2. 证明 $\mathbf{x}_u \times \mathbf{x}_v = R(A + R\cos v)\,\nabla F / \lVert \nabla F \rVert$。因此，图表的法线与 @prop:rsf-level-orientable 的法线相等。
:::

::: exercise exr:rsf-cylinder {level=2}
设$C$为圆柱体$x^2 + y^2 = 1$，在$(0, 2\pi) \times \mathbb{R}$上定义映射$\mathbf{x}(u, v) = (\cos u, \sin u, v)$，在$(-\pi, \pi) \times \mathbb{R}$上定义映射$\mathbf{y}(\bar u, \bar v) = (\cos\bar u, \sin\bar u, \bar v)$。

1. 证明$\mathbf{x}$和$\mathbf{y}$是坐标图，并且它们覆盖$C$。
2. 求参数变换。其定义域分为两部分。证明其雅可比行列式在两部分上均为$1$。
3. 求$\mathbf{x}$的法线，与@prop:rsf-level-orientable的法线进行比较。
:::

::: exercise exr:rsf-cone-tangent {level=2}
设$\mathbf{a}$为一点，$\mathbf{w}$为一条光滑曲线，在区间$I$上$\mathbf{w} \times \mathbf{w}' \ne \mathbf{0}$成立。设$\mathbf{x}(t, v) = \mathbf{a} + v\,\mathbf{w}(t)$对$t \in I$成立，且$v > 0$成立。

1. 证明$\mathbf{x}$是正则的，且其在$\mathbf{x}(t, v)$处的切平面与$v$无关。
2. 证明仿射切平面$\mathbf{p} + T_{\mathbf{p}}S$包含顶点$\mathbf{a}$。
3. 检验锥体$x^2 + y^2 = z^2$、$z > 0$的两个事实，使用@cor:rsf-level-tangent。
:::

::: exercise exr:rsf-saddle-ruled {level=2}
设$S$为表面$z = xy$。

1. 设 $\mathbf{p} = (a, b, ab)$。求所有方向 $\mathbf{d}$，使得直线 $\mathbf{p} + s\mathbf{d}$位于 $S$内。证明存在两个这样的方向，因此 $S$是双直纹面。
2. 将$S$表示为一个单叶双曲面@eq:rsf-ruled，有两种方法，并验证@eq:rsf-ruled-normal。
:::

::: exercise exr:rsf-helix-tube {level=2}
设$a > 0$，$b \in \mathbb{R}$，且设$\boldsymbol{\beta}$为螺旋线$(a\cos t, a\sin t, bt)$。求其曲率与挠率。对于哪些半径$r$，关于$\boldsymbol{\beta}$的管面映射@eq:rsf-tube在每一点处是正则的？与$b = 0$情形下的环面比较。
:::

::: exercise exr:rsf-torus-height {level=2}
设$h(x, y, z) = x$定义在@exr:rsf-level-normal的环面$T$上。

1. 在表中填写$h$，并找出$dh_{\mathbf{p}} = 0$的点。
2. 证明这些是法线为$\pm\mathbf{e}_1$的点，并求出这些点处的$h$值。其中哪些是$h$的最大值和最小值？
:::

::: exercise exr:rsf-stereo-diffeo {level=2}
设$P$为平面$z = 0$，一个正则曲面。

1. 证明$\pi_{\mathbf{n}}$是@eq:rsf-stereo从$S^2 \setminus \{\mathbf{n}\}$到$P$的微分同胚。
2. 设 $\mathbf{s} = (0, 0, -1)$。证明 $d(\pi_{\mathbf{n}})_{\mathbf{s}}(\mathbf{w}) = \frac12\mathbf{w}$ 对于 $\mathbf{w} \in T_{\mathbf{s}}S^2$，并与 @eq:rsf-stereo-metric 比较。
:::

::: exercise exr:rsf-enneper {level=2 compute=true}
设$\mathbf{x}$为恩奈珀曲面@eq:rsf-enneper。

1. 证明$\mathbf{x}_u \cdot \mathbf{x}_v = 0$和$\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = 1 + u^2 + v^2$。因此面积元为$(1 + u^2 + v^2)^2$。
2. 证明当$u^2 = 3(1 + v^2)$时，有$\mathbf{x}(u, v) = \mathbf{x}(-u, v)$。因此，在半径大于$\sqrt3$的圆盘上，$\mathbf{x}$不是单射。
3. 使用`MinSeparation`，取$80 \times 80$网格，并分别在$s = 1.5, 1.6, 1.7, 1.75, 2$的每个方格$[-s, s]^2$上计算$\delta = 0.5$。数值落在何处？为什么在那里？
:::

::: exercise exr:rsf-lean {level=2 lean=true}
兰兰的立体投影坐标图@eq:rsf-stereo-inverse映入$S^2$，而直纹面$(\cos t - w\sin t, \ \sin t + w\cos t, \ w)$位于双曲面$x^2 + y^2 - z^2 = 1$上。请完成这两个命题的证明。策略`field_simp`可以消去不等于$0$的分母。

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  sorry
```

@prop:rsf-hyperboloid-ruled中哪一条直母线是固定$t$时得到的那条直线？
:::

::: lean exr:rsf-lean
:::

::: exercise exr:rsf-two-orientations {level=3}
设$S$是一个道路连通的可定向曲面，具有单位法向量场$\mathbf{N}$。

1. 证明每个单位法向量场在$S$上都是$\mathbf{N}$或$-\mathbf{N}$。因此$S$恰好有两种定向。
2. 去掉赤道后的球面上有多少个单位法向量场？
:::

::: exercise exr:rsf-abs-not-regular {level=3}
证明集合$S = \{ z = \lvert x \rvert \}$不是正则曲面。利用@prop:rsf-local-graph，检验三个坐标平面在原点处的情形。
:::

::: exercise exr:rsf-compact-normals {level=3}
设$S$是紧致正则曲面，$\mathbf{w}$是单位向量。证明在$\mathbf{p} \cdot \mathbf{w}$取得最大值的点$\mathbf{p}$处，有$T_{\mathbf{p}}S = \mathbf{w}^\perp$。由此可知，每个单位向量都是$S$在某一点的法向量。
:::

::: exercise exr:rsf-mobius-surface {level=3}
设$M$及映射$\mathbf{r}$、$\mathbf{x}$和$\mathbf{y}$如@sec:rsf-orientation所述。

1. 证明$\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \ge 2 + v\cos\frac{u}{2} \ge \frac32$。
2. 证明$\mathbf{x}$是单射，其像在$M$中是开集，且其逆映射连续。用$x$、$y$、$z$和$u$表示$v$，并求出这个表达式。
3. 由此可知，$M$是正则曲面。
:::

::: exercise exr:rsf-gauss-tangent {level=4 source=gauss1827}
阅读高斯 *Disquisitiones generales circa superficies curvas*（《关于曲面的一般论述》）第3条和第4条[@gauss1827]。高斯用三种方式定义曲面。请把每种方式与本章的一个结果对应起来，比较他关于法线的公式与我们的公式。他为什么把第三种方式称为前两种方式的特例？他在第3条中排除了哪些点？@prop:rsf-cone如何处理其中一个点？
:::

::: exercise exr:rsf-gauss-orientation {level=4 source=gauss1827}
阅读同一篇论文的第2条（VII）、第5条和第6条的末尾[@gauss1827]。高斯在他的三种方式中分别如何选择两个法向量之一？把他第二种方式的法则写成行列式的符号，并与@eq:rsf-chart-normal比较。为什么他的曲率测度需要指定曲面的一个确定的面才能取符号？
:::
