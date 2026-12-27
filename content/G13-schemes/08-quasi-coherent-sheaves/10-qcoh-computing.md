---
title: 用机器计算秩
---

## 矩阵的秩

设$A$为环，$M$是有限表示的$A$-模，即矩阵$\Phi$（$n$行$m$列）的余核。所以$A^m \to A^n \to M \to 0$正合。与$\kappa(x)$的张量积是右正合的。设$\Phi(x)$是各元素在$x$处取值所得的矩阵。那么
$$ \operatorname{rk}_x \widetilde{M} = n - \operatorname{rank}\Phi(x) . $$ {#eq:qcoh-rank-matrix}
域上的矩阵秩小于 $s$，当且仅当它的所有 $s$ 阶子式都为 $0$。所以满足 $\operatorname{rk}_x\widetilde{M} \ge r$ 的点集，就是 $\Phi$ 的所有 $n - r + 1$ 阶子式都为零的闭集。这又是 @thm:qcoh-semicontinuous，现在给出了方程。这些子式的理想是 A7 的拟合理想（@prop:lclz-fitting-generators），并且与矩阵的选取无关。*分层*，即满足 $\operatorname{rk}_x\widetilde{M} = r$ 的点集，是局部闭集。

::: algorithm alg:qcoh-rank (有理点的秩)
*输入：* 一个素数$p$和$\mathbb{F}_p[x, y]$上的矩阵$\Phi$，有$n$行。*输出：* 对每个$r$，输出$\mathbb{F}_p^2$中使$\Phi$的余核秩为$r$的点。

1. 对$p^2$个点$v$中的每一个，计算$\Phi(v)$在$\mathbb{F}_p$上的矩阵。
2. 用行化简求它的秩，并将$v$连同数$n - \operatorname{rank}\Phi(v)$放入列表中。
:::

*为何正确。* 这就是@eq:qcoh-rank-matrix，因为有理点的剩余域是$\mathbb{F}_p$。

```go file=examples/G13/modules/modules.go region=rank
// Strata returns for each r the points (x, y) of the plane over F_p where the cokernel of phi has the rank r.
func Strata(phi [][]Poly, p int) [][][2]int {
    n := len(phi)
    out := make([][][2]int, n+1)
    for x := range p {
        for y := range p {
            var a [][]int
            for _, row := range phi {
                var v []int
                for _, f := range row {
                    v = append(v, f.value([3]int{x, y}, p))
                }
                a = append(a, v)
            }
            r := n - Rank(a, p)
            out[r] = append(out[r], [2]int{x, y})
        }
    }
    return out
}
```

对于@eq:qcoh-opening-presentation的矩阵，程序在一个点处求得秩$2$，在其余$p^2 - 1$个点处求得秩$1$。

::: example ex:qcoh-strata (循环矩阵)
设$M$为下列矩阵的余核
$$ \Phi = \begin{pmatrix} x & y & 1 \\ y & 1 & x \\ 1 & x & y \end{pmatrix}, \qquad \det\Phi = -(x + y + 1)(x^2 + y^2 + 1 - xy - x - y) . $$
$M$的支撑是曲线$\det\Phi = 0$。$2$阶子式表明秩至少为$2$：其中有$x - y^2$和$y - x^2$，至多相差一个符号。所以这样的点满足$x = y^2$和$y = x^2$，并且$xy - 1$也是子式。这得到$x^3 = 1$和$y = x^2$。反之，在这样的点处三行都是$(1, x, x^2)$的倍数，所以$M$的秩在那里为$2$。

在$\mathbb{F}_5$上，$x^3 = 1$的唯一解是$1$。@fig:qcoh-strata显示程序的结果：秩为$19$个点处为$0$，$5$个点处为$1$，$(1, 1)$中秩为$2$。在$\mathbb{F}_7$上，解是$1$、$2$和$4$，且秩为$2$的点有三个。
:::

::: figure fig:qcoh-strata {fig=g13-qcoh-strata width=0.8}
矩阵$\Phi$（来自@ex:qcoh-strata）的余核在$\mathbb{F}_5$上平面中$25$个点处的秩。秩为$1$的五个点位于直线$x + y + 1 = 0$上。点$(1, 1)$的秩为$2$。
:::

图中遗漏了支撑的一部分。$\det\Phi$的第二个因子是两条直线$x + \omega y + \omega^2 = 0$的乘积，其中$\omega \in \mathbb{F}_{25}$是$\omega^2 + \omega + 1 = 0$的根。它们相交于$(1, 1)$，且这是$\mathbb{F}_5$上它们唯一的交点。所以点$(1, 1)$在支撑中不是孤立的。

## 一个分次模的维数

对于$S = k[x_0, \dots, x_n]$上的有限生成分次模，每一部分$M_d$都是有限维向量空间。令$M$为$\Phi : \bigoplus_j S(-b_j) \to \bigoplus_i S(-a_i)$的余核，如@cor:qcoh-graded-presentation所示。

::: algorithm alg:qcoh-degree (一个次数上的维数)
*输入：*一个域$k$，次数$a_i$和$b_j$，元素$\Phi_{ij} \in S_{b_j - a_i}$的矩阵$\Phi$，以及$d \in \mathbb{Z}$。*输出：*$\dim_k M_d$。

1. 列出由数$i$与次数为$d - a_i$的单项式$e$组成的所有数对$(i, e)$。它们是$\bigoplus_i S(-a_i)_d$的一组基。
2. 对每个$j$和每个次数为$d - b_j$的单项式$e$，写出向量$(e\,\Phi_{ij})_i$在这组基下的表示。
3. 返回第1步的数对个数减去第2步所得向量的秩。
:::

*为何正确。* 分次模的短正合列在次数$d$处的部分是正合的。因此$M_d$是线性映射$\Phi_d$的余核，第2步的向量是一组基的像。函数`Dim`在`examples/G13/modules/`中就是对$n \le 2$在$\mathbb{F}_p$上运行的这个算法。

对于平面上一个点的理想$I = (x_1, x_2)$，对$d \ge 1$有$\dim I_d = \binom{d + 2}{2} - 1$，因为$S/I = k[x_0]$。在表示$S(-2) \to S(-1)^2 \to I \to 0$中，如@eq:qcoh-koszul所示，第一个映射是单射，因为$S$是整环。所以我们得到$2\binom{d + 1}{2} - \binom{d}{2}$，是同一个数。程序对$d = 0, \dots, 6$求出$0, 2, 5, 9, 14, 20, 27$。

::: check chk:qcoh-computing
1. 求矩阵$\begin{pmatrix} x & 0 \\ 0 & y \end{pmatrix}$在$k[x, y]$上的余核的分层，以及它在$\mathbb{F}_p$上各层的点数。
2. 设$\Phi$有$n$行、$m < n$列。某点处余核的秩最小可能是多少？
3. 设$M = S/(x_0^2, x_1)$在$\mathbb{P}^1$上。求所有满足@alg:qcoh-degree的$d$对应的$\dim M_d$，或手动计算。哪一个层是$\widetilde{M}$？
4. $\Phi$的余核在$\mathbb{F}_p^2$的所有点处秩都是$1$。由此能否推出它的层在平面上是局部自由的？
:::
