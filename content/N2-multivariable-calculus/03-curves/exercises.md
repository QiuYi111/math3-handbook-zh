---
title: 练习
---

::: exercise exr:cur-lengths-practice {level=1}
求每条曲线的长度。

1. 螺旋线 $(2\cos t, 2\sin t, t)$，其中 $0 \le t \le 4\pi$。
2. 曲线 $(t^2, t^3)$，其中 $0 \le t \le 1$。
3. $y = \cosh x$的图像，其中 $0 \le x \le 1$。
:::

::: exercise exr:cur-velocity-practice {level=1}
1. 求扭三次曲线$(t, t^2, t^3)$的速度与速率，证明其为正则曲线，并求其在$t = 1$处的切线。
2. 星形线是适用于 $0 \le t \le 2\pi$ 的曲线 $(\cos^3 t, \sin^3 t)$。求其速度、不是正则的时刻以及它的长度。
:::

::: exercise exr:cur-curvature-practice {level=1}
求下列曲线的曲率：

1. $y = e^x$的图像在$x = 0$处；
2. 椭圆$x^2/9 + y^2/4 = 1$在点$(3, 0)$和$(0, 2)$处；
3. 三次挠曲线$(t, t^2, t^3)$在$t = 0$处。
:::

::: exercise exr:cur-reparam-practice {level=1}
求曲线$(e^t\cos t, \, e^t\sin t, \, e^t)$从$t = 0$开始的弧长函数，及其以弧长为参数的重参数化。
:::

::: exercise exr:cur-regular-graph {level=2}
设$\boldsymbol{\gamma} = (x, y)$是开区间$I$上$C^1$类的平面正则曲线，且$t_0 \in I$满足$x'(t_0) \ne 0$。证明存在含$J \ni t_0$的开区间，使$x$在其上严格单调。证明$\boldsymbol{\gamma}$在$J$上的轨迹是区间$x(J)$上$C^1$类函数$g$的图像。当$x'(t_0) = 0$时会发生什么？
:::

::: exercise exr:cur-unit-speed-unique {level=2}
设$\boldsymbol{\beta}_1$是单位速度曲线，$\boldsymbol{\beta}_2 = \boldsymbol{\beta}_1 \circ \varphi$是它的重参数化，并且也是单位速度。证明：对每个$u$，$\varphi(u) = u + c$；或对每个$u$，$\varphi(u) = -u + c$，其中$c$是常数。
:::

::: exercise exr:cur-constant-curvature {level=2}
设$\boldsymbol{\beta}$是区间上的$C^2$类平面单位速度曲线，曲率为常数$\kappa_0 > 0$。设$k$为其有符号曲率，由@eq:cur-signed-curvature给出，并设$\mathbf{N} = J\mathbf{T}$。

1. 证明$\mathbf{N}' = -k\mathbf{T}$，并证明$k$为常数。
2. 证明$\mathbf{c} = \boldsymbol{\beta} + \mathbf{N}/k$为常数，并得出$\boldsymbol{\beta}$位于半径为$1/\kappa_0$的圆上。
:::

::: exercise exr:cur-graph-curvature {level=2}
求 $y = \ln x$ 的图像作为 $x > 0$ 的函数的曲率。求曲率最大的点，以及当 $x \to 0$ 时和当 $x \to \infty$ 时的极限。
:::

::: exercise exr:cur-polar-length {level=2}
极坐标形式的曲线是指对某个$f \ge 0$且为$C^1$类的函数，由其给出的$\boldsymbol{\gamma}(\theta) = (f(\theta)\cos\theta, \, f(\theta)\sin\theta)$。

