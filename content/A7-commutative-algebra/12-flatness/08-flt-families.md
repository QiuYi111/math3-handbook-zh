---
title: 平坦族
---

我们再来看直线上的族，其中平坦性容易检验。

::: proposition prop:flt-pid (主理想整环上的平坦性)
设 $A$ 是主理想整环，$M$ 是 $A$-模。

1. $M$ 是平坦的，当且仅当除 $0$ 外没有挠元素。只需对每个不可约元 $\pi \in A$，验证乘以 $\pi$ 在 $M$ 上是单射。
2. 若 $M$ 是有限生成的，则 $M$ 平坦当且仅当它是自由的。
:::

::: proof
1. 第一句是 A6，@thm:injf-flat-torsion-free。若 $am = 0$，其中 $a \neq 0$，$m \ne 0$，把 $a$ 写成一个单位乘以不可约元的乘积 $\pi_1\pi_2 \cdots$。设 $i$ 是使 $\pi_i\pi_{i - 1} \cdots \pi_1 m = 0$ 成立的最小指标。则 $\pi_i$ 使非零元 $\pi_{i - 1} \cdots \pi_1 m$ 变为零。
2. 一个有限生成的无挠模是自由模（A4，@cor:snf-torsion-free），而自由模是平坦模。
:::

::: lean prop:flt-pid
:::

在$k[t]$上最简单的非平坦模是$k[t]/(t)$。它是$t = 0$上的一个点，底空间其余部分上方没有模（@fig:flt-torsion）。挠模是这个族中只位于底空间单个点上、不向别处扩散的部分。

::: figure fig:flt-torsion {fig=a7-flt-torsion width=0.85}
左：模$k[t]/(t)$在$t = 0$上方只是一个点，其余各处的纤维为空。右：族$k[x, t]/(xt)$。在$t \neq 0$处纤维是点$x = 0$，在$t = 0$处纤维是整条直线，而这条直线是挠的：$t \cdot x = 0$。
:::

对于在$\mathbb{Z}$或$\mathbb{Q}[t]$上有限生成的模，Smith标准形决定（A4，@thm:snf-smith）。若$M$有一个具有$l$行的展示矩阵，其Smith标准形为$\operatorname{diag}(d_1, \dots, d_r)$，所有$d_i \ne 0$均成立，则$M \cong A/(d_1) \oplus \dots \oplus A/(d_r) \oplus A^{l - r}$。它恰好是自由模当且仅当所有$d_i$都是单位元。

::: algorithm alg:flt-pid ($\mathbb{Z}$或$\mathbb{Q}[t]$上的有限生成模是否是平坦模？)
输入：$l \times m$阶矩阵，元素在$A = \mathbb{Z}$或$A = \mathbb{Q}[t]$中，其各列给出$M$的关系。输出：判断$M$是否平坦、其自由秩，以及（若存在）一个既不是$0$也不是单位的不变因子。

```go file=examples/A7/flatness/flatness.go region=pid
// Flat decides whether the module with the presentation matrix a is flat.
// The rows of a are the generators and its columns the relations.
func Flat[T any](R smith.Domain[T], a [][]T) Verdict[T] {
    s := smith.Smith(R, a)
    v := Verdict[T]{Flat: true, Rank: len(a) - s.Rank}
    for _, d := range s.Diagonal() {
        if !R.IsZero(d) && !R.Equal(d, R.One()) {
            v.Flat, v.Torsion = false, d // A/(d) is a summand
            break
        }
    }
    return v
}
```
:::

`examples/A7/flatness`中的测试包含三个小模。行向量$(2, 0)$和$(0, 0)$组成的矩阵给出$\mathbb{Z}/2 \oplus \mathbb{Z}$，它是不平坦的。列向量$(1, 2)$给出秩为$1$的自由模。$\mathbb{Q}[t]$上的$1 \times 1$矩阵$(t)$给出$\mathbb{Q}[t]/(t)$，它也是不平坦的。在$\mathbb{Z}$上的随机矩阵上，答案与@prop:flt-projective给出的拟合理想一致。

## 曲线族

