---
title: 正交基
---

## 定理证明

一个基$v_1, \dots, v_n$在$B$上是正交的，当且仅当$B(v_i, v_j) = 0$对$i \neq j$成立。那么$B$的矩阵是对角矩阵，且以$x$和$y$为坐标。
$$ B(u, v) = d_1x_1y_1 + \dots + d_nx_ny_n, \qquad d_k = B(v_k, v_k) . $$
只有对称型才能有这样的基，因为对角矩阵是对称的。

::: theorem thm:form-orthogonal-basis (正交基)
设$F$是域且$1 + 1 \neq 0$，并设$B$是有限维空间$V$（在域$F$上）上的对称双线性型。那么$V$有关于$B$的正交基。用矩阵来说：域$F$上的每个对称矩阵都合同于对角矩阵。
:::

::: proof
我们对 $n = \dim V$ 进行归纳。对于 $n = 1$，无需证明。若 $B = 0$，则每个基都正交。否则存在一个向量 $v$ 满足 $B(v, v) \neq 0$。为了说明这一点，取 $u$ 和 $w$，使得 $B(u, w) \neq 0$。若 $B(u, u)$ 和 $B(w, w)$ 均为 0，则
$$ B(u + w, u + w) = B(u, u) + 2B(u, w) + B(w, w) = 2B(u, w) \neq 0 , $$
因为 $2 \neq 0$ 在 $F$中。将 $v_1 = v$ 和 $d_1 = B(v_1, v_1)$代入。每个 $u$ 在 $V$中分解为
$$ u = \frac{B(v_1, u)}{d_1}v_1 + \left(u - \frac{B(v_1, u)}{d_1}v_1\right) , $$
且第二部分属于$W = \{ w : B(v_1, w) = 0 \}$。所以$V = \operatorname{span}(v_1) \oplus W$，且$\dim W = n - 1$。由归纳法，$W$有关于$B$限制在$W$上的正交基$v_2, \dots, v_n$。它们每个都与$v_1$正交，所以$v_1, \dots, v_n$是$V$的正交基。
:::

::: lean thm:form-orthogonal-basis
:::

条件$1 + 1 \neq 0$说明$F$的特征不是 2（@def:fld-characteristic）。这个条件是必要的。在$\mathbb{F}_2$上，型$B(x, y) = x_1y_2 + x_2y_1$对每个$x$都有$B(x, x) = 2x_1x_2 = 0$。正交基会给出对角元素全为零的对角矩阵，所以$B = 0$，这是错的。

在$\mathbb{C}$上，我们可以再进一步。用$v_k/\sqrt{d_k}$把每个$v_k$替换为$d_k \neq 0$。于是矩阵变为$\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$，秩为$r$，其中有$r$个 1。因此，两个复对称矩阵合同，当且仅当它们秩相等。在$\mathbb{R}$上，只有正数有平方根，我们能达到的最好结果是各项为$1$、$-1$、$0$。@sec:form-inertia表明这些数的个数与基的选取无关。

## 对称消元

证明是一个算法，在矩阵中就是对左右两边同时进行高斯消元。假设$a_{11} \neq 0$。将第1行的$a_{i1}/a_{11}$倍减去第$i$行，其结果是矩阵乘积$E^{\mathsf T}A$，对应一个初等矩阵$E$。对列施行同样的操作得到$E^{\mathsf T}AE$，它与$A$合同且对称。此后，对于每一个$i > 1$，第一行和第一列除了$a_{11}$外其余元素都为零。然后我们对右下角的子块重复此过程。当出现零主元时，需要进行两种修复之一：如果某个对角线元素非零，我们就交换两个基向量。如果所有对角线元素都为零但存在某个$a_{kj} \neq 0$，我们就将$v_k$替换为$v_k + v_j$，如证明所示，新的主元是$2a_{kj}$。

