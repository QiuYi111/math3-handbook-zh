---
title: 练习
---

::: exercise exr:tgi-dft-four {level=1}
设 $N = 4$ 和 $f = (2, 1, 0, 1)$。

1. 手工计算@eq:tgi-coefficients的未归一化变换$F_0, \dots, F_3$，其中$\omega = i$。
2. 写出三角插值函数 $p$，并验证它取到四个值。
3. 检查 $\sum_k \lvert F_k \rvert^2 = N \sum_j \lvert f_j \rvert^2$。
:::

::: exercise exr:tgi-three-points {level=1}
求在点$0, \frac{2\pi}{3}, \frac{4\pi}{3}$处取值$(1, 2, 0)$的三角插值，并用余弦和正弦表示。
:::

::: exercise exr:tgi-bit-reverse-13 {level=1}
1. 求$N = 16$和$N = 32$的位反序函数$r(13)$。
2. 证明对每一个$j$都成立$r(r(j)) = j$。
3. 当$N = 16$和$N = 32$时，位反序排列各有多少个不动点？
:::

::: exercise exr:tgi-circular-four {level=1}
1. 由@def:tgi-circular-convolution计算$(1, 2, 3, 4) \circledast (1, 1, 0, 0)$。
2. 计算两个向量的变换，逐项相乘，再用@eq:tgi-inverse变换回去。验证得到相同的向量。
3. 计算两个列表$(1, 2, 3, 4)$和$(1, 1)$的线性卷积，并说明两者的区别。
:::

::: exercise exr:tgi-alias-trapezoid {level=2}
设 $f(x) = 1/(2 - \cos x)$，其中 $c_k = r^{\lvert k \rvert}/\sqrt{3}$ 和 $r = 2 - \sqrt{3}$。

1. 利用@eq:tgi-aliasing证明$\tilde{c}_0 = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$。
2. 推导$T_N$在$\int_0^{2\pi} f \, dx = 2\pi/\sqrt{3}$上的梯形法则误差，并对照@sec:tgi-aliasing中$N = 4$和$8$时的值$3.8 \cdot 10^{-2}$和$1.9 \cdot 10^{-4}$进行检验。
3. $N$需多大才能使误差低于$10^{-12}$？
:::

::: exercise exr:tgi-cos5 {level=2}
求每个函数在$N = 8$个点上的三角插值：

1. $\cos 5x$;
2. $\sin 4x$;
3. $\cos 4x$;
4. $\cos 12x + \sin 9x$.
:::

::: exercise exr:tgi-count-1024 {level=2}
对于$N = 1024$：

1. 基-2快速傅里叶变换（FFT）需要多少个蝶形运算？其中有多少个蝶形运算的旋转因子不等于1？
2. 估算实浮点运算的次数，复数乘法需 6 次，复数加法需 2 次。
3. 与直接求和比较，并与@sec:tgi-fft中实测的时间比值比较。
:::

::: exercise exr:tgi-padding {level=2}
一个长度为100的信号被一个长度为50的核平滑。

1. $N$最小取多少，@prop:tgi-zero-padding才能给出线性卷积？Go 函数选择的是 2 的多少次幂？
2. 假设我们使用 $N = 128$。证明结果为 $c_j = l_j + l_{j + 128}$，其中 $l$是线性卷积，并找出错误的索引 $j$。
:::

::: exercise exr:tgi-sin-exact {level=2}
设$N = 2n$为偶数。

1. 证明对于$n \ge 2$，$\sin x$的样本的谱导数恰好是$\cos x_j$。
2. 对于哪些整数$k \ge 1$，样本$\sin kx$的谱导数恰好是$k \cos kx_j$？
3. 对于$\sin nx$，该方法返回什么？为什么？
:::

::: exercise exr:tgi-multiply {level=2 compute=true}
使用包`fourier`的Go函数`Multiply`。

