---
title: 消去树
---

程序需要快速找出$L$中整行和整列的模式，还需要为计算安排顺序。这两样都来自一棵树。

::: definition def:spm-elimination-tree (消去树)
设 $A = LL^{\mathsf T}$。对于每一列 $j$，若对角线下方有非零元素，则 $j$的父节点是

$$\operatorname{parent}(j) = \min \{ i > j : l_{ij} \ne 0 \}.$$

对角线以下没有非零元的列就是根。矩阵$A$的**消去树**是顶点为$1, \dots, n$的图，每个$j$都与它的父节点相连。
:::

由于$\operatorname{parent}(j) > j$，消去树是森林。若$G(A)$连通，取一条从$j < n$到$n$的路径。它的第一个顶点$i > j$给出一条从$j$到$i$的填充路径，因此$j$有父节点，这棵树以$n$为根。从$j$向上到根所经过的顶点（包括$j$）是$j$的祖先。

例：@fig:spm-etree展示了$3 \times 3$网格在两种顺序下的消去树。在（b）中，$1, \dots, 8$的父节点依次是$3, 3, 7, 6, 6, 7, 8, 9$。

::: figure fig:spm-etree {fig=c3-spm-etree width=0.95}
$3 \times 3$网格在两种顺序下的消去树。(a) 自然顺序下，树是路径$1, 2, \dots, 9$，且$L$有29个非零元。(b) 在嵌套剖分顺序下，中间一列最后消去（从上到下为7、8、9），排在两侧的中点3和6之后。这棵树有5层，而不是9层，且$L$有26个非零元。
:::

## 行的结构

::: lemma lem:spm-etree-climb (沿树向上爬)
设$i > j$与$l_{ij} \ne 0$，且设$p = \operatorname{parent}(j)$。则$p \le i$，若$p < i$则$l_{ip} \ne 0$。
:::

::: proof
由父节点的定义得$p \le i$。设$p < i$。$i$和$p$在$G_{j-1}$中都是$j$的邻居，所以第$j$步把它们连接起来。第$j + 1, \dots, p - 1$步不会去掉$i$和$p$之间的边。因此$\{i, p\}$是$G_{p-1}$的一条边，即$l_{ip} \ne 0$。
:::

::: corollary cor:spm-etree-ancestor (非零元都在向上的路径上)
若对$i > j$有$l_{ij} \ne 0$，则$i$是$j$的祖先。
:::

::: proof
设$p_0 = j$和$p_{s+1} = \operatorname{parent}(p_s)$。由@lem:spm-etree-climb，当$p_s < i$时有$l_{i p_s} \ne 0$和$p_{s+1} \le i$。数列$p_s$递增且始终不超过$i$，所以会到达$i$。
:::

::: theorem thm:spm-etree-rows (L 的各行都是子树)
设$i$为一行。满足$l_{ij} \ne 0$的列$j \le i$是$i$，以及消去树中从每个满足$a_{ik} \ne 0$的$k < i$向上到$i$的路径上的顶点。它们构成一棵以$i$为根的子树。
:::

::: proof
设 $a_{ik} \ne 0$与$k < i$。则$l_{ik} \ne 0$，且$i$是$k$的祖先，依据@cor:spm-etree-ancestor。由@lem:spm-etree-climb应用于$k$，其父节点，依此类推，第$i$行在从$k$向上到$i$的路径上的每一列均有非零元素。

接下来，假设$G(A)$有一条路径$k = w_0, w_1, \dots, w_r = j$，其中$w_s < j$对所有$s < r$成立。我们通过对$r$的归纳法证明$j$是$k$的祖先。当$r = 1$时，$l_{jk} \ne 0$成立，此时适用@cor:spm-etree-ancestor。当$r \ge 2$时，设$m$为$w_0, \dots, w_{r-1}$中的最大值。从$m$到$j$的部分是一条填充路径，因此$j$是$m$的祖先。若$m \ne k$，则从$k$到$m$的部分是一条同类的较短路径，因此$m$是$k$的祖先。

