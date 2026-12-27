---
title: 本章小结
---

- 在标准空间上，可逆系统的不变σ-代数就是其可逆因子的σ-代数，至多相差一个零测集。关于不变σ-代数的条件期望与$T$可交换。
- 对标准空间上的每个σ-代数$\mathcal{Y}$，都存在测度$\mu_x$满足$\int f \, d\mu_x = \mathbb{E}[f \mid \mathcal{Y}](x)$。它们几乎处处唯一；并且当$\mathcal{Y}$不变、且$T$可逆时，满足$T_*\mu_x = \mu_{Tx}$。
- 对于$\mathcal{Y} = \mathcal{I}$几乎每一个$\mu_x$都是不变且遍历的。因此$\mu$是以唯一方式作为遍历测度的平均值。
- $\mu \times_{\mathcal{Y}} \mu$在同一纤维上选取两个独立的点。$f(x) \, g(x')$的积分等于$\int \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \, d\mu$。
- 恒等系统与每个遍历系统都不相交，离散谱与弱混合也不相交。
- $\mathbb{E}[f \overline{g} \mid \mathcal{Y}]$是一个标量积，以因子上的函数作为标量。卷积$H * f$在每条纤维上是一个矩阵。

| σ-代数$\mathcal{Y}$ | 条件测度$\mu_x$ | $\mu \times_{\mathcal{Y}} \mu$ |
| --- | --- | --- |
| $\{\emptyset, X\}$ | $\mu$ | $\mu \times \mu$ |
| 划分为正测度集合$A_i$ | 对$x \in A_i$的$\mu(\,\cdot \mid A_i)$ | $\sum_i \mu(A_i) \, \mu(\,\cdot \mid A_i)^2$ |
| 环面的第一个坐标 | $\delta_x \times m$ | $(x, y), (x, y')$的分布 |
| 不变集的σ-代数$\mathcal{I}$ | $x$的遍历部分 | 同在一部分中的两个点 |
| $\mathcal{B}$ | $\delta_x$ | $(x, x)$的分布 |

## 记号

| 记号 | 含义 | 所在节 |
| --- | --- | --- |
| $\mathcal{Y}$ | $\mathcal{B}$中的σ-代数，通常$\pi^{-1}\mathcal{C}$ | @sec:edc-factors |
| $\pi$ | 因子映射到因子 $(Y, \mathcal{C}, \nu, S)$ | @sec:edc-factors |
| $\mu_x$, $\mu_y$ | 条件测度，以点$X$或点$Y$为基准 | @sec:edc-disintegration |
| $\mathcal{I}$ | 不变集的σ-代数 | @sec:edc-ergodic |
| $\mathcal{M}(X)$, $\mathcal{E}(X, T)$ | 概率测度，以及其中的遍历测度 | @sec:edc-unique |
| $\mu \times_{\mathcal{Y}} \mu$ | 相对独立耦合 | @sec:edc-relative |
| $X \times_Y X$ | 同一纤维上的点对 | @sec:edc-relative |
| $H * f$ | 因子上的卷积 | @sec:edc-module |
