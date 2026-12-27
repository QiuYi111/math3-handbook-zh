---
title: 生成元与关系
---

## 表示

设$M$是有限生成的$R$-模，由$m_1, \dots, m_n$张成。由@prop:modh-quotient-of-free可知，映射$\pi: R^n \to M$满足$\pi(e_i) = m_i$是满射，且$M \cong R^n / K$满足$K = \ker\pi$。元素$(r_1, \dots, r_n)$属于$K$称为生成元之间的*关系*：$r_1 m_1 + \dots + r_n m_n = 0$。若$K$由有限多个关系张成，我们将这些关系作为矩阵的列。

::: definition def:modh-presentation (展示矩阵)
设$A$是定义在$R$上的$n \times k$矩阵，令$AR^k$为$R^n$中由其列张成的子模。矩阵$A$是模块$R^n / AR^k$的**表示矩阵**，也是与其同构的每一个模块的表示矩阵。
:::

::: lean def:modh-presentation
:::

模块$R^n/AR^k$有$n$个生成元，即$e_1, \dots, e_n$的类，以及$k$个关系，即$A$的列。它是映射$R^k \to R^n$的余核，也就是$v \mapsto Av$。以精确序列的形式表示为：
$$ R^k \xrightarrow{\ A\ } R^n \to M \to 0 . $$

::: example ex:modh-presentations (整数上的表示)
1. $1 \times 1$矩阵 $(n)$呈现 $\mathbb{Z}/n$：一个生成元 $e$ 和一个关系 $ne = 0$。
2. $2 \times 1$矩阵$\binom{2}{0}$表示$\mathbb{Z}/2 \oplus \mathbb{Z}$：两个生成元，以及一个关系$2e_1 = 0$。第二个生成元没有关系，因此它张成一个与$\mathbb{Z}$同构的模。
3. 对角矩阵$\operatorname{diag}(d_1, \dots, d_n)$表示$\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$。
4. 矩阵$\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$呈现$\mathbb{Z}^2/N \cong \mathbb{Z}/6$，通过@ex:modh-quotient。一个非对角矩阵可以呈现循环模。
:::

在$\mathbb{Z}$上，每个有限生成模都有表示矩阵：核$K$是$\mathbb{Z}^n$的子群，并且由 A3（@cor:fab-subgroup-fg）知其有限生成。对一般的环，$K$不一定有限生成（@exr:modh-not-finitely-generated）。第11章说明，只要$R$是诺特环，它就是有限生成的。

## 改变表示

不同的矩阵可以表示同一个模。A1 的行和列运算会改变矩阵，但保持模不变。

::: proposition prop:modh-change-presentation (等价矩阵表示相同的模)
设$A$是$R$上的$n \times k$矩阵，$P$和$Q$分别是$R$上尺寸为$n \times n$和$k \times k$的可逆矩阵。则$R^n / AR^k \cong R^n / (PAQ)R^k$。
:::

::: proof
由于$Q$可逆，$v \mapsto Qv$把$R^k$满射到$R^k$上，因此$(AQ)R^k = A(QR^k) = AR^k$。映射$v \mapsto Pv$是$R^n$的自同构，把$AR^k$满射到$PAR^k$上。因此，对$R^n \to R^n/PAR^k$、$v \mapsto Pv + PAR^k$应用第一同构定理，它诱导出同构$R^n/AR^k \to R^n/PAR^k$。把$AQ$代入$A$的位置来应用此结论。
:::

::: lean prop:modh-change-presentation
:::

在$\mathbb{Z}$上，可逆矩阵就是行列式为$\pm 1$（@prop:modh-free-matrices）的矩阵。因此允许使用 A3 第8章中的初等运算。这些运算交换两行或两列，把一行（或一列）的整数倍加到另一行（或一列）上，或改变一行（或一列）的符号。A3 的 Smith 标准形（@thm:fab-smith）用这些运算把$A$化为对角形式，然后按例3读出模。第9章在每个主理想整环上都这样做。

运算子的模的表示已出现在A2中。

::: proposition prop:modh-operator-presentation (算子的模)
设$A$是域$F$上的$n \times n$矩阵，$V_A$是$F[x]$-模$F^n$，其中$x$的作用为$A$。则$xI - A$是$V_A$的表示矩阵：$V_A \cong F[x]^n / (xI - A)F[x]^n$。
:::

::: proof
这是 A2 的@lem:rcf-presentation。映射$F[x]^n \to V_A$，$e_i \mapsto e_i$，是满射，其核由$xI - A$的列张成。
:::

因此，A2 的有理标准形就是表示矩阵$xI - A$在$F[x]$上的 Smith 标准形，把它读作一个模。第10章用第9章的理论讲述这一内容。

## 整数上的模的阶

