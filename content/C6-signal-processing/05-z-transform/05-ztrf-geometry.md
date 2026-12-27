---
title: 极点、零点与形状
---

一张旧唱片发出 50 Hz 的嗡鸣声，这正是电源频率。我们该如何放置零点和极点，才能消除这一个音调，同时保留其他声音？

## 用尺子读出增益

::: proposition prop:ztrf-distances (由距离求增益) {lean="none: the gain and the phase from the distances to the zeros and poles need the factored transfer function on the unit circle, which has no short proof from Mathlib"}
设$H = B/A$是一个最简稳定递推，并令$b_K$为第一个并非$0$的抽头。令$\zeta_1, \dots, \zeta_{M-K}$为$\mathbb{C} \setminus \{0\}$中的零点，令$p_1, \dots, p_N$为其中的极点，每个零点或极点都按其阶数重复书写。则
$$ |\hat h(\omega)| = |b_K|\, \frac{\prod_i |e^{i\omega} - \zeta_i|}{\prod_j |e^{i\omega} - p_j|} . $$ {#eq:ztrf-distances}
:::

::: proof
将$B$和$A$看作关于$\frac1z$的多项式，分解因式：$H(z) = b_K z^{-K} \prod_i (1 - \zeta_i/z) \big/ \prod_j (1 - p_j/z)$。当$|z| = 1$时，我们有$|z^{-K}| = 1$和$|1 - \zeta/z| = |z - \zeta|$。
:::

沿单位圆从$1$（频率$0$）走到$-1$（频率$\pi$）。靠近极点时增益高，靠近零点时增益低，单位圆上的零点会消除其频率（@fig:ztrf-surface，@fig:ztrf-distances）。

::: figure fig:ztrf-surface {fig=c6-ztrf-surface width=1}
（a）$20 \log_{10} |H(z)|$的等高线，步长为 6 dB，相对于数值 1，针对$H(z) = \frac{1 - 1/z^2}{1 - 1.8 \cos(\pi/4)/z + 0.81/z^2}$。叉号：极点$0.9\, e^{\pm i\pi/4}$。圆圈：零点$\pm 1$。单位圆是粗线，0 dB 线是黑色。（b）沿单位圆的高度就是增益，单位为相对于 1 的分贝。
:::

**数字谐振器**是一种递推关系，它有一对靠近单位圆的极点，
$$ y[n] = b_0\, x[n] + 2r \cos \omega_0\; y[n-1] - r^2\, y[n-2] , \qquad 0 < r < 1 , \; 0 < \omega_0 < \pi . $$ {#eq:ztrf-resonator}
它的极点是 $re^{\pm i\omega_0}$，其冲激响应是 $b_0\, r^n\, \frac{\sin (n+1)\omega_0}{\sin \omega_0}$，是一个逐渐衰减的音调。取 $r = 0.95$、$\omega_0 = \frac{\pi}{4}$ 和 $b_0 = 1$。在 $\omega_0$ 处，距离分别为 $1 - r = 0.05$ 和 $|1 - re^{-2i\omega_0}| = \sqrt{1 + r^2} = 1.3793$。增益为 $\frac{1}{0.05 \cdot 1.3793} = 14.50$。一个尖锐的峰值需要 $r$ 靠近 $1$，然后音调缓慢衰减。

::: figure fig:ztrf-distances {fig=c6-ztrf-distances width=0.95}
$H(z) = \frac{1 - 1/z^2}{1 - 1.8 \cos(\pi/4)/z + 0.81/z^2}$的增益用距离表示。（a）点$e^{i\omega}$位于$\omega = 1$，图中画出它到两个零点（虚线）和两个极点（实线）的距离。（b）虚线长度的乘积除以实线长度的乘积，就是$\omega = 1$处（圆点）的增益。
:::

## 在 50 Hz 处设置陷波

要消除频率$\omega_0$，我们需要零点$e^{\pm i\omega_0}$。为了保留其他频率，在每个零点附近放一个极点。离这对零极点较远时，两个距离几乎相等，因而相互抵消。

::: definition def:ztrf-notch (陷波滤波器)
设$0 < \omega_0 < \pi$，$0 < r < 1$。在$\omega_0$处半径为$r$的**陷波滤波器**，就是传递函数如下的递推关系：
$$ H(z) = \frac{1 - 2\cos\omega_0\, z^{-1} + z^{-2}}{1 - 2r\cos\omega_0\, z^{-1} + r^2 z^{-2}} . $$ {#eq:ztrf-notch}
:::

::: lean def:ztrf-notch
:::

它的第一次接入是$1$，因此远离$\omega_0$的增益仅接近$1$。

::: example ex:ztrf-notch (50 Hz 处的陷波)
每秒8000个样本时，嗡鸣声对应$\omega_0 = 2\pi \cdot \frac{50}{8000} = 0.03927$。取$r = 0.99$。60 Hz 处的增益是多少？点$e^{i\omega}$到零点的距离约为$d = 2\pi \cdot \frac{10}{8000} = 0.00785$。极点位于圆内$0.01$处，因此其距离约为$\sqrt{d^2 + 0.01^2} = 0.01272$。另一个零点和另一个极点几乎相互抵消。所以增益约为$\frac{0.00785}{0.01272} = 0.618$，程序给出$0.6178$。

当$r = 0.9$时，60 Hz 处的增益仅为$0.0523$，200 Hz 处为$0.7291$。它还会削弱声音中的低音。窄陷波的代价是时间。嗡鸣声开始后，输出中含有一部分按$r^n$衰减的成分（@fig:ztrf-notch）。当$r = 0.99$时，$r^n$衰减到$1$%需要459个样本（57 ms）；当$r = 0.9$时，只需44个样本。
:::

::: figure fig:ztrf-notch {fig=c6-ztrf-notch width=1}
每秒8000个样本时，50 Hz 处的陷波。（a）$r = 0.99$（实线）和$r = 0.9$（虚线）的增益。圆点标出60 Hz处的增益$0.6178$。（b）50 Hz嗡鸣声从时间0开始，经过这两种滤波器后的输出。
:::

## 仅改变相位的滤波器

::: definition def:ztrf-all-pass (全通滤波器)
**全通滤波器**是一种稳定滤波器，对所有$\omega$都有$|\hat h(\omega)| = 1$。
:::

::: lean def:ztrf-all-pass
:::

延迟$z^{-1}$就是一个例子。其他全通滤波器把一个极点$p$与位于$1/\bar p$的零点配对，即$p$关于单位圆的镜像点。

::: proposition prop:ztrf-all-pass (全通滤波器）{lean="none: 本库仅包含（b）部分), not that the filter is all-pass"}
（a）设$|p| < 1$。下面给出的递推关系
$$ H_p(z) = \frac{z^{-1} - \bar p}{1 - p\, z^{-1}} $$ {#eq:ztrf-all-pass}
是因果全通滤波器。它的极点是$p$，当$p \ne 0$时，它的零点是$1/\bar p$。这类因子与模为$1$的常数的乘积也是全通滤波器。

（b）当$|z| > 1$时，$|H_p(z)| < 1$；当$|z| < 1$且$z \ne 0, p$时，$|H_p(z)| > 1$。

$H_p$的群延迟是$\tau(\omega) = \dfrac{1 - |p|^2}{|e^{i\omega} - p|^2} > 0$。
:::

其证明见@exr:ztrf-all-pass。在单位圆上$\bar z = z^{-1}$，所以$|z^{-1} - \bar p| = |\bar z - \bar p| = |z - p| = |1 - p z^{-1}|$。由@eq:ltis-inversion，全通滤波器保持任意信号在$\ell^2$中的能量。当$p = 0.5$时，频率$0$处的延迟是$3$个样本，频率$\pi$处的延迟是$\frac13$个样本，所以慢波比快波晚出现。

全通因子也会把零点映成镜像。如果$H$有满足$0 < |\zeta| < 1$的零点$\zeta$，那么$H \cdot H_\zeta$在相应位置有零点$1/\bar\zeta$，增益相同。

::: check chk:ztrf-geometry
1. 平均滤波器$\frac14(1 + z^{-1} + z^{-2} + z^{-3})$的零点在哪里？它会滤除哪些频率？
2. 哪个二阶实系数递推关系在频率$0$和$\pi$处的增益为$0$，且极点为$\pm 0.9i$？它在哪个频率处增益最大？
3. 一个稳定滤波器的零点为$3$。将$H$乘以一个全通因子，使该零点移到单位圆内。这个因子是什么？
:::
