---
title: 答案与解法
---

## 自我检测

::: answer chk:fftp-opening
1. 距离是$\frac{48000}{2000} = 24$赫兹。由$\frac{440}{24} = 18.33$可知，最近的频点是 18 号，位于 432 赫兹。
2. $X[7] = 2 + i$和$X[5] = -4i$。对于一个实数记录，$X[0]$和$X[4]$是实数，但你不知道它们的值。
3. 至少一秒，最好两秒。距离$\frac FN$等于记录时长（以秒计）的倒数，所以提高采样率没有帮助。
:::

::: answer chk:fftp-windows
1. 用矩形窗只有第 10 个频点。用 Hann 窗则是第 9、10 和 11 个频点，见@prop:fftp-cosine-windows(c)。
2. 矩形窗。它的主瓣在离峰值一个频点处结束，而其他窗的主瓣则在离峰值两个或更多频点处结束。当两个振幅相等时，旁瓣影响不大。
3. $\hat w(0) = \frac N2$，以及$\sum w[n]^2 = N(\frac14 + \frac18) = \frac{3N}{8}$用于$N \ge 3$。噪声带宽是$N \cdot \frac{3N}{8} \cdot \frac{4}{N^2} = \frac32$。
:::

::: answer chk:fftp-factoring
1. $12 = 2 \cdot 2 \cdot 3$给出$12 \cdot (7 + 2) = 108$次乘法，而$144$次则与此对照。对于这么短的长度，收益很小。
2. $N = 8$，且$k_2$取$0$或$1$。当$k_2 = 1$且$n_1 = 1, 2, 3$时，因子是$e^{-\pi i/4}$、$-i$和$e^{-3\pi i/4}$。其余情况是$1$。
3. 它展示了一段更短记录的变换。频点间隔为$\frac{F}{1008}$，原先落在某个频点上的音调现在位于两个频点之间。乘法次数为$1008 \cdot (21 + 7 - 1) = 27216$。
:::

::: answer chk:fftp-bluestein
1. 对于$N = 500$我们需要$L \ge 999$，所以$L = 1024$。对于$N = 520$我们需要$L \ge 1039$，所以$L = 2048$。
2. $c = (1, e^{-\pi i/3}, e^{-4\pi i/3})$。于是$c[3] = e^{-3\pi i} = -1$，这不等于$c[0]$，因为$N$是奇数。
3. 一个长度为$2^t$的变换大约只需四分之一的工作量或更少，因为布卢斯泰因算法至少需要两个长度为$L \ge 2N - 1$的变换。此外，舍入误差也更少。
:::

::: answer chk:fftp-overlap
1. 这里 $M = 2$。块 $j$在 $4j \le n \le 4j + 5$处输出。因此 $n = 4j$ 和 $n = 4j + 1$ 对 $j \ge 1$ 有两方面的贡献。
2. 长度为$B$的圆周卷积将块的最后$M$个输出叠在它的前$M$个输出之上。这些和无法分离。
3. $B = 4096 - 128 = 3968$个样本，即$0.496$秒。
:::

::: answer chk:fftp-toeplitz
1. 是的，$(j - k) \bmod N$仅依赖于$j - k$。乘积也是循环矩阵：$C_c C_d x = c \circledast (d \circledast x) = (c \circledast d) \circledast x$。
2. $\hat t(\omega) = 2 - 2\cos \omega$，在$\omega = 0$处为$0$。因此$\hat t > 0$不成立。$C_N$的每一行之和为$2 - 1 - 1 = 0$，所以$C_N \cdot (1, \dots, 1) = 0$，且$C_N$是奇异矩阵。
3. 至多 $2K$。尾部 @eq:fftp-tail 为 $0$，因此该定理对每个 $\varepsilon > 0$ 成立。
:::

::: answer chk:fftp-rounding
1. 因因子为 2。分母接近 1，所以影响很小。
2. 误差按一阶相加。除以$N = 2^t$在二进制算术中是精确的，所以误差上界为$2 \cdot 4.83\, u \log_2 N$。
3. 不对。$X$的范数是$N = 65536$，因此该定理允许范数上的误差最多为$4.6 \cdot 10^{-6} \cdot 65536 = 0.30$。
:::

