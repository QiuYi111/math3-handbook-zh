---
title: 主成分之外
---

本节展示该方法的三种用途和它的一项局限。双标图把样本行和变量画在同一幅图中。概率模型把主成分变成带有似然函数的统计模型。一个离群点展示了单独一个异常行能在多大程度上改变主成分。

## 双标图

设$Z$为本卷第一章中的标准化企鹅数据，是一个$342 \times 4$矩阵，其各列的均值为0，方差为1。设$Z = U \Sigma V^{\mathsf T}$为其薄奇异值分解，满足$\lambda_j = \sigma_j^2 / 341$。由@thm:eym-mirsky-approximation可知，秩为2的最佳近似为$U_2 \Sigma_2 V_2^{\mathsf T}$，我们将它分解为两个因子：
$$ Z \approx G H^{\mathsf T} , \qquad G = \sqrt{n - 1} \, U_2 , \qquad H = V_2 \Lambda_2^{1/2} , $$ {#eq:eym-biplot}
其中$\Lambda_2 = \operatorname{diag}(\lambda_1, \lambda_2)$。矩阵$G$的第$i$行是$g_i = (z_{i1} / \sqrt{\lambda_1}, z_{i2} / \sqrt{\lambda_2})$，即两个得分都缩放为方差1。矩阵$H$的第$j$行是$h_j = (\sqrt{\lambda_1} v_{j1}, \sqrt{\lambda_2} v_{j2})$，即缩放后的载荷。

**双标图**在同一平面上画出$n$个点$g_i$和$p$个箭头$h_j$。K. 加布里埃尔于1971年提出[@gabriel1971]。内积$g_i^{\mathsf T} h_j$近似表示变量$j$在第$i$行上的标准化值$z_{ij}$。由@eq:eym-reconstruction-error可知，整幅图的平方误差为
$$ \lVert Z - G H^{\mathsf T} \rVert_F^2 = (n - 1)(\lambda_3 + \lambda_4) = 161.54 , $$
它就是$\lVert Z \rVert_F^2 = 341 \cdot 4$的11.84%。

由于$Z^{\mathsf T} Z / (n - 1)$是相关矩阵$R$，因此有$H H^{\mathsf T} \approx R$。每个向量$h_j$的长度至多为1，而$h_j$包含变量$j$与两个得分的相关系数。在@fig:eym-penguins中，鳍肢长度和体重的箭头几乎重合。它们的内积为0.870，接近相关系数0.871。对于喙部，情况更差：内积为$-0.134$，而相关系数为$-0.235$，因为它们的变异大部分存在于被去掉的成分中。

::: figure fig:eym-penguins {fig=c5-eym-penguins width=0.85}
342只标准化企鹅的双标图：每只鸟位于$g_i$处，每种企鹅用一个标记，每个变量用一个箭头$h_j$表示。喙长、喙深、鳍肢长度和体重的载荷分别为$v_1 = (0.455, -0.400, 0.576, 0.548)$和$v_2 = (0.597, 0.798, 0.002, 0.084)$。箭头分别为$(0.755, 0.525)$、$(-0.664, 0.701)$、$(0.956, 0.002)$和$(0.910, 0.074)$。前两个成分包含88.16%的方差。
:::

第一个轴是体型：鳍肢、体重和喙长都指向右侧，大个头的巴布亚企鹅位于那里。第二个轴是喙：喙长和喙深都指向上方，喙长且喙深的帽带企鹅位于顶部。因此，第二个成分虽然被凯泽规则和平行分析舍去，却能区分一个物种。针对$k$的规则回答一个问题，而双标图可能回答另一个问题。

## 概率主成分

主成分由几何关系定义，而不是由某个模型定义。M. Tipping 和 C. Bishop 提出了一个模型，其最大似然估计就是奇异值分解 [@tipping1999]。

::: definition def:eym-ppca (概率主成分分析)
设 $1 \le q < p$。含 $q$ 个因子的**概率主成分分析**模型这样描述每一行：
$$ x = \mu + W y + \varepsilon , $$ {#eq:eym-ppca}
设$\mu \in \mathbb{R}^p$、$W \in \mathbb{R}^{p \times q}$、$y \sim N(0, I_q)$和$\varepsilon \sim N(0, \sigma^2 I_p)$，并且$\sigma^2 > 0$。
:::

::: lean def:eym-ppca
:::

名称常简称为概率主成分分析。在该模型下，$x$服从多元正态分布$N(\mu, C)$，其具有$C = W W^{\mathsf T} + \sigma^2 I_p$。其中$C$是行向量的协方差矩阵，如P2所述。向量$y$包含$q$个隐含因子，噪声$\varepsilon$在各个方向上具有相同的方差。将$W$替换为$W R$，对于正交矩阵$R$不会改变$C$，因此只能估计$W$的列空间。

::: theorem thm:eym-ppca (蒂平与毕晓普) {lean="none: Mathlib has no maximum likelihood theory for the normal model with the covariance W W^T + sigma^2 I"}
设$x_1, \dots, x_n$是来自模型@eq:eym-ppca的独立抽样。设$S_n = X_c^{\mathsf T} X_c / n$的特征值为$\lambda_1 \ge \dots \ge \lambda_p$，对应的标准正交特征向量为$v_1, \dots, v_p$，满足$\lambda_q > \lambda_{q+1}$和$\lambda_{q+1} + \dots + \lambda_p > 0$，因此有下面的$\hat \sigma^2 > 0$。那么$(\mu, W, \sigma^2)$的最大似然估计为
$$ \hat \mu = \bar x , \qquad \hat \sigma^2 = \frac{\lambda_{q+1} + \dots + \lambda_p}{p - q} , \qquad \hat W = V_q \bigl( \Lambda_q - \hat \sigma^2 I_q \bigr)^{1/2} R , $$ {#eq:eym-ppca-mle}
以$\Lambda_q = \operatorname{diag}(\lambda_1, \dots, \lambda_q)$及任意正交$R \in \mathbb{R}^{q \times q}$表示。每一个最大似然估计都具有这种形式。
:::

我们陈述该定理而不给出证明，且@exr:eym-ppca推导了它。该估计使用最大似然的除数$n$，因此其特征值是$(n - 1)/n$倍于$S$的特征值。噪声方差$\hat \sigma^2$是被丢弃方向中方差的平均值。矩阵$\hat W$的第$j$列是加载$v_j$乘以上述噪声之方差$\lambda_j - \hat \sigma^2$。对于标准化后的企鹅数据，满足$q = 2$，$\hat \sigma^2 = 0.2362$。

这个模型带来了统计学中的工具。可以用似然来比较$q$的两个不同取值。缺失数据可以用 EM 算法处理，因为该模型给出了在已知其余部分时缺失部分的分布。当$\sigma^2 \to 0$时，在给定$x$的条件下，$y$的均值趋于前$q$个得分，每个得分都除以$\sqrt{\lambda_j}$。

## 一个离群点

@thm:eym-mirsky-approximation 通过平方和，或通过奇异值的另一种范数来衡量误差。一个远离其他点的点具有较大的平方距离，因此会将成分拉向自身。@fig:eym-outlier 在模拟数据上展示了这一现象。

::: figure fig:eym-outlier {fig=c5-eym-outlier width=0.75}
五十个来自标准差为2和0.6、方向分别为30度和120度的正态分布的模拟点（灰色，种子值20260304），以及一个额外添加的点$(2, -12)$（强调）。50个点的首个主方向为32.8度（实线）。加入异常点后变为55.6度（虚线），偏移了22.8度。
:::

51 个点中只要有一个离群点，就把主方向转动了 22.8 度。第二个方差从 0.28 增大到 2.31，所以离群点还"造"出了第二个维度。单独一行数据想让主成分移动多远都可以，因此该方法的崩溃点是 $1/n$，它趋于 0。

有两类方法可以应对这个问题。第一类是鲁棒主成分分析。它用一个少量离群点难以影响的协方差估计来代替$S$，或者把数据矩阵分成一个低秩部分和一个含有严重误差的稀疏部分。这种分解用@cor:eym-nuclear的核范数作为秩的凸替代，本卷第 12 章对此有说明。第二类是独立成分分析，它要求的比"得分互不相关"更多。它寻找这样的方向：得分彼此独立，并且远离正态分布；它通常从白化后的主成分得分出发。

《机器学习中的数学》一卷(C12)把这些思想推得更远，例如用核函数代替@prop:eym-gram-trick中的内积。《拓扑数据分析》一卷(C30)又一次与经典多维标度法相遇：当数据画出来后，它的形状比它的坐标更重要。

::: check chk:eym-beyond
1. 在标准化数据的双标图中，为什么每支箭的长度$h_j$都不超过 1？
2. 在模型@eq:eym-ppca中，结合$p = 5$和$q = 2$，矩阵$S_n$的特征值为 6、3、1、1 和 1。求$\hat \sigma^2$以及矩阵$\hat W$各列的平方长度。
3. 为什么一个离群点移动主成分的幅度，会大于一个误差很小的行移动主成分的幅度？
:::
