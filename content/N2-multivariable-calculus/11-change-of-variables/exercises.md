---
title: 练习
---

::: exercise exr:cov-polar-practice {level=1}
用极坐标计算。

1. $\iint_E \frac{dA}{x^2 + y^2}$，其中$E$是环形区域$1 \le x^2 + y^2 \le 4$。
2. 在单位圆盘$D$上计算$\iint_D \sqrt{x^2 + y^2} \, dA$。
3. $\int_0^1 \int_0^{\sqrt{1 - x^2}} (x^2 + y^2)^{3/2} \, dy \, dx$。先画出区域。
:::

::: exercise exr:cov-space-practice {level=1}
用柱坐标或球坐标计算。

1. 在抛物面$z = x^2 + y^2$与平面$z = 4$之间的立体体积。
2. 计算$\iiint_B (x^2 + y^2 + z^2) \, dV$，区域是球$B$：以原点为中心，半径为 2。
3. $\iiint_H z \, dV$ 在单位球的上半部分，由此得到 $H$ 的质心，即 $H$ 的质心。
:::

::: exercise exr:cov-linear-practice {level=1}
设$T$为顶点为$(0, 0)$、$(2, 1)$、$(3, 3)$和$(1, 2)$的平行四边形。将$T$表示为单位正方形在某个矩阵作用下的像，并计算$\iint_T (x + y) \, dA$。
:::

::: exercise exr:cov-jacobian-practice {level=1}
计算下列每个映射的雅可比行列式。

1. $(u, v) \mapsto (u + v, u - v)$在$\mathbb{R}^2$上。
2. $(r, \theta) \mapsto (a r \cos\theta, b r \sin\theta)$，其中 $a, b > 0$。
3. $(u, v) \mapsto (e^u \cos v, e^u \sin v)$在$\mathbb{R}^2$上。其雅可比行列式恒不为零。该映射在$\mathbb{R}^2$上是一对一的吗？在带状区域$\mathbb{R} \times (-\pi, \pi)$上是一对一的吗？
:::

::: exercise exr:cov-triangle {level=2}
设$T$是由$x \ge 0$、$y \ge 0$、$x + y \le 1$围成的三角形。用新变量$u = x - y$、$v = x + y$计算$\iint_T e^{(x - y)/(x + y)} \, dA$。被积函数在原点无定义，但有界。先对$T$中满足$x + y \ge \delta$的部分积分，再令$\delta \to 0$。
:::

::: exercise exr:cov-rotated-square {level=2}
设$R$为顶点为$(\pi, 0)$、$(2\pi, \pi)$、$(\pi, 2\pi)$和$(0, \pi)$的正方形。用新变量$u = x - y$和$v = x + y$计算$\iint_R (x - y)^2 \sin^2(x + y) \, dA$。
:::

::: exercise exr:cov-ellipsoid {level=2}
设 $a, b, c > 0$。

1. 用映射$(r, \theta) \mapsto (ar\cos\theta, \, br\sin\theta)$计算椭圆$x^2/a^2 + y^2/b^2 \le 1$的面积，并与@ex:cov-ellipse比较。
2. 找出从单位球到椭球体$x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$的映射，并计算椭球体的体积。
3. 设$A$为一个对称正定$2 \times 2$矩阵。证明椭圆$\mathbf{x} \cdot A\mathbf{x} \le 1$的面积为$\pi / \sqrt{\det A}$。
:::

::: exercise exr:cov-ball-mass {level=2}
一颗行星是一个半径为$R$的球体，其密度从中心到表面按$\delta(\rho) = \delta_0 (1 - \rho/R)$变化。

1. 求其质量 $m$。
2. 求它绕过中心的一条轴的转动惯量$I$，并写成$I = k m R^2$的形式。把$k$与密度恒定时$\frac25$的值比较，并解释差异。
3. 求常密度下半球体$x^2 + y^2 + z^2 \le R^2$、$z \ge 0$的质心。
:::