现在设$l_{ij} \ne 0$，且$j < i$。由@thm:spm-fill-path可知，存在一条路径$i, v_1, \dots, v_t = j$，其中$v_s < j$对所有$s < t$成立。则$k = v_1$有$a_{ik} \ne 0$，由上面的步骤知$j$是$k$的祖先。又$i$是$j$的祖先。因此$j$在从$k$向上到$i$的路径上。
:::

我们称这个集合为$i$的行子树。求它的方法是：从每个满足$a_{ik} \ne 0$的$k$出发，沿树向上爬，直到到达$i$或某个已标记的顶点。例：在@fig:spm-etree(b)中，$A$的第9行在第2、5、8列非零。路径$2, 3, 7, 8, 9$和$5, 6, 7, 8, 9$使$L$的第9行有7个非零元素。

## 寻找这棵树

刘算法根据$A$的模式逐行找出这棵树[@liu1990]。前$i - 1$个顶点的树是$A$的树的一部分。由@thm:spm-etree-rows知，从$i$的邻居$k < i$出发的路径向上到达它所在树的根，这个根获得父节点$i$。第二个存储捷径的数组`anc`使向上爬的过程变短。

::: algorithm alg:spm-etree (消去树，刘算法配合路径压缩)
1. 对于$i = 1, \dots, n$
2. | $\mathrm{parent}(i) \leftarrow 0$, $\mathrm{anc}(i) \leftarrow 0$
3. | 对每个满足$a_{ik} \ne 0$的$k < i$
4. | | $r \leftarrow k$
5. | | 当$r \ne 0$且$r < i$时
6. | | | $t \leftarrow \mathrm{anc}(r)$, $\mathrm{anc}(r) \leftarrow i$
7. | | | 若 $t = 0$ 则 $\mathrm{parent}(r) \leftarrow i$
8. | | | $r \leftarrow t$
:::

这里0表示“无”。在程序中，顶点从0开始计数，$-1$表示“无”。

```go file=examples/C3/sparse/sparse.go region=etree
for i := 0; i < n; i++ {
    parent[i], anc[i] = -1, -1
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        for r := A.Col[p]; r != -1 && r < i; {
            next := anc[r]
            anc[r] = i
            if next == -1 {
                parent[r] = i
            }
            r = next
        }
    }
}
```

时间为$O(\operatorname{nnz}(A) \log n)$，实际中接近$\operatorname{nnz}(A)$[@liu1990]。

## 符号因式分解

一个稀疏的Cholesky程序分为两个阶段。**符号因子分解**根据$A$的模式确定$L$的结构，并分配存储空间。数值因子分解则计算具体的数值。对于具有相同模式的许多系统，符号阶段只需运行一次。

::: proposition prop:spm-symbolic (由子节点得到的列)
对每一列$j$，$L$的对角线以下的第$j$列的结构为

$$\{ i > j : a_{ij} \ne 0 \} \cup \bigcup_{c :\, \operatorname{parent}(c) = j} \{ i > j : l_{ic} \ne 0 \}.$$

因此，$L$的结构可以在$O(\operatorname{nnz}(A) + \operatorname{nnz}(L))$次运算内求出。
:::

::: proof
如果$c$是$j$的子节点，并且$l_{ic} \ne 0$且$i > j$，那么由@lem:spm-etree-climb可得$l_{ij} \ne 0$。反之，设$l_{ij} \ne 0$，且$i > j$、$a_{ij} = 0$。由@thm:spm-etree-rows知，$j$位于从某个满足$a_{ik} \ne 0$的$k \ne j$向上到$i$的路径上。这条路径上$j$之前的顶点是一个子节点$c$，且$l_{ic} \ne 0$。每个子节点的列表由其父节点读取一次。
:::

