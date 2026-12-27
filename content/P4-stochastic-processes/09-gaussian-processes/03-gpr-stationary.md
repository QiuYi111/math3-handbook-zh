---
title: 平稳过程
---

本节中$T$是$\mathbb{R}$、$[0, \infty)$或$\mathbb{Z}$。

::: definition def:gpr-stationary (平稳过程)
过程$(X_t)_{t \in T}$是**平稳过程**，如果对所有$n$、所有$t_1, \ldots, t_n \in T$和所有$h$，只要对每个$i$都有$t_i + h \in T$，向量$(X_{t_1 + h}, \ldots, X_{t_n + h})$与$(X_{t_1}, \ldots, X_{t_n})$就具有相同的分布。平稳过程也叫严格平稳过程。
:::

::: lean def:gpr-stationary
:::

::: definition def:gpr-weakly-stationary (弱平稳过程)
实过程$(X_t)_{t \in T}$是**弱平稳过程**，如果对所有$t$都有$\mathbb{E}[X_t^2] < \infty$，均值$\mathbb{E}[X_t]$与$t$无关，且存在只依赖于差值的函数$r$，使得$\operatorname{Cov}(X_s, X_t) = r(t - s)$。
:::

::: lean def:gpr-weakly-stationary
:::

函数$r$也称为$X$的协方差。它是偶函数，$r(0)$是每个$X_t$的方差，并且由柯西-施瓦茨不等式可得$|r(h)| \le r(0)$。

::: proposition prop:gpr-stationary (两种平稳性) {lean="none: this library has not stated the part on Gaussian processes yet"}
1. 具有$\mathbb{E}[X_t^2] < \infty$的平稳过程是弱平稳的。
2. 一个弱平稳的高斯过程是平稳的。
:::

::: proof
1. $X_t$的分布与$(X_s, X_t)$的分布在平移相同的量后不变，因此均值是常数，协方差只依赖于$t - s$。
2. 向量$(X_{t_i + h})_i$和$(X_{t_i})_i$是高斯向量。它们具有相同的均值向量，且具有相同的协方差矩阵，其元素为$r(t_j - t_i)$。因此，它们具有相同的分布（@def:lind-gaussian-vector）。
:::

第2部分需要高斯假设。设$X_t$（$t \in \mathbb{Z}$）相互独立：当$t$为偶数时服从分布$\mathcal{N}(0, 1)$；当$t$为奇数时，以概率$\frac12$取每个值$\pm 1$。均值为$0$，且$r(h) = \mathbf{1}\{h = 0\}$成立，但$X_0$与$X_1$的分布不同。

## 谱测度

$\mathbb{R}$上可能的连续函数$r$由P3中的Bochner定理得出。$\mathbb{R}$上的测度$\mu$称为对称的，如果对所有Borel集$A$都有$\mu(-A) = \mu(A)$。

