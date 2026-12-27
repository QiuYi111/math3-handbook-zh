---
title: 对样本取整
---

计算机用有限个比特来存储样本。用$16$个比特时，共有$2^{16} = 65536$个值，每个样本都舍入到其中一个。本节先度量误差，再改变误差的性质。

## 阶梯

::: definition def:smpl-quantizer (均匀量化器)
设 $\Delta > 0$。具有步长 $\Delta$的**均匀量化器**是函数 $Q(x) = \Delta \lfloor \frac x\Delta + \frac12 \rfloor$，它将 $x$映射到最接近的 $\Delta$的倍数。$x$的**量化误差**为 $Q(x) - x$。一个具有 $B$位的量化器有 $2^B$个取值，因此其覆盖范围的长度为 $2^B \Delta$。
:::

::: lean def:smpl-quantizer
:::

由向下取整的定义，$-\frac\Delta2 < Q(x) - x \le \frac\Delta2$。正好位于两个倍数中间的值向上取整。我们总假定输入一直留在$2^B$个值的范围内。@fig:smpl-quantizer画出了阶梯和误差。

::: figure fig:smpl-quantizer {fig=c6-smpl-quantizer width=0.9}
(a) 均匀量化器。细线是$y = x$。(b) 它的误差$Q(x) - x$，是在$-\frac\Delta2$和$\frac\Delta2$之间来回的锯齿。
:::

当输入移动经过许多个步长时，误差就沿着锯齿来回走。所以把它看作一个在长度为$\Delta$的区间上均匀分布的随机数。这是一个模型，不是定理。它的方差是$\frac{\Delta^2}{12}$。

