---
title: 集中失效之处
---

这些定理需要三个条件：高维或较小的Lipschitz常数、具有轻尾分布的规律，以及一个Lipschitz函数。缺少其中任何一个，结论都可能不成立。

::: example ex:cms-low-dimension (维度较低)
在$\mathbb{R}^3$中的球面$S^2$上，令$f(\xi) = \xi_1$。由阿基米德定理，$f(\theta)$在$[-1, 1]$上是均匀分布的。其标准差为$\frac1{\sqrt3} = 0.58$。@thm:cms-sphere在这里成立，但没有给出任何信息。取$n = 3$和$c = \frac1{9\pi^2}$时，上界$2e^{-cnt^2}$对所有$t \le 2$（球面的直径）都大于$1$。
:::

::: example ex:cms-heavy (该法则具有重尾特性)
设$X = (X_1, \ldots, X_n)$具有相互独立的坐标，且满足$\mathbb{P}(X_i > t) = t^{-p}$对于$t \ge 1$，其中$p > 2$。方差有限。函数$f(x) = \max_i x_i$是$1$-Lipschitz的。对于$s > 0$和$n$足够大，使得$sn^{1/p} \ge 1$。
$$ \mathbb{P}\big( \max_i X_i \le sn^{1/p} \big) = \Big( 1 - \frac{s^{-p}}n \Big)^n \to e^{-s^{-p}} \qquad (n \to \infty) . $$ {#eq:cms-heavy}
极限是关于$s$的连续且递增函数。因此，最大值分布在数量级为$n^{1/p}$的范围内，其波动没有不依赖于$n$的上界。对于高斯定律，存在一个（@ex:cms-maximum）。
:::

::: example ex:cms-not-lipschitz (该函数不是利普希茨函数)
函数$f(x) = 1$对$x_1 > 0$和$f(x) = 0$对$x_1 \le 0$在$\gamma^n$下，对每一个$n$，取每个值的概率均为$\frac12$。

函数$f(x) = \lvert x \rvert^2$在$\mathbb{R}^n$上不是利普希茨连续的，因为它的梯度$2x$无界。它在$\gamma^n$下的方差为$2n$，因此其波动随$n$增大。在球面$\lvert x \rvert = \sqrt n$附近，梯度的长度为$2\sqrt n$，这解释了数量级。@exr:cms-average-lipschitz使这一思想精确化。
:::

## 高斯向量的范数

对于$1 \le p < \infty$，设$\lVert x \rVert_p = (\sum \lvert x_i \rvert^p)^{1/p}$，且设$\lVert x \rVert_\infty = \max_i \lvert x_i \rvert$。将$\frac1p = 0$作为$p = \infty$。

::: proposition prop:cms-lp (高斯向量的范数) {lean="none: it needs the Gaussian concentration inequality"}
设$1 \le p \le \infty$，且设$L_p = n^{1/p - 1/2}$对于$p \le 2$和$L_p = 1$对于$p \ge 2$。

1. $L_p$是$\lVert \cdot \rVert_p$在$\mathbb{R}^n$上的最小利普希茨常数。因此$\mathbb{P}\big( \big\lvert \lVert g \rVert_p - \mathbb{E} \lVert g \rVert_p \big\rvert \ge t \big) \le 2\exp\big( -\frac{2t^2}{\pi^2L_p^2} \big)$对所有$t \ge 0$成立。
2. 当$p < \infty$时，对服从分布$N(0, 1)$的随机变量$Z$，有$\sqrt{2/\pi} \, n^{1/p} \le \mathbb{E} \lVert g \rVert_p \le (\mathbb{E} \lvert Z \rvert^p)^{1/p} \, n^{1/p}$。
3. 对于$p < \infty$和$\varepsilon \ge 0$，设$q = \min(1, \frac2p)$。则
$$ \mathbb{P}\Big( \Big\lvert \frac{\lVert g \rVert_p}{\mathbb{E} \lVert g \rVert_p} - 1 \Big\rvert \ge \varepsilon \Big) \le 2 \exp\Big( -\frac{4\varepsilon^2n^q}{\pi^3} \Big) . $$ {#eq:cms-lp}
:::

::: proof
1. 由三角不等式可知，最小常数是$\lVert x \rVert_p$在$\lvert x \rvert = 1$条件下的最大值。取$p \ge 2$，每个坐标都有$\lvert x_i \rvert \le 1$，因此当$p < \infty$时，$\sum \lvert x_i \rvert^p \le \sum x_i^2 = 1$成立，且$\lVert x \rVert_\infty \le 1$。向量$e_1$给出$1$。对于$p < 2$，取指数为$\frac2p$和$\frac2{2-p}$的赫尔德不等式（@thm:lsp-holder）可得$\sum \lvert x_i \rvert^p \le n^{1 - p/2}$。向量$n^{-1/2}(1, \ldots, 1)$使等号成立。尾部为@thm:cms-gauss。

2. 函数$u \mapsto u^{1/p}$在$(0, \infty)$上是凹函数，因此由詹森不等式得$\mathbb{E} \lVert g \rVert_p \le (\mathbb{E} \sum \lvert g_i \rvert^p)^{1/p} = n^{1/p} (\mathbb{E} \lvert Z \rvert^p)^{1/p}$。下界方面，对$n$个数的平均值$\lvert g_i \rvert$使用$u \mapsto u^p$的凸性，得到$\frac1n \sum \lvert g_i \rvert \le (\frac1n \sum \lvert g_i \rvert^p)^{1/p}$，且$\mathbb{E} \lvert g_i \rvert = \sqrt{2/\pi}$。

3. 将$t = \varepsilon \, \mathbb{E} \lVert g \rVert_p \ge \varepsilon \sqrt{2/\pi} \, n^{1/p}$放入第一部分。指数$\frac{2t^2}{\pi^2L_p^2}$至少为$\frac{4\varepsilon^2}{\pi^3} n^{2/p} L_p^{-2}$，$n^{2/p}L_p^{-2}$对$p \le 2$是$n$，对$p \ge 2$是$n^{2/p}$。
:::

对于$p \le 2$，相对波动的量级为$n^{-1/2}$，如同长度。对于$p > 2$，该命题允许$n^{-1/p}$，其值更大。对于$p = \infty$，最大值的平均仅具有量级$\sqrt{\log n}$，因此相对波动至多为量级$1/\sqrt{\log n}$。@fig:cms-lp比较了四种范数。

::: figure fig:cms-lp {fig=p8-cms-lp width=0.9}
$\lVert g \rVert_p$是$\mathbb{R}^{1000}$中标准高斯向量的范数，分别取$p = 1$、$2$、$4$和$\infty$，并除以各自的均值：这是$20{,}000$个样本的直方图。相对标准差分别为$0.024$、$0.022$、$0.026$和$0.098$。
:::

对于固定的$p$且具有$2 < p < \infty$，该定理并不精确。由$\sum \lvert g_i \rvert^p$的中心极限定理可知，相对波动量级为$n^{-1/2}$，同样成立。Lipschitz常数$1$来自方向$e_1$，且在典型点处梯度要小得多。

::: check chk:cms-limits
1. $\lVert x \rVert_1/\sqrt n$是$\mathbb{R}^n$上的$1$-利普希茨函数吗？
2. 设 $n = 10^6$。@eq:cms-lp对$p = 1$和$\varepsilon = \frac1{100}$给出了怎样的界？
3. 设$f$有界且利普希茨连续。$f(X)$的波动在@ex:cms-heavy中是否有与$n$无关的界？
:::
