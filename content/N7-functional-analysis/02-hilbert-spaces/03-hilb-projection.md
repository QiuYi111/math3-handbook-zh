---
title: 正交投影
---

从$\mathbb{R}^3$开始。设$M$是由$x_1 + x_2 + x_3 = 0$给出的平面，$x = (1, 2, 3)$。平面$M$的法向量是$n = (1, 1, 1)$。当倍数为坐标的平均值$2$时，$x$减去$n$的倍数就在$M$中。所以$x = Px + (x - Px)$，其中$Px = (-1, 0, 1) \in M$，$x - Px = (2, 2, 2)$是$n$的倍数。@fig:hilb-decomposition展示了这种分解。点$Px$是$M$上离$x$最近的点，距离为$\lVert (2, 2, 2) \rVert = 2 \sqrt3$。本节对每个希尔伯特空间、每个闭子空间，都做同样的分解。

::: figure fig:hilb-decomposition {fig=n7-hilb-decomposition width=0.6}
平面$M$由$x_1 + x_2 + x_3 = 0$在$\mathbb{R}^3$中给出。向量为$x = (1, 2, 3)$，它在$M$中的投影是$Px = (-1, 0, 1)$，垂直于$M$的部分是$x - Px = (2, 2, 2)$。这三个向量在$Px$处构成直角。
:::

## 分解定理

N6 证明了实希尔伯特空间的投影定理（@thm:lsp-projection）。对闭子空间$M$，最近点$y_0$是$M$中唯一满足$x - y_0 \in M^\perp$的点。这里$M^\perp$是正交补$\{ z \in H : \langle u, z \rangle = 0 \text{ for all } u \in M \}$，与 A1 中一样。现在把它表述为空间的分解。标量可以是实数或复数。

::: theorem thm:hilb-decomposition (正交分解)
设$M$是$H$（标量域为$\mathbb{K}$）的闭子空间。则$M^\perp$是闭子空间，且每个$x \in H$都有唯一的形式$x = m + z$，其中$m \in M$，$z \in M^\perp$。$m$是$M$上离$x$最近的点，且$\lVert x \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$。
:::

::: proof
由柯西-施瓦茨不等式，对每个$u$，映射$z \mapsto \langle u, z \rangle$都是线性的且连续的。因此$M^\perp$是若干闭子空间的交集，也是闭子空间。

@thm:lsp-projection的第一部分只用了平行四边形法则和完备性，所以其证明对$\mathbb{K} = \mathbb{C}$也给出了最近点$m \in M$。设$z = x - m$。对$u \in M$和实数$t$，点$m + t u$在$M$中，所以
$$ \lVert z \rVert^2 \le \lVert z - t u \rVert^2 = \lVert z \rVert^2 - 2 t \operatorname{Re} \langle u, z \rangle + t^2 \lVert u \rVert^2 . $$
这对所有实数$t$成立，所以$\operatorname{Re} \langle u, z \rangle = 0$。把$u$换成$i u$，同样成立。因为$\langle i u, z \rangle = -i \langle u, z \rangle$，所以得到$\operatorname{Im} \langle u, z \rangle = 0$。因此$z \in M^\perp$。

如果同一个 x 有两种这样的形式$x = m + z = m' + z'$，那么$m - m' = z' - z$既在$M$中，也在$M^\perp$中。它与自身正交，所以它是$0$。最后，由$\langle m, z \rangle = 0$得到$\lVert m + z \rVert^2 = \lVert m \rVert^2 + \lVert z \rVert^2$。
:::

::: lean thm:hilb-decomposition
:::

向量$m$是$x$在$M$上的正交投影$P_M x$，如同A1中那样。当$M$清楚时，我们将$P_M$简记为$P$。我们说$H$是正交和$M \oplus M^\perp$。

::: example ex:hilb-half-interval (在一半区间上为零的函数)
在$L^2[0, 1]$中，设$M$为所有在$[0, \frac12]$上几乎处处满足$f = 0$的函数$f$的集合。则$M^\perp$为所有在$(\frac12, 1]$上几乎处处满足$g = 0$的函数$g$的集合，且
$$ f = \mathbf{1}_{(1/2, 1]} f + \mathbf{1}_{[0, 1/2]} f $$
这是分解，所以$P f = \mathbf{1}_{(1/2, 1]} f$。当$f(x) = x$时，$f$到$M$的距离是$\lVert \mathbf{1}_{[0, 1/2]} f \rVert = \big( \int_0^{1/2} x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{24}} \approx 0.204$。
:::

## 投影作为算子

