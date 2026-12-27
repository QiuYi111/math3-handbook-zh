---
title: 答案与解法
---

## 自查

::: answer chk:rsf-definition
1. 映射$\mathbf{x}(u, v) = (u, v, 0)$在$\mathbb{R}^2$上是光滑的，其逆映射是投影$(x, y, z) \mapsto (x, y)$的限制，且$\mathbf{x}_u \times \mathbf{x}_v = \mathbf{e}_3 \ne \mathbf{0}$。$\mathbb{R}^3$中与平面相交于开单位圆盘的开集，就是满足$V \cap \{ z = 0 \} = \{ x^2 + y^2 < 1, \ z = 0 \}$的开集$V$，例如开单位球和实心圆柱$x^2 + y^2 < 1$。
2. 这里$1 - z = \frac95$，所以$\pi_{\mathbf{n}}(\mathbf{p}) = (0, \frac13)$。由@eq:rsf-stereo-inverse，$u = 0$和$v = \frac13$给出$u^2 + v^2 + 1 = \frac{10}{9}$和$\frac{9}{10}(0, \frac23, -\frac89) = (0, \frac35, -\frac45)$。
3. $\mathbf{x}_u \times \mathbf{x}_v = (3u^2, 0, 0) \times (0, 1, 0) = (0, 0, 3u^2)$，它在直线$u = 0$上等于$\mathbf{0}$。因此微分条件在该处不成立。这个平面仍是正则曲面，因为定义只要求每个点附近有某个坐标图，而$(u, v, 0)$就是一个。
:::

::: answer chk:rsf-graphs-levels
1. $\nabla F = (2x, 2y, 0)$仅在$z$轴上等于$\mathbf{0}$，而在此处$F = 0 \ne 1$。因此$1$是正则值，其水平集是圆柱面$x^2 + y^2 = 1$。
2. 它是$x = z^3$在$yz$平面上的图形，重命名坐标后，由@thm:rsf-graph可知它是正则的。它还是$F = x - z^3$的等值集$F = 0$，其中$\nabla F = (1, 0, -3z^2) \ne \mathbf{0}$。
3. $\nabla F = 2(x, y, -z)$仅在原点处为$\mathbf{0}$，在该点$F = 0$。因此每个$c \ne 0$都是正则值。对于$c = 0$，该定理没有给出结论，其水平集是@prop:rsf-cone所表示的锥面。
:::

::: answer chk:rsf-change-of-parameters
1. 从南极出发的坐标图有一个逆映射$\pi_{-\mathbf{n}}(x, y, z) = (x, y)/(1 + z)$。对于满足$r^2 = u^2 + v^2 > 0$的$\mathbf{p} = \pi_{\mathbf{n}}^{-1}(u, v)$，我们得到$1 + z = 2r^2/(r^2 + 1)$，所以$\pi_{-\mathbf{n}}(\mathbf{p}) = \frac{(2u, 2v)}{r^2 + 1} \cdot \frac{r^2 + 1}{2r^2} = \frac{(u, v)}{r^2}$。
2. $f \circ \mathbf{x}(u, v) = (u^2 + v^2 - 1)/(u^2 + v^2 + 1)$是两个多项式之商，分母至少为$1$，因此它是光滑的。在$\mathbf{n}$处，从南极出发的坐标图给出$(1 - r^2)/(1 + r^2)$，这也是光滑的。
3. 由连续性，$\boldsymbol{\varphi}^{-1}(\mathbf{y}(V))$在$S_1$中是开集。因此局部表示定义在$\mathbb{R}^2$的一个开集上，在这个开集上光滑性才有意义。
:::

