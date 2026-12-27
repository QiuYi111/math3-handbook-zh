---
title: 抽象的乔丹分解
---

半单李代数$L$自带一个无需选择的模，即伴随模。我们将$\operatorname{ad} x$拆分为两部分，并证明这两部分都来自$L$中的元素。

## 导出的组成部分

::: lemma lem:ssla-derivation-parts (导出的组成部分) {lean="none: needs the Jordan decomposition of a derivation as derivations; Mathlib does not state it"}
设$L$是$\mathbb{C}$上的有限维李代数，$D$是$L$的一个导子。设$D = D_s + D_n$是它作为$L$上算子的 Jordan–Chevalley 分解。则$D_s$和$D_n$都是$L$的导子。
:::

::: proof
对于$a \in \mathbb{C}$，设$L_a$为$D$的广义特征空间，即所有满足$x \in L$的$(D - a)^kx = 0$构成的空间，其中$k$是某个值。空间$L$是$L_a$的直和。我们先验证$D_s$是将$L_a$乘以$a$的算子。若$D_sx = ax$，则$(D - a)x = D_nx$。由于$D_n$与$D$可交换，可得$(D - a)^kx = D_n^kx$，即当$k$足够大时$0$成立。所以$D_s$对应于$a$的特征空间包含在$L_a$中。两个空间族的直和都是$L$，因此二者相等。