::: exercise exr:cov-half-disc {level=2}
设$H$为半圆盘$x^2 + y^2 \le R^2$，$y \ge 0$。

1. 在极坐标系中证明$H$（密度恒定）的质心为$(0, \frac{4R}{3\pi})$。
2. 将$H$绕$x$轴旋转。它扫出一个半径为$R$的球体。验证球体的体积为$2\pi \bar y A$，其中$A$是$H$的面积，$\bar y$是其质心的高度。
3. 设$D$是半平面$y \ge 0$中的紧致的Jordan可测集，设$S$是当$D$绕$x$轴旋转时所形成的立体。使用关于$x$轴的柱坐标，证明$v(S) = 2\pi \bar y \, v(D)$。这是帕普斯定理。
:::

::: exercise exr:cov-ball-recursion {level=3}
本题通过两种其他方法求出单位球在$\mathbb{R}^n$中的体积$\omega_n$。

1. 用超平面$x_n = t$切割球体。证明$\omega_n = \omega_{n-1} W_n$，其中$W_n = \int_{-1}^1 (1 - t^2)^{(n-1)/2} \, dt$。
2. 利用$t = \sin s$以及N1的积分$\int_0^{\pi/2} \cos^k s \, ds$，计算$W_n$并验证@thm:volume-ball对$n \le 5$成立。
3. 证明$\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$，由@eq:cov-ball-recursion归纳，结合$\Gamma(x + 1) = x \, \Gamma(x)$和$\Gamma(\frac12) = \sqrt\pi$。
4. 设$g \colon [0, \infty) \to [0, \infty)$连续，且衰减得足够快。接受公式$\int_{\mathbb{R}^n} g(\lVert \mathbf{x} \rVert) \, d\mathbf{x} = n\omega_n \int_0^\infty g(r) \, r^{n-1} \, dr$：半径为$r$的球壳面积为$n \omega_n r^{n-1}$（@rem:cov-sphere-area）。把它用于$g(r) = e^{-r^2}$和@eq:cov-gauss-standard，第三次求出$\omega_n$。
:::

::: exercise exr:cov-gaussian-matrix {level=3}
1. 计算 $\iint_{\mathbb{R}^2} e^{-(2x^2 + 2xy + 5y^2)} \, dA$。
2. 设$A$为对称正定矩阵，$\mathbf{b}$是$\mathbb{R}^n$中的一个向量。通过配方法证明
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} \, e^{\mathbf{b} \cdot A^{-1}\mathbf{b} / 4} . $$
3. 设$\mathbf{X}$服从@sec:cov-gaussian中的正态分布，其均值为$\mathbf{0}$，协方差矩阵为$\Sigma$。证明函数$\mathbf{t} \mapsto \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x}$等于$e^{\mathbf{t} \cdot \Sigma \mathbf{t} / 2}$，其中$\varphi$是该分布的密度。
:::

::: exercise exr:cov-improper {level=3}
1. 证明$\iint_{\mathbb{R}^2} \frac{dA}{(1 + x^2 + y^2)^p}$有限当且仅当$p > 1$，并求出此时的值。
2. 对于哪些$p$，$\iiint_{\mathbb{R}^3} \frac{dV}{(1 + x^2 + y^2 + z^2)^p}$是有限的？
3. 设$E$为无界区域$x \ge 1$，$0 \le y \le x$。对于哪些$p$，$\iint_E (x^2 + y^2)^{-p} \, dA$是有限的？使用极坐标，并与扇形上的积分进行比较。
:::

::: exercise exr:cov-ball-monte-carlo {level=2 compute=true}
用蒙特卡洛方法估算单位球的体积 $\omega_n$（$\mathbb{R}^n$）：在立方体 $[-1, 1]^n$ 中均匀抽取 $N$ 个点，并将落在 $\lVert \mathbf{x} \rVert \le 1$ 内的点的比例乘以 $2^n$。使用 `examples/N2/cubature` 中的函数 `MonteCarlo`，该函数在球内取值为 1，球外取值为 0。

