---
title: 正交匹配追踪
---

贪心法一次加入一个指标来构建支持集。它选取与$y$中尚未解释的部分最匹配的列，然后把所有已选列用到最好。

::: definition def:sprs-pursuit (正交匹配追踪) {lean="none: orthogonal matching pursuit is an algorithm with a choice of a column and a least squares solve in each step, which the Lean files do not model"}
设$A$为字典，$y \in \mathbb{K}^m$。**正交匹配追踪**从$S_0 = \emptyset$、$x^{(0)} = 0$和$r_0 = y$开始。只要$r_{n-1} \ne 0$非零，第$n$步就做以下操作。

1. 选取一个指标$j_n$，使$|\langle a_j, r_{n-1} \rangle|$最大，并令$S_n = S_{n-1} \cup \{j_n\}$。
2. 令$x^{(n)}$为支持集包含在$S_n$中的向量，并使$\lVert y - A x^{(n)} \rVert$最小。
3. 令$r_n = y - A x^{(n)}$。它称为*残差*。
:::

第二步是最小二乘问题，所以$A x^{(n)}$是$y$在所选列向量张成空间上的投影。残差与这些列向量正交：$\langle a_j, r_n \rangle = 0$对于$j \in S_n$（@thm:hilb-decomposition）。这有三个后果。

- 只要$r_n \ne 0$，就有某列与$r_n$的内积非零，因为各列张成$\mathbb{K}^m$。所以每一步都选出一个新指标。
- 新列不在旧列的线性张成中，因为它们与$r_n$正交而它并不正交。所以所选列是线性无关的，最小二乘问题有唯一解。
- 至多经过$m$步，残差就变为$0$。

::: example ex:sprs-pursuit-hand (手工算两步)
设列分别为 $a_1 = (1,0,0)$、$a_2 = (0,1,0)$、$a_3 = (0,0,1)$、$a_4 = \frac13(1,2,2)$，并令 $y = (3, 2, 2)$。

第1步。$r_0 = y$与各列的内积依次为$3, 2, 2$和$\frac13(3 + 4 + 4) = \frac{11}{3}$。最大的是最后一个，所以$S_1 = \{4\}$。投影为$\frac{11}{3} a_4 = \frac{11}{9}(1, 2, 2)$，且$r_1 = \frac19(16, -4, -4)$。

第2步。$r_1$与各列的内积为$\frac{16}{9}, -\frac49, -\frac49, 0$，所以$S_2 = \{1, 4\}$。最小二乘问题有精确解$y = 2a_1 + 3a_4$，所以$r_2 = 0$且$x^{(2)} = (2, 0, 0, 3)$。

$a_4$的系数在第二步从$\frac{11}{3}$变为$3$。一个较早的方法叫*匹配追踪*，它保留第一个系数不变，每一步只减去$\langle a_j, r \rangle a_j$。
:::

::: algorithm alg:sprs-pursuit (正交匹配追踪)
程序用一步Gram-Schmidt正交化，为每加入一列就把所选列张成空间的正交基`q`扩充一个向量。数组`t`把所选列写在这个基下，最后通过回代求出系数。

```go file=examples/C6/sparse/pursuit.go region=pursuit
// Pursuit runs orthogonal matching pursuit on y with the unit columns a,
// for at most k steps, and stops when the residual or its largest product with
// a column has size at most tol.
func Pursuit(a [][]complex128, y []complex128, k int, tol float64) []complex128 {
    r := append([]complex128(nil), y...)
    var set []int           // the chosen columns
    var q, t [][]complex128 // a[set[l]] is the sum of t[l][i] q[i]
    var c []complex128      // c[i] is the product of q[i] and y
    for len(set) < k && Norm(r) > tol {
        best, size := 0, -1.0
        for j := range a {
            if p := cmplx.Abs(Dot(a[j], r)); p > size {
                best, size = j, p
            }
        }
        if size <= tol {
            break // the residual is orthogonal to all columns
        }
        u, row := append([]complex128(nil), a[best]...), []complex128(nil)
        for _, qi := range q {
            p := Dot(qi, u)
            sub(u, p, qi)
            row = append(row, p)
        }
        d := complex(Norm(u), 0)
        for i := range u {
            u[i] /= d
        }
        p := Dot(u, r)
        sub(r, p, u)
        set, q, t, c = append(set, best), append(q, u), append(t, append(row, d)), append(c, p)
    }
    x := make([]complex128, len(a))
    for l := len(set) - 1; l >= 0; l-- { // back substitution
        x[set[l]] = c[l] / t[l][l]
        for i := range l {
            c[i] -= x[set[l]] * t[l][i]
        }
    }
    return x
}
```
:::

