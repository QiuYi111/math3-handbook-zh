---
title: Smith标准形
---

## 形式

设$R$是一个主理想整环。回想一下：$a \mid b$的意思是，对某个$c \in R$有$b = ca$；每个元素都整除$0$；而$0$只整除$0$。

::: definition def:snf-smith-form (Smith标准形)
一个$n \times k$矩阵$D$，若对$R$中的元素，当$i \neq j$时$d_{ij} = 0$，且其对角元$d_1 = d_{11}, \dots, d_m = d_{mm}$满足下列条件，就称它处于**主理想整环上的Smith标准形**：其中$m = \min(n, k)$，
$$ d_1 \mid d_2 \mid \dots \mid d_m . $$
:::

::: lean def:snf-smith-form
:::

因为$0$只整除$0$，所以对角线上的零元排在最后。于是$D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$，其中$d_1, \dots, d_r$非零，我们称$r$为$D$的*秩*。每个$d_i$都可以换成它的相伴元$u_i d_i$，其中$u_i$是单位，这可以通过将第$i$行乘以$u_i$做到。在$\mathbb{Z}$上，我们使$d_i$为正，得到A3中的@def:fab-smith-form形式。在$F[x]$上，我们使它们为首一多项式，得到A2中的@def:rcf-smith-form形式。

## 贝祖步

在欧几里得域中，A2和A3用一个更小的余式替换矩阵中的元素。在主理想整环中可能没有带余除法，但有最大公约数，而且最大公约数是这两个元素的组合（@prop:ufd-pid-bezout）。用一个$2 \times 2$矩阵做一步，就能把最大公约数放到相应位置。

::: lemma lem:snf-bezout-step (贝祖步)
设$a, b \in R$，且不被同时$0$；再设$g = sa + tb$是$a$和$b$的最大公约数，并满足$s, t \in R$。则
$$ U = \begin{pmatrix} s & t \\ -b/g & a/g \end{pmatrix} \quad \text{has} \quad \det U = 1 \quad \text{and} \quad U \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} g \\ 0 \end{pmatrix} . $$
:::

::: proof
因为$g$整除$a$和$b$，所以$a/g$和$b/g$都属于$R$。于是$\det U = s \cdot a/g + t \cdot b/g = (sa + tb)/g = 1$。$U(a, b)$的第一个元素是$sa + tb = g$，第二个元素是$-ba/g + ab/g = 0$。
:::

::: lean lem:snf-bezout-step
:::

要对矩阵的第$i$行和第$j$行用$U$，取单位矩阵，把$U$的元素分别填入位置$(i, i)$、$(i, j)$、$(j, i)$和$(j, j)$。所得矩阵的行列式是$1$，所以它可逆；左乘它会把第$i$行和第$j$行分别换成组合$s \cdot \text{row } i + t \cdot \text{row } j$和$-b/g \cdot \text{row } i + a/g \cdot \text{row } j$。对列，右乘$U$的转置，把行$(a \ \ b)$变成$(g \ \ 0)$。@fig:snf-bezout-step展示了在$\mathbb{Z}$上的一个贝祖步。

::: figure fig:snf-bezout-step {fig=a4-snf-bezout-step width=0.9}
在$\mathbb{Z}$上的一个贝祖步。左图：矩阵$U$的行列式为$1$，它把列$(4, 6)$变成$(2, 0)$，因为$2 = (-1) \cdot 4 + 1 \cdot 6$。右图：在数轴上标出$4$的倍数和$6$的倍数，它们的组合$4s + 6t$正是$2$的倍数，即理想$(4, 6) = (2)$。
:::

我们需要一个衡量大小的量，它在最大公约数替换某一元素时减小。由@thm:ufd-pid-ufd可知，$R$是唯一分解整环。对$a \neq 0$，设$\ell(a)$是$a$的不可约因子个数（按重数计），使得$\ell(a) = 0$当且仅当$a$是单位。若$b \mid a$，则$\ell(b) \leq \ell(a)$，且等号成立当且仅当$b$和$a$相伴。在$\mathbb{Z}$上，$\ell(12) = 3$，因为$12 = 2 \cdot 2 \cdot 3$。

## 存在性

::: theorem thm:snf-smith (主理想整环上的Smith标准形)
主理想整环$R$上的每个$n \times k$矩阵$A$都等价于一个Smith标准形矩阵。若$PAQ$处于Smith标准形，则其中的$P$和$Q$可以取为初等矩阵与贝祖步矩阵的乘积。
:::

::: proof
我们对$n + k$进行归纳。若$A = 0$，它已处于Smith标准形。否则，我们通过下列步骤改变$A$，每一步都是初等变换或一个贝祖步。

