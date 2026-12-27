---
title: 图中的加权路径
---

D1 中用一个二项式系数计算了两点之间的格路条数。这一章计算路径族，一次计算多条路径，要求同一个路径族中任意两条路径都不相碰。讨论的设定是带边权的有向图，格路是主要例子。本节先介绍图、路径的权重，以及汇总权重之和的矩阵。

## 无环有向图

一个[有向图]{.idx}$G$有有限的顶点集$V$和一组边。每条边从一个顶点$u$指向另一个不同的顶点$v$。从$u$到$v$至多只有一条边，记作$u \to v$。从$u$到$v$的一条[有向路径]{.idx}是顶点序列$u = v_0, v_1, \dots, v_r = v$，其中对每个$i$，都有一条边$v_{i-1} \to v_i$。这条路径的长度是$r$；对每个顶点$u$，都有一条从$u$到$u$的长度为0的路径。如果图中不存在从某个顶点出发又回到该顶点、长度至少为1的路径，就称这个图是[无环的]{.idx}。

在无环图中，路径不会重复顶点，因为两次经过同一顶点之间的那一段就会是一条从该顶点回到自身的路径。所以一条路径至多有$\lvert V \rvert$个顶点，路径也一共只有有限条。无环图还有一个拓扑序：顶点的一种排列，使每条边都从排在前面的顶点指向排在后面的顶点。找拓扑序时注意，总有某个顶点没有入边。否则就可以沿边一直往回走，迟早有顶点重复。把这样的顶点放在最前面，删掉它，再重复下去。

设$R$为一个交换环，例如$\mathbb{Z}$或多项式环。权重函数给每条边$u \to v$一个权重$w(u \to v) \in R$。

::: definition def:lgv-path-matrix (路径矩阵)
设$G$为一个带有位于交换环$R$中的权重的有限有向无环图。路径$P$的[权重]{.idx}$w(P)$是其各边权重的乘积，长度为0的路径权重为1。对于顶点$u$和$v$，令
$$ m(u, v) = \sum_{P \colon u \to v} w(P) , $$
从$u$到$v$的所有路径之和。对于源点$a_1, \dots, a_k$和汇点$b_1, \dots, b_k$，**路径矩阵**是$k \times k$矩阵$M = \bigl( m(a_i, b_j) \bigr)_{i,j=1}^{k}$。
:::

::: lean def:lgv-path-matrix
:::

当所有权重都是 1 时，$m(u, v)$是从$u$到$v$的路径条数。权重取变量时，可以记录路径走了哪些步，作用与第 1 章加权集合中的权重相同。

::: example
@fig:lgv-path-matrix展示了一个具有源点$a_1, a_2, a_3$、两个中间顶点$v_1, v_2$和汇点$b_1, b_2, b_3$的图。边$a_2 \to v_1$的权值为2，其余边的权值均为1。从$a_2$到$b_2$有两条路径，一条经由$v_1$，权值为2，另一条经由$v_2$，权值为1，因此$m(a_2, b_2) = 3$。从$a_1$到$b_3$无路径，因此$m(a_1, b_3) = 0$。整个路径矩阵如图所示，其行列式为$2 \cdot 5 - 1 \cdot 4 + 0 = 6$。
:::

::: figure fig:lgv-path-matrix {fig=d2-lgv-path-matrix width=1.0}
一个无环图，有三个源点和三个汇点。彩色边的权值为2，其余边的权值均为1。右侧是路径矩阵$M = \bigl(m(a_i, b_j)\bigr)$。
:::

## 格路

