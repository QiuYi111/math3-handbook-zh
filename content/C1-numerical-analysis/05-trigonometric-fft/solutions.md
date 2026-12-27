---
title: 答案与解法
---

## 自测

::: answer chk:tgi-interpolation
1. $F = (3, 3, 3)$，所以$\tilde{c}_{-1} = \tilde{c}_0 = \tilde{c}_1 = 1$和$p(x) = 1 + e^{ix} + e^{-ix} = 1 + 2 \cos x$。在$0$处它的值是$3$，在另外两点处是$1 + 2 \cdot (-\frac{1}{2}) = 0$。
2. 由$k = N/2$得$\omega^{-jN/2} = e^{-i\pi j} = (-1)^{j}$，所以$\tilde{c}_{N/2} = \frac{1}{N} \sum_j (-1)^{j} f_j$。
3. $N = 6$是偶的，且$n = 3$，所以$\mathcal{T}_6$由$e^{ikx}$（$\lvert k \rvert \le 2$）和$\cos 3x$张成。它的维数是$5 + 1 = 6$。
:::

::: answer chk:tgi-aliasing
1. 这些频率$k \equiv 3 \pmod 8$：$-13$，$-5$，$3$，$11$和$19$。
2. 由$\cos 9x = \frac{1}{2} e^{9ix} + \frac{1}{2} e^{-9ix}$得$c_9 = c_{-9} = \frac{1}{2}$。接着$\tilde{c}_1 = c_9 = \frac{1}{2}$和$\tilde{c}_{-1} = c_{-9} = \frac{1}{2}$，其他$\tilde{c}_k$都为零。插值多项式是$\cos x$。
3. 误差约为$4\pi \lvert c_N \rvert$，并且$\lvert c_{12} \rvert / \lvert c_8 \rvert \approx 8! / (2^{4} \cdot 12!) \approx 5 \cdot 10^{-6}$。所以误差约为$6 \cdot 10^{-12}$；测得值是$6.5 \cdot 10^{-12}$。
:::

::: answer chk:tgi-fft
1. 用3位二进制表示：$0 \to 0$，$1 \to 4$，$2 \to 2$，$3 \to 6$，$4 \to 1$，$5 \to 5$，$6 \to 3$，$7 \to 7$。不动点是$0$，$2$，$5$和$7$。
2. 共有$\frac{16}{2} \cdot 4 = 32$个蝴蝶，其中$16 - 1 = 15$个满足$w = 1$。
3. $E = (4, -2)$和$O = (6, -2)$。取$\omega_4^{-1} = -i$：$F_0 = 4 + 6 = 10$，$F_1 = -2 + (-i)(-2) = -2 + 2i$，$F_2 = 4 - 6 = -2$和$F_3 = -2 - 2i$，如@ex:tgi-four所示。
:::

::: answer chk:tgi-convolution
1. $(1, 0, 0, 0) \circledast b = b$，以及$(0, 1, 0, 0) \circledast b = (b_3, b_0, b_1, b_2)$，后者是$b$循环移位一位的结果。
2. $(1, 0, \dots, 0)$的变换是$(1, 1, \dots, 1)$。由@eq:tgi-convolution可知，$(1, 0, \dots, 0) \circledast b$的变换是$\hat{b}$，这与第1部分一致。
3. $L + M - 1 = 128$是2的幂，因此选择$N = 128$。
:::

::: answer chk:tgi-spectral
1. $\tilde{c}_2 = \tilde{c}_{-2} = \frac{1}{2}$和其他系数为零。乘以$\pm 2i$得$i e^{2ix} - i e^{-2ix} = -2 \sin 2x$，因此谱导数为$-2 \sin 2x_j$，这是精确的。
2. $(-\frac{1}{2}, 0, \frac{1}{2}, 0)$.
3. 约为$\varepsilon N \approx 10^{-5}$。
:::

::: answer chk:tgi-chebyshev
1. 这些点是$\cos 0 = 1$、$\cos \frac{\pi}{2} = 0$和$\cos \pi = -1$，所以$g = (1, 0, 1, 0)$。它的变换是$G = (2, 0, 2, 0)$。
2. $c_0 = G_0/4 = \frac{1}{2}$，$c_1 = G_1/2 = 0$和$c_2 = G_2/4 = \frac{1}{2}$。
3. 由$\overline{G_k} = \sum_j g_j \omega^{jk}$。把$j$换成$2n - j$，相当于对下标按模$2n$重新排列，再利用$g_{2n - j} = g_j$，就得到$\sum_j g_j \omega^{-jk} = G_k$。
:::

