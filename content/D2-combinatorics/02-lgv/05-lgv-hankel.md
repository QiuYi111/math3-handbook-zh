---
title: 汉克尔行列式
---

到此为止的矩阵，元素都是二项式系数。本节取一个数列，把它排成沿反对角线恒定的矩阵，再用路径计算行列式。对@def:catalan-number中的卡特兰数，这些行列式都等于 1。

## 一个序列的汉克尔矩阵

::: definition def:lgv-hankel-determinant (汉克尔行列式)
设$\mu_0, \mu_1, \mu_2, \dots$是数列，且$n \ge 1$、$s \ge 0$。阶为$n$、移位为$s$的汉克尔矩阵是$n \times n$矩阵$(\mu_{i+j+s})_{i,j=0}^{n-1}$。它的行列式是该数列的一个**汉克尔行列式**。移位为 0 时，记作$H_n = \det(\mu_{i+j})_{i,j=0}^{n-1}$。
:::

::: lean def:lgv-hankel-determinant
:::

我们在这里从 0 开始编号行和列，因此角落处的元素是 $\mu_0$。对于卡塔兰数 $1, 1, 2, 5, 14, 42, \dots$，移位为 0 的前三个汉克尔行列式为
$$ \det(1) = 1 , \qquad \det \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} = 1 , \qquad \det \begin{pmatrix} 1 & 1 & 2 \\ 1 & 2 & 5 \\ 2 & 5 & 14 \end{pmatrix} = 1 . $$

## 卡特兰数

取图@def:invol-dyck-path：顶点为$(x, y)$，其中$y \ge 0$、$x + y$为偶数；步为$U = (1, 1)$和$D = (1, -1)$。每一步都使$x$增加 1，所以该图无环。对$i, j = 0, \dots, n - 1$令$A_i = (-2i, 0)$，$B_j = (2j, 0)$。从$A_i$到$B_j$的路径是半长为$i + j$、向左平移$2i$的 Dyck 路径。因此由@prop:gf-dyck-count，共有$C_{i+j}$条这样的路径，路径矩阵是卡特兰数的汉克尔矩阵。

::: theorem thm:lgv-catalan-hankel (卡塔兰数的汉克尔行列式) {lean="none: this library has only the cases n = 1, 2, 3, not a general n"}
对所有 $n \ge 1$，
$$ \det(C_{i+j})_{i,j=0}^{n-1} = 1 \qquad \text{and} \qquad \det(C_{i+j+1})_{i,j=0}^{n-1} = 1 . $$
:::

::: proof
我们用上面的图和@thm:lgv-lemma证明第一个等式，第二个等式是@exr:lgv-hankel-shifted的习题。设$(\sigma, \mathbf{P})$是一族互不相交的路径。每条路径$P_i$从$x = -2i \le 0$到$x = 2\sigma(i) \ge 0$，所以在直线$x = 0$上恰有一个点。称这个点的高度为$y_i$。这个高度是偶数，因为$x + y$是偶数。一条从$A_i$出发、上升$2i$步的路径，最高只能到达$2i$；同样，它必须在$2\sigma(i)$步内下降到$B_{\sigma(i)}$。所以$y_i \le 2 \min(i, \sigma(i))$。

路径互不相交，所以$n$条路径的高度$y_0, \dots, y_{n-1}$是$\{0, 2, \dots, 2n - 2\}$中的互不相同的偶数。这样的偶数共有$n$个，因此每个恰好出现一次。只有满足$\min(i, \sigma(i)) = n - 1$的路径才能到达高度$2n - 2$，所以$\sigma(n - 1) = n - 1$且$y_{n-1} = 2n - 2$。接着，高度$2n - 4$需要满足$\min(i, \sigma(i)) \ge n - 2$且$i \ne n - 1$，所以$\sigma(n - 2) = n - 2$且$y_{n-2} = 2n - 4$。按这种方式一直向下推导，得到对所有的$i$都有$\sigma = \mathrm{id}$且$y_i = 2i$。