::: answer chk:fftp-periodogram
1. 这些段有256个样本。均值是$1$，标准差是$\frac{1}{\sqrt8} = 0.354$。在$0$与折叠频率之间有$127$个区间。
2. 在这个频格中$e^{-5} = 0.0067$。对于最大的一个，$1 - (1 - e^{-5})^{511} = 0.968$。所以这样的峰值几乎总是噪声造成的。
3. 它们服从另一个分布律：用$\sigma^2 \chi^2(1)$代替指数分布律。它在大值处权重更大。信号的常数部分也会出现在第 0 个频格。
:::

## 解答

::: solution exr:fftp-bin-distance
间距为$\frac{44100}{4096} = 10.7666$ Hz，位置为$\frac{440 \cdot 4096}{44100} = 40.87$。记录持续$\frac{4096}{44100} = 0.0929$秒，这正是间距的倒数。
:::

::: solution exr:fftp-half-ones
$X[0] = 4$。对于$k \ne 0$，几何和为
$$ X[k] = \frac{1 - e^{-\pi i k}}{1 - e^{-\pi i k/4}} . $$
对于偶数$k \ne 0$，结果是$0$。对于奇数$k$，分子是$2$，且$\frac{2}{1 - e^{-i\theta}} = 1 - i \cot \frac\theta2$，其中$\theta = \frac{\pi k}{4}$。由于$\cot \frac\pi8 = 1 + \sqrt2$和$\cot \frac{3\pi}{8} = \sqrt2 - 1$，
$$ X = \big( 4,\ 1 - 2.4142\, i,\ 0,\ 1 - 0.4142\, i,\ 0,\ 1 + 0.4142\, i,\ 0,\ 1 + 2.4142\, i \big) . $$
在$k = 1$和$k = 3$处的大小分别为$2.6131$和$1.0824$。该记录是长度为$4$的常数记录，后面补了四个零。因此偶数项对应长度为 4 的频格，其中常数只出现在第 0 个频格；奇数项则显示曲线$\lvert \hat r \rvert$在相邻零点之间的部分。
:::

::: solution exr:fftp-circulant
$$ C = \begin{pmatrix} 4 & 1 & 0 & 1 \\ 1 & 4 & 1 & 0 \\ 0 & 1 & 4 & 1 \\ 1 & 0 & 1 & 4 \end{pmatrix} . $$
特征值是第一列的变换，即$4 + (-i)^k + i^k = 4 + 2\cos \frac{\pi k}{2}$，也就是$6, 4, 2, 4$。行列式是它们的乘积，$192$。
:::

::: solution exr:fftp-counts
$360 = 2^3 \cdot 3^2 \cdot 5$给出$360 \cdot (6 + 6 + 5 + 5) = 7920$。$1000 = 2^3 \cdot 5^3$给出$1000 \cdot (21 + 5) = 26000$。素数$1009$给出$1009^2 = 1018081$。$1024 = 2^{10}$给出$1024 \cdot (20 + 9) = 29696$。

如果精确的频格位置不重要，就补 15 个零并使用$1024$。曲线$\hat x$保持不变，只是还会在其他点看到它，这些点相隔$\frac{F}{1024}$。如果去掉 9 个样本，曲线本身会略有变化。如果$1009$的频格位置很重要，例如记录包含整数圈，就使用 Bluestein 算法，需要$26594$个乘积。
:::

::: solution exr:fftp-bins
(a) 将$\omega = \frac{2\pi k}{N}$代入$\hat x(\omega) = \sum_{n=0}^{N-1} x[n]\, e^{-in\omega}$。(b) 补的零对和没有贡献，所以$Y[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i kn/L}$。(c) 由于$e^{-2\pi i Nn/N} = 1$，有$X[N - k] = \sum_n x[n]\, e^{2\pi i kn/N}$；对于实数$x$，这是$X[k]$的共轭。每个大于$\frac N2$的下标都是$N - k$，其中$k$小于$\frac N2$。

反变换由$x$从$X[0], \dots, X[N-1]$得到，而$x$给出$\hat x$。用@eq:fftp-kernel展开后为：
$$ \hat x(\omega) = \frac1N \sum_{k=0}^{N-1} X[k]\, \hat r\big( \omega - \tfrac{2\pi k}{N} \big) . $$
所以每个填充值都是我们 previously 有的$N$值的组合。
:::

