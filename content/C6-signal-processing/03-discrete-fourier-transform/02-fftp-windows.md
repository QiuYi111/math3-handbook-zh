---
title: 泄漏与窗函数
---

持续无限长的音调只有一个频率。我们的记录中包含了$N$个样本，而切割本身会改变频谱。我们将切割描述为一个与第二个信号相乘的结果。

::: definition def:fftp-window (窗)
长度为$N$的**窗函数**是一个实信号$w$，当$0 \le n < N$时满足$w[n] \ge 0$，对其他所有$n$都满足$w[n] = 0$，并且满足$\sum_n w[n] > 0$。对于$n = 0, \dots, N-1$，我们使用

1. 矩形窗$r[n] = 1$；
2. **汉宁窗** $w[n] = \frac12 - \frac12 \cos \frac{2\pi n}{N}$；
3. **汉明窗** $w[n] = 0.54 - 0.46 \cos \frac{2\pi n}{N}$；
4. [Blackman窗]{.idx} $w[n] = 0.42 - 0.5 \cos \frac{2\pi n}{N} + 0.08 \cos \frac{4\pi n}{N}$；
5. 参数为$\beta \ge 0$的**凯瑟窗**，$w[n] = I_0\big( \beta \sqrt{1 - (\tfrac{2n}{N} - 1)^2} \big) / I_0(\beta)$，其中$I_0(t) = \sum_{j \ge 0} \frac{(t/2)^{2j}}{(j!)^2}$。
:::

::: lean def:fftp-window
:::

除第一个窗外，其他窗都在两端衰减样本。每个窗都满足$w[n] = w[N - n]$对于$1 \le n \le N - 1$。这是窗函数的周期形式，其中分母里是$N$而不是$N - 1$。

::: proposition prop:fftp-leakage (泄漏) {lean="none: the leakage formulas are computations with the discrete time Fourier transform of a window and the Dirichlet kernel, which have no short proof from Mathlib"}
设$w$为长度为$N$的窗函数。

（a）$w[n]\, A \cos(\omega_0 n + \varphi)$的变换是$\frac A2 e^{i\varphi}\, \hat w(\omega - \omega_0) + \frac A2 e^{-i\varphi}\, \hat w(\omega + \omega_0)$。

