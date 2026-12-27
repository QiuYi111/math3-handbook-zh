---
title: 菲涅耳积分
---

菲涅耳积分$\int_0^\infty \cos(x^2) \, dx$和$\int_0^\infty \sin(x^2) \, dx$来自光学的衍射。被积函数当$x \to \infty$时不趋于$0$，而是振荡得越来越快，但积分收敛。一个张角为$\frac{\pi}{4}$的扇形把它们化为高斯积分。@exr:cint-fresnel曾概述过这一计算，这里我们给出完整推导。

## 扇形

设 $R > 0$。扇形路径依次沿 $[0, R]$、弧 $A_R(\theta) = R e^{i\theta}$（其中 $0 \le \theta \le \frac{\pi}{4}$）而行，再沿经过 $e^{i\pi/4}$ 的射线返回 $0$，如图 @fig:res-sector 所示。在射线 $z = t e^{i\pi/4}$ 上，有 $z^2 = i t^2$，因此 $e^{-z^2} = e^{-it^2} = \cos(t^2) - i \sin(t^2)$。

::: figure fig:res-sector {fig=n5-res-sector width=0.5}
扇形路径含 $R = 2$：线段 $[0, R]$，从 $R$ 到 $R e^{i\pi/4}$ 的弧，以及返回 $0$ 的射线。在弧 $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ 上，$e^{-4} \approx 0.018$ 在 $\theta = 0$ 处取值，并在 $\theta = \frac{\pi}{4}$ 处增大到 $1$。在射线 $e^{-z^2}$ 上，其模为 $1$。
:::

::: proposition prop:res-fresnel (菲涅尔积分) {lean="none: the Fresnel integrals are not in Mathlib; the proof is long"}
$$ \int_0^\infty \cos(x^2) \, dx = \int_0^\infty \sin(x^2) \, dx = \frac12 \sqrt{\frac{\pi}{2}} = \sqrt{\frac{\pi}{8}} \approx 0.6267 . $$
:::

::: proof
函数 $e^{-z^2}$ 是整函数，因此根据柯西定理（@thm:cint-cauchy-disc），它沿扇形的积分等于 $0$：
$$ \int_0^R e^{-x^2} \, dx + \int_{A_R} e^{-z^2} \, dz - e^{i\pi/4} \int_0^R e^{-it^2} \, dt = 0 . $$
在弧上，$|e^{-z^2}| = e^{-R^2 \cos 2\theta}$。函数$\cos 2\theta$在$[0, \frac{\pi}{4}]$上是凹的，因此它位于其弦的上方，$\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$。故此
$$ \Big| \int_{A_R} e^{-z^2} \, dz \Big| \le \int_0^{\pi/4} e^{-R^2 (1 - 4\theta/\pi)} R \, d\theta = \frac{\pi}{4R} \big( 1 - e^{-R^2} \big) < \frac{\pi}{4R} . $$
当 $R \to \infty$ 时，第一个积分趋于 $\frac{\sqrt\pi}{2}$（@thm:gaussian-integral），第二个积分趋于 $0$。因此第三项有极限，且
$$ \int_0^\infty e^{-it^2} \, dt = \frac{\sqrt\pi}{2} e^{-i\pi/4} = \frac{\sqrt\pi}{2\sqrt2} (1 - i) . $$
实部得到$\int_0^\infty \cos(t^2) \, dt$，虚部得到$-\int_0^\infty \sin(t^2) \, dt$。
:::

该证明还表明，广义积分收敛。我们选择扇形，使其一边承载已知积分，另一边承载未知积分。仅靠长度估计无法消去弧段，因为其上界 $\frac{\pi R}{4}$ 会增长。在弧上大部分地方，被积函数都很小，正如 Jordan 引理所述。

## 当该方法失效时

本章每种方法都分三部分：与被积函数在该直线上一致的 $z$ 的函数、包含该直线的闭曲线，以及消去其余曲线部分的估计。每一部分都可能失效。

- 被积函数可能没有有用的全纯延拓。函数 $\frac{1}{1 + |x|^3}$ 不是某个全纯函数在直线上的限制，因为 $|x|$ 不是。它在 $\mathbb{R}$ 上的积分是 $\int_0^\infty \frac{dx}{1 + x^3}$ 的两倍，这可由角度为 $\frac{2\pi}{3}$ 的扇形算出（@exr:res-sector-cubic）。
- 延拓可能在偏离直线的方向上增长。函数 $\frac{\sin z}{z}$ 是整函数，但 $|\sin z|$ 的增长与 $\frac12 e^{|y|}$ 同阶，弧上的积分不趋于 $0$。函数 $\frac{e^{iz}}{z}$ 关于 @prop:res-dirichlet-integral 修复了这个问题。
- 曲线可能给不出新的方程。函数 $e^{-z^2}$ 是整函数，所以任何闭曲线上的积分都给出 $0$。在半圆上，弧积分不趋于 $0$，因为 $|e^{-z^2}| = e^{-R^2 \cos 2\theta}$ 在 $\theta = \frac{\pi}{2}$ 附近很大。在矩形上，上边又承载未知积分，如 @prop:res-gaussian-fourier 所述。因此，高斯积分本身来自 N1 中的极坐标，围道方法把它当作已知条件使用。

Mitrinović 与 Kečkić 的著作 [@mitrinovic1984] 汇集了许多该方法确实能处理的积分与级数，以及适用于它们的曲线。

::: check chk:res-fresnel
1. 为什么@prop:res-fresnel中的扇形具有角度$\frac{\pi}{4}$？
2. 证明 $\cos 2\theta \ge 1 - \frac{4\theta}{\pi}$ 在 $[0, \frac{\pi}{4}]$ 上成立。
3. 若扇形角度为 $\frac{\pi}{2}$，会出什么问题？
:::
