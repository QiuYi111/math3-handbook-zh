---
title: 混合特征的完备环
---

在等特征情形，由@thm:lcdv-equal-characteristic得$K \cong k((t))$：环$\mathcal{O}_K$包含$k$的一个副本。在混合特征情形，它不能包含$k$，因为$p \neq 0$在$\mathcal{O}_K$中成立。但它包含$W(k)$的一个副本，这是最好的替代。如前所述，$e_K = v_K(p)$是绝对分歧指数。

::: theorem thm:lwit-mixed (具有完美剩余域的混合特征) {lean="none: the proof needs the universal property of the Witt vectors, which Mathlib does not have"}
设$K$是一个特征为$0$、对离散赋值完备的域，其完美剩余域为$k$，特征为$p$。设$e = e_K$。

1. 存在唯一的环同态$\iota: W(k) \to \mathcal{O}_K$，使得对所有$x \in W(k)$，$\iota(x)$的剩余类都是$x_0$。它是单射，并且$\iota(x) = \sum_{i \geq 0} [x_i^{1/p^i}]\,p^i$在$\mathcal{O}_K$中用Teichmüller代表元给出。
2. 通过$\iota$，将$W(k)$看成$\mathcal{O}_K$的子环，并设$K_0 \subseteq K$为其分式域。则$K/K_0$是完全分歧的，次数为$e$。对$K$的每个素元$\Pi$，都有$\mathcal{O}_K = W(k)[\Pi]$；$\Pi$在$K_0$上的极小多项式是$K_0$上的$e$次Eisenstein多项式。
3. 反过来，设$g(x)$是$W(k)$的分式域上的$e \geq 1$次Eisenstein多项式。则$W(k)[x]/(g(x))$是如上所述的一个域$K$的整数环，其剩余域为$k$，且$e_K = e$。
:::

::: proof
*第1部分。* 设$B = \mathcal{O}_K$，$J = \mathfrak{m}_K$。则$p \in J$，且由@prop:lcmp-limit，$B$是环$B/J^n$的极限。对恒等映射$k \to B/J$应用@thm:lwit-universal，恰好得到一个$\iota$。由@thm:lcdv-teichmuller，映射$\tau$是$a \mapsto [a]$，且$\iota(x)$的公式是@eq:lwit-lift。设$x \neq 0$，由@cor:lwit-dvr，$x = p^mu$，其中$u$是单位。则$\iota(x) = p^m\iota(u) \neq 0$，因为$\iota(u)$是单位，且在$K$中有$p \neq 0$。

*第2部分。* 域$K_0$对离散赋值完备，$\mathcal{O}_{K_0} = W(k)$，素元为$p$。我们对$W(k)$和$B = \mathcal{O}_K$使用@prop:lcdv-larger-ring。其中$p$不是零因子，且$\bigcap p^nB = 0$。有$\Pi^eB = pB$。剩余域$B/\Pi B = k$在$k$上的基是$1$。所以$1, \Pi, \dots, \Pi^{e - 1}$是$\mathcal{O}_K$在$W(k)$上的基。除以$p$的幂：同样的元素是$K$在$K_0$上的基。$K$和$K_0$的剩余域相同，所以$K/K_0$是完全分歧的，次数为$e$。@thm:lunr-eisenstein的第2部分说明，极小多项式是Eisenstein多项式。

*第3部分。* 设 $\Pi$ 是 $K_0$ 的一个代数闭包中 $g(x)$ 的一个根，即 $W(k)$ 的分式域。根据 @thm:lunr-eisenstein 的第 1 部分，域 $K = K_0(\Pi)$ 在 $K_0$ 上是次数为 $e$ 的全分歧扩张，并且它的整数环是 $W(k)[\Pi] \cong W(k)[x]/(g(x))$。由 @thm:lext-extension，它是完备的，并且它的剩余域是 $k$。由于 $p$ 是 $K_0$ 的一个素元，我们有 $v_K(p) = e$。
:::

