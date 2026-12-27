---
title: 科克伦定理
---

标准正态向量的总平方和$\lVert\mathbf{Z}\rVert^2 = \mathbf{Z}^{\mathsf T}I\mathbf{Z}$常被分解成若干部分，每部分对应数据中的一个变异来源。**科克伦定理**给出了一种靠数秩来判断的方法：如果各部分的秩之和等于$n$，则这些部分相互独立，且都服从卡方分布。不需要检查任何矩阵乘积。

## 定理

::: theorem thm:nlm-cochran (科克伦定理)
设$\mathbf{Z}$是$\mathbb{R}^n$中的标准正态向量，$A_1, \dots, A_k$是对称的$n \times n$矩阵，满足
$$ A_1 + A_2 + \dots + A_k = I_n , \qquad r_i = \operatorname{rank} A_i . $$
如果 $r_1 + r_2 + \dots + r_k = n$，那么：

1. 每个$A_i$满足$A_i^2 = A_i$，且对$i \ne j$有$A_iA_j = 0$；
2. 二次型$Q_i = \mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$相互独立，且$Q_i \sim \chi^2(r_i)$。

反之，若每一个$A_i$满足$A_i^2 = A_i$，则$r_1 + \dots + r_k = n$。
:::

::: proof
设$L_i$为$A_i$的列空间，它是维度为$r_i$的子空间。对任意$\mathbf{x} \in \mathbb{R}^n$，
$$ \mathbf{x} = I_n\mathbf{x} = A_1\mathbf{x} + \dots + A_k\mathbf{x} , \qquad A_i\mathbf{x} \in L_i , $$ {#eq:nlm-cochran-split}
所以$\mathbb{R}^n = L_1 + \dots + L_k$。各子空间的维数之和为$n = \dim\mathbb{R}^n$，因此由@thm:inv-direct-sum-many可知这是直和：每个向量恰有一种分解$\mathbf{x} = \mathbf{x}_1 + \dots + \mathbf{x}_k$，其中$\mathbf{x}_i \in L_i$。

固定$j$和向量$\mathbf{x} \in L_j$。$\mathbf{x}$的一种分解是第$j$个分量为$\mathbf{x}$，其余分量为$\mathbf{0}$。另一种分解是@eq:nlm-cochran-split。由唯一性，对$i \ne j$有$A_j\mathbf{x} = \mathbf{x}$和$A_i\mathbf{x} = \mathbf{0}$。现在取任意向量$\mathbf{y}$，将其用于$\mathbf{x} = A_j\mathbf{y} \in L_j$，得到$A_jA_j\mathbf{y} = A_j\mathbf{y}$和$A_iA_j\mathbf{y} = \mathbf{0}$。这对每个$\mathbf{y}$都成立，从而证明了第 1 部分。

由第 1 部分，每个$A_i$都是满足$A_i^2 = A_i$的对称矩阵，因此由@thm:nlm-idempotent-chi-squared得$Q_i \sim \chi^2(r_i)$。它也是到$L_i$上的投影矩阵（@prop:orth-projection-matrix），并且如同@prop:nlm-craig的证明中那样，$A_iA_j = 0$使$L_j$与$L_i$正交。于是由@cor:sdist-independent-projections，向量$A_1\mathbf{Z}, \dots, A_k\mathbf{Z}$相互独立，其平方长度$Q_i = \lVert A_i\mathbf{Z}\rVert^2$也相互独立。这证明了第 2 部分。

对于逆命题，投影矩阵的秩等于其迹（@thm:sdist-projection-chi-squared）。所以 $\sum_i r_i = \sum_i \operatorname{tr}A_i = \operatorname{tr}I_n = n$。
:::

::: lean thm:nlm-cochran
:::

证明直到最后一步才用到线性代数以外的知识。秩的可加性迫使各部分落在互相正交的子空间中，然后正态分布又使这些正交的部分相互独立。@fig:nlm-cochran画出了这种分解。

::: figure fig:nlm-cochran {fig=p2-nlm-cochran width=1}
单向分组设计的科克伦分解：共$k = 3$组，每组 4 个观测，因此$n = 12$。空间$\mathbb{R}^{12}$是以下三个子空间的正交直和：$\mathbf{1}$方向的直线（维数为 1）、与$\mathbf{1}$正交的组效应空间（维数为 2），以及组内偏差空间（维数为 9）。数据向量的平方长度也以同样方式分解为三个相互独立的平方和。
:::

## 秩的条件

$\sum_i r_i = n$的条件不能删除。取$k = 2$和$A_1 = A_2 = \frac12 I_n$。两个矩阵相加等于$I_n$，但每个矩阵的秩都是$n$，所以秩之和是$2n$。形式$Q_1 = Q_2 = \frac12\lVert\mathbf{Z}\rVert^2$相等，因此不独立；所以$\frac12\chi^2(n)$不服从卡方分布。

凡是相加得到$I_n$的对称矩阵，它们的秩之和总至少为$n$，因为列空间必须张成$\mathbb{R}^n$。定理说明，总和达到最小可能值时，结构也必然最好。

## 非中心形式

大多数应用中的数据是$\mathbf{Y} \sim \mathcal{N}_n(\boldsymbol{\mu}, \sigma^2 I_n)$，而非标准正态向量。令$\mathbf{Y} = \boldsymbol{\mu} + \sigma\mathbf{Z}$。在@thm:nlm-cochran的条件下，向量$A_i\mathbf{Y} = A_i\boldsymbol{\mu} + \sigma A_i\mathbf{Z}$仍然相互独立，因为它们是独立向量$A_i\mathbf{Z}$的函数。由@prop:nlm-noncentral-mean的第4部分，
$$ \frac{\mathbf{Y}^{\mathsf T}A_i\mathbf{Y}}{\sigma^2} \sim \chi^2\Big(r_i, \frac{\boldsymbol{\mu}^{\mathsf T}A_i\boldsymbol{\mu}}{\sigma^2}\Big) , \qquad i = 1, \dots, k , $$ {#eq:nlm-cochran-noncentral}
且这些形式相互独立。一个位置是中心的，当且仅当$A_i\boldsymbol{\mu} = \mathbf{0}$，即均值在$L_i$上没有分量。

## 两个拆分

对于两个嵌套的线性模型，其列空间为$L_0 \subset L$，维数为$p_0 < p$，设$P_0$和$H$为帽子矩阵。则
$$ I_n = P_0 + (H - P_0) + (I_n - H) , $$ {#eq:nlm-three-pieces}
其秩为$p_0$、$p - p_0$和$n - p$，三者之和为$n$。中间矩阵投影到$L$中与$L_0$正交的部分，而$\mathbf{Y}^{\mathsf T}(H - P_0)\mathbf{Y} = \lVert\hat{\mathbf{y}} - \hat{\mathbf{y}}_0\rVert^2$是三角形@fig:nlm-opening的一条直角边。@sec:nlm-f-test用这一拆分构造了$F$检验。

::: example ex:nlm-one-way-cochran (单因素布局)
取$k$组，每组$n_i$个观测值，$n = \sum_i n_i$，且$Y_{ij} = \mu_i + \varepsilon_{ij}$，误差相互独立，服从$\mathcal{N}(0, \sigma^2)$。设$L_0$为$\mathbf{1}$张成的直线，$L$为$k$个组指示量张成的空间。则@eq:nlm-three-pieces是分解
$$ \sum_{i,j} Y_{ij}^2 = n\bar{Y}^2 + \sum_i n_i(\bar{Y}_i - \bar{Y})^2 + \sum_{i,j}(Y_{ij} - \bar{Y}_i)^2 , $$
其秩为$1$、$k - 1$和$n - k$。最后一块总是中心的：$\frac{1}{\sigma^2}\sum_{i,j}(Y_{ij} - \bar Y_i)^2 \sim \chi^2(n - k)$。当所有$\mu_i$都相等时，中间一块也是中心的。否则，由@eq:nlm-cochran-noncentral，它的非中心参数是$\frac{1}{\sigma^2}\sum_i n_i(\mu_i - \bar\mu)^2$，其中$\bar\mu = \frac1n\sum_i n_i\mu_i$。这两块各自除以秩后的比值，是单因素方差分析的$F$统计量，最后两块的分解就是@thm:anova-decomposition。第11章直接证明了它们的分布（@thm:anova-f-null）。
:::

威廉·科克伦于1934年发表了该定理，文章讨论正态变量中二次型的分布律及其在协方差分析中的应用[@cochran1934]。费舍尔在方差分析中用过这种拆分，他1925年的书中有两章讨论方差分析[@fisher1925]。科克伦给出了它们为什么成立的普遍原因。

::: check chk:nlm-cochran
1. $\mathbb{R}^{20}$的一个拆分有三个对称块，秩分别为1、4和15。当$\mathbf{Z}$是标准正态向量时，这三个二次型各服从什么分布？
2. 三个秩为2的对称矩阵能相加得到$I_5$吗？它们能满足定理的结论吗？
3. 在@ex:nlm-one-way-cochran中，有$k = 4$组，每组6个观测，给出三个秩。
:::
