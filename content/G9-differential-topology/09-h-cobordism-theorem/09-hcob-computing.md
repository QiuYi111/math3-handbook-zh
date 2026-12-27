---
title: 计算
---

@thm:hcob-basis的证明表明，滑动能到达每个基。程序可以找到这些滑动。输入是只含两个指标柄的配边的矩阵$D_{\lambda+1}$，输出是一组滑动，最后得到单位矩阵。第二个函数检验这份列表，因此你无须信任第一个。

## 从矩阵到列表

设$W$只有$c$个指标为$\lambda$的柄$g_1, \dots, g_c$，以及$c$个指标为$\lambda + 1$的柄$h_1, \dots, h_c$，没有别的柄。若$W$是 h-配边，则$\det D_{\lambda+1} = \pm 1$。第$i$列属于$h_i$。若把$h_i$以符号$m$滑过$h_j$共$|m|$次，则第$i$列变为第$i$列加$m$倍第$j$列。

::: algorithm alg:hcob-reduce (滑到单位矩阵)
输入：一个满足$\det D \neq 0$的$c \times c$整数矩阵$D$。对每个$k = 1, \dots, c$，执行步骤 1 至 4。

1. 在$d_{kk}, \dots, d_{kc}$的各项中，选取一个非零项$d_{ks}$，其绝对值最小。
2. 若$d_{ks}$不能整除所有这些元素，则对每个满足$j \geq k$且$j \neq s$的列，从中减去第$s$列的$q$倍。这里$q$是商$d_{kj}/d_{ks}$向$0$取整的值。回到步骤 1。
3. 设$g = |d_{ks}|$。若$k < c$，则在第$k, \dots, c$列之间用一两次滑动，把$d_{kk}$变为$g$。
4. 从其他各列中减去第$k$列的适当倍数，使第$k$行其余元素都在$0$和$g - 1$之间。

如果$d_{cc} < 0$在末端，就改变最后一个把手的方向。

输出：新矩阵、滑动列表，以及方向是否被改变。
:::

*为何正确。* 每次滑动都把$D$变为$D(I + mE_{ji})$，并保持行列式不变。第 2 步中每个余数的绝对值都小于$|d_{ks}|$，且至少有一个不为$0$，因此第 1 步的最小值会减小，循环终止。第 2 步之后，数$g$是$d_{kk}, \dots, d_{kc}$的最大公约数。第 3 步中这些元素都是$d_{ks}$的倍数。若$s \neq k$，把$h_k$滑过$h_s$一次就得到值$g$。若$s = k$且$d_{kk} = -g$，先把$h_{k+1}$滑过$h_k$一次，使值$g$进入第$k + 1$列。由于$g$整除$d_{kk}, \dots, d_{kc}$，第 4 步使第$k$行对角线后的元素都为$0$。此后的滑动只用第$k$列之后的列，所以不改变第$k$行。

最后矩阵是上三角矩阵。它的行列式是$c$值的$g$，且在符号上等于输入矩阵的行列式。如果这是$\pm 1$，则每个$g$都是$1$，第4步后对角线两侧只剩下零。结果是单位矩阵。

```go file=examples/G9/hcobordism/reduce.go region=slides
// Slide says that the handle H slides over the handle Over, M times with the
// sign of M. Column H becomes column H plus M times column Over.
type Slide struct {
    H, Over int
    M       *big.Int
}

func (d Matrix) do(s Slide) {
    t := new(big.Int)
    for i := range d {
        d[i][s.H].Add(d[i][s.H], t.Mul(s.M, d[i][s.Over]))
    }
}

// flip changes the orientation of the core of the last handle.
func (d Matrix) flip() {
    for i := range d {
        d[i][len(d)-1].Neg(d[i][len(d)-1])
    }
}

// Reduction is the result of Reduce.
type Reduction struct {
    D       Matrix
    Slides  []Slide
    Flip    bool // one change of orientation at the end
    Largest *big.Int
}
```

在程序中，列表的每一行表示沿一个方向滑动的$m$次。这些数是任意大小的整数。文件中`Reduce`之后的三个函数分别找出最小元素、检验整除性和计算$-q$。

```go file=examples/G9/hcobordism/reduce.go region=reduce
// Reduce brings d to the unit matrix if the determinant is 1 or -1. For
// another determinant that is not 0 it ends with a triangular matrix whose
// diagonal is positive. It returns false if the determinant is 0.
func Reduce(d Matrix) (Reduction, bool) {
    r := Reduction{D: d.Copy(), Largest: d.Largest()}
    d = r.D
    slide := func(h, over int, m *big.Int) {
        if m.Sign() == 0 {
            return
        }
        r.Slides = append(r.Slides, Slide{h, over, m})
        d.do(r.Slides[len(r.Slides)-1])
        if l := d.Largest(); l.Cmp(r.Largest) > 0 {
            r.Largest = l
        }
    }
    last := len(d) - 1
    for k, row := range d {
        s := pivot(row, k)
        for s >= 0 && !divides(row, k, s) {
            for j := k; j <= last; j++ {
                if j != s {
                    slide(j, s, minusQuo(row[j], row[s]))
                }
            }
            s = pivot(row, k)
        }
        if s < 0 {
            return r, false
        }
        g := new(big.Int).Abs(row[s])
        if s == k && row[k].Sign() < 0 && k < last {
            s = k + 1
            slide(s, k, minusQuo(new(big.Int).Sub(row[s], g), row[k]))
        }
        if s != k {
            slide(k, s, minusQuo(new(big.Int).Sub(row[k], g), row[s]))
        }
        for j := 0; j <= last; j++ {
            if j != k {
                q := new(big.Int).Div(row[j], row[k])
                slide(j, k, q.Neg(q))
            }
        }
    }
    if d[last][last].Sign() < 0 {
        r.Flip = true
        d.flip()
    }
    return r, true
}
```