::: proposition prop:smpl-quantization-snr (每比特6分贝)
设输入是振幅为$2^{B-1} \Delta$的正弦波，这个振幅是$B$比特量化器量程的一半。假设误差的均方等于$(-\frac\Delta2, \frac\Delta2]$上均匀随机数的均方。那么正弦波的均方与误差的均方之比是$\frac32 \cdot 4^B$。用分贝表示，就是
$$ 10 \log_{10}\Big( \frac32 \cdot 4^B \Big) = 6.02\, B + 1.76 , $$ {#eq:smpl-snr}
两个数字均四舍五入到小数点后两位。
:::

::: proof
振幅为$A$的正弦波的均方是$\frac{A^2}{2}$，在这里是$\frac{4^{B-1} \Delta^2}{2} = \frac{4^B \Delta^2}{8}$。误差的均方是$\frac1\Delta \int_{-\Delta/2}^{\Delta/2} e^2 \, de = \frac{\Delta^2}{12}$。商是$\frac{12}{8} \cdot 4^B$。最后，$10 \log_{10} 4 = 6.0206$，且$10 \log_{10} \frac32 = 1.7609$。
:::

::: lean prop:smpl-quantization-snr
:::

@eq:smpl-snr中的比值是信噪比。多一个比特，步长减半，并增加$6.02$ dB。用$16$个比特时，比值是$98.09$ dB。用$8$个比特时，它是$49.93$ dB，而我们的程序测得的是$50.02$ dB。

::: example ex:smpl-quiet-tone (安静的音调)
设 $\Delta = 1$，输入为 $0.4 \sin(2\pi \nu t)$。每个取整值都是 $0$。音调消失了，误差就是取反后的音调本身，这并不是随机现象。更响的音调 $0.75 \sin(2\pi \nu t)$，变成由数值 $-1$、$0$ 和 $1$ 组成的列表。它的频谱在 $3\nu$、$5\nu$ 处出现新的音调，还在许多折叠频率（@fig:smpl-dither）处出现音调。最强的仅比取整后的音调低约 $12$ dB。
:::

## 噪声也能帮忙

补救办法出人意料：在取整前加上噪声。

::: definition def:smpl-dither (抖动)
设 $D$ 是在 $[-\frac\Delta2, \frac\Delta2)$ 上均匀分布、且与输入 $X$ 独立的随机数。减去**抖动**的量化器，输出为 $Y = Q(X + D) - D$。
:::

::: lean def:smpl-dither
:::

实际中$D$来自一个随机数生成器，接收方使用相同的种子运行同一个生成器。

::: theorem thm:smpl-dither (抖动使误差独立) {lean="none: the independence of the error and the input needs a computation with the law of a sum of independent variables and the uniform law modulo the step, which Mathlib does not give as a short proof"}
设$X$为任意实值随机变量，且$D$和$Y$如@def:smpl-dither所述。则误差$Y - X$在$(-\frac\Delta2, \frac\Delta2]$上均匀分布，且与$X$独立。

同样的结论也适用于任意联合分布的输入列表：只要每个输入都有自己的抖动，且这些抖动彼此独立，也与整个列表独立。此时，误差均匀分布，且彼此独立，也与整个列表独立。
:::

::: proof
设 $\psi(u) = Q(u) - u$。则 $Y - X = Q(X + D) - (X + D) = \psi(X + D)$。函数 $\psi$ 以 $\Delta$ 为周期，且当 $-\frac\Delta2 \le u < \frac\Delta2$ 时 $\psi(u) = -u$。

固定一个数 $x$ 和一个有界 Borel 函数 $h$。当 $D$ 遍历其区间时，$u = x + D$ 遍历 $\psi$ 的一个周期。因此，$h(\psi(x + D))$ 的平均值是 $c(h) = \frac1\Delta \int_{-\Delta/2}^{\Delta/2} h(-u) \, du$。这就是 $h$ 在 $(-\frac\Delta2, \frac\Delta2]$ 上的均匀分布下的平均值，且不含 $x$。

现在设 $k$ 为另一个有界 Borel 函数。由于 $X$ 和 $D$ 相互独立，我们可以先在 $X = x$ 固定时对 $D$ 取平均（@thm:fub-fubini）。由此得到 $\mathbb{E}[k(X)\, h(\psi(X + D))] = \mathbb{E}[k(X)]\, c(h)$。取 $k$ 和 $h$ 为示性函数时，这说明误差是均匀的，并且与 $X$ 无关。

对于一组输入，先把所有输入固定。此时误差 $\psi(x_j + D_j)$ 是不同独立随机数的函数，所以它们的乘积 $h_1 \cdots h_m$ 的平均值是 $c(h_1) \cdots c(h_m)$，无论各个 $x_j$ 取何值。其余部分相同。
:::

所有样本的误差都是方差为 $\frac{\Delta^2}{12}$ 的白噪声（@def:ltis-white-noise），这已经不是模型了。

::: figure fig:smpl-dither {fig=c6-smpl-dither width=0.95}
$0.75 \sin(2\pi \nu t)$ 在取整步长为 $1$、共有 $1000$ 个样本、且 $\nu = 0.051 F$ 时的频谱。(a) 无抖动时，误差是一组新音调（黑线）。(b) 减去抖动后，误差是一个平坦的底。这些电平是相对于输入音调而言的。在 (b) 中，它们是 $200$ 次运行的平均值。
:::

::: example ex:smpl-dithered-tone (安静的音调重现)
取输入$0.4 \sin(2\pi \nu t)$的@ex:smpl-quiet-tone，加入抖动。一个四舍五入后的值$Q(X + D)$仍为$-1$、$0$或$1$，但现在$1$在波形顶部附近更频繁。对于输入$0.4$，当$D \ge 0.1$时，和$0.4 + D$至少为$\frac12$，其概率为$0.4$。因此，四舍五入后值的均值为$0.4$。音调存在，但被噪声掩盖。
:::

::: pitfall pit:smpl-no-subtract
如果不减去抖动，输出为 $Q(X + D)$，@thm:smpl-dither 就不成立。平均值仍然正确，但 $Q(X + D)$ 的方差取决于输入（@exr:smpl-constant-input）。
:::

::: check chk:smpl-quantization
1. 一个转换器的电压范围是从 $-1$ 到 $1$ 伏，共有 $12$ 位。步长和最大的舍入误差分别是多少？
2. 输入始终为 $0.3\, \Delta$。无抖动时误差是多少？减去抖动后，误差服从什么分布？
:::