1. 对于$n = 2, 4, 6, 8, 10, 12$和$N = 10^6$，列出估计值、其标准误差、来自@thm:volume-ball的精确值以及相对误差。
2. 解释为什么相对标准误差随$n$增大而增大，也随球占立方体的份额$p = \omega_n / 2^n$变化。在 20 维中，要使相对误差为 10%，需要多少个点？
:::

::: exercise exr:cov-disc-lean {level=2 lean=true}
在 Mathlib 中，`polarCoord`是作为`ℝ × ℝ`上部分同胚的极坐标映射，`integral_comp_polarCoord_symm`是@thm:polar-integral关于整个平面上勒贝格积分的结论，即`∫ p in polarCoord.target, p.1 • f (polarCoord.symm p) = ∫ p, f p`。目标是`Set.Ioi 0 ×ˢ Set.Ioo (-π) π`。在 Lean 中证明：在`ℝ × ℝ`上的积分，被积函数在集合`{p | p.1 ^ 2 + p.2 ^ 2 < 1}`上取 1、其他地方取 0，其值为`π`。注意，Mathlib 中`ℝ × ℝ`上的范数是最大值范数，所以那里半径为 1 的球是正方形，必须用方程来写圆盘。
:::

::: lean exr:cov-disc-lean
:::

::: exercise exr:cov-full-proof {level=4 source=schwartz1954}
本题完成对@thm:change-of-variables的证明。含雅可比行列式的公式可追溯到 1841 年雅可比的工作[@jacobi1841]。用小立方体和逆映射的证明，即@sec:cov-theorem沿用的证明，接近施瓦茨 1954 年发表的证明[@schwartz1954]。

1. 设$D$紧致且乔丹可测，设$h$在$D$上连续，并在$D$外取 0。取边长为$s$的立方体网格，令$S_s$为$(\sup_C h) \, v(C)$在网格中与$D$相交的立方体$C$上的和。证明：$S_s \to \int_D h$当$s \to 0$时成立。分两种情况处理：位于$D$内部的立方体，以及与$\partial D$相交的立方体。
2. 证明：对微分同胚$\boldsymbol{\Phi} \colon U \to V$和紧集$D \subseteq U$，有$\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$。
3. 证明：对立方体$C$和矢量$\mathbf{p}$，它在矩阵$T$下的像满足$v\big( \mathbf{p} + T(C) \big) = |\det T| \, v(C)$。说明为什么平移不改变体积。
4. 写出@thm:change-of-variables的完整证明，包含第1至第3部分的结果、@lem:cov-near-parallelogram和@cor:cov-boundary。
5. 设$\boldsymbol{\Phi}(u, v) = (u^3, v)$定义在$D = [-1, 1]^2$上。这个映射属于$C^1$类，且是一一的，但它的雅可比行列式在$D$内的直线$u = 0$上为 0，所以@thm:change-of-variables不适用。验证@eq:cov-formula对$f = 1$仍然成立，并说明把$D$分成两部分时，如何用@cor:cov-boundary对每个连续函数$f$得到结论。
:::

## 讨论一下

- 一元情形下，代换法则有带符号的因子$\varphi'(t)$，而变量替换定理有$|\det J_{\boldsymbol{\Phi}}|$，不带符号。向朋友解释为什么符号消失了。
- 映射$(u, v) \mapsto (e^u \cos v, e^u \sin v)$的雅可比行列式从不为 0，但它不是一一的。它违反了定理中的哪条假设？如果忽略这一点，公式会出什么问题？
- $\mathbb{R}^{20}$中的单位球占据其外接立方体的不到一千万分之一。谈谈这对计算机用随机点搜索 20 个参数空间意味着什么。
- 给只懂直角坐标的人讲$dA = r \, dr \, d\theta$中的因子$r$，并画一幅极坐标矩形的图。
- 小项目：写一个程序，用蒙特卡洛方法计算椭圆面积、球体体积，以及$e^{-x^2 - y^2}$在圆盘上的积分。把结果与本章的精确值放在一起显示。