::: solution exr:fftp-hann
1. 汉宁窗的$w[n] = \frac12 - \frac14 e^{2\pi i n/N} - \frac14 e^{-2\pi i n/N}$，其中$0 \le n < N$。因子$e^{2\pi i jn/N}$在变换中把$\omega$换成$\omega - \frac{2\pi j}{N}$。所以
$$ \hat w(\omega) = \tfrac12 \hat r(\omega) - \tfrac14 \hat r\big( \omega - \tfrac{2\pi}{N} \big) - \tfrac14 \hat r\big( \omega + \tfrac{2\pi}{N} \big) , $$
即对$J = 1$和$a_0 = a_1 = \frac12$，@eq:fftp-cosine。对$x[n]\, w[n]$在第$k$个频格做同样的步骤，得到$\frac12 X[k] - \frac14 X[k-1] - \frac14 X[k+1]$。下标对$N$取模，因为$e^{-2\pi i kn/N}$关于$k$的周期为$N$。对于一般的$J$，把每一项$(-1)^j a_j \cos \frac{2\pi jn}{N}$写成$\frac{(-1)^j a_j}{2} (e^{2\pi i jn/N} + e^{-2\pi i jn/N})$，再相加。
2. $\hat r(\frac{2\pi \ell}{N})$为$0$，除非$\ell$是$N$的倍数。在$\hat w(\frac{2\pi k}{N})$中，各个取值分别对应$\ell = k$和$\ell = k \pm j$，其中$j \le J$。对于$J < k < N - J$，它们都严格位于$0$和$N$之间，所以所有项都是$0$。
3. $X = (N, 0, \dots, 0)$。所以各项在频格 0 处为$\frac N2$，在频格$1$和$N - 1$处为$-\frac N4$，其余全为$0$。
:::

::: solution exr:fftp-real
设$E$和$O$分别是$x[2n]$和$x[2n+1]$的长度为$\frac N2$的变换。由线性性质，$Z = E + iO$。两部分都是实数，所以由@prop:fftp-bins(c) 得$\overline{E[\frac N2 - k]} = E[k]$，对$O$也成立，其中下标对$\frac N2$取模。因此$\overline{Z[\frac N2 - k]} = E[k] - iO[k]$。把$Z[k]$与和、差相加减，得到两个公式。最后一步是把$N_1 = 2$代入@thm:fftp-cooley-tukey：外层求和有两项$E[k]$和$\pm e^{-2\pi i k/N} O[k]$。

对于$x = (0, \dots, 5)$，有$z = (i, 2 + 3i, 4 + 5i)$。于是$Z[0] = 6 + 9i$，所以$E[0] = 6$和$O[0] = 9$，如例子所示。由$E[1] = O[1] = -3 + \sqrt3\, i$得到$Z[1] = (-3 + \sqrt3\, i)(1 + i)$和$Z[2] = (-3 - \sqrt3\, i)(1 + i)$，公式返回$E[1]$和$O[1]$。
:::

::: solution exr:fftp-block-length
这里$M = 32$。代价$\frac{L(\log_2 L + 1)}{L - 32}$在$L = 64, 128, 256, 512$时分别为$14.00$、$10.67$、$10.29$和$10.67$。当$L \ge 1024$时，其值大于$\log_2 L + 1 \ge 11$。所以最好选$L = 256$，其中$B = 224$。

在实际实现中，每个变换只含一个块时，这是$4 \cdot 10.29 = 41.1$，比直接求和的$33$更差；一个变换含两个块时是$20.6$，这样更好。对于短滤波器，直接求和很难被超越。
:::

