---
title: Cholesky分解
---

@thm:positive-definite-tests的证明得到了$A = LDL^{\mathsf T}$，其中$D$的对角元是正的主元。把$D$拆成两个平方根：$D = \sqrt D\sqrt D$，再各分给两边一个：$A = (L\sqrt D)(L\sqrt D)^{\mathsf T}$。矩阵$L\sqrt D$是下三角矩阵，对角元是各主元的平方根。

::: definition def:cholesky-factorization (Cholesky分解)
方阵$A$的**Cholesky分解**是指一种分解$A = LL^{\mathsf T}$，其中$L$是下三角矩阵，且对角元为正。
:::

::: theorem thm:cholesky (Cholesky分解)
实对称矩阵有Cholesky分解当且仅当它是正定的；此时，该分解唯一。
:::

::: proof
若$A = LL^{\mathsf T}$具有正对角元，则$L$可逆，因此其转置$R = L^{\mathsf T}$列向量线性无关，且$A = R^{\mathsf T}R$由@thm:positive-definite-tests中的测试3可知为正定矩阵。反之，一个正定矩阵$A$具有$A = LDL^{\mathsf T}$的正主元，由@eq:ldlt得，且$L\sqrt D$是Cholesky因子。

下面证明唯一性。设$LL^{\mathsf T} = MM^{\mathsf T}$，其中两个因子都是下三角矩阵，且对角元为正。则$M^{-1}L = M^{\mathsf T}(L^{\mathsf T})^{-1}$。左边是下三角矩阵，右边是上三角矩阵，所以两边都等于同一个对角矩阵$E$，且$L = ME$。于是$MM^{\mathsf T} = LL^{\mathsf T} = ME^2M^{\mathsf T}$，因此$E^2 = I$。矩阵$E$的对角元为$l_{kk}/m_{kk} > 0$，所以$E = I$，从而$L = M$。
:::

::: lean thm:cholesky
:::

## 计算因子

计算$L$时，不必先算出$LDL^{\mathsf T}$。比较$A$与$LL^{\mathsf T}$下三角部分的对应元素。对于$i \ge j$，$LL^{\mathsf T}$中位置$(i, j)$处的元素是$L$的第$i$行与第$j$行的点积，而第$j$行只算到第$j$列：
$$ a_{jj} = l_{j1}^2 + \dots + l_{jj}^2 , \qquad a_{ij} = l_{i1}l_{j1} + \dots + l_{ij}l_{jj} \quad (i > j) . $$
从左到右逐列计算$L$。在第$j$列中，第一个方程用之前求出的第$j$行元素算出$l_{jj}$，第二个方程算出它下方的每个$l_{ij}$。

::: algorithm alg:cholesky (Cholesky分解)
1. 对于$j = 1, 2, \dots, n$
2. | 置$d = a_{jj} - (l_{j1}^2 + \dots + l_{j,j-1}^2)$
3. | 若$d \le 0$，停止：$A$不是正定矩阵
4. | 置$l_{jj} = \sqrt d$
5. | 对$i = j + 1, \dots, n$，置$l_{ij} = \bigl(a_{ij} - (l_{i1}l_{j1} + \dots + l_{i,j-1}l_{j,j-1})\bigr) / l_{jj}$
6. 返回 $L$
:::

第2步的数$d$就是消元的主元$d_j$，第3步就是@thm:positive-definite-tests的检验5。因此，这个算法判定$A$是否为正定矩阵，而且是判定这一点最省计算的方法。

::: example ex:sym-cholesky (Cholesky分解示例)
设 $A = \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix}$。第一列：$l_{11} = \sqrt4 = 2$、$l_{21} = 2/2 = 1$、$l_{31} = 2/2 = 1$。第二列：$l_{22} = \sqrt{5 - 1^2} = 2$和$l_{32} = (3 - 1 \cdot 1)/2 = 1$。第三列：$l_{33} = \sqrt{6 - 1^2 - 1^2} = 2$。所以
$$ \begin{bmatrix} 4 & 2 & 2 \\ 2 & 5 & 3 \\ 2 & 3 & 6 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 \\ 1 & 2 & 0 \\ 1 & 1 & 2 \end{bmatrix} \begin{bmatrix} 2 & 1 & 1 \\ 0 & 2 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
$A$的主元是对角线$L$上各元素的平方$4, 4, 4$。求解$A\mathbf{x} = (8, 10, 11)$时，从上往下先解$L\mathbf{y} = (8, 10, 11)$：$\mathbf{y} = (4, 3, 2)$。再从下往上解$L^{\mathsf T}\mathbf{x} = \mathbf{y}$：$\mathbf{x} = (1, 1, 1)$。
:::