::: example ex:flt-families (直线上的四个族)
1. 设$f \in k[x, y]$是非常数多项式，把$t$映到$f$。则$k[t] \to k[x, y]$是平坦的。因为$k[x, y]$是整环，且$k[t] \to k[x, y]$是单射，这是由于$f$在$k$上是超越的。所以没有挠元。各纤维是曲线$f = c$。当$f = xy$时，这是@sec:flt-opening的族。
2. 映射$k[x] \to k[x, y]/(xy)$不平坦，因为$x \cdot y = 0$，且$y \neq 0$。在$x = a$处的纤维是$k[y]/(ay)$：当$a \neq 0$时是一个点，当$a = 0$时是一条直线。两条坐标轴构成平坦族$xy = t$中的一员，但在$x$轴上方它们不构成平坦族。
3. 在族$k[t] \to k[x, t]/(x^2 - t)$中，环是自由的，基为$1, x$。在$t = c$处的纤维是$k[x]/(x^2 - c)$。在特征不等于$2$且$k$为代数闭域时，对$c \ne 0$，它由两个点组成。对$c = 0$，它是单个点，纤维环为$k[x]/(x^2)$，在$k$上仍是$2$维的。在特征$2$下，每个纤维都是这种类型，因为$x^2 - c = (x - \sqrt{c})^2$。平坦族在点重合时保持这个计数。
4. 爆破图@eq:flt-blow-up的底空间维数为$2$。这里挠性不作为判据：$k[x, u]$是包含$k[x, xu]$的整环，所以它在$k[x, y]$上无挠。但它仍不平坦，由维数公式（@ex:flt-dimension）。
:::

当映射由单项式给出时，可以用机器计算纤维的维数。

::: algorithm alg:flt-fibres (单项式映射在有理点上的纤维)
输入：$x_1, \dots, x_m$中的单项式$x^{e_1}, \dots, x^{e_l}$，$y_1, \dots, y_l$的像，以及一个点$c \in \mathbb{Q}^l$。输出：纤维的方程$x^{e_j} = c_j$，以及它在$\mathbb{Q}$的代数闭包上的维数；若纤维为空，则输出$-1$。

```go file=examples/A7/flatness/flatness.go region=fibres
// FibreOf returns the fibre over the point c of the map given by the monomials
// with the exponents e[j] in m variables. It panics when a relation between the
// monomials needs a power c[j]^n with c[j] not 1 and |n| > 1000.
func FibreOf(m int, e [][]int64, c []*big.Rat) Fibre {
    f := Fibre{Equations: equations(e, c), Dim: -1}
    for z := range 1 << m { // the variables in the set z are 0, the others not
        if !zerosFit(e, c, z) {
            continue // some monomial is 0 and c[j] is not, or the other way
        }
        if rank, ok := solvable(e, c); ok {
            f.Dim = max(f.Dim, m-bits.OnesCount(uint(z))-rank)
        }
    }
    return f
}

// solvable looks at the equations with c[j] not 0, in nonzero variables. It
// returns the rank of their exponents, and whether each relation between the
// monomials also holds between the numbers c[j].
func solvable(e [][]int64, c []*big.Rat) (int, bool) {
    var rows [][]int64
    var values []*big.Rat
    for j := range e {
        if c[j].Sign() != 0 {
            rows, values = append(rows, e[j]), append(values, c[j])
        }
    }
    s := smith.Smith(smith.Int{}, smith.Ints(rows))
    for _, relation := range s.P[s.Rank:] { // these rows of P kill the exponents
        product := big.NewRat(1, 1)
        for j, n := range relation {
            product.Mul(product, power(values[j], n)) // panics if n is too large
        }
        if product.Cmp(big.NewRat(1, 1)) != 0 {
            return s.Rank, false
        }
    }
    return s.Rank, true
}
```
:::

对每一组取值为零的变量，在其余变量取非零值的条件下解剩下的方程。这些方程有解，当且仅当单项式之间的每个乘法关系在$c_j$之间也成立。解集的维数等于非零变量的个数减去指数矩阵的秩。

为了说明这一点，设$E$为指数矩阵，每行对应一个$c_j \neq 0$，每列对应一个非零变量。设$PEQ = D$为它的Smith标准形，秩为$r$。因为$Q$在$\mathbb{Z}$上可逆，它给出新的非零坐标$z_i$。因为$P$可逆，其各行把方程组合成等价的方程组：$z_i^{d_i} = c'_i$对$i \le r$，$1 = c'_i$对$i > r$，其中$c'_i = \prod_j c_j^{P_{ij}}$。程序检验方程$1 = c'_i$。前$r$个方程有有限多个解，且至少有一个解；其余$z_i$个可以取任意非零数值。

即使指数不大，$P_{ij}$也可能很大。当程序需要计算幂$c_j^{P_{ij}}$且$c_j \neq 1$、$\lvert P_{ij} \rvert > 1000$时，它会停止并给出提示。

对于$y_1 = x$、$y_2 = xu$，程序找到一条位于$(0, 0)$上方的直线、一个位于$(1, 2)$上方的点，以及一个位于$(0, 1)$上方的空纤维。源空间和底空间都是$2$维的，所以由@eq:flt-height，平坦映射不会有$1$维的纤维。

