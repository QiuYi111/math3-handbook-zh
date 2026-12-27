---
title: 遍历系统
---

在遍历系统中，沿几乎每条轨道的时间平均值等于空间平均值。

::: corollary cor:bkh-time-space (时间平均速度与空间平均速度)
对于一个系统 $(X, \mathcal{B}, \mu, T)$，下列条件等价。

1. 这个系统是遍历的。
2. 对于每一个$f \in L^1(\mu)$，我们有$A_N f \to \int f \, d\mu$几乎处处成立。
3. 对于所有 $A, B \in \mathcal{B}$，我们有 $\frac1N \sum_{n=0}^{N-1} \mu(T^{-n}A \cap B) \to \mu(A) \mu(B)$。
:::

::: proof
若系统是遍历的，则由@thm:bkh-birkhoff及@lem:bkh-invariant的第4部分可得2。设2成立，且取$f = 1_A$，则$1_B \cdot A_N 1_A \to 1_B \, \mu(A)$几乎处处成立。这些函数被$1$有界，积分可得3。设3成立，且取$T^{-1}A = A$。由$B = A$可得$\mu(A) = \mu(A)^2$。
:::

对于$f = 1_A$，第2部分说的是：几乎每条轨道都有比例$\mu(A)$的时间花在$A$中。庞加莱定理（@thm:prc-poincare）只说明轨道会返回。

## 正常数

设$b \ge 2$。数$x \in [0, 1)$的数字为$d_n = \lfloor b \, T_b^{n-1} x \rfloor$，其中$n \ge 1$且$T_b x = bx \bmod 1$。

::: definition def:bkh-normal (正常数)
若对每个长度为$k \ge 1$的字$w$，它出现的频率都是$b^{-k}$，则数$x$在$b$进制下是**正常数**：
$$ \lim_{N \to \infty} \frac1N \, \# \{ 1 \le n \le N : d_n d_{n+1} \cdots d_{n+k-1} = w \} = b^{-k} . $$ {#eq:bkh-normal}
:::

::: corollary cor:bkh-normal (几乎每一个数都是正常的。)
设$b \ge 2$。几乎每个$x \in [0, 1)$在$b$进制下都是正常数。
:::

::: proof
映射$T_b$保持$m$。它是遍历的：函数$(x_0, x_1, \dots) \mapsto \sum_i x_i b^{-i-1}$使$([0, 1), m, T_b)$成为参数向量为$(\frac1b, \dots, \frac1b)$的伯努利移位的因子。这个移位是遍历的（@prop:mps-bernoulli-ergodic），其每个因子也是遍历的（@exr:mps-factor-ergodic）。

设$w = w_1 \cdots w_k$，$u = \sum_{i=1}^{k} w_i b^{-i}$。数$x$的数字以$w$开头，当且仅当$x$落在区间$J_w = [u, u + b^{-k})$中。所以@eq:bkh-normal中的数是$S_N 1_{J_w}(x)$。由@cor:bkh-time-space，在某个零测集$Z_w$之外，极限为$m(J_w) = b^{-k}$。字只有可数多个，各集合$Z_w$的并是零测集。
:::

任何有理数在任何进制下都不是正常数。从某一位起，它的数字以$p$为周期。所以对每个长度$k$，至多有$p$个字有正频率；当$k$足够大时，字的个数为$b^k > p$。该定理只说几乎每个数都是正常数，并未指出具体哪个数。文首表格（@sec:bkh-opening）不能说明$\sqrt2 - 1$在$2$进制下是正常数，甚至不能说明数字$1$有频率。

## 独立且平稳的序列

::: corollary cor:bkh-strong-law (强大数定律)
设$Y_0, Y_1, \dots$是独立同分布的实值随机变量，且$\mathbb{E}[\lvert Y_0 \rvert] < \infty$。则$\frac1N \sum_{n=0}^{N-1} Y_n \to \mathbb{E}[Y_0]$几乎必然成立。
:::

