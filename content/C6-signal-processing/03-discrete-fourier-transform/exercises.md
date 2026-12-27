---
title: 练习
---

::: exercise exr:fftp-bin-distance {level=1}
一段记录有$4096$个样本，采样率为$44100$ Hz。相邻频点的间隔是多少？频率为$440$ Hz 的纯音落在哪个位置？这段记录长多少秒？
:::

::: exercise exr:fftp-half-ones {level=1}
计算$(1, 1, 1, 1, 0, 0, 0, 0)$的变换。哪些项是$0$，它们对当$N = 4$时曲线@eq:fftp-kernel有何说明？
:::

::: exercise exr:fftp-circulant {level=1}
写出以第一列为$(4, 1, 0, 1)$的循环矩阵。求其特征值及其行列式。
:::

::: exercise exr:fftp-counts {level=1}
求混合进制变换中$N = 360$、$1000$、$1009$和$1024$与@eq:fftp-cost的乘积个数。你有$1009$个样本，可以舍去一些或添加零。你应该怎么做？频谱会发生什么变化？
:::

::: exercise exr:fftp-bins {level=2}
证明@prop:fftp-bins。然后说明值$X[0], \dots, X[N-1]$决定了整个曲线$\hat x$，因此零填充不增加任何信息。
:::

::: exercise exr:fftp-hann {level=2}
证明 @prop:fftp-cosine-windows。

1. 使用$e^{\pm 2\pi i n/N}$中的项写出汉宁窗，并求出它的 (a) 和 (c)。一般情形相同。
2. 由@eq:fftp-kernel的零点证明（b）。
3. 把汉宁窗作用于常数记录$x[n] = 1$。哪些频点不是$0$？
:::

::: exercise exr:fftp-real {level=2}
证明@prop:fftp-real。然后用$x = (0, 1, 2, 3, 4, 5)$检验它，并与@ex:fftp-length-six比较。
:::

::: exercise exr:fftp-block-length {level=2}
一个滤波器有$33$个抽头。求使@eq:fftp-block-cost最小的2的幂，并证明更大的2的幂都不会更好。与直接求和相比，比较一次变换中处理一个块和处理两个块时实数乘法的次数。
:::

::: exercise exr:fftp-padding {level=2}
一个复音在长度为$N$的记录中的位置是$p$。我们把记录补零到长度$L \ge N$，再从最大的项读出频率。

1. 证明$\frac{\lvert \sin \pi d \rvert}{\sin(\pi d/N)}$在$0 < d < 1$时下降，并证明当$1 \le d \le \frac N2$时它比在$d = \frac12$时小。
2. 由此推出，读出的频率误差至多为$\frac{F}{2L}$。
3. 与$L = N$相比，读出的频率至多能移动多少？对于频率为440 Hz、且$L = 4096$的纯音，会怎样？
:::

::: exercise exr:fftp-noise-bandwidth {level=2}
设$x[n]$为方差为$\sigma^2$的白噪声，设$w$为长度为$N$的窗函数。

1. 证明$w[n]\, x[n]$的变换$Y$对每个$k$都有$\mathbb{E}\, \lvert Y[k] \rvert^2 = \sigma^2 \sum_n w[n]^2$。
2. 一个音调$A e^{2\pi i kn/N}$位于第$k$个bin上。证明其$\lvert Y[k] \rvert^2$与噪声的比值为$\frac{A^2 N}{\sigma^2 b}$，其中$b$是@sec:fftp-windows的噪声带宽。
3. 证明$b \ge 1$。什么时候$b = 1$？计算汉宁窗的$b$，以分贝为单位。
:::

::: exercise exr:fftp-toeplitz-product {level=3}
证明@prop:fftp-toeplitz-product。然后证明所有$N \times N$循环矩阵两两可交换，并且可逆循环矩阵的逆也是循环矩阵。
:::

::: exercise exr:fftp-rotation {level=3}
用密度函数证明@lem:fftp-rotation（@prop:cvar-density）。然后说明该引理需要正态分布：设$Z_1$和$Z_2$相互独立，且各自以概率$\frac12$等于$\pm 1$，考察$\frac{Z_1 + Z_2}{\sqrt2}$和$\frac{Z_1 - Z_2}{\sqrt2}$。
:::