::: solution exr:fftp-padding
1. 设$f(d)$为商。对于$0 < d < 1$，$\log f$的导数是$\pi \cot \pi d - \frac\pi N \cot \frac{\pi d}{N} = \frac1d \big( g(\pi d) - g(\tfrac{\pi d}{N}) \big)$，带有$g(v) = v \cot v$。在$(0, \pi)$上，有$g'(v) = \frac{\sin 2v - 2v}{2 \sin^2 v} < 0$，因此$g(\pi d) < g(\frac{\pi d}{N})$成立于$N \ge 2$，且$f$递减。对于$1 \le d \le \frac N2$，有$f(d) \le \frac{1}{\sin(\pi/N)} < \frac{1}{\sin(\pi/(2N))} = f(\frac12)$。
2. 补零后变换中的第$j$项，是曲线在$\frac{jN}{L}$处（以旧频格计）的值。由@prop:fftp-leakage，其大小为$\lvert A \rvert f(d)$，其中$d$是$\frac{jN}{L}$到$p$沿长度为$N$的圆周的距离，且$f(0) = N$。最近的项有$d \le \frac{N}{2L} \le \frac12$。由第 1 部分，距离更大的项都更小。所以最大的一项一定是最远的项，误差至多为$\frac{N}{2L}$个频格，即$\frac{N}{2L} \cdot \frac FN = \frac{F}{2L}$。
3. 旧读数的误差至多为$\frac{F}{2N}$，新读数的误差至多为$\frac{F}{2L}$，所以读数变化至多为$\frac{F}{2N} + \frac{F}{2L}$。对于 440 Hz，对应的位置是$56.32$和$4 \cdot 56.32 = 225.28$。读数从频格 56 移到频格 225，即从$437.5$Hz 变为$439.45$Hz，变化了$1.95$Hz。我们的音是余弦波而不是复音，但这里$-440$Hz 处的分量很小，程序仍找到相同的频格。
:::

::: solution exr:fftp-noise-bandwidth
1. $\mathbb{E}\, \lvert Y[k] \rvert^2 = \sum_{n,m} w[n]\, w[m]\, \mathbb{E}(x[n]\, x[m])\, e^{-2\pi i k(n-m)/N}$。对于白噪声，当$n = m$时均值为$\sigma^2$，否则为$0$。
2. 该音调给出$Y[k] = A \sum_n w[n]$。比值为$\frac{A^2 (\sum w[n])^2}{\sigma^2 \sum w[n]^2} = \frac{A^2 N}{\sigma^2 b}$，其中$b = \frac{N \sum w[n]^2}{(\sum w[n])^2}$。
3. 由柯西-施瓦茨不等式$(\sum_n w[n] \cdot 1)^2 \le N \sum_n w[n]^2$，得$b \ge 1$。仅当$w$在$0, \dots, N - 1$上为常数时取等，这对应于矩形窗（至一个比例因子）。对于汉宁窗$b = 1.5$，且$10 \log_{10} 1.5 = 1.76$dB。因此，该频率成分在噪声之上低$1.76$dB。这是低旁瓣的代价。
:::

::: solution exr:fftp-toeplitz-product
(a) $(Cx)[j] = \sum_k c[(j - k) \bmod N]\, x[k] = (c \circledast x)[j]$。对于向量 $x[k] = e^{2\pi i k\ell/N}$，令 $n = (j - k) \bmod N$。当 $k$ 遍历 $0, \dots, N - 1$ 时，$n$ 也遍历，$x[k] = e^{2\pi i (j - n)\ell/N}$ 也遍历。因此 $(Cx)[j] = e^{2\pi i j\ell/N} \sum_n c[n]\, e^{-2\pi i n\ell/N}$，该和是变换 $c$ 的第 $\ell$ 个元素。

(b) 位置$0, \dots, N - 1$和$L - N + 1, \dots, L - 1$不同，因为$L - N + 1 \ge N$。所以$c$是良定义的。设$0 \le j, k < N$。若$j \ge k$，循环矩阵的元素为$c[j - k] = t[j - k]$；若$j < k$，则为$c[L - (k - j)] = t[-(k - j)] = t[j - k]$。因此该块是$T$。与$(x, 0)$相乘时，仅前$N$列有效，前$N$行给出$Tx$。

（a）中的$N$个向量是$\mathbb{C}^N$的一组基，且与$c$无关。在这组基下，所有循环矩阵都是对角矩阵，而对角矩阵可交换。若$C$可逆，则它的特征值都不等于$0$。设$d$是这样一种信号：它的变换的各分量是特征值的倒数。$d$的循环矩阵在这组基下是逆矩阵，因此它就是$C^{-1}$。
:::

::: solution exr:fftp-rotation
由@thm:independence-product-density可知，$Z$的联合密度为$f(z) = (2\pi)^{-N/2} e^{-\lVert z \rVert^2/2}$。映射$z \mapsto Qz$的逆映射是$y \mapsto Q^{\mathsf T} y$，且满足$\lvert \det Q^{\mathsf T} \rvert = 1$和$\lVert Q^{\mathsf T} y \rVert = \lVert y \rVert$。由@prop:cvar-density可知，$QZ$的密度为$f(Q^{\mathsf T} y) = f(y)$。这又$N$个标准正态密度的乘积，因此$QZ$的各元素相互独立且都服从标准正态分布。

