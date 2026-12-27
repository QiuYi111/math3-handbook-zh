---
title: 任何曲线都是可能的
---

@prop:gmr-finite指出，GMRES 的残差不会增加。下一个定理@greenbaum1996指出，这是对所有矩阵都成立的唯一规则：特征值不会对这条曲线施加进一步限制。

::: theorem thm:gmr-any-curve (格林鲍姆、普塔克与斯特拉科什)
设$f_0 \ge f_1 \ge \dots \ge f_{n - 1} > 0$，且$\lambda_1, \dots, \lambda_n$为非零实数。存在一个特征值为$\lambda_1, \dots, \lambda_n$的矩阵$A$和一个向量$b$，使得从$x_0 = 0$出发求解$A x = b$的 GMRES 对$k = 0, \dots, n - 1$满足$\lVert r_k \rVert = f_k$。
:::

::: proof
设$g \in \mathbb{R}^n$的元素为$g_j = (f_{j - 1}^2 - f_j^2)^{1/2}$，对应$j < n$和$g_n = f_{n - 1}$。则$\sum_{j > k} g_j^2 = f_k^2$。设$w_1, \dots, w_n$为正交矩阵$W$的列向量，并定义$b = W g$。

首先说明我们需要什么。假设$A$可逆，且对$j = 1, \dots, n - 1$有$A^j b = w_j$。那么$A \mathcal{K}_k(A, b)$由$k < n$中的$w_1, \dots, w_k$张成。当$A x$是$b$在该张成空间上的正交投影时，残差$b - A x$（其中$x \in \mathcal{K}_k$）最小。因此$r_k = \sum_{j > k} g_j w_j$，且$\lVert r_k \rVert = f_k$。

现在我们构建 $A$。设 $\chi(z) = z^n + a_{n - 1} z^{n - 1} + \dots + a_0 = \prod_i (z - \lambda_i)$，因此 $a_0 = (-1)^n \prod_i \lambda_i \ne 0$。向量 $b, w_1, \dots, w_{n - 1}$是 $\mathbb{R}^n$的一组基，因为 $g_n \ne 0$。在该基上定义 $A$。
$$ A b = w_1 , \qquad A w_j = w_{j + 1} \ (j < n - 1) , \qquad A w_{n - 1} = -a_0 b - \sum_{i = 1}^{n - 1} a_i w_i . $$
于是对$j < n$有$A^j b = w_j$，且$A^n b = -a_0 b - \sum_{i \ge 1} a_i A^i b$，所以$\chi(A) b = 0$。在基$b, A b, \dots, A^{n - 1} b$下，$A$的矩阵是$\chi$的友矩阵，其特征多项式为$\chi$。因此$A$的特征值为$\lambda_1, \dots, \lambda_n$，且$A$可逆。
:::

证明得到$A = W R K^{-1} W^{\mathsf T}$，其中$K = [g, e_1, \dots, e_{n - 1}]$，且$R$是上三角矩阵：其前$n - 1$列是单位阵，第$-a_0 g - \sum_i a_i e_i$列随后给出。Go 函数`AnyCurve`将$e_j$乘以$c^j$，其中$c > 0$为某个值；这在精确算术中不改变任何东西，但能使数值保持在适中的大小。

@fig:gmr-any-curve显示两条特征值相同的曲线。一条在前五步保持为 1，接下来四步为$0.5$。另一条按$0.3^k$下降。GMRES 能将两者都重现到$10^{-7}$。在$[1, 10]$上，切比雪夫多项式给出$\min_p \max_i \lvert p(\lambda_i) \rvert \le 2 \cdot 0.52^k$，它在$k = 8$处为$0.0106$。第一个矩阵的$\lVert r_8 \rVert = 0.5$满足，所以由@thm:gmr-diagonalizable，其$\kappa(X)$至少为 47。

::: figure fig:gmr-any-curve {fig=c3-gmr-any-curve width=0.85}
两个 10 阶矩阵，特征值为$1, 2, \dots, 10$，按@thm:gmr-any-curve的证明构造。空心圆标出指定的残差，连线连接 GMRES 计算出的残差。两者都在第 10 步达到 0。
:::

所以，仅使用特征值的GMRES界限并不能对所有矩阵成立。它还必须使用$\kappa(X)$，或像$W(A)$或$\Lambda_\varepsilon(A)$这样的集合，以反映非正规性。该定理也允许$f_0 = \dots = f_{n - 1}$：GMRES可能在第$n$步之前毫无进展。Arioli、Pták和Strakoš描述了所有具有给定曲线和给定特征值的$A$$b$对[@arioli1998]。@sec:gmr-restart给出一个简单的矩阵来实现这一点。

::: check chk:gmr-any-curve
1. 为什么一旦$A \mathcal{K}_k(A, b)$由$w_1, \dots, w_k$张成，就有$\lVert r_k \rVert = f_k$？
2. 为什么$b, w_1, \dots, w_{n - 1}$是基？
3. 该定理对仅使用特征值的界说明了什么？
:::
