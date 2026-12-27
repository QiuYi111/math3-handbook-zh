---
title: 答案与解法
---

## 自我检测

::: answer chk:ltis-opening
1. 这里$x[n] = (-1)^n = e^{i\pi n}$，所以$\omega = \pi$。对于递归，输出依次是$-\frac13 (-1)^n$，然后$0$，然后$\frac{1}{19} (-1)^n$。
2. 因子$\frac13 (1 + 2 \cos \omega)$在$\cos \omega = -\frac12$时为$0$，所以$\omega = \frac{2\pi}{3}$。一个周期有$3$个样本。这个单音信号一个完整周期的平均值是$0$。
3. 它是线性的，因为$n (a x[n] + b z[n]) = a\, n x[n] + b\, n z[n]$。它不是时不变的。对于输入$Sx$，它给出$n\, x[n-1]$，而延迟后的输出是$(n-1)\, x[n-1]$。
:::

::: answer chk:ltis-impulse
1. $h = \delta - S\delta$，即$h[0] = 1$和$h[1] = -1$。延迟三步得到的是$h = S^3 \delta$，其中有一个样本$h[3] = 1$。
2. 输出在时刻$0, 1, 2, 3$为$2h + 5 S^2 h = (2, 2, 0, 0) + (0, 0, 5, 5) = (2, 2, 5, 5)$。
3. 序列$x[1], x[2], \dots$收敛于$3$，而 Banach 极限等于收敛序列的极限。因此$Tx$是常值信号$3$。取$h = 0$时，和为$0$。
:::

::: answer chk:ltis-convolution
1. 多项式得出$(1 + 2t^2)(1 + t + t^2) = 1 + t + 3t^2 + 2t^3 + 2t^4$，因此输出为$(1, 1, 3, 2, 2)$。采用反向响应时，各项和为$1$、$0 + 1$、$2 + 0 + 1$、$2 + 0$和$2$。
2. 只有递归是因果的。另外两个用到了$x[n+1]$。这两个是 FIR 滤波器，各有三个抽头。递归的响应是$0.1 \cdot 0.9^n$，对于$n \ge 0$，它永远不为$0$，所以它是 IIR 滤波器。
:::

::: answer chk:ltis-stability
1. 不，因为$\sum \frac{1}{n+1}$发散。当单位阶跃作为输入时，输出在$n \ge 0$处为$1 + \frac12 + \dots + \frac{1}{n+1}$，其值无界增长。
2. $\lVert h \rVert_1 = 1 + 1 = 2$。输入$(-1)^n$给出$(-1)^n - (-1)^{n-1} = 2 (-1)^n$，并达到这个值。
:::

::: answer chk:ltis-frequency
1. $\hat h(\omega) = 1 - e^{-i\omega}$，结合$\hat h(0) = 0$和$\hat h(\pi) = 2$。
2. 幅值为$2$，相位为$-\frac{\pi}{2}$，因此由@prop:ltis-eigenvectors[(c)]，输出是$2 \cos\big( \frac{\pi n}{2} - \frac{\pi}{2} \big) = 2 \sin \frac{\pi n}{2}$。
3. 在$\ell^2$上，最大值为$\frac13 \lvert 1 + 2 \cos \omega \rvert$，值为$1$，在$\omega = 0$处取得。在$\ell^\infty$上，它是$\lVert h \rVert_1 = 1$。对于$h \ge 0$，两个范数都是$\hat h(0)$。
:::

::: answer chk:ltis-delay
1. $20 \log_{10} 0.5 = -6.02$分贝。增益$-40$分贝对应$10^{-2} = 0.01$。
2. $\hat h(\omega) = e^{-3i\omega}$的相位是$-3\omega$。两种情况下延迟都是$3$个采样点。
:::

::: answer chk:ltis-matched
1. $r[0] = 3$、$r[1] = 1 \cdot 1 + (-1) \cdot 1 = 0$和$r[2] = (-1) \cdot 1 = -1$。由对称性得$r[-1] = 0$和$r[-2] = -1$。这是长度为3的巴克码。
2. 由@eq:ltis-noise-gain可知$4 \cdot (1 + 1 + 1 + 1) = 16$。
3. $h[n] = \overline{s[2-n]}$给出$h = (-i, 2, 1)$。在时刻$2$的输出为$s[0] h[2] + s[1] h[1] + s[2] h[0] = 1 + 4 + i(-i) = 6$，即$s$的能量。
:::

