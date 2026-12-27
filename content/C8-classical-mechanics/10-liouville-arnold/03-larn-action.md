---
title: $\mathbb{R}^n$的一个作用
---

在紧致的正则分支$\mathcal{T}$上有$n$个可交换的流。它们共同构成一个整体：群$\mathbb{R}^n$作用于$\mathcal{T}$上的点。这一步不需要辛形式，所以我们对任意流形陈述它。

在本节及下一节中，$Y$是一个维度为$n$的连通流形。其上存在完备的光滑向量场$X_1, \dots, X_n$，对所有$i, j$满足$[X_i, X_j] = 0$，且在每一点处它们线性无关。设$g_i^s$为$X_i$的流。对于$\tau = (\tau_1, \dots, \tau_n) \in \mathbb{R}^n$，令
$$ g^\tau = g_1^{\tau_1} \circ g_2^{\tau_2} \circ \dots \circ g_n^{\tau_n} . $$ {#eq:larn-action}

::: proposition prop:larn-action ($\mathbb{R}^n$的作用)
映射$(\tau, x) \mapsto g^\tau(x)$是群$\mathbb{R}^n$在$Y$上的光滑作用：$g^0 = \mathrm{id}$和$g^{\tau + \sigma} = g^\tau \circ g^\sigma$。对于$a \in \mathbb{R}^n$，曲线$s \mapsto g^{sa}(x)$是经过$x$的微分方程$\sum_ia_iX_i$的积分曲线。
:::

::: proof
这个映射是光滑的，因为它是光滑流的复合。由@thm:vff-commuting-flows，映射$g_i^s$和$g_j^r$可交换。因此我们可以合并这些因子：
$$ g^\tau \circ g^\sigma = (g_1^{\tau_1} \circ g_1^{\sigma_1}) \circ \dots \circ (g_n^{\tau_n} \circ g_n^{\sigma_n}) = g^{\tau + \sigma} . $$
每个因子都可以放前面。所以$\tau \mapsto g^\tau(x)$沿方向$e_i$的导数是$X_i(g^\tau(x))$，再由链式法则得$\frac{d}{ds}g^{sa}(x) = \sum_ia_iX_i(g^{sa}(x))$。
:::

::: lean prop:larn-action
:::

固定一个点 $x_0 \in Y$。轨道映射是
$$ \Theta \colon \mathbb{R}^n \to Y , \qquad \Theta(\tau) = g^\tau(x_0) , \qquad d\Theta_\tau(e_i) = X_i(\Theta(\tau)) . $$ {#eq:larn-orbit-map}
它的微分将一个基映射到另一个基。在局部坐标下由@thm:inverse-function可知，$\Theta$是一个局部微分同胚。

::: lemma lem:larn-open-orbit (一个轨道)
该作用是传递的：$\Theta$是满射。
:::

::: lean lem:larn-open-orbit
:::

你将在@exr:larn-open-orbit中证明这一点。思路很简单。每个轨道都是开集，因为轨道映射是局部微分同胚。轨道的补集是其他轨道的并集，因此也是开集。连通流形不能分解为两个不相交的非空开集的并。

所以$\Theta$把空间$\mathbb{R}^n$以绕$Y$的方式卷绕起来。如果$Y$是紧的，那么它不可能是单射，因为这时$\mathbb{R}^n$会与$Y$同胚。下一节将确定$\Theta$取各个值的次数。

::: example ex:larn-action-oscillators (两个振子)
设$\mathcal{T}$为$F_i = f_i > 0$在@ex:larn-oscillators中与$n = 2$的乘积。每个$g_i^s$使$(q^i, p_i)$转动，并保持另一对不变。$F_i$的流动解了$(q^i)' = p_i$和$p_i' = -\nu_i^2q^i$，因此其周期为$2\pi/\nu_i$。故$g^\tau(x) = x$当且仅当$\tau_1 \in \frac{2\pi}{\nu_1}\mathbb{Z}$和$\tau_2 \in \frac{2\pi}{\nu_2}\mathbb{Z}$。
:::

::: check chk:larn-action
1. $\partial_x$和$x\,\partial_y$在$\mathbb{R}^2$上的作用不交换。计算它们流动的两种复合。
2. 设$Y = \mathbb{R} \times S^1$，其域为$\partial_x + \partial_\theta$和$\partial_\theta$。计算$g^\tau$以及所有$\tau$满足$g^\tau(x_0) = x_0$。
3. 在把$\mathbb{R}$沿第一轴平移作用到$\mathbb{R}^2$上的情形中，证明@lem:larn-open-orbit的哪一步失效？
:::