1. 证明其速度为 $\sqrt{f(\theta)^2 + f'(\theta)^2}$。
2. 求心形线$f(\theta) = 1 + \cos\theta$、$0 \le \theta \le 2\pi$的长度。
:::

::: exercise exr:cur-circle-lean {level=2 lean=true}
在 Mathlib 中，`HasDerivAt f f' t`表示实变量函数 `f`在 `t` 处的导数为 `f'`，平面可以取积类型 `ℝ × ℝ`。在 Lean 中证明：曲线 $t \mapsto (\cos t, \sin t)$在 `ℝ × ℝ` 中，在每个 $t$ 处都有导数 $(-\sin t, \cos t)$。然后证明 $(-\sin t)^2 + (\cos t)^2 = 1$，因此欧几里得速度为 1。
:::

::: lean exr:cur-circle-lean
:::

::: exercise exr:cur-lipschitz-rectifiable {level=3}
设$f(t) = t^2\sin(1/t)$，其中$t > 0$且$f(0) = 0$，并设$\boldsymbol{\gamma}(t) = (t, f(t))$在$[0, 1]$上。

1. 证明$f$在$[0, 1]$上可导且$|f'| \le 3$，但$f'$在 0 处不连续。
2. 证明$\boldsymbol{\gamma}$是可求长的，其长度为$L(\boldsymbol{\gamma}) \le \sqrt{10}$。
3. 同样的论证对曲线@ex:cur-non-rectifiable不成立。
:::

::: exercise exr:cur-planar-torsion {level=3}
设$\boldsymbol{\beta}$为$\mathbb{R}^3$中一条$C^3$类的单位速度曲线，满足$\kappa > 0$，且位于某个平面内，该平面的单位法向量为$\mathbf{n}$。证明$\mathbf{B} = \pm\mathbf{n}$在整个曲线上取同一个符号，并由此得出$\tau = 0$。
:::

::: exercise exr:cur-torsion-formula {level=3}
设$\boldsymbol{\gamma}$为$\mathbb{R}^3$中的一个$C^3$类正则曲线，且具有$\kappa > 0$，其速度为$v$。证明
$$ \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' = v^3 \kappa \, \mathbf{B} \quad \text{and} \quad (\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'') \cdot \boldsymbol{\gamma}''' = v^6 \kappa^2 \tau , $$
推导公式@eq:cur-torsion-formula。并用它求扭三次曲线$(t, t^2, t^3)$在$t = 0$处的扭率。
:::

::: exercise exr:cur-osculating-contact {level=3}
设$\boldsymbol{\beta}$是一条$C^3$类的单位速度平面曲线，满足$\kappa(0) > 0$。对每个$\rho > 0$，设$C_\rho$是以$\mathbf{c} = \boldsymbol{\beta}(0) + \rho\mathbf{N}(0)$为圆心、以$\rho$为半径的圆，它在$\boldsymbol{\beta}(0)$处与曲线相切。设$g(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2 - \rho^2$。

1. 证明当$s \to 0$时，$g(s) = (1 - \rho\kappa(0)) s^2 + O(s^3)$。
2. 由此可知：对密切圆$\rho = 1/\kappa(0)$，点$\boldsymbol{\beta}(s)$到$C_\rho$的距离为$s^3$阶或更低阶；对其它每个$\rho$，距离的阶恰为$s^2$。
:::

::: exercise exr:cur-polygon-error {level=3 compute=true}
设$p_n = 2n\sin(\pi/n)$为单位圆内正$n$边形的周长。

1. 证明 $2\pi - p_n = \pi^3/(3n^2) + O(n^{-4})$。
2. 以单位圆为对象，取$m = 8, 16, 32, 64$，运行@alg:arc-length，并验证多边形周长误差的$m^2$倍趋于$\pi^3/3 \approx 10.34$。
3. 对@sec:cur-arc-length中的椭圆表做同样的处理。$m^2$倍误差在那里也大致是常数吗？
:::

::: exercise exr:cur-four-vertex {level=4 source=mukhopadhyaya1909}
$C^3$类平面曲线的顶点是指有向曲率的导数为0的点。

1. 证明：不是圆的椭圆恰有四个顶点，即其两条轴的端点。
2. 设$\boldsymbol{\beta}$是一条长度为$L$的闭单位速度平面曲线，具有$k > 0$，其轨迹围成一个凸区域。证明$\int_0^L k'(s) \, ds = 0$和$\int_0^L k'(s) \, \boldsymbol{\beta}(s) \, ds = \mathbf{0}$。
3. 证明四顶点定理：这样的曲线至少有四个顶点。
:::
