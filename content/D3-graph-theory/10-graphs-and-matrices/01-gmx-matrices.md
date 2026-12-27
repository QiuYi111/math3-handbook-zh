---
title: 图的矩阵
---

你能听见图的形状吗？其邻接矩阵的特征值能告诉我们边的数量和三角形的数量。但它们并不总是能唯一确定一个图。本节将求出标准图的特征值，并给出两个具有相同特征值的不同图。

## 四个矩阵

设$G$是一个顶点为$1, \dots, n$的图。A1 给出了这些矩阵：

- 邻接矩阵 $A$，当 $ij$ 是边时$a_{ij} = 1$，否则$a_{ij} = 0$（@def:adjacency-matrix）；
- 度对角矩阵$D$；
- 拉普拉斯矩阵$L = D - A$（@def:graph-laplacian）；
- 关联矩阵$B$，为每条边选定一个方向，每条边对应一行，该行在边的起点处为$-1$，在终点处为$1$（@def:lap-incidence）。

它们满足 $L = B^{\mathsf T}B$（@prop:lap-incidence）和
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{ij \in E(G)} (x_i - x_j)^2 $$ {#eq:gmx-laplacian-form}
对每个$\mathbf{x} \in \mathbb{R}^n$都有（@prop:laplacian-form）。$A^k$的$(i, j)$元是从$i$到$j$、长度为$k$的途径数（@thm:walks）。所以$A^2$的对角线列出各顶点的度数，而$A^3$的$(i, i)$元是顶点$i$处三角形数的两倍，因为顶点$i$处的一个三角形给出两条闭途径，两个方向各一条。因此
$$ \operatorname{tr} A = 0 , \qquad \operatorname{tr} A^2 = 2m , \qquad \operatorname{tr} A^3 = 6 \cdot (\text{the number of triangles}) . $$ {#eq:gmx-traces}

## 谱

矩阵$A$和$L$是对称矩阵。因此它们的特征值是实数（@thm:symmetric-real-eigenvalues），并且对它们各自来说，$\mathbb{R}^n$都有一组由特征向量组成的正交归一基（@thm:spectral-real）。

::: definition def:gmx-spectrum (图的谱)
图$G$的**谱**是其特征值排成的列表$\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$，每个特征值按重数重复出现。拉普拉斯谱是$L$的特征值排成的列表$\mu_1 \le \mu_2 \le \dots \le \mu_n$。
:::

::: lean def:gmx-spectrum
:::

对顶点重新编号，会把$A$换成一个置换矩阵$P$作用后的$P^{\mathsf T}AP$，而二者特征值相同。所以谱只取决于图。特征值之和等于迹，而$A^k$的特征值是$\lambda_i^k$。所以@eq:gmx-traces给出
$$ \sum_i \lambda_i = 0 , \qquad \sum_i \lambda_i^2 = 2m , \qquad \sum_i \lambda_i^3 = 6 \cdot (\text{the number of triangles}) . $$
对于$L$，全1向量$\mathbf{1}$满足$L\mathbf{1} = \mathbf{0}$，所以$\mu_1 = 0$。由@eq:gmx-laplacian-form可知，$\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$对所有$\mathbf{x}$成立，因此每一个$\mu_i \ge 0$。若$G$是$k$-正则的，则$L = kI - A$且$\mu_i = k - \lambda_i$。

::: proposition prop:gmx-spectra-examples (一些谱) {lean="none: needs the spectra of six families of graphs, and each one is a long computation"}
1. $K_n$有一个特征值$n - 1$，$-1$的重数为$n - 1$。
2. $K_{p,q}$的特征值为$\sqrt{pq}$，以及$-\sqrt{pq}$（各一次），还有$0$（重数为$p + q - 2$）。
3. 圈$C_n$的特征值为$2\cos(2\pi j/n)$，其中$j = 0, 1, \dots, n - 1$。
4. 路径$P_n$上有$n$个顶点，其特征值为$2\cos(\pi j/(n+1))$，对应$j = 1, \dots, n$。
5. 立方体$Q_d$有特征值$d - 2i$和$\binom{d}{i}$，其中$i = 0, 1, \dots, d$。
6. 彼得森图的特征值$3$出现一次，$1$出现五次，$-2$出现四次。
:::

::: proof
1. $A = J - I$，其中$J$是全 1 矩阵。$J\mathbf{1} = n\mathbf{1}$，而对于与$\mathbf{1}$正交的$n - 1$维向量$\mathbf{x}$，有$J\mathbf{x} = \mathbf{0}$。再减去 1。
2. $A$一侧的所有行都相等，因此$A$的秩为 2，0 的重数为$p + q - 2$。设$\mathbf{x}$在$p$个顶点的一侧取值为$\sqrt{q}$，在另一侧取值为$\sqrt{p}$。第一侧的每个顶点有$q$个邻居，所以$(A\mathbf{x})_v = q\sqrt{p} = \sqrt{pq}\, x_v$。另一侧同样成立。如果在第二侧取值为$-\sqrt{p}$，就得到$-\sqrt{pq}$。
3. 设$\omega = e^{2\pi i j/n}$，并设$x_v = \omega^v$。则$(A\mathbf{x})_v = \omega^{v-1} + \omega^{v+1} = (\omega^{-1} + \omega)\, x_v = 2\cos(2\pi j/n)\, x_v$。对$j = 0, \dots, n - 1$，$n$个向量线性无关，因为它们是节点互不相同的范德蒙德矩阵的各列。所以这些就是全部特征值及其重数。
4. 设$\theta = \pi j/(n+1)$，并对$v = 1, \dots, n$中的每个顶点设$x_v = \sin(v\theta)$。则$x_0 = x_{n+1} = 0$，由$\sin((v-1)\theta) + \sin((v+1)\theta) = 2\cos\theta \sin(v\theta)$可得每个顶点处$(A\mathbf{x})_v = 2\cos\theta\, x_v$。这$n$个数$2\cos\theta$互不相同，所以它们就是全部特征值。
5. 顶点是这些词$v \in \{0, 1\}^d$，而$v$与恰好在一处不同的$d$个词相邻。对集合$S \subseteq \{1, \dots, d\}$，设$x_v = (-1)^{|\{i \in S : v_i = 1\}|}$。在第$i$处改变时，$x$的符号恰好翻转，当且仅当$i \in S$，所以$(A\mathbf{x})_v = (d - 2|S|)\, x_v$。这$2^d$个向量两两正交，因此线性无关，而$\binom{d}{i}$个集合$S$共有$|S| = i$个。
6. 彼得森图是 3-正则图。相邻的两个顶点没有公共邻居，不相邻的两个顶点恰好有一个公共邻居。由@thm:walks可知，这意味着$A^2 = 3I + (J - I - A)$，即$A^2 + A - 2I = J$。取一组正交归一的特征向量基，以$\mathbf{1}/\sqrt{10}$作为第一个向量。对基中其余每个向量$\mathbf{x}$，有$A\mathbf{x} = \lambda\mathbf{x}$，可得$(\lambda^2 + \lambda - 2)\mathbf{x} = J\mathbf{x} = \mathbf{0}$。所以$\lambda = 1$或$\lambda = -2$。若其余九个特征值中有$a$个等于 1，$b$个等于$-2$，则$a + b = 9$，且$3 + a - 2b = \operatorname{tr} A = 0$。所以$a = 5$，$b = 4$。
:::

@fig:gmx-spectra绘制了其中的六个谱。$K_{2,3}$、$C_6$、$P_5$和$Q_3$的谱关于0对称。这四个图都是二分图，@sec:gmx-eigenvalues证明这不是巧合。

::: figure fig:gmx-spectra {fig=d3-gmx-spectra width=0.8}
六个图的谱，每个图对应从$-3$到$4$线段上的一个点。一个点是一个特征值，叠在一起的点表示重数。对于正则图$K_5$、$C_6$、$Q_3$和彼得森图，最大的特征值位于右端，等于它的度数。
:::

## 同谱图

::: definition def:gmx-cospectral (同谱图)
两个图是**共谱**的，如果它们具有相同的谱。
:::

::: lean def:gmx-cospectral
:::

同构的图一定同谱，反过来不一定成立。星图$K_{1,4}$的谱为$2, 0, 0, 0, -2$（由@prop:gmx-spectra-examples）。圈$C_4$的特征值为$2, 0, 0, -2$，再加一个孤立顶点就多了特征值0。因此，$K_{1,4}$和$C_4$再加一个顶点后同谱，如@fig:gmx-cospectral所示。其中一个连通，另一个不连通，它们的度数也不同。所以，谱不能告诉我们图是否连通。但它能告诉我们$n$、$m$和三角形的个数。这两个图的拉普拉斯谱不同：星图的是$0, 1, 1, 1, 5$，另一个图的是$0, 0, 2, 2, 4$。两个零特征值说明有两个连通分量（由@thm:laplacian-components）。

::: figure fig:gmx-cospectral {fig=d3-gmx-cospectral width=0.55}
两个五顶点的同谱图。左：星图$K_{1,4}$。右：圈$C_4$加一个孤立顶点。两者都有谱$2, 0, 0, 0, -2$。
:::

## 计算谱

大小为30的对称矩阵，其特征值不能靠求特征多项式的根来算。一种稳定的方法来自 C. G. J. 雅可比。在两个坐标$p$和$q$的平面内旋转，就是正交矩阵$J$，而$J^{\mathsf T}MJ$具有$M$的特征值。选取角度，使$J^{\mathsf T}MJ$的元素$(p, q)$变为0。

::: algorithm alg:gmx-jacobi (用雅可比旋转求对称矩阵的特征值)
输入：大小为$n$的实对称矩阵$M$。重复以下步骤，直到非对角线元素小于容差：

1. 对每一对满足$p < q$且$m_{pq} \ne 0$的指标：令$\theta = (m_{qq} - m_{pp}) / (2 m_{pq})$，令$t$为$t^2 + 2\theta t - 1 = 0$绝对值较小的根，再令$c = 1/\sqrt{1 + t^2}$，$s = tc$
2. 将$M$的第$p$列和第$q$列，以及第$p$行和第$q$行，换成$J^{\mathsf T}MJ$对应的行列，其中$J$是以$c$和$s$为元素的旋转矩阵

输出：$M$的对角线。
:::

每一步都使非对角线元素平方和减少$2m_{pq}^2$。位于行和列$p$与$q$的2×2块保持其平方和不变。因此，对角线获得元素$(p, q)$和$(q, p)$所失去的部分，其他对角线元素保持不变。函数`Eigenvalues`在`examples/D3/spectral`中运行了`float64`方法：

```go file=examples/D3/spectral/spectral.go region=jacobi
// the rotation with c = cos(phi) and s = sin(phi) where cot(2 phi) = theta
theta := (m[q][q] - m[p][p]) / (2 * m[p][q])
t := math.Copysign(1, theta) / (math.Abs(theta) + math.Sqrt(theta*theta+1))
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range n { // the columns p and q: m J
    mkp, mkq := m[k][p], m[k][q]
    m[k][p] = c*mkp - s*mkq
    m[k][q] = s*mkp + c*mkq
}
for k := range n { // the rows p and q: J^T m J, which has 0 at (p, q)
    mpk, mqk := m[p][k], m[q][k]
    m[p][k] = c*mpk - s*mqk
    m[q][k] = s*mpk + c*mqk
}
```

该软件包会用它来检验每一个谱@prop:gmx-spectra-examples。

::: check chk:gmx-matrices
1. 一个图的谱是$2, 0, 0, 0, -2$。它有多少条边和多少个三角形？
2. 求$K_n$的拉普拉斯谱。
3. 求具有四个顶点和两条不相交边的图的谱。
:::
