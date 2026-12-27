---
title: 矩阵树定理
---

D1 没有证明图的生成树个数是其拉普拉斯矩阵的一个子式（@thm:tree-matrix-tree）。该证明需要一个关于两个矩形矩阵乘积的行列式的公式。

## 柯西-比奈公式

设$M$为一个$k \times m$矩阵，$N$为一个$m \times k$矩阵。则$MN$是大小为$k$的方阵。对于一个集合$S \subseteq \{1, \dots, m\}$，其中包含$|S| = k$个元素，令$M_S$为$M$在$S$中的列构成的方阵，$N^S$为$N$在$S$中的行构成的方阵，每一部分均按升序排列。**柯西-比奈公式**将$\det(MN)$表示为这些余子式。

::: theorem thm:gmx-cauchy-binet (柯西–比奈公式) {lean="none: the Cauchy-Binet formula is not in Mathlib; the proof is long"}
设$M$为一个$k \times m$矩阵，$N$为一个$m \times k$矩阵，则
$$ \det(MN) = \sum_{S} \det(M_S) \det(N^S) , $$ {#eq:gmx-cauchy-binet}
其中求和遍历所有满足$S \subseteq \{1, \dots, m\}$且大小为$k$的集合。若$k > m$，求和为空，且$\det(MN) = 0$。
:::

::: proof
由排列的公式（@thm:det-formula），
$$ \det(MN) = \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} \sum_{j=1}^{m} M_{ij} N_{j\sigma(i)} = \sum_{f} \Big( \prod_{i=1}^{k} M_{i f(i)} \Big) \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} N_{f(i)\sigma(i)} , $$
其中 $f$ 遍历从 $\{1, \dots, k\}$ 到 $\{1, \dots, m\}$ 的所有映射。内层求和是矩阵的行列式，该矩阵的行由 $N$ 的 $f(1), \dots, f(k)$ 组成。如果 $f$ 不是单射的，则该矩阵有两行相同，其行列式为 0。一个单射的 $f$，其像为 $S = \{s_1 < \dots < s_k\}$，可表示为 $f(i) = s_{\pi(i)}$，对应一个排列 $\pi$，此时内层求和为 $\operatorname{sgn}\pi \det(N^S)$。对于固定的 $S$，对所有 $\pi$ 的 $\operatorname{sgn}\pi \prod_i M_{i s_{\pi(i)}}$ 求和得到 $\det(M_S)$。这得到 @eq:gmx-cauchy-binet。如果 $k > m$，则没有单射映射，两边均为 0。
:::

对于$k = m$，公式是乘积法则$\det(MN) = \det M \det N$（@thm:det-product）。

## 关联矩阵的子式

在本节及下一节中，图可能有多个边，但没有环。则$a_{ij}$是连接$i$和$j$的边数，且A1中$L = B^{\mathsf T}B$的证明无需修改。为每条边指定一个方向，并令$B$为关联矩阵。对于顶点$v$，令$B_v$为$B$去掉第$v$列后的矩阵。对于一组$F$条$n - 1$边，令$B_v[F]$为$B_v$在$F$中的行构成的平方矩阵。

::: proposition prop:gmx-incidence-minors (关联矩阵的子式) {lean="none: needs the minors of the incidence matrix and spanning trees; the proof is long"}
设$F$是$G$的$n - 1$条边的集合。若$F$是生成树的边集，则$\det B_v[F] = \pm 1$；否则$\det B_v[F] = 0$。
:::

::: proof
假设$F$不是生成树。那么图$(V, F)$不连通，因为$n - 1$条边连接$n$个顶点的图一定是树（@thm:tree-characterizations）。令$C$是图$(V, F)$中不含$v$的一个连通分量。$F$中每条边的两个端点要么都在$C$内，要么都不在$C$内。因此，$B_v[F]$的每一行中，$C$各列的元素之和为$1 - 1 = 0$或$0$。$C$各列之和为零向量，所以$\det B_v[F] = 0$。

