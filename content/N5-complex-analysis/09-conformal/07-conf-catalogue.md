---
title: 变换一览
---

莫比乌斯变换把圆盘和半平面映成圆盘或半平面。对于其他区域，我们需要其他函数：幂函数拉开和合拢角，指数函数把带状区域变成角形区域，茹科夫斯基变换把一条缝拉开。这些变换的复合可以到达许多边界简单的区域。

## 幂与扇形

设 $0 < \theta \le 2\pi$，设 $\Sigma_\theta = \{ z \ne 0 : 0 < \arg z < \theta \}$ 为张角为 $\theta$ 的开的扇形区域，其中 $\arg z$ 在 $(0, 2\pi)$ 中取值。对于 $\alpha > 0$ 且 $\alpha \theta \le 2\pi$ 的情形，幂 $z^\alpha = |z|^\alpha e^{i \alpha \arg z}$ 是复幂（@def:cps-power）的一个分支，它将 $\Sigma_\theta$ 映到 $\Sigma_{\alpha\theta}$ 上。它在该处是单射，因为 $z$ 的模和辐角由 $z^\alpha$ 的模和辐角唯一确定，而且它的导数 $\alpha z^{\alpha - 1}$ 没有零点。所以 $z \mapsto z^{\pi/\theta}$ 将 $\Sigma_\theta$ 共形映到 $\mathbb{H}$ 上。例如 $z^2$ 将第一象限映到 $\mathbb{H}$ 上，主平方根将 $\mathbb{C} \setminus (-\infty, 0]$ 映到右半平面上。

## 指数与带状区域

由@prop:cps-exp-strip，指数函数把带状区域$\{ 0 < \operatorname{Im} z < \pi \}$映到$\mathbb{H}$上。水平线$\operatorname{Im} z = t$映到射线$\arg w = t$上，竖直线段$\operatorname{Re} z = s$映到半圆$|w| = e^s$上。左半边带状区域$\{ \operatorname{Re} z < 0, \ 0 < \operatorname{Im} z < \pi \}$映到$\mathbb{D}$的上半部分上。@fig:conf-exp-strip显示了这两种情形。逆映射是对数函数的分支（@def:cps-branch-log），而$\operatorname{Log}$将$\mathbb{H}$映到带状区域上。

::: figure fig:conf-exp-strip {fig=n5-conf-exp-strip width=0.66 panels=2}
(a) 带状区域$0 < \operatorname{Im} z < \pi$，连同直线$\operatorname{Im} z = k\pi/6$和线段$\operatorname{Re} z = s$（$s = -1.5, -1, -0.5, 0, 0.5$）。左半带被涂上阴影。(b) 它们在$e^z$下的像：角度为$k\pi/6$的射线和半径为$e^s$的半圆，从$0.223$到$1.649$。左半带映到上半圆盘（涂阴影）。
:::

## 正弦与半条带

