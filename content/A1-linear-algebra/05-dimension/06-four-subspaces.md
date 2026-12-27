---
title: 四个基本子空间
---

第四章为每一个$m \times n$矩阵$A$给出了两个子空间：列空间$C(A)$在$\mathbb{R}^m$中，以及零空间$N(A)$在$\mathbb{R}^n$中。转置$A^{\mathsf T}$是一个$n \times m$矩阵，它具有相同的两个子空间。由此我们得到一个矩阵的四个子空间：两个在$\mathbb{R}^n$中，两个在$\mathbb{R}^m$中。本节通过一次消元法，找出每个子空间的基及其维数。

::: definition def:row-space (行空间)
一个$m \times n$矩阵$A$的**行空间**，是由它的各行张成的子空间，位于$\mathbb{R}^n$中。它也是转置矩阵的列空间$C(A^{\mathsf T})$。
:::

::: definition def:left-null-space (左零空间)
$m \times n$矩阵$A$的**左零空间**是其转置的零空间$N(A^{\mathsf T})$，它是$\mathbb{R}^m$的子空间。它包含满足$A^{\mathsf T}\mathbf{y} = \mathbf{0}$的向量$\mathbf{y}$，也就是满足$\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$的向量。
:::

“左”这个名字来自第二种写法：$\mathbf{y}^{\mathsf T}$从左边乘以$A$。$\mathbf{y}^{\mathsf T}A$的各分量是$\mathbf{y} \cdot \mathbf{a}_j$，其中$\mathbf{a}_j$是矩阵的各个列。因此，$\mathbf{y}$属于$N(A^{\mathsf T})$，当且仅当它和$A$的每一列都正交。另外，$\mathbf{y}^{\mathsf T}A$是把$A$的各行按权重$y_1, \dots, y_m$组合起来。所以，左零空间中的非零向量$\mathbf{y}$表示了$A$各行之间的一种线性相关关系。

## 由行最简形得到基

设$R = \operatorname{rref}(A)$的秩为$r$。@sec:bases给出了两个基：$A$的$r$个主元列构成$C(A)$的一个基，而$n - r$个特解构成$N(A)$的一个基。行空间在$R$本身中有一个基。

行运算不改变行空间。每次行运算都把一行换成原来各行的组合，所以新的行空间包含在旧的行空间里。每次行运算都能用另一次行运算撤销，所以旧的行空间也包含在新的行空间里。因此$A$和$R$的行空间相同。$R$的$r$个非零行张成这个行空间，而且它们线性无关。第$i$行在主元列$p_i$处是1，其他行在这列是0，所以这些行的一个组合在第$p_i$个位置的分量就是权重$c_i$。因此，$R$的非零行是$C(A^{\mathsf T})$的一组基。

::: theorem thm:row-rank-column-rank (行秩等于列秩)
对每个矩阵$A$，行空间和列空间的维数相同，都等于$A$的秩：
$$ \dim C(A^{\mathsf T}) = \dim C(A) = \operatorname{rank} A . $$
:::

::: proof
$R$的非零行构成行空间的一组基，共有$r$个，每个对应一个主元。$A$的主元列构成列空间的一组基，也有$r$个。因此两个空间的维数都是$r = \operatorname{rank} A$。
:::

这个定理说明，因为$\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$，而$A^{\mathsf T}$的秩是它的列空间$C(A^{\mathsf T})$的维数。这一点从“秩是主元个数”的定义里看不出来。一个秩为3的$3 \times 5$矩阵有3个长度为5的线性无关的行。这个定理说明，它的5个列（都是$\mathbb{R}^3$中的向量）中，也有3个线性无关。