设$A$为一个由整数构成的$n \times k$矩阵，且$M = \mathbb{Z}^n / A\mathbb{Z}^k$。$M$是有限的吗？它有多少个元素？列运算足以回答这个问题。根据@prop:modh-change-presentation在$P = I$情形下的证明，它们保持由各列张成的子模$A\mathbb{Z}^k$不变。对两列应用欧几里得算法，可以使某一行的一个元素变为零，如A3所示。因此，可以把各列化为阶梯形：每个非零列都有一个正的首个非零元素，称为它的“主元”，且主元从左到右依次沿行向下移动。

::: algorithm alg:modh-quotient-order (整数上模的阶)
1. $c \gets 1$，下一个要放置的列
2. 对每一行$i$，从$1$到$n$，当$c \leq k$时
3. | 每列$j > c$
4. | | 当$a_{ij} \neq 0$成立时：令$q$为$a_{ic}$除以$a_{ij}$的商，从第$c$列中减去$q$倍的第$j$列，并交换第$c$列与第$j$列
5. | 若 $a_{ic} \neq 0$
6. | | 若$a_{ic} < 0$，把第$c$列的符号变号
7. | | 记录主元$h_i = a_{ic}$，并执行$c \gets c + 1$
8. 若某行无主元，返回“无限”
9. 返回 $h_1 h_2 \cdots h_n$
:::

第4步中，商$q$是$a_{ic}/a_{ij}$向$0$方向舍入，如同Go语言的整数除法。每次执行第4步，都将$a_{ij}$替换为绝对值更小的余数，因此循环会终止，此时$a_{ic}$是原来各项的最大公约数。

::: proposition prop:modh-quotient-order (由主元得到阶)
设$H$是由@alg:modh-quotient-order得到的$A$的阶梯形。如果每一行都有主元，那么$\mathbb{Z}^n/A\mathbb{Z}^k$的每个元素都恰有一个代表元$(v_1, \dots, v_n)$，满足对所有的$i$都有$0 \leq v_i < h_i$，并且模有$h_1 \cdots h_n$个元素。如果某一行没有主元，则该模是无限的。对于方阵$A$，该模是有限的当且仅当$\det A \neq 0$，此时它的阶为$|\det A|$。
:::

::: proof
$H$的列张成$A\mathbb{Z}^k$。假设每一行都有主元。那么主元列构成一个下三角$n \times n$矩阵，对角线上是$h_i$，其余各列全为零。给定$v$，减去第一列的$\lfloor v_1 / h_1 \rfloor$倍，使$v_1$变为$0 \leq v_1 < h_1$。这只改变第$1$行及以下各行。然后对第$2$行和第二列做同样的操作，依此类推。这样就得到了方框中的一个代表元。方框中两个代表元若相差$\sum_i t_i H_i$中的一个元素，则它们满足$t_1 h_1 = v_1 - v'_1$，其中$|v_1 - v'_1| < h_1$，所以$t_1 = 0$。然后以同样的方式得到$t_2 = 0$，依此类推。因此代表元是唯一的。

