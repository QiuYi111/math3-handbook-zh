---
title: 改变采样率
---

音频CD每秒有$44100$个样本，电影声音每秒有$48000$个。要把CD里的歌曲放进电影，程序必须从原有样本算出新样本。有一个滤波器可完成这项工作。

## 减少样本与增加样本

取在$n = 0, \dots, 7$处取值为$3, 5, 4, 8, 13, 11, 7, 5$的信号。保留每隔一个的值，就得到$3, 4, 13, 7$。在这些值的每一个后面插一个零，就得到$3, 0, 4, 0, 13, 0, 7, 0$。

::: definition def:smpl-resampling (下采样与上采样)
设$M \ge 1$为整数，$x$为信号。按$M$做**下采样**，得到信号$(\downarrow_M x)[n] = x[Mn]$。按$M$做**上采样**，得到信号$\uparrow_M x$，其中$(\uparrow_M x)[Mn] = x[n]$，并且对所有不能被$M$整除的时刻取值为$0$。
:::

::: lean def:smpl-resampling
:::

这两个映射都是线性的，但对于$M \ge 2$（见@def:ltis-lti），它们不是时不变的。若把$x$移动一步，则$\downarrow_2 x$会得到另一半的值。下一句中的卷积$h * x$指的是@def:ltis-convolution。

::: proposition prop:smpl-resampling (速率变换的规则) {lean="none: the rules need the discrete time Fourier transform of l^1 signals as a function on the circle with its sums over the M branches, which the Lean files do not develop"}
设$M \ge 1$，再设$x \in \ell^1$。则对每个实数$\omega$：

1. $\widehat{\uparrow_M x}(\omega) = \hat x(M\omega)$.
2. $\widehat{\downarrow_M x}(\omega) = \frac1M \sum_{j=0}^{M-1} \hat x\big( \frac{\omega + 2\pi j}{M} \big)$.

设$h \in \ell^1$，且设$x$有界。则：

3. $h * (\downarrow_M x) = \downarrow_M \big( (\uparrow_M h) * x \big)$，且$\uparrow_M (h * x) = (\uparrow_M h) * (\uparrow_M x)$。
:::

::: proof
*第一部分.* 只需考虑时刻 $k = Mn$，所以 $\sum_k (\uparrow_M x)[k]\, e^{-ik\omega} = \sum_n x[n]\, e^{-inM\omega}$。

第二部分见@exr:smpl-downsampling。若$M$能整除$n$，则数 $e^{2\pi i jn/M}$ 在 $j = 0, \dots, M - 1$ 上的平均值为 $1$；否则为 $0$。这样恰好能挑出正确的样本。

*第三部分.* 所有和都绝对收敛。在时刻 $n$，信号 $\downarrow_M ((\uparrow_M h) * x)$ 的值是 $\sum_k h[k]\, x[Mn - Mk]$，而这正是 $\sum_k h[k]\, (\downarrow_M x)[n - k]$。

对于第二条规则，$((\uparrow_M h) * (\uparrow_M x))[r] = \sum_k h[k]\, (\uparrow_M x)[r - Mk]$。若$M$不能整除$r$，所有项都是$0$。若$r = Mn$，则和为$\sum_k h[k]\, x[n - k]$。
:::

上采样会把谱图压窄，所以在一个周期内有 $M$ 个旧频带的副本。第二部分仍是 @thm:smpl-spectrum，只是对象从函数换成了信号。下采样会加上 $M$ 个被拉伸的副本，当$\frac\pi M \le |\omega| \le \pi$时，除非对$\hat x$有$0$，否则它们可能重叠。所以下采样之前，要先加一个截止于 $\frac\pi M$ 的低通滤波器。

::: pitfall pit:smpl-down-first
不加滤波器直接下采样会产生混叠。信号$x[n] = (-1)^n$是最快的音调。每隔一个取一个值，就得到常数$1$，也就是最慢的音调。
:::

## 按分数改变采样速率

要从速率$F$变到速率$\frac LM F$，取整数$L$和$M$，分三步：先上采样$L$倍，再滤波，最后下采样$M$倍。滤波器工作在中间速率$LF$。它有两个任务：去掉高于$\frac\pi L$的$L - 1$个多余副本；去掉高于$\frac\pi M$、会发生混叠的部分。所以它的频带截止于$\frac\pi L$和$\frac\pi M$中较小的那个。它的增益是$L$，因为零点使信号的平均值变为原来的 1/$L$。

::: example ex:smpl-three-halves (从8000到12000)
设$x[n] = \cos(\frac{\pi n}{4})$，即采样率$F = 8000$下频率为$1000$赫兹的音调。我们要采样率$12000$，所以取$L = 3$和$M = 2$。

经$\uparrow_3$后，采样率变为$24000$。由第1部分，$\omega$处的谱就是$x$在$3\omega$处的谱。所以只要$3\omega = \pm\frac\pi4 + 2\pi k$成立，就有音调，即在$[0, \pi]$中的$\frac{\pi}{12}$、$\frac{7\pi}{12}$和$\frac{3\pi}{4}$处。换成赫兹，就是$1000$、$7000$和$9000$，振幅都是$\frac13$。

滤波器截止于$\frac\pi3$和$\frac\pi2$中较小的那个，即$\frac\pi3$，也就是$4000$赫兹，增益为$3$。它留下$\cos(\frac{\pi n}{12})$。再作$\downarrow_2$得到$\cos(\frac{\pi n}{6})$，这是采样率$12000$下频率$1000$赫兹的音调。
:::

这三步有很多无用功，因为滤波器的输入大多是零，而大部分输出又被丢弃。若$h$是中间速率上的滤波器，结果就是
$$ y[n] = \big( h * (\uparrow_L x) \big)[Mn] = \sum_k x[k]\, h[Mn - Lk] . $$ {#eq:smpl-resample}
程序`Resample`计算这个和。对于理想滤波器和$L \ge M$，我们有$h[r] = \operatorname{sinc}(\frac rL)$，所以$y[n] = \sum_k x[k] \operatorname{sinc}(\frac{Mn}{L} - k)$。这是在新时间$\frac{Mn}{LF}$处的采样级数。

::: example ex:smpl-cd-film (从 44100 到 48000)
由于$44100 = 300 \cdot 147$和$48000 = 300 \cdot 160$，我们需要$\frac LM = \frac{160}{147}$。中间速率是$160 \cdot 44100 = 7056000$赫兹。滤波器截止于$22050$赫兹（两个混叠频率中较小的那个），增益为$160$。

设核覆盖$64$个旧样本。那么$h$有$64 \cdot 160 = 10240$个系数。三步法每秒需要$10240 \cdot 7056000$次乘法，约为$7 \cdot 10^{10}$次。按@eq:smpl-resample计算，每个输出只用到$64$个系数，所以工作量是每秒$64 \cdot 48000 = 3072000$次乘法。工作量减少到原来的 1/$160 \cdot 147 = 23520$。
:::

@prop:smpl-resampling第3部分的规则也能节省计算量：在$\downarrow_M$之前的滤波器$\uparrow_M h$会变成它之后的低采样率滤波器$h$。滤波器组和快速小波程序都由这两条规则构成。

::: check chk:smpl-rate
1. 设 $x[n] = \cos(\frac{3\pi n}{4})$。$\downarrow_2 x$是什么音调？
2. 取哪些$L$和$M$，能把每秒$48000$个样本变为每秒$32000$个样本？滤波器的频带在哪里截止（以赫兹计）？
:::