如果记录行运算，左零空间也能通过同一次消元得到。把分块矩阵$[\,A \mid I\,]$化为$[\,R \mid E\,]$。这些行运算作用在$I$上的方式，和作用在$A$上一样，所以由@prop:row-operation-product可知$E$是这些初等矩阵的乘积，且$EA = R$。$R$的最后$m - r$行都是零，所以$E$的最后$m - r$行$\mathbf{y}^{\mathsf T}$满足$\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$。它们线性无关，因为$E$可逆。把@eq:dim-column-null用于$n \times m$矩阵$A^{\mathsf T}$，由这个定理可知它的秩为$r$：
$$ \dim N(A^{\mathsf T}) = m - r . $$
所以$E$的最后$m - r$行是$m - r$维空间中的$m - r$个线性无关向量，由@cor:n-vectors-basis可知，它们是$N(A^{\mathsf T})$的一组基。

## 四个维数

秩为$r$的$m \times n$矩阵有四个子空间，其维数如下

| 子空间 | 所在空间 | 维数 | 由消元得到的基 |
|:--|:--|:--|:--|
| 行空间 $C(A^{\mathsf T})$ | $\mathbb{R}^n$ | $r$ | $R$的非零行 |
| 零空间 $N(A)$ | $\mathbb{R}^n$ | $n - r$ | 特殊解 |
| 列空间 $C(A)$ | $\mathbb{R}^m$ | $r$ | $A$的主元列 |
| 左零空间 $N(A^{\mathsf T})$ | $\mathbb{R}^m$ | $m - r$ | $E$的最后$m - r$行 |

$\mathbb{R}^n$中的两个子空间，维数之和为$n$；$\mathbb{R}^m$中的两个子空间，维数之和为$m$。还有更多。$N(A)$中的向量$\mathbf{x}$满足$A\mathbf{x} = \mathbf{0}$，所以它与$A$的每一行的点积都是0，因而与行空间中的每个向量都正交。同样，$N(A^{\mathsf T})$中的每个向量都与$C(A)$中的每个向量正交。@fig:four-subspaces按吉尔伯特·斯特朗[@strang1993]广为流传的形式画出了这四个子空间。第10章证明，每一对都是正交补。

::: figure fig:four-subspaces {fig=a1-four-subspaces width=0.95}
秩为$r$的$m \times n$矩阵$A$的四个基本子空间。左侧是$\mathbb{R}^n$中的行空间（维数为$r$）和零空间（维数为$n - r$），它们互相垂直。右侧的$\mathbb{R}^m$中有列空间（维数为$r$）和左零空间（维数为$m - r$）。矩阵$A$把$\mathbb{R}^n$映射到$C(A)$，把$N(A)$映射到$\mathbf{0}$；矩阵$A^{\mathsf T}$把$\mathbb{R}^m$映射到$C(A^{\mathsf T})$，把$N(A^{\mathsf T})$映射到$\mathbf{0}$。
:::

::: example ex:four-subspaces (第二章的矩阵)
对@eq:free-example中的$3 \times 4$矩阵$A$，对$[\,A \mid I\,]$做消元，得到
$$ \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 1 & 0 & 0 \\ 2 & 6 & 1 & 7 & 0 & 1 & 0 \\ 1 & 3 & 2 & 8 & 0 & 0 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 0 & 2/3 & -1/3 \\ 0 & 0 & 1 & 3 & 0 & -1/3 & 2/3 \\ 0 & 0 & 0 & 0 & 1 & -2/3 & 1/3 \end{array}\right] . $$
秩为$r = 2$，具有$m = 3$和$n = 4$。

1. 行空间：$(1, 3, 0, 2)$和$(0, 0, 1, 3)$，维度为2，位于$\mathbb{R}^4$中。
2. 零空间：特殊解$(-3, 1, 0, 0)$和$(-2, 0, -3, 1)$，维度为2，位于$\mathbb{R}^4$中。
3. 列空间：主元列$(1, 2, 1)$和$(0, 1, 2)$，维数为2，位于$\mathbb{R}^3$中。
4. 左零空间：$E$的最后一行$(1, -2/3, 1/3)$，或者它的倍数$(3, -2, 1)$，维数为1，位于$\mathbb{R}^3$中。

