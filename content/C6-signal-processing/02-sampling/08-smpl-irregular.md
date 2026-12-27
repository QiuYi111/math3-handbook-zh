---
title: 频带与不均匀的时间点
---

一家广播电台使用$910$到$930$kHz的频率。其信号的奈奎斯特速率是$1860$kHz，尽管频带只有$20$kHz宽。我们必须每秒取$1860000$个样本吗？如果采样时间不均匀呢？

## 对频带信号采样

实信号的负频率部分也有信号。因此考察函数，其变换在$[-b, -a] \cup [a, b]$之外为$0$。以低于$2b$的速率对它采样，称为**带通采样**。

::: proposition prop:smpl-bandpass (带通采样) {lean="none: the bandpass sampling formula needs the sampling theorem for functions with a spectrum in two bands, which Mathlib does not have"}
设$0 \le a < b$，$B = b - a$，而$\frac aB$是整数。设$f \in L^2(\mathbb{R})$连续，并且对几乎所有$\xi$都在$[-b, -a] \cup [a, b]$之外有$\hat f(\xi) = 0$。那么对$F = 2B$和每个实数$t$，
$$ f(t) = \sum_n f(n/F)\, k(t - n/F) \quad \text{with } k(t) = \frac1B \big( b \operatorname{sinc}(2bt) - a \operatorname{sinc}(2at) \big) , $$ {#eq:smpl-bandpass}
并且对$|n| \le N$的求和在$t$上一致收敛。
:::

::: proof
设$m = \frac aB$和$T = [-b, -a] \cup [a, b]$。把实数轴分成单元格$I_j = [jB, (j + 1)B]$（$j \in \mathbb{Z}$）。那么$[a, b] = I_m$且$[-b, -a] = I_{-m-1}$。移动$F = 2B$的整数倍时，单元格的序号改变偶数。$m$和$-m - 1$中一个是偶数，另一个是奇数。所以平移后的$T$的副本覆盖每个单元格一次，只在端点处重叠，而端点构成零测集。

因此，在$T$上的函数与直线上周期为$F$的函数只差一个零测集，并且两者在$T$上的积分等于在一个周期上的积分。函数$F^{-1/2} e^{-2\pi i n\xi/F}$是单个周期上的完备正交系，因此也是$L^2(T)$的完备正交系。$\hat f$的系数是$F^{-1/2} \int_T \hat f(\xi)\, e^{2\pi i n\xi/F} \, d\xi = F^{-1/2} f(\frac nF)$，这是由连续$f$的逆变换公式得到的。因此等式$\hat f = \frac1F \sum_n f(\frac nF)\, e^{-2\pi i n\xi/F}$在$L^2(T)$中成立，再在$L^1(T)$中成立，因为$T$有界。每一项的逆变换是满足$k(t) = \frac1F \int_T e^{2\pi i t\xi} \, d\xi$的$f(\frac nF) k(t - \frac nF)$。这就是@eq:smpl-bandpass的$k$。$L^1(T)$中的收敛推出$t$上的一致收敛。
:::

样本把频带折叠到$[0, B]$上。如果$\frac aB$不是整数，频带会跨过单元格的边界，折叠到自身上。这时把频带加宽：令$m = \lfloor \frac aB \rfloor$和$a' = \frac{m}{m + 1} b$。于是$a' \le a$，且$\frac{a'}{b - a'} = m$是整数。速率变为$2(b - a') = \frac{2b}{m + 1}$。

::: example ex:smpl-radio (广播站)
对于$a = 910$和$b = 930$kHz，有$B = 20$和$\frac aB = 45.5$。所以$m = 45$，采样速率是$\frac{1860}{46} = 40.43$kHz。这比奈奎斯特速率小$46$倍。
:::

::: pitfall pit:smpl-band-edges
频带边缘的纯音可能丢失。当$a = mB$时，$\sin(2\pi a t)$在时刻$\frac{n}{2B}$的样本值为$\sin(\pi m n) = 0$。这个纯音不在$L^2(\mathbb{R})$中，所以这不与@prop:smpl-bandpass矛盾。因此要在频带两侧各留一段空白。
:::

## 不均匀的时间

现在频带又是$[-\frac W2, \frac W2]$，采样时刻为$t_j$，$j \in \mathbb{Z}$，从$-\infty$增大到$\infty$。由数值$f(t_j)$求$f$，就是**不规则采样**问题。可以先试一个估计：把每个样本从它前一个中点到后一个中点保持不变，再去掉频带以外的频率。然后用样本值减去估计值，并对这些差值重复同样的步骤。

对于连续函数$h$，设$m_j = \frac{t_j + t_{j+1}}{2}$，并设$Vh$为满足$Vh(t) = h(t_j)$（$m_{j-1} \le t < m_j$）的函数。设$P_W$为频带$[-\frac W2, \frac W2]$（@def:smpl-prefilter）的理想滤波器。

::: theorem thm:smpl-irregular (不规则样本的迭代方法) {lean="none: the iteration needs the Paley-Wiener space, the projection P_W and the Wirtinger inequality for uneven samples, none of which Mathlib has in this form"}
设$f$连续且带限于$[-\frac W2, \frac W2]$。对所有$j$，有$t_{j+1} - t_j \le \delta$，且满足$\delta W < 1$。定义$f_0 = 0$和
$$ f_{k+1} = f_k + P_W V(f - f_k) \qquad (k \ge 0) . $$ {#eq:smpl-iteration}
那么$\lVert f - f_k \rVert \le (\delta W)^k\, \lVert f \rVert$，并且对每个$t$都有$|f(t) - f_k(t)| \le \sqrt W\, (\delta W)^k\, \lVert f \rVert$。这里的范数是$L^2(\mathbb{R})$中的范数。
:::

::: proof
设$h$连续且带限于$[-\frac W2, \frac W2]$。我们来证明$\lVert h - P_W V h \rVert \le \delta W \lVert h \rVert$。

取从样本点$t_j$到下一个中点$m_j$的区间。它的长度是$\ell = \frac{t_{j+1} - t_j}{2} \le \frac\delta2$。在该区间上$Vh = h(t_j)$，所以差值$d = h - Vh$在$t_j$处为$0$。它在$m_j$处不一定是$0$。把它反射：令$d(m_j + s) = d(m_j - s)$，其中$0 \le s \le \ell$。于是$d$在长度为$2\ell \le \delta$的区间上连续且分段$C^1$，并且在两端都为$0$。由Wirtinger不等式（@prop:fwrk-wirtinger-interval），有$\int |d|^2 \le \big( \frac{2\ell}{\pi} \big)^2 \int |d'|^2$，该不等式在长区间上成立。两个半区间对两个积分的贡献相等，所以该不等式在短区间上也成立，其中$d' = h'$。从$m_{j-1}$到$t_j$的区间同样成立。把所有区间相加，得$\lVert h - Vh \rVert \le \frac\delta\pi \lVert h' \rVert$。

$h'$的变换是$2\pi i \xi\, \hat h(\xi)$，其中$|\xi| \le \frac W2$，所以由Plancherel定理$\lVert h' \rVert \le \pi W \lVert h \rVert$。合起来得$\lVert h - Vh \rVert \le \delta W \lVert h \rVert$。最后，由$h = P_W h$和$P_W$不增大范数，得$\lVert h - P_W V h \rVert = \lVert P_W(h - Vh) \rVert \le \delta W \lVert h \rVert$。

把这用到$h = f - f_k$上，它在归纳假设下是带限的。由@eq:smpl-iteration$f - f_{k+1} = h - P_W V h$。所以每一步至多把误差范数乘以$\delta W$。逐点的上界是@eq:psum-band-sup。
:::

所以每个间隙必须短于$\frac1W$，即奈奎斯特速率的步长。程序`Irregular`在`examples/C6/sampling/`中使用了周期为$1$、频率为$|k| \le K$的函数。证明与傅里叶级数代替变换、以及$W = 2K$相同。

::: algorithm alg:smpl-irregular (由不均匀样本重建)
1. 输入：一个周期内的时刻$t_j$，数值$y_j = f(t_j)$，一个数$K$，使得$f$只含频率$|k| \le K$，以及要迭代的步数。最大间隙（包括跨越周期末端的间隙）小于$\frac{1}{2K}$。
2. 从初始猜测$0$开始。
3. 每一步用$y_j$减去猜测值在$t_j$处的取值。令这些差值从每个中点保持到下一个中点，并把得到的阶梯函数在$|k| \le K$处的傅里叶系数加到猜测值上。
4. 输出：猜测值，每一步至多把误差乘以$2K\delta$。
:::

::: example ex:smpl-irregular (九个不均匀的样本)
周期为$1$的函数只含频率$|k| \le 3$，所以$W = 6$。它在九个时刻给出，最大间隔为$\delta = 0.14$，所以$\delta W = 0.84$。@fig:smpl-irregular展示了前两次猜测和误差。经过$8$步，误差界变为$\lVert f \rVert$的$0.84^8 = 0.25$，实际误差是该界的$0.0006$。
:::

::: figure fig:smpl-irregular {fig=c6-smpl-irregular width=0.95}
(a) 函数（实线）、它的九个样本点、第一次猜测（点线）和第二次猜测（虚线）。(b) 迭代$k$步后的误差范数除以$\lVert f \rVert$（圆点），以及上界$(\delta W)^k$（灰线）。
:::

## 需要多少个样本

设$T$为有限个有界区间的并集，总长度为$|T|$。设$t_j$中任意两个时刻的距离至少是$d > 0$。假设采样是稳定的：频谱位于$T$中的任何函数，其能量不超过其样本平方和的常数倍。在任意长度为$R$的区间内取最少的采样时刻数，再除以$R$。Landau证明了，当$R \to \infty$时，这个商的下极限至少是$|T|$[@landau1967]。我们叙述这个定理而不给出证明（@exr:smpl-landau）。

所以起作用的是谱的长度，而不是最高频率。@prop:smpl-bandpass中的速率$2B$是两个频带的总长度，所以没有稳定方法能用更少的样本。

::: check chk:smpl-irregular
1. 信号的频带从$30$到$40$kHz。@prop:smpl-bandpass给出的速率是多少？$33$kHz的纯音会折叠到哪个频率？
2. 如果我们令每个样本保持到下一个样本处，而不是保持到前后两个中点，因子$\delta W$会怎样变化？
:::