::: answer chk:tgi-rounding
1. $10 \cdot 1.1 \cdot 10^{-16} \cdot 30 \approx 3.3 \cdot 10^{-14}$.
2. 当$\lvert w \rvert = 1$时，矩阵$\begin{pmatrix} 1 & w \\ 1 & -w \end{pmatrix}$的各列互相正交，长度都是$\sqrt{2}$，所以它等于$\sqrt{2}$乘以一个酉矩阵。每一级作用于互不相交的点对，所以每一级也等于$\sqrt{2}$乘以一个酉矩阵。因此，向量及其误差的范数都乘以同一个因子。
3. 每项的误差约为$u \lVert F \rVert_2 \ge 10^{3} u \approx 10^{-13}$的数量级，是$F_5$的十分之一。最多只有一位数字正确，也可能一位都不对。
:::

## 练习题

::: hint exr:tgi-dft-four
$F_k = \sum_j f_j (-i)^{jk}$。四个值中应有两个相等。
:::

::: solution exr:tgi-dft-four
1. $F_0 = 4$，$F_1 = 2 + (-i) + 0 + i = 2$，$F_2 = 2 - 1 + 0 - 1 = 0$和$F_3 = 2 + i + 0 - i = 2$。
2. $\tilde{c} = (1, \frac{1}{2}, 0, \frac{1}{2})$，所以 $p(x) = 1 + \frac{1}{2} e^{ix} + \frac{1}{2} e^{-ix} = 1 + \cos x$。它取值 $2, 1, 0, 1$。
3. $16 + 4 + 0 + 4 = 24 = 4 \cdot (4 + 1 + 0 + 1)$.
:::

::: hint exr:tgi-three-points
$\omega^{-1} = -\frac{1}{2} - \frac{\sqrt{3}}{2} i$，而对实数据有$\tilde{c}_{-1} = \overline{\tilde{c}_1}$。
:::

::: solution exr:tgi-three-points
$\tilde{c}_0 = 1$和$\tilde{c}_1 = \frac{1}{3}(1 + 2\omega^{-1}) = \frac{1}{3}(-\sqrt{3} \, i) = -\frac{i}{\sqrt{3}}$。然后$p(x) = 1 + 2 \operatorname{Re}(-\frac{i}{\sqrt{3}} e^{ix}) = 1 + \frac{2}{\sqrt{3}} \sin x$。它在$0$处是$1$，在$\frac{2\pi}{3}$处是$1 + 1 = 2$，在$\frac{4\pi}{3}$处是$1 - 1 = 0$。
:::

::: hint exr:tgi-bit-reverse-13
$13 = 1101_2$。对于$N = 32$，把它写成五位二进制。
:::

::: solution exr:tgi-bit-reverse-13
1. 对于$N = 16$，$1101 \to 1011$，所以$r(13) = 11$。对于$N = 32$，$01101 \to 10110$，所以$r(13) = 22$。
2. 两次反转位列表会得到原列表。
3. 不动点的二进制从前往后读和从后往前读相同，所以由它的前$\lceil p/2 \rceil$位决定。当$N = 16$时有$2^{2} = 4$个，当$N = 32$时有$2^{3} = 8$个。
:::

::: hint exr:tgi-circular-four
在第2部分中，$\hat{b} = (2, 1 - i, 0, 1 + i)$。
:::

::: solution exr:tgi-circular-four
1. $(a \circledast b)_j = a_j + a_{j - 1}$，下标按模4计算，得到$(1 + 4, 2 + 1, 3 + 2, 4 + 3) = (5, 3, 5, 7)$。
2. $\hat{a} = (10, -2 + 2i, -2, -2 - 2i)$和$\hat{b} = (2, 1 - i, 0, 1 + i)$，所以乘积是$(20, 4i, 0, -4i)$。由@eq:tgi-inverse可知逆元是$\frac{1}{4}(20 + 4i \cdot i^{j} - 4i \cdot i^{3j})$，它对$j = 0, 1, 2, 3$是$5, 3, 5, 7$。
3. 线性卷积是$(1, 3, 5, 7, 4)$，长度为5。循环卷积中，最后的元素4绕回到开头，加到了第一个元素上。
:::

::: hint exr:tgi-alias-trapezoid
求几何级数 $\sum_{m \ne 0} r^{\lvert m \rvert N}$ 的和。
:::

