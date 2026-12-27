---
title: 在噪声中寻找已知形状
---

雷达发送一个短信号并等待其回波，回波微弱且被噪声覆盖。接收端知道信号的形状，但不知道其返回时间。哪种滤波器能使回波最明显？

## 信号的相关性

::: definition def:ltis-correlation (相关性)
设 $x, y \in \ell^2$。$x$ 与 $y$ 的**互相关**是信号
$$ r_{xy}[k] = \sum_{n \in \mathbb{Z}} x[n+k]\, \overline{y[n]} . $$ {#eq:ltis-correlation}
$x$的**自相关**是$r_x = r_{xx}$。
:::

::: lean def:ltis-correlation
:::

由柯西-施瓦茨不等式，级数绝对收敛，且$\lvert r_{xy}[k] \rvert \le \lVert x \rVert_2 \lVert y \rVert_2$。用内积表示，$r_{xy}[k] = \langle S^k y, x \rangle$：把$y$移动$k$步，再与$x$比较。

相关是信号与反向信号的卷积：用$\tilde y[n] = \overline{y[-n]}$可得$r_{xy} = x * \tilde y$。$\tilde y$的变换是$\overline{\hat y}$。

::: proposition prop:ltis-autocorrelation (自相关）{lean="none: 本库仅包含（a), not the transform of the autocorrelation and its bound"}
设 $x \in \ell^2$。

（a）$r_x[0] = \lVert x \rVert_2^2$和$r_x[-k] = \overline{r_x[k]}$。

（b）对所有$k$，$r_x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, e^{ik\omega}\, d\omega$。若$x \in \ell^1$，则$r_x \in \ell^1$，其变换为$\lvert \hat x \rvert^2$。

（c）$\lvert r_x[k] \rvert \le r_x[0]$。若$x \ne 0$，则对每个$k \ne 0$，不等式都是严格的。
:::

@exr:ltis-autocorrelation要求证明。线上陈述为@prop:plch-autocorrelation。由（c），信号在位移$0$处与自身匹配最佳。匹配程度取决于信号本身。

## 白噪声

::: definition def:ltis-white-noise (白噪声)
**白噪声**：方差为$\sigma^2 > 0$的一族随机变量$(w[n])_{n \in \mathbb{Z}}$（实数或复数），满足$\mathbb{E}\, \lvert w[n] \rvert^2 = \sigma^2$、$\mathbb{E}\, w[n] = 0$，以及
$$ \mathbb{E}\big[ w[n]\, \overline{w[k]} \big] = 0 \quad \text{for } n \ne k . $$ {#eq:ltis-white}
:::

::: lean def:ltis-white-noise
:::

对于实变量，@eq:ltis-white说明$w[n]$和$w[k]$不相关（@def:covariance）。均值为$0$且方差相同的独立变量是一个例子。

对于一个有限的$h$，在时间$n$的输出是和$\sum_k h[k]\, w[n-k]$。当我们展开平方时，只有具有相同时间的项其平均值不同于$0$，如@thm:variance-of-sum所示。所以
$$ \mathbb{E}\, \lvert (h * w)[n] \rvert^2 = \sigma^2 \sum_k \lvert h[k] \rvert^2 = \sigma^2\, \lVert h \rVert_2^2 . $$ {#eq:ltis-noise-gain}
对于$h \in \ell^2$，在$\lvert k \rvert \le K$上的部分和在均方意义下构成柯西序列，由同一公式可知。因此该和在均方意义下收敛（@thm:lsp-riesz-fischer），且@eq:ltis-noise-gain成立。从这里起，$h * w$的意义即在于此。三个邻点的平均值使方差乘以$\frac13$，权重$\frac14, \frac12, \frac14$乘以$\frac38$，并使递推关系乘以$\frac{1}{19}$。

## 最佳滤波器

设记录为$s + w$，它是已知信号加白噪声。在输出$h * s + h * w$中，我们希望时间$0$处的信号部分相对于噪声足够大。

::: theorem thm:ltis-matched-filter (匹配滤波器) {lean="none: Mathlib has no white noise as a family of random variables with the expectation of a convolution, so the bound and its case of equality have no statement there"}
设$s \in \ell^2$，且$s \ne 0$；再设$w$为方差为$\sigma^2$的白噪声。对每个满足$h \ne 0$的$h \in \ell^2$，
$$ \frac{\lvert (h * s)[0] \rvert^2}{\mathbb{E}\, \lvert (h * w)[0] \rvert^2} \le \frac{\lVert s \rVert_2^2}{\sigma^2} . $$ {#eq:ltis-matched-bound}
当且仅当对所有$n$有$h[n] = c\, \overline{s[-n]}$，其中$c \ne 0$为常数。
:::

::: proof
由$\tilde s[n] = \overline{s[-n]}$得$(h * s)[0] = \sum_k h[k]\, s[-k] = \sum_k \overline{\tilde s[k]}\, h[k] = \langle \tilde s, h \rangle$。根据柯西-施瓦茨不等式，$\lvert (h * s)[0] \rvert^2 \le \lVert \tilde s \rVert_2^2\, \lVert h \rVert_2^2 = \lVert s \rVert_2^2\, \lVert h \rVert_2^2$。由@eq:ltis-noise-gain可知分母为$\sigma^2 \lVert h \rVert_2^2 > 0$。相除得@eq:ltis-matched-bound。柯西-施瓦茨不等式成立当且仅当$h$是$\tilde s$的倍数，且倍数不是$0$，因为$h \ne 0$。
:::

具有$h = \tilde s$，或其倍数的滤波器是$s$的**匹配滤波器**。它对记录$y$的输出是相关值$r_{ys} = y * \tilde s$。

如果信号延迟$k_0$步到达，最佳观测时间是$k_0$。对于采样为$s[0], \dots, s[M]$的信号，匹配滤波器需要未来的信息。该滤波器$h[n] = \overline{s[M-n]}$是因果的，并在$M$步后给出相同的输出。

::: algorithm alg:ltis-matched (通过相关性找出已知形状)
输入：一个实数记录$y[0], \dots, y[K-1]$，它在未知位置包含$A\,s$，其中$A > 0$，形状为实数$s[0], \dots, s[M]$，不为$0$，且$M < K$。
1. 对于$k = 0, 1, \dots, K - 1 - M$：设定$c[k] = \sum_{n=0}^{M} y[k+n]\, s[n]$
2. 设$k_0$为$c[k]$首次达到最大值时的$k$。
3. 返回位置 $k_0$ 和大小 $c[k_0] / \sum_n s[n]^2$
:::

在真位置时，$c[k] / \sum_n s[n]^2$的平均值为$A$。函数`Find`在`examples/C6/lti/`中遵循该算法。

## 巴克码

发送端具有有限的峰值功率，因此能量必须来自一个较长的信号。但一个高度恒定的长脉冲具有较宽的自相关函数：对于十三个样本的值$1$，$r[k] = 13 - \lvert k \rvert$。真位置的邻近点则几乎与位置本身一样一致。长度为13的[Barker码]@barker1953的符号为$s = (+, +, +, +, +, -, -, +, +, -, +, -, +)$。其自相关函数在$13$处为$0$。对于$1 \le \lvert k \rvert \le 12$，当奇数$k$时为$0$，偶数$k$时为$1$，如@fig:ltis-barker所示。

::: figure fig:ltis-barker {fig=c6-ltis-barker width=1}
(a) 长度为13的Barker码。(b) 它的自相关，峰值为$13$，其余值为$0$或$1$。虚线表示$13 - \lvert k \rvert$，即13个相等样本的脉冲的自相关。(c) 含有标准差为$1$的白噪声的记录，其中在时刻$90$处包含该码。(d) 记录与该码的相关。它在时刻$90$处取最大值$16.2$。
:::

相同高度的一个脉冲，能量为$1$。因此，由@thm:ltis-matched-filter可知，该码在最佳比值上获得$13$倍的增益，即$10 \log_{10} 13 = 11.14$分贝。

::: example ex:ltis-barker (噪声中的巴克码)
@fig:ltis-barker中的记录有 200 个正态噪声样本，其中$\sigma = 1$，高度为$1$的码从时间$90$开始。相关在$k = 90$处取最大值$16.23$，次大值为$9.42$。算法返回的大小为$16.23/13 = 1.25$，真实大小为$1$。

在 5000 多个同样方式的记录中，该算法在$79.4$% 的记录中找对了位置。若用一个高度为$1$的脉冲代替该码，则为$5.1$%。真实位置处的值均值为$13$，标准差为$\sqrt{13} \approx 3.6$。大约每五条记录中有一条，其余 187 个值中的最大值更大。
:::

这种码没有已知更长的@borwein2014（@exr:ltis-barker-report）。

::: check chk:ltis-matched
1. 计算$(1, 1, -1)$的自相关。
2. 方差为$4$的白噪声经过滤波器$(1, 1, 1, 1)$。输出的方差是多少？
3. 给出$s = (1, 2, i)$在时间$0, 1, 2$处的因果匹配滤波器，以及输入$s$在时间$2$处的输出值。
:::
