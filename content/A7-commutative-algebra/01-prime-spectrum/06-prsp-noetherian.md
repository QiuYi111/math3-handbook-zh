---
title: 诺特空间
---

一个诺特环没有无限严格递增的理想链（A4，@def:noeth-noetherian-ring）。闭集反转包含关系，因此在谱上这转化为对闭集递减链的条件。

::: definition def:prsp-noetherian-space (诺特拓扑空间)
拓扑空间$X$称为**诺特拓扑空间**，如果$X$的任意闭子集递降链$F_1 \supseteq F_2 \supseteq \dots$都会终止，即对某个$n$有$F_n = F_{n + 1} = \dots$。
:::

::: lean def:prsp-noetherian-space
:::

与环的情形类似，$X$是诺特空间，当且仅当每个非空闭子集族都有极小元。诺特空间的每个子集都是诺特空间，因为$Y$中闭集$Y \cap F_n$的递减链给出$X$中闭集的递减链$\overline{Y \cap F_n}$，并且$Y \cap \overline{Y \cap F_n} = Y \cap F_n$。

::: proposition prop:prsp-noetherian-space (诺特环的谱)
如果$A$是诺特环，那么$\operatorname{Spec} A$是诺特拓扑空间。
:::

::: proof
设$Z_1 \supseteq Z_2 \supseteq \dots$是$\operatorname{Spec} A$中的递减闭集链。由@thm:prsp-correspondence可知，$I(Z_1) \subseteq I(Z_2) \subseteq \dots$是递增的理想链。由于$A$是诺特环，这个链终止；并且$Z_n = V(I(Z_n))$，因为$Z_n$是闭集。因此，$Z_n$的链也终止。
:::

::: lean prop:prsp-noetherian-space
:::

证明只用到根理想的递增链性质，所以逆命题不成立。设$A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$。每个素理想都包含每个$x_i$，因为$x_i^2 = 0$，所以$\operatorname{Spec} A$只有一个点$(x_1, x_2, \dots)$，并且是诺特空间。但$(x_1) \subsetneq (x_1, x_2) \subsetneq \dots$并不终止，因为令$x_1 = \dots = x_n = 0$即可得到$x_{n + 1} \notin (x_1, \dots, x_n)$。

::: theorem thm:prsp-components (诺特空间只有有限多个不可约分支。)
设$X$是诺特拓扑空间。那么$X$可以写成有限个不可约闭子集的并$Z_1 \cup \dots \cup Z_r$。如果没有任何一个$Z_i$包含在另一个$Z_j$中，那么$Z_1, \dots, Z_r$恰好是$X$的全部不可约分支。
:::

::: proof
存在性由 A4 中的讨论（@prop:noeth-components）通过诺特归纳法得到。设$\mathcal{S}$是$X$中不能写成有限个不可约闭子集的并的所有闭子集的集合。假设$\mathcal{S}$非空，并取$F$为其中的极小元。由于$\emptyset$是空并集，所以$F \neq \emptyset$。又$F$不可约，于是$F = F_1 \cup F_2$，其中闭集$F_1, F_2$小于$F$。由极小性，它们都不属于$\mathcal{S}$，因此都是有限个不可约闭子集的并，于是$F$也是有限个不可约闭子集的并。这与$F \in \mathcal{S}$矛盾。

去掉重复的集合，再去掉严格包含在另一个集合中的每个$Z_i$。设$Z$是一个不可约分支。那么$Z = (Z \cap Z_1) \cup \dots \cup (Z \cap Z_r)$，其中每个子集都是$Z$中的闭集，所以是闭子集。由于$Z$不可约，对某个$i$有$Z \subseteq Z_i$；又因为$Z$是一个成分，所以$Z = Z_i$。反过来，$Z_i$包含在某个不可约分支里，而根据已证明的结果，该分支就是某个$Z_j$。于是$Z_i \subseteq Z_j$给出$i = j$，所以$Z_i$是一个不可约分支。
:::

::: lean thm:prsp-components
:::

由@cor:prsp-minimal-components和@prop:prsp-noetherian-space可得关于环的结论。设$A$是诺特环，$I$是它的一个理想。$V(I)$的不可约分支对应于$I$上的极小素理想，并且$V(I)$作为$\operatorname{Spec} A$的子集是诺特空间。因此，$I$只有有限多个极小素理想$\mathfrak{p}_1, \dots, \mathfrak{p}_r$。特别地，$A$只有有限多个极小素理想。根据@prop:prsp-minimal-exist，每个包含$I$的素理想都包含某个$\mathfrak{p}_i$，因此@cor:prsp-radical-primes给出
$$ \operatorname{rad}(I) = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r . $$ {#eq:prsp-radical-minimal}

对于$\mathbb{Z}$中的$I = (12)$，它就是$\operatorname{rad}(12) = (2) \cap (3)$。对于$k[x, y, z]$中的$I = (xy, xz)$，它就是$(x) \cap (y, z)$。如果没有诺特条件，极小素理想可能有无限多个。在$\mathbb{F}_2^{\mathbb{N}}$中，即不可数个$\mathbb{F}_2$的乘积，每个元素都是幂等元。因此，一个素理想$\mathfrak{p}$给出一个每个元素都是幂等元的整环，而这个整环只能是$\mathbb{F}_2$。于是每个素理想既是极大的，也是极小的。各个投影的核就是无限多个这样的素理想。

## 与代数簇的联系

A4 已证明：每一个仿射簇都是$F^n$中若干不可约簇的有限并（A4，@prop:noeth-components）。点$a \in F^n$对应极大理想$(x_1 - a_1, \dots, x_n - a_n)$；该理想包含在$V(I)$中，当且仅当对每个$f \in I$都有$f(a) = 0$。第六章证明了零点定理。对于代数闭域$F$，该定理说明这些理想就是所有极大理想。于是，该仿射簇就是$V(I)$中闭点的集合，两种分解彼此一致。

诺特条件使每一个子集都具有准紧性，不仅限于整个空间。

::: example ex:prsp-noetherian-compact (Noetherian谱的开集)
设$X$是诺特空间，$Y \subseteq X$，且$Y \subseteq \bigcup_j U_j$具有开集$U_j$。对$U_j$取任意有限并，所得开集的补集构成一个非空闭集族，因此其中有一个极大的有限并开集$U$。于是对每个$j$都有$U_j \subseteq U$，否则$U \cup U_j$会更大，因此$Y \subseteq U$。所以$X$的每个子集都是准紧的。对于非诺特环，这一性质不成立。在$\operatorname{Spec} k[x_1, x_2, \dots]$中，开集$U = D(x_1) \cup D(x_2) \cup \dots$不是准紧的。点$(x_1, \dots, x_n)$属于$D(x_{n + 1}) \subseteq U$，但不属于$D(x_1) \cup \dots \cup D(x_n)$。
:::

::: check chk:prsp-noetherian
1. 求$\operatorname{Spec} k[x, y]/(x^2 y - y)$的不可约成分。
2. 求$\mathbb{Z}/360$的极小素理想，并验证它们的交集就是幂零根。
3. 每一个有限拓扑空间都是诺特空间吗？
:::