对于符号，设 $U = \frac{Z_1 + Z_2}{\sqrt2}$ 和 $V = \frac{Z_1 - Z_2}{\sqrt2}$。若 $Z_1 = Z_2$，则 $V = 0$ 和 $\lvert U \rvert = \sqrt2$。否则 $U = 0$ 和 $\lvert V \rvert = \sqrt2$。所以 $\mathbb{P}(U = 0, V = 0) = 0$，而 $\mathbb{P}(U = 0)\, \mathbb{P}(V = 0) = \frac14$。它们不相关但不独立。
:::

::: solution exr:fftp-largest-ordinate
1. 最大值至多为$s\sigma^2$，当且仅当所有$m$的纵坐标均为如此。它们相互独立，且每个都满足$\mathbb{P}(I[k] \le s\sigma^2) = 1 - e^{-s}$，依据@thm:fftp-periodogram。因此概率为$(1 - e^{-s})^m$，而@eq:fftp-largest是其补集。它从$1$在$s = 0$处下降到$0$，连续且严格递减。解$1 - (1 - e^{-s})^m = \alpha$：$e^{-s} = 1 - (1 - \alpha)^{1/m}$。
2. 对于$s = \log m + v$，当$m$较大时为正，我们有$e^{-s} = \frac{e^{-v}}{m}$。且$\big( 1 - \frac{e^{-v}}{m} \big)^m \to e^{-e^{-v}}$。
3. 设$1 - e^{-e^{-v}} = 0.05$。则$v = -\log(-\log 0.95) = 2.970$，且$\log 511 = 6.236$。所求之和为$9.207$，在所有打印位上都与精确值相等。
:::

::: solution exr:fftp-toeplitz-inverse
取 $t[0] = 1$、$t[\pm 1] = \frac12$ 和 $t[\pm 2] = 0$。然后
$$ T = \begin{pmatrix} 1 & \frac12 & 0 \\ \frac12 & 1 & \frac12 \\ 0 & \frac12 & 1 \end{pmatrix} , \qquad T^{-1} = \frac12 \begin{pmatrix} 3 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 3 \end{pmatrix} . $$
相乘检验：$T$的第一行与$T^{-1}$的第一列相乘得$\frac12 (3 - 1) = 1$，其余乘积也同样简单。$T^{-1}$的对角线不是常数。

设矩阵$J$将元素的顺序反转，当为$J_{jk} = 1$时为$j + k = N - 1$，否则为$0$。则有$J^2 = I$，且$(JT^{\mathsf T}J)_{jk} = T_{N-1-k,\, N-1-j} = t[j - k] = T_{jk}$。取逆：$S = J S^{\mathsf T} J$，这正是结论。因此逆矩阵保持了$T$的一个对称性，即第二条对角线的反射。
:::

::: solution exr:fftp-rader
1. 对于$k = 0$，该项是$x$的和。对于$k = g^r$，含有$n \ne 0$的项可以按$n = g^{-q}$、$0 \le q \le p - 2$排序，指数取模$p$。指数$kn$是$g^{r - q}$模$p$。所以
$$ X[g^r] = x[0] + \sum_{q=0}^{p-2} x[g^{-q}]\, e^{-2\pi i g^{r-q}/p} = x[0] + (a \circledast b)[r] , $$
其中$a[q] = x[g^{-q}]$和$b[q] = e^{-2\pi i g^q/p}$。由费马小定理，这两个序列在$q$中都以$p - 1$为周期。
2. $2$模$5$的各次幂为$1, 2, 4, 3$，而$2^{-1} = 3$的各次幂为$1, 3, 4, 2$。因此$a = (1, 3, 4, 2)$，且$b = (w, w^2, w^4, w^3)$，其中$w = e^{-2\pi i/5}$。对于$r = 0$，我们得到$a[0] b[0] + a[1] b[3] + a[2] b[2] + a[3] b[1] = w + 3w^3 + 4w^4 + 2w^2 = -2.5 + 3.4410\, i$，如@ex:fftp-length-five所示。
3. 卷积的长度为$p - 1$，当$p \ge 5$时它总不是质数。若$p - 1$只有较小的因式，如$p = 257$，或$p = 1009$时$1008 = 2^4 \cdot 3^2 \cdot 7$的情形，则做两次长度为$p - 1$、使用@alg:fftp-mixed的变换就够了。它们比Bluestein算法所需的长度$L \ge 2p - 1$更短。若$p - 1$含有大的质因数，例如$p = 2p' + 1$中$p'$为质数，就把这个卷积也补零，或改用Bluestein算法。
:::

