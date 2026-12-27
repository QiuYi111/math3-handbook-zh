---
title: 恩格尔定理
---

$V \ne 0$上的单个幂零算子$x$总会消去一个非零向量。若$x^m = 0$且$m$最小，取$u$使$x^{m-1} u \ne 0$，则$v = x^{m-1} u$满足$xv = 0$。两个幂零算子未必有共同的被消去向量：$\mathfrak{gl}_2$中的$E_{12}$和$E_{21}$分别只消去$e_1$和只消去$e_2$。但它们的括号$E_{11} - E_{22}$不幂零，所以它们不属于同一个由幂零算子构成的李代数。若属于这样的李代数，则在任何域上都存在共同的被消去向量。

::: theorem thm:nsol-engel-common (被幂零算子消去的共同向量)
设$V \ne 0$是域$k$上的有限维向量空间，$L$是$\mathfrak{gl}(V)$的子代数，其中所有元素都是幂零算子。则存在非零向量$v \ne 0$∈$V$，使得对所有$x \in L$，都有$xv = 0$。
:::

::: lean thm:nsol-engel-common
:::

证明对$\dim L$归纳。主要步骤是在$L$中找余维数为$1$的理想，即取一个极大子代数（@fig:nsol-engel-induction）。

::: proof
若$\dim L \le 1$，则$L = 0$或$L = k x$成立，其中$x$幂零，由上面的说明可得$v$。设$\dim L \ge 2$，并假设定理对所有更小维数和所有空间$V$成立。

第1步。取维数最大的子代数$K \ne L$；$K = 0$是一个候选，所以$K$存在。对$a \in K$，映射$\operatorname{ad} a$把$K$映入$K$，因此在商空间$L/K$上诱导作用$\overline{\operatorname{ad} a}(y + K) = [a, y] + K$。由@lem:nsol-ad-of-nilpotent，$\operatorname{ad} a$在$L$上幂零，所以$\overline{\operatorname{ad} a}$在$L/K$上幂零。这些映射$\overline{\operatorname{ad} a}$构成$\mathfrak{gl}(L/K)$的子代数，是$K$在同态下的像，维数至多为$\dim K < \dim L$。由于$L/K \ne 0$，由归纳法得$y \in L$，满足$y \notin K$和$[a, y] \in K$，对所有$a \in K$成立。

第2步。张成空间$K + k y$是子代数，因为$[a + sy, b + ty] = [a, b] + t[a, y] - s[b, y] \in K$。它比$K$大，所以由$K$的选取，它是$L$。因此$L = K + k y$，且$K$是$L$中余维数为$1$的理想，因为$[y, K] \subseteq K$。

第3步。对$K$用归纳法，空间$W = \{w \in V : aw = 0 \text{ for all } a \in K\}$不是$0$。对$w \in W$和$a \in K$，

$$
a(yw) = y(aw) + [a, y]w = 0 + 0 = 0,
$$

因为$[a, y] \in K$。所以$y$把$W$映入$W$。在$W$上，算子$y$幂零，所以按上面的说明，它消去某个非零的$v \ne 0$∈$W$。于是$v$既被$K$消去，也被$y$消去，所以$K + k y = L$。
:::

::: figure fig:nsol-engel-induction {fig=a9-nsol-engel-induction width=0.9}
证明的三个步骤。左图：在$L$中，极大子代数$K$和$K$外的元素$y$，满足$[K, y] \subseteq K$。右图：在$V$中，被$K$消去的空间$W$，$y$将它映入自身，以及$W$中被$y$消去的向量$v$。
:::

::: example ex:nsol-engel-n3 (在$\mathfrak{n}_3$上运行的证明)
取作用在$V = k^3$上的$L = \mathfrak{n}_3$。由$E_{23}$和$E_{13}$张成的$K$是$2$维子代数，因此是极大的。它是理想，因为$[E_{12}, E_{23}] = E_{13}$和$[E_{12}, E_{13}] = 0$。向量$w = (w_1, w_2, w_3)$满足$E_{23} w = w_3 e_2$和$E_{13} w = w_3 e_1$。所以$W$是由$e_1$和$e_2$张成的平面$w_3 = 0$。由$e_1 \mapsto 0$和$e_2 \mapsto e_1$，元素$y = E_{12}$把$W$映入$W$。它在$W$中的核是$k e_1$。所以$v = e_1$被$\mathfrak{n}_3$的所有元素消去。
:::

::: corollary cor:nsol-strict-triangular (被幂零算子向下移动的旗) {lean="none: the flag form of Engel's theorem; Mathlib states nilpotency, not a flag of subspaces"}
设$V$的维数为$n \ge 1$，$L \subseteq \mathfrak{gl}(V)$如@thm:nsol-engel-common中所述。则存在旗$0 = V_0 \subset V_1 \subset \dots \subset V_n = V$（A2，@def:inv-flag），使得对所有$x \in L$和所有$i \ge 1$，都有$x V_i \subseteq V_{i-1}$。在以$v_1, \dots, v_n$为基且满足$V_i = \operatorname{span}(v_1, \dots, v_i)$的基下，$L$的每个元素的矩阵都是严格上三角矩阵。特别地，$L$是幂零李代数。
:::

