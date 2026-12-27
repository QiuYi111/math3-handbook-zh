---
title: 练习
---

::: exercise exr:spm-csr-4x4 {level=1}
设$A = \begin{pmatrix} 5 & 0 & 1 & 0 \\ 0 & 2 & 0 & 0 \\ 3 & 0 & 4 & 7 \\ 0 & 6 & 0 & 8 \end{pmatrix}$。

1. 写出$A$的CSR数组，下标从0开始。
2. 对$x = (1, 1, 1, 1)^{\mathsf T}$按@alg:spm-csr-matvec计算，并与$A$的行和比较。
:::

::: exercise exr:spm-five-point-count {level=1}
1. 证明$k \times k$网格的5点矩阵有$k^{2} + 4k(k - 1)$个非零元素。
2. 证明它的下三角（包括对角线）有$3k^{2} - 2k$个非零元素，其中$k = 3$时为21个，$k = 30$时为2,640个。
3. 对于哪些$k$，$A$中非零元素所占比例低于1%？
:::

::: exercise exr:spm-arrow-orders {level=1}
设$A$是4阶对称矩阵：对所有$j$，$a_{jj} = 4$；对$j = 2, 3, 4$，$a_{1j} = a_{j1} = 1$；其余元素为零。

1. 找出$L$按此顺序及按$2, 3, 4, 1$顺序的结构，并进行填充计数。
2. 按顺序$2, 3, 4, 1$计算$L$。
:::

::: exercise exr:spm-etree-tridiagonal {level=2}
设$A$是$n$阶三对角对称正定矩阵，且对所有$i$，$a_{i,i+1} \ne 0$。

1. 证明$L$没有填充，且消去树是路径$1, 2, \dots, n$。
2. 对于$n = 7$，按顺序$1, 3, 5, 7, 2, 4, 6$给路径上的点编号。求填充、$L$的非零元素个数和消去树。树有多少层？
3. 为何这种顺序对许多处理器而言更优，尽管它包含更多非零元素？
:::

::: exercise exr:spm-etree-arrow-star {level=2}
设$A$是$n$阶箭头矩阵（@prop:spm-arrow）。

1. 把稠密行放在最后，证明消去树是以$n$为根的星形。
2. 把稠密行放在最前，证明消去树是路径$1, 2, \dots, n$。
3. 在两种顺序下，对第$n$行检查@thm:spm-etree-rows。
:::

::: exercise exr:spm-half-bandwidth {level=2}
1. 证明$k \times k$网格的5点矩阵在自然顺序下半带宽为$\beta = k$。
2. 网格中有两个点，它们在图中距离为$2k - 2$。证明网格的任意顺序的带宽都满足$\beta \ge (k + 1)/2$。
3. 按对角线给网格编号：先编$i + j = 2$的点，再编$i + j = 3$的点，依此类推。半带宽是多少？
:::

::: exercise exr:spm-rcm-hand {level=2}
取@fig:spm-graph中的图：它是带弦$\{1, 5\}$的圈$1, 2, \dots, 8$。

1. 手工运行 Cuthill-McKee 算法，出现并列时取编号最小者。写出搜索的层次。
2. 把顺序倒过来。求半带宽、包络和$\operatorname{nnz}(L)$。
3. 与自然顺序比较，并在两种顺序下检查@thm:spm-envelope-fill。
:::

::: exercise exr:spm-min-degree-grid {level=2}
在$3 \times 3$网格上手工运行@alg:spm-min-degree，点按行编号，出现并列时取编号最小者。

1. 写出排列顺序和填充元素。
2. 将$\operatorname{nnz}(L)$与@fig:spm-etree中的两种顺序进行比较。
:::

::: exercise exr:spm-transpose {level=2}
1. 编写一个算法，在$O(n + \operatorname{nnz}(A))$次操作内由CSR形式算出CSC形式。证明每列中的行索引按递增顺序出现。
2. 将其应用于矩阵@exr:spm-csr-4x4。
:::

::: exercise exr:spm-tree-order {level=2}
设$G(A)$是一棵树$T$，取$T$的一个根$r$。

