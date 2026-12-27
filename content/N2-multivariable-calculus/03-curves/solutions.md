---
title: 答案与解法
---

## 自我检测

::: answer chk:cur-parametrized
1. $\boldsymbol{\gamma}'(t) = e^t(\cos t - \sin t, \, \sin t + \cos t)$。速率的平方为$e^{2t}\big((\cos t - \sin t)^2 + (\sin t + \cos t)^2\big) = 2e^{2t}$，所以速率为$\sqrt{2}\,e^t > 0$，且曲线是正则的。
2. 在$t = \pi/2$处，点是$(0, 1, \pi/2)$，速度是$(-1, 0, 1)$。切线是$\{(0, 1, \pi/2) + u(-1, 0, 1) : u \in \mathbb{R}\}$。
:::

::: answer chk:cur-arc-length
1. 由@sec:cur-parametrized的第一次验证，速率为$\sqrt{2}\,e^t$，因此长度为$\int_0^1 \sqrt{2}\,e^t \, dt = \sqrt{2}(e - 1) \approx 2.43$。
2. 对线段$\mathbf{p} + t(\mathbf{q} - \mathbf{p})$，多边形的每条边长为$(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$，对每个$P$求和都得到$\lVert \mathbf{q} - \mathbf{p} \rVert = L$。对四分之一圆$(\cos t, \sin t)$（$0 \le t \le \pi/2$），划分$\{0, \pi/2\}$给出$\sqrt{2} < \pi/2$。
:::

::: answer chk:cur-arc-parameter
1. 速度是$\sqrt{9\sin^2 t + 9\cos^2 t + 16} = 5$，所以$s = 5t$和$\boldsymbol{\beta}(s) = (3\cos(s/5), \, 3\sin(s/5), \, 4s/5)$。
2. 这里$\boldsymbol{\gamma} = \mathbf{c} \circ \varphi$，其中$\varphi(t) = t^2$，它是$[0, \infty)$上$C^1$类的双射。但$\varphi'(0) = 0$，所以按@def:reparametrization的定义，它不是$[0, \infty)$上的重参数化；它在$(0, \infty)$上是重参数化。速度$2t(-\sin t^2, \cos t^2)$在$t = 0$处为$\mathbf{0}$，所以$\boldsymbol{\gamma}$不是正则的。
:::

::: answer chk:cur-curvature
1. 对$f = \ln$，有$f'(1) = 1$和$f''(1) = -1$，所以$\kappa = 1/2^{3/2} = 1/(2\sqrt{2})$，$\rho = 2\sqrt{2}$。图像向右下方弯曲，所以$\mathbf{N} = (1, -1)/\sqrt{2}$，密切圆的圆心为$(1, 0) + 2\sqrt{2}\,(1, -1)/\sqrt{2} = (3, -2)$，半径为$2\sqrt{2}$。
2. $\boldsymbol{\gamma}' = (-\sin t, \cos t, 1)$、$\boldsymbol{\gamma}'' = (-\cos t, -\sin t, 0)$、$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (\sin t, -\cos t, 1)$，范数为$\sqrt{2}$。所以$\kappa = \sqrt{2}/(\sqrt{2})^3 = 1/2$，如@ex:cur-helix-frenet中取$r = c = 1$时那样。
:::

::: answer chk:cur-frenet
1. 将$r = c = 1$和$w = \sqrt{2}$代入@ex:cur-helix-frenet，在$t = 0$处得：$\mathbf{T} = (0, 1, 1)/\sqrt{2}$，$\mathbf{N} = (-1, 0, 0)$，$\mathbf{B} = (0, -1, 1)/\sqrt{2}$，和$\kappa = \tau = 1/2$。
2. 由Frenet方程$\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$，得$\tau\mathbf{B} = \mathbf{0}$和$\tau = 0$。由@prop:cur-torsion-zero-planar知曲线位于某个平面内。
:::

::: answer chk:cur-circle
1. 弧是半径为3的圆的四分之一，因此它的长度是$3 \cdot \pi/2 = 3\pi/2 \approx 4.71$。
2. $p_4 = 8\sin(\pi/4) = 4\sqrt{2} \approx 5.66$小于$2\pi \approx 6.28$。
:::

## 练习题

::: solution exr:cur-lengths-practice
1. 速度是$\sqrt{4\sin^2 t + 4\cos^2 t + 1} = \sqrt{5}$，因此长度是$4\pi\sqrt{5} \approx 28.1$。
2. 速度是$(2t, 3t^2)$，当$t \ge 0$时，速率是$\sqrt{4t^2 + 9t^4} = t\sqrt{4 + 9t^2}$。代入$u = 4 + 9t^2$后，
$$ \int_0^1 t\sqrt{4 + 9t^2} \, dt = \Big[ \tfrac{1}{27}(4 + 9t^2)^{3/2} \Big]_0^1 = \frac{13\sqrt{13} - 8}{27} \approx 1.44 . $$
3. $(x, \cosh x)$的速度是$\sqrt{1 + \sinh^2 x} = \cosh x$，因此长度是$\sinh 1 \approx 1.18$。
:::

::: solution exr:cur-velocity-practice
1. 速度是$(1, 2t, 3t^2)$，速率是$\sqrt{1 + 4t^2 + 9t^4}$。速度的首个坐标是1，因此曲线是正则的。在$t = 1$处，切线是$\{(1, 1, 1) + u(1, 2, 3) : u \in \mathbb{R}\}$。
2. 速度是$(-3\cos^2 t \sin t, \, 3\sin^2 t\cos t) = 3\sin t\cos t \, (-\cos t, \sin t)$，因此速率是$3|\sin t\cos t| = \tfrac{3}{2}|\sin 2t|$。当$t = 0, \pi/2, \pi, 3\pi/2, 2\pi$时速率为0，具体在$(\pm 1, 0)$和$(0, \pm 1)$这四个点处为0。在这些点处曲线不是正则的，其轨迹有尖点。长度是
$$ \int_0^{2\pi} \tfrac{3}{2}|\sin 2t| \, dt = 4\int_0^{\pi/2} \tfrac{3}{2}\sin 2t \, dt = 4 \cdot \tfrac{3}{2} = 6 . $$
:::

::: solution exr:cur-curvature-practice
1. 对于$f = \exp$，$f'(0) = f''(0) = 1$，所以由@eq:cur-curvature-graph得$\kappa = 1/2^{3/2} = \sqrt{2}/4 \approx 0.354$。
2. 将$a = 3$和$b = 2$代入@ex:cur-curvature-examples，曲率在$(3, 0)$处为$a/b^2 = 3/4$，在$(0, 2)$处为$b/a^2 = 2/9$。
3. $\boldsymbol{\gamma}'(0) = (1, 0, 0)$和$\boldsymbol{\gamma}''(0) = (0, 2, 0)$，利用叉积$(0, 0, 2)$。由@eq:cur-curvature-space得$\kappa = 2/1^3 = 2$。
:::

::: solution exr:cur-reparam-practice
速度是$e^t(\cos t - \sin t, \, \sin t + \cos t, \, 1)$，速率的平方是$e^{2t}(2 + 1)$，因此速率是$\sqrt{3}\,e^t$。弧长函数是$s(t) = \int_0^t \sqrt{3}\,e^u \, du = \sqrt{3}(e^t - 1)$，其反函数是$t = \ln(1 + s/\sqrt{3})$，适用于$s > -\sqrt{3}$。记$q = 1 + s/\sqrt{3}$。于是
$$ \boldsymbol{\beta}(s) = \big( q\cos\ln q, \ q\sin\ln q, \ q \big) . $$
:::

::: solution exr:cur-regular-graph
由于 $x'$ 连续且 $x'(t_0) \ne 0$，存在开区间 $J \ni t_0$，使得在这个区间里 $x'$ 和 $x'(t_0)$ 同号。由中值定理，$x$ 在 $J$ 上严格单调，因此它给出从 $J$ 到 $x(J)$ 的双射。由介值定理，像集是开区间。根据 @thm:inverse-derivative，反函数 $x^{-1}$ 可导，导数 $1/x'(x^{-1}(u))$ 连续。再由链式法则，$g = y \circ x^{-1}$ 在 $x(J)$ 上属于 $C^1$ 类。对于 $t \in J$，有 $\boldsymbol{\gamma}(t) = (x(t), g(x(t)))$，因此曲线在 $J$ 上的轨迹就是 $g$ 的图像。

若$x'(t_0) = 0$，则$y'(t_0) \ne 0$，因为曲线是正则的。将$x$与$y$的角色互换后，同样可得：在$t_0$附近，轨迹是函数$x = h(y)$的图形，该函数属于$C^1$类。
:::

::: solution exr:cur-unit-speed-unique
由链式法则，$1 = \lVert \boldsymbol{\beta}_2'(u) \rVert = |\varphi'(u)| \, \lVert \boldsymbol{\beta}_1'(\varphi(u)) \rVert = |\varphi'(u)|$。因此，对每个$u$，有$\varphi'(u) = \pm 1$。函数$\varphi'$在某个区间上连续，且仅取值$1$和$-1$，所以由介值定理可知它为常数。若$\varphi' = 1$，则$\varphi(u) - u$的导数为0，且由@prop:zero-derivative-constant知它是常数$c$。若$\varphi' = -1$，则$\varphi(u) + u$同样成立。
:::

::: solution exr:cur-constant-curvature
1. 映射$J$是线性的，且$J(J\mathbf{v}) = -\mathbf{v}$。由@eq:cur-signed-curvature，$\mathbf{N}' = J\mathbf{T}' = J(kJ\mathbf{T}) = -k\mathbf{T}$。函数$k = x'y'' - y'x''$连续且$|k| = \kappa_0$，因此$k$只取$\pm\kappa_0$的值。由介值定理，它是常数。
2. 由于$k$是不等于0的常数，$\mathbf{c}' = \mathbf{T} + \mathbf{N}'/k = \mathbf{T} - \mathbf{T} = \mathbf{0}$，且由@prop:zero-derivative-constant可知，$\mathbf{c}$在每个坐标上都是常数。因此，对每个$s$都有$\lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert = \lVert \mathbf{N}(s) \rVert / |k| = 1/\kappa_0$。所以该曲线位于以$\mathbf{c}$为圆心、$1/\kappa_0$为半径的圆上。
:::

::: solution exr:cur-graph-curvature
对于$f = \ln$，$f'(x) = 1/x$且$f''(x) = -1/x^2$。由@eq:cur-curvature-graph，
$$ \kappa(x) = \frac{1/x^2}{(1 + 1/x^2)^{3/2}} = \frac{x}{(1 + x^2)^{3/2}} . $$
导数是 $\kappa'(x) = (1 + x^2)^{-5/2}\big((1 + x^2) - 3x^2\big) = (1 - 2x^2)(1 + x^2)^{-5/2}$。它在 $x < 1/\sqrt{2}$处为正，在 $x > 1/\sqrt{2}$处为负。因此，曲率在点 $(1/\sqrt{2}, \, -\tfrac{1}{2}\ln 2)$处最大，此时 $\kappa = 2/(3\sqrt{3}) \approx 0.385$。当 $x \to 0$且当 $x \to \infty$时，曲率趋于 0：靠近 0 时，图形几乎是一条竖直线，远处时几乎是一条水平线。
:::

::: solution exr:cur-polar-length
1. 速度是 $(f'\cos\theta - f\sin\theta, \ f'\sin\theta + f\cos\theta)$。当我们平方相加时，交叉项 $\mp 2ff'\sin\theta\cos\theta$ 相消，剩下的是 $f'^2(\cos^2\theta + \sin^2\theta) + f^2(\sin^2\theta + \cos^2\theta) = f^2 + f'^2$。
2. 对于$f = 1 + \cos\theta$，$f^2 + f'^2 = 1 + 2\cos\theta + \cos^2\theta + \sin^2\theta = 2 + 2\cos\theta = 4\cos^2(\theta/2)$。因此速度是$2|\cos(\theta/2)|$，长度是
$$ \int_0^{2\pi} 2\left|\cos\tfrac{\theta}{2}\right| d\theta = 4\int_0^{\pi} |\cos u| \, du = 8 . $$
:::

::: solution exr:cur-circle-lean
一对分量的导数，就是各自导数的有序对。Mathlib 中有余弦和正弦的导数：

```lean
example (t : ℝ) :
    HasDerivAt (fun t => (Real.cos t, Real.sin t)) (-Real.sin t, Real.cos t) t :=
  (Real.hasDerivAt_cos t).prod (Real.hasDerivAt_sin t)

example (t : ℝ) : (-Real.sin t) ^ 2 + Real.cos t ^ 2 = 1 := by
  rw [neg_sq]
  exact Real.sin_sq_add_cos_sq t
```

第一个证明遵循@def:cur-velocity：`HasDerivAt.prod`把两个坐标的导数合在一起。第二个是@prop:sin-sq-add-cos-sq，在`neg_sq`去掉符号后得到。注意，Mathlib 给`ℝ × ℝ`配备的是最大范数，因此那里速度的范数是$\max(|\sin t|, |\cos t|)$，而不是 1。本书的欧几里得平面是`EuclideanSpace ℝ (Fin 2)`。
:::

::: hint exr:cur-lipschitz-rectifiable
1. 在 0 处使用 $|f(t)/t| \le t$。对于 $t > 0$、$f'(t) = 2t\sin(1/t) - \cos(1/t)$，以及在 $t = 1/(2k\pi)$处，这是 $-1$。
2. 根据中值定理$|f(t) - f(u)| \le 3|t - u|$，因此内接多边形的每一边长度至多为$\sqrt{1 + 9}\,(t_i - t_{i-1})$。
3. 对于$t\sin(1/t)$，导数$\sin(1/t) - \cos(1/t)/t$无界，且不存在$|f(t) - f(u)| \le M|t - u|$。
:::

::: hint exr:cur-planar-torsion
对$(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{n} = 0$求二阶导数得到$\mathbf{T} \cdot \mathbf{n} = 0$和$\mathbf{N} \cdot \mathbf{n} = 0$。然后$\mathbf{n}$垂直于$\mathbf{T}$和$\mathbf{N}$，所以$\mathbf{B} \cdot \mathbf{n} = \pm 1$。这是一个在区间上的连续函数，因此为常数，且$\mathbf{B}' = \mathbf{0}$。
:::

::: hint exr:cur-torsion-formula
写出$\boldsymbol{\gamma}' = v\mathbf{T}$，并利用Frenet方程求导，其中$d/dt = v \, d/ds$：$\boldsymbol{\gamma}'' = v'\mathbf{T} + v^2\kappa\mathbf{N}$，而$\boldsymbol{\gamma}'''$的$\mathbf{B}$部分是$v^3\kappa\tau\mathbf{B}$。在扭立方曲线于0处，$\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = (0, 0, 2)$和$\boldsymbol{\gamma}''' = (0, 0, 6)$，因此$\tau = 12/4 = 3$。
:::

::: hint exr:cur-osculating-contact
泰勒定理在每一坐标上给出 $\boldsymbol{\beta}(s) = \boldsymbol{\beta}(0) + s\mathbf{T}(0) + \tfrac{1}{2}s^2\kappa(0)\mathbf{N}(0) + O(s^3)$。因此 $\boldsymbol{\beta}(s) - \mathbf{c} = s\mathbf{T}(0) + (\tfrac{1}{2}s^2\kappa(0) - \rho)\mathbf{N}(0) + O(s^3)$；计算其平方范数。点 $\mathbf{x}$ 到点 $C_\rho$ 的距离是 $\big| \lVert \mathbf{x} - \mathbf{c} \rVert - \rho \big| = |g| / (\lVert \mathbf{x} - \mathbf{c} \rVert + \rho)$，且分母接近 $2\rho$。
:::

::: hint exr:cur-polygon-error
1. 使用$\sin x = x - x^3/6 + O(x^5)$与$x = \pi/n$。
2. 对$\mathbf{c}(t) = (\cos t, \sin t)$在$[0, 2\pi]$上运行@alg:arc-length。取$m$个等步长时，多边形就是正$m$边形，误差是$2\pi - p_m$。
3. 从表中可知，$m^2$ 乘以误差大约等于 $15.3$、$15.9$、$15.9$ 和 $15.9$。一般规则是，一段弧长为 $\Delta s$ 的弦比实际长度短约 $\kappa^2(\Delta s)^3/24$，因此对于一类属于 $C^3$ 的曲线，其误差约为 $\tfrac{h^2}{24}\int_a^b \kappa^2 v^3 \, dt$。
:::

::: hint exr:cur-four-vertex
1. 在@ex:cur-curvature-examples处，$\kappa' = 0$恰好是$a^2\sin^2 t + b^2\cos^2 t$的导数$2(a^2 - b^2)\sin t\cos t$为0的位置。
2. 函数$k$是周期函数，因此第一个积分等于0。第二个积分用分部积分：$\int_0^L k'\boldsymbol{\beta} \, ds = -\int_0^L k\mathbf{T} \, ds = \int_0^L \mathbf{N}' \, ds = \mathbf{0}$，因为如@exr:cur-constant-curvature所示，$\mathbf{N}' = -k\mathbf{T}$。
3. 连续函数$k$在闭合曲线上有最大值和最小值，因此至少有两个顶点。如果$k' = 0$在整个弧上恒定，则有无穷多个顶点。否则$k'$沿闭合曲线改变符号的次数为偶数。假设它仅在两个点改变符号。连接这两点的直线将凸曲线分成两段弧，在每一段弧上$k'$保持同一符号。选择$\mathbf{a}$和$c$，使得$\mathbf{a} \cdot \boldsymbol{\beta}(s) + c$在每个$s$处具有与$k'(s)$相同的符号。则积分$\int_0^L k'(s)(\mathbf{a} \cdot \boldsymbol{\beta}(s) + c) \, ds$为正，但第2部分说明该积分等于零。因此$k'$至少在四个点处改变符号。穆科帕达亚于1909年证明了该定理[@mukhopadhyaya1909]。
:::