::: answer chk:ltis-continuous
1. 这个常值信号对应于频率$\xi = 0$的单音信号，并且$\hat h(0) = 1$。所以电压是$5$伏。没有电流。
2. $RC = 10^{-3}$ s，因此频率又是$\frac{1}{2\pi RC} = 159.155$赫兹。仅$RC$的乘积重要。
:::

## 练习题

::: solution exr:ltis-convolve
这些副本分别是：从时间$0$来的$1 \cdot (1, -1)$，从时间$1$来的$2 \cdot (1, -1)$，以及从时间$2$来的$3 \cdot (1, -1)$。它们之和为$(1, -1 + 2, -2 + 3, -3) = (1, 1, 1, -3)$。用反向响应计算，这些和依次为$1 \cdot 1$，然后$2 \cdot 1 - 1$，然后$3 \cdot 1 - 2$，最后$-3$。滤波器取相邻项的差，所以输出之和会相消。用多项式来说，样本之和是在$t = 1$处的值，并且$H(1) = 1 - 1 = 0$。
:::

::: solution exr:ltis-six-systems
1. 线性且时不变的，其中$h = S^2\delta - 3\delta$。
2. 线性，但非时不变。对于输入$Sx$，输出为$x[-n-1]$，延迟后的输出为$x[-(n-1)] = x[-n+1]$。
3. 非线性，因为输入$0$产生输出$1$。它具有时不变性。
4. 非线性，因为输入$x$和$-x$产生相同的输出。它具有时不变性。
5. 线性，但不是时不变的。在时刻$0$的脉冲输出为$1$，在时刻$2$的脉冲输出为$0$。
6. 线性且时不变。令$j = k - 1$，则$\sum_{k \le n} x[k-1] = \sum_{j \le n-1} x[j]$。脉冲响应是单位阶跃。
:::

::: solution exr:ltis-average-response
$\hat h(\omega) = \frac13 (1 + e^{-i\omega} + e^{-2i\omega}) = \frac13 e^{-i\omega} (1 + 2 \cos \omega)$。零点是$\omega = \pm \frac{2\pi}{3}$。该滤波器滤除所有周期为$3$且均值为$0$的信号，因为平均是在一个完整周期上进行的。

十二个值的平均的因子是$\hat h(\omega) = \frac{1}{12} \sum_{k=0}^{11} e^{-ik\omega}$。由几何和可知，它等于$0$当且仅当$e^{-12i\omega} = 1$和$e^{-i\omega} \ne 1$，即在$\omega = \frac{2\pi j}{12}$处，其中$j = 1, \dots, 11$。这些单音信号合在一起，给出所有周期为十二个月且均值为$0$的模式。因此，平均消除了季节性变化，保留了缓慢的趋势。
:::

::: solution exr:ltis-chain
$\frac{1}{16}(1 + 4t + 6t^2 + 4t^3 + t^4) = \big( \frac{1+t}{2} \big)^4$。所以这个滤波器是取两个相邻值的平均，并应用四次。两个相邻值的平均的响应是$\frac12(1 + e^{-i\omega}) = e^{-i\omega/2} \cos \frac{\omega}{2}$。该串联滤波器的增益是$\cos^4 \frac{\omega}{2}$。在$\omega = \frac{\pi}{2}$处，增益是$\big( \frac{1}{\sqrt2} \big)^4 = \frac14$，即$20 \log_{10} \frac14 = -12.04$分贝。
:::

::: solution exr:ltis-eigenvectors
（b）方程$Sx = \lambda x$说明，对所有$n$有$x[n-1] = \lambda\, x[n]$。如果$\lambda = 0$，那么$x = 0$，而这已被排除。所以$x[n] = \lambda^{-1} x[n-1]$，双向归纳可得对所有$n \in \mathbb{Z}$有$x[n] = \lambda^{-n} x[0]$。由于$x \ne 0$，所以$x[0] \ne 0$。如果$\lvert \lambda \rvert < 1$，当$n \to \infty$时$\lvert x[n] \rvert \to \infty$。如果$\lvert \lambda \rvert > 1$，当$n \to -\infty$时$\lvert x[n] \rvert \to \infty$。所以有界的$x$有$\lvert \lambda \rvert = 1$。记$\lambda = e^{-i\omega}$。则$x = x[0]\, e_\omega$。反过来，$S e_\omega = e^{-i\omega} e_\omega$。

