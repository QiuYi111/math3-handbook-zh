---
title: 传输
---

集中性也可以由分布的比较得出。设$S$是一个可测空间，其度量$d$在$S \times S$上可测。度量空间$S$上的两个概率分布$\nu$与$\mu$的一个耦合，是指$S \times S$上的一个概率分布$\pi$，其边缘分布分别为$\nu$和$\mu$。我们把$\pi$看作将$\nu$的质量转移到$\mu$的方案，而$d(x, y)$是将一单位质量从$x$移到$y$的代价。最小代价是
$$ W_1(\nu, \mu) = \inf_\pi \int d(x, y) \, d\pi(x, y) . $$ {#eq:lsi-w1}
@fig:lsi-coupling展示了一个代价最低的方案。

::: figure fig:lsi-coupling {fig=p8-lsi-coupling width=0.95 panels=2}
点 $1, \ldots, 5$ 上的两个分布，距离为 $d(x, y) = \lvert x - y \rvert$。左侧：$\nu$的质量（每对的左柱）和$\mu$的质量（右柱）。右侧：最小代价为 $W_1(\nu, \mu) = 0.75$ 的耦合。在$(x, y)$处的圆面积表示从$x$落到$y$的质量，对角线（细线）上的质量保持不变。
:::

::: proposition prop:lsi-transport-concentration (从运输成本到集中度) {lean="none: planned for finite sets only"}
设$\mu$是$S$上的概率测度，且$v > 0$，并设
$$ W_1(\nu, \mu)^2 \le 2v \, D(\nu \Vert \mu) \qquad \text{for all probability measures } \nu . $$ {#eq:lsi-transport}
设$f$可测，$1$-利普希茨连续且对$\mu$可积。则对$\lambda \in \mathbb{R}$和$t \ge 0$
$$ \int e^{\lambda(f - \int f d\mu)} \, d\mu \le e^{\lambda^2 v/2} , \qquad \mu\Big( f \ge \int f \, d\mu + t \Big) \le e^{-t^2/(2v)} . $$ {#eq:lsi-transport-tail}
:::

形如@eq:lsi-transport的界称为**运输成本不等式**。

::: proof
设 $\lambda > 0$，且设 $f$ 首先有界。对于一个耦合 $\pi$，我们有 $\int f \, d\nu - \int f \, d\mu = \int (f(x) - f(y)) \, d\pi \le \int d \, d\pi$。对 $\pi$ 取下确界以及不等式 $2\sqrt{ab} \le a + b$ 给出
$$ \int f \, d\nu - \int f \, d\mu \le \sqrt{2v \, D(\nu \Vert \mu)} \le \frac{\lambda v}{2} + \frac{D(\nu \Vert \mu)}{\lambda} . $$
因此对每个$\nu$有$\lambda \int f \, d\nu - D(\nu \Vert \mu) \le \lambda \int f \, d\mu + \frac{\lambda^2 v}{2}$。由@thm:lsi-variational，左边的上确界是$\log \int e^{\lambda f} d\mu$。这给出了第一个界。对于一般的$f$，使用有界函数$\max(\min(f, k), -k)$，它们是$1$-利普希茨的，并令$k \to \infty$；对其均值用控制收敛定理，对指数均值用 Fatou 引理。对于$\lambda < 0$，使用$-f$。尾部界是取$\lambda = t/v$的切诺夫界。
:::

Sergey Bobkov 和 Friedrich Götze 在完备可分度量空间上证明了其逆命题。如果@eq:lsi-transport-tail中的第一个界对所有有界$1$-利普希茨函数$f$成立，那么@eq:lsi-transport成立 [@bobkovgotze1999]。

Katalin Marton 对乘积证明了这类不等式。该度量计算坐标不同的个数，并带权重。

::: theorem thm:lsi-marton (马顿不等式) {lean="none: not in Mathlib"}
设$S_1, \ldots, S_n$为可分度量空间及其博雷尔集，$\mu = \mu_1 \otimes \cdots \otimes \mu_n$为概率测度的乘积，$c_1, \ldots, c_n > 0$。对于度量$d(x, y) = \sum c_i \mathbf{1}_{x_i \ne y_i}$及定义在乘积上的每个概率测度$\nu$，
$$ W_1(\nu, \mu)^2 \le \frac12 \sum_{i=1}^n c_i^2 \; D(\nu \Vert \mu) . $$ {#eq:lsi-marton}
:::

证明逐个移动坐标。每一步都尽可能让质量留在原处，其余部分用 Pinsker 不等式估计。

::: proof
*一个坐标。* 设$p \ge 0$是概率测度$\mu_i$的密度，令$a = \int (p - 1)^+ d\mu_i = \int (1 - p)^+ d\mu_i$。那么$a = d_{TV}(p\mu_i, \mu_i)$：集合$\{p > 1\}$在@eq:lsi-tv中取到值$a$，且没有其他集合能给出更大的值。若$a > 0$，则如下在$S_i \times S_i$上定义一个分布。
$$ \pi_p(B) = \int \mathbf{1}_B(x, x) \min(p(x), 1) \, d\mu_i(x) + \frac1a \iint \mathbf{1}_B(x, y) (p(x) - 1)^+ (1 - p(y))^+ \, d\mu_i(x) \, d\mu_i(y) . $$
对于$a = 0$略去第二项。第一边际的密度为$\min(p, 1) + (p - 1)^+ = p$，第二边际的密度为$\min(p, 1) + (1 - p)^+ = 1$。具有$x \ne y$的质量最多为$a$。

*所有坐标。* 设$D(\nu \Vert \mu) < \infty$，设$h$是$\nu$的密度，对$\mu$令$h_k(x_1, \ldots, x_k)$为它对其余坐标取平均得到的函数。在$0 < h_{k-1} < \infty$处令$p_k = h_k / h_{k-1}$，其余处令$p_k = 1$。作为$x_k$的函数，这是一个$\mu_k$的密度。在$\nu$下，有$0 < h_{k-1} < \infty$以概率$1$成立；而在给定$x_1, \ldots, x_{k-1}$时，$p_k$是$x_k$在$\nu$下的条件分布密度。逐步构造随机对$(X, Y)$：给定$X_1, \ldots, X_{k-1}$和$Y_1, \ldots, Y_{k-1}$时，随机对$(X_k, Y_k)$服从分布$\pi_{p_k}$。于是$X$服从分布$\nu$。对每个过去，$Y_k$的分布都是$\mu_k$，因此$Y$服从分布$\mu$。设$D_k$为$p_k \mu_k$关于$\mu_k$的相对熵，它是$X_1, \ldots, X_{k-1}$的函数。由@thm:lsi-pinsker、$\mathbb{P}(X_k \ne Y_k) \le \mathbb{E} \sqrt{D_k/2}$和 Cauchy–Schwarz 不等式可得
$$ \mathbb{E} \, d(X, Y) \le \sum_{k=1}^n c_k \, \mathbb{E} \sqrt{D_k/2} \le \Big( \sum_{k=1}^n c_k^2 \Big)^{1/2} \Big( \frac12 \sum_{k=1}^n \mathbb{E} D_k \Big)^{1/2} . $$
最后 $\log h(X) = \sum_k \log p_k(X_k)$，因为 $h_0 = 1$ 和 $h_n = h$。项 $k$ 的平均值是 $\mathbb{E} D_k$，所以 $\sum_k \mathbb{E} D_k = D(\nu \Vert \mu)$。
:::

具有差分界$c_i$的函数在度量$d$下是$1$-利普希茨的。因此，对于可分的度量空间$S_i$和$c_i > 0$，取@prop:lsi-transport-concentration、$v = \frac14 \sum c_i^2$即可再次证明@thm:lsi-bounded-differences。该耦合也适用于相依变量，只要$X_k$的分布随过去变化很小 [@marton1996]。

在欧几里得空间中，距离的平方是一个更好的代价。设$W_2(\nu, \mu)^2$为$\int \lvert x - y \rvert^2 d\pi$在耦合$\pi$上的下确界。

::: theorem thm:lsi-otto-villani (奥托与维拉尼定理) {lean="none: not in Mathlib; the statement is quoted"}
设$\mu$是定义在$\mathbb{R}^n$上的概率测度，具有有限的二阶矩，且其密度为$e^{-V}$。设$V$是二阶连续可微的函数，且其二阶导数有下界。若对所有在球外满足$0$的光滑函数$f$，均有$\operatorname{Ent}_\mu(f^2) \le 2v \int \lvert \nabla f \rvert^2 d\mu$，则
$$ W_2(\nu, \mu)^2 \le 2v \, D(\nu \Vert \mu) \qquad \text{for all probability measures } \nu . $$ {#eq:lsi-otto-villani}
:::

该定理出自 [@ottovillani2000]。由 @thm:lsi-gauss可知，标准高斯律 $\gamma^n$满足 @eq:lsi-otto-villani，且满足 $v = 1$。米歇尔·塔拉格兰早在 [@talagrand1996c] 中证明了这一情形。由于 $W_1 \le W_2$，故 @prop:lsi-transport-concentration再次得出 @thm:lsi-herbst。

::: check chk:lsi-transport
1. 计算两个质点在$x$和$y$处的$W_1$。
2. 为什么是$W_1 \le W_2$？
:::
