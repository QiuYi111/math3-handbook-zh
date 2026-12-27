---
title: 好核
---

三个性质使得与$f$的卷积收敛到$f$。

::: definition def:fejr-good-kernel (近似恒等)
圆上可积函数组成的序列$(K_n)_{n \ge 0}$称为**近似恒等**，或**好核序列**，如果

1. 对每个$n$，都有$\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \, dt = 1$；
2. 存在数$A$，使得对每个$n$，都有$\frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, dt \le A$；
3. 对每个$\delta \in (0, \pi)$，当$n \to \infty$时，$\int_{\delta \le |t| \le \pi} |K_n(t)| \, dt \to 0$。

同样的说法也适用于族$(K_r)_{0 \le r < 1}$，只需把$n \to \infty$换成$r \to 1$。
:::

::: lean def:fejr-good-kernel
:::

如果每个$K_n \ge 0$都非负，那么由性质1和$A = 1$可推出性质2。

N5第8.3节介绍过这样一个族，即泊松核$P_r$（@prop:harm-kernel-properties）；第8.4节曾预告，傅里叶级数中也会出现这种模式。N6在$\mathbb{R}^n$上对伸缩的情形（@prop:ldiff-approximate-identity）证明了这一点。下一个定理是圆上的情形。

对于圆上的函数$f$和实数$t$，记$\tau_t f(\theta) = f(\theta - t)$，并记$\lVert g \rVert_p = \big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |g|^p \big)^{1/p}$。

::: theorem thm:fejr-good-kernel (与好核的卷积) {lean="none: Mathlib has no good kernels on the circle and no convolution on the circle"}
设$(K_n)$是好核，其性质2中的界为$A$。

1. 如果$f$有界且可积，并在$\theta$处连续，那么$K_n * f(\theta) \to f(\theta)$。
2. 如果$f$在圆周上连续，那么$K_n * f \to f$一致成立。
3. 如果$1 \le p < \infty$且$f \in L^p(\mathbb{T})$，那么$\lVert K_n * f - f \rVert_p \to 0$。
4. 如果每个$K_n$都是偶函数，而$f$有界且可积，并在$\theta$处有单侧极限，那么$K_n * f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$。
:::

