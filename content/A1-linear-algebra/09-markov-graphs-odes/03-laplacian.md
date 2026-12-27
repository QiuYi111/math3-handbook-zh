---
title: 图及其拉普拉斯矩阵
---

在图$i$的每个顶点上放一个数$x_i$：温度、电压，或对某种政治观点的猜测。这些数沿边变化多少？如果相邻的顶点上的数值接近，这些数在图上是光滑的。如果图分成两块，这些数可以在每块上都是常数，但从一块到另一块仍然会跳变。本节构建一个矩阵，用来衡量沿边的变化。它的零空间数出图的块数，它的特征向量找出图在哪里几乎被切成两半。

我们使用@sec:walks中的图：顶点$1, \dots, n$，以及连接两个不同顶点的边，每对顶点之间至多一条边。回忆一下，一个顶点的[度]{.idx}$d_i$是与它相连的边数，邻接矩阵$A$在$i$和$j$相连时满足$a_{ij} = 1$。

## 关联矩阵

为每条边指定一个方向，从一端指向另一端，并对边进行编号$1, \dots, m$。这个方向仅是符号约定，就像导线中的电流方向一样。

::: definition def:lap-incidence (关联矩阵)
设一个图有$n$个顶点和$m$条边，每条边都有方向。它的**关联矩阵**是$m \times n$的矩阵$B$，每条边占一行。第$k$行在边$k$起点所在的列中填$-1$，在终点所在的列中填$1$，其余位置填0。
:::

对于顶点上的数值向量$\mathbf{x}$，当边$k$从$i$指向$j$时，矩阵$B\mathbf{x}$的第$k$个元素为$x_j - x_i$。因此，$B\mathbf{x}$列出了沿各边的$\mathbf{x}$的差值。在电路网络中，这些差值就是导线上的电压降。

::: example ex:lap-square (有对角线的正方形)
取图@ex:graph-walks：顶点1到4，以及边$1 \to 2$、$2 \to 3$、$3 \to 4$、$4 \to 1$和$1 \to 3$，并具有这些方向。然后
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ 0 & -1 & 1 & 0 \\ 0 & 0 & -1 & 1 \\ 1 & 0 & 0 & -1 \\ -1 & 0 & 1 & 0 \end{bmatrix} , \qquad B^{\mathsf T}B = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 2 & -1 & 0 \\ -1 & -1 & 3 & -1 \\ -1 & 0 & -1 & 2 \end{bmatrix} . $$
$B^{\mathsf T}B$的对角线上包含数值 3、2、3、2，非对角线上每条边对应值为$-1$。
:::

## 拉普拉斯矩阵

::: definition def:graph-laplacian (拉普拉斯矩阵)
设一个图的邻接矩阵为$A$，度数为$d_1, \dots, d_n$，且$D = \operatorname{diag}(d_1, \dots, d_n)$。该图的**拉普拉斯矩阵**为$L = D - A$。
:::

每行$L$对角线上都是$d_i$次，且有$d_i$个$-1$项，因此总和为0：$L\mathbf{1} = \mathbf{0}$。矩阵$L$是对称的，因为$A$是对称的。矩阵$L\mathbf{x}$的第$i$个元素是
$$ (L\mathbf{x})_i = d_i x_i - \sum_{j \sim i} x_j = \sum_{j \sim i} (x_i - x_j) , $$
其中$j \sim i$表示$j$是$i$的邻居。它将$x_i$与邻点的数值进行比较。该名称来源于分析中的拉普拉斯算子，它将函数在某一点的值与其附近区域的平均值进行比较。

::: proposition prop:lap-incidence ($L = B^{\mathsf T}B$)
无论怎么给边选方向，图的关联矩阵$B$和拉普拉斯矩阵$L$都满足$L = B^{\mathsf T}B$。
:::

::: proof
$B^{\mathsf T}B$的第$(i, j)$个元素是$\sum_k b_{ki}b_{kj}$，即$B$的第$i$列与第$j$列的内积。当$i = j$时，每条与$i$相连的边都贡献$(\pm 1)^2 = 1$，求和得到$d_i$。当$i \ne j$时，乘积$b_{ki}b_{kj}$只在边$k$连接$i$和$j$时不为零，此时它等于$(-1)(1) = -1$。因此，若$i$和$j$相连，第$(i, j)$个元素是$-1$，否则是0，即$-a_{ij}$。
:::