1. 给顶点编号，使每个顶点在$T$中都排在它的父节点之前。证明$L$没有填充，且消去树是$T$。
2. 只有一个圈的图，是否总存在无填充的排列？
:::

::: exercise exr:spm-prove-fill-path {level=3}
用第二种方法证明@thm:spm-fill-path，不用消去图。使用公式

$$l_{ij} = \frac{1}{l_{jj}} \Big( a_{ij} - \sum_{t < j} l_{it} l_{jt} \Big), \quad i > j,$$

并对$j$作归纳。与本章一样，假设没有发生抵消。
:::

::: exercise exr:spm-prove-etree-rows {level=3}
设$S$为@alg:spm-sparse-cholesky第2行中对应行$k$的集合。

1. 证明$S$是$j < k$中满足$l_{kj} \ne 0$的列的集合。
2. 设$j \in S$且$l_{ij} \ne 0$，其中$j < i < k$。证明$i \in S$。这正是第7行所需的事实。
3. 证明第2行用去的时间为$O(\lvert S \rvert)$。
:::

::: exercise exr:spm-prove-envelope {level=3}
从$L$的向上分解中第$i$行的方程组$L_{11} \ell_{12} = a_{12}$出发，用第二种方法证明@thm:spm-envelope-fill。
:::

::: exercise exr:spm-prove-nd-grid {level=3}
设$A$为$k \times k \times k$网格的7点矩阵，其中$k = 2^{p} - 1$且$n = k^{3}$。嵌套剖分用经过最长边中点的平面切割每个方盒。

1. 证明：边长约为$m$的方盒，其分离器约有$m^{2}$个点，其边界至多有$6m^{2}$个点。
2. 证明$\operatorname{nnz}(L) = O(n^{4/3})$和$W = O(n^{2})$。
3. 证明第一个分离器产生一个阶为$k^{2}$的稠密块，因此这些界对此阶是紧的。
:::

::: exercise exr:spm-hmr {level=4 source=hoffmanmartinrose1973}
证明@thm:spm-hmr-lower。考虑网格中某一行或某一列首次被完全消去的步骤。证明约有$k$个剩余点与已消去的集合相连，并构成一个团。由此得出工作量至少为$c k^{3}$。
:::

::: exercise exr:spm-planar {level=4 source=lipton1979}
用一个较弱的常数证明@prop:spm-planar-separator。取连通平面图的广度优先搜索树的各层。在中间附近找到两个大小至多为$\sqrt{n}$的层。用三角剖分的一个基本圈分割这两层之间的部分。
:::

::: exercise exr:spm-compute-orders {level=2 compute=true}
使用程序包`examples/C3/sparse`，或使用你自己编写的程序。

1. 对于$k \times k$网格，取$k = 10, 30, 50, 100$，按本章的四种排序计算$\operatorname{nnz}(L)$和$W$。
2. 用$k = 50$和$100$拟合$\operatorname{nnz}(L) \approx c k^{\alpha}$，并将$\alpha$与理论进行比较。
3. 对于不同的$k$，哪种排序最好？工作量方面，答案会改变吗？
:::

::: exercise exr:spm-lean-count {level=2 lean=true}
在 Lean 中使用 Mathlib，定义 $3 \times 3$ 网格的 5 点矩阵为 `gridA : Matrix (Fin 9) (Fin 9) ℤ`，点按行从 0 开始编号。证明该矩阵恰好有 33 个非零项，并且是对称的。
:::

## 讨论

- 一位同事把阶为$10^{6}$、每行有5个非零元素的矩阵存成稠密数组，“为的是让代码简单”。你怎么看？
- 最小度通常导致非零元素较少，但嵌套剖分有已证明的界限且具有短树结构。对于库而言，你会选择哪一个？
- 填充路径定理不考虑抵消。找一个小矩阵，其中的抵消使一个预测的非零填充元素变为零。程序应把这样的零当作稀疏结构的一部分吗？
- 小项目：读取 Matrix Market 格式的矩阵，用反向 Cuthill-McKee 排序和最小度排序重新排列，并画出$A$和$L$的 spy 图。
