---
title: 格
---

设$\Gamma$是李群$G$的离散子群。它是闭的。因为如果$\Gamma$中的元素在$G$中收敛，那么相邻元素的商趋于$e$，所以它们最终等于$e$。计数测度是$\Gamma$上的左、右哈尔测度，所以$\Delta_\Gamma = 1$。由@thm:lhaa-quotient-measure，空间$G/\Gamma$有不等于$0$的不变拉东测度，当且仅当$\Delta_G = 1$在$\Gamma$上成立。

::: definition def:mahl-lattice (李群中的格)
李群$G$的离散子群$\Gamma$称为**$G$中的格**，如果$G/\Gamma$有$G$-不变拉东测度$\lambda$，满足$0 < \lambda(G/\Gamma) < \infty$。如果$G/\Gamma$是紧的，则称该格是*共紧的*。
:::

::: lean def:mahl-lattice
:::

用文字说，李群中的格就是一个离散子群，其商空间体积有限。

::: proposition prop:mahl-unimodular (有格的群是幺模的) {lean="none: Mathlib has the modular function, but not this result for groups with a lattice"}
如果$G$有格，那么$\Delta_G = 1$。
:::

::: proof
设$\Gamma$是格，测度为$\lambda$。那么$\Delta_G = 1$在$\Gamma$上成立，所以$D(g\Gamma) = \Delta_G(g)$是$G/\Gamma$上的连续函数。假设存在$h \in G$使$c = \Delta_G(h) > 1$。对$k \in \mathbb{Z}$，令$E_k = \{ x \in G/\Gamma : c^k \le D(x) < c^{k + 1} \}$。这些集合互不相交且覆盖$G/\Gamma$。由$D(hx) = c\,D(x)$得$hE_k = E_{k + 1}$，且所有$E_k$的测度相同。由于$\lambda(G/\Gamma)$有限，这个测度是$0$。于是$\lambda(G/\Gamma) = 0$，矛盾。
:::

所以设$G$是幺模的，具有哈尔测度$\mu_G$。对离散子群$\Gamma$，我们用魏尔公式@eq:lhaa-weil并取$\Gamma$上的计数测度，把$\lambda$缩放。对$G$上的每个博雷尔函数$f \ge 0$
$$ \int_G f \, d\mu_G = \int_{G/\Gamma} \Big( \sum_{\gamma \in \Gamma} f(g\gamma) \Big) d\lambda(g\Gamma) . $$ {#eq:mahl-unfold}
数$\operatorname{covol}(\Gamma) = \lambda(G/\Gamma) \in (0, \infty]$是离散子群$\Gamma$的**余体积**。它取决于$\mu_G$的选择。子群$\Gamma$是格，当且仅当它的余体积有限。

::: lemma lem:mahl-count (代表集合的体积) {lean="none: the proof is long and is left to a later pass"}
设$\Gamma$是幺模李群$G$的离散子群，设$F \subseteq G$是博雷尔集。

1. $\mu_G(F) = \int_{G/\Gamma} n_F \, d\lambda$，其中$n_F(g\Gamma)$是$g\Gamma \cap F$的元素个数。
2. 如果$F$与每个陪集$g\Gamma$都相交，那么$\operatorname{covol}(\Gamma) \le \mu_G(F)$。
3. 如果$F$与每个陪集都恰好相交于$m$个点，则$\operatorname{covol}(\Gamma) = \mu_G(F)/m$。
:::

::: proof
第一部分是@eq:mahl-unfold对于$f = \mathbf{1}_F$。第二部分中处处有$n_F \ge 1$，第三部分几乎处处有$n_F = m$。
:::

::: example ex:mahl-rn (群$\mathbb{R}^n$中的格)
由@lem:gexp-discrete可知，$\mathbb{R}^n$中的离散子群是$\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$，其中向量线性无关。对于$k = n$，这个格胞与每个陪集恰好相交一次，所以$\Gamma$是格，在勒贝格测度下的余体积为$|\det(v_1, \dots, v_n)|$。这就是第12.1节中的那个数。对于$k < n$，把这些向量扩充成一组基。由满足$0 \le x_i < 1$（其中$i \le k$）的$\sum x_iv_i$组成的集合与每个陪集恰好相交一次，并且体积无穷，所以$\Gamma$不是群$\mathbb{R}^n$中的格。对于$G = \mathbb{R}^n$，这个词的两种含义一致。
:::

::: example ex:mahl-heisenberg (Heisenberg群的整点)
在$\mathrm{Heis}$中，结合乘积@eq:gliea-heisenberg，设$\Gamma$为具有整数坐标的点构成的子群。我们有
$$ (x, y, z)(a, b, c) = (x + a, \, y + b, \, z + c + xb) . $$ {#eq:mahl-heis-coset}
选取整数$a$和$b$，使$0 \le x + a < 1$且$0 \le y + b < 1$；再选$c$，使$0 \le z + c + xb < 1$。这三个选择都是唯一的。所以盒子$[0, 1)^3$与每个陪集恰好相交一次。由@ex:lhaa-three-groups可知，测度$dx \, dy \, dz$是一个哈尔测度，所以$\operatorname{covol}(\Gamma) = 1$。闭盒子是紧的，并且它的像为$\mathrm{Heis}/\Gamma$，所以$\Gamma$是余紧的。

这个盒子看起来像$\mathbb{Z}^3$的格胞，但它的面按另一种方式粘合（@fig:mahl-heisenberg）。由@eq:mahl-heis-coset可知，点$(x, 0, z)$与点$(x, 1, z + x)$在同一个陪集中。
:::

::: figure fig:mahl-heisenberg {fig=g12-mahl-heisenberg width=0.62}
一个与$\mathrm{Heis}$的整点的每个陪集恰好相交一次的盒子。前面$y = 0$按$(x, 0, z) \mapsto (x, 1, z + x)$粘到后面$y = 1$上：前面的水平线变成后面的斜线。
:::

::: example ex:mahl-axb-none (没有格的群)
映射$x \mapsto ax + b$（其中$a > 0$）构成的群不是单模的（@ex:lhaa-axb）。所以由@prop:mahl-unimodular可知，它没有格。这也许让人意外，因为@ex:lhaa-axb中盒子$Q$的平移可以覆盖整个群。把$Q$移动的元素$(2^k, 2^km)$并不构成子群。例如，$(2, 0)^{-1}(1, 1)(2, 0) = (1, \frac12)$就不是其中之一。
:::

::: pitfall pit:mahl-finite-not-compact
余紧的离散子群是格（@exr:mahl-cocompact），但格不必是余紧的。在下一节中，$SL(2, \mathbb{Z})$是$SL(2, \mathbb{R})$中的格，并且商空间不是紧的。
:::

::: check chk:mahl-lattices
1. 哪些$\mathbb{Z}$的子群是$\mathbb{Z}$中的晶格，哪些是$\mathbb{R}$中的晶格？
2. 证明：紧李群的每个离散子群都是格。如果$\mu_G(G) = 1$，它的余体积是多少？
3. 将$\mu_G$替换为$5\mu_G$。$\operatorname{covol}(\Gamma)$会发生什么变化？
:::
