---
title: 计算
---

矩阵$D_1, \dots, D_n$包含带有柄的流形的同调。一个程序用精确整数计算它，并能指出哪些柄的组合是生成元，以及哪些滑动可导致简单分解。

## 同调的生成元

@thm:shom-snf-homology给出了由矩阵的Smith标准形得到的群。其证明还表明：如果我们保持行变换，就会得到生成这些群的循环。

::: algorithm alg:hndl-homology (柄分解的同调与循环)
$D_1, \dots, D_n$的矩阵，带有@eq:hndl-complex，以及$D_0 = 0$和$D_{n+1} = 0$。对每一个$\lambda = 0, \dots, n$执行以下操作。

1. 计算$U D_{\lambda+1} V = S$，即smith标准形，使用可逆矩阵$U$和$V$。对初始为单位矩阵$P$的矩阵，应用每行变换的逆操作到其列上，使得$P = U^{-1}$成立。令$d_1, \dots, d_r$为$S$的非零项，$e_1, \dots, e_c$为$P$的列。
2. 对于每个$i \leq r$带$d_i > 1$，返回和项$\mathbb{Z}/d_i$，循环为$e_i$。
3. 设矩阵$P'$的列向量为$e_{r+1}, \dots, e_c$。计算$U' (D_\lambda P') V' = S'$，并令$r'$为矩阵$S'$的非零元素个数。
4. 每列$P'V'$在前$r'$列之后，返回一个和项$\mathbb{Z}$，该列作为循环。
:::

*为何正确。* 由@thm:shom-snf-homology的证明可知，$D_{\lambda+1}$的像具有基$d_1e_1, \dots, d_re_r$。$D_\lambda$的核是$e_1, \dots, e_r$的张成空间与$e_{r+1}, \dots, e_c$张成空间中核的和。第二个核是$P'$作用在$D_\lambda P'$的核上的结果，而这个核以$V'$的最后几列作为基。

函数`Smith`保持$U$、$P$和$V$。它选取绝对值最小的项作为枢轴，一次遍历使最小值变小，直到余数为零为止。

```go file=examples/G9/handles/smith.go region=smith
// Form is the Smith normal form S = U D V of an integer matrix D. P is the
// inverse of U, and Rank is the number of entries of S that are not 0.
type Form struct {
    S, U, P, V *Matrix
    Rank       int
}

// Smith computes the normal form of d.
func Smith(d *Matrix) *Form {
    f := &Form{S: d.Copy(), U: Identity(d.Rows), P: Identity(d.Rows), V: Identity(d.Cols)}
    for {
        t := f.Rank
        r, c := f.S.least(t, nil, nil)
        if r < 0 {
            return f
        }
        f.S.swapRows(t, r)
        f.U.swapRows(t, r)
        f.P.swapCols(t, r)
        f.S.swapCols(t, c)
        f.V.swapCols(t, c)
        if f.clear(t) {
            f.Rank++
        }
    }
}

// row adds x times row j != i to row i of S and keeps S = U D V and U P = 1.
func (f *Form) row(i, j int, x *big.Int) {
    f.S.addRow(i, j, x)
    f.U.addRow(i, j, x)
    f.P.addCol(j, i, new(big.Int).Neg(x))
}

// clear uses the pivot at (t, t) on its column, its row and the block behind
// it. It returns false if an entry with a smaller absolute value appeared.
func (f *Form) clear(t int) bool {
    s, done := f.S, true
    for i := t + 1; i < s.Rows; i++ {
        f.row(i, t, minus(s.A[i][t], s.A[t][t]))
        done = done && s.A[i][t].Sign() == 0
    }
    for j := t + 1; j < s.Cols; j++ {
        q := minus(s.A[t][j], s.A[t][t])
        s.addCol(j, t, q)
        f.V.addCol(j, t, q)
        done = done && s.A[t][j].Sign() == 0
    }
    for i := t + 1; done && i < s.Rows; i++ {
        for j := t + 1; j < s.Cols; j++ {
            if new(big.Int).Rem(s.A[i][j], s.A[t][t]).Sign() != 0 {
                f.row(t, i, big.NewInt(1)) // the next pass finds a remainder in row t
                return false
            }
        }
    }
    if done && s.A[t][t].Sign() < 0 {
        x := big.NewInt(-2) // the factor 1 - 2 = -1, which is its own inverse
        s.addRow(t, t, x)
        f.U.addRow(t, t, x)
        f.P.addCol(t, t, x)
    }
    return done
}
```

$U$和$V$中的数值可能会变得很大，因此程序使用任意大小的整数。第二个函数遵循该算法。

```go file=examples/G9/handles/smith.go region=homology
// Group is a homology group: Z^Free and the cyclic groups of the orders in
// Torsion. Column i of Cycles is a cycle that generates the summand i, where
// the summands of finite order come first.
type Group struct {
    Free    int
    Torsion []*big.Int
    Cycles  *Matrix
}

// Homology returns the groups H_0, ..., H_n of the complex with the matrices
// d[1], ..., d[n]. The entry d[0] has no rows and one column for each 0-handle.
func Homology(d []*Matrix) []Group {
    groups := make([]Group, len(d))
    for k := range d {
        next := Zero(d[k].Cols, 0)
        if k+1 < len(d) {
            next = d[k+1]
        }
        f := Smith(next)
        rest := f.P.columns(f.Rank)
        g := Smith(d[k].Times(rest))
        free := rest.Times(g.V).columns(g.Rank)
        h := Group{Free: free.Cols, Cycles: free}
        for i := f.Rank - 1; i >= 0; i-- {
            if a := f.S.A[i][i]; a.Cmp(big.NewInt(1)) > 0 {
                h.Torsion = append([]*big.Int{a}, h.Torsion...)
                h.Cycles = before(f.P, i, h.Cycles)
            }
        }
        groups[k] = h
    }
    return groups
}
```

对于$L(5, 2)$，使用矩阵$(0)$、$(5)$、$(0)$，得到$\mathbb{Z}$、$\mathbb{Z}/5$、$0$、$\mathbb{Z}$，如@ex:hndl-lens-matrices所示。对于@ex:hndl-slide-klein的克莱因瓶，得到$H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$。阶为$2$的循环是$e_1 = h_1 + h_2$，即穿过两个条带各一次的曲线。盖的连接圆在$C_1$中是该循环的两倍。

## 幻灯片记录

smith 正规形结合了三件事：滑动、柄的新的数值以及新的方向。我们现在只使用滑动，且不要求 $d_1 \mid d_2 \mid \cdots$。我们停止于一个每行和每列至多有一个非零项的矩阵。

::: algorithm alg:hndl-slides (滑动简化)
分解的矩阵$D = D_{\lambda+1}$。其行属于索引$\lambda$的柄$g_1, \dots, g_a$，其列属于索引$\lambda + 1$的柄$h_1, \dots, h_c$。

1. 在未标注的行和列中，找出绝对值最小的项$d_{rs} \neq 0$。如果不存在这样的项，则停止。
2. 对每个满足$j \neq s$的列，令$q$为商$d_{rj}/d_{rs}$朝$0$的方向取整所得的数。将$h_j$滑过$h_s$共$-q$次。列$j$变为列$j$减去$q$乘以列$s$。
3. 每行$i \neq r$，令$q$为商$d_{is}/d_{rs}$，向$0$舍入。将$g_r$向右滑动$g_i$位，共$q$次。第$i$行变为第$i$行减去$q$倍的第$r$行。
4. 如果行$r$和列$s$的所有其他元素都是$0$，就标记这一行和这一列。转到第 1 步。

矩阵和幻灯片列表。
:::

*为何正确。* 滑动对矩阵的影响是 @eq:hndl-slide-action。关于第3步，请参见 @pit:hndl-slide-row。一个已标记的行和列仅包含主元，因此后续步骤不会改变它们。在第2步中，列 $s$ 在已标记的行中具有元素 $0$，而在第3步中，行 $r$ 在已标记的列中具有元素 $0$。如果在第4步中的某个元素不是 $0$，则其绝对值小于 $|d_{rs}|$。因此，第1步中的最小绝对值会减小，直到某一行和某一列被标记。算法在有限步后停止。

```go file=examples/G9/handles/slides.go region=slides
// Slide says that the handle From slides over the handle Over, M times with
// the sign of M. Upper tells which side of the matrix moves: the handles of
// the columns if it is true, the handles of the rows if it is false.
type Slide struct {
    Upper      bool
    From, Over int
    M          *big.Int
}

// Do changes the matrix as the slide does. For a column handle the column
// From changes. For a row handle the row Over changes, with the other sign.
func (s Slide) Do(d *Matrix) {
    if s.Upper {
        d.addCol(s.From, s.Over, s.M)
    } else {
        d.addRow(s.Over, s.From, new(big.Int).Neg(s.M))
    }
}

// Reduce finds slides after which each row and each column of d has at most
// one entry that is not 0. It returns the new matrix and the slides in order.
func Reduce(d *Matrix) (*Matrix, []Slide) {
    d = d.Copy()
    var list []Slide
    do := func(s Slide) {
        if s.M.Sign() != 0 {
            s.Do(d)
            list = append(list, s)
        }
    }
    rowDone, colDone := make([]bool, d.Rows), make([]bool, d.Cols)
    for {
        r, c := d.least(0, rowDone, colDone)
        if r < 0 {
            return d, list
        }
        zero := true
        for j := 0; j < d.Cols; j++ {
            if j != c {
                do(Slide{true, j, c, minus(d.A[r][j], d.A[r][c])})
                zero = zero && d.A[r][j].Sign() == 0
            }
        }
        for i := 0; i < d.Rows; i++ {
            if i != r {
                do(Slide{false, r, i, new(big.Int).Quo(d.A[i][c], d.A[r][c])})
                zero = zero && d.A[i][c].Sign() == 0
            }
        }
        rowDone[r], colDone[c] = zero, zero
    }
}
```

::: example ex:hndl-reduction (两个把手除以两个把手)
有两个$\lambda$-柄$g_1$、$g_2$和两个$(\lambda+1)$-柄$h_1$、$h_2$，其矩阵为$\begin{pmatrix} 2 & 3 \\ 4 & 8 \end{pmatrix}$。该程序返回此列表：

| 步骤 | 幻灯片 | 时间 | 新矩阵 |
| --- | --- | --- | --- |
| 1 | $h_2$除以$h_1$ | $-1$ | $\begin{pmatrix} 2 & 1 \\ 4 & 4 \end{pmatrix}$ |
| 2 | $g_1$除以$g_2$ | $2$ | $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ |
| 3 | $h_1$除以$h_2$ | $-2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 2 \end{pmatrix}$ |
| 4 | $g_1$除以$g_2$ | $2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 0 \end{pmatrix}$ |

七张幻灯片之后，$h_2$在$g_1$上运行一次（带符号计数），而$h_1$在$g_2$上运行四次。余核是$\mathbb{Z}/4$，与行列式$16 - 12 = 4$一致。
:::

哪些列表是运动？根据@prop:hndl-slide的第3部分，如果满足$2 \leq \lambda$和$\lambda + 1 \leq n - 2$，且上边界相连，则每一步都是柄的实运动。因此维度至少为$5$。在低维情况下，该列表仅是代数内容。

*两个不同的问题。* 对于矩阵 $E_8$ 的 @ex:hndl-e8，程序用第二种方法求出行列式 $1$，化简过程在列表的第25行后结束，得到八个项 $\pm 1$。因此，余核是 $0$。此处程序可以独立地改变行和列。而 $W_L$ 的2柄的滑动则同时改变行和列，通过 @eq:hndl-slide-form。在这种操作下，$E_8$ 永远不会变为对角阵且对角线项为 $\pm 1$：所有对角线项 $n_i$ 都是偶数，且 $n_i + n_j \pm 2\operatorname{lk}(K_i, K_j)$ 也是偶数。

*测试部分。* 对于$200$个随机矩阵，测试会乘出$U D V = S$和$UP = I$。对于$200$个具有四个组的随机复流形，测试会在列表的每一行后重新计算同调，总共进行860次，结果始终相同。

::: check chk:hndl-computing
1. 求 $H_1$，并手动找出 $D_1 = 0$ 和 $D_2 = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$ 的有限阶生成元。
2. 在@alg:hndl-slides的第3步中，如果$g_1$滑过$g_2$，哪一行会改变？它有什么符号？
3. 简化后的矩阵有一个元素$\pm 1$。这两个把手构成标准对吗？
:::
