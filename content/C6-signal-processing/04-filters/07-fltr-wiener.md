---
title: 对抗噪声的最佳滤波器
---

传感器的噪声充满所有频率，信号也是如此。没有任何滤波器能够完全分离它们。我们寻找一个输出在平均意义上最接近信号的滤波器。

## 具有随机规律的信号

::: definition def:fltr-wide-sense (广义平稳序列)
一个实值或复值随机变量族$(x[n])_{n \in \mathbb{Z}}$，具有$\mathbb{E}\, \lvert x[n] \rvert^2 < \infty$，若其均值$m = \mathbb{E}\, x[n]$不依赖于$n$，则称为**广义平稳序列**。
$$ c_x[k] = \mathbb{E}\big[ (x[n+k] - m)\, \overline{(x[n] - m)} \big] $$ {#eq:fltr-autocovariance}
（自协方差）不依赖于$n$（对任何$k \in \mathbb{Z}$成立）。信号$c_x$的自协方差是它的[自协方差]{.idx}。
:::

::: lean def:fltr-wide-sense
:::

从现在起，所有均值均为$0$。于是$c_x[k] = \mathbb{E}\big[ x[n+k]\, \overline{x[n]} \big]$，且$c_x[0]$是平均功率。由柯西-施瓦茨不等式有$\lvert c_x[k] \rvert \le c_x[0]$，且$c_x[-k] = \overline{c_x[k]}$。

方差为$\sigma^2$的白噪声满足$c_w = \sigma^2 \delta$。我们的第二个例子是前言中有噪声的记录对应的信号。设$w$为方差为$1$的白噪声，并令
$$ x[n] = 0.9\, x[n-1] + \sqrt{0.19}\, w[n] , \qquad \text{that is} \quad x[n] = \sqrt{0.19} \sum_{j \ge 0} 0.9^j\, w[n-j] . $$ {#eq:fltr-signal}
则对$k \ge 0$有$c_x[k] = 0.19 \sum_{j \ge 0} 0.9^{j}\, 0.9^{j+k} = 0.9^k$，所以$c_x[k] = 0.9^{\lvert k \rvert}$。

::: definition def:fltr-power-spectrum (功率谱密度)
设$x$为广义平稳过程，其$c_x \in \ell^1$。其**功率谱密度**是连续函数
$$ S_x(\omega) = \hat c_x(\omega) = \sum_{k \in \mathbb{Z}} c_x[k]\, e^{-ik\omega} . $$ {#eq:fltr-density}
:::

::: lean def:fltr-power-spectrum
:::

这个名字有三个原因。首先，$S_x \ge 0$：对于平均值$0$我们有
$$ \frac1N\, \mathbb{E}\, \Big\lvert \sum_{n=0}^{N-1} x[n]\, e^{-in\omega} \Big\rvert^2 = \sum_{\lvert k \rvert < N} \Big( 1 - \frac{\lvert k \rvert}{N} \Big)\, c_x[k]\, e^{-ik\omega} \;\longrightarrow\; S_x(\omega) \qquad (N \to \infty), $$ {#eq:fltr-mean-periodogram}
因为$c_x$可求和。左边是非负的。在各频点上，它是周期图的平均（@def:fftp-periodogram），因此周期图是$S_x$的估计。

其次，平均功率是密度的平均值：$c_x[0] = \frac{1}{2\pi} \int_{-\pi}^{\pi} S_x(\omega)\, d\omega$。第三，滤波器$h \in \ell^1$按增益幅值的平方改变密度。输出$y = h * x$是广义平稳的，且$c_y = h * \tilde h * c_x$，其中$\tilde h[n] = \overline{h[-n]}$，因此
$$ S_y = \lvert \hat h \rvert^2\, S_x . $$ {#eq:fltr-filtered-density}

白噪声的密度是常数$\sigma^2$。对于$c_x[k] = 0.9^{\lvert k \rvert}$，两个几何级数给出
$$ S_x(\omega) = \frac{0.19}{1.81 - 1.8 \cos \omega} , $$ {#eq:fltr-signal-density}
它在$\omega = 0$处为$19$，下降到$\omega = \pi$处的$\frac{1}{19}$。

## 正规方程

我们观察一个序列$y$，并想知道另一个数$d[n]$。例如，$y = x + w$是有噪声的记录，而$d = x$是信号，或$d[n] = y[n+1]$是下一个值。我们允许使用有限抽头集合$F$，并用$\sum_{k \in F} h[k]\, y[n-k]$估计$d[n]$。

::: theorem thm:fltr-wiener (给定抽头下的最佳滤波器) {lean="none: the Wiener-Hopf equations need wide-sense stationary processes with their correlations and the orthogonality principle in L^2 of a probability space, which Mathlib does not combine"}
设$y$为广义平稳序列，设$\mathbb{E}\, \lvert d[n] \rvert^2 = P < \infty$，并假设$g[k] = \mathbb{E}\big[ d[n]\, \overline{y[n-k]} \big]$与$n$无关。所有均值均为$0$。设$F \subset \mathbb{Z}$为有限集。抽头$h[k]$（$k \in F$）使误差$\mathbb{E}\, \big\lvert d[n] - \sum_{k \in F} h[k]\, y[n-k] \big\rvert^2$尽可能小，当且仅当
$$ \sum_{j \in F} c_y[k - j]\, h[j] = g[k] \qquad \text{for all } k \in F . $$ {#eq:fltr-wiener}
这样的抽头存在，且最小误差为$P - \sum_{k \in F} h[k]\, \overline{g[k]}$。若矩阵$(c_y[k-j])_{k, j \in F}$正定，则这些抽头唯一。
:::

这个最佳滤波器是抽头在$F$中的**维纳滤波器**。

::: proof
固定$n$。具有有限均方的随机变量构成一个希尔伯特空间，其内积为$\langle u, v \rangle = \mathbb{E}\, [\overline{u}\, v]$（$y[n-k]$，$k \in F$）。这些随机变量的线性组合构成一个有限维子空间。因此该子空间中恰有一个点$\hat d$最接近$d[n]$，且$\hat d$是使$d[n] - \hat d$与所有$y[n-k]$正交的点：
$$ \mathbb{E}\Big[ \Big( d[n] - \sum_{j \in F} h[j]\, y[n-j] \Big)\, \overline{y[n-k]} \Big] = 0 \qquad (k \in F). $$
这里 $\mathbb{E}\big[ y[n-j]\, \overline{y[n-k]} \big] = c_y[k - j]$，这是 @eq:fltr-wiener。

误差与$\hat d$正交。因此其均方为$\mathbb{E}\big[ (d[n] - \hat d)\, \overline{d[n]} \big] = P - \sum_k h[k]\, \overline{g[k]}$，因为$\mathbb{E}\big[ y[n-k]\, \overline{d[n]} \big] = \overline{g[k]}$。正定矩阵可逆，所以此时抽头唯一。
:::

若$F$为连续数字，则该矩阵为托普利茨矩阵（@def:fftp-toeplitz）。对于$L$个抽头，存在约$L^2$次运算的方法[@golubvanloan2013，第4.7节]。

设 $y = x + w$，其中 $w$是方差为 $\sigma^2$的白噪声，且与 $x$不相关。则 $c_y = c_x + \sigma^2 \delta$，对于 $d = x$有 $g = c_x$。矩阵是正定的，因为 $\mathbb{E}\, \lvert \sum_k a_k\, y[n-k] \rvert^2 \ge \sigma^2 \sum_k \lvert a_k \rvert^2$。若 $0 \in F$，则 $k = 0$的方程可得误差的简洁表达式。左边是 $\sum_j c_x[-j]\, h[j] + \sigma^2 h[0]$，且 $c_x[-j] = \overline{g[j]}$。所以
$$ \mathbb{E}\, \lvert x[n] - \hat x[n] \rvert^2 = c_x[0] - \sum_j h[j]\, \overline{g[j]} = \sigma^2\, h[0] . $$ {#eq:fltr-error-tap}

::: example ex:fltr-three-tap-wiener (有噪声记录的三个抽头)
设 $c_x[k] = 0.9^{\lvert k \rvert}$、$\sigma^2 = 1$ 和 $F = \{-1, 0, 1\}$。这些方程是
$$ \begin{pmatrix} 2 & 0.9 & 0.81 \\ 0.9 & 2 & 0.9 \\ 0.81 & 0.9 & 2 \end{pmatrix} \begin{pmatrix} h[-1] \\ h[0] \\ h[1] \end{pmatrix} = \begin{pmatrix} 0.9 \\ 1 \\ 0.9 \end{pmatrix} . $$
由对称性$h[-1] = h[1]$。前两个方程变为$2.81\, h[1] + 0.9\, h[0] = 0.9$和$1.8\, h[1] + 2\, h[0] = 1$。解为$(0.225, 0.2975, 0.225)$，误差为$0.2975$。

记录本身的误差为$1$。三个相邻值的平均的误差为$0.38$。维纳滤波器的抽头之和为$0.7475$，而不是$1$。这会将估计值拉向均值$0$。
:::

抽头越多，帮助越来越小：

| 抽头 | $\{0\}$ | $-1$到$1$ | $-2$到$2$ | $-4$到$4$ | $-10$到$10$ | $0$到$2$ |
| --- | --- | --- | --- | --- | --- | --- |
| 误差 | $0.5$ | $0.2975$ | $0.24608$ | $0.22206$ | $0.21796$ | $0.32983$ |

最后一列是一个因果滤波器，其性能比具有三个抽头的对称滤波器更差。

预测也用到同一定理。对于无噪声的信号@eq:fltr-signal，设$d[n] = x[n+1]$和$F = \{0, \dots, L-1\}$。则$g[k] = c_x[k+1] = 0.9\, c_x[k]$，所以$h = (0.9, 0, \dots, 0)$。最佳线性预测是最后一个值的$0.9$倍，误差为$1 - 0.81 = 0.19$。

## 允许所有抽头

当允许所有$k \in \mathbb{Z}$时，方程@eq:fltr-wiener变为卷积$c_y * h = c_x$。变换后这成为乘积，我们可以在每个频率上求解。

::: proposition prop:fltr-wiener-infinite (使用所有抽头的维纳滤波器) {lean="none: the Wiener filter with all taps needs the power spectra of two stationary processes and the Fourier series of their correlations, which Mathlib does not have"}
设$x$和$w$为广义平稳序列，均值分别为$0$、$c_x, c_w \in \ell^1$，且$\mathbb{E}\big[ x[n]\, \overline{w[k]} \big] = 0$对所有$n, k$成立。设每个频率上都有$S_x + S_w > 0$，并设$y = x + w$。恰有一个$h \in \ell^1$使误差$\mathbb{E}\, \lvert x[n] - (h * y)[n] \rvert^2$最小。它的响应和误差为
$$ \hat h = \frac{S_x}{S_x + S_w} , \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{S_x\, S_w}{S_x + S_w}\, d\omega . $$ {#eq:fltr-wiener-response}
:::

证明是 @exr:fltr-wiener-infinite。误差序列是 $(\delta - h) * x - h * w$。由 @eq:fltr-filtered-density可知其密度是
$$ \lvert 1 - \hat h \rvert^2 S_x + \lvert \hat h \rvert^2 S_w = (S_x + S_w)\, \Big\lvert \hat h - \frac{S_x}{S_x + S_w} \Big\rvert^2 + \frac{S_x\, S_w}{S_x + S_w} . $$ {#eq:fltr-complete-square}
只有第一项依赖于$h$。根据维纳引理（@thm:gelf-wiener），该商是$\ell^1$中一个序列的变换，因此我们可以使该项变为$0$。

当信号远强于噪声时，$\hat h$接近$1$。当噪声远强于信号时，它接近$0$。

::: example ex:fltr-wiener-all (有噪声记录的所有抽头)
由@eq:fltr-signal-density和$S_w = 1$可得
$$ \hat h(\omega) = \frac{0.19}{2 - 1.8 \cos \omega} , \qquad h[k] = 0.217945 \cdot \rho^{\lvert k \rvert} , \quad \rho = \frac{2 - \sqrt{0.76}}{1.8} = 0.626789 . $$
增益在$\omega = 0$处为$0.95$，下降到$\omega = \pi$处的$0.05$。因为$S_w = 1$，误差是$\hat h$的平均值。这就是$h[0] = \frac{0.19}{\sqrt{0.76}} = 0.217945$，与@eq:fltr-error-tap中相同。所以21个抽头几乎没有损失，且没有抽头在$\ell^1$中的滤波器有更小的误差。@fig:fltr-wiener给出了记录、输出和频谱。
:::

::: figure fig:fltr-wiener {fig=c6-fltr-wiener width=1}
(a) 150 个含噪记录样本和信号（细暗线）。(b) 21 个抽头滤波器的输出和信号。(c) 信号和噪声的密度，以及所有抽头滤波器的响应，以对数尺度表示。
:::

对于一个具有所有过去样本的因果滤波器，频率不再分离。维纳通过分解谱解决了这个问题。第五章分解了具有有限多个协方差的谱。

::: check chk:fltr-wiener
1. 序列$x[n] = \cos(\omega_0 n + \varphi)$具有随机相位$\varphi$，该相位在$[0, 2\pi]$上均匀分布。求其均值及其自协方差。它是否在@def:fltr-power-spectrum的意义下具有功率谱密度？
2. 方差为$1$的白噪声经过滤波器$(\frac12, \frac12)$。求输出在$0$和$\pi$处的密度。
3. $\hat h$在@eq:fltr-wiener-response中是什么，如果$x$和$w$具有比例谱，$S_w = 3 S_x$？
:::
