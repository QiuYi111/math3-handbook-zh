---
title: 链表与搜索树
---

## 矩阵乘积的顺序

用普通方法把一个$p \times q$矩阵和一个$q \times r$矩阵相乘，需要做$pqr$次数的乘法。矩阵乘法满足结合律，所以乘积$A_1 A_2 \cdots A_n$无论括号怎么放，结果都相同，但计算量可能相差很大。设$A_i$是$d_{i-1} \times d_i$矩阵。对于$d = (10, 100, 5, 50)$，括号方式$(A_1 A_2) A_3$的计算量为$10 \cdot 100 \cdot 5 + 10 \cdot 5 \cdot 50 = 7500$，而$A_1 (A_2 A_3)$的计算量为$100 \cdot 5 \cdot 50 + 10 \cdot 100 \cdot 50 = 75000$，是前者的十倍。

**矩阵链顺序**问题要求给出一种括号方式，使总计算量最小。一种括号方式对应一棵满二叉树，其叶子$A_1, \dots, A_n$按顺序排列。由D1，这样的树有$C_{n-1}$棵，其中$C_k$是卡塔兰数（@def:catalan-number，@thm:catalan-formula）。由于$C_{n-1}$增长如$4^n / n^{3/2}$，当$n$较大时，逐一检查所有树是不现实的。树的根就是最后一步乘法，即对某个$k$，计算$(A_1 \cdots A_k)(A_{k+1} \cdots A_n)$；两棵子树分别是这两部分的计算顺序。这正是卡塔兰数递推中的同一个分割，而这里的子问题就是区间$i \le j$。

::: proposition prop:dyp-matrix-chain (矩阵链的递推关系) {lean="none: this library has not stated the cost of a parenthesization of a matrix chain yet"}
设$m(i, j)$为乘积$A_i \cdots A_j$的最小计算量。则$m(i, i) = 0$，且当$i < j$时，
$$
m(i, j) = \min_{i \le k < j} \bigl(m(i, k) + m(k + 1, j) + d_{i-1} d_k d_j\bigr).
$$
计算全部$m(i, j)$的表格需要$O(n^3)$步和$O(n^2)$空间。
:::

::: proof
乘积$A_i \cdots A_j$（其中$i < j$）的最后一步乘法，是对某个$k$把两个乘积$A_i \cdots A_k$和$A_{k+1} \cdots A_j$相乘。它们分别是$d_{i-1} \times d_k$矩阵和$d_k \times d_j$矩阵，所以最后一步的代价为$d_{i-1} d_k d_j$。其余代价来自两棵子树，至少为$m(i, k) + m(k+1, j)$，而最优子树恰好能达到这个下界，两个界都能达到。这样的对$(i, j)$共有$O(n^2)$个，每对要试$O(n)$个$k$的取值。这些对必须按$j - i$递增的顺序计算，因为$m(i, j)$只用到更短的区间。
:::

::: algorithm alg:dyp-matrix-chain (矩阵链乘法顺序)
输入：各矩阵的尺寸$d_0, d_1, \dots, d_n$。

1. 对$i = 1, \dots, n$，令$m(i, i) = 0$
2. 对$\ell = 2, \dots, n$，对$i = 1, \dots, n - \ell + 1$：
3. $\quad$令$j = i + \ell - 1$，由@prop:dyp-matrix-chain计算$m(i, j)$，并令$s(i, j)$为使结果最小的$k$
4. 返回$m(1, n)$，以及计算顺序：在$s(1, n)$处把$A_1 \cdots A_n$分成两部分，两部分再按同样方式分割
:::

```go file=examples/D12/dynprog/chain.go region=matrix-chain
for l := 2; l <= n; l++ { // the length of the chain
    for i := 1; i+l-1 <= n; i++ {
        j := i + l - 1
        m[i][j] = -1
        for k := i; k < j; k++ { // split as (A_i ... A_k)(A_k+1 ... A_j)
            q := m[i][k] + m[k+1][j] + d[i-1]*d[k]*d[j]
            if m[i][j] < 0 || q < m[i][j] {
                m[i][j], s[i][j] = q, k
            }
        }
    }
}
```

@fig:dyp-matrix-chain给出了六个矩阵的表格，其$d = (20, 5, 40, 10, 30, 5, 15)$。第一行是$0, 4000, 3000, 6500, 4250, 5625$，所以最小计算量为5625，对应的顺序是$A_1(((A_2 A_3)(A_4 A_5))A_6)$。从左到右依次相乘的计算量为22500，最差的顺序计算量为51250。