主要例子是格点$\mathbb{Z}^2$：从$(x, y)$到$(x + 1, y)$有一条边，记作一步 E；从$(x, y)$到$(x, y + 1)$有一条边，记作一步 N。这个图中的路径就是@def:lattice-path中的格路。格点图是无限的，但从$u$到$v$的路径始终在以$u$和$v$为对角顶点的矩形内。所以对于任意有限点集，我们都可以在足够大的有限矩形中计算。每走一步，$x + y$增加 1，所以这个图无环。权重都为 1 时，@eq:bin-paths-count给出路径矩阵：
$$ m\bigl((a, b), (c, d)\bigr) = \binom{(c - a) + (d - b)}{c - a} , $$ {#eq:lgv-lattice-count}
当$c < a$或$d < b$时它等于 0。每步 E 赋权$x$，每步 N 赋权$y$，就得到这个数的$x^{c-a} y^{d-b}$倍；权重依赖于所在位置时，能更精细地计数（@exr:lgv-small-matrices）。

## 计算路径矩阵

每一条从$a$到$v$且长度至少为1的路径，最终都会以边$u \to v$结束，移除这条边后，就得到一条从$a$到$u$的路径。所以
$$ m(a, v) = \sum_{u \to v} m(a, u)\, w(u \to v) \qquad (v \ne a) , $$ {#eq:lgv-recurrence}
以$m(a, a) = 1$为准。在拓扑序中，所有与边$u \to v$相连的顶点$u$都在$v$之前，因此按照此顺序遍历所有顶点，可计算出$m(a, v)$对所有$v$的值。函数`PathMatrix`在`examples/D2/lgv`中按照拓扑序编号顶点，并按第一条顶点排序遍历边：

```go file=examples/D2/lgv/lgv.go region=path-matrix
f := make([]*big.Int, n) // f[v]: the sum of the weights of the paths from s to v
for v := range f {
    f[v] = new(big.Int)
}
f[s].SetInt64(1)
for _, e := range es { // all edges into e.From come earlier
    f[e.To].Add(f[e.To], new(big.Int).Mul(f[e.From], e.W))
}
```

对于每个源点，传递所需的时间与边的数量成正比，因此整个矩阵需要$k$次传递。其测试构建@fig:lgv-path-matrix的图，并在该图中检查矩阵。

第2节说明，路径矩阵的行列式所计数的是一组组路径。对于整数矩阵，我们想精确求出它的行列式。在有理数范围内做高斯消元可行，但分数会越来越大。Bareiss 提出的[无分数消元]{.idx}让每个元素都保持为整数。在第$k$步，它把主元右下方的每个元素替换为一个$2 \times 2$行列式，再除以前一个主元。这个除法总能整除，因为每个新元素都是原矩阵的一个余子式[@bareiss1968]。

::: algorithm alg:lgv-bareiss (用无分数消元法求行列式)
1. 输入：一个$n \times n$矩阵$A = (a_{ij})$，元素为整数
2. $s \leftarrow 1$, $p \leftarrow 1$
3. 对于$k = 1, 2, \dots, n - 1$：
4. | 若 $a_{kk} = 0$: 将第 $k$ 行与后面某一$r$满足$a_{rk} \ne 0$的行交换，并置$s \leftarrow -s$；若找不到这样的行，返回 0
5. | 对$i, j = k + 1, \dots, n$：$a_{ij} \leftarrow (a_{ij} a_{kk} - a_{ik} a_{kj}) / p$
6. | $p \leftarrow a_{kk}$
7. 返回 $s \, a_{nn}$
:::

```go file=examples/D2/lgv/lgv.go region=bareiss
sign, prev := 1, big.NewInt(1)
for k := 0; k < n-1; k++ {
    if a[k][k].Sign() == 0 { // find a row with a nonzero pivot
        p := k + 1
        for p < n && a[p][k].Sign() == 0 {
            p++
        }
        if p == n {
            return new(big.Int)
        }
        a[k], a[p] = a[p], a[k]
        sign = -sign
    }
    for i := k + 1; i < n; i++ {
        for j := k + 1; j < n; j++ {
            t := new(big.Int).Mul(a[i][j], a[k][k])
            t.Sub(t, new(big.Int).Mul(a[i][k], a[k][j]))
            a[i][j] = t.Quo(t, prev) // exact
        }
    }
    prev = a[k][k]
}
d := new(big.Int).Set(a[n-1][n-1])
if sign < 0 {
    d.Neg(d)
}
```

该算法需要$O(n^3)$次整数运算，整数的大小不超过$A$余子式的大小。测试将`Det`与已知的行列式比较，也包括需要交换行的情形。

::: check chk:lgv-weighted-paths
1. 在@fig:lgv-path-matrix中，列出从$a_2$到$b_1$的路径，并求$m(a_2, b_1)$。
2. 求格点中源点$(0, 0), (1, 0)$和汇点$(2, 2), (3, 2)$的路径矩阵，并求其行列式。
:::
