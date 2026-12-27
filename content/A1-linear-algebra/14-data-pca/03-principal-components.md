---
title: 主成分
---

一个特征是$\mathbb{R}^d$中的一个方向，即单位矩阵的一列。任何单位向量$\mathbf{w}$都能给出一个新特征，它是旧特征的组合：样本$i$得到的数值是$(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$。这个数值是中心化点在$\mathbf{w}$方向上的投影的有符号长度。对于鸢尾数据，$\mathbf{w} = (0, 0, 1, 1)/\sqrt2$把花瓣长度和花瓣宽度合并成一个数，可以看作一种花瓣大小。

$N$个新数构成向量$X_c\mathbf{w}$。其各项之和为0，因为$\mathbf{1}^{\mathsf T}X_c\mathbf{w} = 0$。所以它们的平均值为0，且由@eq:pca-variance可知，其方差为
$$ \frac{\lVert X_c\mathbf{w} \rVert^2}{N - 1} = \mathbf{w}^{\mathsf T}S\mathbf{w} . $$ {#eq:pca-variance-direction}
这是证明@thm:covariance-psd中的数值。二次型$S$给出了数据沿每一个方向的方差。对于五个点和$\mathbf{w} = (\cos\theta, \sin\theta)$，
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = 5\cos^2\theta + 8\cos\theta\sin\theta + 5\sin^2\theta = 5 + 4\sin 2\theta . $$
它在$\theta = 45°$处最大，为9，在$\theta = 135°$处最小，为1。@fig:variance-direction绘制了它。

::: figure fig:variance-direction {fig=a1-variance-direction width=0.85}
（a）五个中心点，对于每个方向$\mathbf{w} = (\cos\theta, \sin\theta)$，有一个位于原点距离$\mathbf{w}^{\mathsf T}S\mathbf{w}/3$处、方向为$\pm\mathbf{w}$的点。该曲线形状像一颗花生。它在$(1, 1)$方向上最远，此时方差为9；在$(-1, 1)$方向上最近，此时方差为1。（b）方差$5 + 4\sin 2\theta$随$\theta$从$0°$到$180°$的变化情况。
:::

方差最大的方向就是各点差异最大的方向。要找它，就在单位向量上使$\mathbf{w}^{\mathsf T}S\mathbf{w}$最大。这就是第12章的瑞利问题，@thm:rayleigh给出了解法：最大值是$S$的最大特征值，在该特征值的特征向量处取得。其他特征向量则在附加约束条件下解决同样的问题。

::: theorem thm:pca-variance (沿某个方向的方差)
设$S$为数据矩阵的协方差矩阵，其特征值为$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_d \ge 0$，对应的标准正交特征向量为$\mathbf{w}_1, \dots, \mathbf{w}_d$。数据沿单位向量$\mathbf{w}$方向的方差为$\mathbf{w}^{\mathsf T}S\mathbf{w}$，且

1. 它在所有单位向量上的最大值是$\lambda_1$，在$\mathbf{w} = \mathbf{w}_1$处取得；
2. 对$k = 2, \dots, d$，在与$\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$都垂直的单位向量中，最大的值是$\lambda_k$，在$\mathbf{w} = \mathbf{w}_k$处取得。
:::

::: proof
第一句是@eq:pca-variance-direction。由@thm:covariance-psd和谱定理，特征值都是实数且至少为0，并且$S = W\Lambda W^{\mathsf T}$，其中$W = [\mathbf{w}_1 \cdots \mathbf{w}_d]$是正交矩阵。令$\mathbf{y} = W^{\mathsf T}\mathbf{w}$，则$y_j = \mathbf{w}_j \cdot \mathbf{w}$。由@cor:principal-axes，
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_1y_1^2 + \dots + \lambda_dy_d^2 , $$
并且$y_1^2 + \dots + y_d^2 = \lVert \mathbf{w} \rVert^2 = 1$，因为$W^{\mathsf T}$保持长度。如果$\mathbf{w}$与$\mathbf{w}_1, \dots, \mathbf{w}_{k-1}$都垂直，那么$y_1 = \dots = y_{k-1} = 0$，且
$$ \mathbf{w}^{\mathsf T}S\mathbf{w} = \lambda_ky_k^2 + \dots + \lambda_dy_d^2 \le \lambda_k(y_k^2 + \dots + y_d^2) = \lambda_k . $$
在$\mathbf{w} = \mathbf{w}_k$处，向量$\mathbf{y}$是$\mathbf{e}_k$，其值为$\lambda_k$。对于$k = 1$没有侧条件，这是第一部分。
:::

::: lean thm:pca-variance
:::

::: definition def:principal-direction (主方向)
设$S$为数据矩阵的协方差矩阵，其特征值为$\lambda_1 \ge \dots \ge \lambda_d$，对应的标准正交特征向量为$\mathbf{w}_1, \dots, \mathbf{w}_d$。向量$\mathbf{w}_k$是数据的第$k$个**主方向**，$\lambda_k$是沿该方向的方差。
:::

许多书把$\mathbf{w}_k$叫作第$k$主成分。另一些书把这个名称给了下一个定义中的新特征；因此我们不用这个名称。当特征值互不相同时，每个$\mathbf{w}_k$除符号外是唯一的。当两个特征值相等时，它们的特征空间中任意一组标准正交基都可以，方向不唯一。

::: definition def:principal-score (分数)
设$\mathbf{w}_1, \dots, \mathbf{w}_d$为数据矩阵$X$的主方向，其均值为$\mathbf{m}$。样本$i$在方向$k$上的**得分**为$z_{ik} = (\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}_k$。样本在方向$k$上的得分向量为$\mathbf{z}_k = X_c\mathbf{w}_k$，所有样本的得分矩阵为$Z = X_cW$。
:::

得分是中心点在标准正交基$\mathbf{w}_1, \dots, \mathbf{w}_d$中的坐标。因为$W$是正交矩阵，所以$X_c = ZW^{\mathsf T}$，并且每个中心点都是$\mathbf{x}_i - \mathbf{m} = z_{i1}\mathbf{w}_1 + \dots + z_{id}\mathbf{w}_d$。新坐标轴还有一个性质：不同轴上的得分协方差为 0。事实上，各得分的列之和为 0，它们的协方差矩阵是
$$ \frac{1}{N - 1}Z^{\mathsf T}Z = W^{\mathsf T}\Bigl(\frac{1}{N - 1}X_c^{\mathsf T}X_c\Bigr)W = W^{\mathsf T}SW = \Lambda . $$ {#eq:pca-scores-uncorrelated}
在旧坐标轴中，特征有重叠：一朵花的花瓣长度和萼片长度有一部分信息是相同的。在新坐标轴中，没有一个得分包含另一个得分的线性部分。@exr:pca-uncorrelated表明，当特征值互不相同时，只有主方向具有这一性质。

::: example ex:pca-five-directions
对于五个点，$S = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$的特征值是 9 和 1，对应的特征向量是$\mathbf{w}_1 = (1, 1)/\sqrt2$和$\mathbf{w}_2 = (-1, 1)/\sqrt2$。$X_c$的各行是$(-3, -3)$、$(-1, -1)$、$(0, 0)$、$(1, 3)$、$(3, 1)$，所以
$$ \mathbf{z}_1 = \tfrac{1}{\sqrt2}(-6, -2, 0, 4, 4), \qquad \mathbf{z}_2 = \tfrac{1}{\sqrt2}(0, 0, 0, 2, -2) . $$
验证：$\lVert \mathbf{z}_1 \rVert^2/4 = 72/8 = 9$和$\lVert \mathbf{z}_2 \rVert^2/4 = 8/8 = 1$分别等于两个特征值，并且$\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$。
:::

@fig:projection-scores用线段长度表示得分。得分$z_{i1}$是从均值到点$i$向$\mathbf{w}_1$所在直线所作垂线的垂足的有符号距离。第二个得分$z_{i2}$是该垂线的长度，带符号。根据勾股定理，$z_{i1}^2 + z_{i2}^2 = \lVert \mathbf{x}_i - \mathbf{m} \rVert^2$。这种分解在@sec:best-subspace中会再次出现。

::: figure fig:projection-scores {fig=a1-projection-scores width=0.7}
五个中心点和$\mathbf{w}_1 = (1, 1)/\sqrt2$所在的直线。每个点都与它在直线上的投影相连。这些投影对应第一得分$-3\sqrt2$、$-\sqrt2$、$0$、$2\sqrt2$、$2\sqrt2$，连接线段的长度是第二得分$0$、$0$、$0$、$\sqrt2$、$\sqrt2$的绝对值。
:::

## 每个方向解释了多少

因为$W$是正交矩阵，所以$\operatorname{tr}\Lambda = \operatorname{tr}(W^{\mathsf T}SW) = \operatorname{tr} S$（@exr:pca-trace）。因此，特征值之和等于总方差：新坐标轴共同分享同一个总方差，各自分到的部分依次递减。

::: definition def:explained-variance (方差解释率)
设$\lambda_1 \ge \dots \ge \lambda_d$是协方差矩阵$S$的特征值，其中$\operatorname{tr} S > 0$。方向$k$的**解释方差**为$\lambda_k$，它占总方差的比例为$\lambda_k/(\lambda_1 + \dots + \lambda_d)$。前$k$个方向解释的比例为$(\lambda_1 + \dots + \lambda_k)/\operatorname{tr} S$。
:::

对于这五个点，第一个方向解释了总方差的$9/10 = 90\%$。如果把每个点换成它在$\mathbf{w}_1$所在直线上的投影，每个点原来的两个数就变成一个数，同时保留了 90% 的方差。高维数据常常也是这样：少数几个方向解释了大部分方差，这些方向上的得分就是每个样本的简短概括。一种常见规则是保留最小的$k$，使其比例达到设定水平，例如 90% 或 95%。另一种规则是把各方差的比例对$k$作图，在曲线变平处停止。@sec:iris中两种规则都适用。

::: pitfall pit:pca-sign
程序可能返回$-\mathbf{w}_k$而不是$\mathbf{w}_k$，这时方向$k$上的所有得分都改变符号。两个答案都是正确的。如果要比较两个程序的输出，或比较同一个程序在两个数据版本上的输出，就要先定好符号规则。本章的 Go 程序包让每个$\mathbf{w}_k$中最大的分量为正。
:::

::: check chk:pca-principal
1. 协方差矩阵是$\begin{bmatrix} 3 & 0 \\ 0 & 7 \end{bmatrix}$。求主方向、沿各主方向的方差，以及第一个方向解释的比例。
2. 对于五个点，求沿$\mathbf{w} = (1, 0)$和沿$\mathbf{w} = (3, 4)/5$的方差，并与 9 比较。
3. 一个大小为$3 \times 3$的协方差矩阵的特征值为 5、3 和 2。前两个方向解释了多大比例？
:::