假设$F$是生成树$T$。我们对$n$用归纳法；当$n = 1$时矩阵为空，行列式为1。当$n \ge 2$时，树有两个叶子，取一个叶子$u \ne v$。$B_v[F]$中$u$所在的列只有一个非零元素$\pm 1$，位于边$e$所在的行与顶点$u$所在的列的交点。沿这一列展开（@prop:cofactor-expansion）。剩下的是树$T - u$的矩阵$B_v[F \setminus e]$，即删去了$u$所在的列。由归纳假设，它的行列式为$\pm 1$。
:::

## 定理

我们用$\tau(G)$表示$G$的**生成树个数**，与 D1 一致。令$L_v$为拉普拉斯矩阵$L$删去$v$所在的行和列后得到的矩阵。基尔霍夫 [@kirchhoff1847] 的**矩阵树定理**指出，$\det L_v = \tau(G)$。

::: theorem thm:gmx-matrix-tree (矩阵树定理) {lean="none: the matrix-tree theorem is not in Mathlib, and it rests on the Cauchy-Binet formula"}
设$G$是一个图，可以有多重边，令$L$为它的拉普拉斯矩阵。

1. 对每个顶点$v$，都有$\tau(G) = \det L_v$。
2. 每个$L$的余子式等于$\tau(G)$。
:::

::: proof
1. $(i, j)$项是$B^{\mathsf T}B$中列$i$与列$j$的乘积。因此，从$B$中删除列$v$，就等价于从$B$中删去行以及从$L$中删去列$v$，并得到$L_v = B_v^{\mathsf T}B_v$。应用@thm:gmx-cauchy-binet，使用$M = B_v^{\mathsf T}$和$N = B_v$，以$k = n - 1$和$m$为边数。这里$M_F = B_v[F]^{\mathsf T}$和$N^F = B_v[F]$，所以
$$ \det L_v = \sum_{F} \det\big(B_v[F]\big)^2 . $$
由@prop:gmx-incidence-minors，生成树的每一项为1，其余项为0。这就证明了 D1 的@thm:tree-matrix-tree。
2. 若$G$不连通，由@thm:laplacian-components，$L$的秩至多为$n - 2$。因此所有$n - 1$阶子式都为0，$\tau(G)$也为0。若$G$连通，则$L$的零空间由$\mathbf{1}$张成。由@prop:adjugate，有$L \operatorname{adj}L = (\operatorname{adj}L) L = (\det L)I = 0$。因此$\operatorname{adj}L$的每一列都在$L$的零空间里；又因为$L$是对称的，每一行也在其中。若矩阵的所有行和所有列都是常向量，则所有元素相等。对角线上的元素都等于$\det L_v = \tau(G)$。
:::

@fig:gmx-cauchy-binet展示了将图$K_4$的证明中删去一条边后的求和。

::: figure fig:gmx-cauchy-binet {fig=d3-gmx-cauchy-binet width=0.8}
$K_4$去掉边$34$后，三边集合共有十个，对应@thm:gmx-matrix-tree的证明中的十个求和项。八个生成树（用颜色标出）各贡献1。两个灰色的集合含有一个三角形但缺一个顶点，各贡献0。所以$\tau = 8$。
:::

$L$的特征值给出同一个数。

::: theorem thm:gmx-laplacian-eigenvalues-trees (由拉普拉斯谱确定的树) {lean="none: rests on the matrix-tree theorem"}
设$G$的拉普拉斯特征值为$0 = \mu_1 \le \mu_2 \le \dots \le \mu_n$。则
$$ \tau(G) = \frac{1}{n}\, \mu_2 \mu_3 \cdots \mu_n . $$
:::

::: proof
由@prop:eig-charpoly-coefficients，$\det(xI - L)$中$x$的系数是$(-1)^{n-1} s_{n-1}$，其中$s_{n-1}$是$n - 1$阶主子式之和。这些是$n$个数$\det L_v$，所以$s_{n-1} = n\,\tau(G)$。另一方面，$\det(xI - L) = x(x - \mu_2) \cdots (x - \mu_n)$，而$x$的系数是$(-1)^{n-1} \mu_2 \cdots \mu_n$。
:::

::: corollary cor:gmx-cayley-third (再见凯莱公式) {lean="none: rests on the matrix-tree theorem"}
$\tau(K_n) = n^{n-2}$.
:::

