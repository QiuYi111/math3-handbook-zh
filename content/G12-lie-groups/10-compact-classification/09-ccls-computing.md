---
title: 计算
---

根数据是一组有限整数。因此，程序无需矩阵群就能求出基本群和中心。我们选取 $X$ 的一组基及其对偶基 $X^\vee$。则根与余根是 $\mathbb{Z}^r$ 中的向量，配对是标准的标量积。

::: algorithm alg:ccls-lattice-invariants (由根数据求基本群和中心)
输入：秩 $r$，简单根 $\alpha_1, \dots, \alpha_\ell$ 及其余根，作为 $\mathbb{Z}^r$ 中的向量。输出：$\pi_1(G)$、$Z(G)$ 和对偶数据。

1. 将余根写成 $\ell \times r$ 矩阵的各行。求其 Smith 标准形的对角元 $d_1 \mid d_2 \mid \dots \mid d_\ell$。
2. 然后 $\pi_1(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_\ell \times \mathbb{Z}^{r - \ell}$。
3. 用简单根做第 1 步。若对角元为 $c_1, \dots, c_\ell$，则 $Z(G) \cong \mathbb{Z}/c_1 \times \dots \times \mathbb{Z}/c_\ell \times U(1)^{r - \ell}$。
4. 对偶数据则交换这两个矩阵。
:::

该方法是正确的，因为简单余根生成 $\mathbb{Z}\Phi^\vee$（@lem:ccls-simply-connected-lattice），而 Smith 标准形给出 $\mathbb{Z}^r$ 商去各行张成空间的结果（@cor:snf-quotient-of-stacked）。第 3 步是 @thm:ccls-center。

```go file=examples/G12/rootdata/datum.go region=invariants
// Quotient describes Z^rank modulo the span of the rows: the orders of its
// finite cyclic parts, and the rank of its free part.
func Quotient(rank int, rows [][]int) (finite []int, free int) {
    diagonal := Smith(rows)
    for _, d := range diagonal {
        if d > 1 {
            finite = append(finite, d)
        }
    }
    return finite, rank - len(diagonal)
}

// Pi1 gives the fundamental group. Center gives the orders of the finite
// cyclic parts of the center, and the dimension of its torus part.
func (d Datum) Pi1() ([]int, int)    { return Quotient(d.Rank, d.Coroots) }
func (d Datum) Center() ([]int, int) { return Quotient(d.Rank, d.Roots) }
func (d Datum) Dual() Datum          { return Datum{d.Rank, d.Coroots, d.Roots} }
```

对于某类型的单连通群，我们取 $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ 作为 $X^\vee$ 的基。则余根矩阵是单位矩阵，根矩阵是 Cartan 矩阵。程序用此法求出了秩不超过 $8$ 的所有单类型的中心，结果与 @prop:ccls-centers 一致。它还求出了 $\mathbb{Z}\Phi$ 与 $P$ 之间的所有格。部分结果：

| 数据 | 简单根 | 简单余根 | $\pi_1$ | 中心 |
|---|---|---|---|---|
| $SU(2) \times U(1)$ | $(2, 0)$ | $(1, 0)$ | $\mathbb{Z}$ | $\mathbb{Z}/2 \times U(1)$ |
| $U(2)$ | $(1, -1)$ | $(1, -1)$ | $\mathbb{Z}$ | $U(1)$ |
| $SO(5)$ | $(1, -1)$, $(0, 1)$ | $(1, -1)$, $(0, 2)$ | $\mathbb{Z}/2$ | $0$ |
| $Sp(2)$ | $(1, -1)$, $(0, 2)$ | $(1, -1)$, $(0, 1)$ | $0$ | $\mathbb{Z}/2$ |

## 八元数

从 $\mathbb{H}$ 到 $\mathbb{O}$ 的步骤，与从 $\mathbb{R}$ 到 $\mathbb{C}$、从 $\mathbb{C}$ 到 $\mathbb{H}$ 的步骤相同。因此，一个简短的函数就能在四个代数中做乘法。

::: algorithm alg:ccls-octonion (八元数及其导子)
输入：$x, y \in \mathbb{R}^n$，其中 $n = 1, 2, 4$ 或 $8$。输出：乘积 $xy$，以及 $\operatorname{Aut}(\mathbb{R}^n)$ 的李代数的维数。

1. 若 $n = 1$，则直接乘数。否则，将 $x = (a, b)$ 和 $y = (c, d)$ 各分成两半，并按同样规则计算 $(ac - \bar db, da + b\bar c)$，其中参数为 $n/2$。
2. 把矩阵 $D$ 的 $n^2$ 个元素看作未知数。对所有单位对写出关于 $D(e_ie_j) = D(e_i)e_j + e_iD(e_j)$ 的 $n$ 个线性方程。
3. 用精确分数计算该方程组的秩 $\rho$。维数为 $n^2 - \rho$。
:::

```go file=examples/G12/rootdata/octonion.go region=octonion
// Mul multiplies two vectors of length 1, 2, 4 or 8 as real numbers, complex
// numbers, quaternions or octonions.
func Mul(x, y []int) []int {
    n := len(x) / 2
    if n == 0 {
        return []int{x[0] * y[0]}
    }
    a, b, c, d := x[:n], x[n:], y[:n], y[n:]
    first := add(Mul(a, c), Mul(Conj(d), b), -1)
    second := add(Mul(d, a), Mul(b, Conj(c)), 1)
    return append(first, second...)
}
```

对于 $n = 8$，有 $512$ 个方程、 $64$ 个未知数。秩为 $50$，所以导子的维数为 $14$，正如 @thm:ccls-g2 所述。加上条件 $D(e_4) = 0$ 后，维数为 $8 = \dim SU(3)$。对于 $n = 4$，维数为 $3 = \dim SO(3)$；对于 $n = 2$，维数为 $0$。

::: check chk:ccls-computing
1. 对简单根为 $(1, 1)$、简单余根为 $(2, 0)$ 的数据使用 @alg:ccls-lattice-invariants。它是 @prop:ccls-one-root 中的哪个群？
2. 该算法对维度为$r$的环面返回什么结果？
3. 你预期满足 $D(e_1) = D(e_2) = 0$ 的导子 $D$ 的维数是多少？
:::