一步大约需要$2mN$次运算计算与各列的内积，需要$4mn$次运算做Gram-Schmidt步骤。当$k$比$N$小得多时，$k$步大约需要$2kmN$次运算。由于舍入误差以及$y$中的噪声，程序在达到较小的容差时就停止，而不是等到$0$。

## 贪心选择何时正确

::: theorem thm:sprs-pursuit (正交匹配追踪的精确恢复) {lean="none: the exact recovery by orthogonal matching pursuit needs the algorithm of def:sprs-pursuit, which the Lean files do not model"}
设$A$为相干性为$\mu > 0$的字典。设$y = Ax$，其中$k = \lVert x \rVert_0 \ge 1$，且
$$ k < \frac12 \Big( 1 + \frac1\mu \Big) . $$ {#eq:sprs-pursuit-condition}
然后正交匹配追踪在每一步选择一个索引$\operatorname{supp} x$，并在恰好$k$步后停止，此时得到$x^{(k)} = x$。
:::

::: proof
设 $S = \operatorname{supp} x$。假设 $S_{n-1} \subseteq S$ 和 $r_{n-1} \ne 0$。这在 $n = 1$ 中成立。则 $r_{n-1} = Ax - Ax^{(n-1)} = Ac$ 对一个位于 $S$ 内的向量 $c \ne 0$ 成立。设 $i \in S$ 为具有最大 $|c_i|$ 的下标。对于这个 $i$，
$$ |\langle a_i, r_{n-1} \rangle| \ge |c_i| - \sum_{j \in S, \, j \ne i} |c_j| |\langle a_i, a_j \rangle| \ge |c_i| \big( 1 - (k-1)\mu \big) . $$
对于$l \notin S$我们得到$|\langle a_l, r_{n-1} \rangle| \le \sum_{j \in S} |c_j| |\langle a_l, a_j \rangle| \le |c_i| k\mu$。条件@eq:sprs-pursuit-condition说明$(2k - 1)\mu < 1$，即$k\mu < 1 - (k-1)\mu$。因此最大的乘积对应索引$S$，且$S_n \subseteq S$。

所选的索引不同，因此该方法最多进行 $k$ 步。它无法提前终止。如果 $r_n = 0$ 与 $n < k$，则 $x^{(n)}$ 是 $y$ 的一个表示，且其中非零项少于 $k$ 个，这与 @thm:sprs-uniqueness 相矛盾。所以 $S_k = S$。然后 $x$ 本身的支撑集在 $S_k$ 内，余量为 $0$，由于最小二乘问题有唯一解，故 $x^{(k)} = x$。
:::

对于$\mathbb{C}^{64}$中的尖峰和正弦波，我们有$\mu = \frac18$，条件是$k < 4.5$。我们在$1000$个最多含有$4$个非零项的随机向量上运行了程序，程序找到了所有向量。对于尖峰和余弦波，条件是$k < 3.33$。该方法还能找到大多数具有$10$个非零项的随机向量（@fig:sprs-recovery）。但定理是关于最坏情况的向量，而@exr:sprs-greedy-fails给出一个较小的字典，在其中具有两个非零项的向量会误导该方法。

::: check chk:sprs-greedy
1. $A$的列构成一个正交归一基。正交匹配追踪法首先找到哪些元素？
2. 若前$n$个选中的列张成$\mathbb{K}^m$，则经过$n$步后的残差是什么？
3. @thm:sprs-pursuit允许多少个非零项？$\mu = 0.05$
:::
