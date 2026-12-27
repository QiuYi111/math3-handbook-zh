---
title: 岭回归
---

岭回归在系数的平方长度上加入一个惩罚项。本节回顾P2中的相关内容，测量它沿主方向的收缩效果，并计算它的有效参数个数。

## 估计量

设$\lambda > 0$。@def:ols-ridge的岭估计量是$\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$的唯一最小化点。
$$ \hat\beta_\lambda = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y . $$ {#eq:rgl-ridge}
矩阵$X^{\mathsf T} X + \lambda I$是正定的，所以对每个$X$都有逆矩阵。我们惩罚的是标准化系数，截距$\bar y$不参与惩罚，正如@pit:ols-ridge-scale所建议的。C3中同一问题称为Tikhonov正则化，其惩罚项是$\lambda^2 \lVert x \rVert^2$，所以本章的权重$\lambda$是@thm:svdc-filter的$\lambda^2$。

拟合值为$X \hat\beta_\lambda = H_\lambda y$，其中用到岭回归的帽子矩阵
$$ H_\lambda = X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} . $$ {#eq:rgl-hat}
在$\lambda = 0$处，是最小二乘法的帽子矩阵，即正交投影到$X$的列空间上。

## 沿主方向的收缩

设$X = U D V^{\mathsf T}$是一个薄奇异值分解，其中奇异值为$d_1 \ge \dots \ge d_p > 0$，$u_j$是$U$的列，$v_j$是$V$的列。$X$的列均值为0，所以$v_j$是训练酒样的主方向，而$X v_j = d_j u_j$是它们的主得分（@def:eym-scores）。由@prop:ols-ridge-svd得
$$ X \hat\beta_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \, u_j u_j^{\mathsf T} y . $$ {#eq:rgl-ridge-svd}
最小二乘法沿着每个主得分保留$y$的整个分量$u_j u_j^{\mathsf T} y$。岭回归把它乘以收缩因子$d_j^2 / (d_j^2 + \lambda)$。当$d_j^2$相对于$\lambda$较大时，该因子接近1；较小时接近0。

对葡萄酒数据，$d_1^2 = 3707$，$d_{11}^2 = 71.9$，所以$X$的条件数是7.18。@fig:rgl-shrink画出了三个权重下的因子。在$\lambda = 224$处，即@sec:rgl-choose选出的权重，该因子从第一个方向的0.943降到最后一个方向的0.243。

::: figure fig:rgl-shrink {fig=c5-rgl-shrink width=0.8}
岭回归在训练葡萄酒数据上的收缩因子 $d_j^2/(d_j^2 + \lambda)$，沿主方向 $j = 1, \dots, 11$，对应 $\lambda = 100$、224 和 1000。
:::

主得分$j$的方差为$d_j^2/n$，所以最后几个方向是酒样差异最小的方向。在这些方向上，数据对$y$提供的信息最少，最小二乘拟合的噪声最大。岭回归对这些方向最不信任。

## 有效自由度

最小二乘法有$p$个线性无关的列，拟合$p$个参数，其帽子矩阵的迹为$p$。岭回归拟合同样的$p$个系数，但惩罚项使它们受到约束。迹则统计它实际上拟合了多少个参数。

::: definition def:rgl-effective-df (有效自由度)
带回溯权$\lambda \ge 0$的岭回归，其**有效自由度**为$\operatorname{df}(\lambda) = \operatorname{tr} H_\lambda$。
:::

::: lean def:rgl-effective-df
:::

::: theorem thm:rgl-effective-df (岭回归的自由度)
设$X$的秩为$p$。则
$$ \operatorname{df}(\lambda) = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} . $$ {#eq:rgl-df}
所以$\operatorname{df}(0) = p$，函数$\operatorname{df}$在$[0, \infty)$上严格递减，且当$\lambda \to \infty$时$\operatorname{df}(\lambda) \to 0$。
:::

::: proof
由$X = UDV^{\mathsf T}$和$V^{\mathsf T} V = V V^{\mathsf T} = I$得$X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$。其逆为$V (D^2 + \lambda I)^{-1} V^{\mathsf T}$，所以
$$ H_\lambda = U D V^{\mathsf T} V (D^2 + \lambda I)^{-1} V^{\mathsf T} V D U^{\mathsf T} = U \operatorname{diag}\Big( \frac{d_j^2}{d_j^2 + \lambda} \Big) U^{\mathsf T} . $$
迹满足 $\operatorname{tr}(AB) = \operatorname{tr}(BA)$，且 $U^{\mathsf T} U = I$。因此 $\operatorname{tr} H_\lambda$是对角矩阵的迹，即 @eq:rgl-df。每一项在 $\lambda = 0$处为1，因为 $d_j > 0$。每一项关于 $\lambda$严格递减，并趋于0，总和也趋于0。
:::

::: lean thm:rgl-effective-df
:::

所以权重$\lambda$把模型从有$p$个参数的最小二乘法移到参数为零的常数预测$\bar y$。@fig:rgl-ridge-path画的是岭系数相对于$\operatorname{df}(\lambda)$的图，而不是相对于$\lambda$的图。这个尺度不依赖$\lambda$的单位。对葡萄酒数据，$\operatorname{df}(100) = 9.24$，$\operatorname{df}(224) = 8.07$，$\operatorname{df}(1000) = 4.99$。

::: figure fig:rgl-ridge-path {fig=c5-rgl-ridge-path width=0.85}
训练酒样的岭回归系数随有效自由度的变化。右端是最小二乘法，左端是$b = 0$。有五项测量用颜色标出：酒精度、挥发性酸度、硫酸盐、密度和固定酸度。虚线标出$\lambda = 224$。
:::

并非每个系数都趋向0。在$\lambda = 224$处，酒精度从0.317降到0.247，但密度从$-0.011$变到$-0.058$，固定酸度从0.026升到0.049。岭回归沿着主方向收缩拟合，而每个系数是所有这些方向上分量的总和。相关列的系数往往相近。

## 偏差、方差和先验

收缩带来偏差，却换来更小的方差。由@thm:ols-ridge-mse可知，对任意真实的$\beta$，某些$\lambda > 0$的总均方误差小于最小二乘法。最优权重取决于$\beta$和$\sigma^2$，而它们是我们不知道的。

另有两种解读有助于理解这个估计量。第一种把惩罚项换成球，第二种把惩罚项换成先验分布。

::: proposition prop:rgl-ridge-prior (岭回归的两种解读) {lean="none: this library has only the reading with a ball, not the one with a normal prior"}
设 $\lambda > 0$。

1. 设$t = \lVert \hat\beta_\lambda \rVert$。则$\hat\beta_\lambda$在球域$\lVert b \rVert \le t$上使$\lVert y - Xb \rVert^2$最小。
2. 设$y = X\beta + \varepsilon$，其中$\varepsilon \sim N(0, \sigma^2 I)$，并给$\beta$赋先验$N(0, \tau^2 I)$。则$\beta$的后验是正态分布，其均值和众数都是$\hat\beta_\lambda$，其中$\lambda = \sigma^2 / \tau^2$。
:::

::: proof
1. 设 $\lVert b \rVert \le t$，且假设 $\lVert y - Xb \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2$。则
$$ \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2 + \lambda t^2 , $$
而右边是$\hat\beta_\lambda$处的惩罚目标函数。这与$\hat\beta_\lambda$的最小性矛盾。

2. 后验密度与似然函数和先验密度的乘积成正比。取对数后，只差一个常数项，得到
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{2\tau^2} \lVert b \rVert^2 = -\frac{1}{2\sigma^2} \Big( \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 \Big) . $$
展开括号：得到$b^{\mathsf T} (X^{\mathsf T} X + \lambda I) b - 2 b^{\mathsf T} X^{\mathsf T} y + \lVert y \rVert^2$。用$M = X^{\mathsf T} X + \lambda I$配方。括号内等于$(b - \hat\beta_\lambda)^{\mathsf T} M (b - \hat\beta_\lambda)$加上一个不含$b$的项。所以后验是$N(\hat\beta_\lambda, \sigma^2 M^{-1})$。正态密度在均值处取最大值。
:::

较大的先验方差$\tau^2$表示对系数为小值的信念较弱，并给出较小的$\lambda$。@exr:rgl-prior-lasso找到了产生lasso的先验。

## 计算路径

一次奇异值分解可同时得到所有权重的估计值，由@prop:ols-ridge-svd给出。

::: algorithm alg:rgl-ridge (通过奇异值分解求解岭路径)
标准$n \times p$矩阵$X$的秩为$p$，中心化响应$y$，以及权重$\lambda_1, \dots, \lambda_m \ge 0$。
1. 计算薄的奇异值分解 $X = U D V^{\mathsf T}$（@thm:svd）
2. $c \leftarrow U^{\mathsf T} y$
3. 对于$k = 1, \dots, m$：
4. | $\hat\beta_{\lambda_k} \leftarrow V w$ 与 $w_j = d_j c_j / (d_j^2 + \lambda_k)$
5. | $\operatorname{df}(\lambda_k) \leftarrow \sum_j d_j^2 / (d_j^2 + \lambda_k)$
6. 返回系数和自由度
:::

奇异值分解需要$O(np^2)$次运算，每个权重则需要$O(p^2)$次运算。类型`Ridge`的`examples/C5/shrink/ridge.go`存储$D$、$V$和$c$，其方法`Coef`、`Shrink`和`DF`分别返回系数、因子和自由度。

::: check chk:rgl-ridge
1. 当 $X^{\mathsf T} X = n I$ 时，$H_\lambda$ 和 $\operatorname{df}(\lambda)$ 是什么？
2. 在葡萄酒数据上，岭回归以$\lambda = 224$对哪个主要方向的收缩最为显著？收缩因子是多少？
3. 在阅读作为后验的情况下，当噪声方差$\sigma^2$加倍时，$\lambda$会发生什么变化？
:::