::: lean prop:lap-incidence
:::

::: proposition prop:laplacian-form (拉普拉斯矩阵的二次型)
对于每一个向量 $\mathbf{x} \in \mathbb{R}^n$，
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{\text{edges } \{i, j\}} (x_i - x_j)^2 . $$
:::

::: proof
由@prop:lap-incidence，得$\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{x}^{\mathsf T}B^{\mathsf T}B\mathbf{x} = (B\mathbf{x}) \cdot (B\mathbf{x})$。矩阵$B\mathbf{x}$的元素是沿边的差值$x_j - x_i$，点积将它们的平方相加。
:::

所以对每个$\mathbf{x}$，$\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$，因此$L$是半正定的，这是第 12 章研究的一个性质。由@thm:symmetric-real-eigenvalues，它的特征值是实数，而且都非负：若$L\mathbf{x} = \lambda\mathbf{x}$且$\mathbf{x} \ne \mathbf{0}$为实向量，则$\lambda\,\mathbf{x} \cdot \mathbf{x} = \mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$。我们把它们列为$0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$；第一个是 0，因为$L\mathbf{1} = \mathbf{0}$。当$\mathbf{x}$沿边变化很小时，这个形式的值很小；当$\mathbf{x}$为常数向量时，它为 0。

::: example ex:lap-square-eigen (正方形图的特征值)
对于@ex:lap-square的拉普拉斯矩阵$L$，可以验证
$$ L\mathbf{1} = \mathbf{0}, \quad L\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix} = 2\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix} = 4\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} = 4\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} . $$
特征值为 0、2、4 和 4，其和为 $10 = \operatorname{tr} L$，等于边数的两倍。对应最小非零特征值的特征向量 $(0, 1, 0, -1)$在度数为 3 的两个顶点上为 0，在其余两个顶点上符号相反。@fig:graph-laplacian展示了该图及其矩阵。
:::

::: figure fig:graph-laplacian {fig=a1-graph-laplacian width=0.75}
(a) @ex:lap-square的图，以及各条边的方向。(b) 它的拉普拉斯矩阵$L = D - A$：对角线（阴影）上是各顶点的度，每条边在$(i, j)$和$(j, i)$两个位置各放一个$-1$。每一行之和都为0。
:::

这里是一个构建$L$的算法。它遍历边列表一次，每条边会改变四个条目。

::: algorithm alg:laplacian (从边构造拉普拉斯矩阵)
1. 从$n \times n$零矩阵$L$开始
2. 对于每条边 $\{i, j\}$：将 $l_{ii}$ 和 $l_{jj}$ 各加 1，将 $l_{ij}$ 和 $l_{ji}$ 各减 1
3. 返回 $L$
:::

```go file=examples/A1/graph/laplacian.go region=laplacian
l := zero(n, n)
for _, e := range edges {
    l[e.I][e.I]++ // each edge adds 1 to the degree of its two ends
    l[e.J][e.J]++
    l[e.I][e.J]-- // and -1 in the two places of the adjacency matrix
    l[e.J][e.I]--
}
return l
```

## 连通分量

一个图是[连通的]{.idx}，指从每个顶点到其他每个顶点都有一条路径。一般地，如果两个顶点之间有一条路径，就称它们相连。顶点因此分成若干类，称为[连通分量]{.idx}：两个顶点属于同一个连通分量，当且仅当它们之间有一条路径。每条边的两个端点都在同一个连通分量中。对于一个连通分量$C$，它的[指示向量]{.idx}$\mathbf{1}_C$在$C$的每个顶点处取值为1，其余位置取值为0。

::: theorem thm:laplacian-components (连通分量与零空间)
拉普拉斯矩阵$L$的零空间以连通分量的指示向量为基。所以$\dim N(L)$是连通分量的个数，且图连通当且仅当$\lambda_2 > 0$。
:::