（c）如果$h$是实值的，那么$\overline{\hat h(\omega)} = \sum_n h[n]\, e^{in\omega} = \hat h(-\omega)$。与实值的$h$做卷积，会把输入的实部映为输出的实部。输入$e_\omega$的实部是$\cos \omega n$。由（a）可知，它的输出是$\hat h(\omega)\, e^{i\omega n} = \lvert \hat h(\omega) \rvert\, e^{i(\omega n + \theta)}$，实部为$\lvert \hat h(\omega) \rvert \cos(\omega n + \theta)$。
:::

::: solution exr:ltis-step-response
响应是$h[n] = (1-a)\, a^n$对应$n \ge 0$。对于输入$u$，输出是$y[n] = \sum_{k=0}^n h[k] = 1 - a^{n+1}$对应$n \ge 0$，以及$0$之前。对于$a = 0.9$，我们需要$0.9^{n+1} \le 0.05$，即$n + 1 \ge \frac{\log 0.05}{\log 0.9} = 28.4$。因此，$y$首先在$n = 28$达到$0.95$，对应步骤的第29个样本。

对于一个稳定的因果滤波器，$y[n] = \sum_{k=0}^n h[k]$趋近于$\sum_k h[k] = \hat h(0)$，因为级数收敛。
:::

::: solution exr:ltis-autocorrelation
（a）$r_x[0] = \sum_n x[n]\, \overline{x[n]} = \lVert x \rVert_2^2$。利用$m = n - k$，$r_x[-k] = \sum_n x[n-k]\, \overline{x[n]} = \sum_m x[m]\, \overline{x[m+k]} = \overline{r_x[k]}$。

（b）$\langle S^k x, x \rangle = \sum_n \overline{x[n-k]}\, x[n] = r_x[k]$。映射$x \mapsto \hat x$保持内积（@prop:ltwo-polarized，其中用下标$-n$代替$n$），且$S^k x$的变换是$e^{-ik\omega} \hat x$。所以
$$ r_x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{e^{-ik\omega}\, \hat x(\omega)}\; \hat x(\omega)\, d\omega = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, e^{ik\omega}\, d\omega . $$
如果$x \in \ell^1$，则由@prop:ltis-convolution-rules得$\tilde x \in \ell^1$和$r_x = x * \tilde x \in \ell^1$。由@eq:ltis-product-rule，它的变换是$\hat x \cdot \overline{\hat x} = \lvert \hat x \rvert^2$。

（c）由柯西-施瓦茨不等式可知，$\lvert r_x[k] \rvert \le \lVert S^k x \rVert_2 \lVert x \rVert_2 = \lVert x \rVert_2^2$。设$x \ne 0$，并假设对某个$k \ne 0$成立等号。则$S^k x = c\, x$，且$\lvert c \rvert = 1$，因为两边具有相同的范数。所以$\lvert x[n-k] \rvert = \lvert x[n] \rvert$对所有$n$成立，且$\lvert x \rvert$具有周期$\lvert k \rvert$。一个不满足$0$的周期信号具有无限能量，这与$x \in \ell^2$矛盾。
:::

::: solution exr:ltis-remove-constant
（a）条件是$h[0] + h[1] = 0$和$h[0] - h[1] = 1$。所以$h = (\frac12, -\frac12)$。响应是$\frac12(1 - e^{-i\omega}) = i\, e^{-i\omega/2} \sin \frac{\omega}{2}$，增益为$\lvert \sin \frac{\omega}{2} \rvert$。

（b）由@eq:ltis-rational可知响应为$\hat h(\omega) = \frac{1+a}{2} \cdot \frac{1 - e^{-i\omega}}{1 - a\, e^{-i\omega}}$。在$\omega = 0$处其值为$0$。在$\omega = \pi$处其值为$\frac{1+a}{2} \cdot \frac{2}{1+a} = 1$。增益满足
$$ \lvert \hat h(\omega) \rvert^2 = \frac{(1+a)^2}{4} \cdot \frac{2 - 2 \cos \omega}{1 - 2a \cos \omega + a^2} . $$
当$a = 0.9$且$\omega = 0.5$时，增益为$0.979$。图(a)的滤波器的增益为$\sin 0.25 = 0.247$，因此也能滤除大部分慢变化的音调。递推去掉了常数，保留了几乎其他所有的音调。代价是响应启动较慢：某个时刻开始时为常数的信号，会像$0.9^n$一样衰减。
:::

::: solution exr:ltis-delay-at-zero
响应为$h[n] = a^n$，其中$n \ge 0$，且满足$\sum_n n\, a^n e^{-in\omega} = \frac{a e^{-i\omega}}{(1 - a e^{-i\omega})^2}$。除以$\hat h$可得$\tau(\omega) = \operatorname{Re} \frac{a e^{-i\omega}}{1 - a e^{-i\omega}}$。在$\omega = 0$处这是$\frac{a}{1-a}$。在$\omega = \pi$处这是$\frac{-a}{1+a}$，当$a > 0$时为负。当$a < 0$时两端互换：滤波器通过快速变化的音调，并把它们延迟。
:::