::: figure fig:dyp-matrix-chain {fig=d12-dyp-matrix-chain width=0.95}
六个矩阵的代价表$m(i, j)$，其$d = (20, 5, 40, 10, 30, 5, 15)$，以及最优顺序对应的树。最优树各子树的单元格用强调色标出。树中每个内部结点是一次乘积，并标出它的代价。
:::

## 最优二叉搜索树

在键值$1 < 2 < \dots < n$（@def:dst-bst）上的二叉搜索树中，查找键$k$所需的比较次数等于$k$的深度，根的深度为1。若查找键$k$的概率为$p_k$，则期望比较次数为
$$
\operatorname{cost}(T) = \sum_{k=1}^{n} p_k \operatorname{depth}_T(k).
$$
$p_1, \dots, p_n$的**最优二叉搜索树**是代价最小的二叉搜索树。平衡树不一定最优。对于三个键，若$p = (0.5, 0.1, 0.4)$，以2为根的树的代价为$0.1 + 2 \cdot 0.9 = 1.9$。以1为根、3为右子、2为3的左子的树，代价为$0.5 + 2 \cdot 0.4 + 3 \cdot 0.1 = 1.6$，这才是最小代价。

子问题仍然是区间。设$e(i, j)$为在键$i, \dots, j$上、权值为$p_i, \dots, p_j$的树的最小代价，规定空树的$e(i, i - 1) = 0$，并令$w(i, j) = p_i + \dots + p_j$。

::: theorem thm:dyp-optimal-bst (最优二叉搜索树) {lean="none: this library has not stated the expected cost of a search in a binary search tree yet"}
当$1 \le i \le j \le n$时，
$$
e(i, j) = w(i, j) + \min_{i \le r \le j} \bigl(e(i, r - 1) + e(r + 1, j)\bigr).
$$
因此@alg:dyp-optimal-bst在$O(n^3)$步内找到一棵最优二叉搜索树。
:::

::: proof
在$i, \dots, j$上的搜索树以$r$为根。按搜索顺序，左子树包含键$i, \dots, r - 1$，右子树包含键$r + 1, \dots, j$。子树中的每个键，在整棵树中的深度比在子树中多1。所以这棵树的代价是$p_r + \operatorname{cost}(L) + w(i, r-1) + \operatorname{cost}(R) + w(r+1, j)$，即$w(i, j) + \operatorname{cost}(L) + \operatorname{cost}(R)$。根固定时，当$L$和$R$最优，代价最小；两个区间上的任意两棵搜索树，都能组成一棵以$r$为根的搜索树。于是对$r$取最小值得到$e(i, j)$。这样的区间共有$O(n^2)$个，每个区间有$O(n)$个候选根。
:::

::: algorithm alg:dyp-optimal-bst (最优二叉搜索树)
输入：权重$p_1, \dots, p_n \ge 0$。

1. 对$i = 1, \dots, n + 1$，令$e(i, i - 1) = 0$，$w(i, i - 1) = 0$
2. 对$\ell = 1, \dots, n$，对$i = 1, \dots, n - \ell + 1$：
3. $\quad$令$j = i + \ell - 1$，并令$w(i, j) = w(i, j - 1) + p_j$
4. $\quad$由@thm:dyp-optimal-bst计算$e(i, j)$，并令$\rho(i, j)$为使结果最小的根$r$
5. 返回$e(1, n)$，以及以$\rho(1, n)$为根、子树按相同方式构造的树
:::

```go file=examples/D12/dynprog/chain.go region=optimal-bst
for l := 1; l <= n; l++ {
    for i := 1; i+l-1 <= n; i++ {
        j := i + l - 1
        w[i][j] = w[i][j-1] + p[j]
        e[i][j] = -1
        for r := i; r <= j; r++ { // the root r: each key goes one level deeper
            q := e[i][r-1] + e[r+1][j] + w[i][j]
            if e[i][j] < 0 || q < e[i][j] {
                e[i][j] = q
            }
        }
    }
}
```

Knuth研究了这个问题，其权重也包含在键之间查找失败的情况。把这些权重加入$w(i, j)$后，仍满足同样的递推式。他证明了可以这样选取根：$\rho(i, j - 1) \le \rho(i, j) \le \rho(i + 1, j)$。这样第4步只需尝试这两个界之间的根。对每个$\ell$，这些范围的长度之和为$O(n)$，所以整张表只需$O(n^2)$步[@knuth1971]。

::: check chk:dyp-chains
1. 求$d = (5, 10, 3, 12, 5)$时的最佳顺序及其计算量。
2. 六个矩阵组成的链有多少种乘法顺序？
3. 求权重$p = (0.2, 0.2, 0.6)$下的最优搜索树。
:::