正弦函数将半带 $P = \{ -\frac{\pi}{2} < \operatorname{Re} z < \frac{\pi}{2}, \ \operatorname{Im} z > 0 \}$ 保形地映射到 $\mathbb{H}$。为了看到这一点，将 $\sin z = \frac{1}{2i} (e^{iz} - e^{-iz})$ 写成一个复合映射。映射 $\zeta = e^{iz}$ 将 $P$ 映射到 $\mathbb{D}$ 的右半部分，因为 $|e^{iz}| = e^{-\operatorname{Im} z} < 1$ 和 $\arg e^{iz} = \operatorname{Re} z$。转动 $\eta = -i\zeta$ 将 $\mathbb{D}$ 的右半部分映射到 $\mathbb{D}$ 的下半部分。然后
$$ \sin z = \frac12 \Big( \eta + \frac1\eta \Big) , $$ {#eq:conf-sine-joukowski}
下一个命题表明，$\eta \mapsto \eta + \frac1\eta$将$\mathbb{D}$的下半部分映射到$\mathbb{H}$。$P$的边映射到射线$(-\infty, -1]$和$[1, \infty)$，线段$[-\frac{\pi}{2}, \frac{\pi}{2}]$映射到$[-1, 1]$。

## 兰兰的映射

::: proposition prop:conf-joukowski (兰兰映射) {lean="none: this library has only the condition for two points with the same image, not the images of the regions and circles"}
**兰兰映射** $J(z) = z + \frac1z$具有以下性质。

1. 当且仅当$J(z) = J(w)$或$z = w$或$zw = 1$。
2. $J$将$\{ |z| > 1 \}$共形映射到$\mathbb{C} \setminus [-2, 2]$，并且它将$\mathbb{D} \setminus \{0\}$共形映射到同一区域。
3. 对于$r > 0$、$r \ne 1$，圆$|z| = r$映射到半轴为$r + \frac1r$和$|r - \frac1r|$、焦点为$\pm 2$的椭圆上。单位圆映射到线段$[-2, 2]$，且被覆盖两次。
4. $J$将$\mathbb{D}$的下半部分映射到$\mathbb{H}$。
:::

::: proof
1. $J(z) - J(w) = (z - w) \big( 1 - \frac{1}{zw} \big)$.
2. 由第1部分可知，$J$在$|z| > 1$和$0 < |z| < 1$上是单射的，因为在$z \ne w$处$zw = 1$不可能成立。其导数$1 - \frac{1}{z^2}$仅在$\pm 1$处为零。设$w \in \mathbb{C}$。方程$J(z) = w$的解是$z^2 - wz + 1 = 0$的根，这些根的乘积为$1$。若一个根$e^{it}$位于单位圆上，则$w = 2 \cos t \in [-2, 2]$成立。因此对于$w \notin [-2, 2]$，一个根在圆外，一个在圆内。
3. 对于$z = r e^{it}$，$J(z) = (r + \frac1r) \cos t + i (r - \frac1r) \sin t$。具有这些半轴的椭圆，其焦点为$\pm c$，距离为$c^2 = (r + \frac1r)^2 - (r - \frac1r)^2 = 4$。
4. 对于$r < 1$和$-\pi < t < 0$，$r - \frac1r$和$\sin t$均为负数，因此$\operatorname{Im} J(z) > 0$。$\mathbb{H}$上的每一个点在$\mathbb{D}$中都有一个原像，且根据此符号规则，该原像位于下半部分。
:::

@fig:conf-joukowski展示了圆和射线。射线$\arg z = t$指向双曲线的支臂$\frac{u^2}{4\cos^2 t} - \frac{v^2}{4\sin^2 t} = 1$，且具有相同的焦点。经过$-1$且包含$1$的圆会映射到一条在$-2$处有尖点的闭合曲线。这些是@fig:conf-opening的翼型轮廓。

::: figure fig:conf-joukowski {fig=n5-conf-joukowski width=0.66 panels=2}
(a) 圆 $|z| = 1.2, 1.5, 2$ 与单位圆，以及在角度 $k\pi/6$ 处的射线。 (b) 在 $J(z) = z + \frac1z$ 作用下的像：具有半轴 $2.033$、$2.167$、$2.5$ 和 $0.367$、$0.833$、$1.5$ 的椭圆，所有椭圆的焦点为 $\pm 2$，线段 $[-2, 2]$（粗线）以及双曲线的支。
:::

## 复合映射

::: example ex:conf-half-disc (半圆盘映射到半平面)
设$U = \{ |z| < 1, \ \operatorname{Im} z > 0 \}$为上半圆盘。莫比乌斯变换$\zeta = \frac{1 + z}{1 - z}$将$-1, 0, 1$映射到$0, 1, \infty$，因此它将线段$(-1, 1)$映射到正实轴。它将弧映射为一条通过$0$和$\infty$且与实轴垂直相交的直线，点$i$被映射到点$i$。所以$\zeta$将$U$共形地映射到第一象限，而$w = \zeta^2 = \big( \frac{1 + z}{1 - z} \big)^2$将$U$共形地映射到$\mathbb{H}$。
:::

同样的步骤适用于一般情况。由两个圆弧围成、在两点相交且夹角为$\theta$的区域称为月牙形。一个莫比乌斯变换将两个端点分别映射到$0$和$\infty$，将月牙形映射为角度为$\theta$的扇形，而幂函数将该扇形映射为$\mathbb{H}$。带状区域通过指数函数映射为$\mathbb{H}$，通过莫比乌斯变换映射为圆盘。

::: check chk:conf-catalogue
1. 将扇形区域$0 < \arg z < \frac{\pi}{3}$映射到区域$\mathbb{D}$的共形映射是什么？
2. 求条带$0 < \operatorname{Im} z < \frac{\pi}{2}$在$e^z$作用下的像。
3. 求圆 $|z| = 3$ 在 $J$ 作用下的像。
:::