::: solution exr:ltis-noise-gain
（a）由@eq:ltis-noise-gain可知方差为$\sigma^2 \sum_n \lvert h[n] \rvert^2$。对$L$个抽头取常数$1$，用柯西-施瓦茨不等式得$1 = \lvert \sum_n h[n] \rvert^2 \le L \sum_n \lvert h[n] \rvert^2$。所以方差至少为$\sigma^2/L$。只有当所有$L$个抽头都相等时才取等号，此时每个抽头为$\frac1L$。

（b）$\sum_{n \ge 0} (1-a)^2 a^{2n} = \frac{(1-a)^2}{1-a^2} = \frac{1-a}{1+a}$。当$L = \frac{1+a}{1-a}$时它为$\frac1L$，即当该值为整数时成立。由@eq:ltis-linear-phase可知，$L$个样本的因果平均延迟为$\frac{L-1}{2} = \frac{a}{1-a}$，与在$\omega = 0$处的递推延迟相同（@exr:ltis-delay-at-zero）。对于$a = 0.9$，这得到$L = 19$和延迟$9$。因此，只存一个值的递推与取最近19个样本的平均一样能消除白噪声，且对慢信号延迟相同。
:::

::: solution exr:ltis-banach-limit
按$L(u + iv) = L(u) + iL(v)$把$L$推广到复序列，其中$u, v$为实数。此时$L$关于$\mathbb{C}$是线性的，并且仍忽略首项。所以$T$是线性的。

*有界。* 设$x \in \ell^\infty$，记$L(x)$为$L(x[1], x[2], \dots)$。选取$\alpha$满足$e^{i\alpha} L(x) = \lvert L(x) \rvert$。则$\lvert L(x) \rvert = L(e^{i\alpha} x)$为实数，因此它是$L(v)$，其中$v[n] = \operatorname{Re}(e^{i\alpha} x[n])$为实序列。由于$v[n] \le \lVert x \rVert_\infty$，且$L$在非负序列上非负，故$L(v) \le \lVert x \rVert_\infty L(1) = \lVert x \rVert_\infty$。所以$\lVert T \rVert \le 1$。常值信号$1$满足$T1 = 1$，因为$L(1, 1, \dots) = 1$。所以$\lVert T \rVert = 1$。

*时不变。* $T(Sx)$是常数$L(x[0], x[1], x[2], \dots)$。去掉首项得到$L(x[1], x[2], \dots)$。所以$T(Sx) = Tx$。信号$Tx$是常数，所以$S(Tx) = Tx$也成立。

*脉冲响应。* 由于$\delta[1] = \delta[2] = \dots = 0$，所以$T\delta$是常数$L(0, 0, \dots) = 0$。
:::

::: solution exr:ltis-hilbert
设$m(\omega) = -i$在$(0, \pi)$上，$m(\omega) = i$在$(-\pi, 0)$上。由@eq:ltis-inversion可知，变换为$m$的信号是
$$ \frac{1}{2\pi} \Big( i \int_{-\pi}^0 e^{in\omega}\, d\omega - i \int_0^\pi e^{in\omega}\, d\omega \Big) = \frac{1}{2\pi} \int_0^\pi (-i) \big( e^{in\omega} - e^{-in\omega} \big)\, d\omega = \frac1\pi \int_0^\pi \sin n\omega\, d\omega . $$
对$n \ne 0$，这是$\frac{1 - \cos \pi n}{\pi n} = \frac{1 - (-1)^n}{\pi n}$；对$n = 0$，它是$0$。所以对奇数$n$它是$\frac{2}{\pi n}$，对偶数$n$它是$0$，也就是$h$。由此得$h \in \ell^2$和$\hat h = m$。

由@thm:ltis-multiplier可知，$T_m$是$\ell^2$上的有界线性时不变系统，范数为$\lVert m \rVert_\infty = 1$。其脉冲响应为$h$，由@thm:ltis-convolution取$p = 2$可知它正是$x \mapsto x * h$。由于$\lvert m \rvert = 1$几乎处处成立，故$\lVert T_m x \rVert_2 = \lVert m \hat x \rVert_2 = \lVert x \rVert_2$。由于$m^2 = -1$几乎处处成立，故$T_m T_m x = -x$。