::: exercise exr:fftp-largest-ordinate {level=3}
1. 证明 @prop:fftp-largest-ordinate。
2. 证明：当$m \to \infty$时，对每个实数$v$，有$\mathbb{P}(\max I[k] > (\log m + v)\, \sigma^2) \to 1 - e^{-e^{-v}}$。
3. 第2部分给出了$m = 511$和$\alpha = 0.05$。与$9.207$比较。
:::

::: exercise exr:fftp-toeplitz-inverse {level=3}
找出一个大小为$3 \times 3$的可逆对称Toeplitz矩阵，其逆矩阵不是Toeplitz矩阵。然后证明任意大小$N$的可逆Toeplitz矩阵的逆矩阵$S$满足$S_{jk} = S_{N-1-k,\, N-1-j}$。
:::

::: exercise exr:fftp-rader {level=4 source=rader1968}
设$p$为奇素数，$g$是模$p$的原根，因此幂$g^0, \dots, g^{p-2}$正好按某种顺序遍历模$p$下的$1, \dots, p - 1$。

1. 令$n = g^{-q}$且$k = g^r$，代入@eq:fftp-dft，并证明$X[g^r] - x[0]$是长度为$p - 1$的循环卷积。
2. 写出卷积信号$p = 5$、$g = 2$和$x = (0, 1, 2, 3, 4)$的两个信号，并计算$X[1]$。
3. 对于哪些素数，这种方法比@alg:fftp-bluestein更好？请阅读源材料，了解 Rader 如何计算卷积。
:::

::: exercise exr:fftp-split-radix {level=4 source=duhamelhollmann1984}
设 $N = 2^t \ge 8$。设 $E$为 $x[2n]$的变换，$A$为 $x[4n + 1]$的变换，$B$为 $x[4n + 3]$的变换。

1. 利用$w = e^{-2\pi i/N}$、$S = w^k A[k] + w^{3k} B[k]$和$D = w^k A[k] - w^{3k} B[k]$，证明对于$0 \le k < \frac N4$有$X[k] = E[k] + S$、$X[k + \frac N2] = E[k] - S$、$X[k + \frac N4] = E[k + \frac N4] - iD$和$X[k + \frac{3N}{4}] = E[k + \frac N4] + iD$。
2. 按@sec:fftp-factoring计数实运算。证明$T(N) = T(\frac N2) + 2T(\frac N4) + 6N - 16$，并推导出$T(N) = 4N \log_2 N - 6N + 8$。
3. 用语言解释节省来自哪里。
:::

::: exercise exr:fftp-toeplitz-steps {level=2 compute=true}
用$0.9^{\lvert j-k \rvert}$作为$T_N x = b$的元素，对$N = 64$、$256$和$1024$用@alg:pcd-pcg求解，其中矩阵乘向量通过变换完成。取$b = (1, \dots, 1)$，当相对残差达到$10^{-10}$时停止。打印不用预条件子和用 Strang 矩阵时的步骤。然后尝试元素$\frac{1}{1 + \lvert j - k \rvert^2}$。
:::

::: exercise exr:fftp-lean {level=2 lean=true}
在 Mathlib 中，`x : ZMod N → ℂ`的变换是`ZMod.dft x`，即@eq:fftp-dft的和，不带因子。在 Lean 中用引理`ZMod.dft_dft`证明：变换的变换是$N\, x[-n]$。由此推出，连续做四次变换得到$N^2 x$。变换矩阵可能的特征值是什么？
:::

::: lean exr:fftp-lean
:::

## 谈谈它

- 一位朋友在记录后面补零，直到它长 16 倍，并说：“现在我的分辨率提高了 16 倍。”这句话中哪些是正确的，哪些不是？
- 你的噪声记录得到一张参差不齐的周期图。有人建议再多记录一小时。这在什么时候有帮助，分析中你必须改变什么？
- 项目：录制一种乐器或你自己的声音持续几秒的持续音。选择一个窗函数和一个长度，找出最大峰值的频率，并用@prop:fftp-largest-ordinate检验哪些峰值高过同一房间中无声记录的噪声。