::: solution exr:tgi-alias-trapezoid
1. $\tilde{c}_0 = \frac{1}{\sqrt{3}} \bigl(1 + 2 \sum_{m \ge 1} r^{mN}\bigr) = \frac{1}{\sqrt{3}} \bigl(1 + \frac{2 r^{N}}{1 - r^{N}}\bigr) = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$.
2. $T_N = 2\pi \tilde{c}_0$，所以$T_N - \frac{2\pi}{\sqrt{3}} = \frac{4\pi}{\sqrt{3}} \frac{r^{N}}{1 - r^{N}}$。代入$r^{4} = 5.16 \cdot 10^{-3}$和$r^{8} = 2.66 \cdot 10^{-5}$，得到$3.76 \cdot 10^{-2}$和$1.93 \cdot 10^{-4}$。
3. 我们需要$7.26 \, r^{N} < 10^{-12}$，也就是$N > \log(1.38 \cdot 10^{-13})/\log r = 22.5$。所以$N = 23$。
:::

::: hint exr:tgi-cos5
把每个频率按模8化到范围$-4, \dots, 4$内，并记住最高项。
:::

::: solution exr:tgi-cos5
1. $5 \equiv -3$和$-5 \equiv 3$，所以样本与$\cos 3x$的样本相同，插值多项式是$\cos 3x$。
2. $\sin 4x_j = \sin \pi j = 0$，因此插值函数是 $0$。
3. $\cos 4x$在$\mathcal{T}_8$内，因此插值函数就是$\cos 4x$本身。
4. $12 \equiv 4$和$9 \equiv 1$，所以插值多项式是$\cos 4x + \sin x$。
:::

::: hint exr:tgi-count-1024
用$p = 10$套用@thm:tgi-fft-count，以及平凡蝴蝶的计数$N - 1$。
:::

::: solution exr:tgi-count-1024
1. 共有$512 \cdot 10 = 5120$个蝴蝶，其中$5120 - 1023 = 4097$个满足$w \ne 1$。
2. 一只蝴蝶需要$6 + 2 \cdot 2 = 10$个实数运算，因此大约为$5.1 \cdot 10^{4}$。
3. 直接求和需要$N^{2} \approx 1.05 \cdot 10^{6}$次复数乘法和同样多次复数加法，约$8.4 \cdot 10^{6}$次实数运算，是前者的164倍。实测时间之比是89。
:::

::: hint exr:tgi-padding
依照@prop:tgi-zero-padding的证明，观察含有$j - m < 0$的项。
:::

::: solution exr:tgi-padding
1. $N \ge 100 + 50 - 1 = 149$，而 Go 函数选择$256$。
2. 取$N = 128$时，满足$j - m < 0$的项是$l_{j + 128}$的项，它们绕回并加到$l_j$上。由于$l$的长度为149，这发生在$j \le 20$：这些项是错的，缺少了$l_{128}, \dots, l_{148}$。
:::

::: hint exr:tgi-sin-exact
如果样本是函数在$\mathcal{T}_N$中的取值，那么插值函数就是该函数本身。
:::

::: solution exr:tgi-sin-exact
1. 对于$n \ge 2$，$\sin x = \frac{1}{2i}(e^{ix} - e^{-ix})$位于$\mathcal{T}_N$内，因此由@thm:tgi-interpolant可知它是自身的插值函数，且$p'(x_j) = \cos x_j$。
2. 对$1 \le k < n$，同样的论证成立。对$k > n$，样本是一个较低频率的混叠信号的样本，该方法对混叠信号求导，所以结果一般不对。因此恰好对$1 \le k \le n - 1$成立。
3. $\sin nx$的样本全是$0$，所以该方法返回$0$，而精确值是$n (-1)^{j}$。波$\sin nx$在网格上看不见。
:::

::: hint exr:tgi-multiply
用`math/rand`生成数字的各位，再用`big.Int`的`SetString`转换十进制字符串。
:::

::: solution exr:tgi-multiply
1. 两个乘积相同，与程序包的测试结果一致。
2. 因子是随机的10,000位数时，卷积的各项都小于约$10^{9}$，它们到最近整数的距离约为$10^{-7}$的数量级，远小于$\frac{1}{2}$。
3. 时间按$n \log n$增长：位数多10倍时，时间只多10倍多一点，而传统方法要多100倍。
:::

::: hint exr:tgi-strip
对于$k > 0$将路径下移至$\operatorname{Im} z = -b$，在那里$\lvert e^{-ikz} \rvert = e^{-kb}$。
:::

