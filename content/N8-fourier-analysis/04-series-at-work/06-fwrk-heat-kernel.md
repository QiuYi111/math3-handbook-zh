---
title: 圆上的热核
---

解 @eq:fwrk-heat-series 把 $f$ 的系数乘以 $e^{-n^2 t}$。由 @thm:fser-convolution 的第 2 部分，乘以系数相当于对函数作卷积。所以 $u(\cdot, t)$ 应当是 $f$ 与系数为 $e^{-n^2 t}$ 的函数的卷积。

## 核

::: definition def:fwrk-heat-kernel (圆上的热核)
当 $t > 0$ 时，**圆上的热核**定义为
$$ H_t(\theta) = \sum_{n \in \mathbb{Z}} e^{-n^2 t} e^{in\theta} = 1 + 2 \sum_{n=1}^{\infty} e^{-n^2 t} \cos n\theta . $$ {#eq:fwrk-heat-kernel}
:::

::: lean def:fwrk-heat-kernel
:::

该级数一致收敛，且有界 $e^{-n^2 t}$，所以 $H_t$ 连续、取实值且为偶函数。逐项积分得 $\hat H_t(n) = e^{-n^2 t}$。对 $f \in L^1(\mathbb{T})$，一致收敛也允许逐项积分：
$$ (H_t * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta - \varphi) f(\varphi) \, d\varphi = \sum_{n} e^{-n^2 t} e^{in\theta} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-in\varphi} \, d\varphi . $$
所以 $H_t * f$ 是级数 @eq:fwrk-heat-series。通俗地说，$H_t(\theta)$ 是初始时一点热量集中在 $\theta = 0$ 处的温度。@fig:fwrk-heat-kernel 画出了它。

::: figure fig:fwrk-heat-kernel {fig=n8-fwrk-heat-kernel panels=1 width=0.8}
$H_t$ 是圆上的热核，定义在 $[-\pi, \pi]$ 上，图中取了 $t = 0.01$、$0.1$ 和 $1$。峰值 $H_t(0)$ 分别为 $17.72454$、$5.60499$ 和 $1.77264$，在 $\theta = \pi$ 处的值分别为 $0.00000$、$0.00000$ 和 $0.30063$。每条曲线在圆上的平均值都为 $1$。
:::

峰值 $H_1(0) = \sum_n e^{-n^2} = 1.7726372$ 很接近 $\sqrt\pi = 1.7724539$，并且 $H_{0.01}(0)$ 和 $H_{0.1}(0)$ 与 $\sqrt{\pi/t}$ 在所示的全部数字上都一致。第 7 章用泊松求和公式证明了 $\sum_n e^{-n^2 t} = \sqrt{\pi/t} \sum_k e^{-\pi^2 k^2/t}$。在 $t = 1$ 处，项 $k = \pm 1$ 增加了相对量 $2 e^{-\pi^2} = 0.00010$。

## 好核

::: proposition prop:fwrk-heat-kernel-good (圆上的热核是好核) {lean="none: Mathlib has no heat kernel on the circle and no good kernels"}
当 $t \to 0$ 时，族 $(H_t)_{t > 0}$ 是一族好核。这里用的是 @def:fejr-good-kernel 的定义，只是把 $n \to \infty$ 换成了 $t \to 0$。更准确地说，对每个 $t > 0$：

1. $\frac{1}{2\pi} \int_{-\pi}^{\pi} H_t = 1$;
2. $H_t \ge 0$，因此 $\frac{1}{2\pi} \int_{-\pi}^{\pi} |H_t| = 1$；
3. 对 $0 < \delta < \pi$，$\int_{\delta \le |\theta| \le \pi} H_t(\theta) \, d\theta \le \frac{2\pi (1 - e^{-t})}{1 - \cos\delta}$，当 $t \to 0$ 时它趋于 $0$。
:::

::: proof
第 1 部分就是 $\hat H_t(0) = 1$。

