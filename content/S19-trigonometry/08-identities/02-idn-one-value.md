---
title: 一个值确定其余值
---

假设我们已知$\sin t = \frac35$。勾股恒等式给出$\cos^2 t = 1 - \frac{9}{25} = \frac{16}{25}$，因此$\cos t$是$\frac45$或$-\frac45$。一个值不能确定另一个值，如@fig:idn-quadrants(a)所示：单位圆上有两个点的高度为$\frac35$。$t$所在的象限决定了哪一个为$P(t)$。

::: figure fig:idn-quadrants {fig=s19-idn-quadrants width=0.95}
(a) 单位圆上正弦为$\frac35$的两个点。(b) 直线$y = 2x$与单位圆相交的两个点；两者的正切值都为 2。
:::

## 由正弦或余弦得出

::: proposition prop:idn-from-sine (余弦来自正弦)
对每一个实数 $t$，
$$ \cos t = \sqrt{1 - \sin^2 t} \quad \text{if } \cos t \ge 0, \qquad \cos t = -\sqrt{1 - \sin^2 t} \quad \text{if } \cos t < 0 . $$
同样地，$\sin t = \pm\sqrt{1 - \cos^2 t}$，带有$\sin t$的符号。
:::

::: proof
由 @eq:idn-pythagorean 得 $\cos^2 t = 1 - \sin^2 t$。对数 $c$，有 $\sqrt{c^2} = |c|$。所以 $|\cos t| = \sqrt{1 - \sin^2 t}$，而 $\cos t$ 是这个根取 $\cos t$ 的符号。
:::

$\cos t$ 的符号由象限决定：余弦在第一、第四象限为正，在第二、第三象限为负。正弦在第一、第二象限为正。

::: example ex:idn-from-sine (从正弦)
设 $\sin t = \frac35$ 与 $\frac{\pi}{2} < t < \pi$。求 $\cos t$ 和 $\tan t$。

点$P(t)$位于第二象限，所以$\cos t < 0$。因此$\cos t = -\sqrt{1 - \frac{9}{25}} = -\frac45$，且$\tan t = \frac{3/5}{-4/5} = -\frac34$。
:::

::: example ex:idn-from-cosine (从余弦)
设 $\cos t = -\frac{5}{13}$ 与 $\pi < t < \frac{3\pi}{2}$。求 $\sin t$ 和 $\tan t$。

在第三象限，正弦为负。所以$\sin t = -\sqrt{1 - \frac{25}{169}} = -\sqrt{\frac{144}{169}} = -\frac{12}{13}$，且$\tan t = \frac{-12/13}{-5/13} = \frac{12}{5}$。正切在第三象限为正，这是正确的。
:::

也有一个利用三角形的快速方法。画一个直角三角形，其锐角为$\alpha$，且$\cos\alpha = \frac{5}{13}$：邻边为5，斜边为13，对边为$\sqrt{169 - 25} = 12$。然后由@def:rtt-trig可得$\sin\alpha = \frac{12}{13}$和$\tan\alpha = \frac{12}{5}$。角$\alpha$是$t$的参考角，符号由象限决定。

## 由正切求

::: proposition prop:idn-from-tan (由正切求正弦和余弦)
设$t$为一个实数，满足$\cos t \ne 0$，且设$m = \tan t$。则
$$ \cos^2 t = \frac{1}{1 + m^2}, \qquad \sin^2 t = \frac{m^2}{1 + m^2}, \qquad \sin t = m\cos t . $$
:::

::: proof
第一个方程是@eq:idn-tangent。第三个是定义$\tan t = \frac{\sin t}{\cos t}$。把定义两边平方，再利用第一个方程：$\sin^2 t = m^2\cos^2 t = \frac{m^2}{1 + m^2}$。
:::

正切以周期$\pi$重复，$P(t)$和$P(t + \pi)$是圆上关于圆心对称的两点。因此，正切只把$P(t)$确定到这两个点之间的选择，如图@fig:idn-quadrants(b)所示。仍需由象限决定取哪一个。

::: example ex:idn-from-tan (由正切求)
设 $\tan t = 2$ 与 $\pi < t < \frac{3\pi}{2}$。求 $\sin t$ 和 $\cos t$。

由@prop:idn-from-tan，得$\cos^2 t = \frac{1}{5}$。在第三象限$\cos t < 0$，因此$\cos t = -\frac{1}{\sqrt5} = -\frac{\sqrt5}{5}$。然后$\sin t = 2\cos t = -\frac{2\sqrt5}{5}$。检验：$\frac15 + \frac45 = 1$。
:::

::: example ex:idn-letters (所有值均用正弦表示)
设 $0 < t < \frac{\pi}{2}$ 和 $s = \sin t$。将 $\cos t$ 和 $\tan t$ 用 $s$ 表示。

在第一象限所有值都为正，因此$\cos t = \sqrt{1 - s^2}$和$\tan t = \frac{s}{\sqrt{1 - s^2}}$。对于$s = \frac12$，这得到$\cos t = \frac{\sqrt3}{2}$和$\tan t = \frac{1}{\sqrt3}$，即$\frac{\pi}{6}$的值。
:::

::: pitfall pit:idn-root (平方根)
$\sqrt{\cos^2 t}$等于$|\cos t|$，而不是$\cos t$。对于$t = \pi$，$\sqrt{\cos^2\pi} = \sqrt{1} = 1$，但$\cos\pi = -1$。每次开平方，都要单独判断正负号，这由象限决定。
:::

::: check chk:idn-one-value
1. 设 $\cos t = \frac{8}{17}$ 与 $\frac{3\pi}{2} < t < 2\pi$。求 $\sin t$ 和 $\tan t$。
2. 设 $\tan t = -\frac34$ 与 $\frac{\pi}{2} < t < \pi$。求 $\sin t$ 和 $\cos t$。
3. 设 $\sin t = -1$。$\cos t$是什么？$\tan t$有定义吗？
:::