::: theorem thm:gpr-spectral (平稳协方差的谱表示) {lean="none: Bochner's theorem is not in Mathlib"}
设$r \colon \mathbb{R} \to \mathbb{R}$连续。则$r$是$\mathbb{R}$上某个弱平稳过程的协方差，当且仅当$\mathbb{R}$上存在有限对称Borel测度$\mu$，使得
$$ r(t) = \int_{\mathbb{R}} \cos(tx) \, \mu(dx) \qquad (t \in \mathbb{R}) . $$ {#eq:gpr-spectral}
测度$\mu$是唯一的，且$\mu(\mathbb{R}) = r(0)$。如果还有$\int_{\mathbb{R}} |r(t)| \, dt < \infty$，则$\mu$有界连续密度，其密度为
$$ f(x) = \frac{1}{2\pi} \int_{\mathbb{R}} e^{-itx} r(t) \, dt = \frac1\pi \int_0^\infty \cos(tx) \, r(t) \, dt . $$ {#eq:gpr-spectral-density}
:::

::: proof
假设@eq:gpr-spectral。由$\mu$的对称性，$\sin(tx)$的积分为$0$，所以$r(t) = \int e^{itx} \mu(dx)$。于是对实数$a_j$
$$ \sum_{j, k} a_j a_k \, r(t_j - t_k) = \int_{\mathbb{R}} \Big| \sum_j a_j e^{i t_j x} \Big|^2 \mu(dx) \ge 0 , $$
且$r$是偶函数。因此$K(s, t) = r(t - s)$是协方差函数，由@thm:gpr-existence可得到以它为协方差函数的一个中心化高斯过程。

反过来，设$r$是弱平稳过程的协方差。若$r(0) = 0$，则$r = 0$，且只能取$\mu = 0$，因为$\mu(\mathbb{R}) = r(0)$。设$r(0) > 0$和$g = r / r(0)$。则$g$连续，且$g(0) = 1$。Bochner定理需要复数$z_j = a_j + i b_j$的一个不等式。由于$g$是偶函数，
$$ \sum_{j, k} g(t_j - t_k) z_j \overline{z_k} = \sum_{j, k} g(t_j - t_k) (a_j a_k + b_j b_k) \ge 0 , $$
因为含$b_j a_k - a_j b_k$的项成对抵消。由@prop:chf-bochner，$g$是分布$\nu$的特征函数。分布$\nu(-A)$的特征函数为$\overline{g} = g$，所以由@thm:chf-uniqueness可知它是$\nu$。因此$\nu$是对称的，$g(t) = \int \cos(tx) \, \nu(dx)$，且$\mu = r(0) \nu$满足@eq:gpr-spectral。

唯一性如下：每个满足@eq:gpr-spectral的$\mu$的总质量都是$r(0)$，且$\mu / r(0)$是一个分布，其特征函数为$g$。$\nu$的密度由@prop:chf-density给出，第二个形式用到了$r$是偶函数。
:::

::: definition def:gpr-spectral-measure (谱测度)
设$X$是$\mathbb{R}$上的弱平稳过程，协方差$r$连续。这种平稳过程$X$的**谱测度**是@thm:gpr-spectral中的测度$\mu$。如果它有密度$f$，则$f$是$X$的谱密度。
:::

::: lean def:gpr-spectral-measure
:::

::: example ex:gpr-spectral-pairs (三种谱测度)
1. 对于满足$\lambda > 0$的$r(t) = e^{-\lambda |t|}$，谱密度为$\lambda / (\pi (\lambda^2 + x^2))$。对于$\lambda = 1$，它是柯西密度（@ex:chf-laplace-cauchy），而尺度变换$t \mapsto \lambda t$给出一般情形。
2. 对于$r(t) = e^{-t^2/(2\ell^2)}$，谱测度为$\mathcal{N}(0, 1/\ell^2)$，其特征函数是$r$。长度$\ell$大，意味着频率低。
3. 对于满足$x > 0$的$r(t) = \cos(xt)$，谱测度在$x$和$-x$两点各有质量$\frac12$。更一般地，设$\mu$在$\pm x_k$、$k \le n$处各有质量$\frac12 c_k$，其中$c_k, x_k > 0$。对于相互独立的标准正态随机变量$A_k$和$B_k$，过程
$$ X_t = \sum_{k=1}^{n} \sqrt{c_k} \, \big( A_k \cos(x_k t) + B_k \sin(x_k t) \big) $$ {#eq:gpr-finite-spectrum}
是高斯过程，其协方差为$\sum_k c_k \cos(x_k (t - s))$。
:::

在第3部分中，该过程是独立波的和，角频率为$x_k$的波对方差的贡献为$c_k$。一般的谱测度把方差$r(0)$分散到所有频率上（@fig:gpr-spectral）。

::: figure fig:gpr-spectral {fig=p4-gpr-spectral width=1.0 panels=2}
两个协方差$r(0) = 1$及其谱密度。在（a）中，$e^{-|t|}$在$0$处有尖角，而$e^{-t^2/2}$在该处光滑。在（b）中，第一个的密度是柯西密度，在高频处有大量概率；第二个的密度是标准正态密度。
:::

$\mu$的尾部决定了过程的粗糙程度。由@eq:gpr-variogram可知，
$$ \mathbb{E}\Big[ \Big( \frac{X_{t+h} - X_t}{h} \Big)^2 \Big] = \int_{\mathbb{R}} \frac{2 (1 - \cos(hx))}{h^2} \, \mu(dx) \to \int_{\mathbb{R}} x^2 \, \mu(dx) \qquad (h \to 0) . $$ {#eq:gpr-slope}
被积函数至多为 $x^2$，并收敛于 $x^2$。因此，若右边有限，则由控制收敛定理可得极限成立；若右边无穷，则由Fatou引理可得极限成立。对于平方指数函数，极限为 $1/\ell^2$。对于 $e^{-\lambda |t|}$，极限为无穷：差商在均方意义下无极限。

一个协方差$r$，其谱测度在某个区间上具有正密度，则在严格意义上是正定的。原因在于，一个带不同$t_j$的和$\sum_j a_j e^{i t_j x}$在$x$上是解析的，若它在某个区间上为$0$，则所有$a_j$都是$0$。因此，@fig:gpr-spectral在不同时间点的两个协方差矩阵都是可逆的。

::: pitfall pit:gpr-white-noise (平稳协方差可能不存在谱测度。)
$r$的连续性是假设条件。独立的标准正态变量$X_t$（$t \in \mathbb{R}$）构成一个平稳高斯过程，其协方差为$r(t) = \mathbf{1}\{t = 0\}$。对于这个$r$，没有测度$\mu$满足@eq:gpr-spectral，因为右边关于$t$是连续的。
:::

::: check chk:gpr-stationary
1. 布朗运动在$[0, \infty)$上是弱平稳的吗？
2. 一个弱平稳过程具有谱测度 $3 \delta_0$。你知道它的取值情况吗？
3. $r(t) = \max(1 - |t|, 0)$是$\mathbb{R}$上的协方差吗？计算@eq:gpr-spectral-density。
:::
