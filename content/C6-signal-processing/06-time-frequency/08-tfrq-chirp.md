---
title: 某一时刻的频率
---

哨声在时间$t$时的频率为$500 + 1000 t$。谱图中这表现为一条脊线。我们能否在没有窗函数的情况下，赋予“时间$t$时的频率”这一表述以意义？

## 解析信号

对满足$A > 0$的复信号$A(t) e^{i\theta(t)}$，相位速度$\frac{\theta'(t)}{2\pi}$是一个自然的候选。实信号$f$没有唯一形式$A \cos \theta$。但实信号的变换满足$\hat f(-\xi) = \overline{\hat f(\xi)}$，所以正频率就确定了它。我们只保留这些频率。

::: definition def:tfrq-analytic-signal (解析信号) {lean="none: Mathlib has no Hilbert transform on L^2 of the line, so the analytic signal has no definition there"}
实数$f \in L^2(\mathbb{R})$的**解析信号**是$f_+ = f + i H f$，其中$H$是希尔伯特变换（@def:plch-hilbert）。
:::

$H f$的傅里叶变换是$-i \operatorname{sgn}(\xi) \hat f(\xi)$，因此$f_+$的傅里叶变换是$(1 + \operatorname{sgn} \xi) \hat f(\xi)$。该变换在$\xi > 0$时为$2 \hat f(\xi)$，在$\xi < 0$时为$0$。由于$H f$是实数，所以$f = \operatorname{Re} f_+$，且$\lVert f_+ \rVert^2 = 2 \lVert f \rVert^2$。同样，当$\nu > 0$时，音$\cos 2\pi\nu t$的解析信号是$e^{2\pi i \nu t}$；$\sin 2\pi\nu t$的解析信号是$-i e^{2\pi i \nu t}$。

若$f_+$在$t$和$f_+(t) \ne 0$处可导，则在$t$附近写成$f_+ = A e^{i\theta}$，具有$A > 0$。$f$在$t$处的**瞬时频率**是
$$ \nu_f(t) = \frac{\theta'(t)}{2\pi} = \frac{1}{2\pi} \operatorname{Im} \frac{f_+'(t)}{f_+(t)} . $$ {#eq:tfrq-instantaneous}

对于包络变化缓慢的单个音，这就是该音的频率（@exr:tfrq-envelope）。对于两个音，它可能会误导我们。

::: example ex:tfrq-two-tones (两个音调同时出现)
设$f(t) = \cos(2\pi \cdot 440 \, t) + r \cos(2\pi \cdot 450 \, t)$，其中$0 < r < 1$。则$f_+ = e^{2\pi i \cdot 440 t} (1 + r e^{i\alpha})$，其中$\alpha = 20\pi t$，且
$$ \nu_f(t) = 440 + 10 \, \frac{r^2 + r \cos\alpha}{1 + r^2 + 2r \cos\alpha} . $$
对于$r = \frac12$，频率介于$440 + \frac{10}{3} = 443.3$赫兹之间，此时音调相互支持，而在$440 - 10 = 430$赫兹时则相互抵消。因此，瞬时频率离开$440$到$450$赫兹的区间，尽管$f$中并不包含其他频率。
:::

瞬时频率描述一个信号在某一时刻的频率。

## 啁啾声

**啁啾信号**是频率均匀变化的信号。其模型为$f(t) = e^{\pi i c t^2}$，其中$c \in \mathbb{R}$且$c \neq 0$。它的相位是$\theta(t) = \pi c t^2$，所以在$t$时的频率是$\frac{\theta'(t)}{2\pi} = ct$。数$c$是频率变化率，单位是赫兹每秒。这个$f$不在$L^2(\mathbb{R})$中，但对每个可积窗，积分@eq:tfrq-stft都收敛。

::: proposition prop:tfrq-chirp (啁啾的脊线)
设 $f(t) = e^{\pi i c t^2}$。

1. 对于$g \in L^1(\mathbb{R})$，值$|V_g f(x, \xi)|$仅取决于$\xi - cx$。
2. 对于高斯窗$g_\sigma$和固定的$x$，函数$\xi \mapsto |V_{g_\sigma} f(x, \xi)|^2$是均值为$cx$的正态密度，其方差为
$$ \frac{1}{16\pi^2\sigma^2} + c^2 \sigma^2 . $$ {#eq:tfrq-ridge}
:::

::: lean prop:tfrq-chirp
:::

所以，对于高斯窗，每个时刻的最大值都位于啁啾频率所在的直线$\xi = cx$上。下面说明第 1 部分的理由。令$t = x + s$，指数变为$\pi c t^2 - 2\pi t \xi = (\pi c x^2 - 2\pi x \xi) + \pi c s^2 - 2\pi s (\xi - cx)$，所以
$$ |V_g f(x, \xi)| = \Big| \int_{\mathbb{R}} e^{\pi i c s^2} \, \overline{g(s)} \, e^{-2\pi i s (\xi - cx)} \, ds \Big| . $$ {#eq:tfrq-chirp-stft}
@exr:tfrq-chirp要求证明第 2 部分，要用到复高斯函数的傅里叶变换。

方差有两项。第一项是窗在频率域中展宽的平方，窗变大时这一项变小。第二项是啁啾在窗的展宽$\sigma$期间移动距离$|c| \sigma$的平方。两项的乘积为$\frac{c^2}{16\pi^2}$，所以当两项相等时，它们的和最小：
$$ \sigma^2 = \frac{1}{4\pi |c|} , \qquad \text{and then the variance is } \frac{|c|}{2\pi} . $$ {#eq:tfrq-best-window}

::: example ex:tfrq-chirp (哨子的最佳窗口)
开头哨声的变化率为每秒$c = 1000$赫兹。最佳高斯窗的持续时间为$\sigma = \frac{1}{\sqrt{4000\pi}} = 8.92$毫秒，脊线的标准差为$\sqrt{\frac{1000}{2\pi}} = 12.6$赫兹。使用$\sigma = 2.82$毫秒或$28.2$毫秒的窗，即相差$\sqrt{10}$倍，得到的标准差为$28.4$赫兹。
:::

## Wigner 分布

谱图依赖于窗函数。信号本身可以作为其窗函数。

::: definition def:tfrq-wigner (Wigner 分布)
$f \in L^2(\mathbb{R})$的 **Wigner 分布**为
$$ W_f(x, \xi) = \int_{\mathbb{R}} f\big( x + \tfrac s2 \big) \, \overline{f\big( x - \tfrac s2 \big)} \, e^{-2\pi i s \xi} \, ds . $$ {#eq:tfrq-wigner}
:::

::: lean def:tfrq-wigner
:::

由柯西-施瓦茨不等式可知积分收敛，且$|W_f(x, \xi)| \le 2 \lVert f \rVert^2$。作代换$s \to -s$可得其共轭，所以$W_f$是实数。对于啁啾信号，形式上看，积分中的乘积为$e^{2\pi i c x s}$，且$W_f$是直线$\xi = cx$上的 δ 函数。这是完全精确的，根本不需要窗。

::: proposition prop:tfrq-wigner (边缘分布与交叉项) {lean="none: the marginals of the Wigner distribution need Fourier inversion for Schwartz functions inside a double integral, which Mathlib does not give as a short proof"}
1. 对于 $f \in \mathcal{S}(\mathbb{R})$ 和所有 $x, \xi \in \mathbb{R}$，
$$ \int_{\mathbb{R}} W_f(x, \eta) \, d\eta = |f(x)|^2 , \qquad \int_{\mathbb{R}} W_f(y, \xi) \, dy = |\hat f(\xi)|^2 . $$ {#eq:tfrq-marginals}
2. 设 $h(t) = 2^{1/4} e^{-\pi t^2}$、$d > 0$ 和 $f(t) = h(t - d) + h(t + d)$。则 $W_h(x, \xi) = 2 e^{-2\pi (x^2 + \xi^2)}$ 和
$$ W_f(x, \xi) = W_h(x - d, \xi) + W_h(x + d, \xi) + 2 \cos(4\pi d \xi) \, W_h(x, \xi) . $$ {#eq:tfrq-cross}
:::

::: proof
@exr:tfrq-marginals要求证明第 1 部分。在第 2 部分中，$h(x + \frac s2) h(x - \frac s2) = \sqrt2 \, e^{-2\pi x^2} e^{-\pi s^2/2}$，而$e^{-\pi s^2/2}$的变换为$\sqrt2 \, e^{-2\pi \xi^2}$。这得到$W_h$。@eq:tfrq-wigner中$f$的乘积有四项。两个平方项得到$W_h(x \mp d, \xi)$。交叉项$h(x + \frac s2 - d) \, h(x - \frac s2 + d)$中令$s = r + 2d$，它给出$e^{-4\pi i d \xi} \, W_h(x, \xi)$。最后一项是它的共轭，两项相加得$2 \cos(4\pi d \xi) W_h(x, \xi)$。
:::

@eq:tfrq-cross中的第三项是*交叉项*。它位于$x = 0$，即两个脉冲中间，那里信号几乎为$0$。如果$d$不很小，它比脉冲高出一倍：在原点附近$W_f \approx 4$，在脉冲处$W_f \approx 2$（@fig:tfrq-wigner）。它在$\xi = \frac{1}{4d}$处为负。它对$\xi$的积分在$x = 0$时为$2\sqrt2 \, e^{-2\pi d^2}$，这个值很小，正如第一边缘所要求的。许多部分之和在每对部分之间都有一个交叉项，这让图像很难看懂。

::: figure fig:tfrq-wigner {fig=c6-tfrq-wigner width=0.8}
两个脉冲在$x = \pm \frac32$处的威格纳分布。暗区为正，有虚线边界的斜线区域为负。两脉冲之间出现交叉项，其波具有周期$\frac{1}{2d} = \frac13$，位于$\xi$中。
:::

平面上的概率密度永不为负。什么时候$W_f$是概率密度？Hudson 定理指出：对$L^2(\mathbb{R})$中$f \neq 0$的信号，处处有$W_f \ge 0$当且仅当$f(t) = e^{-\alpha t^2 + \beta t + \gamma}$，其中$\operatorname{Re} \alpha > 0$[@hudson1974]。这些是平移的高斯函数及其与啁啾信号的乘积。其他所有信号在某处都有负值。

谱图从不为负，它是一个模糊了的 Wigner 分布：
$$ |V_g f(x, \xi)|^2 = \iint W_f(y, \eta) \, W_g(y - x, \eta - \xi) \, dy \, d\eta $$ {#eq:tfrq-smoothing}
【@grochenig2001，第 4 章】。对于高斯窗，$W_g$是一个面积为海森堡框面积的凸起。这种模糊去掉了交叉项的波纹，同时也模糊了脊线。

::: check chk:tfrq-chirp
1. 求$f(t) = \cos(2\pi \cdot 5t) \cos(2\pi \cdot 100 t)$的解析信号及其在定义处的瞬时频率。
2. 哪一个高斯窗使频率为每秒$c = 100$赫兹的啁啾信号的脊线最窄？
3. 证明 $W_u(x, \xi) = W_f(x - x_0, \xi - \xi_0)$ 对于 $u(t) = e^{2\pi i \xi_0 t} f(t - x_0)$。
:::
