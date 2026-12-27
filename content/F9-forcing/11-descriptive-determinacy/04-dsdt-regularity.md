---
title: 范畴与测度
---

一个实数集可以在两种意义上显得“很小”：它可以是贫集（@def:baire-meagre），也可以测度为零（@def:leb-measure-zero）。这两种性质互不蕴含。本节中的一个证明表明，解析集对这两种概念都表现良好；这个证明用到选择公理。

## 误差可以很小的好集合

::: definition def:dsdt-baire-property (贝尔性质)
如果存在开集 $O$，使得对称差 $A \mathbin{\triangle} O$ 是贫集，就称集合 $A \subseteq X$ 具有**贝尔性质**。
:::

每个博雷尔集都有这个性质。开集也有。如果 $A \mathbin{\triangle} O$ 是贫集，那么 $A$ 的补集与开集 $X \setminus \overline{O}$ 只相差 $(A \mathbin{\triangle} O) \cup (\overline{O} \setminus O)$ 的一个子集，而开集 $\overline{O} \setminus O$ 的边界是无处稠密的。对于可数并，我们取开集的并。

对于测度，我们需要一个属于测度论的事实。N6 卷构造了测度。这里我们直接引用文献 [@oxtoby1980; @kechris1995，第 17 节]。

> *硬币测度。* 在 $\mathcal{C}$ 的博雷尔集上，恰好存在一个可数可加的函数 $\mu$，满足：对每个有限位串 $s$，$\mu([s]) = 2^{-\operatorname{len}(s)}$。可数可加是指：对互不相交的集合 $B_0, B_1, \dots$，$\mu(\bigcup_i B_i) = \sum_i \mu(B_i)$。对每个博雷尔集 $B$ 和每个 $\varepsilon > 0$，都存在开集 $O \supseteq B$，使得 $\mu(O) < \mu(B) + \varepsilon$。

所以 $\mu([s])$ 是公平的硬币恰好给出 $s$ 各位的概率。如果集合 $A \subseteq \mathcal{C}$ 包含在测度任意小的博雷尔集中，就称它是*零集*。这时它包含在一个测度为 $0$ 的博雷尔集中。如果对某个博雷尔集 $B$，$A \mathbin{\triangle} B$ 是零集，就称集合 $A \subseteq \mathcal{C}$ 是*可测的*，这时 $\mu(A) = \mu(B)$。

这与 $[0, 1]$ 上的勒贝格可测性相同。二进制数位把 $\mathcal{C}$ 映到 $[0, 1]$ 上，而 $[s]$ 映到一个长度为 $2^{-\operatorname{len}(s)}$ 的区间。只有可数多个点有两个原像。一个集合是勒贝格可测的，当且仅当它只差一个零集就是博雷尔集 [@oxtoby1980]。

## 用一个证明得到两个结论

设 $\mathcal{I}$ 是 $X$ 的一个子集族。如果它包含每个成员的子集，也包含每个成员的可数并，就称它是*σ-理想*。我们考虑一个具有另外两条性质的σ-理想：

1. $\mathcal{I}$ 的每个成员都包含在一个属于 $\mathcal{I}$ 的博雷尔集中；
2. 由两两不相交、且不属于 $\mathcal{I}$ 的博雷尔集组成的每个族都是可数的。

如果一个集合与某个博雷尔集相差 $\mathcal{I}$ 中的一个成员，就称这个集合是*$\mathcal{I}$-可测*的。

::: lemma lem:dsdt-two-ideals (两种情况)
$X$ 的贫子集和 $\mathcal{C}$ 的零集都是具有性质 1 和 2 的σ-理想。对于贫集，“$\mathcal{I}$-可测”就是“具有贝尔性质”。
:::

::: proof
*贫集。* 贫集包含在可数个闭的无处稠密集的并中。这给出性质 1。对于性质 2，设 $(B_i)_{i \in I}$ 是互不相交、且都不是贫集的博雷尔集。选取开集 $O_i$，使得 $B_i \mathbin{\triangle} O_i$ 是贫集。那么 $O_i \ne \emptyset$。对 $i \ne j$，开集 $O_i \cap O_j$ 是贫集，因为 $B_i \cap B_j = \emptyset$。由贝尔纲定理（@thm:baire-category），它是空集。每个 $O_i$ 都包含一个基本集 $[s]$，而这样的基本集只有可数多个。所以 $I$ 是可数的。最后一点成立，因为每个博雷尔集都有贝尔性质。

*零集。* 性质 1 是定义的一部分。设 $(B_i)_{i \in I}$ 是互不相交、且测度为正的博雷尔集。对每个 $n \ge 1$，其中至多有 $n$ 个的测度至少为 $1/n$，因为总和至多为 $1$。所以 $I$ 是可数的。
:::

::: lemma lem:dsdt-envelope (包络)
设$\mathcal{I}$是$X$上的σ-理想，且具有性质1和2。对每个集合$A \subseteq X$，都存在一个博雷尔集$\hat{A} \supseteq A$，使得对每个博雷尔集$B \supseteq A$，都有$\hat{A} \setminus B \in \mathcal{I}$。
:::