::: algorithm alg:form-inertia (对称消元)
1. 一个对称的$n \times n$矩阵$A$定义在域上，具有$1 + 1 \neq 0$
2. $P \leftarrow I$
3. 对于$k = 1, \dots, n$：
4. | 若$a_{kk} = 0$和$a_{jj} \neq 0$对某个$j > k$成立：交换$v_k$与$v_j$
5. | 其他情况若$a_{kk} = 0$和$a_{kj} \neq 0$对某个$j > k$成立：$v_k \leftarrow v_k + v_j$
6. | 若 $a_{kk} \neq 0$:
7. | | 对于 $i = k + 1, \dots, n$：$v_i \leftarrow v_i - (a_{ik}/a_{kk})v_k$
8. 返回 $d = (a_{11}, \dots, a_{nn})$ 和 $P$
:::

每个基向量上的步骤对$A$施加相同的行和列运算，对$P$施加列运算。最后得到$P^{\mathsf T}AP = \operatorname{diag}(d)$。代价是$O(n^3)$次运算，在$F$中完成。当不需要修复时，这就是因子分解$A = LDL^{\mathsf T}$，其为$L = P^{-1}$个下三角矩阵。对于正定矩阵$A$，主元为正，且$LD^{1/2}$是A1的Cholesky因子（@alg:cholesky）。

兰兰包`forms`适用于第一章包`field`中的每一个域，因此相同的代码可以在$\mathbb{Q}$上以精确分数运行，也可以在$\mathbb{F}_p$上运行。

```go file=examples/A2/forms/forms.go region=inertia
for k := 0; k < n; k++ {
    if f.IsZero(b[k][k]) {
        j := k + 1 // look for a later nonzero diagonal entry
        for j < n && f.IsZero(b[j][j]) {
            j++
        }
        if j < n {
            swap(b, p, k, j)
        } else {
            j = k + 1 // look for a nonzero entry in row k
            for j < n && f.IsZero(b[k][j]) {
                j++
            }
            if j == n {
                continue // v_k is orthogonal to v_k, ..., v_n
            }
            addMultiple(f, b, p, k, j, f.One()) // b_kk becomes 2 b_kj
            if f.IsZero(b[k][k]) {
                return nil, nil, ErrCharTwo
            }
        }
    }
    inv := f.Inv(b[k][k])
    for i := k + 1; i < n; i++ {
        if !f.IsZero(b[i][k]) {
            addMultiple(f, b, p, i, k, f.Neg(f.Mul(b[i][k], inv)))
        }
    }
}
```

在特征为2的情况下，“$v_k \leftarrow v_k + v_j$”这一步得到主元$2a_{kj} = 0$，函数返回`ErrCharTwo`。测试检查了在$\mathbb{Q}$、$\mathbb{F}_5$和$\mathbb{F}_7$上的随机矩阵的$P^{\mathsf T}AP = \operatorname{diag}(d)$，这些矩阵具有许多零对角元。

::: example ex:form-elimination (手算对称消元法)
设 $A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 5 \\ 3 & 5 & 6 \end{pmatrix}$，在$\mathbb{Q}$上考虑。第一个主元是 1。消去第 1 行和第 1 列后，剩下的块是$\begin{pmatrix} 0 & -1 \\ -1 & -3 \end{pmatrix}$。这个块的第一个对角元是 0，第二个对角元是$-3$，因此交换$v_2$和$v_3$。这得到$\begin{pmatrix} -3 & -1 \\ -1 & 0 \end{pmatrix}$，再走一步得到$0 - (-1)^2/(-3) = \frac13$。所以$d = (1, -3, \frac13)$。验证：乘积$1 \cdot (-3) \cdot \frac13 = -1$等于$\det A$，这是必然的，因为这里$\det P = \pm1$。@fig:form-elimination展示了这些步骤。
:::

::: figure fig:form-elimination {fig=a2-form-elimination width=0.95}
对矩阵@ex:form-elimination进行对称消元。每一步同时进行一行运算和一列运算，因此每一步得到的矩阵都是对称的，并且与$A$合同。彩色部分：该步骤的主元。灰色部分：该步骤使为零的元素。最后矩阵的对角线元素是$(1, -3, \frac13)$。
:::

::: check chk:form-orthogonal-bases
求$\mathbb{R}^2$关于二次型$Q(x) = x_1^2 + 6x_1x_2 + 5x_2^2$的一个正交基，以及在该基下的对角矩阵。
:::
