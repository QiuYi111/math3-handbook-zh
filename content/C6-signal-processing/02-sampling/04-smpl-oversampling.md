---
title: 过采样
---

实际样本存在微小误差，有时还会丢失。在奈奎斯特速率下，第一个问题较为严重，第二个问题则无法修复。稍高的采样率可同时解决这两个问题。

## sinc函数的弱点

设采样率为$1$，每个样本有大小至多为$\varepsilon$的误差。在点$t$处，采样级数的变化至多为$\varepsilon \sum_n |\operatorname{sinc}(t - n)|$。若$t$不是整数，则对每个$n$都有$|\sin \pi(t - n)| = |\sin \pi t|$。所以这个和是$\frac{|\sin \pi t|}{\pi} \sum_n \frac{1}{|t - n|} = \infty$。在$t = \frac12$处，满足$|n| \le 10$的项贡献$2.75$，满足$|n| \le 1000$的项贡献$5.65$。若每个误差都是与$\operatorname{sinc}(\frac12 - n)$同号的$\varepsilon$，则误差累积起来没有上界。

::: definition def:smpl-oversampling (过采样)
设$f$带限于$[-\frac W2, \frac W2]$。以速率$F = \lambda W$（$\lambda > 1$）对$f$采样，就是以因子$\lambda$进行**过采样**。
:::

::: lean def:smpl-oversampling
:::

当$\lambda > 1$时，谱的各副本之间有空隙，宽度为$F - W$。这时切出单个副本的方框两侧可以在空隙内倾斜，其核函数衰减得更快。

::: proposition prop:smpl-fast-kernel (快速核函数) {lean="none: the formula with a fast kernel needs the sampling theorem with oversampling and Fourier inversion for the kernel, which Mathlib does not give in this form"}
设$f$连续且带限于$[-\frac W2, \frac W2]$，并设$F = \lambda W$，其中$\lambda > 1$。设$\hat g$是有界可测函数，在$|\xi| \le \frac W2$上为$1$，在$|\xi| \ge F - \frac W2$上为$0$，再设$g(t) = \int \hat g(\xi)\, e^{2\pi i t\xi} \, d\xi$。

