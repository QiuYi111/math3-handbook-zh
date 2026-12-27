---
title: 练习
---

::: exercise exr:lagm-cart {level=1}
质量为 $m_0$ 的小车沿水平轨道无摩擦地滚动。车上挂着一个摆，摆长为 $\ell$，摆球质量为 $m$。以小车的位置 $x$ 和摆角 $q$ 为坐标，写出 $L$ 和拉格朗日方程。哪个量是常量？
:::

::: exercise exr:lagm-torus {level=1}
证明$(\theta_1, \theta_2) \mapsto (\mathbf{X}_1, \mathbf{X}_2)$中的@eq:lagm-pendulum-charts是环面$S^1 \times S^1$到双摆位形空间的一一对应（双射），并且该映射光滑，其逆也光滑。
:::

::: exercise exr:lagm-parabola {level=1}
一颗质量为$m$的珠子在竖直平面内无摩擦地沿导线$y = kx^2$滑动，以$y$为向上方向。写出$L$在坐标$x$下的表达式，并求出运动方程。
:::

::: exercise exr:lagm-count {level=1}
求位形空间的维数，并选取广义坐标。

1. 一根长度固定的杆在平面内运动。
2. 珠子在一个绕竖直轴以给定角速度转动的水平圆环上。
3. 三个点在空间中由三条杆连接。
:::

::: exercise exr:lagm-spherical {level=2}
对球面单摆，设$\kappa = \sin^2\theta\,\varphi'$为常量，由@eq:lagm-spherical得到，并设$\kappa \ne 0$。证明$\theta'' = -V'(\theta)$，其中$V(\theta) = \frac{\kappa^2}{2\sin^2\theta} - \frac{g}{\ell}\cos\theta$。求以固定角度$\theta_0$做圆周运动时的角速度$\varphi'$。为什么做这种运动需要$\theta_0 < \pi/2$？
:::

::: exercise exr:lagm-atwood {level=2}
两个质量$m_1$和$m_2$分别悬挂在一根跨过轻质、无摩擦滑轮的绳子两端。利用拉格朗日方程求出加速度。然后使用@prop:lagm-constraint-force求出绳子的张力。
:::

::: exercise exr:lagm-gauge {level=2}
证明 @prop:lagm-gauge。
:::

::: exercise exr:lagm-hoop {level=2}
证明@prop:lagm-hoop。不稳定平衡点使用@thm:phpl-energy，稳定平衡点使用@thm:lyap-stability。需谨慎处理$\Omega^2 = g/R$。
:::

::: exercise exr:lagm-lorentz {level=2}
证明@eq:lagm-charge-l具有拉格朗日方程$m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$。
:::

::: exercise exr:lagm-leave-sphere {level=2}
一个质点从半径为$\ell$的光滑球顶端附近（接近静止）开始下滑。球只能推它，不能拉它。用@eq:lagm-tension求出质点脱离球体时离顶端的角度。
:::

::: exercise exr:lagm-coordinate-free {level=3}
证明@thm:lagm-coordinate-free。从$\partial\tilde{v}^j/\partial v^i$和$\frac{d}{dt}(\partial\tilde{q}^j/\partial q^i)$出发，针对$\tilde{q} = \tau(q)$、$\tilde{v} = D\tau(q)v$。
:::

::: exercise exr:lagm-rolling-disk {level=3}
一个半径为$r$的圆盘竖直地在平面上无滑滚动。它在$M = \mathbb{R}^2 \times S^1 \times S^1$中的位置是$(x, y, \varphi, \psi)$，其中$(x, y)$是接触点，$\varphi$是滚动方向，$\psi$是滚动角。因此$x' = r\psi'\cos\varphi$和$y' = r\psi'\sin\varphi$。

1. 将允许的速度写成一个秩为$2$的分布$\mathcal{D}$，并用@thm:frb-frobenius证明它不可积。
2. 证明：在$M$上的光滑函数$f$，若沿每一条允许运动都保持不变，则该函数为常数。因此，不会从滚动中得出任何位置之间的关系式。
:::

::: exercise exr:lagm-foucault {level=3}
由@eq:lagm-frame-equation推导@eq:lagm-foucault。然后用$z = y_1 + iy_2$求解，并证明摆动平面的转动速率是$-\Omega\sin\beta$。
:::

::: exercise exr:lagm-time-energy {level=3}
设$0 < \gamma < 2$和$L = e^{\gamma t}\bigl( \frac12v^2 - \frac12q^2 \bigr)$在$\mathbb{R}$上。求运动方程。证明$E$沿任何运动都不为常量，除非$q = 0$。再证明$E + \frac{\gamma}{2}e^{\gamma t}qq'$是常量。
:::

::: exercise exr:lagm-lagrange1788 {level=4 source=lagrange1788}
在《分析力学》中，拉格朗日用一个公式得到了每一个系统的动力学。用我们的符号表示，就是
$$ \sum_{i=1}^N\bigl( m_i\mathbf{x}_i'' - \mathbf{F}_i \bigr) \cdot \delta\mathbf{x}_i = 0 $$
对于所有约束允许的位移 $\delta\mathbf{x}_i$。

1. 证明这就是@eq:lagm-dalembert。
2. 设$\delta$为曲线族$q(t, s)$关于$s$在$s = 0$处的导数，设$\delta T$和$\delta U$分别为$T$和$U$的改变量。证明
$$ \sum_i m_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \frac{d}{dt}\Bigl( \sum_i m_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i \Bigr) - \delta T . $$
3. 用广义坐标表示两边，得到拉格朗日方程。
:::

::: exercise exr:lagm-cycloid {level=4 source=huygens1673}
惠更斯证明，摆线摆的摆锤沿摆线运动时，无论振幅多大，每次摆动的时间都相同。设一个质点在$x = a(s + \sin s)$、$y = a(1 - \cos s)$、$-\pi < s < \pi$上无摩擦滑动，其中$y$轴向上。

1. 写出$L$。以弧长$\sigma = 4a\sin(s/2)$为坐标，求周期。
2. 将一个质点悬挂在长度为$4a$的细线上，从顶点$(0, 4a)$处悬挂，在两个呈$\bigl( \pm a(u - \sin u), \, a(3 + \cos u) \bigr)$形状的颊之间，细线沿一个颊缠绕并以切线方式离开该颊。证明该质点的运动轨迹位于上方的摆线$0 \le u \le \pi$上。
:::

::: exercise exr:lagm-compute {level=2 compute=true}
让两个双摆在$(\theta_1, \theta_2) = (2.5, 2)$和$(2.5 + 10^{-8}, 2)$处由静止开始。使用`RK4`和`DoublePendulum`，按步长$0.01$、$0.005$和$0.001$，求出它们的角度距离首次超过$10^{-2}$的时刻。对起点$(1, 1)$和$(1 + 10^{-8}, 1)$的情况做同样的事，直到$t = 40$。
:::

::: exercise exr:lagm-lean {level=2 lean=true}
在 Lean 中证明 $x'' = -U'(x)$的能量守恒。有用的结论是 `HasDerivAt.add`、`HasDerivAt.pow` 和 `HasDerivAt.comp`。

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  sorry
```
:::