::: algorithm alg:spm-symbolic (因子的列数)
1. 用@alg:spm-etree找出消元树
2. 对于$j = 1, \dots, n$
3. | $S_j \leftarrow \{ i > j : a_{ij} \ne 0 \}$
4. | 对$j$的每个子节点$c$：$S_j \leftarrow S_j \cup (S_c \setminus \{j\})$，并释放$S_c$
5. | $c_j \leftarrow \lvert S_j \rvert + 1$
:::

更快的方法能在接近 $\operatorname{nnz}(A)$ [@davis2006, 第4章] 的时间内求出计数。

## 树作为计算顺序

$L$的第$j$列只需用到满足$l_{jt} \ne 0$的列$t < j$中的元素，这些列是$j$的后代。因此不相交的子树可以同时计算，树的深度限定了并行步骤的数目。在$30 \times 30$网格上，自然顺序和反向Cuthill-McKee方法得到900层的路径。最小度方法得到109层，嵌套剖分得到82层。

## 向上看的Cholesky分解

将阶为$k$的主块写成

$$\begin{pmatrix} A_{11} & a_{12} \\ a_{12}^{\mathsf T} & a_{kk} \end{pmatrix} = \begin{pmatrix} L_{11} & 0 \\ \ell_{12}^{\mathsf T} & l_{kk} \end{pmatrix} \begin{pmatrix} L_{11}^{\mathsf T} & \ell_{12} \\ 0 & l_{kk} \end{pmatrix}.$$

则$L_{11} \ell_{12} = a_{12}$，且$l_{kk} = \sqrt{a_{kk} - \ell_{12}^{\mathsf T} \ell_{12}}$。$\ell_{12}$的模式就是$k$的行子树，程序只对这些未知数求解。

::: algorithm alg:spm-sparse-cholesky (向上看的稀疏Cholesky分解)
1. 对于$k = 1, \dots, n$
2. | $S \leftarrow$从每个满足$a_{kj} \ne 0$的$j < k$向上到$k$的路径上的顶点，不含$k$
3. | $x_j \leftarrow a_{kj}$，对每个$j \in S$
4. | $d \leftarrow a_{kk}$
5. | 对$j \in S$，按从小到大的顺序
6. | | $l_{kj} \leftarrow x_j / l_{jj}$, $d \leftarrow d - l_{kj}^{2}$
7. | | 对每个 $i$，满足 $j < i < k$ 和 $l_{ij} \ne 0$ 的情况：$x_i \leftarrow x_i - l_{ij} l_{kj}$
8. | $l_{kk} \leftarrow \sqrt{d}$
:::

```go file=examples/C3/sparse/sparse.go region=sparse-cholesky
for k := 0; k < n; k++ {
    // the pattern of row k: climb the tree from each a_ik, i < k
    mark[k] = k
    s := []int{}
    d := 0.0
    for p := A.RowPtr[k]; p < A.RowPtr[k+1]; p++ {
        i := A.Col[p]
        if i > k {
            continue
        }
        if i == k {
            d = A.Val[p]
            continue
        }
        x[i] = A.Val[p]
        for ; mark[i] != k; i = parent[i] {
            mark[i] = k
            s = append(s, i)
        }
    }
    sort.Ints(s) // children come before their parents
    // solve with the rows above for row k of L
    for _, j := range s {
        lkj := x[j] / vals[j][0]
        x[j] = 0
        for q := 1; q < len(cols[j]); q++ {
            x[cols[j][q]] -= vals[j][q] * lkj
        }
        d -= lkj * lkj
        cols[j] = append(cols[j], k)
        vals[j] = append(vals[j], lkj)
    }
    if d <= 0 {
        return nil, ErrNotPositive
    }
    cols[k] = append(cols[k], k)
    vals[k] = append(vals[k], math.Sqrt(d))
}
```

程序按列存储$L$，第$k$行在每一列$j \in S$的末尾添加一个条目。

::: check chk:spm-etree
1. 对角矩阵的消去树是什么？
2. 在@fig:spm-etree(b)中，$L$的第8行包含哪些项？
3. 一棵树高12，有1,000个顶点。在处理器数量不限、每列计算需要一步的情况下，因式分解至少需要多少步？
:::