::: answer chk:rsf-tangent-plane
1. 在$F = x^2 + y^2 - z^2$处，$\nabla F(\mathbf{p}) = (2, 2, -2)$。由@cor:rsf-level-tangent，$T_{\mathbf{p}}S = \{ \mathbf{w} : w_1 + w_2 - w_3 = 0 \}$，仿射切平面为$x + y - z = 1$。
2. $\boldsymbol{\varphi}$是线性映射$-I$的限制，因此$d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) = -\mathbf{w}$。它将$T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$映射到$T_{-\mathbf{p}}S^2 = \mathbf{p}^\perp$，且可逆。由@thm:rsf-inverse-function可知，$\boldsymbol{\varphi}$在每一点都是局部微分同胚。它也是微分同胚，因为它本身就是自身的逆映射。
3. 坐标图$\mathbf{x}(u, v) = (u, v, f(u, v))$满足$\mathbf{x}_u = (1, 0, f_x)$和$\mathbf{x}_v = (0, 1, f_y)$。由@thm:rsf-tangent-plane可知，它们张成$T_{\mathbf{p}}S$。
:::

::: answer chk:rsf-orientation
1. $\mathbf{N}(x, y, z) = (x, y, 0)$。它连续，在圆柱面上的长度为$1$，并且对$F = x^2 + y^2$而言，它等于$\nabla F / \lVert \nabla F \rVert$。
2. $\mathbf{x}_u \times \mathbf{x}_v = (1, 0, f_u) \times (0, 1, f_v) = (-f_u, -f_v, 1)$。它的第三个坐标为正，因此该坐标图的法向量朝上。
3. 在道路连通的开圆盘上，$\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$中的符号在每一点都相同。在有两个连通分支的开集上，符号可以在不同分支上不同，而只交换一次$u$和$v$不能同时修正两处。这个交换也把圆盘映成圆盘。
:::

::: answer chk:rsf-gallery
1. 该坐标图是$\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$与$-\pi/2 < v < \pi/2$的组合，因此$f > 0$。它是@eq:rsf-spherical。经线是从南极到北极的半条大圆，但不包含两极。纬线是纬度圈，在高度$\sin v$处的半径为$\cos v$。
2. $\mathbf{x}_t = (1, -v\sin t, v\cos t)$和$\mathbf{x}_v = (0, \cos t, \sin t)$，所以$\mathbf{x}_t \times \mathbf{x}_v = (-v, -\sin t, \cos t)$。其长度为$\sqrt{1 + v^2} \ge 1$，因此该曲面处处正则。
3. 设$\boldsymbol{\beta}(s) = A(\cos(s/A), \sin(s/A), 0)$，并令$u = s/A$。则$\mathbf{N} = -(\cos u, \sin u, 0)$和$\mathbf{B} = \mathbf{e}_3$，所以由@eq:rsf-tube得到$\big( (A - r\cos\theta)\cos u, \ (A - r\cos\theta)\sin u, \ r\sin\theta \big)$。作变换$\theta \mapsto \pi - \theta$后，上式变成@eq:surf-torus，其中$a = r$、$R = A$和$v = \theta$。
:::

::: answer chk:rsf-numeric
1. 该检验在网格点之间的情形没有给出信息。函数$a$可以在两点之间的某处取$0$，该检验也不能说明坐标图是否是一一的。证明需要对$a$的导数给出界，或进行手算。
2. 这些数据给出误差$25.8/n^2$，例如$6.46 \cdot 10^{-4} \cdot 200^2 = 25.8$。当$n > 5100$时，也就是约$2n^2 \approx 5 \cdot 10^7$个网格单元时，它低于$10^{-6}$。在这个规模下，求和中的舍入误差也开始变得重要。
:::

## 练习题

::: solution exr:rsf-ellipsoid
1. $\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$和$\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$。叉积的三个坐标为$bc\cos^2 v\cos u$、$ac\cos^2 v\sin u$和$ab\cos v\sin v$，即题中给出的向量。在$U$上，$\cos v > 0$。该叉积的前两个坐标都等于$0$当且仅当$\cos v = 0$，所以该叉积不是$\mathbf{0}$。
2. $L$是线性且可逆的，并把$S^2$映到$E$上。因此$L \circ \mathbf{y}$是光滑的，其微分$L \circ d\mathbf{y}$的秩为$2$，其逆映射$\mathbf{y}^{-1} \circ L^{-1}$连续。它的像$L(\mathbf{y}(V))$在$E$中是开集，因为$L^{-1}$连续。两个立体投影坐标图分别与$L$复合后，覆盖$E$，且不包含$(0, 0, c)$和$(0, 0, -c)$。
:::