级数$\sum_n \lvert h[n] \rvert = \frac4\pi \big( 1 + \frac13 + \frac15 + \dots \big)$发散。由@thm:ltis-stability可知，该滤波器不稳定。
:::

::: solution exr:ltis-unbounded
当$h, x \in \ell^2$时，柯西-施瓦茨不等式给出$\sum_k \lvert x[k]\, h[n-k] \rvert \le \lVert x \rVert_2 \lVert h \rVert_2$。因此$x * h$存在且有界。

当$n \ge 1$时取$h[n] = \frac1n$，否则取$h[n] = 0$。对$N \ge 2$，当$1 \le k \le 2N$时取$x[k] = 1$，否则取$x[k] = 0$，于是$\lVert x \rVert_2^2 = 2N$。当$N < n \le 2N$时输出为$\sum_{j=1}^{n-1} \frac1j \ge \sum_{j=1}^{N} \frac1j \ge \log N$。所以$\lVert x * h \rVert_2^2 \ge N (\log N)^2$，且$\lVert x * h \rVert_2 / \lVert x \rVert_2 \ge \frac{1}{\sqrt2} \log N$。对任意$N$都没有常数能给出上界。

一般地，设$x \mapsto x * h$将$\ell^2$有界地映射到$\ell^2$。它是LTI系统，所以由@thm:ltis-multiplier可知$\hat h$属于$L^\infty$。因此，每个变换在零测集外有界的$h \in \ell^2$都是例子，而且这些就是全部例子：对$\hat h \in L^\infty$，系统$T_{\hat h}$有界，并等于与@thm:ltis-convolution卷积。例如，$h$在$[-\pi, \pi]$上由$\hat h(\omega) = \lvert \omega \rvert^{-1/4}$给出，它属于$\ell^2$，因为$\lvert \omega \rvert^{-1/2}$可积。
:::

::: solution exr:ltis-colored-noise
由于$g^* w = \sum_j \overline{g_j}\, w_j$，我们有$\mathbb{E}\, \lvert g^* w \rvert^2 = \sum_{j,k} \overline{g_j}\, K_{jk}\, g_k = g^* K g$。当$g \ne 0$时它为正。矩阵$K$是埃尔米特正定矩阵，所以它有埃尔米特正定的平方根$K^{1/2}$，其逆为$K^{-1/2}$。令$f = K^{1/2} g$和$z = K^{-1/2} s$。则$g^* s = f^* z$和$g^* K g = f^* f$。由柯西-施瓦茨不等式，
$$ \lvert g^* s \rvert^2 = \lvert f^* z \rvert^2 \le (f^* f)(z^* z) = (g^* K g)(s^* K^{-1} s) . $$
等号成立当且仅当$f = c\,z$，即$g = c\, K^{-1} s$，其中$c \ne 0$。对$K = \sigma^2 I$，这就是匹配滤波器$g = c\, s$。当各项不相关时，$K$是对角矩阵，且$g_j = c\, s_j / \sigma_j^2$：噪声大的样本权重小。

上述计算还给出了一种做法。将记录乘以$K^{-1/2}$。这使噪声变成白噪声，并把$s$变成$z$。然后对$z$使用匹配滤波器。
:::

::: solution exr:ltis-barker-search
把一个序列写成数的二进制位。函数`LowSides`在`examples/C6/lti/`中把这个数与它自身移位$k$位后的数比较，从符号不同的个数得到$r[k]$。对于13个符号，它找出8192个序列中的4个：第1.7节的编码、它的相反数编码、每隔一个符号变号的编码，以及后者的相反数编码。所有符号都变号时$r[k]$不变，每隔一个符号变号时$r[k]$乘以$(-1)^k$。把编码倒过来读，就是每隔一个符号变号，所以取反序列不会产生新的结果。

其他长度下的计数如下。

| 长度 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 计数 | 4 | 4 | 8 | 4 | 0 | 4 | 0 | 0 | 0 | 4 | 0 | 4 | 0 | 0 | 0 |
:::

::: solution exr:ltis-lean-energy
把每一项写成$(1/4)^n$，再用等比级数求和$(1 - \frac14)^{-1} = \frac43$。

```lean
import Mathlib

theorem ltis_energy_half : ∑' n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = 4 / 3 := by
  have h : ∀ n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = (1 / 4 : ℝ) ^ n := by
    intro n
    rw [← pow_mul, mul_comm, pow_mul]
    norm_num
  rw [tsum_congr h, tsum_geometric_of_norm_lt_one (by norm_num)]
  norm_num
```
:::
