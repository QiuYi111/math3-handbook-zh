---
title: 黎曼θ函数
---

环面$\mathbb{C}^g/\Lambda$上的全纯函数是常数。本节从周期矩阵出发，构造$\mathbb{C}^g$上的一个函数，它在$\Lambda$的作用下只差简单的因子。

## 级数

::: definition def:ajac-theta (黎曼θ函数)
设$Z$是一个复对称的$g \times g$矩阵，其虚部正定。$Z$的**黎曼θ函数**为
$$ \theta(z, Z) = \sum_{n \in \mathbb{Z}^g} \exp\big( \pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z \big) \qquad (z \in \mathbb{C}^g) . $$ {#eq:ajac-theta}
:::

::: lean def:ajac-theta
:::

由@prop:ajac-symmetric和@prop:ajac-positive可知，亏格为$g \geq 1$的每个曲面的周期矩阵都是允许的。当$g = 1$时，取$Z = (\tau)$和$z = 0$，得到$\theta(0, \tau) = \sum_n e^{\pi i n^2 \tau}$。N5（@def:gz-theta）的θ函数取实变量$t > 0$，是虚轴上的值：$\sum_n e^{- \pi n^2 t} = \theta(0, it)$。所以在那里有$t$，而这里有$-i\tau$。

::: proposition prop:ajac-theta-converges (收敛) {lean="none: this library has only the case of genus 1"}
级数@eq:ajac-theta在$\mathbb{C}^g$的每个紧子集上绝对且一致收敛。所以$\theta(z, Z)$是$z \in \mathbb{C}^g$的全纯函数。
:::

::: proof
设$\lambda > 0$为$\operatorname{Im} Z$的最小特征值，并对所有$i$取$|\operatorname{Im} z_i| \leq \eta$。每一项的绝对值是$\exp( - \pi \, n^{\mathsf T} (\operatorname{Im} Z) \, n - 2 \pi \, n^{\mathsf T} \operatorname{Im} z )$。取$t(m) = e^{- \pi \lambda m^2 + 2 \pi \eta m}$时，该绝对值不超过$\prod_{i=1}^g t(|n_i|)$，因为$n^{\mathsf T} (\operatorname{Im} Z) \, n \geq \lambda \sum_i n_i^2$。商$t(m + 1)/t(m) = e^{- \pi \lambda (2m + 1) + 2 \pi \eta}$趋于$0$，所以$\sum_m t(m)$收敛。对$n \in \mathbb{Z}^g$求乘积之和，得到$\big( \sum_{m \in \mathbb{Z}} t(|m|) \big)^g < \infty$。这个界与$z$无关，而全纯函数的一致极限对每个变量都是全纯的，并且连续。
:::

该证明也给出了有限和的误差界。含某些$|n_i| > N$的各项的绝对值之和至多为
$$ 2 g \, T \Big( 1 + 2 \sum_{m=1}^N t(m) + 2T \Big)^{g-1} , \qquad T = \frac{t(N+1)}{1 - r} , \quad r = \frac{t(N+2)}{t(N+1)} , $$ {#eq:ajac-theta-tail}
若$r < 1$。事实上，商$t(m+1)/t(m)$递减，所以$\sum_{m > N} t(m) \leq T$。满足$|n_i| > N$的指标$i$有$g$种选择，因子$2$计入$n_i$的两个符号。

::: algorithm alg:ajac-theta (截断的 θ 级数) {lean="none: the error bound for the truncated sum needs a Gaussian tail bound in terms of the least eigenvalue of the imaginary part of the period matrix, which Mathlib does not have"}
输入：按@eq:ajac-theta给出的$Z$和$z$，一个不超过$\operatorname{Im} Z$的最小特征值的数$\lambda > 0$，以及$N \geq 0$。

输出：对$|n_i| \leq N$求和的 S，及其与$\theta(z, Z)$的距离的上界；若$N$太小而使该界不适用，则为$\infty$。

1. 置$S = 0$。对每个$n \in \{-N, \dots, N\}^g$，把$\exp(\pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z)$加到$S$上。
2. 置$\eta = \max_i |\operatorname{Im} z_i|$，并由@eq:ajac-theta-tail计算$r$。
3. 若$r \geq 1$，返回$S$和$\infty$。若不然，返回$S$和数字@eq:ajac-theta-tail。
:::

当$Z = i$、$z = 0$和$N = 3$时，程序包`periodmatrix`中的函数`Theta`给出$\theta(0, i) = 1 + 2 e^{-\pi} + 2 e^{-4\pi} + 2 e^{-9\pi} + \cdots = 1.0864348112\ldots$，并给出被舍去各项小于$10^{-21}$的误差界。精确值是$\pi^{1/4}/\Gamma(3/4)$。我们不证明这一点，但程序包的测试会比较这两个数。

## 格点上的行为

::: proposition prop:ajac-theta-periodicity (准周期性)
对于$m \in \mathbb{Z}^g$和$z \in \mathbb{C}^g$，$\theta(-z, Z) = \theta(z, Z)$，$\theta(z + m, Z) = \theta(z, Z)$和
$$ \theta(z + Zm, Z) = \exp\big( - \pi i \, m^{\mathsf T} Z m - 2 \pi i \, m^{\mathsf T} z \big) \, \theta(z, Z) . $$ {#eq:ajac-quasi-periodicity}
函数$\theta(\cdot, Z)$并非恒等于$0$。
:::

::: proof
在第一个公式中把$n$换成$-n$。第二个公式成立，因为$e^{2 \pi i \, n^{\mathsf T} m} = 1$。对于第三个公式，由$Z$的对称性得到$n^{\mathsf T} Z n + 2 n^{\mathsf T} (z + Zm) = (n + m)^{\mathsf T} Z (n + m) + 2 (n + m)^{\mathsf T} z - m^{\mathsf T} Z m - 2 m^{\mathsf T} z$。乘以$\pi i$，取指数，并对$n + m$求和来代替对$n$求和。对于最后一个结论，把@eq:ajac-theta在$z \in [0, 1]^g$上逐项积分。只剩$n = 0$这一项，积分值为$1$。
:::

::: lean prop:ajac-theta-periodicity
:::

@eq:ajac-quasi-periodicity中的因子永远不会是$0$。因此，$\theta(\cdot, Z)$的零点集合在$\Lambda = \mathbb{Z}^g + Z\mathbb{Z}^g$下不变，且在$\mathbb{C}^g/\Lambda$中是良定义的。

## 亏格 1

::: proposition prop:ajac-theta-zero (亏格 1 时的零点) {lean="none: the proof needs the argument principle on a period parallelogram, which Mathlib does not have"}
设$\operatorname{Im} \tau > 0$。$\theta(z, \tau)$的零点是$\frac{1}{2}(1 + \tau) + \mathbb{Z} + \tau\mathbb{Z}$中的点，且都是单零点。
:::

::: proof
一个零。在$z = \frac{1}{2}(1 + \tau)$处，指数为$n$的项是$\exp(\pi i n^2 \tau + \pi i n (1 + \tau)) = (-1)^n e^{\pi i \tau n(n + 1)}$。指数$-1-n$给出相同数值但符号相反的数。因此，和为$0$。

*零点的个数。* 设$P$为一个平行四边形，其顶点为$c$、$c + 1$、$c + 1 + \tau$、$c + \tau$，且边界上无零点。这样的$c$存在，因为$\theta$不是恒为$0$，且在有界区域内仅有有限个零点。设$\Theta(z) = \theta'(z, \tau)/\theta(z, \tau)$，其中导数在$z$中定义。由@prop:ajac-theta-periodicity、$\Theta(z + 1) = \Theta(z)$和$\Theta(z + \tau) = \Theta(z) - 2 \pi i$可知。在$\int_{\partial P} \Theta \, dz$中，方向为$\tau$的两边相互抵消，其余两边贡献$\int_c^{c+1} (\Theta(z) - \Theta(z + \tau)) \, dz = 2 \pi i$。由辐角原理（@thm:argp-argument-principle）可知，$\theta$在$P$内恰好有一个零点，且该零点是单零点。每个模$\mathbb{Z} + \tau\mathbb{Z}$的类在半开平行四边形中都有一个点，因此所有零点属于同一类。
:::

@fig:ajac-theta显示了$\tau = i$时的零点。现在函数$z \mapsto \theta(z - a - \frac{1}{2}(1 + \tau), \tau)$的零点位于$a + \Lambda$。设$a_1, \dots, a_n$和$b_1, \dots, b_n$为满足$\sum_k a_k = \sum_k b_k$的复数。则
$$ f(z) = \prod_{k=1}^n \frac{\theta(z - a_k - \frac{1}{2}(1 + \tau), \tau)}{\theta(z - b_k - \frac{1}{2}(1 + \tau), \tau)} $$ {#eq:ajac-theta-quotient}
在$z \mapsto z + 1$下是周期的，在$z \mapsto z + \tau$下相差因子$\exp(2 \pi i \sum_k (a_k - b_k)) = 1$。因此，若$[a_k]$中的点与$[b_k]$中的点不同，则$f$是除子为$\sum_k ([a_k] - [b_k])$的椭圆函数。这就是亏格$1$时的阿贝尔定理中的函数。若和$\sum_k (a_k - b_k)$是$\Lambda$中的非零元素，我们就先用这个元素改变$a_1$。

::: figure fig:ajac-theta {fig=g6-ajac-theta width=0.72}
函数$|\theta(z, i)|$在两条水平线上的图像。在线$z = s$（虚线）上没有零点。在线$z = s + \frac{i}{2}$（实线）上，在点$s = \frac{1}{2}$，即点$\frac{1}{2}(1 + i)$，有一个零点，并且该点平移任意整数倍处也各有一个零点。
:::

## 黎曼零点定理

设$X$的亏格为$g \geq 1$，具有正规同调基，以$\omega_1, \dots, \omega_g$为归一化基，周期矩阵为$Z$，基点为$p_0$。对于$e \in \mathbb{C}^g$，将$\theta(A(p) - e, Z)$视为$p \in X$的函数。它有多个值，因为$A(p)$在$\Lambda$意义下定义不唯一。其零点及其重数由@eq:ajac-quasi-periodicity所确定。我们陈述Riemann的一个结果（未证明）[@riemann1857；@mumford1983]。

*Riemann消失定理。* 存在一个$\kappa \in \mathbb{C}^g$，它依赖于同调基和$p_0$，具有如下性质：对每个$e \in \mathbb{C}^g$，要么$\theta(A(p) - e, Z) = 0$对所有$p \in X$成立，要么$\theta(A(p) - e, Z)$恰好有$g$个零点$p_1, \dots, p_g$，按重数计，并且
$$ A(p_1) + \dots + A(p_g) = e + \kappa \bmod \Lambda . $$ {#eq:ajac-riemann-vanishing}

因此，一个函数的零点解出了反演问题@eq:ajac-inversion（$x = e + \kappa$），只有第一类点$e$除外。在亏格为$1$时，这由@prop:ajac-theta-zero得出。此时$X = \mathbb{C}/\Lambda$，$A(p) = p - p_0$，第一种情形不会出现，唯一的零点满足$A(p) = e + \frac{1}{2}(1 + \tau)$，所以$\kappa = \frac{1}{2}(1 + \tau)$。@exr:ajac-riemann-zeros推导出了沿光滑曲线割开的曲面上的计数和@eq:ajac-riemann-vanishing，前提是没有零点落在这些曲线上。

::: check chk:ajac-theta
1. 当$z$换成$z + 1 + 2\tau$时，$\theta(z, \tau)$变成原来的多少倍？
2. 为什么当$z = 0$为$g = 1$且$\tau$为实数时，级数@eq:ajac-theta发散？
3. 设$\tau = i$。求$e$，使$\theta(z - e, i)$在$z = 0$处等于$0$，并写出$\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$上的一个函数，使其除子为$2[\frac{1}{2}] - 2[0]$，并表示为theta函数的商。
:::