从$(-2i, 0)$到$(0, 2i)$、长度为$2i$的路径只能使用步骤$U$；从$(0, 2i)$到$(2i, 0)$的路径只能使用步骤$D$。所以$P_i$是帐篷$U^{2i} D^{2i}$。这些帐篷互不相交，因为$P_i$在直线$x$上的高度为$2i - \lvert x \rvert$。因此，恰有一个不相交族，其符号为$+1$、权重为1，行列式为1。
:::

@fig:lgv-hankel-dyck展示了$n = 4$的帐篷族。这里的步骤不是E和N，所以@lem:lgv-crossing不适用。直线$x = 0$上高度的计数取而代之：它一步就同时给出$\sigma = \mathrm{id}$和这个族。

::: figure fig:lgv-hankel-dyck {fig=d2-lgv-hankel-dyck width=1.0}
$\det(C_{i+j})_{i,j=0}^{3}$的唯一不相交族。路径$P_i$是从$A_i = (-2i, 0)$到$B_i = (2i, 0)$的帐篷，按$i$着色；$P_0$是原点处的单个点。在直线$x = 0$上，这些帐篷的高度为0、2、4和6。
:::

平移为2时，答案不是1：测试`TestHankel`对$n \le 10$得到$\det(C_{i+j+2})_{i,j=0}^{n-1} = n + 1$。

## Motzkin路径与权重

长度为$m$的[Motzkin路径]{.idx}使用步骤$U$、$D$和水平步$H = (1, 0)$，从$(0, 0)$走到$(m, 0)$，且始终不低于横轴。Motzkin数$M_m$计数这些路径：$1, 1, 2, 4, 9, 21, 51, \dots$令$A_i = (-i, 0)$，$B_j = (j, 0)$。对@thm:lgv-catalan-hankel的证明对直线$x = 0$上的高度$y_i \le \min(i, \sigma(i))$同样成立，并给出$\det(M_{i+j})_{i,j=0}^{n-1} = 1$。唯一的不相交族仍是由帐篷$U^i D^i$构成的族。平移为1时情况不同，由@exr:lgv-motzkin-hankel计算。

现在，每个终点高度为$k - 1$的步骤$D$带权重$\lambda_k$，每个高度为$k$的步骤$H$带权重$b_k$。令$\mu_m$为长度$m$的Motzkin路径的权重之和。唯一的不相交族仍是同一族帐篷，其中帐篷$P_i$的步骤$D$的终点高度为$i - 1, \dots, 0$。所以
$$ \det(\mu_{i+j})_{i,j=0}^{n-1} = \prod_{i=1}^{n-1} \lambda_1 \lambda_2 \cdots \lambda_i = \lambda_1^{n-1} \lambda_2^{n-2} \cdots \lambda_{n-1} . $$ {#eq:lgv-weighted-hankel}
权重$b_k$不会出现。Viennot [@viennot1985] 用这些加权路径建立了正交多项式的组合理论。在这个理论中，$\mu_m$是某个测度的矩，$\lambda_k$和$b_k$则是相应多项式的三项递推式中的系数。

## 行列式能确定什么

汉克尔行列式是序列各项的多项式，末项以简单的方式出现。在$H_n$中，项$\mu_{2n-2}$只出现在位置$(n - 1, n - 1)$的角上元素中。沿最后一行展开，得$H_n = H_{n-1} \mu_{2n-2} + R$，其中$R$只依赖于$\mu_0, \dots, \mu_{2n-3}$。平移为1时也有同样的结论，只是角上元素换成了$\mu_{2n-1}$。

所以，如果平移0和1的所有汉克尔行列式都不为零，它们就能逐项确定这个序列。卡塔兰数的这些行列式全为1，而且卡塔兰数是唯一具有这一性质的序列。例如，$\mu_0 = H_1 = 1$且$\mu_1 = 1$，再由$\mu_0 \mu_2 - \mu_1^2 = 1$得$\mu_2 = 2$，由$\mu_1 \mu_3 - \mu_2^2 = 1$得$\mu_3 = 5$。

::: check chk:lgv-hankel
1. 从矩阵计算$\det(C_{i+j+1})_{i,j=0}^{1}$和$\det(C_{i+j+2})_{i,j=0}^{1}$。
2. 用Motzkin数$1, 1, 2, 4, 9$计算$\det(M_{i+j})_{i,j=0}^{2}$。
:::