::: proof
由性质1，$f(\theta) = \frac{1}{2\pi} \int K_n(t) f(\theta) \, dt$，因此
$$ K_n * f(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \big( f(\theta - t) - f(\theta) \big) \, dt . $$ {#eq:fejr-good-difference}

第1部分。令$\varepsilon > 0$，选取$\delta \in (0, \pi)$，使得当$|t| < \delta$时$|f(\theta - t) - f(\theta)| < \varepsilon$。在$|t| = \delta$处将@eq:fejr-good-difference分成两段。内段由性质2至多为$\varepsilon A$，外段至多为$\frac{2 \lVert f \rVert_\infty}{2\pi} \int_{\delta \le |t| \le \pi} |K_n|$，而由性质3，外段趋于$0$。因此对每个$\varepsilon > 0$，都有$\limsup_n |K_n * f(\theta) - f(\theta)| \le \varepsilon A$。

第2部分。圆周上的连续函数$f$是一致连续的，因此第1部分中对每个$\theta$都可以取同一个$\delta$，且该界不依赖于$\theta$。

第3部分。令$\omega(t) = \lVert \tau_t f - f \rVert_p^p$。设$F$是$f$的周期延拓乘以$[-2\pi, 2\pi]$的指示函数，则对$|t| \le \pi$，有$\omega(t) \le \frac{1}{2\pi} \int_{\mathbb{R}} |F(x - t) - F(x)|^p \, dx$，因此由@prop:lsp-translation，当$t \to 0$时$\omega(t) \to 0$。此外$\omega(t) \le 2^p \lVert f \rVert_p^p$。

对于$p > 1$，设$q$为共轭指数，并写出$|K_n| = |K_n|^{1/p} |K_n|^{1/q}$。在@eq:fejr-good-difference中应用Hölder不等式，对每个$\theta$得
$$ |K_n * f(\theta) - f(\theta)|^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, |f(\theta - t) - f(\theta)|^p \, dt , $$
这对$p = 1$也同样成立。对$\theta$取平均，并利用Tonelli定理交换积分次序：
$$ \lVert K_n * f - f \rVert_p^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, \omega(t) \, dt . $$
如同第1部分，在$|t| = \delta$处分割，其中当$|t| < \delta$时$\omega < \varepsilon$，且$\omega$有界；上极限至多为$A^p \varepsilon$。

第4部分。由于$K_n$是偶函数，$\frac{1}{2\pi} \int_0^\pi K_n = \frac12$，而对@eq:fejr-symmetric作折叠可得
$$ K_n * f(\theta) - c = \frac{1}{2\pi} \int_0^\pi K_n(t) \varphi(t) \, dt , \qquad c = \tfrac12 \big( f(\theta+) + f(\theta-) \big) , $$
其中$\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$。现在当$t \to 0+$时$\varphi(t) \to 0$，且$|\varphi| \le 4 \lVert f \rVert_\infty$，因此第1部分的论证适用。
:::

在圆周上，$\cos^2 \frac{t}{2}$取代了Landau核中的$1 - t^2$（@eq:sw-landau，@fig:fejr-good-kernel）。

::: example ex:fejr-landau-kernel (圆周上的Landau核)
设$V_n(t) = \kappa_n \cos^{2n} \frac{t}{2}$，其中选择$\kappa_n > 0$，使$V_n$的均值为$1$。在计算均值的积分中，令$s = \sin \frac{t}{2}$。则$dt = 2 \, ds / \sqrt{1 - s^2} \ge 2 \, ds$，因此利用@eq:sw-landau中的$c_n$，得
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \cos^{2n} \frac{t}{2} \, dt \ge \frac{1}{2\pi} \int_{-1}^{1} (1 - s^2)^n \, 2 \, ds = \frac{1}{\pi c_n} > \frac{1}{\pi \sqrt n} $$
由@lem:sw-landau-kernel的第2部分。因此$\kappa_n < \pi \sqrt n$。$V_n$为正，且均值为$1$，而对$\delta \le |t| \le \pi$，
$$ V_n(t) \le \pi \sqrt n \, \cos^{2n} \frac{\delta}{2} \to 0 , $$
因为$\cos \frac{\delta}{2} < 1$。因此$V_n$是好核。由于$\cos^2 \frac{t}{2} = \frac{1}{4} (2 + e^{it} + e^{-it})$，$V_n$和$V_n * f$是次数为$n$的三角多项式，而@thm:fejr-good-kernel的第2部分再次证明了@cor:sw-trigonometric。
:::

::: figure fig:fejr-good-kernel {fig=n8-fejr-good-kernel width=0.95}
(a) 圆周上的Landau核$V_5$、$V_{20}$和$V_{80}$，峰值分别为$\kappa_5 = 4.06$、$\kappa_{20} = 7.98$和$\kappa_{80} = 15.88$；带区$|t| < 0.5$用阴影标出。(b) 当$\delta = 0.5$、$\delta = 0.25$且$n \le 60$时，带区$\frac{1}{2\pi} \int_{\delta \le |t| \le \pi} V_n$外的量。对每个$\delta$，它趋于$0$，而$\delta$越小，趋于它就越慢。
:::

::: check chk:fejr-good-kernels
1. 证明$K_n = (n + 1) \mathbf{1}_{[0, 2\pi/(n+1)]}$是好核序列。$K_n * f$是三角多项式吗？
2. 为什么当$K_n \ge 0$时，性质2可由性质1推出？
3. 好核的哪个性质对$K_n(t) = 1 + 2 \cos nt$不成立？
:::