::: solution exr:rsf-graph-tangent
在$(1, 1)$处，$f(1, 1) = -2$、$f_x = 3x^2 - 3y^2 = 0$和$f_y = -6xy = -6$。切平面为$z = -2 - 6(y - 1) = 4 - 6y$。由@chk:rsf-orientation可知，向上的法向量为$(-f_x, -f_y, 1) = (0, 6, 1)$，所以单位法向量为$\pm(0, 6, 1)/\sqrt{37}$。在原点处$f_x = f_y = 0$，切平面为$z = 0$。因为$f = x(x - \sqrt3 y)(x + \sqrt3 y)$，曲面与该平面的交线是三条直线$x = 0$和$x = \pm\sqrt3\,y$。
:::

::: solution exr:rsf-level-normal
1. 在$\mathbf{x}(u, v)$处，$\rho = \sqrt{x^2 + y^2} = A + R\cos v > 0$和$\rho - A = R\cos v$成立。所以$\nabla F = 2\big( (\rho - A)x/\rho, \ (\rho - A)y/\rho, \ z \big) = 2R(\cos v\cos u, \ \cos v\sin u, \ \sin v)$。其长度为$2R \ne 0$，因此$R^2$是正则值。
2. $\mathbf{x}_u = \rho\,(-\sin u, \cos u, 0)$和$\mathbf{x}_v = R\,(-\sin v\cos u, \ -\sin v\sin u, \ \cos v)$的叉积为$R\rho\,(\cos v\cos u, \ \cos v\sin u, \ \sin v) = R(A + R\cos v)\,\nabla F/\lVert \nabla F \rVert$。其中的因子为正，所以两个单位法向量相同。它们都背离中心圆。
:::

::: solution exr:rsf-cylinder
1. $\mathbf{x}_u \times \mathbf{x}_v = (-\sin u, \cos u, 0) \times (0, 0, 1) = (\cos u, \sin u, 0) \ne \mathbf{0}$。点$(\cos u, \sin u)$确定了$u \in (0, 2\pi)$，所以$\mathbf{x}$是一一的。它的像是$C$中去掉直线$\{ (1, 0, z) \}$的部分；由于这条直线是闭集，该像在$C$中是开集。逆映射为$(\theta(x, y), z)$，其中角函数$\theta$由@sec:rsf-definition得到，并且连续。坐标图$\mathbf{y}$与此相同，只是沿直线$\{ (-1, 0, z) \}$剪开。两个像覆盖$C$。
2. 公共部分是$C$去掉两条直线后的部分。当$u \in (0, \pi)$时，$\mathbf{h}(u, v) = (u, v)$；当$u \in (\pi, 2\pi)$时，$\mathbf{h}(u, v) = (u - 2\pi, v)$。两部分中都有$D\mathbf{h} = I$，行列式为$1$。
3. $\mathbf{N}_{\mathbf{x}} = (\cos u, \sin u, 0) = (x, y, 0)$是@chk:rsf-orientation中$F = x^2 + y^2$的单位法向量$\nabla F/\lVert \nabla F \rVert$。坐标图集$\{ \mathbf{x}, \mathbf{y} \}$具有@thm:rsf-orientable-atlas的性质，尽管其公共部分不是道路连通的。
:::

::: solution exr:rsf-cone-tangent
1. $\mathbf{x}_t = v\,\mathbf{w}'$和$\mathbf{x}_v = \mathbf{w}$，所以当$v > 0$时$\mathbf{x}_t \times \mathbf{x}_v = v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$成立。在$\mathbf{x}(t, v)$处的切平面由$\mathbf{w}(t)$和$\mathbf{w}'(t)$张成，它们与$v$无关。
2. $\mathbf{p} - \mathbf{a} = v\,\mathbf{w}(t)$在$T_{\mathbf{p}}S$中，所以$\mathbf{a} = \mathbf{p} - v\,\mathbf{w}(t)$在$\mathbf{p} + T_{\mathbf{p}}S$中。
3. 取$\mathbf{a} = \mathbf{0}$和$\mathbf{w}(t) = (\cos t, \sin t, 1)$，得到$\mathbf{w} \times \mathbf{w}' = (-\cos t, -\sin t, 1) \ne \mathbf{0}$。对于$F = x^2 + y^2 - z^2$，有$\nabla F(\mathbf{p}) = 2(x, y, -z)$，仿射切平面为$(\mathbf{q} - \mathbf{p}) \cdot (x, y, -z) = 0$。点$\mathbf{q} = \mathbf{0}$给出$-(x^2 + y^2 - z^2) = 0$，所以该点在平面上。沿直母线，当$\lambda > 0$时$\nabla F(\lambda\mathbf{p}) = \lambda\nabla F(\mathbf{p})$成立，所以切平面相同。
:::

