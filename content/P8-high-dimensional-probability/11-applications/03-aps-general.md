---
title: 有界向量的协方差
---

许多向量没有好的子高斯范数。@ex:rvd-basis的缩放基向量$\sqrt n \, e_J$是各向同性的，但其$K$随$n$增长。对于这类向量，我们用长度的界替代投影的尾部界。$\Sigma$的迹为$\mathbb{E} \lvert X \rvert^2$，$r(\Sigma) = \operatorname{tr} \Sigma / \lVert \Sigma \rVert$是来自@eq:mci-effective-rank的有效秩。

::: theorem thm:aps-covariance-general (有界向量的协方差) {lean="none: not in Mathlib"}
设$\Sigma \ne 0$，并假设对某个数$K > 0$，$\lvert X \rvert^2 \le K^2 \, \mathbb{E} \lvert X \rvert^2$几乎必然成立。则取$r = r(\Sigma) \le n$时，
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le \Big( \sqrt{\frac{2 K^2 r \log(2n)}{N}} + \frac{K^2 r \log(2n)}{3N} \Big) \lVert \Sigma \rVert . $$ {#eq:aps-covariance-general}
:::

::: proof
假设的均值给出$K \ge 1$。设$Y = XX^{\mathsf T} - \Sigma$。矩阵$XX^{\mathsf T}$是半正定的，范数为$\lvert X \rvert^2 \le K^2 \operatorname{tr} \Sigma$。因此$-\Sigma \preceq Y \preceq XX^{\mathsf T}$，且
$$ \lVert Y \rVert \le \max\big( \lvert X \rvert^2 , \lVert \Sigma \rVert \big) \le K^2 \operatorname{tr} \Sigma = K^2 r \lVert \Sigma \rVert . $$
对于方差，$(XX^{\mathsf T})^2 = \lvert X \rvert^2 XX^{\mathsf T} \preceq K^2 (\operatorname{tr} \Sigma) \, XX^{\mathsf T}$。因此
$$ 0 \preceq \mathbb{E} Y^2 = \mathbb{E} (XX^{\mathsf T})^2 - \Sigma^2 \preceq K^2 (\operatorname{tr} \Sigma) \, \Sigma , $$
且$\lVert \mathbb{E} Y^2 \rVert \le K^2 r \lVert \Sigma \rVert^2$。

误差$\Sigma_N - \Sigma$是$N$个相互独立的$\frac1N Y$之和。它们的范数至多为$\frac1N K^2 r \lVert \Sigma \rVert$，其均方之和的范数至多为$\frac1N K^2 r \lVert \Sigma \rVert^2$。因此由@cor:mci-expectation得@eq:aps-covariance-general。
:::

这里用$r$代替了维度，维度只出现在对数中。最坏情况下$r = n$，数量级为$K^2 n \log n$的样本就足够了。下面的例子说明这个对数是必需的。

::: example ex:aps-basis (缩放基向量)
设$X = \sqrt n \, e_J$，其中$J$在$\{1, \ldots, n\}$上均匀分布。则$\lvert X \rvert^2 = n = \mathbb{E} \lvert X \rvert^2$，因此$K = 1$，且$\Sigma = I$有$r = n$。若样本中值$j$出现$N_j$次，则$\Sigma_N$是对角矩阵，对角元为$\frac nN N_j$，
$$ \lVert \Sigma_N - I \rVert = \max_j \Big\lvert \frac nN N_j - 1 \Big\rvert . $$ {#eq:aps-basis}
只要有一个值不出现，误差就至少为$1$。看到所有值就是优惠券收集者问题，需要约$n \log n$个样本（@ex:rmn-coupon）。对于$n = 100$，这是$461$。取$N = 300$个样本时，在$10{,}000$次程序运行中至少有一个值缺失的比例为$99.5$%；取$N = 461$时为$63.9$%；取$N = 1{,}000$时为$0.4$%。
:::

@fig:aps-basis将缩放基与具有相同$\Sigma$的高斯向量进行比较。取$N = 5n$个样本时，基的误差随$n$增长，而高斯向量的误差保持在$1.09$以下。在@thm:aps-covariance中，基向量有$K^2 = n/\log(n + 1)$，而该界要求超过$n^2$个样本。

::: figure fig:aps-basis {fig=p8-aps-basis width=0.75}
$\lVert \Sigma_N - I \rVert$的误差：取$N = 5n$个样本时，对$n$作图，用对数尺度。实线：缩放基向量$\sqrt n \, e_J$。虚线：标准高斯向量，$n$最大到$1{,}000$。每条线连接$20$个样本的均值。点线是水平的，高度为$2/\sqrt5 + \frac15 = 1.09$，即$2\sqrt{n/N} + n/N$的值。
:::

长度的界也可能失效。这时可以把向量在一个大的长度处截断，再用另一种方式估计其余部分，或者要求更多的矩（@exr:aps-four-moments）。

::: check chk:aps-general
1. 哪个定理能为在半径为$\sqrt n$的球面上均匀分布的点$X$给出更优的界？
2. 向量$X$对一个$v \ne 0$取值$\pm v$。@eq:aps-covariance-general给出了什么？真实误差是多少？
3. 证明中何时使用了$\Sigma_N - \Sigma$的平均值为$0$？
:::
