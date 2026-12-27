---
title: 最大的特征值与交错性质
---

最大的特征值$\lambda_1$衡量图的稠密程度。本节估计$\lambda_1$，从谱中读出二部性和直径，并把图的谱与它诱导子图的谱进行比较。

以下$\mathbf{q}_1, \dots, \mathbf{q}_n$始终是$A$的一组正交归一的特征向量，满足$A\mathbf{q}_i = \lambda_i\mathbf{q}_i$；$R(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x}/\mathbf{x}^{\mathsf T}\mathbf{x}$是瑞利商（@def:rayleigh-quotient）。若$\mathbf{x} = \sum_i c_i\mathbf{q}_i$，则
$$ R(\mathbf{x}) = \frac{\sum_i c_i^2\lambda_i}{\sum_i c_i^2} . $$ {#eq:gmx-rayleigh-sum}
@thm:rayleigh就是这样证明的。它还说明：只有当且仅当$c_i = 0$对每个$\lambda_i < \lambda_1$成立时，才有$R(\mathbf{x}) = \lambda_1$；也就是说，只有当且仅当$\mathbf{x}$是$\lambda_1$的特征向量时。在$\mathbf{q}_i, \dots, \mathbf{q}_n$的张成空间上，有$R \le \lambda_i$；在$\mathbf{q}_1, \dots, \mathbf{q}_i$的张成空间上，有$R \ge \lambda_i$。

## 最大的特征值

::: theorem thm:gmx-degree-bounds (用顶点度给出的界) {lean="none: Mathlib has the Rayleigh quotient, but not its link to the largest eigenvalue of the adjacency matrix"}
设$G$的平均度为$\bar d = 2m/n$，最大度为$\Delta$。则$\bar d \le \lambda_1 \le \Delta$。此外，$\lambda_1 = \bar d$当且仅当$G$是正则图。
:::

::: proof
$R(\mathbf{1}) = \mathbf{1}^{\mathsf T}A\mathbf{1}/n = 2m/n$；由@thm:rayleigh得$\lambda_1 \ge R(\mathbf{1})$。为证上界，设$A\mathbf{x} = \lambda_1\mathbf{x}$满足$\mathbf{x} \ne \mathbf{0}$，并设$|x_v|$是最大的$|x_u|$。则
$$ \lambda_1 |x_v| = \Big| \sum_{u \sim v} x_u \Big| \le \deg(v)\, |x_v| \le \Delta |x_v| . $$
如果$G$是$k$-正则的，则$\bar d = \Delta = k$。如果$\lambda_1 = \bar d = R(\mathbf{1})$，则$\mathbf{1}$是$\lambda_1$的特征向量，所以每个度数$(A\mathbf{1})_v$都等于$\lambda_1$。
:::

对于星形图$K_{1,n-1}$，有$\bar d < 2$和$\Delta = n - 1$，但$\lambda_1 = \sqrt{n - 1}$。下一个结果是图中的佩龙-弗罗贝尼乌斯定理；A2对所有非负元素矩阵证明了它。对图来说，证明很短。

::: proposition prop:gmx-perron-graph (图的佩龙定理) {lean="none: A2 has the Perron-Frobenius theorem, but its link to the sorted eigenvalues of a graph is long"}
设$G$是一个连通图。则：

1. $\lambda_1$有一个所有分量都为正的特征向量；
2. $\lambda_1$是简单特征值；
3. 对每个$i$，都有$|\lambda_i| \le \lambda_1$。
:::

::: proof
设$A\mathbf{x} = \lambda\mathbf{x}$，其中$\mathbf{x} \ne \mathbf{0}$；再设$\mathbf{y}$是以数$|x_v|$为分量的向量。则
$$ |\lambda|\, \mathbf{y}^{\mathsf T}\mathbf{y} = |\mathbf{x}^{\mathsf T}A\mathbf{x}| = \Big| \sum_{u, v} a_{uv}x_ux_v \Big| \le \sum_{u, v} a_{uv}|x_u||x_v| = \mathbf{y}^{\mathsf T}A\mathbf{y} \le \lambda_1 \mathbf{y}^{\mathsf T}\mathbf{y} . $$ {#eq:gmx-perron-chain}
这证明了3。当$\lambda = \lambda_1$时，每一步都是等式，所以$R(\mathbf{y}) = \lambda_1$，且$\mathbf{y}$是$\lambda_1$的特征向量。若$y_v = 0$，则$0 = \lambda_1 y_v = \sum_{u \sim v} y_u$，于是对每个邻点$u$都有$y_u = 0$。由于$G$连通，所以$\mathbf{y} = \mathbf{0}$，矛盾。因此，$\mathbf{x}$的每个属于$\lambda_1$的特征向量都没有零分量，这证明了1。如果$\lambda_1$的特征空间维数为2，它就含有某个向量$\mathbf{x} \ne \mathbf{0}$，使得$x_1 = 0$；该向量是两个线性无关特征向量的组合。这证明了2。
:::

$\lambda_1$的正单位特征向量是$G$的[Perron向量]{.idx}。它决定了@thm:gmx-degree-bounds的上界何时取到：连通图满足$\lambda_1 = \Delta$当且仅当它是正则图。设$\mathbf{x}$为Perron向量，$x_v$为它的最大分量。则$\lambda_1 x_v = \sum_{u \sim v} x_u \le \deg(v)\, x_v \le \Delta x_v$。若$\lambda_1 = \Delta$，则对$v$的每个邻点$u$都有$\deg(v) = \Delta$和$x_u = x_v$。每个邻点也取到最大分量，所以由连通性可知所有分量相等，所有度数都等于$\Delta$。

## 二部图与直径

::: theorem thm:gmx-bipartite-symmetric (二部图的谱关于0对称) {lean="none: needs the multiplicities of eigenvalues and the traces of powers; the proof is long"}
图$G$是二部图当且仅当它的谱关于0对称：对每个$\lambda$，$\lambda$和$-\lambda$的重数相等。连通图$G$是二部图当且仅当$\lambda_n = -\lambda_1$。
:::

::: proof
设$G$是二部图，两部分为$X$和$Y$。若$A\mathbf{x} = \lambda\mathbf{x}$，就把$\mathbf{x}$在$Y$上的分量变号。每条边都连接$X$和$Y$，所以新向量$\mathbf{x}'$满足$A\mathbf{x}' = -\lambda\mathbf{x}'$。映射$\mathbf{x} \mapsto \mathbf{x}'$是线性且可逆的，所以$\lambda$和$-\lambda$的特征空间维数相同。

如果谱对称，则对每个奇数的 $k$ 都有 $\operatorname{tr} A^k = \sum_i \lambda_i^k = 0$。由 @thm:walks 知，$G$ 中不存在奇长度的闭迹，因此不存在奇圈，且由 @thm:bipartite-odd-cycle 知其为二部图。

设$G$连通，满足$\lambda_n = -\lambda_1$，设$\mathbf{x}$是$\lambda_n$的特征向量。取$\lambda = \lambda_n$时，@eq:gmx-perron-chain是一连串等式。和@prop:gmx-perron-graph的证明一样，$\mathbf{x}$没有零分量。在$\sum a_{uv}x_ux_v = \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x} < 0$的条件下，三角不等式取等号，意味着对每条边$uv$都有$x_ux_v < 0$。因此，$\mathbf{x}$的符号把$V$分成两部分，每部分内部都没有边。
:::

::: theorem thm:gmx-diameter (直径与互异特征值) {lean="none: needs the minimal polynomial of the adjacency matrix and counts of walks; the proof is long"}
直径为$D$的连通图至少有$D + 1$个互异特征值。
:::

::: proof
设$\theta_1, \dots, \theta_s$为互异的特征值。矩阵$(A - \theta_1 I) \cdots (A - \theta_s I)$将每个$\mathbf{q}_i$映射到$\mathbf{0}$，因此结果为0。故$A^s$是$I, A, \dots, A^{s-1}$的线性组合。乘以$A$并重复：每一个幂$A^k$都是$I, A, \dots, A^{s-1}$的线性组合。设$u$与$v$的距离为$D$。由@thm:walks可知，矩阵$A^k$的第$(u, v)$个元素在$k < D$时为0，在$k = D$时为正。若$s \le D$，则$A^D$是若干幂的线性组合，其第$(u, v)$个元素为0，这与事实不符。所以$s \ge D + 1$。
:::

这个界对$K_n$、彼得森图和立方体$Q_d$都是紧的。

## 交错

删除一个顶点不会使特征值移动太远。$G - v$的特征值落在$G$的特征值之间的空隙里。这种**交错**关系对每个诱导子图都成立，只需按删除的顶点数平移。

::: theorem thm:gmx-interlacing (交错) {lean="none: Mathlib has no Courant-Fischer theorem and no interlacing of eigenvalues"}
设$H$是$G$的诱导子图，有$n - k$个顶点，$\theta_1 \ge \dots \ge \theta_{n-k}$是它的特征值。则
$$ \lambda_i \ge \theta_i \ge \lambda_{i+k} \qquad (1 \le i \le n - k) . $$
特别地，$G - v$的特征值与$G$的特征值交错：$\lambda_1 \ge \theta_1 \ge \lambda_2 \ge \theta_2 \ge \dots \ge \theta_{n-1} \ge \lambda_n$。
:::

::: proof
$H$的邻接矩阵$B$是$A$在$V(H)$上的主子矩阵。设$\mathbf{y}_1, \dots, \mathbf{y}_{n-k}$是$B$的一组正交归一特征向量基，设$\mathbf{z}_j \in \mathbb{R}^n$是$\mathbf{y}_j$的扩展，在删去的顶点处补零。则每个这样的扩展都满足$\mathbf{z}^{\mathsf T}A\mathbf{z} = \mathbf{y}^{\mathsf T}B\mathbf{y}$，所以商$R_A(\mathbf{z})$等于$R_B(\mathbf{y})$。

$\mathbf{z}_1, \dots, \mathbf{z}_i$的张成空间维数为$i$，在其上有$R_A \ge \theta_i$。$\mathbf{q}_i, \dots, \mathbf{q}_n$的张成空间维数为$n - i + 1$，在其上有$R_A \le \lambda_i$。两维数之和为$n + 1$，所以两个张成空间有公共向量$\mathbf{z} \ne \mathbf{0}$。于是$\theta_i \le R_A(\mathbf{z}) \le \lambda_i$。

同样，若$R_A \le \theta_i$，则$\mathbf{z}_i, \dots, \mathbf{z}_{n-k}$的张成空间与满足$R_A \ge \lambda_{i+k}$的$\mathbf{q}_1, \dots, \mathbf{q}_{i+k}$的张成空间维数之和为$n + 1$。它们的公共向量给出$\lambda_{i+k} \le \theta_i$。
:::

@fig:gmx-interlacing画出了路径$P_5$，以及删去一个端点后剩下的路径$P_4$。

::: figure fig:gmx-interlacing {fig=d3-gmx-interlacing width=0.7}
上行是$P_5$的特征值：$\pm\sqrt3$、$\pm 1$和$0$。下行是$P_4$的特征值：$\pm 1.618$和$\pm 0.618$。$P_4$的每个特征值都位于$P_5$的两个相邻特征值之间。
:::

交错可用来界定独立数$\alpha(G)$。一个大小为$\alpha$的独立集$S$诱导出的子图满足$A = 0$，其特征值全为0。取$k = n - \alpha$，由@thm:gmx-interlacing得$\lambda_\alpha \ge 0$和$\lambda_{n - \alpha + 1} \le 0$。所以$\alpha(G)$不超过特征值中$\ge 0$的个数，也不超过特征值中$\le 0$的个数。彼得森图的$\le 0$特征值是四个数$-2$，所以$\alpha \le 4$。可以选两个外顶点和两个内顶点，使这四个顶点之间没有边，所以$\alpha = 4$。

::: check chk:gmx-eigenvalues
1. 哪些图满足$\lambda_1 = 0$？
2. 恰有三个互异特征值的连通图，直径最大是多少？举出一个达到这个最大值的图。
3. $C_5$的谱是$2$，$0.618$出现两次，$-1.618$也出现两次。用它来证明$C_5$不是二部图。
:::
