---
title: 柱坐标与球坐标
---

在空间中，具有对称轴的立体在柱坐标系下较简单，球体、圆锥和壳体在球坐标系下较简单。两者都是从第五章已知的雅可比行列式出发的变量替换。

## 柱坐标系

柱坐标映射$\mathbf{C}(r, \theta, z) = (r\cos\theta, \, r\sin\theta, \, z)$的雅可比行列式为$r$（@eq:chain-cylindrical）。@thm:polar-integral的证明可以原样适用，只是多了一个变量$z$。若$E$是紧的、若尔当可测的集合$D$（其点$(r, \theta, z)$满足$r \ge 0$）在$\mathbf{C}$下的像，且$\mathbf{C}$在$D$的内部上是一一的，则
$$ \iiint_E f \, dV = \iiint_D f(r\cos\theta, \, r\sin\theta, \, z) \, r \, dr \, d\theta \, dz . $$ {#eq:cov-cylindrical}
@fig:cov-cylindrical-element展示了带有侧边$\Delta r$、$r \, \Delta\theta$和$\Delta z$的小圆柱形盒子。

::: figure fig:cov-cylindrical-element {fig=n2-cylindrical-element width=0.6}
一个小型圆柱体盒子：点$r \le \rho \le r + \Delta r$、$\theta \le \phi \le \theta + \Delta\theta$和$z \le \zeta \le z + \Delta z$。它的侧面是$\Delta r$，大约为$r \, \Delta\theta$和$\Delta z$，因此它的体积大约是$r \, \Delta r \, \Delta\theta \, \Delta z$。
:::

::: example ex:cov-cylinder-inertia (一个实心圆柱体)
设$E$为密度恒为$\rho_0$、质量为$m = \rho_0 \pi R^2 H$的实心圆柱体$x^2 + y^2 \le R^2$、$0 \le z \le H$。其关于$z$轴（@def:moment-of-inertia）的惯性矩为
$$ I = \iiint_E (x^2 + y^2) \, \rho_0 \, dV = \rho_0 \int_0^H \int_0^{2\pi} \int_0^R r^2 \cdot r \, dr \, d\theta \, dz = \rho_0 \, H \, 2\pi \, \frac{R^4}{4} = \frac12 m R^2 . $$
一个质量相同、半径相同的薄环其转动惯量为$I = mR^2$，因为它的全部质量都距离$R$。实心圆柱的转动惯量仅为一半，因为其大部分质量靠近轴线。
:::

## 球坐标系

::: theorem thm:spherical-integral (球坐标中的积分) {lean="none: Mathlib has no spherical coordinates"}
设$0 \le a < b$、$0 \le \varphi_1 < \varphi_2 \le \pi$和$\theta_1 < \theta_2 \le \theta_1 + 2\pi$，并设$E$是盒$D = [a, b] \times [\varphi_1, \varphi_2] \times [\theta_1, \theta_2]$在球面映射$\mathbf{S}$（@def:spherical-map）下的像。那么，对于在$E$上连续的每个函数$f$，
$$ \iiint_E f \, dV = \int_{\theta_1}^{\theta_2} \int_{\varphi_1}^{\varphi_2} \int_a^b f\big( \mathbf{S}(\rho, \varphi, \theta) \big) \, \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta . $$ {#eq:cov-spherical}
:::

::: proof
映射$\mathbf{S}$在$\mathbb{R}^3$上是$C^1$类函数，其雅可比行列式为$\rho^2 \sin\varphi$（@prop:chain-spherical-determinant）。在$D$的内点处，有$\rho > 0$和$0 < \varphi < \pi$，因此行列式为正。该映射在那里是一一对应的：$\rho$是到原点的距离，$\varphi$是从$z$轴正方向量起的角度，位于$(0, \pi)$内。角度$\theta$由点在$(x, y)$平面上的投影（非原点）确定，只差$2\pi$的整数倍。因此@cor:cov-boundary适用，对盒$D$（@cor:mult-iterated）用菲比尼定理就得到累次积分。
:::

当$\rho$在两个$(\varphi, \theta)$的连续函数之间取值时，同样的证明也成立。@fig:cov-spherical-element展示了这个因子：一个小球面盒的三条边长分别为$\Delta\rho$、$\rho \, \Delta\varphi$（沿经线）和$\rho\sin\varphi \, \Delta\theta$（沿纬线），如第5章所述。

::: figure fig:cov-spherical-element {fig=n2-spherical-element width=0.6}
一个小球面盒，即由$\rho$、$\varphi$和$\theta$分别落在小区间内的点组成的集合。它的三条边长分别是：沿从原点出发的射线方向为$\Delta\rho$，沿经线方向为$\rho \, \Delta\varphi$，沿半径为$\rho\sin\varphi$的纬圆方向为$\rho \sin\varphi \, \Delta\theta$。它的体积约为$\rho^2 \sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$。
:::

::: example ex:cov-ball-volume (球的体积)
以原点为中心、半径为$R$的球是$[0, R] \times [0, \pi] \times [0, 2\pi]$的像。它的体积是
$$ \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot 2 \cdot \frac{R^3}{3} = \frac43 \pi R^3 . $$
中间因子是$\int_0^\pi \sin\varphi \, d\varphi = 2$。
:::

::: example ex:cov-cone (一个冰淇淋锥)
设$E$为单位球中位于$\varphi \le \pi/6$的锥体（绕$z$轴正方向）内的部分。它的体积是
$$ \int_0^{2\pi} \int_0^{\pi/6} \int_0^1 \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 2\pi \cdot \Big( 1 - \frac{\sqrt3}{2} \Big) \cdot \frac13 \approx 0.2806 . $$
在柱坐标系中，这个立体需要分成两部分，因为它顶部是球面，侧面是圆锥面。
:::

::: example ex:cov-ball-inertia (球的惯性矩)
一个半径为$R$、密度均匀、质量为$m$的实心球，其密度为$\rho_0 = 3m/(4\pi R^3)$。在球坐标系中，到$z$轴的平方距离为$x^2 + y^2 = \rho^2 \sin^2\varphi$，所以
$$ I = \rho_0 \int_0^{2\pi} \int_0^\pi \int_0^R \rho^2 \sin^2\varphi \cdot \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = \rho_0 \cdot 2\pi \cdot \frac43 \cdot \frac{R^5}{5} = \frac25 m R^2 , $$
因为$\int_0^\pi \sin^3\varphi \, d\varphi = \frac43$。同质量、同半径的实心球比空心球沿斜面滚得快，因为它用于转动的动能更少。
:::

## 空间中的奇点

在壳体$\varepsilon \le \rho \le 1$上的函数$\rho^{-p} = (x^2 + y^2 + z^2)^{-p/2}$的积分
$$ \int_0^{2\pi} \int_0^\pi \int_\varepsilon^1 \rho^{-p} \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi \int_\varepsilon^1 \rho^{2 - p} \, d\rho . $$
当$\varepsilon \to 0$时，若且仅若$p < 3$，其极限为有限值。点质量的引力势与$1/\rho$成正比，其力与$1/\rho^2$成正比。两者在点附近均有有限积分，因此密度有界的实心物体在其内部任意点的引力势和引力均为有限值。

::: check chk:cov-spherical
1. 用柱坐标系求固体$x^2 + y^2 \le z \le 1$的体积。
2. 计算$\iiint_B (x^2 + y^2 + z^2) \, dV$在单位球$B$上的积分。
3. 求壳体$1 \le \rho \le 2$在$0 \le \varphi \le \pi/2$时的体积。
:::
