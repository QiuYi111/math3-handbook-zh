---
title: 整数上的史密斯形式
---

欧几里得算法（@thm:division-algorithm，@thm:bezout）通过反复做带余除法来求$\gcd(12, 42)$。我们对行$\begin{pmatrix} 12 & 42 \end{pmatrix}$计算，把每一步都当作列运算。从第二列减去第一列的3倍，再从第一列减去第二列的2倍，然后交换这两列：
$$ \begin{pmatrix} 12 & 42 \end{pmatrix} \to \begin{pmatrix} 12 & 6 \end{pmatrix} \to \begin{pmatrix} 0 & 6 \end{pmatrix} \to \begin{pmatrix} 6 & 0 \end{pmatrix} . $$
每一步都是在右侧乘以一个初等矩阵（@def:elementary-matrix），其元素均为整数。如果我们对单位矩阵执行相同的步骤，就会得到它们的乘积。
$$ Q = \begin{pmatrix} -3 & 7 \\ 1 & -2 \end{pmatrix}, \qquad \begin{pmatrix} 12 & 42 \end{pmatrix} Q = \begin{pmatrix} 6 & 0 \end{pmatrix}, \qquad \det Q = -1 . $$
$Q$的第一列给出贝祖恒等式$12 \cdot (-3) + 42 \cdot 1 = 6$。本节对整个矩阵运行相同的算法，同时作用于行和列。

## 整数上的运算

一个整数矩阵上的*整数行运算*是指以下之一：

1. 交换两行；
2. 将一行乘以$-1$；
3. 将一行的整数倍加到另一行上。

整数列运算按同样的方式定义。在域上，我们还可以用非零数除一行；在$\mathbb{Z}$上，我们只能除以$1$和$-1$。对$m \times n$矩阵$A$的每一行运算都等于$EA$，其中$E$是$m \times m$初等矩阵（@prop:row-operation-product）；对列的每一运算都等于$AE$。矩阵$E$有整数元素，行列式为$\pm 1$，其逆矩阵撤销该运算，且属于同一类。所以一串整数行运算把$A$左乘一个幺模矩阵$P$，一串列运算把它右乘一个幺模矩阵$Q$。

::: definition def:fab-smith-form (Smith 标准形)
一个整数$m \times n$矩阵$D$处于**Smith标准形**，是指：$d_{ij} = 0$对所有$i \neq j$成立；对角元素$d_1 = d_{11}, \dots, d_r = d_{rr}$（其中$r = \min(m, n)$）都至少为$0$，并且
$$ d_1 \mid d_2 \mid \dots \mid d_r . $$
:::

因为每个整数都整除$0$，而只有$0$能整除$0$，所以对角线上的零项排在最后。例如，$\operatorname{diag}(1, 2, 6, 0)$处于Smith标准形，而$\operatorname{diag}(2, 3)$不是，因为$2$不能整除$3$。

::: theorem thm:fab-smith (Smith 标准形)
对于每一个整数$m \times n$矩阵$A$，都存在大小为$m \times m$的单模矩阵$P$和大小为$n \times n$的单模矩阵$Q$，使得$D = PAQ$处于Smith标准形。
:::

::: proof
我们对$m + n$进行归纳。若$A = 0$，则无需操作。否则，我们重复以下步骤。

1. 通过交换两行和两列，把绝对值最小的非零项移到位置$(1, 1)$。称它为枢轴$a = a_{11}$。
2. 对每个$i > 1$，将$a_{i1} = q a + s$除以$|s| < |a|$（@thm:division-algorithm），并从第$i$行减去$q$倍的第1行。这样在位置$(i, 1)$留下$s$。对元素$a_{1j}$所在的列做同样的操作。如果某个余数$s$不是$0$，就返回步骤1。此时非零元素的最小绝对值为$|s| < |a|$。
3. 现在$a$是第一行和第一列中唯一的非零项。如果$a$不能整除某个元素$a_{ij}$（其中$i, j > 1$），就把第$i$行加到第1行，并返回步骤2。此时元素$a_{1j}$不再是$a$的倍数，因此步骤2会留下一个比$|a|$小的余数，并返回步骤1。