::: proof
设 $L\mathbf{x} = \mathbf{0}$。则 $\mathbf{x}^{\mathsf T}L\mathbf{x} = 0$，且由 @prop:laplacian-form可知，每条边对应的平方 $(x_i - x_j)^2$都为 0。因此对每条边 $\{i, j\}$有 $x_i = x_j$，沿着一条路径走时，$\mathbf{x}$的对应分量不变。所以 $\mathbf{x}$在每个连通分量上取常数值：在连通分量 $C$上取值为 $c_C$，并且 $\mathbf{x} = \sum_C c_C\mathbf{1}_C$。指示向量张成 $N(L)$。

每个指示向量都在$N(L)$中：每条边的两个端点要么都在$C$中，要么都不在$C$中，因此有$B\mathbf{1}_C = \mathbf{0}$和$L\mathbf{1}_C = B^{\mathsf T}B\mathbf{1}_C = \mathbf{0}$。不同连通分量的指示向量其1的位置互不相同，因此它们是线性无关的。它们构成一组基，且$\dim N(L)$是它们的个数。对称矩阵$L$可由@thm:spectral-real对角化，因此其特征值0的代数重数为$\dim N(L)$，且$\lambda_2 > 0$当且仅当$\dim N(L) = 1$。
:::

::: example ex:lap-two-pieces (分成两块的图)
取六个顶点，其中顶点1、2、3构成一个三角形，顶点间连成路径 $4, 5, 6$。它的拉普拉斯矩阵是分块对角矩阵，两个对角块分别是三角形和路径的拉普拉斯矩阵。它的零空间由 $(1, 1, 1, 0, 0, 0)$ 和 $(0, 0, 0, 1, 1, 1)$ 张成，维数为2。@fig:components-nullspace 给出了这个图和这两个向量。
:::

::: figure fig:components-nullspace {fig=a1-components-nullspace width=0.85}
一个有两个连通分量的图及其拉普拉斯矩阵。每个连通分量的指示向量都满足 $L\mathbf{x} = \mathbf{0}$；该分量的顶点按此取值，取值为1的顶点用强调色标出。这两个向量构成 $N(L)$ 的一组基。
:::

该定理把关于路径的问题转化为计算一个秩：连通分量的个数是 $n - \operatorname{rank} L$。沿着边搜索能更快地找到连通分量，但 $L$ 的特征值能告诉我们更多。如果 $\lambda_2$ 为正但很小，图虽然连通，却存在一个与 $\mathbf{1}$ 正交的向量 $\mathbf{x}$，它沿着边变化很小。米罗斯拉夫·费德勒把 $\lambda_2$ 称为图的[代数连通性]{.idx} [@fiedler1973]。对应于 $\lambda_2$ 的特征向量称为[费德勒向量]{.idx}。它的正负号把顶点分成两组，两组之间只有很少的边，如图 @fig:fiedler-split 所示。这种[谱划分]{.idx}可以把大网格切成若干块，供并行计算机使用，也可以把网络分成多个社区。

::: figure fig:fiedler-split {fig=a1-fiedler-split width=0.8}
一个含十个顶点的图，分成两个稠密的小组，两组之间由两条边相连。它的代数连通性是 $\lambda_2 = 0.444$。费德勒向量的分量从 $0.45$ 变到 $-0.45$，每个圆盘的面积表示对应分量的大小。正分量（实心）和负分量（空心）把图沿两条连接边分开。
:::

::: pitfall pit:lap-adjacency (并非每一个图矩阵都能计数连通分量。)
邻接矩阵 $A$ 的零空间不含有关连通分量的信息。对于只有一个边的图，$A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ 是可逆的，尽管这个图只有一个连通分量。矩阵 $D + A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ 是奇异的，但它的零空间由 $(1, -1)$ 张成，而不是由 $\mathbf{1}$ 张成。$L = D - A$ 中的负号使各行之和为0。
:::

::: pitfall pit:lap-directions (方向不影响 $L$)
关联矩阵 $B$ 依赖于为各条边选定的方向：反转一条边，其对应行的符号就会改变。拉普拉斯矩阵 $L = B^{\mathsf T}B$ 则不受影响，因为某一行和它的相反数得到相同的乘积。
:::

::: check chk:lap-laplacian
1. 写出路径 $1 - 2 - 3$的拉普拉斯矩阵，并求其特征值。
2. 一个图有 10 个顶点，其拉普拉斯矩阵的秩为 7。它有多少个连通分量？
3. 证明 $\operatorname{tr} L$ 等于边数的两倍。
:::
