---
title: 平滑
---

平滑滤波器应取什么权重？需要满足两个性质：滤波器应是离散乘积形式，以便快速计算；且不应偏向某个方向。

::: theorem thm:imgp-gaussian (积与旋转) {lean="none: the characterization of the Gaussian by product form and rotation invariance needs a functional equation for continuous functions on the plane, which has no short proof from Mathlib"}
设$h \colon \mathbb{R}^2 \to \mathbb{R}$连续且可积。假设$h(x, y) = p(x) \, q(y)$对两个函数$p, q \colon \mathbb{R} \to \mathbb{R}$成立，且$h$在绕$0$旋转下不变。则$h = 0$，否则存在$c \ne 0$和$a > 0$，使得
$$ h(x, y) = c \, e^{-a(x^2 + y^2)} . $$
:::

::: proof
假设 $h(0,0) = p(0) q(0) = 0$。若 $p(0) = 0$，则 $h(0, y) = 0$ 对所有 $y$ 成立，且若 $q(0) = 0$，则 $h(x, 0) = 0$ 对所有 $x$ 成立。在两种情况下，$h$ 在过 $0$ 的直线上是 $0$。这条直线与以 $0$ 为圆心的每一个圆相交，且 $h$ 在每个圆上为常数。因此 $h = 0$。

现在设 $c = h(0,0) \ne 0$ 和 $g = h/c$。由于 $p(x) q(y) \, p(0) q(0) = p(x) q(0) \, p(0) q(y)$，我们有 $g(x, y) = g(x, 0) \, g(0, y)$。设 $\psi(t) = g(\sqrt t, 0)$ 对于 $t \ge 0$。函数 $g$ 仅依赖于点到 $0$ 的距离，所以 $g(x, y) = \psi(x^2 + y^2)$。该乘积变为
$$ \psi(s + t) = \psi(s) \, \psi(t) \qquad (s, t \ge 0) , \qquad \psi(0) = 1 . $$ {#eq:imgp-functional}
函数$\psi$连续，且处处不为$0$：若$\psi(t) = 0$，则$\psi(\frac t2)^2 = 0$，于是对所有$n$都有$\psi(2^{-n} t) = 0$，这与$\psi(0) = 1$矛盾，也与连续性矛盾。所以$\psi(t) = \psi(\frac t2)^2 > 0$。

于是$\ell = \log \psi$连续，且满足$\ell(s + t) = \ell(s) + \ell(t)$。这给出对全体整数$n$成立的$\ell(nt) = n \ell(t)$，进而对有理数$r \ge 0$成立$\ell(r) = r \ell(1)$，再由连续性对一切实数$r \ge 0$成立。取$a = -\ell(1)$得到$h(x, y) = c \, e^{-a(x^2 + y^2)}$。若$a \le 0$，则$|h| \ge |c|$处处成立，且$h$不可积。所以$a > 0$。
:::

该定理讨论平面上的函数。在网格上，旋转没有确切意义，我们改用采样的高斯函数。宽度为$s$的**高斯滤波器**在整数$|k| \le r$处的权重为$e^{-k^2/(2s^2)}$，其中$r$是$3s$向上取整的整数。将这些权重除以它们的总和，再沿行和列进行滤波。当$s = 1$时，它们为
$$ 0.0044, \quad 0.0540, \quad 0.2420, \quad 0.3991, \quad 0.2420, \quad 0.0540, \quad 0.0044 . $$

## 所有宽度一并处理

在平面上，设$G_s(x) = \frac{1}{2\pi s^2} e^{-|x|^2/(2s^2)}$对$s > 0$成立。其积分为$1$，其变换为$e^{-2\pi^2 s^2 |\xi|^2}$，这可从@thm:ftr-gaussian推出。两个这样的变换之积仍是同类的变换，其中$s^2 = s_1^2 + s_2^2$。所以
$$ G_{s_1} * G_{s_2} = G_{\sqrt{s_1^2 + s_2^2}} $$ {#eq:imgp-semigroup}
由@thm:ftr-convolution和@cor:ftr-injective，先得几乎处处成立；又因两边都连续，故处处成立。先后以宽度$3$和$4$进行平滑，等于以宽度$5$平滑。宽度的平方相加，所以$t = \frac12 s^2$是一种自然的计时。

::: proposition prop:imgp-scale-space (平滑求解热方程) {lean="none: the heat equation for the Gaussian smoothing needs differentiation under the integral sign on the plane and the limit as t tends to 0, which Mathlib does not give as a short proof"}
设$f \colon \mathbb{R}^2 \to \mathbb{R}$有界且连续，并设$u(x, t) = (G_s * f)(x)$在$t > 0$时满足$s = \sqrt{2t}$。则：

1. $\frac{\partial u}{\partial t} = \Delta u$对$t > 0$成立，且对每个$x$，当$t \to 0$时$u(x, t) \to f(x)$；
2. $u(\cdot, t)$的最小上界不超过$f$的最小上界，且不随$t$增大而增大。
:::

::: proof
设 $H_t = G_{\sqrt{2t}} = \frac{1}{4\pi t} e^{-|x|^2/(4t)}$。求导得
$$ \frac{\partial H_t}{\partial t} = \Big( \frac{|x|^2}{4t^2} - \frac1t \Big) H_t = \Delta H_t . $$ {#eq:imgp-heat}
对$t$在$(0, \infty)$的紧区间内以及$x$在有界集合中，$H_t(x - y)$的一阶和二阶导数都被$y$的一个可积函数所界。由于$f$有界，可以在积分号下求导。因此$u$满足该方程。作代换$y = x - \sqrt t \, z$得
$$ u(x, t) = \int_{\mathbb{R}^2} f(x - \sqrt t \, z) \, H_1(z) \, dz , $$ {#eq:imgp-mean-value}
由@thm:mct-dominated，它趋于$f(x)$。

在第二部分中，$u(x, t)$是以总和为$1$的正权值对$f$的值取的平均，所以它至多不超过$f$的最小上界。对于$t' > t$，函数$u(\cdot, t')$是由@eq:imgp-semigroup和@thm:fub-fubini对$u(\cdot, t)$进行平滑得到的，因为$f$有界，同样的论证适用。
:::

族$u(\cdot, t)$、$t \ge 0$（$u(\cdot, 0) = f$）是图像$f$的**尺度空间**。细节最先消失。对$f$和$-f$应用第二部分，平滑不会使任何点比最亮的点更亮，也不会比最暗的点更暗。该命题对较小的局部极大值没有任何说明。

::: check chk:imgp-gaussian
1. 函数$e^{-|x| - |y|}$是乘积形式。它破坏了@thm:imgp-gaussian中的哪一个假设？
2. 一张图像已按宽度$5$平滑。再用哪个宽度能得到总宽度$13$？
3. 如果$f$是常数，@prop:imgp-scale-space对$u$说明了什么？
:::