::: solution exr:tgi-strip
设 $k > 0$，设 $0 < b < a$。由柯西定理，沿以 $0$、$2\pi$、$2\pi - ib$、$-ib$ 为顶点的矩形，函数 $g(z) = f(z) e^{-ikz}$ 的积分为零。又因 $g(z + 2\pi) = g(z)$，两竖直边上的积分相互抵消。所以
$$ \int_0^{2\pi} f(x) e^{-ikx} \, dx = \int_0^{2\pi} f(x - ib) e^{-ik(x - ib)} \, dx . $$
在下边 $\lvert e^{-ik(x - ib)} \rvert = e^{-kb}$，又由 $\lvert f \rvert \le M$ 得 $\lvert c_k \rvert \le \frac{1}{2\pi} \cdot 2\pi M e^{-kb} = M e^{-kb}$。令 $b \to a$，得 $\lvert c_k \rvert \le M e^{-ak}$。对于 $k < 0$，用同样的方法把路径上移到 $\operatorname{Im} z = b$。对于 $k = 0$，上界为 $\lvert c_0 \rvert \le M$。
:::

::: hint exr:tgi-radix-3
$\omega_N^{-M} = \zeta$，以及$A$，$B$，$C$具有周期$M$。
:::

::: solution exr:tgi-radix-3
1. 利用$j = 3l + r$、$r = 0, 1, 2$和$\omega_N^{3} = \omega_M$，和式分解为$F_k = \sum_r \omega_N^{-rk} \sum_l f_{3l + r} \omega_M^{-lk}$，这就是要证明的结论。
2. 令 $b = \omega_N^{-k} B_k$，令 $c = \omega_N^{-2k} C_k$。由于 $\omega_N^{-(k + M)} = \zeta \omega_N^{-k}$，得到 $F_k = A_k + b + c$、$F_{k + M} = A_k + \zeta b + \zeta^{2} c$ 和 $F_{k + 2M} = A_k + \zeta^{2} b + \zeta c$。这是关于 $(A_k, b, c)$ 的长度为 3 的变换。
3. 每一层需要 $2M = \frac{2N}{3}$ 次旋转因子乘法，以及 $M$ 个长度为 3 的变换，每个变换的代价固定。所以每一层的代价是 $O(N)$，共有 $q = \log_3 N$ 层，总代价为 $O(N \log N)$，其中旋转因子乘法共 $\frac{2N}{3} \log_3 N$ 次。
:::

::: hint exr:tgi-dct-half-length
实向量的变换$E$满足$\overline{E_{n - k}} = E_k$。
:::

::: solution exr:tgi-dct-half-length
1. 由线性性质得 $Z = E + iO$。由于偶数采样和奇数采样都是实数，故有 $\overline{E_{n - k}} = E_k$ 和 $\overline{O_{n - k}} = O_k$。因此 $\overline{Z_{n - k}} = E_k - iO_k$。将此式与 $Z_k = E_k + iO_k$ 相加、相减，即得两个公式。
2. 一次长度为 $n$ 的 FFT 得到 $Z$；第一部分用 $O(n)$ 次运算得到 $E$ 和 $O$；@eq:tgi-butterfly 再用 $n$ 次乘法得到 $G_k$ 和 $G_{k + n}$。对于 @prop:tgi-chebyshev-dct 的余弦变换，这相当于把一个长度为 $2n$ 的复 FFT 换成长度为 $n$ 的 FFT。
:::

::: hint exr:tgi-skew
写$D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$，其中$W$的元素为$\omega^{-jk}$。
:::

::: solution exr:tgi-skew
由@eq:tgi-coefficients和@prop:tgi-inverse，$D = \frac{1}{N} W^{*} \operatorname{diag}(d) W$，所以$D_{jl} = \frac{1}{N} \sum_k d_k \omega^{(j - l)k}$。

1. $d_k$ 都是纯虚数，且当 $0 < k < N$ 时有 $d_{N - k} = -d_k$，又 $d_0 = d_n = 0$。因此 $\overline{d_k} = d_{N - k}$；作代换 $k \to N - k$ 后得 $\overline{D_{jl}} = \frac{1}{N} \sum_k d_{N - k} \omega^{-(j - l)k} = D_{jl}$。
2. $D$是实数，所以$D^{\mathsf T} = D^{*} = \frac{1}{N} W^{*} \operatorname{diag}(\overline{d}) W = -D$，因为$\overline{d} = -d$。
3. $\frac{1}{\sqrt{N}} W$ 是酉矩阵，因此 $W^{*}$ 的列向量是 $D$ 的特征向量，特征值为 $d_k$：当 $\lvert k \rvert < n$ 时为 $ik$，当 $k = n$ 时为 $0$。特征值 0 对应 $k = 0$ 和 $k = n$；又 $D$ 可对角化，所以它的秩是 $N - 2$。
:::