每次返回步骤1，非零元素的最小绝对值都会减小，而它是正整数。因此，经过有限步后，我们会得到一个矩阵
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
其中$a$整除较小矩阵$A'$的每个元素。根据归纳假设，存在单模矩阵$P'$和$Q'$，使$P' A' Q'$处于Smith标准形。$a$的整数倍之和仍是$a$的倍数，所以$P' A' Q'$的每个元素仍然是$a$的倍数。若$a < 0$，则将第1行乘以$-1$。结果处于Smith标准形，而且每一步都是整数行运算或列运算。
:::

这个证明就是一个算法。下面的形式也记录了$P$和$Q$。每一步行运算都在大小为$m$的单位矩阵的副本上进行，每一步列运算都在大小为$n$的单位矩阵的副本上进行。

::: algorithm alg:fab-smith (整数上的Smith标准形)
输入：一个整数矩阵$A$，大小为$m \times n$。输出：单模矩阵$P$和$Q$，以及Smith标准形$D = PAQ$。

1. 令$D = A$，$P = I_m$，$Q = I_n$。
2. 对于$k = 1, \dots, \min(m, n)$：
   | 重复：在行列下标不小于$k$的部分中，选择绝对值最小的非零元素，将它交换到位置$(k, k)$；如果没有，就停止。通过带余除法把第$k$列和第$k$行其余部分化为零。如果某个余数不是$0$，就重复。如果后面某元素不是$d_{kk}$的倍数，就把它所在的行加到第$k$行，并重复。否则退出循环。
   | 若$d_{kk} < 0$，将第$k$行乘以$-1$。
3. 返回 $P$、$D$ 和 $Q$。对 $D$ 的行进行的每一个操作，也同时作用于 $P$；对 $D$ 的列进行的每一个操作，也同时作用于 $Q$。
:::

程序包`smith`把元素存为`math/big`的数值，所以数值不会溢出。处理一个对角位置的循环如下；辅助函数`addRow`和`addCol`把一个行或列的倍数加到另一个行或列上，在$D$中以及在$P$或$Q$中同时进行。

```go file=examples/A3/smith/smith.go region=pivot
for {
    i, j := smallest(d, k)
    if i < 0 {
        return p, d, q // the rest of d is 0
    }
    d[k], d[i], p[k], p[i] = d[i], d[k], p[i], p[k]
    for _, m := range []Matrix{d, q} {
        for _, row := range m {
            row[k], row[j] = row[j], row[k]
        }
    }
    if !reduce(d, p, q, k) {
        continue // a remainder is smaller than the pivot
    }
    bad := -1
    for i := k + 1; i < len(d) && bad < 0; i++ {
        for j := k + 1; j < len(d[i]); j++ {
            if r.Rem(d[i][j], d[k][k]).Sign() != 0 {
                bad = i
                break
            }
        }
    }
    if bad < 0 {
        break // the pivot divides every entry below and right of it
    }
    addRow(d, p, k, bad, one)
}
```

## 一个例题

设
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
@fig:fab-smith-steps展示了步骤。枢轴$2$整除第一行和第一列中的每个元素。在第(1)步中，我们把第1行的3倍加到第2行，从第3行减去第1行的5倍，并从第2列和第3列中减去第1列的2倍。矩阵的其余部分是
$$ A' = \begin{pmatrix} 18 & 24 \\ -24 & -36 \end{pmatrix} , $$
其中每个元素都是偶数。$A'$中绝对值最小的元素是$18$，且$-24 = (-2) \cdot 18 + 12$，所以第一次除法会留下余数。更快的方法是把第2行加到第3行，即步骤（2），得到元素$-6$。在步骤（3）中，我们把第3行的3倍加到第2行，使位置$(2, 2)$变为零，然后交换第2行和第3行。在步骤（4）中，我们从第3列减去第2列的2倍，并把第2行和第3行变号。结果是
$$ D = \operatorname{diag}(2, 6, 12) , $$
其中$2 \mid 6 \mid 12$。