兰兰函数逐行遵循@alg:cholesky。它仅读取$A$的下三角部分。

```go file=examples/A1/chol/chol.go region=cholesky
n := len(a)
l := make(Matrix, n)
for i := range l {
    l[i] = make([]float64, n)
}
for j := 0; j < n; j++ {
    d := a[j][j] // the pivot: a_jj less the squares in row j of L
    for k := 0; k < j; k++ {
        d -= l[j][k] * l[j][k]
    }
    if d <= 0 {
        return nil, ErrNotPositive
    }
    l[j][j] = math.Sqrt(d)
    for i := j + 1; i < n; i++ { // column j of L below the diagonal
        s := a[i][j]
        for k := 0; k < j; k++ {
            s -= l[i][k] * l[j][k]
        }
        l[i][j] = s / l[j][j]
    }
}
return l, nil
```

解$A\mathbf{x} = \mathbf{b}$时要做两次三角求解：先用$L$向下代入，再用$L^{\mathsf T}$向上代入，如@ex:sym-cholesky所示：

```go file=examples/A1/chol/chol.go region=solve
n := len(l)
y := make([]float64, n)
for i := 0; i < n; i++ { // L y = b
    s := b[i]
    for k := 0; k < i; k++ {
        s -= l[i][k] * y[k]
    }
    y[i] = s / l[i][i]
}
x := make([]float64, n)
for i := n - 1; i >= 0; i-- { // L^T x = y: column i of L is row i of L^T
    s := y[i]
    for k := i + 1; k < n; k++ {
        s -= l[k][i] * x[k]
    }
    x[i] = s / l[i][i]
}
return x
```

## 计算量与精度

步骤5的内层循环，对第$j$列对角线下方的每个$n - j$个元素做约$j$次乘法。对$j$求和，约需$\sum_j j(n - j) \approx n^3/6$次乘法和同样多次加法，总共约$n^3/3$次运算。用消元法解$LU$约需$\tfrac23 n^3$次运算。Cholesky方法省一半，因为对称，只需算一个三角部分。

它也无需行交换。在@sec:lu中，部分主元法将乘子保持在大小不超过1的范围内，以防止舍入误差增长。对于正定矩阵，上面的第一个方程给出$l_{j1}^2 + \dots + l_{jj}^2 = a_{jj}$，因此无论运算顺序如何，矩阵$L$中第$j$行的任一元素都不超过$\sqrt{a_{jj}}$。这些元素不会增长，且在不进行主元处理的情况下，计算出的因子是准确的[@higham2002，第10章]。

大型正定矩阵大多是零，比如工程中有限元法得到的矩阵。因子$L$只在某些位置保留$A$的零。@fig:cholesky-pattern显示了这有多依赖未知量的排列顺序。若一个满的行和列排在最前面，矩阵就得到满的$L$。同一矩阵把这个行和列移到最后，得到的$L$没有新的非零元素。处理大型稀疏矩阵的程序，先选一种未知量的顺序，让$L$保持稀疏[@golubvanloan2013，第11.1节]。

::: figure fig:cholesky-pattern {fig=a1-cholesky-pattern width=0.95}
$8 \times 8$阶正定矩阵及其Cholesky因子的非零元素。(a) 第一行和第一列都满的箭头矩阵。(b) 它的因子$L$是满的：浅色格子是$A$中为零、而$L$中不为零的21个元素。(c) 同一矩阵，未知量按相反顺序排列。(d) 它的因子中为0的元素位置与$A$的0的位置相同。
:::

::: pitfall pit:sym-cholesky-not-symmetric
该函数只读取下三角部分。输入非对称矩阵时，它不报错，而是返回"以该下三角部分构成的对称矩阵"的因子。调用前先检查矩阵是否对称，或按对称的方式构造矩阵，例如$R^{\mathsf T}R$。
:::

::: check chk:sym-cholesky
1. 求$\begin{bmatrix} 9 & 3 \\ 3 & 5 \end{bmatrix}$的Cholesky分解。
2. 运行 @alg:cholesky 在 $\begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}$ 上。它会停在何处？这说明了什么关于矩阵的问题？
3. @alg:cholesky在$n = 3$时要做多少次乘法？在@ex:sym-cholesky中数一数。
:::
