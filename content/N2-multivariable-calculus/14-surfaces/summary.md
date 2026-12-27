---
title: 本章小结
---

- 参数曲面是$\mathbf{r}(u, v)$类映射$C^1$，从平面的区域$D$到$\mathbb{R}^3$（@def:parametrized-surface）。图形、球面、柱面、锥面、环面和旋转曲面都有这样的参数化。
- 参数片的法向量是$\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$（@def:normal-vector）。如果参数片是一一对应的，并且在$D$内$\mathbf{N} \ne \mathbf{0}$（@def:regular-surface-patch），它就是正则参数片；此时$\mathbf{N}$垂直于由$\mathbf{r}_u$和$\mathbf{r}_v$张成的切平面。图形有$\mathbf{N} = (-f_x, -f_y, 1)$，半径为$a$的球有$\mathbf{N} = a \sin\varphi \, \mathbf{r}$。
- 曲面的面积是积分$\iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$，即面积元素$dS$的积分（@def:surface-area）。球面的面积是$4\pi a^2$，图形的面积是$\iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA$，环面的面积是$4\pi^2 a R$（@prop:sphere-area，@prop:graph-surface-area）。
- 内接多面体不能用来定义面积：圆柱中的施瓦茨灯笼，其面积可以趋于任意$\ge 2\pi$，或趋于$\infty$，因为它们的面不一定逼近切平面（@prop:schwarz-lantern）。
- 函数的曲面积分是 $\iint_S f \, dS = \iint_D f(\mathbf{r}) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA$（@def:surface-integral-scalar）。它给出壳体的质量、平均值和质心。
- 定向是连续地选取一个单位法向量$\mathbf{n}$（@def:orientation-surface）。球面、环面和图形都是可定向的，莫比乌斯带则不是（@prop:mobius-not-orientable）。
- $\mathbf{F}$通过定向曲面的通量是$\iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) \, dA = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS$（@def:flux-integral）。反平方场穿过每个绕原点的球的通量是$4\pi$。
- 作参数变换$\boldsymbol{\phi}$后，法向量乘以$\det D\boldsymbol{\phi}$（@lem:surf-normal-reparametrization）。因此面积和曲面积分与参数片的选择无关，通量只取决于定向（@thm:surface-area-reparametrization，@thm:flux-reparametrization）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $dS$ | 曲面的面积元素，即$\mathbf{r}_u \times \mathbf{r}_v$的长度乘以$du \, dv$ | @sec:surf-area |
| $d\mathbf{S}$ | 定向曲面的向量面积元素，$(\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$，等于$\mathbf{n} \, dS$ | @sec:surf-flux |