第 2 部分：对 $N \ge 0$，由 @prop:fejr-fejer-formula，费耶尔核 $F_N$ 是满足 $F_N \ge 0$ 的三角多项式。它的系数可求和，因为只有有限多个非零。由 @thm:fwrk-heat 的第 3 部分，初始为 $F_N$ 的温度 $H_t * F_N$ 至少为 $\min F_N \ge 0$。又 $H_t * F_N = F_N * H_t$；并且由 @thm:fejr-fejer，因为 $H_t$ 连续，当 $N \to \infty$ 时 $F_N * H_t \to H_t$ 一致成立。所以 $H_t \ge 0$；再由第 1 部分，$|H_t| = H_t$ 的平均值为 $1$。

第三部分：由于$1 - \cos\theta = 1 - \frac12 (e^{i\theta} + e^{-i\theta})$，系数给出
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta) (1 - \cos\theta) \, d\theta = \hat H_t(0) - \frac12 \big( \hat H_t(1) + \hat H_t(-1) \big) = 1 - e^{-t} . $$
在 $\delta \le |\theta| \le \pi$ 上，有 $1 - \cos\theta \ge 1 - \cos\delta$，并且由第 2 部分，被积函数处处至少为 $0$。所以 $(1 - \cos\delta) \frac{1}{2\pi} \int_{\delta \le |\theta| \le \pi} H_t \le 1 - e^{-t}$。
:::

核集中在一点附近：当 $\delta = \frac12$、$t = 0.01$ 时，第 3 部分给出的界为 $0.51$，而总量为 $2\pi$。

## 每一个连续的初始温度

有了这个核，@thm:fwrk-heat 可推广到每个连续的 $f$。对 $t > 0$ 令 $u(\cdot, t) = H_t * f$，并令 $u(\cdot, 0) = f$。

1. @thm:fwrk-heat 的第 1 部分成立，这与方波的情形一样。
2. 由 @thm:fejr-good-kernel 的第 2 部分，$u(\cdot, t) \to f$ 一致成立。
3. 对实值的 $f$，有 $\min f \le u \le \max f$，因为 $H_t \ge 0$ 的平均值为 $1$。
4. @thm:fwrk-heat 第 4 部分的证明只用到 $f$ 的连续性，所以 $u$ 是唯一解。

对有界的可积函数 $f$，由 @thm:fejr-good-kernel 的第 1 部分，温度在每个连续点趋于 $f(\theta)$。由第 4 部分，在跳跃点它趋于两个单侧极限的平均值，这是因为 $H_t$ 是偶函数。所以 @fig:fwrk-heat 中的曲线在 $w$ 的跳跃点处经过 $0$。

## 热传导法中的魏尔斯特拉斯定理

在 @exr:sw-heat 中，N3 沿用了魏尔斯特拉斯本人对逼近定理的证明，它在直线上用核 $e^{-x^2/s}$ 把函数磨光。同样的想法用在圆周上，就得到三角形式。设 $f$ 在 $\mathbb{T}$ 上连续，且 $\varepsilon > 0$。选取 $t$，使 $|H_t * f - f| < \varepsilon$ 处处成立。$H_t * f$ 的系数 $e^{-n^2 t} \hat f(n)$ 可求和，所以由 @thm:fser-absolute-convergence，它的部分和一致收敛于它。满足 $|P - H_t * f| < \varepsilon$ 的部分和 $P$ 是满足 $|P - f| < 2\varepsilon$ 的三角多项式。

::: check chk:fwrk-heat-kernel
1. 计算 $\hat H_t(n)$，并用它证明对 $s, t > 0$ 有 $H_s * H_t = H_{s + t}$。
2. 为什么@prop:fwrk-heat-kernel-good的第3部分需要$H_t \ge 0$？
3. 对 $f(\theta) = \cos 2\theta$ 求 $H_t * f$。
:::