现在设$x \in L_a$和$y \in L_b$。由导子法则可得
$$ (D - a - b)[x, y] = [(D - a)x, y] + [x, (D - b)y] . $$
将此式应用$k$次。如同二项式定理，在归纳步骤中使用$\binom{k}{i} + \binom{k}{i-1} = \binom{k+1}{i}$，
$$ (D - a - b)^k[x, y] = \sum_{i=0}^{k} \binom{k}{i} \left[(D - a)^ix, (D - b)^{k-i}y\right] . $$ {#eq:ssla-binomial}
当$k$很大时，每一项都有$(D - a)^ix = 0$或$(D - b)^{k-i}y = 0$。因此$[x, y] \in L_{a+b}$，且
$$ D_s[x, y] = (a + b)[x, y] = [D_sx, y] + [x, D_sy] . $$
两边关于$x$和$y$都是双线性的，且空间$L_a$张成$L$。因此$D_s$是一个导子。导子构成一个向量空间，所以$D_n = D - D_s$也是一个导子。
:::

## $L$的分解

::: theorem thm:ssla-abstract-jordan (抽象约当分解) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
设$L$是$\mathbb{C}$上的半单李代数，且设$x \in L$。存在唯一的元素$x_s$和$x_n$属于$L$，使得

1. $x = x_s + x_n$;
2. $\operatorname{ad} x_s$可对角化且$\operatorname{ad} x_n$幂零；
3. $[x_s, x_n] = 0$.

若$y \in L$且$[x, y] = 0$，则$[x_s, y] = [x_n, y] = 0$。
:::

::: proof
中心$Z(L)$是阿贝尔理想，因此$0$（@prop:nsol-no-abelian）。所以映射$x \mapsto \operatorname{ad} x$是单射。由@thm:kill-derivations-inner，其像为整个$\operatorname{Der} L$。

设$D = \operatorname{ad} x$。由@lem:ssla-derivation-parts，$D_s$和$D_n$是导子。因此对唯一的$x_s, x_n \in L$，有$D_s = \operatorname{ad} x_s$和$D_n = \operatorname{ad} x_n$。由$\operatorname{ad}(x_s + x_n) = \operatorname{ad} x$得到第一部分。第二部分由$D_s$和$D_n$的选取得到。又$\operatorname{ad}[x_s, x_n] = [D_s, D_n] = 0$，故$[x_s, x_n] = 0$。

为证唯一性，设$x = s + n$具有这三个性质。则$\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$是可对角化算子与幂零算子之和，且二者可交换。由@thm:minp-jordan-chevalley，这些算子分别是$D_s$和$D_n$。由于$\operatorname{ad}$是单射，$s = x_s$且$n = x_n$。

最后，令 $[x, y] = 0$，然后 $Dy = 0$，因此 $y \in L_0$，且 $D_s$ 是 $0$ 在 $L_0$ 上。所以 $[x_s, y] = D_sy = 0$ 和 $[x_n, y] = Dy - D_sy = 0$。
:::

::: definition def:ssla-abstract-jordan (抽象约当分解) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
设 $L$ 是 $\mathbb{C}$ 上的半单李代数，且 $x \in L$。我们把 @thm:ssla-abstract-jordan 中的等式 $x = x_s + x_n$ 称为 $x$ 的**抽象若尔当分解**。其中，$x_s$ 和 $x_n$ 分别叫作 $x$ 的半单部分和幂零部分。
:::

::: definition def:ssla-semisimple-element (半单元素)
设$L$是$\mathbb{C}$上的半单李代数。当$\operatorname{ad} x$可对角化时，元素$x \in L$称为**李代数的半单元素**。
:::

::: lean def:ssla-semisimple-element
:::

所以$x$是半单的当且仅当$x_n = 0$。它是 ad 幂零的（@def:nsol-ad-nilpotent）当且仅当$x_s = 0$。只有$x = 0$同时满足：既可对角化又幂零的算子是$0$，而$\operatorname{ad}$是单射。

## 矩阵的组成部分

当$L$是矩阵时，$x$也具有矩阵的部分。我们来比较这两组。

设$V$是$\mathbb{C}$上的有限维空间，设$x = s + n$为$x \in \mathfrak{gl}(V)$的乔丹-舍瓦利分解。选取$V$的一个基，使得$s = \operatorname{diag}(a_1, \dots, a_m)$成立。则$[s, E_{ij}] = (a_i - a_j)E_{ij}$，因此$\operatorname{ad} s$在$\mathfrak{gl}(V)$上可对角化。映射$\operatorname{ad} n$由@lem:nsol-ad-of-nilpotent可知是幂零的。二者可交换，因为$[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$。所以在$\mathfrak{gl}(V)$上
$$ (\operatorname{ad} x)_s = \operatorname{ad} s, \qquad (\operatorname{ad} x)_n = \operatorname{ad} n . $$ {#eq:ssla-ad-parts}

现在设$L \subseteq \mathfrak{gl}(V)$是半单的，且具有$x \in L$。若$s$和$n$位于$L$中，则$\operatorname{ad} s$和$\operatorname{ad} n$将$L$映射到自身。在$L$上，它们仍然可对角化且幂零。因此$x_s = s$和$x_n = n$由@thm:ssla-abstract-jordan中的唯一性得出。对于$L = \mathfrak{sl}_n$，我们在第5.1节中看到$s$和$n$位于$L$中。所以在$\mathfrak{sl}_n$中，抽象分解就是矩阵的分解。第5.6节证明了对每一个半单$L \subseteq \mathfrak{gl}(V)$都成立。

::: example ex:ssla-ad-sl3 (第五节1的矩阵的伴随映射)
用@ex:ssla-sl3-parts减去$x = s + n$。矩阵$s$与$\operatorname{diag}(1, 1, -2)$互轭，而互轭是$\mathfrak{sl}_3$的自同构。因此，$\operatorname{ad} s$在$\mathfrak{sl}_3$上的特征值是$a_i - a_j$，对应于$i \neq j$和$0$，每个出现两次，对应对角矩阵的迹为$0$。这得到$3$和$-3$，各出现两次，以及$0$出现四次。特征值的个数总和为$8$。

对于$n = E_{12}$我们有$n^2 = 0$，所以$(\operatorname{ad} n)^3 = 0$（@lem:nsol-ad-of-nilpotent）。另外
$$ (\operatorname{ad} n)^2E_{21} = [E_{12}, E_{11} - E_{22}] = -2E_{12} \neq 0 . $$
所以$\operatorname{ad} x$与$\operatorname{ad} s$有相同的特征值，且不可对角化。
:::

::: example ex:ssla-sl2-parts ($\mathfrak{sl}_2$中的部分)
由@ex:ssla-sl2-types，每个$x \in \mathfrak{sl}_2(\mathbb{C})$作为矩阵都可对角化或是幂零的。因此，当$x = x_s$时$\det x \neq 0$；当$x = x_n$时$\det x = 0$。幂零元素$\alpha e + \beta h + \gamma f$是满足$\beta^2 + \alpha\gamma = 0$的那些元素，构成$\mathfrak{sl}_2$中的一个锥。映射$x \mapsto x_s$不是线性的。例如，$e_s = f_s = 0$，但$(e + f)_s = e + f$。
:::

该定理需要半单的$L$。在维数为$1$的代数$\mathbb{C}x$中，$\operatorname{ad}$是$0$，它看不出$x$。在海森堡代数中，所有$\operatorname{ad} x$都是幂零的，而$x_n$不会唯一，因为可以给它加上中心的一个元素。

::: check chk:ssla-jordan
1. 求$h + e$在$\mathfrak{sl}_2(\mathbb{C})$中的抽象 Jordan 分解。
2. 设$L = L_1 \oplus L_2$是两个半单理想在$\mathbb{C}$上的直和，且设$x = y + z$，其中$y \in L_1$、$z \in L_2$。用$y$和$z$的部分表示$x_s$。
3. 设 $x \in L$ 和 $a \in \mathbb{C}$。求 $(ax)_s$。
:::