::: proof
设$\mu$是序列$(Y_n)$在实数序列空间$y = (y_0, y_1, \dots)$上的分布。移位$(\sigma y)_n = y_{n+1}$保持$\mu$，因为$(Y_{n+1})$与$(Y_n)$同分布。若$\sigma^{-1}A = A$，则对每个$n$，$A = \sigma^{-n}A$只依赖于$y_n, y_{n+1}, \dots$。所以$A$是尾事件，其测度为$0$或$1$（@thm:indep-kolmogorov-01）。该系统是遍历的。函数$f(y) = y_0$可积，且$S_N f(y) = y_0 + \dots + y_{N-1}$。所以对$\mu$-几乎每个$y$，平均值趋于$\int f \, d\mu = \mathbb{E}[Y_0]$，即几乎必然收敛。
:::

证明只在一处用到独立性和同分布：整个序列的分布移位不变且遍历。平稳序列是指其序列空间上的分布移位不变的随机变量序列。对每个满足$\mathbb{E}[\lvert Y_0 \rvert] < \infty$的平稳序列，平均值几乎必然收敛到$\mathbb{E}[Y_0 \mid \mathcal{I}]$。例如从平稳分布出发的马尔可夫链。满足$Y_n = Y_0$对所有$n$成立的序列说明极限可以是随机的。

均值必须有限。若在遍历系统中$f \ge 0$且$\int f \, d\mu = \infty$，则$A_N f \to \infty$几乎处处成立（@exr:bkh-infinite）。例如，在二倍映射下，$\frac1x$的平均值趋于$\infty$。沿从紧邻$0.1$处出发的精确轨道（@alg:mps-exact-orbit），当$N = 10^2$取$10^4$、$10^6$时，平均值依次为$2.09$、$6.31$、$260.65$；当$N = 10^8$时，平均值为$20.01$。距$0$为$8.3 \cdot 10^{-9}$的那一点，以及其后使距离逐次加倍的点，构成了第三个数的主要部分。向$\infty$的增长是跳跃式的。

## 逻辑斯蒂映射

::: example ex:bkh-logistic (逻辑斯蒂映射的指数)
设$Tx = 4x(1 - x)$，其不变密度为$\rho$的映射见@ex:mps-logistic。该系统是遍历的，因为它是帐篷映射的翻版，而帐篷映射是遍历的（@chk:mps-ergodic）。所以几乎每个$x$的轨道都有密度$\rho$：在区间$J$中花费的时间比例为$\int_J \rho \, dm$。关于$\rho \, dm$的零测集也是关于$m$的零测集，因为$\rho > 0$。

由链式法则，$\log \lvert (T^N)'(x) \rvert = S_N f(x)$，其中$f(x) = \log \lvert 4 - 8x \rvert$。所以$x$的李雅普诺夫指数是$A_N f(x)$的极限，无需积分即可求出。由于$1 - Tx = (1 - 2x)^2$和$T^2x = 4 \, Tx \, (1 - Tx)$，
$$ \log \lvert 4 - 8x \rvert = \log 2 + \tfrac12 \log \frac{T^2 x}{Tx} = \log 2 + h(Tx) - h(x) , \qquad h(x) = \tfrac12 \log Tx . $$ {#eq:bkh-logistic}
所以$f - \log 2$是上边缘，且$A_N f(x) = \log 2 + \frac1N \big( h(T^N x) - h(x) \big)$。函数$h$关于$\rho \, dm$可积，因为$\int \lvert \log x \rvert \, \rho(x) \, dx < \infty$且$T$保持该测度。因此$\int f \rho \, dm = \log 2$，且对几乎每个$x$，指数为$\log 2 = 0.6931\ldots$。
:::

@fig:bkh-logistic显示了这种收敛有多快。

::: figure fig:bkh-logistic {fig=n16-bkh-logistic width=0.95}
兰兰在逻辑斯蒂映射的十条轨道上的$\log \lvert 4 - 8x \rvert$平均值。虚线为$\log 2$。向下跳变对应接近$x = \frac12$的点，紧接着的步骤会修复这些跳变。
:::

几乎每一个点都不是每一个点。在固定点$x = 0$处，函数始终是$\log 4$。固定点$x = \frac34$具有指数$\log 2$，但其轨道没有密度$\rho$。

::: check chk:bkh-ergodic
1. 在$(\frac12, \frac12)$的伯努利移位中，几乎每一个序列中，$11$这个词出现的频率是多少？它在偶数位置上出现的频率是多少？
2. 几乎每条逻辑斯蒂映射的轨道在$[0, \frac14)$中花费多少时间？
3. 一个二进制数字由$01$重复构成的数，在以$4$为底的数系中是否是正常的？
:::