（b）对于矩形窗
$$ \hat r(\omega) = \sum_{n=0}^{N-1} e^{-in\omega} = e^{-i\omega (N-1)/2}\, \frac{\sin(N\omega/2)}{\sin(\omega/2)} , $$ {#eq:fftp-kernel}
在$2\pi$的倍数处取值为$N$。

(c) 设 $x[n] = A e^{2\pi i pn/N}$，其中 $0 \le n < N$，且 $A \ne 0$、位置 $p \in [0, N)$。若 $p$ 是整数，则 $X[p] = AN$，且所有其他 $X[k]$ 都是 $0$。若 $p$ 不是整数，则对每个 $k$
$$ \lvert X[k] \rvert = \lvert A \rvert\, \frac{\lvert \sin \pi p \rvert}{\lvert \sin(\pi (k - p)/N) \rvert} > 0 . $$ {#eq:fftp-leak}
:::

::: proof
（a）把余弦写成$\frac12 e^{i(\omega_0 n + \varphi)} + \frac12 e^{-i(\omega_0 n + \varphi)}$。信号中因子$e^{i\omega_0 n}$使和$\sum_n w[n]\, e^{-in\omega}$中的$\omega$替换为$\omega - \omega_0$。

（b）几何级数是$\frac{1 - e^{-iN\omega}}{1 - e^{-i\omega}}$。从分子中提出$e^{-iN\omega/2}$，从分母中提出$e^{-i\omega/2}$。

(c) 由@prop:fftp-bins，在$\omega = \frac{2\pi(k-p)}{N}$处有$X[k] = A\, \hat r(\omega)$。此处$\lvert \sin(N\omega/2) \rvert = \lvert \sin \pi(k-p) \rvert = \lvert \sin \pi p \rvert$。若$p$是整数，这等于$0$；除非$k = p$，否则$\hat r(\omega) = 0$。否则分子为正；分母也为正，因为$0 < \lvert k - p \rvert < N$。
:::

当$N = 2m + 1$为奇数时，@eq:fftp-kernel中的商是N8阶的狄利克雷核，阶为$m$。落在频点上的音调只给出一项，而落在两频点之间的音调在每个频点上都给出一个值。这种效应就是**频谱泄漏**。由@eq:fftp-leak，泄漏值仅按$\frac{1}{\lvert k - p \rvert}$衰减。在我们的440 Hz记录中，第100个频点仍显示幅度$0.0066$，而它距离音调超过340 Hz。

由（a）部分可知，频谱是窗函数的变换$\hat w$，其频率被移至音调的频率处。因此，变换性能更好的窗函数会泄漏更少。$\lvert \hat w \rvert$的中间隆起部分是其[主瓣]{.idx}，较小的隆起部分是[旁瓣]{.idx}。对于余弦窗函数，我们无需引入新的求和公式。

::: proposition prop:fftp-cosine-windows (余弦窗) {lean="none: the transform of a cosine window as a sum of moved Dirichlet kernels and the decay of its side lobes need computations that Mathlib does not give as a short proof"}
设$w[n] = a_0 - a_1 \cos \frac{2\pi n}{N} + a_2 \cos \frac{4\pi n}{N} - \dots + (-1)^J a_J \cos \frac{2\pi J n}{N}$，其中$0 \le n < N$，且$2J < N$。

(a) 变换是@eq:fftp-kernel的平移副本之和：
$$ \hat w(\omega) = a_0\, \hat r(\omega) + \sum_{j=1}^{J} \frac{(-1)^j a_j}{2} \Big( \hat r\big(\omega - \tfrac{2\pi j}{N}\big) + \hat r\big(\omega + \tfrac{2\pi j}{N}\big) \Big) . $$ {#eq:fftp-cosine}

(b) 对满足$J < k < N - J$的整数$k$，有$\hat w\big(\frac{2\pi k}{N}\big) = 0$。

(c) 若$x$是长度为$N$的记录，则$x[n]\, w[n]$在频点$k$处的变换为$a_0 X[k] + \sum_{j=1}^{J} \frac{(-1)^j a_j}{2} (X[k - j] + X[k + j])$，其中下标按模$N$计算。
:::

你将在@exr:fftp-hann中证明这一点，先证汉宁窗。其中的（c）说明加窗后的变换是$\frac12 X[k] - \frac14 X[k-1] - \frac14 X[k+1]$。$\hat w$中的三个副本，其旁瓣符号交替。远离中心时它们几乎抵消，因此汉宁窗的旁瓣按$\frac{1}{\lvert k \rvert^3}$衰减。代价是主瓣宽度变为原来的两倍。@fig:fftp-windows展示了四个窗函数及其变换。

::: figure fig:fftp-windows {fig=c6-fftp-windows width=1}
长度为64的矩形窗、汉宁窗、布莱克曼窗和凯泽窗（$\beta = 8.6$）（小图），以及它们相对于峰值$\hat w(0)$的分贝幅度。横轴是距峰值的频点数。虚线标出最高的旁瓣。
:::

表中列出五个窗在$N = 64$时的四个指标。宽度是峰值两侧两个零点（或最低点）之间的距离。旁瓣是主瓣之外的最大值。位于两个频点中间的音调会显得偏低，“损失”一栏给出偏低的程度。最后一栏是$N \sum_n w[n]^2 / \big(\sum_n w[n]\big)^2$，即[噪声带宽]{.idx}：相对于白噪声，窗函数削弱频点上音调的倍数（@exr:fftp-noise-bandwidth）。

| 窗口 | 宽度（频点数） | 旁瓣 | 损失 | 噪声带宽 |
| --- | --- | --- | --- | --- |
| 矩形 | 2 | $-13.25$ dB | $-3.92$ dB | 1.00 |
| 汉宁 | 4 | $-31.47$ dB | $-1.42$ dB | 1.50 |
| 海明 | 4 | $-42.45$ dB | $-1.75$ dB | 1.36 |
| 布莱克曼 | 6 | $-58.11$ dB | $-1.10$ dB | 1.73 |
| 凯泽，$\beta = 8.6$ | 5.83 | $-63.37$ dB | $-1.11$ dB | 1.72 |

分贝值是相对于$\hat w(0)$的。从第二行起，每一行都是用更宽的主瓣换取更低的旁瓣。凯泽窗有一个参数用来调节这种交换：较大的$\beta$会降低旁瓣，同时加宽主瓣。

::: example ex:fftp-weak-tone (一个弱音紧挨着一个强音)
在440 Hz的音调上加上一个550 Hz的音调，其振幅为$0.01$，相对于第一个音调为$-40$ dB。它的位置是$70.4$。不加窗时，仅强音本身就在第70个频点给出$0.0200$，是弱音的两倍。在@fig:fftp-weak-tone中，两者之和在第70个频点显示$0.0125$，在第71个频点显示$0.0237$。第70个频点出现凹陷，第71个频点出现隆起，但这个隆起比第67个频点的泄漏还低。

使用汉宁窗时，强音只有$0.00011$泄漏到第70个频点。两者之和在该处显示$0.0091$，即$-40.8$ dB；在第65和第75个频点，值分别为$0.0004$和$0.0001$。弱音清晰地显露出来。它的幅度读数略低，因为$70.4$不是频点。
:::

::: figure fig:fftp-weak-tone {fig=c6-fftp-weak-tone width=1}
@ex:fftp-weak-tone在1024个采样中的两个音调：第40到第90个频点处的幅度，以相对于幅度1的分贝表示。空心点和虚线：矩形窗。实心点和实线：汉宁窗。只有使用汉宁窗时，位于位置$70.4$的弱音（点线）才显露出来。
:::

::: pitfall pit:fftp-periodic-window (每个窗的两种形式)
许多程序在你要长度为$N$的汉宁窗时，会返回$\frac12 - \frac12 \cos \frac{2\pi n}{N-1}$。这种形式在记录内是对称的，是为滤波器设计的。但在频谱中它会破坏@prop:fftp-cosine-windows：取$N = 64$时，常数1在第2个频点相对于第0个频点给出$-45.2$ dB，而周期形式在第2个频点给出$0$本身。请找一个名称类似`periodic`的选项。
:::

::: check chk:fftp-windows
1. 一个音调正好位于长度为$N = 64$的记录的第10个频点上。用矩形窗时，哪些频点非零，哪些为零？用汉宁窗时呢？该音调是$e^{2\pi i \cdot 10 n/64}$。
2. 两个音调具有相同的振幅，且相距$1.5$个频点。你应该先尝试表中的哪个窗函数？为什么？
3. 计算汉宁窗的$\hat w(0)$和$\sum_n w[n]^2$。它们对应的噪声带宽是多少？
:::