1. 交换行和列，把一个非零元移到位置$(1, 1)$。称它为角元$a$。
2. 如果$a$不整除第一列中的某个元素$a_{i1}$，就对第$1$行和第$i$行做贝祖步。新的角元是$a$和$a_{i1}$的最大公约数$g$。由于$a \nmid a_{i1}$，$g$不是$a$的相伴元，所以$\ell(g) < \ell(a)$。对第一行中的某个元素$a_{1j}$所在的列也同样处理。重复，直到$a$整除第一行和第一列中的所有元素。
3. 从其他行中减去第$1$行的倍数，从其他列中减去第$1$列的倍数，使第一列和第一行的其余部分成为$0$。
4. 如果$a$不整除某个满足$i, j \geq 2$的元素$a_{ij}$，就把第$i$行加到第$1$行。此时第一行在位置$(1, j)$处是$a_{ij}$，并且$a \nmid a_{ij}$。回到第2步。

每一步贝祖步都会降低角元的$\ell$，且$\ell$是非负整数。所以贝祖步只有有限步，而每两步贝祖步之间也只有有限步其他操作。因此过程结束，得到一个矩阵
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
其中$a \neq 0$整除$(n - 1) \times (k - 1)$矩阵$A'$的每个元素。由归纳假设，存在可逆的$P'$和$Q'$，使$P'A'Q'$处于Smith标准形。$P'A'Q'$的每个元素都是$A'$中元素的组合，系数在$R$中，所以它是$a$的倍数。因此$\operatorname{diag}(a, P'A'Q')$处于Smith标准形，且与$A$等价。
:::

贝祖步是唯一的新工具。在欧几里得域中并不需要它：欧几里得算法对两个元素使用第3类运算和交换操作，最终在一个位置得到最大公约数，在另一个位置得到$0$。在不是欧几里得域的主理想整环中，我们不知道怎样通过除法求出$s$和$t$，证明只用到它们的存在性。该定理最早由Smith[@smith1861]对整数矩阵证明，由Frobenius[@frobenius1879]对整数和多项式的矩阵证明。

## 各子式的最大公约数

矩阵的一个*$k \times k$子式*，是保留它的$k$行和$k$列后所得子矩阵的行列式。设$\Delta_k(A)$是$A$的所有$k \times k$阶子式的最大公约数，若它们全为$0$，则规定$\Delta_k(A) = 0$。它在相差一个单位因子的意义下确定。当$a$和$b$相伴时，记作$a \sim b$。

::: proposition prop:snf-minors (由子式求Smith标准形)
设$A$是$R$上的一个$n \times k$矩阵。

1. 若$P$和$Q$可逆，则对每个$j$，$\Delta_j(PAQ) \sim \Delta_j(A)$。
2. 若$A$等价于$D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$，其Smith标准形中$d_1, \dots, d_r \neq 0$，则对$j \leq r$，$d_1 d_2 \cdots d_j \sim \Delta_j(A)$；对$j > r$，$\Delta_j(A) = 0$。

所以秩$r$和对角元$d_1, \dots, d_r$（相差单位）由$A$决定。
:::

::: proof
第1部分：$PA$的每一行都是$A$的行的组合，系数在$R$中。取$PA$的一个$j \times j$阶子式，把它的每一行写成这样的组合。行列式对每一行都是线性的，所以这个子式是若干行列式的组合，这些行列式的行取自$A$，并只保留选定的$j$列。其中每个行列式，若有某行重复则为$0$，否则它是$A$的一个$j \times j$阶子式，最多差一个符号。所以$\Delta_j(A)$整除$PA$的每个$j \times j$阶子式，并且$\Delta_j(A) \mid \Delta_j(PA)$。由于$A = P^{-1}(PA)$，也有$\Delta_j(PA) \mid \Delta_j(A)$，二者相伴。对列用同样的论证可得$\Delta_j(AQ) \sim \Delta_j(A)$。

第2部分。由第1部分，$\Delta_j(A) \sim \Delta_j(D)$。一个$j \times j$的$D$子式是$0$，除非其行和列是相同的指标$i_1 < \dots < i_j$，此时它为$d_{i_1} \cdots d_{i_j}$。对于$j > r$，这样的乘积含有一个零元素。对于$j \leq r$，我们对每个$d_l \mid d_{i_l}$有$l$，所以每个这样的乘积都是$d_1 \cdots d_j$的倍数，而它本身就是一个子式。因此$\Delta_j(D) \sim d_1 \cdots d_j$。于是$r$是具有$j$的最大$\Delta_j(A) \neq 0$, $d_1 \sim \Delta_1(A)$，并且对$d_j \sim \Delta_j(A)/\Delta_{j-1}(A)$有$2 \leq j \leq r$，因为$R$是整环。
:::

所以一个矩阵的Smith标准形在相差单位的范围内唯一；当$d_i$在$\mathbb{Z}$上取正、或在$F[x]$上为首一多项式时，它是唯一的。我们称$d_1, \dots, d_r$为矩阵$A$的*不变因子*。@fig:snf-minors展示了矩阵@fig:snf-opening的计算。用子式不用行变换就能给出标准形，但一个矩阵有很多子式，所以这适合做检验，而不是计算方法。

::: figure fig:snf-minors {fig=a4-snf-minors width=0.95}
矩阵$A$的Smith标准形由它的子式得到，其中@fig:snf-opening。左图：九个元素，它们的最大公约数为$\Delta_1 = 1$。中图：九个$2 \times 2$阶子式，它们的最大公约数为$\Delta_2 = 2$。右图：行列式为$-24$，所以$\Delta_3 = 24$。下方：商$d_1 = 1$、$d_2 = 2/1 = 2$和$d_3 = 24/2 = 12$。
:::

## 欧几里得域上的算法

对于$\mathbb{Z}$和$F[x]$，我们使用带余除法计算，如同A2和A3所示。@thm:snf-smith的证明变成以下算法，其中元素的大小是指其绝对值或其次数。

::: algorithm alg:snf-smith (欧几里得域上的史密斯标准形)
输入：$n \times k$矩阵$A$，其元素在欧几里得域中。输出：史密斯标准形中的$D$，以及满足$D = PAQ$的可逆矩阵$P$和$Q$。

1. $D \gets A$, $P \gets I_n$, $Q \gets I_k$
2. 对于$t = 1, 2, \dots, \min(n, k)$
3. | 若$d_{ij}$与$i, j \geq t$的元素全为$0$，则停止
4. | 通过交换两行和交换两列，把其中尺寸最小的一个移到$(t, t)$位置
5. | 对每一项$i > t$：将$d_{it} = q d_{tt} + r$除以，再从第$i$行中减去$q$倍的第$t$行；若$r \neq 0$，则交换第$t$行与第$i$行，并重复步骤5
6. | 对每个$j > t$：对列$t$和$j$以及元素$d_{tj}$执行相同操作
7. | 若$d_{tt}$不能整除某个$d_{ij}$与$i, j > t$，将第$i$行加到第$t$行，转至步骤5
8. | 将第$t$行乘以一个单位，使$d_{tt}$为正或首一
9. 返回 $D$、$P$ 和 $Q$
:::

对$D$的行作的每个操作，也对$P$作；对列作的每个操作，也对$Q$作。于是每一步都有$D = PAQ$。第5步或第6步中的余数比角上的元素小，而第7步会得到一个这样的余数。所以每当一步结束时，角上元素的"大小"都会下降，算法因此停止。

Go 包`examples/A4/smith`对每个实现了该接口的欧几里得域运行此算法。它给出以`math/big`中整数为元素的环$\mathbb{Z}$（这些整数不会溢出），以及有理系数的环$\mathbb{Q}[x]$。第10章用后者处理矩阵$xI - A$。

```go file=examples/A4/smith/domain.go region=domain
// Domain is a Euclidean domain whose elements have the type T. DivMod(a, b)
// returns q and r with a = q b + r, where r is zero or Less(r, b): Less
// compares the Euclidean sizes, the absolute value over Z and the degree over
// Q[x]. Normal(a) returns a unit u such that u a is the chosen representative
// of the associates of a: positive over Z, monic over Q[x]. It returns One for
// a = 0. The functions do not change their arguments.
type Domain[T any] interface {
    Zero() T
    One() T
    IsZero(a T) bool
    Equal(a, b T) bool
    Add(a, b T) T
    Sub(a, b T) T
    Mul(a, b T) T
    DivMod(a, b T) (q, r T)
    Less(a, b T) bool
    Normal(a T) T
    String(a T) string
}
```

该算法的具体内容如下：矩阵按行存储，书中的第$t$行在Go中是第$t - 1$行。

```go file=examples/A4/smith/smith.go region=smith
// Smith returns the Smith normal form of a, with D = P a Q.
func Smith[T any](R Domain[T], a [][]T) Result[T] {
    n := len(a)
    k := 0
    if n > 0 {
        k = len(a[0])
    }
    d, p, q := clone(a), identity(R, n), identity(R, k)
    t := 0
    for ; t < n && t < k; t++ {
        // Move a nonzero entry of least size to the corner (t, t).
        bi, bj := -1, -1
        for i := t; i < n; i++ {
            for j := t; j < k; j++ {
                if !R.IsZero(d[i][j]) && (bi < 0 || R.Less(d[i][j], d[bi][bj])) {
                    bi, bj = i, j
                }
            }
        }
        if bi < 0 {
            break // the rest of the matrix is zero
        }
        d[t], d[bi] = d[bi], d[t]
        p[t], p[bi] = p[bi], p[t]
        colSwap(d, t, bj)
        colSwap(q, t, bj)
        for {
            // Clear column t and row t by division. A nonzero
            // remainder is smaller than the corner and replaces it.
            moved := false
            for i := t + 1; i < n && !moved; i++ {
                if R.IsZero(d[i][t]) {
                    continue
                }
                c, r := R.DivMod(d[i][t], d[t][t])
                rowSub(R, d, i, t, c)
                rowSub(R, p, i, t, c)
                if !R.IsZero(r) {
                    d[t], d[i] = d[i], d[t]
                    p[t], p[i] = p[i], p[t]
                    moved = true
                }
            }
            for j := t + 1; j < k && !moved; j++ {
                if R.IsZero(d[t][j]) {
                    continue
                }
                c, r := R.DivMod(d[t][j], d[t][t])
                colSub(R, d, j, t, c)
                colSub(R, q, j, t, c)
                if !R.IsZero(r) {
                    colSwap(d, t, j)
                    colSwap(q, t, j)
                    moved = true
                }
            }
            if moved {
                continue
            }
            // Row t and column t are clear. If the corner does not
            // divide some entry, add that row to row t and go on.
            bad := -1
            for i := t + 1; i < n && bad < 0; i++ {
                for j := t + 1; j < k; j++ {
                    if _, r := R.DivMod(d[i][j], d[t][t]); !R.IsZero(r) {
                        bad = i
                        break
                    }
                }
            }
            if bad < 0 {
                break
            }
            for j := range d[t] {
                d[t][j] = R.Add(d[t][j], d[bad][j])
            }
            for j := range p[t] {
                p[t][j] = R.Add(p[t][j], p[bad][j])
            }
        }
        u := R.Normal(d[t][t])
        for j := range d[t] {
            d[t][j] = R.Mul(u, d[t][j])
        }
        for j := range p[t] {
            p[t][j] = R.Mul(u, p[t][j])
        }
    }
    return Result[T]{D: d, P: p, Q: q, Rank: t}
}
```

这些测试检查$PAQ = D$，检查$\det P$和$\det Q$都是单位，检查链$d_1 \mid d_2 \mid \dots$，并检查$d_1 \cdots d_j \sim \Delta_j(A)$由@prop:snf-minors完成，对象是$\mathbb{Z}$和$\mathbb{Q}[x]$上的数百个随机矩阵。它们还比较顺序$d_1 \cdots d_n$与第8章中`examples/A4/zmodule`所找到的顺序。在$\mathbb{Q}[x]$上，它们检查$xI - A$的不变因子的乘积是否为$\det(xI - A)$。

::: example ex:snf-run (算法的一次运行)
设$\mathbb{Z}$上的$A = \begin{pmatrix} 4 & 6 & 2 \\ 6 & 4 & 8 \end{pmatrix}$。@fig:snf-steps展示了这次运行。最小的元素是$2$，所以我们交换列$1$和$3$。角上的元素整除$8$、$6$和$4$，所以第一行和第一列被清除，没有余数。剩下的元素$-20$和$-10$是$2$的倍数。第二轮中，交换列$2$和$3$之后，角上的元素变为$-10$，再变号后变为$10$。所以$D = \operatorname{diag}(2, 10)$，其中
$$ P = \begin{pmatrix} 1 & 0 \\ 4 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -2 \\ 0 & 0 & 1 \\ 1 & -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 10 & 0 \end{pmatrix} . $$
子式验证了这一点：这些元素的最大公因数是$2$，而$2 \times 2$阶子式$-20$、$20$和$40$的最大公因数是$20 = 2 \cdot 10$。所以$\mathbb{Z}^2 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$。
:::

::: figure fig:snf-steps {fig=a4-snf-steps width=1.0}
@alg:snf-smith在一个$2 \times 3$整数矩阵上运行。每一帧都由上一帧经其上所写的操作得到：$C_i$表示第$i$列，$R_i$表示第$i$行。阴影格子是对角线以外尚未为$0$的元素。
:::

::: check chk:snf-smith
1. 求$(a, b) = (10, 4)$在$\mathbb{Z}$上的贝祖步矩阵$U$，并验证$\det U = 1$和$U(10, 4) = (2, 0)$。
2. 求$\operatorname{diag}(2, 3)$在$\mathbb{Z}$上的史密斯标准形。证明@thm:snf-smith的哪一步起了作用？
3. 使用@prop:snf-minors求$\begin{pmatrix} 6 & 4 & 0 \\ 0 & 10 & 15 \end{pmatrix}$的Smith标准形。
4. 证明：兰兰（兰兰）所考虑的矩阵$xI - A$在$F[x]$上的史密斯标准形对角线上没有零。对$F$上的任意$n \times n$矩阵$A$都成立。
:::