::: solution exr:fftp-split-radix
1. 把和式@eq:fftp-dft按$n$除以$4$的余数分组，并将两个偶数余数合在一起：$X[k] = E[k] + w^k A[k] + w^{3k} B[k]$，其中$E$在$k$和$A$中都以$\frac N2$为周期，而$B$以$\frac N4$为周期。这就得到第一个公式。对于$k + \frac N2$，$w^k$和$w^{3k}$都改变符号。对于$k + \frac N4$，它们分别带上因子$w^{N/4} = -i$和$w^{3N/4} = i$，于是$S$变为$-iD$。对于$k + \frac{3N}{4}$，因子是$i$和$-i$。
2. 对于每一个$k$，有两个带旋转因子的乘积，$12$次运算，以及六个复数相加，$12$次运算：$S$、$D$以及四个输出。带有$i$的乘积交换两个数且无需代价。对于$\frac N4$个$k$的值，这是$6N$。在$k = 0$时，两个乘积是免费的，节省了$12$。在$k = \frac N8$时，因子为$\frac{1 - i}{\sqrt2}$和$\frac{-1 - i}{\sqrt2}$，每次各需四次运算，节省了$4$。这给出了$N \ge 8$的递推关系。初始值为$T(1) = 0$、$T(2) = 4$和$T(4) = T(2) + 2T(1) + 24 - 12 = 16$。该公式给出$4$和$16$对应于$N = 2$和$N = 4$。如果它对$\frac N2$和$\frac N4$成立，则在$t = \log_2 N$时成立。
$$ T(N) = \big( 2N(t-1) - 3N + 8 \big) + 2 \big( N(t-2) - \tfrac{3N}{2} + 8 \big) + 6N - 16 = 4Nt - 6N + 8 . $$
3. 二进制方法两次应用，先将$B$的样本与$w^{2k}$相乘，再与$w^k$相乘。分裂二进制法将两者合并为一个乘积$w^{3k}$。偶部在此步骤中没有旋转因子，因此二进制方法已是更好的选择。
:::

::: solution exr:fftp-toeplitz-steps
该程序在`SolveToeplitz`中使用`examples/C6/fft/toeplitz.go`。它对具有$T_N$的产品需要$L = 2N$。步骤涉及无预条件子的$40$、$92$和$144$，以及使用Strang矩阵的$3$、$3$和$2$。前三个步骤在另一台机器上可能相差一或两个，因为普通共轭梯度法会受到舍入误差的影响。

对于$t[k] = \frac{1}{1 + k^2}$，各项之和有限，而$\hat t(\omega) = \frac{\pi \cosh(\pi - \omega)}{\sinh \pi}$在$[0, 2\pi]$上的最小值为$\frac{\pi}{\sinh \pi} = 0.272$，在$\omega = \pi$处取得；最大值为$\pi \coth \pi = 3.153$，在$0$处取得。因此条件数始终小于$11.6$。两种计数都有界：在没有预处理子时，三种长度分别约需$26$、$32$和$32$步；在有预处理子时，三种长度都只需$5$步。初始条件数较小时，预处理子的效果就差一些。
:::

::: solution exr:fftp-lean
这个引理是第一个命题。第二个命题使用了它两次。

```lean
import Mathlib

theorem fftp_dft_dft (N : ℕ) [NeZero N] (x : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft x) = fun n ↦ (N : ℂ) • x (-n) :=
  ZMod.dft_dft x

theorem fftp_dft_four (N : ℕ) [NeZero N] (x : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft (ZMod.dft (ZMod.dft x))) = fun n ↦ (N : ℂ) ^ 2 • x n := by
  rw [ZMod.dft_dft, ZMod.dft_dft]
  funext n
  simp [pow_two, mul_assoc]
```

如果$\lambda$是变换的特征值，那么$\lambda^4 = N^2$。因此$\lambda$是$\sqrt N$、$-\sqrt N$、$i\sqrt N$和$-i\sqrt N$之一。
:::
