---
title: 练习
---

::: exercise exr:nsol-derived-b3 {level=1}
找出$\mathfrak{b}_3$的导出级数中每一项的一个基。验证其维数依次为$6, 3, 1, 0$，如@ex:nsol-b3-derived所示。哪些项是阿贝尔的？
:::

::: exercise exr:nsol-lower-central-n4 {level=1}
找出$\mathfrak{n}_4$的下中央级数中每一项的一个基，并验证其维数依次为$6, 3, 1, 0$。然后求$\mathfrak{n}_4$的导出级数并加以比较。
:::

::: exercise exr:nsol-b2 {level=1}
设$L = \mathfrak{b}_2$，基为$E_{11}, E_{12}, E_{22}$。

1. 求$L$的导出级数和下中央级数。得出$L$是可解的且不是幂零的。
2. 求$\operatorname{ad} E_{11}$在此基下的矩阵。$E_{11}$是ad-幂零的吗？说明这与@thm:nsol-engel如何一致。
:::

::: exercise exr:nsol-ad-h {level=1}
在$\mathfrak{sl}_2$中取基$e, h, f$，写出$\operatorname{ad} e$、$\operatorname{ad} h$和$\operatorname{ad} f$的矩阵。$e$、$h$和$f$中哪些是ad-幂零的？用@thm:nsol-engel再次证明：当$k$的特征为$0$时，$\mathfrak{sl}_2$不是幂零的。
:::

::: exercise exr:nsol-solvable-closed {level=2}
本题是@prop:nsol-solvable-closed在幂零代数中的类似命题。设$L$为李代数。

1. 证明：对子代数$K$，有$K^i \subseteq L^i$；对同态$\pi$，有$\pi(L^i) = \pi(L)^i$。由此可得，幂零代数的子代数和商代数都是幂零的。
2. 证明@prop:nsol-solvable-closed的第3部分对幂零代数不成立：在$\mathfrak{b}_2$中，理想$J = kE_{12}$和商代数$\mathfrak{b}_2/J$都是幂零的。
3. 设$L = \mathfrak{b}_2$。求$L$的所有满足$J \subseteq Z(L)$的理想$J$。验证对每个这样的理想，商代数$L/J$都不是幂零的，正如@prop:nsol-center所要求的。
:::

::: exercise exr:nsol-center {level=2}
1. 证明：当$n \ge 2$时，$Z(\mathfrak{n}_n) = kE_{1n}$。
2. 证明：当$n \ge 2$时，$Z(\mathfrak{b}_n) = kI$。
3. 证明@prop:nsol-center的第1部分的逆命题不成立：找出一个李代数$L$，满足$Z(L) \ne 0$但不是幂零的。
4. 证明$\mathfrak{n}_n$的下中心列最后一个非零项是$Z(\mathfrak{n}_n)$。证明这一结论对$\mathfrak{n}_3 \oplus k$（$\mathfrak{n}_3$与一条中心直线的直和）不成立。
:::

::: exercise exr:nsol-ad-of-nilpotent {level=2}
@lem:nsol-ad-of-nilpotent表明：当$x$是满足$x^n = 0$的$n \times n$矩阵时，$(\operatorname{ad} x)^{2n-1} = 0$。本题说明指数$2n - 1$不能再减小。

1. 设$x = E_{12} + E_{23}$是$\mathfrak{gl}_3$中的元素，且作用在$\mathbb{Q}$上。证明$(\operatorname{ad} x)^4 E_{31} = 6E_{13}$。由此可得，满足$(\operatorname{ad} x)^k = 0$的最小$k$是$5$。
2. 设$x$为$n \times n$矩阵，在位置$(i, i+1)$处为$1$，其余位置为$0$。证明$(\operatorname{ad} x)^{2n-2} E_{n1} = (-1)^{n-1} \binom{2n-2}{n-1} E_{1n}$。
:::

::: exercise exr:nsol-sl2-nilpotent-basis {level=2}
设$k$的特征为$0$。设$h_i = E_{ii} - E_{i+1,i+1}$在$\mathfrak{sl}_n$中，对$1 \le i \le n - 1$。

1. 证明矩阵$E_{ij}$（其中$i \ne j$）与矩阵$h_i + E_{i,i+1} - E_{i+1,i}$一起构成$\mathfrak{sl}_n$的一个由幂零矩阵组成的基。当$n = 2$时，这就是@ex:nsol-sl2-nilpotent-basis的基$e, f, h + e - f$。
2. 证明$\mathfrak{sl}_n$不是幂零的，其中$n \ge 2$，并找出其中一个不是ad-幂零的元素。
3. 证明$\mathfrak{gl}_n$中不存在幂零矩阵的基。
:::

::: exercise exr:nsol-irreducible-one {level=2}
设$k = \mathbb{C}$，$L = \mathfrak{b}_2$。

1. 设$V$是$L$上的$1$维模。证明$E_{12}$在$V$上的作用是$0$。证明每一对数$(a, b)$都给出这样的模，其中$E_{11}$的作用是$a$，$E_{22}$的作用是$b$。
2. 使用@cor:nsol-irreducible-one证明每一个有限维不可约模都是这些模之一。
3. 证明自然模$\mathbb{C}^2$不是不可约的，并且它不是两个$1$维子模的直和。
:::