在$\mathbb{R}^3$的例子中，映射$x \mapsto Px$是矩阵$I - \frac13 n n^{\mathsf T}$。下一个命题列出了这个矩阵的性质，这些性质对每个闭子空间都成立。

::: proposition prop:hilb-projection-operator (投影的性质)
设$M \ne \{0\}$是希尔伯特空间$H$的一个闭子空间，且$P = P_M$。

1. $P$是线性的，且$P^2 = P$；$P$的值域是$M$，$P$的核是$M^\perp$。
2. $\lVert P x \rVert \le \lVert x \rVert$对所有$x$成立，当$x \in M$时取等号。所以$P$有界，范数为$1$。
3. $\langle P x, y \rangle = \langle x, P y \rangle$对所有$x, y \in H$成立。
4. $M^{\perp}$是闭的，$I - P$是投影$P_{M^\perp}$。
:::

::: proof
1. 设两个分解为$x = m + z$和$x' = m' + z'$。由唯一性，$a x + b x' = (a m + b m') + (a z + b z')$是$a x + b x'$的分解。所以$P$是线性的。当$m \in M$时，分解为$m = m + 0$，所以$P m = m$，$P^2 = P$。并且$P x = 0$当且仅当$x = z \in M^\perp$。
2. 由定理可知，$\lVert P x \rVert^2 = \lVert x \rVert^2 - \lVert z \rVert^2 \le \lVert x \rVert^2$。对于$x \in M$，$P x = x$。
3. 写$y = m' + z'$。然后写$\langle P x, y \rangle = \langle m, m' + z' \rangle = \langle m, m' \rangle$，再写$\langle x, P y \rangle = \langle m + z, m' \rangle = \langle m, m' \rangle$。
4. 分解$x = z + m$包含$z \in M^\perp$和$m \in M \subseteq (M^\perp)^\perp$。由闭子空间$M^\perp$的定理中的唯一性，可得$P_{M^\perp} x = z = x - P x$。
:::

::: lean prop:hilb-projection-operator
:::

反之，一个满足$Q^2 = Q$和$\langle Q x, y \rangle = \langle x, Q y \rangle$的有界线性映射$Q$是其值域上的投影。@exr:hilb-projection-char证明了这一点，并说明$Q^2 = Q$并不够。

## 双重补空间

在$\mathbb{R}^n$中，每个子空间$M$都满足$(M^\perp)^\perp = M$。在无限维中，子空间不必是闭的，而双重补空间只能看出它的闭包。

::: proposition prop:hilb-perp-perp (双重补空间)
设$M$是希尔伯特空间$H$的子空间，不论它是否闭。则$(M^\perp)^\perp = \overline{M}$。特别地，$M$在$H$中稠密当且仅当$M^\perp = \{0\}$。
:::

::: lean prop:hilb-perp-perp
:::

@exr:hilb-perp-perp给出了证明：把@thm:hilb-decomposition应用于$M$的闭包。

检验“$M^\perp = \{0\}$”是证明子空间稠密的常用方法。下面是$\ell^2$中的两个子空间，一个是闭的，一个是稠密的。

::: example ex:hilb-l2-hyperplanes ($\ell^2$中的两个超平面)
设$a = (2^{-k})_{k \ge 1}$，则$\lVert a \rVert^2 = \sum 4^{-k} = \frac13$。集合$M = \{ x \in \ell^2 : \langle a, x \rangle = 0 \}$是闭子空间，由@prop:hilb-perp-perp知$M^\perp = \overline{\operatorname{span} \{a\}} = \operatorname{span} \{a\}$。$e_1$的分解是$e_1 = (e_1 - \frac32 a) + \frac32 a$，因为$\langle a, e_1 \rangle / \lVert a \rVert^2 = \frac32$，且$e_1$到$M$的距离是$\frac32 \lVert a \rVert = \frac{\sqrt3}{2} \approx 0.866$。

现在设$D \subseteq c_{00}$为满足$\sum_k x_k = 0$的有限序列的集合。若$y \perp D$，则$y \perp e_1 - e_k$，因此对所有$k$都有$y_k = y_1$；又因$y \in \ell^2$，有$y = 0$。所以$D$在$\ell^2$中稠密，尽管在$\mathbb{R}^n$中，和为$0$的向量构成一个超平面，它是闭子空间，但不稠密。@exr:hilb-dense-perp还给出了另外两个稠密子空间。
:::

## 有限组向量的最佳逼近