::: proof
对 $n$ 作归纳。定理指出存在非零的 $v_1 \ne 0$，使得 $L$ 将其消去，并令 $V_1 = k v_1$。若 $n = 1$，则已得证。否则，每个 $x \in L$ 在商空间 $V/V_1$ 上诱导出 $\bar{x}$，且 $\bar{x}$ 是幂零的。映射 $\bar{x}$ 构成 $\mathfrak{gl}(V/V_1)$ 的一个子代数，即 $L$ 在同态下的像。由归纳假设，存在 $V/V_1$ 中的旗 $\bar{V}_1 \subset \dots \subset \bar{V}_{n-1}$，满足 $\bar{x} \bar{V}_i \subseteq \bar{V}_{i-1}$。令 $V_{i+1}$ 为 $\bar{V}_i$ 在 $V$ 中的原像。于是 $\dim V_{i+1} = i + 1$ 且 $x V_{i+1} \subseteq V_i$。选取 $v_i \in V_i$ 位于 $V_{i-1}$ 之外。在基 $v_1, \dots, v_n$ 下，$L$ 中每个元素都属于 $\mathfrak{n}_n$；再由归纳法，对所有 $i$ 有 $L^i \subseteq \mathfrak{n}_n^i$。故由 @ex:nsol-nilpotent-examples 可知 $L$ 是幂零的。
:::

@fig:nsol-flag 展示了 $n = 3$ 对应的旗。

::: figure fig:nsol-flag {fig=a9-nsol-flag width=0.85}
$\dim V = 3$ 的旗 $0 = V_0 \subset V_1 \subset V_2 \subset V_3 = V$ 即 @cor:nsol-strict-triangular 所对应的旗，画成四个嵌套的方框。$L$ 中的每个元素都把每一步 $V_i$ 映到其下方的 $V_{i-1}$，由三个箭头表示。
:::

下一个结果是**恩格尔定理**。

::: theorem thm:nsol-engel (Engel定理)
设 $L$ 是域 $k$ 上的有限维李代数。则 $L$ 为幂零当且仅当 $L$ 中的每个元素都是 ad-幂零的。
:::

::: proof
若 $L^n = 0$，则对所有 $x$ 和 $y$ 有 $(\operatorname{ad} x)^n y \in L^n = 0$，如 @sec:nsol-nilpotent 所示。反过来，对 $\dim L$ 作归纳。若 $L = 0$，无需证明。设 $L \ne 0$，且每个 $\operatorname{ad} x$ 都是幂零的。映射 $\operatorname{ad} x$ 构成 $\mathfrak{gl}(L)$ 的子代数 $\operatorname{ad} L$，它是第 1 章中同态 $\operatorname{ad}$ 的像，其元素都是幂零的。由 $V = L$ 下的 @thm:nsol-engel-common，存在 $z \ne 0$∈$L$，使得对所有 $x$ 有 $[x, z] = 0$。于是 $Z(L) \ne 0$，且 $L/Z(L)$ 的维数更小。对 $x \in L$，$L/Z(L)$ 上的映射 $\operatorname{ad}(x + Z(L))$ 由 $\operatorname{ad} x$ 诱导，因此是幂零的。由归纳法知 $L/Z(L)$ 是幂零的；再由 @prop:nsol-center 第 2 部分知 $L$ 也是幂零的。
:::

::: lean thm:nsol-engel
:::

::: pitfall
一个矩阵的幂零李代数不一定由幂零矩阵构成：对角矩阵构成一个阿贝尔的、因此是幂零的李代数，而$I$不是幂零矩阵。Engel定理问的是每一个$\operatorname{ad} x$都是幂零的。它还要求每个元素都满足这一点，而不只是基中的元素。@sec:nsol-limits表明$\mathfrak{sl}_2$有一组由幂零矩阵构成的基，而$\mathfrak{sl}_2$不是幂零的。
:::

::: check chk:nsol-engel
1. 在 @ex:nsol-engel-n3 中，$E_{12}$ 和 $E_{23}$ 的张成是 $\mathfrak{n}_3$ 的子代数吗？
2. 设 $L \subseteq \mathfrak{gl}_2$ 是由幂零矩阵构成的李代数。证明 $\dim L \le 1$。
3. 海森堡代数 $\mathfrak{n}_3$ 是幂零的。每个满足 $x \in \mathfrak{n}_3$ 的 $\operatorname{ad} x$ 是否都是幂零的，且满足 $(\operatorname{ad} x)^2 = 0$？
:::
