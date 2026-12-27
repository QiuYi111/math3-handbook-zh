---
title: 泊松核
---

平均值性质可由调和函数在圆盘边界上的值确定其在中心点的值。加权平均值则给出了圆盘内任意一点的值。我们研究单位圆盘$\mathbb{D} = D(0, 1)$；通过变量替换$z \mapsto a + Rz$，可将结果推广到任意圆盘$D(a, R)$。

## 核及其级数

设$u$在包含$\bar{\mathbb{D}}$的开集上是调和的，且对$n \in \mathbb{Z}$设$c_n = \frac{1}{2\pi} \int_0^{2\pi} u(e^{it}) e^{-int} \, dt$。下面@thm:harm-poisson-formula的证明表明
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} \qquad (0 \le r < 1) . $$ {#eq:harm-series}
将$c_n$的积分代入此和中，并在积分号下求和。乘以$u(e^{it})$的权重是$r$和$\theta - t$的函数。

::: definition def:harm-poisson-kernel (泊松核)
对于$0 \le r < 1$和$t \in \mathbb{R}$，**泊松核**是
$$ P_r(t) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{int} = \frac{1 - r^2}{1 - 2r\cos t + r^2} . $$ {#eq:harm-kernel}
:::

::: lean def:harm-poisson-kernel
:::

级数绝对收敛，因为$|r^{|n|} e^{int}| = r^{|n|}$。由$w = re^{it}$可知它是$1 + 2 \operatorname{Re} \sum_{n \ge 1} w^n = \operatorname{Re} \frac{1 + w}{1 - w}$。将分子和分母同乘以$1 - \bar w$：
$$ \frac{1 + w}{1 - w} = \frac{1 - |w|^2 + w - \bar w}{|1 - w|^2} , \qquad \operatorname{Re} \frac{1 + w}{1 - w} = \frac{1 - r^2}{1 - 2r \cos t + r^2} . $$
所以@eq:harm-kernel中的两种形式一致。对于$z = re^{i\theta}$和$\zeta = e^{it}$，这表示
$$ P_r(\theta - t) = \operatorname{Re} \frac{\zeta + z}{\zeta - z} = \frac{1 - |z|^2}{|\zeta - z|^2} . $$ {#eq:harm-kernel-complex}

::: proposition prop:harm-kernel-properties (核的性质) {lean="none: this library has only the bounds of the kernel, not its integral and its limit"}
设$0 \le r < 1$。

1. $P_r(t) > 0$、$P_r(-t) = P_r(t)$和$\frac{1 - r}{1 + r} \le P_r(t) \le \frac{1 + r}{1 - r}$，其中下界在$t = \pi$处取得，上界在$t = 0$处取得。
2. $\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r(t) \, dt = 1$.
3. 对每个$\delta \in (0, \pi)$，当$r \to 1$时，$\max_{\delta \le |t| \le \pi} P_r(t) \to 0$。
:::

::: proof
1. 分子为正，分母是$|1 - re^{it}|^2 > 0$。分母介于$(1 - r)^2$和$(1 + r)^2$之间，且$1 - r^2 = (1 - r)(1 + r)$。

2. 该级数关于$t$一致收敛，所以可以逐项积分。只有$n = 0$那一项的积分非零。

3. 对于$\delta \le |t| \le \pi$我们有$1 - 2r\cos t + r^2 = (1 - r)^2 + 2r(1 - \cos t) \ge 2r(1 - \cos \delta)$。所以$P_r(t) \le (1 - r^2)/(2r(1 - \cos \delta))$，且它趋近于$0$。
:::

@fig:harm-poisson-kernel展示了核函数。当$r \to 1$时，它保持了均值$1$，并将质量聚集在$t = 0$附近。对$P_r$的积分则提取出在$t = 0$处的值，这便是下一节的内容。

::: figure fig:harm-poisson-kernel {fig=n5-harm-poisson-kernel width=0.6}
泊松核 $P_r(t)$ 对于 $-\pi \le t \le \pi$ 和 $r = 0.5$，$0.8$ 和 $0.95$。在 $t = 0$ 处的峰值为 $3$、$9$ 和 $39$。每条曲线的平均值为 $1$，远离 $t = 0$ 时，随着 $r$ 的增大，曲线趋于 $0$。
:::

## 泊松公式

::: theorem thm:harm-poisson-formula (泊松公式)
设$u$在包含$\bar{\mathbb{D}}$的开集上是调和的。则对$0 \le r < 1$和$\theta \in \mathbb{R}$，
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$ {#eq:harm-poisson}
:::

::: proof
开集包含一个圆盘$D(0, R)$，其中$R > 1$，因为闭圆盘是紧致的。在该圆盘上，$u = \operatorname{Re} f$在$f$处全纯（@thm:harm-conjugate-exists），且当$|z| < R$时$f(z) = \sum_{n \ge 0} a_n z^n$成立。由单位圆上的@eq:cif-coefficients可知，$a_n = \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{-int} \, dt$成立。对于$n \ge 1$，圆盘上的柯西定理（@thm:cint-cauchy-disc）给出
$$ \frac{1}{2\pi} \int_0^{2\pi} f(e^{it}) e^{int} \, dt = \frac{1}{2\pi i} \oint_{|\zeta| = 1} f(\zeta) \zeta^{n - 1} \, d\zeta = 0 . $$
现在有$u = (f + \bar f)/2$。因此，当$n \ge 1$时，$c_n = a_n/2$；特别地，$c_0 = \operatorname{Re} a_0$且$c_{-n} = \bar c_n$。于是
$$ u(re^{i\theta}) = \operatorname{Re} \sum_{n \ge 0} a_n r^n e^{in\theta} = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} , $$
这就是@eq:harm-series。代入$c_n$的积分表达式：
$$ u(re^{i\theta}) = \sum_{n \in \mathbb{Z}} \frac{1}{2\pi} \int_0^{2\pi} r^{|n|} e^{in(\theta - t)} u(e^{it}) \, dt = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, u(e^{it}) \, dt . $$
$P_r(\theta - t)$关于$t$的级数一致收敛，且$u$在圆周上有界，因此可以交换求和与积分的顺序。
:::

::: lean thm:harm-poisson-formula
:::

当$r = 0$时，核为$1$，该公式就是平均值性质。当$r > 0$时，该公式对靠近$e^{i\theta}$的值赋予较大权重，对远处的值赋予较小权重。

@eq:harm-poisson的右端对圆周上的任意连续函数都有意义。我们把单位圆上的连续函数写成定义在$\mathbb{R}$上、周期为$2\pi$的连续函数$g$，使得$g(t)$是点$e^{it}$处的函数值。

::: definition def:harm-poisson-integral (泊松积分)
设$g$在$\mathbb{R}$上连续，周期为$2\pi$。其**泊松积分**是定义在$\mathbb{D}$上的函数
$$ P[g](re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, g(t) \, dt . $$
:::

::: lean def:harm-poisson-integral
:::

因此，@thm:harm-poisson-formula表明，当$g(t) = u(e^{it})$时$u = P[g]$成立。由@eq:harm-kernel-complex可知，泊松积分是实部：
$$ P[g](z) = \operatorname{Re} H[g](z) , \qquad H[g](z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{e^{it} + z}{e^{it} - z} \, g(t) \, dt . $$ {#eq:harm-herglotz}
被积函数关于$(t, z)$连续，关于$z \in \mathbb{D}$全纯。由@prop:cif-integral-holomorphic可知，$H[g]$在$\mathbb{D}$上全纯，因此由@thm:harm-real-part可知，$P[g]$在$\mathbb{D}$上调和。

证明中交换求和与积分的做法对任意连续函数$g$都成立。取$c_n = \frac{1}{2\pi} \int_0^{2\pi} g(t) e^{-int} \, dt$，可得
$$ P[g](re^{i\theta}) = \sum_{n \in \mathbb{Z}} c_n r^{|n|} e^{in\theta} . $$ {#eq:harm-poisson-series}

::: example ex:harm-poisson-cos (两个泊松积分)
1. 设$g(t) = \cos t = \frac{1}{2}(e^{it} + e^{-it})$。在@eq:harm-poisson-series中只剩$n = \pm 1$项，且$P[g](re^{i\theta}) = r\cos\theta = x$。
2. 设$g(t) = \cos^2 t = \frac{1}{2} + \frac{1}{4}(e^{2it} + e^{-2it})$。则$P[g](re^{i\theta}) = \frac{1}{2} + \frac{1}{2} r^2 \cos 2\theta = \frac{1}{2} + \frac{1}{2}(x^2 - y^2)$。
:::

::: check chk:harm-poisson
1. 计算$P_{0.5}(0)$、$P_{0.5}(\pi/2)$和$P_{0.5}(\pi)$。
2. 用@eq:harm-poisson和$u = 1$重新检验@prop:harm-kernel-properties的第2部分。
3. 设$u$在$\bar{\mathbb{D}}$附近调和，且在圆周上$0 \le u \le 1$。用两种方法证明在$\mathbb{D}$上有$0 \le u \le 1$：最大值原理和泊松公式。
:::