设$u_1, \dots, u_m$是$H$中的线性无关向量，$M$是它们的张成空间。有限维子空间是完备的（@sec:bsp-finite-dim），所以$M$是闭的。记$P x = \sum_j c_j u_j$。对每个$i$，条件$x - P x \perp u_i$即为
$$ \sum_{j = 1}^{m} \langle u_i, u_j \rangle c_j = \langle u_i, x \rangle \qquad (i = 1, \dots, m) . $$
这些就是每个希尔伯特空间中的 A1 正规方程。矩阵$G = (\langle u_i, u_j \rangle)$是该组的格拉姆矩阵。它可逆，因为当$c \ne 0$时$\overline{c}^{\mathsf T} G c = \lVert \sum c_j u_j \rVert^2 > 0$。误差由定理给出：$\lVert x - P x \rVert^2 = \lVert x \rVert^2 - \lVert P x \rVert^2$，以及$\lVert P x \rVert^2 = \langle P x, x \rangle$。

::: example ex:hilb-best-quadratic ($L^2$中的最佳二次函数)
取$f(x) = |x|$属于$L^2[-1, 1]$，并取$u_1, u_2, u_3 = 1, x, x^2$。当$i + j$为偶数时内积为$\langle x^i, x^j \rangle = \frac{2}{i + j + 1}$，当$i + j$为奇数时为$0$；当$i$为偶数时，$\langle x^i, |x| \rangle = \frac{2}{i + 2}$。因此正规方程为
$$ \begin{pmatrix} 2 & 0 & 2/3 \\ 0 & 2/3 & 0 \\ 2/3 & 0 & 2/5 \end{pmatrix} \begin{pmatrix} c_0 \\ c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 1/2 \end{pmatrix} . $$
第二行给出$c_1 = 0$。第三行的三倍减去第一行，得到$\frac{8}{15} c_2 = \frac12$，所以$c_2 = \frac{15}{16}$。再由第一行得$c_0 = \frac{3}{16}$。因此$p = \frac{3}{16} + \frac{15}{16} x^2$，与@sec:hilb-examples所述一致。取$\lVert f \rVert^2 = \frac23$和$\langle p, f \rangle = \frac{3}{16} \cdot 1 + \frac{15}{16} \cdot \frac12 = \frac{21}{32}$，误差为
$$ \lVert f - p \rVert^2 = \frac23 - \frac{21}{32} = \frac{1}{96} . $$
:::

单项式的格拉姆矩阵条件数很差，所以下面的算法用精确分数计算。

::: algorithm alg:hilb-best (用正规方程求最佳逼近)
1. 给定$u_1, \dots, u_m$的格拉姆矩阵$G$以及向量$b$，其中$b_i = \langle u_i, x \rangle$
2. 对于$k = 1, \dots, m$
3. | 对于 $i = k + 1, \dots, m$
4. | | 用行$i$减去$G_{ik}/G_{kk}$倍的行$k$的值（来自$[G \mid b]$）
5. 对于$i = m, \dots, 1$
6. | 令$c_i = \big( b_i - \sum_{j > i} G_{ij} c_j \big) / G_{ii}$
7. 返回 $c_1, \dots, c_m$，$P x = \sum c_i u_i$的系数。
:::

第4步中的主元$G_{kk}$是正定矩阵$G$的两个顺序主子式之比，因此为正。Go 函数用`math/big`包中的分数进行计算。

```go file=examples/N7/hilbert/hilbert.go region=best
for k := 0; k < m; k++ {
    // G is positive definite, so the pivot A[k][k] is positive
    for i := k + 1; i < m; i++ {
        r := new(big.Rat).Quo(A[i][k], A[k][k])
        for j := k; j <= m; j++ {
            A[i][j].Sub(A[i][j], new(big.Rat).Mul(r, A[k][j]))
        }
    }
}
c := make([]*big.Rat, m)
for i := m - 1; i >= 0; i-- {
    s := new(big.Rat).Set(A[i][m])
    for j := i + 1; j < m; j++ {
        s.Sub(s, new(big.Rat).Mul(A[i][j], c[j]))
    }
    c[i] = s.Quo(s, A[i][i])
}
return c
```

::: check chk:hilb-projection
1. 求$x = (1, 0, 0)$在平面$x_1 + x_2 + x_3 = 0$上的投影，以及$x$到平面的距离。
2. 在$L^2[0, 1]$中，设$M$如@ex:hilb-half-interval所述。求$P f$以及$f = 1$中$f$到$M$的距离。
3. 设$M$是$H$的子空间，且满足$M^\perp = \{0\}$。$M$一定等于$H$吗？
:::
