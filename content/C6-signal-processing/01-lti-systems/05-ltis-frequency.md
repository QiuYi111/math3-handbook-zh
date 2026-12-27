---
title: 频率响应
---

本节计算滤波器对音调的放大倍数。

## 信号的变换

::: definition def:ltis-frequency-response (信号的变换，频率响应)
信号的[变换]{.idx}$x \in \ell^1$是函数
$$ \hat x(\omega) = \sum_{n \in \mathbb{Z}} x[n]\, e^{-in\omega}, \qquad \omega \in \mathbb{R} . $$ {#eq:ltis-transform}
对于$x \in \ell^2$，我们使用相同的公式，其中的和是在$L^2$中取极限，即$\lvert n \rvert \le N$上的和再按周期取平均。于是$\hat x$只在零测集外确定。脉冲响应为$h \in \ell^1$或$h \in \ell^2$的滤波器，其**频率响应**是函数$\hat h$。
:::

::: lean def:ltis-frequency-response
:::

对于$x \in \ell^1$，由M判别法（@thm:weierstrass-m-test），级数一致收敛，因此$\hat x$连续，且$\lvert \hat x(\omega) \rvert \le \lVert x \rVert_1$。该函数的周期为$2\pi$，所以区间$[-\pi, \pi]$已包含全部信息，最快的音调对应$\omega = \pi$。

变换就是N8中的傅里叶级数，只是指数符号相反：$x[n]$是$\hat x$的傅里叶系数，指标为$-n$。因此
$$ x[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat x(\omega)\, e^{in\omega}\, d\omega, \qquad \sum_{n} \lvert x[n] \rvert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, d\omega . $$ {#eq:ltis-inversion}
由@thm:ltwo-riesz-fischer可知，对每个$x \in \ell^2$，@def:ltis-frequency-response中的极限都存在，两个公式均成立，并且圆上$L^2$中的每个函数都恰好是某个$x \in \ell^2$的变换。圆上的范数带有因子$\frac{1}{2\pi}$，因此$\lVert x \rVert_2 = \lVert \hat x \rVert_2$。

时延变成一个大小为$1$的因子，卷积变成乘积：
$$ \widehat{Sx}(\omega) = e^{-i\omega}\, \hat x(\omega), \qquad \widehat{h * x}(\omega) = \hat h(\omega)\, \hat x(\omega) \quad \text{for } h, x \in \ell^1 . $$ {#eq:ltis-product-rule}
对于第二条规则，把$e^{-in\omega} = e^{-ik\omega} e^{-i(n-k)\omega}$代入二重和。该二重和绝对收敛，所以我们可以先对$n$求和。

## 音调是特征向量

::: proposition prop:ltis-eigenvectors (音调作为特征向量)
对于$\omega \in \mathbb{R}$，设$e_\omega[n] = e^{i\omega n}$，且设$h \in \ell^1$。

(a) $h * e_\omega = \hat h(\omega)\, e_\omega$.

(b) 若$x \ne 0$有界，$Sx = \lambda x$且$\lambda \in \mathbb{C}$，则存在$\omega \in \mathbb{R}$和$c \ne 0$，使$\lambda = e^{-i\omega}$且$x = c\, e_\omega$。

（c）如果$h$是实数，则$\hat h(-\omega) = \overline{\hat h(\omega)}$。写出$\hat h(\omega) = \lvert \hat h(\omega) \rvert\, e^{i\theta}$。输入$\cos \omega n$得到输出$\lvert \hat h(\omega) \rvert \cos(\omega n + \theta)$。
:::

::: lean prop:ltis-eigenvectors
:::

(a) 部分只有一行：$\sum_k h[k]\, e^{i\omega(n-k)} = e^{i\omega n} \sum_k h[k]\, e^{-ik\omega}$。@exr:ltis-eigenvectors要求回答另外两个部分。因此所有稳定滤波器都以音调为特征向量，特征值构成频率响应。有限的情况见@prop:fagr-circulant。在$\ell^2$上，移位算子没有特征向量，因为$e_\omega$的能量是无限的。

::: example ex:ltis-recursion-response (递归平滑器)
对于$h[n] = 0.1 \cdot 0.9^n$，$n \ge 0$，比值为$0.9\, e^{-i\omega}$的几何级数给出$\hat h(\omega) = \frac{0.1}{1 - 0.9\, e^{-i\omega}}$，与@eq:ltis-recursion-factor一致。因此$\lvert \hat h(\omega) \rvert^2 = \frac{0.01}{1.81 - 1.8 \cos \omega}$。$h$的能量为$\frac{0.01}{1 - 0.81} = \frac{1}{19}$，这也等于$\lvert \hat h \rvert^2$在一个周期内的平均值。

一般地，设滤波器@alg:ltis-filter具有$h \in \ell^1$。$h[n] = \sum_k b_k\, \delta[n-k] + \sum_j a_j\, h[n-j]$的变换给出
$$ \hat h(\omega) = \frac{\sum_{k=0}^M b_k\, e^{-ik\omega}}{1 - \sum_{j=1}^N a_j\, e^{-ij\omega}} , $$ {#eq:ltis-rational}
只要分母不为$0$。
:::

## $\ell^2$上的所有有界系统

稳定滤波器把$\hat x$乘以一个连续函数。如果只要求在$\ell^2$上有界系统，哪些函数可能出现？若函数在圆上属于$L^\infty$，则它可测、以$2\pi$为周期，并且在零测集外有界。它的范数$\lVert m \rVert_\infty$是$\lvert m \rvert$的本质上确界。

::: theorem thm:ltis-multiplier ($\ell^2$上的LTI系统是乘法。) {lean="none: Mathlib has the Fourier basis of L^2 of the circle, but not the bounded LTI systems on l^2 as multipliers by L^infinity functions with the equality of norms"}
(a) 设圆上$m \in L^\infty$。对于$x \in \ell^2$，设信号$T_m x$的变换为$m\, \hat x$。则$T_m$是$\ell^2$上的有界LTI系统，且$\lVert T_m \rVert = \lVert m \rVert_\infty$。

(b) 每个有界的线性时不变系统 $T$ 在 $\ell^2$ 上是 $T_m$，且对应唯一的 $m \in L^\infty$，即 $m = \hat h$ 具有 $h = T\delta$。
:::

::: proof
(a) 若$\hat x \in L^2$，则$m \hat x \in L^2$，所以由@thm:ltwo-riesz-fischer知$T_m x$存在。该映射是线性的。它与$S$可交换，因为$m(\omega) e^{-i\omega} \hat x(\omega) = e^{-i\omega} m(\omega) \hat x(\omega)$。由@eq:ltis-inversion得$\lVert T_m x \rVert_2 = \lVert m \hat x \rVert_2 \le \lVert m \rVert_\infty \lVert x \rVert_2$。

这个上界可以达到。令$0 < \varepsilon < \lVert m \rVert_\infty$。集合$E$由满足$\lvert m(\omega) \rvert > \lVert m \rVert_\infty - \varepsilon$的$\omega \in [-\pi, \pi]$组成，其测度为正。设信号$x$的变换在$E$上为$1$，在别处为$0$。则$x \ne 0$且$\lVert T_m x \rVert_2 \ge (\lVert m \rVert_\infty - \varepsilon) \lVert x \rVert_2$。

(b) 设$h = T\delta \in \ell^2$和$m = \hat h \in L^2$。对有限的$x$，有$Tx = \sum_k x[k]\, S^k h$。所以$Tx$的变换是$\sum_k x[k]\, e^{-ik\omega}\, m(\omega) = \hat x(\omega)\, m(\omega)$。

*函数$m$有界。* 令$C = \lVert T \rVert$，并令$g = C^2 - \lvert m \rvert^2$，它是一个可积函数。对每个有限的$x$，$\lVert Tx \rVert_2^2 \le C^2 \lVert x \rVert_2^2$表明
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} g(\omega)\, \lvert \hat x(\omega) \rvert^2\, d\omega \ge 0 . $$ {#eq:ltis-positive-mean}
固定 $\omega_0$，当 $x[k] = e^{ik\omega_0} / \sqrt{N+1}$ 成立时取 $0 \le k \le N$，否则取 $x[k] = 0$。则 $\lvert \hat x(\omega) \rvert^2 = \frac{1}{N+1} \big\lvert \sum_{k=0}^N e^{-ik(\omega - \omega_0)} \big\rvert^2$ 是 Fejér 核 $F_N(\omega_0 - \omega)$，由 @prop:fejr-fejer-formula 的第 3 部分可知。因此 @eq:ltis-positive-mean 表明 Fejér 平均 $\sigma_N g(\omega_0)$ 对所有 $N$ 和 $\omega_0$ 至少为 $0$。由 @thm:fejr-fejer 的第 2 部分可知，$\sigma_N g \to g$ 在 $L^1$ 中成立。一个子列几乎处处收敛（@thm:lsp-riesz-fischer），所以 $g \ge 0$ 几乎处处成立。因此 $\lvert m \rvert \le C$ 几乎处处成立，且 $m \in L^\infty$。

两个系统一致。$T$和$T_m$在$\ell^2$上有界，且在有限信号上相等，而有限信号在$\ell^2$中是稠密的。因此$T = T_m$。若也满足$T = T_{m'}$，则$m' = m' \hat\delta$是$T\delta$的变换，所以$m' = m$。
:::

对于$h \in \ell^1$，滤波器在$\ell^2$上的范数为$\max_\omega \lvert \hat h(\omega) \rvert \le \lVert h \rVert_1$。对于@fig:ltis-worst-input的响应，这两个数值分别是$2.793$和$3.525$。

## 一个有界但不稳定的系统

由@thm:ltis-multiplier可知，我们可以选取任意有界的$m$，甚至带有间断点的。则$h \notin \ell^1$，因为信号在$\ell^1$中的变换是连续的。

::: proposition prop:ltis-hilbert-filter (离散希尔伯特滤波器) {lean="none: the Fourier series of the discrete Hilbert filter and its norm as a system on l^2 need a computation with Fourier coefficients on the circle that Mathlib does not give as a short proof"}
当$n$为奇数时，设$h[n] = \frac{2}{\pi n}$；当$n$为偶数时，设$h[n] = 0$。于是$h \in \ell^2$，且当$0 < \omega < \pi$时$\hat h(\omega) = -i$，当$-\pi < \omega < 0$时$\hat h(\omega) = i$。系统$x \mapsto x * h$在$\ell^2$上有界，其范数为$1$。它保持每个信号的能量，施加两次后得到$-x$。它不稳定。
:::

这是离散时间信号在 N8（@def:plch-hilbert）中的希尔伯特变换。@exr:ltis-hilbert要求给出证明。实际机器必须截断响应（@fig:ltis-hilbert）。

::: figure fig:ltis-hilbert {fig=c6-ltis-hilbert width=1}
希尔伯特滤波器截断到$\lvert n \rvert \le N$。（a）抽头$h[n]$，用于$\lvert n \rvert \le 15$。（b）函数$i\,\hat h_N(\omega)$，它是实函数，用于截止于$N = 31$和$N = 127$的滤波器。跃变附近的过冲不会变小。
:::

这些截断滤波器是稳定的。和$\lVert h_N \rVert_1$在$N = 31$时等于$3.02$，在$N = 127$时等于$3.90$，并且无界增长。$\lvert \hat h_N \rvert$的最大值一直接近$1.18$。这就是吉布斯过冲。

::: check chk:ltis-frequency
1. 求 $\hat h$ 对 $y[n] = x[n] - x[n-1]$ 的导数。它在 $\omega = 0$ 和 $\omega = \pi$ 处的值是多少？
2. 一个稳定的滤波器具有$\hat h(\frac{\pi}{2}) = -2i$和实数系数。其在$x[n] = \cos \frac{\pi n}{2}$时的输出是什么？
3. 三个邻居平均值在$\ell^2$上的范数是多少？其在$\ell^\infty$上的范数是多少？
:::
