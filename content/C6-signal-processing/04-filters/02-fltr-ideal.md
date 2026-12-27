---
title: 理想低通滤波器
---

## 盒函数的抽头

::: definition def:fltr-ideal (理想低通滤波器) {lean="none: this library has only the function by which the filter multiplies, not the filter as a system"}
设$0 < \omega_c < \pi$。截止频率为$\omega_c$的**理想低通滤波器**是$\ell^2$上的一个有界系统：它把$\hat x$乘以周期为$2\pi$的函数$m$，其中当$\lvert \omega \rvert \le \omega_c$时$m(\omega) = 1$，当$\omega_c < \lvert \omega \rvert \le \pi$时$m(\omega) = 0$。
:::

这是@thm:ltis-multiplier中的系统之一。它的脉冲响应以$m$的傅里叶系数为样本：
$$ h[n] = \frac{1}{2\pi} \int_{-\omega_c}^{\omega_c} e^{in\omega}\, d\omega = \frac{\sin \omega_c n}{\pi n} \quad (n \ne 0), \qquad h[0] = \frac{\omega_c}{\pi} . $$ {#eq:fltr-ideal-taps}
当$\omega_c = \frac{\pi}{2}$时，抽头在$0$处为$\frac12$，然后向两侧依次为$\frac1\pi, 0, -\frac{1}{3\pi}, 0, \frac{1}{5\pi}, \dots$。

::: proposition prop:fltr-ideal (理想滤波器能做什么，不能做什么) {lean="none: Mathlib has the Fourier basis of L^2 of the circle, but the Lean files do not identify l^2 signals with L^2 of the circle, which the ideal filter as an orthogonal projection needs"}
理想低通滤波器具有截止频率$\omega_c$，是$\ell^2$在几乎对所有满足$\omega_c < \lvert \omega \rvert \le \pi$的$\omega$上，具有$\hat x(\omega) = 0$的信号$x$上的正交投影。它既非因果也非稳定。
:::

::: proof
乘以$m$恰好保留这个集合中的信号。对一般的$x$，$Tx$和$x - Tx$的变换分别是$m \hat x$和$(1 - m) \hat x$。若$y$属于该集合，则$\hat y = m \hat y$，所以$(1 - m) \hat x$和$\overline{\hat y}$的乘积是$0$。由帕塞瓦尔恒等式，$x - Tx$与$y$正交，因此$T$是投影。

滤波器不是因果的，因为$h[-1] = \frac{\sin \omega_c}{\pi} > 0$。假设它稳定，那么由@thm:ltis-stability得$h \in \ell^1$，于是$\hat h$是连续函数的一致极限，所以连续。但$\hat h = m$几乎处处成立，而没有任何连续函数在$m$的跳跃点附近几乎处处与它一致。
:::

理想滤波器需要整个记录，包括未来部分。延迟无济于事，因为抽头会延伸至$-\infty$。

## 因果滤波器无法抹去一个频带

能否有另一个因果滤波器在某个频带上恰好等于$0$？在单个频率上这很容易：三个邻点的平均能抹去$\frac{2\pi}{3}$。但在一个区间上这是不可能的。

::: theorem thm:fltr-causal-gap (因果稳定滤波器没有零点间隙) {lean="none: Mathlib has no theorem that a causal l^1 filter whose response vanishes on an interval is 0, which needs the boundary uniqueness of functions in the Hardy space"}
设$h \in \ell^1$，且当$n < 0$时$h[n] = 0$。若在一个正长度的区间内，对所有$\omega$都有$\hat h(\omega) = 0$，则$h = 0$。
:::

::: proof
令$F(z) = \sum_{n \ge 0} h[n]\, z^n$。该级数在$\lvert z \rvert \le 1$上一致收敛。因此$F$在闭圆盘上连续，在开圆盘$\mathbb{D}$内全纯，且$F(e^{-i\omega}) = \hat h(\omega)$。由假设，在圆周的一段开弧上$F = 0$。

有限个这样的旋转副本就能覆盖整个圆周，如图@fig:fltr-rotations所示。因此存在角度$\theta_1, \dots, \theta_m$，使得对每个满足$\lvert z \rvert = 1$的$z$，数$e^{i\theta_j} z$中总有一个落在该弧上。于是乘积
$$ G(z) = F(e^{i\theta_1} z)\, F(e^{i\theta_2} z) \cdots F(e^{i\theta_m} z) $$
在整个圆周上$0$。它也在闭圆盘上连续，并在$\mathbb{D}$内全纯。设$G(z) = \sum_{n \ge 0} g_n z^n$定义在$\mathbb{D}$上。对$0 < r < 1$，我们逐项积分，得到
$$ g_n r^n = \frac{1}{2\pi} \int_0^{2\pi} G(re^{it})\, e^{-int}\, dt . $$
对于$r \to 1$，函数$G(re^{it})$在$G(e^{it}) = 0$上一致收敛。所以$g_n = 0$对所有$n$成立，且$G = 0$在$\mathbb{D}$中。

现在每个$z \in \mathbb{D}$都是其中一个$m$因子的零点。这个圆盘是不可数的，因此某个因子在$\mathbb{D}$中有不可数多个零点。圆盘$\lvert z \rvert \le 1 - \frac1k$、$k = 2, 3, \dots$覆盖了$\mathbb{D}$。其中有一个包含无穷多个这些零点，且它们在其中有一个聚点。由@thm:cif-identity可知，该因子在$\mathbb{D}$中是$0$的。于是$F = 0$，并且它的所有系数$h[n]$都是$0$的。
:::

::: figure fig:fltr-rotations {fig=c6-fltr-rotations width=0.8}
@thm:fltr-causal-gap的证明。 (a) 单位圆上使$F$为零的弧段。 (b) 四个旋转后的副本覆盖整个圆。
:::

所以@def:fltr-specification中的阻带误差$\delta_s$必须为正。

## 截短抽头

我们仍可从理想抽头出发，保留满足$\lvert n \rvert \le K$的项，把它们延迟$K$步。结果是一个有$2K + 1$个抽头的因果滤波器。延迟之前，它的响应是实函数
$$ A_K(\omega) = \frac{\omega_c}{\pi} + \frac{2}{\pi} \sum_{n=1}^{K} \frac{\sin \omega_c n}{n} \cos n\omega , $$ {#eq:fltr-cut}
即盒函数$m$的部分傅里叶和。在跳跃点附近，部分和表现出吉布斯现象。

::: example ex:fltr-gibbs (超调不会消失)
设$\omega_c = \frac{\pi}{2}$。盒函数为$m(\omega) = \frac12 + \frac12 w\big(\omega + \frac{\pi}{2}\big)$，其中$w$是方波，它在$(0, \pi)$上的取值为$1$，在$(-\pi, 0)$上的取值为$-1$。所以@thm:fejr-gibbs恰好给出了$A_K$的最大值。当$K$为偶数时，最大值取在$\omega = \frac{\pi}{2} - \frac{\pi}{K}$处。21、101 和 401 个抽头时，峰值分别为$1.0912$、$1.0896$和$1.0895$（@fig:fltr-gibbs）。它们的极限是
$$ \frac12 + \frac1\pi \int_0^\pi \frac{\sin t}{t}\, dt = 1.08949 . $$

抽头越多，过冲越靠近跳跃点，但并不会变小。由对称性，阻带中也是如此。所以无论有多少个抽头，截止频率附近的衰减都保持在 21 dB。
:::

::: figure fig:fltr-gibbs {fig=c6-fltr-gibbs width=1}
截止频率为$\frac{\pi}{2}$的理想低通滤波器，截到（a）21、（b）101 和（c）401 个抽头时的响应$A_K$。圆点标出最大值。
:::

其他截止频率得到相同的极限。第 4.4 节到第 4.6 节用三种方式放弃了陡峭的边缘，用的都是对称抽头，所以我们先来看对称性。

::: check chk:fltr-ideal
1. 计算理想低通滤波器的抽头$h[0], h[1], h[2], h[3]$，截止频率为$\frac{\pi}{3}$。
2. 截止频率为$\frac{\pi}{2}$的理想滤波器对$x[n] = \delta[n]$返回什么信号？它保留了多少能量？
3. 为什么@thm:fltr-causal-gap不与理想低通滤波器的存在相矛盾？哪种稳定但非因果的滤波器存在零点间隙？
:::
