---
title: 最好的子空间
---

1901 年，卡尔·皮尔逊提出了一个几何问题：哪条直线离给定的一团点@pearson1901最近？他用各点到直线的垂直距离的平方和来衡量远近。同样的问题也适用于平面，或任意维数$k$的子空间。答案是前$k$个主方向张成的子空间，证明用的是第 13 章的埃卡特-杨定理。

设中心化后的点为$\mathbf{y}_i = \mathbf{x}_i - \mathbf{m}$，即$X_c$的各行；设$V$是$\mathbb{R}^d$的一个$k$维子空间。设$d \times k$矩阵$Q$的各列是$V$的一组标准正交基。由@prop:orth-projection-formula，$\mathbf{y}$在$V$上的投影是$QQ^{\mathsf T}\mathbf{y}$；由@thm:best-approximation，它也是$V$中离$\mathbf{y}$最近的点。根据勾股定理，
$$ \operatorname{dist}(\mathbf{y}, V)^2 = \lVert \mathbf{y} - QQ^{\mathsf T}\mathbf{y} \rVert^2 = \lVert \mathbf{y} \rVert^2 - \lVert Q^{\mathsf T}\mathbf{y} \rVert^2 . $$ {#eq:pca-distance}
矩阵$X_cQQ^{\mathsf T}$的第$i$行是$(QQ^{\mathsf T}\mathbf{y}_i)^{\mathsf T}$。所以所有点的距离平方和是一个弗罗贝尼乌斯范数：
$$ \sum_{i=1}^{N} \operatorname{dist}(\mathbf{y}_i, V)^2 = \lVert X_c - X_cQQ^{\mathsf T} \rVert_F^2 . $$ {#eq:pca-distance-sum}

::: theorem thm:best-subspace (最优子空间)
设$X_c$是$N \times d$数据矩阵的中心化数据，主方向为$\mathbf{w}_1, \dots, \mathbf{w}_d$，方差为$\lambda_1 \ge \dots \ge \lambda_d$。设$1 \le k \le d$。在$\mathbb{R}^d$中所有$k$维子空间$V$里，$X_c$的各行到$V$的距离平方和在最小时的子空间是$V_k = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$。最小的距离平方和是
$$ (N - 1)(\lambda_{k+1} + \dots + \lambda_d) = \sigma_{k+1}^2 + \sigma_{k+2}^2 + \dots . $$ {#eq:pca-best-sum}
:::

::: proof
设$X_c = U\Sigma W^{\mathsf T}$如@thm:pca-svd所示，秩为$r$。对任意维度为$k$的$V$，矩阵$B = X_cQQ^{\mathsf T}$的秩至多为$k$，因为$QQ^{\mathsf T}$的秩为$k$。若$k < r$，则@thm:eckart-young的弗罗贝尼乌斯部分给出
$$ \lVert X_c - B \rVert_F^2 \ge \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
取$V = V_k$为$Q = W_k = [\mathbf{w}_1 \cdots \mathbf{w}_k]$。则由@thm:pca-svd的第3部分可知$X_cW_k = [\sigma_1\mathbf{u}_1 \cdots \sigma_k\mathbf{u}_k]$，所以$B = \sigma_1\mathbf{u}_1\mathbf{w}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{w}_k^{\mathsf T}$是$X_c$的截断奇异值分解，且达到该界。若$k \ge r$，此$B$就是$X_c$本身，其和为0，这是可能的最小值。由@eq:pca-distance-sum，平方距离之和为$\lVert X_c - B \rVert_F^2$；由@thm:pca-svd的第2部分，$\sigma_j^2 = (N - 1)\lambda_j$。
:::

::: lean thm:best-subspace
:::

这个证明展示了投影对数据做了什么。把每个中心化点替换成它在$V_k$上的投影，用其$k$个得分表示。结果得到矩阵$X_cW_kW_k^{\mathsf T}$，它是秩为$k$的$X_c$的最佳近似。它保留了方差$\lambda_1 + \dots + \lambda_k$，而根据@eq:pca-distance，其余方差恰好全部损失。距离小与保留的方差大，是同一目标的两个方面。

该定理针对的是过原点的子空间和中心化数据。一般位置的直线或平面是仿射子空间$\mathbf{c} + V$。下一个结果表明，最佳的那个经过均值，所以中心化不会丢失任何东西。

::: proposition prop:pca-through-mean (最佳平坦子空间经过均值)
设$V$是$\mathbb{R}^d$的子空间，设$\mathbf{c}$是一个点。点$\mathbf{x}_1, \dots, \mathbf{x}_N$到仿射子空间$\mathbf{c} + V$的平方距离之和，不小于它们到$\mathbf{m} + V$的平方距离之和；等号成立当且仅当$\mathbf{m}$位于$\mathbf{c} + V$中。
:::

::: proof
设$P$是到$V^{\perp}$的投影。点$\mathbf{x}$到$\mathbf{c} + V$的距离是$\lVert P(\mathbf{x} - \mathbf{c}) \rVert$。记$\mathbf{x}_i - \mathbf{c} = (\mathbf{x}_i - \mathbf{m}) + (\mathbf{m} - \mathbf{c})$。则
$$ \sum_i \lVert P(\mathbf{x}_i - \mathbf{c}) \rVert^2 = \sum_i \lVert P(\mathbf{x}_i - \mathbf{m}) \rVert^2 + 2\Bigl(P\sum_i (\mathbf{x}_i - \mathbf{m})\Bigr) \cdot P(\mathbf{m} - \mathbf{c}) + N\lVert P(\mathbf{m} - \mathbf{c}) \rVert^2 . $$
中间项为0，因为$\sum_i (\mathbf{x}_i - \mathbf{m}) = \mathbf{0}$。末项不小于0，并且只有当$\mathbf{m} - \mathbf{c}$位于$V$中，即$\mathbf{m}$位于$\mathbf{c} + V$中时，末项才为0。
:::

所以维度为$k$的最佳仿射子空间是$\mathbf{m} + V_k$。对于$k = 0$，它是单个点$\mathbf{m}$：均值是使平方和最小的点，正如@ex:lsq-mean在数值中所发现的那样。

## 最佳直线与回归直线

对这五个点，最佳直线是$\mathbf{m} + t\mathbf{w}_1$，即过$(4, 5)$、斜率为1的直线$y = x + 1$。由@eq:pca-best-sum，它到各点的平方距离之和为$(5 - 1)\lambda_2 = 4$。@ex:pca-five-directions证实了这一点：第二得分是$0, 0, 0, \sqrt2, -\sqrt2$，它们的平方和是4。

第11章的回归线是另一条直线。由@eq:lsq-regression-line，其斜率为$s_{12}/s_1^2 = 4/5 = 0.8$，它同样经过均值。它使竖直偏差的平方和最小：回归线的平方和为7.2，而主成分分析的最佳直线为8。每个竖直偏差是垂线距离的$\sqrt{1 + 0.8^2}$倍，所以到回归线的垂线距离平方和为$7.2/1.64 \approx 4.39$，大于4。每条直线在各自的衡量标准下更优。@fig:best-line同时画出了这两条直线，也画出了$x$对$y$的回归线，其斜率为$5/4$。

::: figure fig:best-line {fig=a1-best-line width=0.95}
(a) 五个点与主成分分析的最佳直线$y = x + 1$，以及垂线距离；垂线距离的平方和为4。(b) $y$对$x$的回归线$y = 0.8x + 1.8$，以及竖直偏差；竖直偏差的平方和为7.2。虚线是$x$对$y$的回归线，斜率为$1.25$。三条直线都经过均值$(4, 5)$，且主成分分析的那条直线位于两条回归线之间。
:::

在这两条直线之间做选择，其实是选择把误差放在哪里。回归假设$x$是精确已知的，误差在$y$中，正如@pit:lsq-vertical所提醒的。如果交换$x$和$y$的角色，就会得到另一条直线。主成分分析的直线同等看待两个坐标，交换它们时直线不变。当两个坐标的误差同样大，且任何一个坐标都不是另一个坐标的原因时，它是对的；当坐标的单位不可比时，它就是错的，因为改变单位会改变这条直线（@pit:pca-units）。@exr:pca-regression-slopes表明，主成分分析直线的斜率总是在两条回归线的斜率之间。

::: check chk:pca-best-subspace
1. 一个包含21个样本的数据集在$\mathbb{R}^3$中，其沿主方向的方差分别为6、2和0.5。求中心化点到最佳直线及最佳平面的平方距离之和。
2. 假设问题1中的第三个方差为0，而非0.5。证明：对最佳平面的投影就是中心化的点本身。
3. 对于五个点，求它们到过均值且方向为$(1, 0)$的直线的平方距离之和，并与4比较。
:::