::: figure fig:fab-smith-steps {fig=a3-fab-smith-steps width=1.0}
一个$3 \times 3$矩阵的Smith标准形。每个箭头表示一组整数行运算和列运算。阴影格是非对角线上的非零元素。经过四步得到对角形$\operatorname{diag}(2, 6, 12)$。
:::

## Smith标准形是唯一的

矩阵$P$和$Q$取决于算法中的选择，但$D$不是。证明用到了子式的最大公因数。矩阵$A$的一个*$k \times k$子式*，是从$A$中保留$k$行和$k$列所得到的矩阵的行列式。用$\Delta_k(A)$表示$A$的所有$k \times k$子式的最大公因数，当这些子式全为$0$时，规定$\Delta_k(A) = 0$。

::: proposition prop:fab-smith-minors (由子式得到的Smith标准形)
设$P$和$Q$为单模的。则$\Delta_k(PAQ) = \Delta_k(A)$对每个$k$成立。若$D = \operatorname{diag}(d_1, \dots, d_r)$是$A$的史密斯标准形，则
$$ d_1 d_2 \cdots d_k = \Delta_k(A) \qquad (1 \leq k \leq r) . $$
所以$A$的史密斯形式是唯一的。
:::

::: proof
$PA$的每一行都是$A$各行的整数线性组合。取$PA$的一个$k \times k$子式，把它的每一行写成这样的组合。行列式对每一行都是线性的（@def:determinant），所以这个子式是若干$k \times k$矩阵行列式的整数线性组合，这些矩阵的行取自$A$的行，并截取选定的$k$列。每一个这样的行列式，要么是$A$的$k \times k$子式，要么在某行重复时为$0$，要么在行顺序不同时为$A$的子式（至多差一个符号）。所以$\Delta_k(A)$整除$PA$的每个$k \times k$子式，即$\Delta_k(A) \mid \Delta_k(PA)$。由于$A = P^{-1}(PA)$且$P^{-1}$是单模矩阵，也有$\Delta_k(PA) \mid \Delta_k(A)$。两者都至少为$0$，所以它们相等。对列做同样的论证得到$\Delta_k(AQ) = \Delta_k(A)$。

若 $D$ 已是史密斯标准形，那么它的 $k \times k$ 子式通常为 $0$。只有当所选的行和列对应相同的 $k$ 个指标 $i_1 < \dots < i_k$ 时，子式才可能不为零，这时它等于 $d_{i_1} \cdots d_{i_k}$。由于对每个 $j$ 都有 $d_j \mid d_{i_j}$，每个这样的乘积都是 $d_1 \cdots d_k$ 的倍数，而这个数本身也是一个子式。因此 $\Delta_k(D) = d_1 \cdots d_k$。若 $D$ 与 $D'$ 都是 $A$ 的史密斯标准形，那么对每个 $k$ 都有 $d_1 \cdots d_k = d'_1 \cdots d'_k$。让 $k$ 依次增大，或者从某个 $k$ 起两个乘积都为 $0$，或者将相邻的乘积相除得到 $d_k = d'_k$。两种情形下都有 $D = D'$。
:::

在上面的例子中，$A$的元素的最大公因数为$\gcd$$2$，所以$d_1 = 2$。$2 \times 2$子式的最大公因数为$\gcd$$12$，且$\det A = -144$。所以$d_2 = 12/2 = 6$，$d_3 = 144/12 = 12$，与前面求得的结果一致。对于$\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$，子式给出$d_1 = 2$和$d_1 d_2 = |16 - 24| = 8$，所以Smith标准形是$\operatorname{diag}(2, 4)$，无需计算$P$和$Q$。子式是很好的检验方法，但对大矩阵来说很慢，因为子式太多了。

::: check chk:fab-smith
1. 用行和列运算求$\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$的Smith标准形，并与各阶子式比较。
2. 求$1 \times 3$矩阵$\begin{pmatrix} 6 & 10 & 15 \end{pmatrix}$的Smith标准形。
3. 解释：为什么单模矩阵的Smith标准形是单位矩阵。
:::
