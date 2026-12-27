---
title: 练习
---

::: exercise exr:dep-gronwall-2u {level=1}
设$u$在$[0, 1]$上连续，且$u(t) \le 1 + \int_0^t 2u(s) \, ds$。证明$u(t) \le e^{2t}$。找出一个使等式成立的函数，以及一个满足前提条件的函数$u \ge 0$，使得$u(1) = 0$。
:::

::: exercise exr:dep-variational-square {level=1}
写出沿解$x(0) = \xi$的变分方程$x' = x^2$，求解它，并将其结果与$\xi$中$\varphi_t(\xi) = \xi/(1 - t\xi)$的导数进行比较。
:::

::: exercise exr:dep-divergence {level=1}
计算每个场的散度，并判断其流动是否保持面积。

1. $x' = y$, $y' = -x^3$.
2. $x' = x - xy$, $y' = -y + xy$.
3. $x' = -x + y^2$, $y' = -2y$.
:::

::: exercise exr:dep-linear-lambda {level=2}
考虑$x' = -x$、$y' = \lambda y$，且$(x, y)(0) = (\xi, \eta)$。求该解、它关于$(\xi, \eta)$的导数以及它关于$\lambda$的导数。验证$\lambda$中的导数满足@eq:dep-parameter-variational。
:::

::: exercise exr:dep-initial-time {level=2}
设$\mathbf{f}$属于类$C^1$，且$\mathbf{x}(t; t_0, \boldsymbol{\xi})$是满足$\mathbf{x}(t_0) = \boldsymbol{\xi}$的解。证明$\partial \mathbf{x} / \partial t_0 = -X(t)\, \mathbf{f}(t_0, \boldsymbol{\xi})$，其中$X$满足变分方程且具有$X(t_0) = I$。验证$x' = tx$的公式。
:::

::: exercise exr:dep-volume-rate {level=2}
设$\mathbf{f}$在$W$上属于类$C^1$，且$D$如@prop:dep-volume所述。证明$\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$。
:::

::: exercise exr:dep-rk4-lipschitz {level=2}
设$\mathbf{f}$在$\mathbf{y}$上满足 Lipschitz 条件，Lipschitz 常数为$L$。证明经典龙格-库塔方法的增量函数也满足 Lipschitz 条件，Lipschitz 常数为$\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$。
:::

::: exercise exr:dep-euler-local {level=2}
对于$y' = y$、$y(0) = 1$上欧拉法的局部误差$\tau(t, h)$，求出其精确值。证明在 t=$t = 1$处，以$h = 1/N$作步长计算的全局误差为$e - (1 + h)^{1/h}$，且当$h$较小时，该误差约为$\tfrac12 e h$。与@thm:dep-global-error比较。
:::

::: exercise exr:dep-heun-global {level=2}
对于$y' = -y$、$y(0) = 1$上欧根法在$[0, 1]$上的情形：求$\boldsymbol{\Phi}$和$\Lambda$，证明局部误差至多为$\tfrac16 h^3$，并给出@thm:dep-global-error关于$h = 0.1$的界。计算$t = 1$处$h = 0.1$的真实误差。
:::

::: exercise exr:dep-damped {level=2}
对于$x'' + cx' + kx = 0$，将其写成关于$(x, x')$的系统，求$\det D\varphi_t$。面积为$1$的初始状态圆盘在$c = 0.5$的流作用下移动。问它在$t = 4$时的面积是多少？答案是否依赖于$k$？
:::

::: exercise exr:dep-second-variation {level=2}
设$f$在$\mathbb{R}$上属于类$C^2$，设$x(t; \xi)$是$x' = f(x)$、$x(0) = \xi$的解，并设$X = \partial x/\partial \xi$。证明$Y = \partial^2 x/\partial \xi^2$是$Y' = f'(x) Y + f''(x) X^2$的解，且满足$Y(0) = 0$。对$f(x) = x^2$取@exr:dep-variational-square的情形验证这一点。
:::

::: exercise exr:dep-order-compute {level=2 compute=true}
使用@alg:dep-order（函数`Order`）测量经典龙格-库塔方法对$[0, 10]$上的单摆问题，从$(1, 0)$出发并在$n = 50, 100, 200, 400$下计算的阶数。然后测量它对$y' = \sqrt{t}$、$y(0) = 0$在$[0, 1]$上的阶数，并解释结果。
:::

::: exercise exr:dep-lean {level=2 lean=true}
在 Lean 中使用 Mathlib，由`norm_le_gronwallBound_of_norm_deriv_right_le`证明：在$[0, b]$上满足$\lVert f(0) \rVert \le 1$和$\lVert f'(x) \rVert \le 2 \lVert f(x) \rVert$的函数$f$满足$\lVert f(x) \rVert \le e^{2x}$。再由`discrete_gronwall`证明：满足$u_{n+1} \le (1 + h) u_n + C$且$u_0 = 0$时，有$u_n \le nCe^{nh}$。
:::

::: lean exr:dep-lean
:::

::: exercise exr:dep-gronwall-zero {level=3}
设$u \ge 0$在$[a, b]$上连续，且$u(t) \le \int_a^t \beta(s) u(s) \, ds$，其中$\beta \ge 0$连续。证明$u = 0$。利用此结果，不用压缩映射原理，证明：对于局部利普希茨的$\mathbf{f}$，$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$的解唯一。
:::

::: exercise exr:dep-abel {level=3}
设$y_1$和$y_2$是$y'' + p(t) y' + q(t) y = 0$的解，其中$p$和$q$连续。用@lem:dep-det证明朗斯基行列式$w = y_1 y_2' - y_1' y_2$满足$w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$。由此推出$w$要么恒不为$0$，要么恒为$0$。
:::

::: exercise exr:dep-variable-steps {level=3}
使用阶数为$p$、常数为$C$和$\Lambda$的@thm:dep-global-error法，采用变步长$h_k = t_{k+1} - t_k \le h$，并以精确初值开始，证明$\lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le (C h^p / \Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big)$。
:::

::: exercise exr:dep-gronwall-paper {level=4 source=gronwall1919}
兰兰的笔记@gronwall1919使用了以下引理：若函数$z$在区间$[x_0, x_0 + h]$和$0 \le z(x) \le \int_{x_0}^x \big( M z(s) + A \big) \, ds$上连续，且具有常数$M, A \ge 0$，则$0 \le z(x) \le A h e^{Mh}$。从@cor:dep-gronwall-affine推导出该引理，并说明其推论给出了更优的界。然后解释该引理如何对笔记中研究的差商$\big(\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu)\big)/\Delta\mu$进行约束。
:::

::: exercise exr:dep-order-three {level=4 source=hairer1993}
含三个斜率的方法满足$c = (0, \tfrac13, \tfrac23)$、$a_{21} = \tfrac13$、$a_{31} = 0$、$a_{32} = \tfrac23$和$b = (\tfrac14, 0, \tfrac34)$。利用@prop:dep-rk4-order的条件和[@hairer1993第II.2节]，证明其阶数为$3$而非$4$。然后将其应用于$y' = \lambda y$，并将$R(z)$与$e^z$的泰勒多项式比较。
:::