1. 将两个随机生成的10,000位整数相乘，并将结果与使用包`math/big`计算出的结果进行比较。
2. 打印浮点卷积中每个元素到最近整数的距离中的最大值。
3. 测量`Multiply`处理 10,000 位和 100,000 位数时的运行时间，并与学校算法的代价$O(n^2)$比较。
:::

::: exercise exr:tgi-strip {level=3}
设$f$为以$2\pi$为周期、在带状区域$\lvert \operatorname{Im} z \rvert < a$内解析的函数，且在该区域内满足$\lvert f(z) \rvert \le M$。证明$\lvert c_k \rvert \le M e^{-a \lvert k \rvert}$，这是@thm:tgi-geometric的第一部分。对边为$[0, 2\pi]$和$[0, 2\pi] \mp ib$、$0 < b < a$的矩形应用柯西定理。
:::

::: exercise exr:tgi-radix-3 {level=3}
设 $N = 3M$。

1. 按$j \bmod 3$拆分$F_k$的求和，并证明$F_k = A_k + \omega_N^{-k} B_k + \omega_N^{-2k} C_k$，其中$A$、$B$和$C$是长度为$M$的变换。
2. 对$0 \le k < M$，将$F_k$、$F_{k + M}$和$F_{k + 2M}$用$A_k$、$\omega_N^{-k} B_k$、$\omega_N^{-2k} C_k$和$\zeta = e^{-2\pi i/3}$表示。
3. 对于$N = 3^{q}$，数一数乘以旋转因子的次数，并证明总代价为$O(N \log N)$。
:::

::: exercise exr:tgi-dct-half-length {level=3}
设$g$为一个长度为$2n$的实向量，记$z_l = g_{2l} + i g_{2l + 1}$为$l = 0, \dots, n - 1$。设$Z$、$E$和$O$分别为$z$、$g$的偶采样部分和奇采样部分的长度为$n$的变换。

1. 证明$E_k = \frac{1}{2}(Z_k + \overline{Z_{n - k}})$和$O_k = \frac{1}{2i}(Z_k - \overline{Z_{n - k}})$，其中$Z_n = Z_0$。
2. 由此推出，求$g$的长度为$2n$的变换$G$以及@prop:tgi-chebyshev-dct的余弦变换，需要一次长度为$n$的复数FFT和额外的$O(n)$次运算。
:::

::: exercise exr:tgi-skew {level=3}
设$D$为@prop:tgi-spectral-derivative在偶数$N$上的谱差分矩阵。不使用@eq:tgi-spectral-matrix，从@eq:tgi-spectral-transform出发证明

1. $D$是实数；
2. $D$是反对称的，即$D^{\mathsf T} = -D$；
3. $\lvert k \rvert < N/2$和$0$时，$D$的特征值为$ik$，且$D$的秩为$N - 2$。
:::

::: exercise exr:tgi-gauss {level=4 source=heideman1984}
参考海德曼、约翰逊和伯鲁斯的方法。描述高斯在1805年如何把对小行星朱诺的12次观测分组，来计算三角插值，并把他的方法写成@eq:tgi-split的拆分形式$N = N_1 N_2$。
:::

::: exercise exr:tgi-fft-accuracy {level=4 source=higham2002}
参考 Higham 的方法。在标准模型中，证明基-2 FFT 的误差界@eq:tgi-fft-error，其中计算得到的旋转因子的误差至多为$\mu$。
:::

## 谈谈它

- 等间距点用于多项式插值是极差的选择，用于三角函数插值则是最佳选择。两者的问题有何不同？
- 快速傅里叶变换（FFT）在1965年使傅里叶变换变得廉价。若没有直接求和，今天哪些计算将无法实现？
- 取样之后无法消除混叠。录音设备在取样之前应做什么？
- 小项目：编写一个 Go 程序，读取一周的每小时气温数据，计算三角插值，输出系数的大小，并找出样本之间最高气温发生的时间。在由已知函数生成的数据上测试该程序。