1. 对每一个实数 $t$
$$ f(t) = \frac1F \sum_n f(n/F)\, g(t - n/F) , $$ {#eq:smpl-kernel-series}
以及对$|n| \le N$的求和在$t$中一致收敛。
2. 如果$\hat g$在两侧都沿直线从$1$降到$0$，那么$g(t) = F \operatorname{sinc}(Ft) \operatorname{sinc}((F - W)t)$。对满足$|x[n] - f(\frac nF)| \le \varepsilon$的样本$x[n]$，第一部分的级数在每个$t$处与$f(t)$之差至多为$\varepsilon \sqrt{\frac{\lambda}{\lambda - 1}}$。
3. 若$\hat g$存在所有阶导数，则对任意$m$，存在常数$C_m$，使得$|g(t)| \le C_m (1 + |t|)^{-m}$。
:::

::: proof
*第一部分.* 设 $T_N(\xi) = \frac1F \sum_{|n| \le N} f(\frac nF)\, e^{-2\pi i n\xi/F}$。由@thm:smpl-spectrum，$T_N$在每个有界区间的$L^2$中收敛到$\sum_k \hat f(\xi + kF)$。对于$k \ne 0$的各副本，在$|\xi| < F - \frac W2$上除去一个零测集外，它们是$0$，而在其他地方$\hat g$为$0$。在$\hat f \ne 0$处，$\hat g = 1$。所以$\hat g\, T_N \to \hat f$在$L^2(\mathbb{R})$中成立。所有这些函数在$|\xi| > F$上都是$0$，所以由柯西-施瓦茨不等式，收敛也在$L^1(\mathbb{R})$中成立。$\hat g\, T_N$的逆变换是$\frac1F \sum_{|n| \le N} f(\frac nF)\, g(t - \frac nF)$。在每个$t$点处，它与$f(t)$的差至多为$\int |\hat g\, T_N - \hat f| \to 0$。

*第二部分.* 设 $c = F - W$。方框函数$\mathbf{1}_{[-F/2, F/2]}$和$\frac1c \mathbf{1}_{[-c/2, c/2]}$在$\xi$处的卷积，是围绕$\xi$的区间中落在$[-\frac F2, \frac F2]$内的部分所占的比例。这个区间长度为$c$。这个比例在$|\xi| \le \frac W2$时为$1$，在$|\xi| \ge F - \frac W2$时为$0$，两者之间线性变化。所以它就是$\hat g$，而$g$是两个逆变换的乘积，即$F \operatorname{sinc}(Ft)$和$\operatorname{sinc}(ct)$（@ex:ftr-four，@thm:ftr-convolution）。

把$u = Ft$和$a = \frac cF = 1 - \frac1\lambda$放在一起。误差至多为$\varepsilon \sum_n |\operatorname{sinc}(u - n) \operatorname{sinc}(a(u - n))|$。由柯西-施瓦茨不等式可知，这个和至多为$\sum_n \operatorname{sinc}(u - n)^2$的平方根乘以$\sum_n \operatorname{sinc}(a(u - n))^2$。由@eq:psum-sinc-squares可知，第一个和是$1$。关于$s$的函数$\operatorname{sinc}(a(u - s))$是带限的，带限范围为$[-\frac12, \frac12]$。因此由@eq:psum-sampling-energy可知，第二个和是$\int \operatorname{sinc}(as)^2 \, ds = \frac1a = \frac{\lambda}{\lambda - 1}$。

*第三部分。* 对$t \ne 0$分部积分$m$次。这表明$|g(t)|$至多是$|t|^{-m}$的常数倍。对$|t| \le 1$使用$|g(t)| \le \int |\hat g|$。
:::

@fig:smpl-kernels比较了$\lambda = 2$时两个核函数的表现。

::: figure fig:smpl-kernels {fig=c6-smpl-kernels width=0.95}
(a) 核$\operatorname{sinc}(u)$（虚线）和快核$\operatorname{sinc}(u) \operatorname{sinc}(\frac u2)$（实线），其中$u = Ft$。(b) 它们的变换，只差因子$\frac1F$，分别是矩形和梯形。
:::

在$\lambda = 2$处，误差常数至多为$\sqrt2$；而在奈奎斯特速率下，它是$\infty$。

## 一个丢失的样本

设对所有$n$都有样本$f(\frac nF)$已知，但有限集合$E$中的除外。在奈奎斯特速率下，这些样本可以是任意值。但当$\lambda > 1$时，它们不能是任意值。

::: theorem thm:smpl-missing (丢失的样本) {lean="none: the linear system for lost samples needs the oversampled sampling formula and the invertibility of an operator on band-limited functions, which Mathlib does not have"}
设$f$连续，且带限于$[-\frac W2, \frac W2]$；设$F = \lambda W$满足$\lambda > 1$；并设$E \subset \mathbb{Z}$有限。那么满足$n \notin E$的数$f(\frac nF)$决定了其余所有数。数$v_m = f(\frac mF)$（$m \in E$）是线性方程组的唯一解
$$ v_m - \frac1\lambda \sum_{n \in E} \operatorname{sinc}\Big( \frac{m - n}{\lambda} \Big) v_n = \frac1\lambda \sum_{n \notin E} \operatorname{sinc}\Big( \frac{m - n}{\lambda} \Big) f(n/F) \qquad (m \in E) , $$ {#eq:smpl-missing}
它的矩阵是对称且正定的。
:::

::: proof
在@prop:smpl-fast-kernel中取$\hat g = \mathbf{1}_{[-W/2, W/2]}$。那么在$t = \frac mF$处，@eq:smpl-kernel-series变为$f(\frac mF) = \frac1\lambda \sum_n \operatorname{sinc}(\frac{m - n}{\lambda})\, f(\frac nF)$。级数绝对收敛，因为两个因子的平方和都有限。把含$n \in E$的项移到左边。这就是@eq:smpl-missing。

设$A$是元素为$\frac1\lambda \operatorname{sinc}(\frac{m - n}{\lambda}) = \frac{1}{2\pi} \int_{-\pi/\lambda}^{\pi/\lambda} e^{i(m - n)\omega} \, d\omega$的矩阵，于是$I - A$是方程组的矩阵。对复数$v_n$、$n \in E$，令$V(\omega) = \sum_{n \in E} v_n e^{-in\omega}$。则$\sum_{m,n} \overline{v_m} A_{mn} v_n$是$\frac{1}{2\pi} |V|^2$在$|\omega| \le \frac\pi\lambda$上的积分，$\sum_n |v_n|^2$是同一被积函数在$|\omega| \le \pi$上的积分。所以$\sum_{m,n} \overline{v_m} (I - A)_{mn} v_n$是剩余区间$\frac\pi\lambda < |\omega| \le \pi$上的积分，且至少为$0$。但$V$是$z = e^{-i\omega}$的幂乘以$z$的多项式。若$v \ne 0$，它在圆$|z| = 1$上只有有限个零点，所以剩余区间上的积分是正的。因此矩阵是正定的，方程组有唯一解。
:::

对于一个丢失的样本$E = \{0\}$，方程组只有一个方程，它给出
$$ f(0) = \frac{1}{\lambda - 1} \sum_{n \ne 0} \operatorname{sinc}\Big( \frac n\lambda \Big) f(n/F) . $$ {#eq:smpl-one-lost}

::: example ex:smpl-lost-sample (一个样本丢失，采样率是奈奎斯特率的两倍。)
设$\lambda = 2$和$F = 1$，那么$f$带限于$[-\frac14, \frac14]$。对于偶数$n \ne 0$，因子$\operatorname{sinc}(\frac n2)$是$0$。所以$f(0) = \frac2\pi ( f(1) + f(-1) ) - \frac{2}{3\pi} ( f(3) + f(-3) ) + \cdots$。取$f(t) = \operatorname{sinc}(\frac t4)^2$，其中$f(0) = 1$，来检验它。采样值是$f(\pm1) = \frac{8}{\pi^2}$和$f(\pm3) = \frac{8}{9\pi^2}$。含$|n| = 1$的项给出$1.0320$，含$|n| \le 3$的项给出$0.9938$，含$|n| \le 5$的项给出$1.0021$。
:::

::: pitfall pit:smpl-many-lost
$I - A$的最小特征值说明了其他样本的误差能增长多少。对于$\lambda = 2$，一个样本丢失时它是$0.5$，连续十个样本丢失时它是$5.4 \cdot 10^{-7}$。对于连续丢失十个样本，公式是对的，但没有用。
:::

::: check chk:smpl-oversampling
1. 在@ex:smpl-lost-sample中，每个奇数样本的误差至多为$\varepsilon$。公式$f(0)$可以有任意大的误差吗？
2. 为什么@thm:smpl-missing的证明对无限集合$E$不成立？
:::