## 希尔伯特多项式

射影族有比维数更精细的不变量。设$A$是诺特整环，$S = A[x_0, \dots, x_m]/J$，其中$J$是齐次理想，使得每个$x_i$的次数为$1$。对$A$的素理想$\mathfrak{p}$，环$S(\mathfrak{p}) = S \otimes_A k(\mathfrak{p})$是域$k(\mathfrak{p})$上的分次代数，它描述了$\mathfrak{p}$处的纤维。由@thm:hsam-hilbert，它有一个希尔伯特多项式$P_{\mathfrak{p}}$。

::: proposition prop:flt-hilbert (平坦分次环的希尔伯特函数是常数)
设$A$、$J$、$S$如上。

1. 若$S$在$A$上平坦，则对每个$n$，数$\dim_{k(\mathfrak{p})} S(\mathfrak{p})_n$对$A$的所有素理想$\mathfrak{p}$都相同。
2. 若$A$是主理想整环，且这些数对所有$\mathfrak{p}$以及每个$n$都相同，则$S$在$A$上平坦。
:::

::: proof
次数为$n$的部分$S_n$是有限生成的$A$-模，由次数为$n$的单项式张成，且$S = \bigoplus_n S_n$。

1. $S_n$是$S$的直和项，所以它是平坦的。由@thm:flt-local-free，$(S_n)_{\mathfrak{p}}$是秩为$r_{\mathfrak{p}}$的自由模，且$S(\mathfrak{p})_n = S_n \otimes_A k(\mathfrak{p})$的维数为$r_{\mathfrak{p}}$。再在素理想$(0) \subseteq \mathfrak{p}$处局部化，这说明$r_{\mathfrak{p}} = r_{(0)}$。
2. $S_n$分解为自由模$A^r$与有限多个模$A/(d_i)$的直和，其中$d_i$既不是$0$也不是单位。$d_1$若存在，则对包含$d_1$的素理想$\mathfrak{p}$，其上方的纤维维数大于$(0)$上方纤维的维数$r$。所以不存在这样的元，且$S_n$是自由的。
:::

::: lean prop:flt-hilbert
:::

几何陈述的要求更少。投影族$X$的$S$在$A$上是平展的，当且仅当对每个$i$，局部化$S_{x_i}$中次数为$0$的元素构成一个平展的$A$-模。以下定理见于[@hartshorne1977, 定理 III.9.9]。我们不给出证明，用于G13。

::: theorem thm:flt-hilbert-polynomial (平坦族中的希尔伯特多项式)
设$A$为诺特整环，$S = A[x_0, \dots, x_m]/J$，且$J$是齐次的。由$S$给出的射影族在$A$上平坦，当且仅当对$A$的所有素理想$\mathfrak{p}$，各纤维的希尔伯特多项式$P_{\mathfrak{p}}$都相同。
:::

::: lean thm:flt-hilbert-polynomial
:::

我们在$A = k[t]$上的两个族中检验这一点。第一个是$S = k[t][x, y, z]/(xy - tz^2)$，它是$xy = t$的射影形式。无论$t$取何值，每个纤维环都是三变量多项式环模一个次数为$2$的非零形式。由@eq:hsam-hypersurface-series，它的希尔伯特级数是$(1 + T)/(1 - T)^2$，所以$P_{\mathfrak{p}}(n) = 2n + 1$对每个$\mathfrak{p}$成立。由@prop:flt-hilbert，$S$是平坦的，因此这个族也是平坦的。当$t \ne 0$时，纤维是光滑的二次曲线；当$t = 0$时，纤维是一对直线，但两者的多项式相同。

第二个是$S = k[t][x, y]/(tx)$。在$(t)$处的纤维是射影直线，其希尔伯特多项式为$P(n) = n + 1$；其他纤维都是$k(\mathfrak{p})[x, y]/(x)$，是一个点，其希尔伯特多项式为$P(n) = 1$。两者多项式不同。这个族不平坦：在$S_y$的次数为$0$的部分中，元素$x/y$不是$0$，且$t \cdot x/y = 0$。

::: check chk:flt-families
1. $k[t] \to k[x, y, t]/(x^2 - ty)$是平坦的吗？哪个纤维不是约化的？
2. 对哪些整数$n$，$\mathbb{Z}[x]/(nx - 1)$在$\mathbb{Z}$上平坦？对哪些是忠实平坦的？
3. 一个$\mathbb{Z}$-模有$3$行展示矩阵，其Smith标准形为$\operatorname{diag}(1, 1)$。它是否平坦？秩是多少？
:::
