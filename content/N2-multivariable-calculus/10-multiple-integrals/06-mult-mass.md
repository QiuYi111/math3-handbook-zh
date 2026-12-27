---
title: 面积、体积和质量
---

区域上的积分将小部分的贡献相加 $f(\mathbf{x}) \, v(R)$，每一个小方块对应一个贡献 $R$。以这种方式由小部分构成的每一项量都是积分。用 $f = 1$ 可以得到平面区域的面积或立体的体积。用 $f$ 和密度可以得到质量。

设一块薄板占据平面中的区域$D$，$\rho(x, y) > 0$是它的密度，即单位面积的质量。围绕点$(x, y)$的小矩形$R$的质量接近$\rho(x, y) \, v(R)$。这些质量之和是$\rho$的黎曼和，因此薄板的质量为$m = \iint_D \rho \, dA$。对于$\mathbb{R}^3$中的立体也一样，只是用单位体积的质量。

## 质心

当针尖位于板的质心正下方时，板放在针尖上不会倒下。对于一根杆上位于点$x_1$和$x_2$的两个质量$m_1$和$m_2$，平衡点$\bar x$满足$m_1 (x_1 - \bar x) + m_2 (x_2 - \bar x) = 0$，因此$\bar x = (m_1 x_1 + m_2 x_2)/(m_1 + m_2)$。对于一块板，这个和变成一个积分。

::: definition def:centre-of-mass (质心)
设$D \subseteq \mathbb{R}^n$为乔丹可测的，其面积为$v(D) > 0$，设$\rho$在$D$的闭包上连续且为正。$D$以密度$\rho$的质量为$m = \int_D \rho$。$D$的**质心**是点$\bar{\mathbf{x}}$，其坐标为
$$ \bar x_i = \frac{1}{m} \int_D x_i \, \rho(\mathbf{x}) \, d\mathbf{x} , \qquad i = 1, \dots, n . $$
当$\rho$为常数时，$\bar{\mathbf{x}}$与$\rho$无关，它是$D$的质心。
:::

::: lean def:centre-of-mass
:::

这个定义说明，对每个$i$，$\int_D (x_i - \bar x_i) \rho(\mathbf{x}) \, d\mathbf{x} = 0$：板在每条通过$\bar{\mathbf{x}}$且平行于某一坐标轴的直线上都保持平衡。积分$\int_D x_i \rho$是板关于平面$x_i = 0$的力矩。质心是一个平均值：$\bar x_i$是坐标$x_i$在$D$上的平均值$\frac{1}{v(D)} \int_D x_i$。

对称性可以省去计算。假设$D$和$\rho$在反射$x_1 \mapsto -x_1$下不变。那么$\mathbf{x}$与其镜像点对$\int_D x_1 \rho$的贡献相互抵消，所以$\bar x_1 = 0$。对于第二类区域，这就是把奇函数在$[-q, q]$上的积分为0这一事实用于内层积分。

::: example ex:mult-half-disc (半圆盘的中心)
设$D = \{(x, y) : x^2 + y^2 \le 1, \ y \ge 0\}$具有密度1。其面积为$\pi/2$，等于单位圆盘面积的一半。它关于$x \mapsto -x$对称，因此$\bar x = 0$。它是第一类区域，其$g = 0$和$h(x) = \sqrt{1 - x^2}$，所以
$$ \iint_D y \, dA = \int_{-1}^1 \Big( \int_0^{\sqrt{1 - x^2}} y \, dy \Big) dx = \int_{-1}^1 \frac{1 - x^2}{2} \, dx = \frac23 . $$
因此$\bar y = \frac{2/3}{\pi/2} = \frac{4}{3\pi} \approx 0.424$。质心位于半圆盘中间高度$\frac12$的下方，因为半圆盘靠近底部更宽，如@fig:mult-centre-of-mass所示。
:::

::: figure fig:mult-centre-of-mass {fig=n2-centre-of-mass width=0.5}
半圆盘$x^2 + y^2 \le 1$、$y \ge 0$及其质心$(0, 4/(3\pi)) \approx (0, 0.424)$。这种形状的板可以沿虚线在刀刃上保持平衡。
:::

## 惯性矩

绕轴转动的物体会抵抗其转速的变化。质量为$\rho \, v(R)$、到轴距离为$r$的小块，在物体以角速度$\omega$转动时以速度$r\omega$运动，因此其动能为$\frac12 \rho \, v(R) \, r^2 \omega^2$。对所有小块求和得到$\frac12 I \omega^2$，其中$I$是下面的积分。

::: definition def:moment-of-inertia (惯性矩)
设$D$和$\rho$如@def:centre-of-mass所述，设$r(\mathbf{x})$为$\mathbf{x}$到一条固定直线（轴）的距离。$D$关于该轴的**惯性矩**是
$$ I = \int_D r(\mathbf{x})^2 \, \rho(\mathbf{x}) \, d\mathbf{x} . $$
:::

::: lean def:moment-of-inertia
:::

对于$xy$平面内的平板，取通过原点且垂直于平板的轴，则$r^2 = x^2 + y^2$。

::: example ex:mult-rectangle-inertia (一块矩形板)
设$D = [-a, a] \times [-b, b]$的密度为1，因此质量为$m = 4ab$。关于通过中心且垂直于板的轴，
$$ I = \iint_D (x^2 + y^2) \, dA = 2b \int_{-a}^a x^2 \, dx + 2a \int_{-b}^b y^2 \, dy = \frac{4ab}{3} (a^2 + b^2) = \frac{m}{3} (a^2 + b^2) . $$
对于$a = b$的正方形板，$I = \frac23 m a^2$。
:::

::: check chk:mult-mass
1. 求顶点为$(0, 0)$、$(1, 0)$和$(0, 1)$的三角形的重心。
2. 一个正方形板 $[0, 1]^2$ 的密度为 $\rho(x, y) = x + y$。求其质量及其质心。
:::
