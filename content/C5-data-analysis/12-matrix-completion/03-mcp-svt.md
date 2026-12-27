---
title: 对奇异值进行阈值处理
---

软阈值$S_\lambda$是@def:prox-soft-thresholding的邻近算子，也就是$\lambda$乘以1-范数的邻近算子。核范数是奇异值的1-范数，它的邻近算子对奇异值做软阈值。我们把$\mathbb{R}^{m \times n}$和$\mathbb{R}^{mn}$等同起来，于是 Frobenius 范数就是欧几里得范数，而@def:prox-operator的邻近算子也可以作用于矩阵。

## 算子

::: definition def:mcp-svt (奇异值阈值化)
设$A = U \operatorname{diag}(\sigma_1, \dots, \sigma_\nu) V^{\mathsf T}$为一个奇异值分解，且$\lambda \ge 0$。$A$在$\lambda$处的**奇异值阈值化**，或称**SVT**，是
$$ \mathcal{D}_\lambda(A) = U \operatorname{diag}\big( S_\lambda(\sigma_1), \dots, S_\lambda(\sigma_\nu) \big) V^{\mathsf T} , \qquad S_\lambda(\sigma) = \max(\sigma - \lambda, 0) . $$
:::

::: lean def:mcp-svt
:::

若$\sigma_i = \sigma_{i+1}$，则奇异值分解不唯一，但每个值都减去相同的量，因此$\mathcal{D}_\lambda(A)$与选择无关。它的秩是大于$\lambda$的$\sigma_i$的个数，并且当$\lambda \ge \lVert A \rVert_2$时，$\mathcal{D}_\lambda(A) = 0$。

::: theorem thm:mcp-svt (核范数的邻近算子) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no singular value thresholding and no nuclear norm"}
设$A \in \mathbb{R}^{m \times n}$和$\lambda > 0$。则$\mathcal{D}_\lambda(A)$是下列式子的唯一最小化点：
$$ \tfrac12 \lVert A - Z \rVert_F^2 + \lambda \lVert Z \rVert_* $$ {#eq:mcp-prox}
在$Z \in \mathbb{R}^{m \times n}$上取得。所以$\mathcal{D}_\lambda = \operatorname{prox}_{\lambda \lVert \cdot \rVert_*}$。
:::

::: proof
核范数是范数，因此是凸的、连续的，@prop:prox-well-defined保证极小化点存在。由@prop:prox-characterization可知，$Z$是极小化点，当且仅当$(A - Z) / \lambda \in \partial \lVert Z \rVert_*$。把$A$的奇异值分解拆分：满足$\sigma_i > \lambda$的项收集到$U_0 \Sigma_0 V_0^{\mathsf T}$中，其余项为$U_1 \Sigma_1 V_1^{\mathsf T}$。那么$Z = \mathcal{D}_\lambda(A) = U_0 (\Sigma_0 - \lambda I) V_0^{\mathsf T}$是$Z$的紧奇异值分解，并且
$$ A - Z = \lambda U_0 V_0^{\mathsf T} + U_1 \Sigma_1 V_1^{\mathsf T} = \lambda \big( U_0 V_0^{\mathsf T} + W \big) , \qquad W = \lambda^{-1} U_1 \Sigma_1 V_1^{\mathsf T} . $$
$U_0$的列与$U_1$的列正交，且$V_0$的列与$V_1$的列正交，因此$U_0^{\mathsf T} W = 0$和$W V_0 = 0$。$W$的奇异值是第二组的$\sigma_i / \lambda \le 1$，所以$\lVert W \rVert_2 \le 1$。由@thm:mcp-subdifferential得$(A - Z) / \lambda \in \partial \lVert Z \rVert_*$。
:::

::: algorithm alg:mcp-svt (奇异值阈值化)
输入：矩阵$A \in \mathbb{R}^{m \times n}$，其中$n \le m$，以及$\lambda \ge 0$。
1. 求$A^{\mathsf T} A$的特征值$\sigma_i^2$和正交归一化的特征向量$v_i$
2. 当$\sigma_i = 0$时，$w_i \leftarrow \max(\sigma_i - \lambda, 0) / \sigma_i$，否则$w_i \leftarrow 0$
3. 返回$Z = A \big( \sum_i w_i v_i v_i^{\mathsf T} \big)$，以及它的秩$\#\{ i : \sigma_i > \lambda \}$和$\lVert Z \rVert_* = \sum_i \max(\sigma_i - \lambda, 0)$
:::

由于$A v_i = \sigma_i u_i$，第3步得到$\sum_i (\sigma_i - \lambda)_+ u_i v_i^{\mathsf T}$。包`complete`中的函数`SVT`按该算法计算，使用第10章的对称特征求解器。对于数字数据，$n = 64$，所以即使$m = 1797$，特征值问题也不大。平方后的奇异值在舍入时会丢失那些小的$\sigma_i$，但反正它们会被设为零。

## 硬阈值化

硬阈值$H_\tau(A)$保留SVD中满足$\sigma_i > \tau$的项，舍弃其余项。它在约束条件中用秩代替核范数，求解：
$$ H_\tau(A) \in \operatorname*{arg\,min}_Z \ \tfrac12 \lVert A - Z \rVert_F^2 + \tfrac{\tau^2}{2} \operatorname{rank} Z . $$
在秩不超过$k$的$Z$中，最优解是$A_k$，其值为$\frac12 \sum_{j > k} \sigma_j^2 + \frac12 \tau^2 k$，由@thm:eym-mirsky-approximation保证。从$k$增加到$k + 1$时，值变化了$\frac12 (\tau^2 - \sigma_{k+1}^2)$；当且仅当$\sigma_{k+1} > \tau$时，该变化为负。因此最优的$k$是超过$\tau$的$\sigma_i$的个数。硬阈值处理保持大的奇异值不变，但当一个$\sigma_i$越过$\tau$时会跳跃。软阈值处理随$A$连续变化，并把每个保留下来的值缩小$\lambda$。

@fig:mcp-svt展示了@sec:mcp-opening在$f = \frac12$处的数字数据上的两种情况。该矩阵是中心化后的数字数据，隐藏的位置填零，而$\lambda = 105.90$是@sec:mcp-soft-impute路径上的第三个惩罚值。在64个奇异值中，从$\sigma_1 = 308.75$往下数，有33个超过$\lambda$。

::: figure fig:mcp-svt {fig=c5-mcp-svt width=0.9}
$f = \frac12$时中心化数字数据（隐藏项设为零）的奇异值（空心圆），及其在$\lambda = 105.90$时的硬阈值和软阈值（虚线）。
:::

::: check chk:mcp-svt
1. 求$\mathcal{D}_1(A)$和$H_1(A)$对$A = \operatorname{diag}(3, \frac12)$的值。
2. 当$\mathcal{D}_\lambda(A) = 0$时，$\lambda$是多少？
3. 为什么@thm:mcp-svt需要第二组@thm:mcp-subdifferential，而不只需第一组？
:::