假设第$i$行没有主元。我们证明向量$te_i$($t \in \mathbb{Z}$)属于不同的类。设$(t - t')e_i = \sum_j u_j H_j$，其中$H_j$是$H$的各列。按顺序取主元在第$i$行以上的各列。第一列的主元位于这样一行：该行中其他各列以及$e_i$都为零，因此它的系数$u_j$为$0$。第二列也同样，依此类推。其余各列的主元都在第$i$行以下，所以它们在第$i$行处为零。这样第$i$行就给出$t - t' = 0$。因此该模是无限的。

对于方阵$A$，保留$H$中的零列，使$H$为$n \times n$。列运算只改变行列式的符号，所以$|\det A| = |\det H|$。如果每一行都有主元，则$H$是下三角矩阵，对角线上是$h_i$，并且$|\det A| = h_1 \cdots h_n$。否则，$H$的非零列少于$n$个，因此$\det A = \det H = 0$。
:::

Go语言包`examples/A4/zmodule`实现该算法。下面的代码把各列化为阶梯形。矩阵按行存储，书中第$i$行对应Go中的第$i - 1$行。

```go file=examples/A4/zmodule/zmodule.go region=hermite
// HermiteForm brings the columns of a to echelon form by the column
// operations of Z: swap two columns, subtract a multiple of one column from
// another, change the sign of a column. Each operation keeps the subgroup
// spanned by the columns. Row i is cleared to the right of the next pivot
// column by Euclid's algorithm on the columns.
func HermiteForm(a Matrix) Hermite {
    n := len(a)
    m := 0
    if n > 0 {
        m = len(a[0])
    }
    h := make(Matrix, n)
    for i := range a {
        h[i] = append([]int64(nil), a[i]...)
    }
    subCol := func(k, j int, q int64) { // column k -= q * column j
        for i := range h {
            h[i][k] = add(h[i][k], -mul(q, h[i][j]))
        }
    }
    swapCol := func(k, j int) {
        for i := range h {
            h[i][k], h[i][j] = h[i][j], h[i][k]
        }
    }
    var pivot []int
    k := 0
    for i := 0; i < n && k < m; i++ {
        for j := k + 1; j < m; j++ {
            for h[i][j] != 0 {
                subCol(k, j, h[i][k]/h[i][j])
                swapCol(k, j)
            }
        }
        if h[i][k] == 0 {
            continue // no pivot in row i
        }
        if h[i][k] < 0 {
            subCol(k, k, 2) // column k -= 2 * column k changes its sign
        }
        pivot = append(pivot, i)
        k++
    }
    for i := range h {
        h[i] = h[i][:k]
    }
    return Hermite{Rows: n, H: h, Pivot: pivot}
}
```

下面的代码把一个向量化为方框中的代表元，如@prop:modh-quotient-order的证明所示。一个向量属于$A\mathbb{Z}^k$当且仅当它的代表元是$0$。该证明表明，即使某些行没有主元，约简得到的标准形式也同样成立：这些行不会改变。

```go file=examples/A4/zmodule/zmodule.go region=reduce
// Reduce returns the normal form of b modulo the span of the columns of H.
// Row by row, a pivot row is brought into the range from 0 to the pivot
// minus 1 by subtracting a multiple of its column, and the other rows are
// left alone. Two vectors have the same normal form exactly when their
// difference lies in the span.
func (h Hermite) Reduce(b []int64) []int64 {
    if len(b) != h.Rows {
        panic("zmodule: the vector has the wrong length")
    }
    r := append([]int64(nil), b...)
    for k, i := range h.Pivot {
        q := floorDiv(r[i], h.H[i][k])
        for row := i; row < h.Rows; row++ {
            r[row] = add(r[row], -mul(q, h.H[row][k]))
        }
    }
    return r
}

// Contains reports whether b lies in the span of the columns of H.
func (h Hermite) Contains(b []int64) bool {
    for _, v := range h.Reduce(b) {
        if v != 0 {
            return false
        }
    }
    return true
}
```

阶是各主元的乘积。

```go file=examples/A4/zmodule/zmodule.go region=order
// Order returns the number of elements of Z^n / A Z^m. The module is finite
// exactly when every row of the Hermite form has a pivot, and then its order
// is the product of the pivots. For a square matrix A this product is
// |det A|.
func Order(a Matrix) (order int64, finite bool) {
    h := HermiteForm(a)
    if len(h.Pivot) < h.Rows {
        return 0, false
    }
    order = 1
    for k, i := range h.Pivot {
        order = mul(order, h.H[i][k])
    }
    return order, true
}
```

::: example ex:modh-presentation-run (算法的一次运行)
取$A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$。在第$1$行，第4步从第$1$列减去$2$倍的第$2$列，并交换两列。两列变为$(1, 3)$和$(0, -6)$。在第$2$行，主元$-6$变号。因此$H = \begin{pmatrix} 1 & 0 \\ 3 & 6 \end{pmatrix}$，阶为$1 \cdot 6 = 6 = \det A$，代表元为$(0, 0), (0, 1), \dots, (0, 5)$。该模是循环模，由$e_2$的类生成，正如@ex:modh-quotient中手算所得。向量$(5, 7)$化为$(0, 4)$。@fig:modh-presentation展示了三个阶段。
:::

::: figure fig:modh-presentation {fig=a4-modh-presentation width=0.9}
从表示到模。左：矩阵$A$，其列为$(2, 0)$和$(1, 3)$，是两个生成元上的两个关系。中：阶梯形$H$，主元为$1$和$6$。右：六个代表元$(0, j)$，对应$\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/6$中的每个元素。
:::

该包的测试用方框内的搜索来检验算法。测试取随机的小矩阵，并检查每个元素很小的向量$v$是否都使$Av$化为$0$。对于方阵，测试检查阶是否为$|\det A|$，并检查各分量为$0$到阶减$1$的向量是否恰好分成这么多个类。列运算过程中矩阵元素可能增大。该包使用64位整数，溢出时报错停止，因此适合小例子。第9章加入行运算并计算史密斯标准形。

::: check chk:modh-presentations
1. 写出$\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$的一个表示矩阵。
2. 使用@prop:modh-quotient-order求$\mathbb{Z}^2 / A\mathbb{Z}^2$在$A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$中的阶。
3. 对$1 \times 2$矩阵$(4 \ \ 6)$运行@alg:modh-quotient-order。它表示哪个模？
:::
