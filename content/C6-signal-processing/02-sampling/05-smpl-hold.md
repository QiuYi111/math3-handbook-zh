---
title: 保持与连线
---

扬声器需要在每一时刻都有电压，而不是一份列表。采样级数的每个值都需要全部样本，包括过去的和未来的。所以手机里的转换器采用了更简单的做法：把电压保持在采样值上，直到下一个采样到来。这种阶梯状的波形与正确的函数相差多远？

## 台阶与直线

取时间$0$、$1$、$2$处的样本$3$、$5$、$4$。阶梯在$[0, 1)$上等于$3$，在$[1, 2)$上等于$5$。用线段连接这些点，在时间$\frac12$处得到$4$，在时间$\frac32$处得到$4.5$。

::: definition def:smpl-hold (零阶保持)
设$x$是在速率$F$下的信号。$x$的**零阶保持**是函数$Hx$，它满足：当$\frac nF \le t < \frac{n + 1}{F}$时，$Hx(t) = x[n]$。函数$Lx$是连续的，在时间$\frac nF$处取值$x[n]$，并且在这些时刻之间是线性的。
:::

::: lean def:smpl-hold
:::

::: proposition prop:smpl-hold (保持与连线的因子) {lean="none: the Fourier transforms of the hold and line signals need the Fourier transform of a box and a triangle in sinc form, which Mathlib does not have"}
设 $F > 0$，设 $x$为一个信号，具有 $\sum_n |x[n]| < \infty$。对每一个实数 $\xi$
$$ \widehat{Hx}(\xi) = \frac1F\, e^{-\pi i \xi/F} \operatorname{sinc}\Big( \frac \xi F \Big)\, \hat x\Big( \frac{2\pi \xi}{F} \Big) \quad \text{and} \quad \widehat{Lx}(\xi) = \frac1F \operatorname{sinc}\Big( \frac \xi F \Big)^2 \hat x\Big( \frac{2\pi \xi}{F} \Big) . $$ {#eq:smpl-hold}
若实函数 $f$ 的二阶导数连续，且 $|f''| \le M$，并令 $x[n] = f(\frac nF)$，则对每个 $t$ 都有 $|f(t) - Lx(t)| \le \frac{M}{8F^2}$。
:::

证明的思路是：$Hx$是若干矩形的和，每个样本对应一个矩形；$Lx$是若干三角形的和；而三角形是两个矩形的卷积。@exr:smpl-hold要求给出细节。

如果$f$满足@thm:smpl-spectrum第1部分的假设，我们可以把@eq:smpl-spectrum代入@eq:smpl-hold。于是$\widehat{Hx}(\xi) = e^{-\pi i \xi/F} \operatorname{sinc}(\frac \xi F) \sum_k \hat f(\xi + kF)$。所以阶梯有三种效应。因子$e^{-\pi i \xi/F}$是延迟半个步长。因子$\operatorname{sinc}(\frac \xi F)$削弱频带里的高频分量。而且带有$k \ne 0$的副本虽然更小，但仍然存在。@fig:smpl-hold画出了这些因子。

::: figure fig:smpl-hold {fig=c6-smpl-hold width=0.95}
(a) 一个函数（细线）、它的采样点、这些采样点的零阶保持（实线）和采样点之间的连线（虚线），其中$F = 1$。(b) 保持的因子$|\operatorname{sinc}(\frac \xi F)|$（实线）和连线的因子$\operatorname{sinc}(\frac \xi F)^2$（虚线）。
:::

用分贝表示，增益$g$是$20 \log_{10} g$。在$\xi = \frac F2$处，保持的增益是$\operatorname{sinc}(\frac12) = \frac2\pi$，即$-3.92$ dB。连线的增益是它的平方，即$-7.84$ dB。

::: example ex:smpl-hold (保持后一个音调)
音调$\cos(2\pi \cdot 1000\, t)$以每秒$8000$个样本采样，然后保持。频带内有$1000$ Hz 处的音调，增益为$\operatorname{sinc}(\frac18) = 0.974$，损失$0.22$ dB。音调的副本出现在$8000 - 1000 = 7000$ Hz 处，增益为$|\operatorname{sinc}(\frac78)| = 0.139$；出现在$9000$ Hz 处，增益为$|\operatorname{sinc}(\frac98)| = 0.108$；然后是$15000$ Hz 和$17000$ Hz，依此类推。它们就是阶梯的尖角。
:::

有两种补救办法。转换器后面的滤波器会去掉副本，频带内乘以$\frac{1}{\operatorname{sinc}(\xi/F)}$则可补偿损失。第二种办法是提高速率。如果$F$增大到四倍，音乐的频带就止于$\frac{F}{8}$，在那里保持只损失$0.22$ dB，而且第一个副本离得很远。所以转换器先在旧样本之间算出新样本（@sec:smpl-rate），然后再保持。

::: check chk:smpl-hold
1. 在哪些频率处，保持的因子为$0$？保持对常数信号做了什么？
2. 速率加倍时，连线误差的界怎样变化？
:::
