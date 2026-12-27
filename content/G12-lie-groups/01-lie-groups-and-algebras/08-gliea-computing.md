---
title: 计算李代数
---

A9 是对由一组基（@alg:lalg-structure-constants）给出的李代数进行运算。这里新增的是它前面的那一步：程序从群方程出发找到这组基。

设$S_1, \dots, S_r$为实$n \times n$矩阵，设$G$为所有$A \in GL(n, \mathbb{R})$构成的群，其中$A^{\mathsf{T}} S_i A = S_i$对所有$i$都成立。$S_i$不必可逆。$G$是闭子群，因此是矩阵李群（@thm:lgp-closed-subgroup）。

::: proposition prop:gliea-null-space (李代数是零空间) {lean="none: the statement uses the Lie algebra of a matrix group, which this library has not defined yet"}
$G$的李代数是$\mathfrak{g} = \{ X \in M(n, \mathbb{R}) : X^{\mathsf{T}} S_i + S_i X = 0 \text{ for } i = 1, \dots, r \}$。
:::

::: proof
由@thm:lgp-closed-subgroup可知，$X \in \mathfrak{g}$当且仅当$e^{tX^{\mathsf{T}}} S_i \, e^{tX} = S_i$对所有$i$和$t$成立。在$t = 0$处的导数为$X^{\mathsf{T}} S_i + S_i X = 0$。反之，设$X^{\mathsf{T}} S_i = -S_i X$，则$(X^{\mathsf{T}})^k S_i = S_i(-X)^k$对所有$k$成立，因此$e^{tX^{\mathsf{T}}} S_i = S_i e^{-tX}$，且$X \in \mathfrak{g}$。
:::

这些是关于$X$的$n^2$个元素的线性方程；如果各个$S_i$是有理数，则系数也是有理数。

::: algorithm alg:gliea-lie-algebra (由给定形式定义的群的李代数)
输入：有理$n \times n$矩阵$S_1, \dots, S_r$。输出：$\mathfrak{g}$的一组基、其结构常数、其中心，以及其Killing形式及其符号。

1. 对每个$i$和每个位置$(j, l)$，写出方程$\sum_k (S_i)_{kl} X_{kj} + \sum_k (S_i)_{jk} X_{kl} = 0$。
2. 通过在$\mathbb{Q}$上进行行化简，找出零空间的一个基$B_1, \dots, B_d$。
3. 用@alg:lalg-structure-constants计算结构常数$c_{ij}^k$。
4. 中心由满足$\sum_i x_i c_{ij}^k = 0$（对所有$j$和$k$）的$\sum_i x_iB_i$组成。把它作为零空间来求。
5. 用@alg:kill-gram计算Killing形式的矩阵，再用@alg:kill-signature确定其符号。
:::

第3步总是会成功，因为$\mathfrak{g}$对李括号封闭。工作量在第2步：含有$n^2$个未知数的行化简需要大约$n^6$次运算。该程序建立这些方程，并交给零空间程序处理。

```go file=examples/G12/liealgebra/liealgebra.go region=algebra
func Algebra(n int, equations ...Matrix) []Matrix {
    all := Matrix{}
    for _, e := range equations {
        all = append(all, e...)
    }
    basis := []Matrix{}
    for _, v := range NullSpace(all, n*n) {
        x := New(n, n)
        for i := range v {
            x[i/n][i%n].Set(v[i])
        }
        basis = append(basis, x)
    }
    return basis
}
```

也允许加入其他线性方程，例如对应$SL$的方程$\operatorname{tr} X = 0$。$\mathbb{C}^n = \mathbb{R}^{2n}$上的复形式是一对实形式，即它的实部与虚部。如果该形式非退化，那么这两部分合起来会迫使$A$是复线性的。例如，对埃尔米特形式$h$，$h(Av, Aw) = h(v, w)$给出对所有$w$都成立的$h(iAv - A(iv), Aw) = 0$。因此，$U(n)$、$O(n, \mathbb{C})$和$Sp(2n, \mathbb{C})$是两类实形式构成的群，而$Sp(n)$是由四类实形式构成的群。测试验证了所有不超过$5$的尺寸下@prop:gliea-classical-dimensions的维数。表中给出了更多输出。最后四行给出矩阵基，程序从第3步开始。

| 群 | 维数 | 中心的维数 | $\kappa$的符号 |
| --- | --- | --- | --- |
| $SU(2)$, $SO(3)$ | $3$ | $0$ | $(0, 3)$ |
| $SL(2, \mathbb{R})$ | $3$ | $0$ | $(2, 1)$ |
| $U(2)$ | $4$ | $1$ | $(0, 3)$ |
| $SO(1, 3)$ | $6$ | $0$ | $(3, 3)$ |
| $ax + b$ | $2$ | $0$ | $(1, 0)$ |
| $\mathrm{Heis}$ | $3$ | $1$ | $(0, 0)$ |
| $E(2)$ | $3$ | $0$ | $(0, 1)$ |
| 庞加莱群 | $10$ | $0$ | $(3, 3)$ |

$E(2)$与$SO(3)$的李代数维数相同，但符号可以区分它们。输出没有说明$G$的连通分支，也没有说明它的形状。

::: check chk:gliea-computing
1. 形式$S = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$在$\mathbb{R}^2$上对应的群是哪一个？它的李代数的维数是多少？
2. 把$Sp(5)$看作实矩阵群时，步骤1有多少个未知数和多少个方程？
3. 两个群在这样的表中具有相同的行。它们的李代数必须同构吗？
:::