::: proof
由佐恩引理可知，存在一个最大的博雷尔集族，其中任意两个集合不相交，这些集合都不属于$\mathcal{I}$，且都不与$A$相交。由性质2可知，该族是可数的。令$\hat{A}$为该族所有集合的并的补集。这是一个包含$A$的博雷尔集。令$B \supseteq A$为一个博雷尔集。集合$\hat{A} \setminus B$是博雷尔集，不与$A$相交，且与该族中的每一个集合都不相交。若它不属于$\mathcal{I}$，我们便可将其加入该族。
:::

::: theorem thm:dsdt-baire-property (解析集是正则的)
设$\mathcal{I}$是$\mathcal{N}$或$\mathcal{C}$上的σ-理想，且具有性质1和2。则每个解析集都是$\mathcal{I}$-可测的。特别地，每个解析集和每个余解析的实数集都具有贝尔性质，每个解析集和每个余解析的$\mathcal{C}$子集都是可测的。
:::

::: proof
设$A$是解析集，其树$T$如@lem:dsdt-tree-form所述。对$t \in \omega^{<\omega}$，令
$$ A_t = \{x : (x, y) \in [T] \text{ for some } y \supseteq t\} , \qquad C_t = \{x : (x \restriction \operatorname{len}(t), t) \in T\} . $$ {#eq:dsdt-pieces}
则$A_\emptyset = A$，且$A_t \subseteq C_t$。集合$C_t$既是开集又是闭集，因为只有$x$的有限多项起作用。设$B_t = \hat{A_t} \cap C_t$，其中包络取自@lem:dsdt-envelope。因此$B_t$是博雷尔集，且$A_t \subseteq B_t \subseteq C_t$。

*误差。* 我们有$A_t = \bigcup_n A_{t^\frown n} \subseteq \bigcup_n B_{t^\frown n}$，且最后的集合是博雷尔集。因此由包络的性质，该集合
$$ N_t = B_t \setminus \bigcup_{n \in \omega} B_{t^\frown n} $$ {#eq:dsdt-errors}
在$\mathcal{I}$中。只有可数多个$t$，所以$N = \bigcup_t N_t$在$\mathcal{I}$中。

*没有其他误差。* 我们断言$B_\emptyset \setminus N \subseteq A$。设$x \in B_\emptyset \setminus N$。由$x \notin N_\emptyset$，存在一个$y_0$，满足$x \in B_{(y_0)}$。由$x \notin N_{(y_0)}$，存在一个$y_1$，满足$x \in B_{(y_0, y_1)}$，如此继续。由此得到$y \in \mathcal{N}$，使得对所有$n$都有$x \in B_{y \restriction n} \subseteq C_{y \restriction n}$。因此，对所有$n$都有$(x \restriction n, y \restriction n) \in T$，且$x \in A$。

所以$B_\emptyset \setminus N \subseteq A \subseteq B_\emptyset$，且$A$与博雷尔集$B_\emptyset$相差一个属于$\mathcal{I}$的集合。
:::

我们沿着树走，在每个节点处忽略一个小误差，而节点只有可数多个。之所以需要包络，是因为我们起初并不知道这些部分$A_t$是可测的。

::: example ex:dsdt-flips (小集合的检验方法)
若$x \in A$总能推出$x' \in A$，只要$x'$与$x$至多在有限多个位置上不同，就称集合$A \subseteq \mathcal{C}$*在有限变化下不变*。具有无穷多个1的序列组成的集合$P$就是一个例子。

设这样的$A$具有贝尔性质。则$A$是稀疏集，或其补集是。若$A$不是稀疏集，则存在开集$O \ne \emptyset$，使得$A \mathbin{\triangle} O$是稀疏集。所以存在某个$s$，使得集合$[s] \setminus A$是稀疏集。对于每个与$s$长度相同的$t$，交换前几位把$[s]$映到$[t]$上，保持稀疏集不变，并把$[s] \setminus A$映到$[t] \setminus A$上。所以$\mathcal{C} \setminus A$是有限多个稀疏集的并。

所以，具有这种不变性的解析集没有中间情况。对测度也有类似的规律：$\mu(A)$是$0$或$1$。
:::

这能推广到多远？证明需要一棵树，它在$\omega$上。一个$\boldsymbol{\Sigma}^1_2$集也有类似的树，但它在不可数序数上（第11.5节），而$\aleph_1$个无穷小集的并未必是无穷小集。第11.6节表明，这并非证明的缺陷：如果ZFC一致，则ZFC无法证明下一层次的定理。

::: check chk:dsdt-regularity
1. 哪个开集$O$表明@ex:dsdt-infinitely-many的集合$P$具有贝尔性质？
2. 设$\mathcal{I}$为$\mathcal{C}$的可数子集族。性质1和性质2中哪一个不成立？
3. 设$\hat{A}$和$A^*$是$A$的两个包络。证明$\hat{A} \mathbin{\triangle} A^* \in \mathcal{I}$。
4. @thm:dsdt-baire-property 的证明中使用了 $T$ 是在 $\omega \times \omega$ 上的树，而不是在 $\omega \times \omega_1$ 上这一事实吗？
:::