::: proof
$K_n$是$(n-1)$正则的，所以$\mu_i = n - 1 - \lambda_i$。由@prop:gmx-spectra-examples，这是$0$一次，加上$n$共$n - 1$次重。因此$\tau(K_n) = n^{n-1}/n$。
:::

D1 通过计数证明了凯莱公式（@thm:cayley-formula）。这里它来自线性代数。超立方体$Q_d$是$d$正则的，所以它的拉普拉斯特征值是$2i$，重数为$\binom{d}{i}$。由于$\sum_{i \ge 1} \binom{d}{i} = 2^d - 1$，
$$ \tau(Q_d) = \frac{1}{2^d} \prod_{i=1}^{d} (2i)^{\binom{d}{i}} = 2^{2^d - d - 1} \prod_{i=1}^{d} i^{\binom{d}{i}} . $$
对于$d = 3$来说，就是$2^4 \cdot 2^3 \cdot 3 = 384$，即 D1 单元格中的数。

## 计算树的数目

高斯消元法计算$\det L_v$约需$n^3$步，但在有理数域上运算时，分数会不断变大。E. H. Bareiss 的方法则始终保持在整数范围内进行。第$k$步把每个元素$m_{ij}$替换为$i, j > k$，替换方式是$(m_{kk} m_{ij} - m_{ik} m_{kj})/p$，其中$p$是第$k - 1$步的主元。这个除法是精确的：第$k$步之后，元素$m_{ij}$就是原矩阵删去行$1, \dots, k, i$和列$1, \dots, k, j$后的余子式。这是西尔维斯特的一个恒等式，我们不加证明地直接使用。因此，任何数都不会比某个余子式大。

::: algorithm alg:gmx-tree-count (通过无分数消元法计算生成树的数量)
输入：一个图$G$，有$n \ge 2$个顶点。

1. 设$M$为删去最后一行和最后一列后的拉普拉斯矩阵，大小为$n - 1$，设$p = 1$
2. 对于$k = 1, \dots, n - 2$：若$m_{kk} = 0$，就把第$k$行与后面某一行交换，该行在第$k$列有非零元素；若不存在这样的行，就输出 0；对所有$i, j > k$，把$m_{ij}$替换为$(m_{kk} m_{ij} - m_{ik} m_{kj})/p$；然后令$p = m_{kk}$
3. 输出$m_{n-1, n-1}$，每交换一次就把它的符号改变一次
:::

函数`TreeCount`在`examples/D3/spectral`中构建矩阵并调用`Det`，其循环如下：

```go file=examples/D3/spectral/spectral.go region=bareiss
for k := 0; k < n-1; k++ {
    if m[k][k].Sign() == 0 { // swap in a row below with a nonzero entry in column k
        p := k + 1
        for p < n && m[p][k].Sign() == 0 {
            p++
        }
        if p == n {
            return new(big.Int)
        }
        m[k], m[p] = m[p], m[k]
        sign = -sign
    }
    for i := k + 1; i < n; i++ {
        for j := k + 1; j < n; j++ {
            // m[i][j] = (m[k][k] m[i][j] - m[i][k] m[k][j]) / prev, and prev divides exactly
            m[i][j].Mul(m[i][j], m[k][k])
            m[i][j].Sub(m[i][j], t.Mul(m[i][k], m[k][j]))
            m[i][j].Quo(m[i][j], prev)
        }
    }
    prev = m[k][k]
}
```

它借助`big.Int`来计算，因为$\tau(G)$的位数很快就会超过一个机器字能容纳的范围。测试将它分别与 Cayley 公式、$K_{p,q}$和$Q_d$的公式，以及随机图中$n - 1$条边的无环集合的计数进行比较。

::: check chk:gmx-matrix-tree
1. 星图$K_{1,3}$的拉普拉斯谱为$0, 1, 1, 4$。@thm:gmx-laplacian-eigenvalues-trees给出了什么？
2. 当$G$不连通时，用@thm:gmx-laplacian-eigenvalues-trees证明$\tau(G) = 0$。
3. 求$\tau(C_5)$，即$\det L_5$。
:::