当$e_K = 1$时，第2部分给出$\mathcal{O}_K = W(k)$。所以对每个$k$，这样的域在相差同构的意义下恰好只有一个；并且它作为函子依赖于$k$。@fig:lwit-mixed展示了一般情形。$K$对$K_0$的所有分歧都在上层，且由一个多项式描述。

::: figure fig:lwit-mixed {fig=t5-lwit-mixed width=0.85}
如@thm:lwit-mixed中的域$K$，$W(k)$的分式域$K_0$，以及$\mathbb{Q}_p$。中间一列是整数环，右列是剩余域。上层是完全分歧的，次数为$e_K$。在下层，$p$仍是素元，只有剩余域扩大。若$k/\mathbb{F}_p$是无限的，则其次数为无限。
:::

::: example ex:lwit-mixed-fields (四类域)
*局部域。* 设$K$是特征为$0$的局部域，且$k = \mathbb{F}_q$。则由@cor:lwit-unramified，$K_0$是$\mathbb{Q}_p$的非分歧扩张，剩余域为$\mathbb{F}_q$。

*$\mathbb{Q}_p^{ur}$的完备化。* $\mathbb{Q}_p^{ur}$的值群是$\mathbb{Z}$，剩余域是$\bar{\mathbb{F}}_p$（@thm:lunr-maximal）。由@prop:lcmp-invariants，其完备化有相同的不变量。所以其整数环是$W(\bar{\mathbb{F}}_p)$。元素是级数$\sum [a_i]p^i$，其中$a_i \in \bar{\mathbb{F}}_p$任意。它属于某个有限扩张$K_f$当且仅当所有$a_i$都在$\mathbb{F}_{p^f}$中，因为数位唯一。所以$\mathbb{Q}_p^{ur}$不完备。

*一个剩余域，两个域。* $\mathbb{Z}_3$上的多项式$x^2 - 3$和$x^2 + 3$分别给出域$\mathbb{Q}_3(\sqrt3)$和$\mathbb{Q}_3(\sqrt{-3})$。两者都有$k = \mathbb{F}_3$和$e = 2$。它们不同构。否则第二个域既包含$3$的平方根，又包含$-1$的平方根。那么它将包含$2$次的非分歧扩张$\mathbb{Q}_3(\sqrt{-1})$，并等于它，但$e = 2$。所以当$e_K > 1$时，$k$和$e_K$不能确定$K$。

*单位根。* 设$p$为奇数，$K = \mathbb{Q}_p(\zeta_p)$，素元为$\Pi = \zeta_p - 1$。这里$k = \mathbb{F}_p$，$e = p - 1$，Eisenstein多项式为$\frac{(x + 1)^p - 1}x = x^{p - 1} + px^{p - 2} + \dots + p$。
:::

::: remark rem:lwit-mixed-nonperfect (不完备的剩余域)
设$k = \mathbb{F}_p(s)$，并设$B$是$\mathbb{Z}[s]$在素理想$(p)$处局部化的完备化。则$B$是完备离散赋值环，其素元为$p$，剩余域为$k$。代入$s \mapsto s + p$给出$B$的一个自同构。它在$k$上是恒等映射，但在$B$上不是恒等映射。因此，用$B$代替$W(k)$时，定理第1部分的唯一性不再成立。对每个剩余域，这样的环$B$都存在，且任意两个都同构，但这种同构一般并不唯一[@cohen1946]。
:::

::: check chk:lwit-mixed
1. 设$K = \mathbb{Q}_2(\sqrt2, \sqrt5)$。求$k$、$e_K$、$K_0$，以及第2部分@thm:lwit-mixed中所述的艾森斯坦多项式。
2. 为何不存在从特征为$0$的$K$到$\mathbb{F}_p \to \mathcal{O}_K$的环同态？
3. 设 $e_K = 1$，设 $h$是 $k$ 的一个自同构。有多少个 $\mathcal{O}_K$ 的环自同构在 $k$ 上诱导出 $h$？
:::