::: solution exr:rsf-saddle-ruled
1. 对所有$s$都有$(a + sd_1)(b + sd_2) = ab + sd_3$，意味着$d_1d_2 = 0$和$d_3 = ad_2 + bd_1$。差一个常数倍，解为$(1, 0, b)$和$(0, 1, a)$。因此过每一点恰好有两条直线。
2. $\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, 1, t) = (t, v, tv)$。这里$\boldsymbol{\alpha}' \times \mathbf{w} = (0, -t, 1)$和$\mathbf{w}' \times \mathbf{w} = (-1, 0, 0)$，所以@eq:rsf-ruled-normal为$(-v, -t, 1) \ne \mathbf{0}$。第二个族是$(0, t, 0) + v\,(1, 0, t) = (v, t, tv)$，其中$\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} = (t, v, -1) \ne \mathbf{0}$。
:::

::: solution exr:rsf-helix-tube
设$c^2 = a^2 + b^2$。则$\boldsymbol{\beta}' \times \boldsymbol{\beta}'' = (ab\sin t, -ab\cos t, a^2)$的长度为$ac$，且$\det(\boldsymbol{\beta}', \boldsymbol{\beta}'', \boldsymbol{\beta}''') = a^2 b$。所以$\kappa = ac/c^3 = a/c^2$和$\tau = a^2b/(ac)^2 = b/c^2$。由@eq:rsf-tube-normal可知，当对所有$\theta$都有$r\kappa\cos\theta \ne 1$时，管状曲面在每一点都是正则的。这恰好等价于$r\kappa < 1$，即$r < (a^2 + b^2)/a$。当$b = 0$时，螺旋线是半径为$a$的圆，而条件$r < a$正是@chk:rsf-gallery中环面满足的条件。正则映射仍可能与自身相交，例如当$r$相对于两圈之间的距离$2\pi\lvert b \rvert$较大时。
:::

::: solution exr:rsf-torus-height
1. $h \circ \mathbf{x} = (A + R\cos v)\cos u$，其中$\partial_u = -(A + R\cos v)\sin u$和$\partial_v = -R\sin v\cos u$。由@prop:rsf-differential可知，$dh_{\mathbf{p}} = 0$当且仅当两者都等于$0$。由于$A + R\cos v > 0$，有$\sin u = 0$，因此$\cos u = \pm 1$和$\sin v = 0$。这四个点为$u, v \in \{ 0, \pi \}$。满足$u \in (0, 2\pi)$的坐标图不包含$u = 0$，但同一公式在满足$u \in (-\pi, \pi)$的坐标图中也成立。
2. 对所有$T_{\mathbf{p}}S$中的向量，$dh_{\mathbf{p}}(\mathbf{w}) = w_1$等于$0$当且仅当$T_{\mathbf{p}}S = \mathbf{e}_1^\perp$，即$\mathbf{N} = \pm\mathbf{e}_1$。这四个点是$(\pm(A + R), 0, 0)$和$(\pm(A - R), 0, 0)$，其中$h = \pm(A + R)$和$\pm(A - R)$。最大值是$A + R$，最小值是$-(A + R)$。在$(A - R, 0, 0)$处，沿纬线$h = (A - R)\cos u$取到最大值，沿经线$h = A + R\cos v$取到最小值，所以这里不是极值点。在$(-(A - R), 0, 0)$处也一样。
:::

::: solution exr:rsf-stereo-diffeo
1. 取@eq:rsf-stereo-inverse在$S^2 \setminus \{\mathbf{n}\}$上的坐标卡$\mathbf{x}$和$P$的坐标卡$(u, v) \mapsto (u, v, 0)$。在这些坐标卡中，$\pi_{\mathbf{n}}$及其逆的局部表示都是$(u, v) \mapsto (u, v)$，它是光滑的。所以$\pi_{\mathbf{n}}$是微分同胚。
2. $T_{\mathbf{s}}S^2 = \mathbf{s}^\perp$是平面$z = 0$。设$\boldsymbol{\alpha}$是位于$S^2$上的曲线，具有$\boldsymbol{\alpha}(0) = \mathbf{s}$和$\boldsymbol{\alpha}'(0) = \mathbf{w}$。则$\pi_{\mathbf{n}} \circ \boldsymbol{\alpha} = (\alpha_1, \alpha_2)/(1 - \alpha_3)$。由于$\alpha_1(0) = \alpha_2(0) = 0$和$\alpha_3(0) = -1$，在$0$处的导数为$(w_1, w_2)/2$。由@eq:rsf-stereo-metric，$\mathbf{x}_u = (2, 0, 0)$和$\mathbf{x}_v = (0, 2, 0)$在$(0, 0)$处成立。因此$d\mathbf{x}_{\mathbf{0}}$乘以$2$，其逆$d(\pi_{\mathbf{n}})_{\mathbf{s}}$除以$2$。
:::

::: solution exr:rsf-enneper
1. $\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$ 和 $\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$。然后 $\mathbf{x}_u \cdot \mathbf{x}_v = 2uv(1 - u^2 + v^2) + 2uv(1 - v^2 + u^2) - 4uv = 0$。也 $(1 - u^2 + v^2)^2 + 4u^2v^2 = (1 + u^2 + v^2)^2 - 4u^2$，所以 $\lVert \mathbf{x}_u \rVert^2 = (1 + u^2 + v^2)^2$，且 $\mathbf{x}_v$ 与 $u$ 和 $v$ 互换相同。面积元是 $\lVert \mathbf{x}_u \rVert\,\lVert \mathbf{x}_v \rVert = (1 + u^2 + v^2)^2$。
2. 映射$(u, v) \mapsto (-u, v)$将第一个坐标$u(1 - u^2/3 + v^2)$的符号取反，保持其他两个坐标不变。第一个坐标在$0$时满足$u^2 = 3(1 + v^2)$，此时$(u, v) \ne (-u, v)$的像相同。这些点具有$u^2 + v^2 = 3 + 4v^2$，当$v$较小时，它接近$3$。对于$v = 0$，点$(\pm\sqrt3, 0)$都映射到$(0, 0, 3)$。
3. 数值约为$0.51$、$0.47$、$0.12$、$0.013$和$0.003$。该值介于$s = 1.7$与$s = 1.75$之间。正方形中包含一对$(\pm\sqrt3, 0)$，出现一次$s \ge \sqrt3 \approx 1.732$。对于$s = 1.7$，最小距离是$(\pm 1.7, 0)$的像的距离，即$2(1.7 - 1.7^3/3) \approx 0.12$。大于$\sqrt3$的数值不是$0$，因为网格缺少精确的配对。
:::

::: solution exr:rsf-lean
分母为正，`field_simp`消去它，且`ring`检验$(2u)^2 + (2v)^2 + (r^2 - 1)^2 = (r^2 + 1)^2$。对于第二部分，左边减去$1$等于$(1 + w^2)(\sin^2 t + \cos^2 t - 1)$，这`linear_combination`与恒等式`Real.sin_sq_add_cos_sq`相符。

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  constructor
  · have hd : u ^ 2 + v ^ 2 + 1 ≠ 0 := by positivity
    field_simp
    ring
  · intro t w
    linear_combination (1 + w ^ 2) * Real.sin_sq_add_cos_sq t
```

这点是$\boldsymbol{\alpha}(t) + w\,(\boldsymbol{\alpha}'(t) + \mathbf{e}_3)$，所以具有固定$t$的直线是带有符号$+$的@prop:rsf-hyperboloid-ruled线。
:::

::: solution exr:rsf-two-orientations
1. 设$\mathbf{M}$为单位法向量场。在每一点，$\mathbf{M}(\mathbf{p})$和$\mathbf{N}(\mathbf{p})$是直线$(T_{\mathbf{p}}S)^\perp$上的单位向量，因此$\mathbf{M} \cdot \mathbf{N} = \pm 1$。该函数在路径连通集$S$上连续，故由@prop:path-connected-ivt可知其为常数。所以$\mathbf{M} = \mathbf{N}$或$\mathbf{M} = -\mathbf{N}$。
2. 两个开口的半球是路径连通的，在每个半球上法向量为$\mathbf{p}$或$-\mathbf{p}$，由第一部分可知。选择是自由的，因此共有四种情况。
:::

::: solution exr:rsf-abs-not-regular
假设$S$是正则的。由@prop:rsf-local-graph可知，存在一个包含原点的开集$V \ni \mathbf{0}$，使得$V \cap S$是某个坐标平面上开集$D$中的图形。

- 在$xy$平面上：对于小的$(x, y)$，$S$在$(x, y)$上的唯一点是$(x, y, \lvert x \rvert)$，且该点位于$V$。因此，$f(x, y) = \lvert x \rvert$在$(0, 0)$附近，它在$x$处没有偏导数$(0, 0)$。
- 在$xz$平面中：具有小$y$的点$(0, y, 0)$位于$V \cap S$内，且它们全部位于$(0, 0)$之上。
- 在$yz$平面上：当$\varepsilon > 0$较小时，点$(\varepsilon, 0, \varepsilon)$和$(-\varepsilon, 0, \varepsilon)$位于$V \cap S$中，且两者在$(0, \varepsilon)$上的投影相同。

每种情况都不可能，所以$S$不是正则曲面。
:::

::: solution exr:rsf-compact-normals
函数$h(\mathbf{p}) = \mathbf{p} \cdot \mathbf{w}$在紧集$S$上连续，因此在某点$\mathbf{p}$处取得最大值。设曲线$\boldsymbol{\alpha}$位于$S$上，且具有$\boldsymbol{\alpha}(0) = \mathbf{p}$。则$h \circ \boldsymbol{\alpha}$在$0$处取得最大值，所以$\boldsymbol{\alpha}'(0) \cdot \mathbf{w} = 0$，如@ex:rsf-height所示。因此$T_{\mathbf{p}}S \subseteq \mathbf{w}^\perp$，且二者均为平面，故相等。则$\mathbf{w}$垂直于$T_{\mathbf{p}}S$，所以是$S$在$\mathbf{p}$处的法向量。
:::

::: solution exr:rsf-mobius-surface
1. 设 $c = \cos\frac{u}{2}$, $s = \sin\frac{u}{2}$, $\rho = 2 + vc$，并使用正交归一框架 $\mathbf{e}_r = (\cos u, \sin u, 0)$, $\mathbf{e}_\theta = (-\sin u, \cos u, 0)$, $\mathbf{e}_3$。则有 $\mathbf{r}_u = -\frac{v}{2}s\,\mathbf{e}_r + \rho\,\mathbf{e}_\theta + \frac{v}{2}c\,\mathbf{e}_3$ 和 $\mathbf{r}_v = c\,\mathbf{e}_r + s\,\mathbf{e}_3$。它们的叉积为 $\rho s\,\mathbf{e}_r + \frac{v}{2}\,\mathbf{e}_\theta - \rho c\,\mathbf{e}_3$，其长度为 $\sqrt{\rho^2 + v^2/4} \ge \rho \ge 2 - \frac12$。
2. $M$上满足$y = 0$和$x > 0$的点有$\sin u = 0$和$\cos u = 1$，所以它是$\mathbf{r}(0, v)$。因此$\mathbf{x}$的像是$M$去掉位于闭半平面$\{ y = 0, \ x \ge 0 \}$中的点后得到的集合，它在$M$中是开集。对$\mathbf{q} = \mathbf{r}(u, v)$，我们有$(x, y) = \rho\,(\cos u, \sin u)$，其中$\rho > 0$，所以$u \in (0, 2\pi)$是$(x, y)$的角。于是$\rho = \sqrt{x^2 + y^2}$，$\rho - 2 = vc$且$z = vs$，所以$v = (\rho - 2)\cos\frac{u}{2} + z\sin\frac{u}{2}$。它们都是$\mathbf{q}$的连续函数。坐标卡$\mathbf{y}$与此相同，只是沿线段$\mathbf{r}(\pi, v) = (-2, 0, v)$剖开。
3. 由第1和第2部分可知，$\mathbf{x}$和$\mathbf{y}$是坐标图。$M$中的每一点都可写成$\mathbf{r}(u, v)$，其中$0 \le u < 2\pi$，因此它属于$\mathbf{x}$的像；若$u = 0$，则属于$\mathbf{y}$的像。
:::

::: solution exr:rsf-gauss-tangent
第三条指出，当从$A$到表面附近点的连线趋近于一个平面——切平面时，该表面在某点具有连续曲率$A$。高斯排除了这种情形不成立的点，“例如圆锥的顶点”，并指出他的方法在这些点处会得到不定解。@prop:rsf-cone证明了圆锥在其顶点处不是正则的，且在那里$\nabla F = \mathbf{0}$，因此他的$P$、$Q$、$R$全部为零。

第四章取方向余弦为$X$、$Y$、$Z$，并求出表面每条方向上的$X\,dx + Y\,dy + Z\,dz = 0$。这是$T_{\mathbf{p}}S = \mathbf{N}^\perp$。他的第一种方法是方程$W = 0$，其中法向量为$\pm(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$，对应于$dW = P\,dx + Q\,dy + R\,dz$。这是@thm:rsf-level-set和@cor:rsf-level-tangent。第二种方法给出$x$、$y$、$z$作为$p$和$q$的函数，且$dx = a\,dp + a'\,dq$等成立。法向量与$(bc' - cb', \ ca' - ac', \ ab' - ba') = \mathbf{x}_p \times \mathbf{x}_q$成正比，如@eq:rsf-unit-normal所示。第三种方法是图形$z(x, y)$，包含$dz = t\,dx + u\,dy$，如@thm:rsf-graph所示，其法向量为$\pm(-t, -u, 1)/\sqrt{1 + t^2 + u^2}$。它是第一种方法在$W = z - z(x, y)$情况下的特例，也是第二种方法在$p = x$和$q = y$条件下的特例。两种方法都得到向量$(-t, -u, 1)$。高斯不要求地图是一一对应的，而@def:rsf-regular-surface则要求如此。
:::

::: solution exr:rsf-gauss-orientation
在第2篇（VII）中，三个单位向量$L$、$L'$、$L''$的行列式$\Delta$，当它们与坐标轴$(1)$、$(2)$、$(3)$同序排列时为正，反序为负。于是$\pm\Delta/6$是这三个单位向量与中心所张成的四面体的体积。在第5篇中，高斯将曲面的两侧称为外侧和内侧，并取指向外侧的法线。

- 第一种方法：如果$W$指向外部为正，则外法向量是$+(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$。只要$P$、$Q$、$R$不同时消失，该规则不会改变，由连续性可知。这即是@prop:rsf-level-orientable对一个正则值而言。
- 第二种方法：当$p$坐标线、$q$坐标线以及外法向量的排列顺序与$x$、$y$、$z$坐标轴相同时，即当$\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) > 0$成立时，取第一个解。由于$\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) = (\mathbf{x}_p \times \mathbf{x}_q) \cdot \mathbf{N}$，这说明$\mathbf{N}$是坐标图给出的法向量@eq:rsf-chart-normal。
- 第三种方法：当$z$增大指向外侧时，取第一个解。

在第6篇中，当曲面上一个小图形及其球面像是同向时，高斯曲率为正；反向时为负。高斯指出，这“只在每个曲面选定一个确定的面时才成立”，即沿该面取法线。用我们的说法，符号需要一个定向，至少在点附近。他补充说，图形和法线同时移到另一面时，符号不变。第6章用形状算子的行列式说明这一点。
:::