::: exercise exr:nsol-dim-three-series {level=2}
对@prop:nsol-dim-three的列表中每个代数，求导出级数、下中央级数和中心的维数。哪些代数是可解的？哪些是幂零的？
:::

::: exercise exr:nsol-compute-series {level=2 compute=true}
使用函数`DerivedSeries`、`LowerCentralSeries`、`Borel`和`StrictUpper`，它们来自@alg:nsol-derived-series和@alg:nsol-lower-central。对$n = 3, 4, 5, 6$，求$\mathfrak{b}_n$和$\mathfrak{n}_n$的两个级数的维数。核对@fig:nsol-series-table的表格。这里，$L$的导出长度是最小的$d$，满足$L^{(d)} = 0$；下中央长度是最小的$c$，满足$L^c = 0$。对哪些$n$，$\mathfrak{n}_n$的导出长度小于其下中央长度？
:::

::: exercise exr:nsol-lean {level=2 lean=true}
在 Mathlib 中，`LieAlgebra.ad K L x`是映射$\operatorname{ad} x$，而`LieRing.IsNilpotent L`说明$L$是幂零的。以`LieAlgebra.isNilpotent_iff_forall`的形式证明@thm:nsol-engel的困难方向。

```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  sorry
```
:::

::: exercise exr:nsol-engel-common {level=3}
本题用一列子代数给出@thm:nsol-engel-common的第二种证明。设$L \subseteq \mathfrak{gl}(V)$是由幂零映射构成的李代数，且$V \ne 0$，对$\dim L$用归纳法。

1. 设$K$是满足$K \ne L$的子代数。证明存在某个$y \in L$，满足$y \notin K$且$[y, K] \subseteq K$。提示：对$K$在$\mathfrak{gl}(L/K)$中的像应用定理。
2. 构造子代数$0 = K_0 \subset K_1 \subset \dots \subset K_m = L$，满足$\dim K_i = i$，且每个$K_i$都是$K_{i+1}$的理想。
3. 设$W_i$是所有满足$av = 0$（对一切$a \in K_i$）的$v \in V$组成的集合。证明对每个$i$，都有$W_i \ne 0$。
:::

::: exercise exr:nsol-invariance {level=3}
设$k$是特征为$p > 0$的代数闭域，且$V$的维数为$n < p$。

1. 证明@lem:nsol-invariance对$\mathfrak{gl}(V)$的每一个子代数$L$成立。
2. 证明：$\mathfrak{gl}(V)$的每一个可解子代数都有一个公共特征向量，如同@thm:nsol-lie所示。
3. 使用@prop:nsol-char-p证明假设$n < p$不能被$n \le p$替代。
:::

::: exercise exr:nsol-char-p {level=3}
设$k$的特征为$p > 0$，设$x$和$y$是@prop:nsol-char-p中的映射，取值在$k^p$中。

1. 对于$p = 5$，求$x$和$y$在$\mathbb{F}_5$上的所有特征向量。验证其中没有共同的特征向量。
2. 证明$k^p$是$L$所张成空间中$x$与$y$的不可约模。因此@cor:nsol-irreducible-one的结论在特征$p$下不成立。
3. 现在设$x, y \in \mathfrak{gl}_n(\mathbb{C})$，且$[y, x] = x$。证明$[y, x^j] = jx^j$，且对一切$j \ge 1$有$\operatorname{tr}(x^j) = 0$。由此推出$x$是幂零的。为什么这个论证对第2部分的映射$x$不成立？
:::

::: exercise exr:nsol-no-abelian {level=3}
设$L \ne 0$为有限维李代数。

1. 证明$L$是半单的，当且仅当它没有非零幂零理想。
2. 在$\mathfrak{b}_2$中，证明$N = kE_{12} + kI$是一个幂零理想，并且$\mathfrak{b}_2$的每一个幂零理想都包含于$N$。比较$N$与$\operatorname{Rad} \mathfrak{b}_2$。
:::

::: exercise exr:nsol-weakly-closed {level=4 source=jacobson1962}
设$V$是$k$上的有限维向量空间。若对一切$a, b \in W$，都存在$\gamma \in k$使$ab + \gamma ba \in W$，则称$V$的线性映射集合$W$是弱闭的。对映射集合$S$，令$S^*$为由所有乘积$s_1 s_2 \cdots s_r$（其中$r \ge 1$，且每个$s_i \in S$）的和组成的集合。证明雅各布森定理：若$W$是弱闭的，且$W$中每个元素都是幂零的，则对某个$N$，有$(W^*)^N = 0$。也就是说，$W^*$中任意$N$个元素的乘积都是$0$。由此推出@thm:nsol-engel-common和@thm:nsol-engel。
:::

::: exercise exr:nsol-vector-fields {level=4 source=hawkins2000}
直线上的多项式向量场是$p\,\partial$，其中$p \in \mathbb{C}[x]$，$\partial = d/dx$。括号为$[p\,\partial, q\,\partial] = (pq' - p'q)\,\partial$。

1. 证明这个括号使向量场构成一个无限维李代数。
2. 证明$e = \partial$、$h = -2x\,\partial$和$f = -x^2\,\partial$张成一个$\mathfrak{sl}_2$的副本。
3. 证明李的结论：每个有限维子代数的维数至多为$3$。提示：考察子代数中多项式$p$的次数。
:::