左零空间和@sec:column-and-null-space的结论一致：$\mathbf{b}$属于$C(A)$，当且仅当$3b_1 - 2b_2 + b_3 = 0$。这个条件就是说，当$\mathbf{y} = (3, -2, 1)$时$\mathbf{y} \cdot \mathbf{b} = 0$成立。而$3(\text{row } 1) - 2(\text{row } 2) + (\text{row } 3) = \mathbf{0}$表示各行之间的相关关系。每个特解都与$R$的两行正交，例如$(-2, 0, -3, 1) \cdot (0, 0, 1, 3) = -3 + 3 = 0$。
:::

@fig:row-column-rank展示了四个子空间均非零的最简单情况，这是一个秩为1的$2 \times 2$矩阵。四个子空间都是$\mathbb{R}^2$中的直线。

::: figure fig:row-column-rank {fig=a1-row-column-rank width=0.95}
$A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$的四个子空间，秩为1。（a）在输入平面中，行空间是过$(1, 2)$的直线，零空间是过$(-2, 1)$的直线。（b）在输出平面中，列空间是过$(1, 3)$的直线，左零空间是过$(-3, 1)$的直线。每个子空间的维数都是1，正如行秩等于列秩所说明的。
:::

Go 函数`FourSubspaces`对$[\,A \mid I\,]$做一次约化，用的是@sec:row-reduction中的函数`RREF`，再从结果中读出四组基。列空间用`PivotColumns`，零空间用第二章的函数`SpecialSolutions`。

::: algorithm alg:four-subspaces (四个子空间)
1. 将 $[\,A \mid I\,]$ 化为 $[\,R \mid E\,]$，并设 $r$ 为前 $n$ 列中的主元个数。
2. 列空间：$A$的主元列
3. 行空间：$R$的前$r$行
4. 零空间：方程$R\mathbf{x} = \mathbf{0}$的特解
5. 左零空间：矩阵$E$的最后$m - r$行
:::

```go file=examples/A1/rref/subspaces.go region=four
aug := make(Matrix, m) // the m by (n+m) matrix [a | I]
for i := range a {
    aug[i] = make([]float64, n+m)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, all := RREF(aug, tol)
var s Subspaces
var pivots []int // the pivot columns of a itself
for _, p := range all {
    if p < n {
        pivots = append(pivots, p)
    }
}
rk := len(pivots)
_, s.Column = PivotColumns(a, tol) // pivot columns of a
for i := 0; i < rk; i++ {
    s.Row = append(s.Row, append([]float64(nil), r[i][:n]...)) // nonzero rows of R
}
rA := make(Matrix, m) // the left block R = rref(a)
for i := range a {
    rA[i] = r[i][:n]
}
s.Null = SpecialSolutions(rA, pivots)
for i := rk; i < m; i++ {
    s.LeftNull = append(s.LeftNull, append([]float64(nil), r[i][n:]...)) // last m-r rows of E
}
return s
```

对$[\,A \mid I\,]$的化简越过前$n$列继续进行，所以也可能消去分块$E$中的元素。这些后续行变换作用于整行，因此保持$EA = R$，并且由@thm:rref-unique，左块仍是$\operatorname{rref}(A)$。对@ex:four-subspaces的测试会运行该矩阵。它检查四个维数、行空间和零空间的基，以及对左零空间的$\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$判断。

本书的Lean库将行空间定义为行的张成，将左零空间定义为$N(A^{\mathsf T})$。它利用Mathlib的`Matrix.rank_transpose`证明了@thm:row-rank-column-rank，并以一个陈述证明了表格中四个维度$r$、$n - r$、$r$、$m - r$。

::: lean thm:row-rank-column-rank
:::

::: check chk:four-subspaces
1. 一个$5 \times 7$矩阵的秩为3。它的四个子空间的维数分别是多少？
2. 求$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$的四个子空间各自的基。
3. 一个$3 \times 3$矩阵的行空间和零空间能同时是直线吗？
:::