## 独立的查验

::: algorithm alg:hcob-check (检验滑动列表)
输入：矩阵$D$、最终矩阵$D'$和列表。

1. 从$D'$开始。如果方向发生了改变，将其恢复。然后从末尾开始遍历列表，将$-m$放在$m$的位置。将结果与$D$进行比较。
2. 从单位矩阵出发，按顺序执行列表中的所有步骤。若方向被改变过，再改变最后一列的符号。这样得到矩阵$P$。将$DP$与$D'$比较。

如果两个比较都成立，则输出：是。
:::

*为何正确。* 带$-m$的滑动是带$m$的滑动的逆。因此，若列表把$D$变到$D'$，第 1 步恰好得到$D$。各步和变号都从右侧相乘，所以它们的矩阵乘积是$P$，即$DP = D'$。这就是@thm:hcob-basis中的基变换。

```go file=examples/G9/hcobordism/reduce.go region=check
// Undo starts from the reduced matrix and makes all steps backwards.
func Undo(r Reduction) Matrix {
    d := r.D.Copy()
    if r.Flip {
        d.flip()
    }
    for i := len(r.Slides) - 1; i >= 0; i-- {
        s := r.Slides[i]
        d.do(Slide{s.H, s.Over, new(big.Int).Neg(s.M)})
    }
    return d
}

// Basis returns the matrix P of the new basis. Its columns are the classes
// of the handles after the slides, written in the old basis.
func Basis(r Reduction) Matrix {
    p := Identity(len(r.D))
    for _, s := range r.Slides {
        p.do(s)
    }
    if r.Flip {
        p.flip()
    }
    return p
}

// Check says whether the steps lead from d to the reduced matrix.
func Check(d Matrix, r Reduction) bool {
    return Undo(r).Equal(d) && d.Times(Basis(r)).Equal(r.D)
}
```

第二次比较可由第一次推出。我们两次都做，因为$P$本身也有用：它的各列说明，新柄对应旧柄的哪些组合。

::: example ex:hcob-list (大小为 3 的列表)
对于左边的矩阵，程序在七行后返回单位矩阵：
$$ \begin{pmatrix} 7 & 5 & 3 \\ 4 & 3 & 2 \\ 5 & 3 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 2 \\ 1 & 1 & 2 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 1 & -1 & -1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & -1 & 1 \end{pmatrix} \longrightarrow \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$ {#eq:hcob-list}
兰兰将$h_1$滑过$h_3$两次，再将$h_2$滑过$h_3$一次，每次带符号$-1$。然后将$h_2$滑过$h_1$两次，再将$h_3$滑过$h_1$三次，同时将$h_3$滑过$h_2$两次，全部带符号$-1$。最后将$h_1$滑过$h_3$一次，带符号$-1$，并将$h_2$滑过$h_3$一次，带符号$+1$。因此，一个至少为$6$维且具有该矩阵以及平凡基本群的余 bordism 是一个圆柱体。
:::

对于矩阵$(2)$，列表为空，结果为$(2)$，正如@ex:hcob-matrix-two所述，必须如此。对于行列式$2$，程序最终得到一个对角线上有一个元素$2$的三角矩阵。

## 列表有多长？

我们生成了 500 个行列式为$1$的随机矩阵。大小为$c$的矩阵是$6c$个随机矩阵$I \pm E_{ji}$的乘积。程序把它们都化成了单位矩阵，每份列表也都通过了检验。

| 大小 | 矩阵数 | 行数，平均 | 行数，最多 | 开头位数 | 过程中位数 |
| --- | --- | --- | --- | --- | --- |
| 2 | 72 | 3.5 | 9 | 3 | 3 |
| 3 | 72 | 9.2 | 14 | 2 | 2 |
| 4 | 72 | 16.2 | 22 | 2 | 4 |
| 5 | 71 | 24.2 | 36 | 2 | 5 |
| 6 | 71 | 35.6 | 56 | 2 | 5 |
| 7 | 71 | 51.2 | 71 | 2 | 9 |
| 8 | 71 | 67.1 | 88 | 2 | 10 |

最后两列给出最大元素（即最大绝对值元素）的位数，分别针对初始矩阵和过程中出现的所有矩阵。行数约为$c^2$，但元素会变大：大小为$8$的矩阵开头至多两位，最后达到十位。包含较大$m$的一行代表$|m|$次滑动。因此列表写起来短，但在柄上执行时要做的滑动很多。

该程序处理证明中的代数部分，不找出滑动的弧，也不找出 Whitney 盘。对于这些，定理只给出存在性。

::: check chk:hcob-computing
1. 用手按@alg:hcob-reduce的方法把$\begin{pmatrix} 5 & 2 \\ 7 & 3 \end{pmatrix}$化为单位矩阵。列表有多少行？共有多少次滑动？
2. 为什么行列式为$2$的矩阵即使改变方向也无法达到单位矩阵？
3. 有一份列表通过了检验。这份列表本身能否给出柄的运动，使$W$变成圆柱体？
:::
