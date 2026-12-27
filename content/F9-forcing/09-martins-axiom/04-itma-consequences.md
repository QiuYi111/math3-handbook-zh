---
title: 树、乘积与编码
---

还有三条公理的推论属于集合论本身。前两条排除了在$\mathbf{V} = \mathbf{L}$成立时存在的对象。第三条计算基数的幂。

## 没有苏林线

在第3.7节中，原则 ◊ 构造了一个Suslin树，因而得到一条Suslin线。这样的树本身是一个具有ccc的偏序集，至此为止。

::: theorem thm:itma-suslin (MA与Suslin假设)
如果$\mathrm{MA}(\aleph_1)$成立，则不存在Suslin线。因此Suslin假设成立。
:::

::: proof
假设存在一条Suslin线。由@thm:gchl-suslin-line可知存在一条Suslin树，由@lem:gchl-normal-tree可知存在一条正常的Suslin树$T$。将它倒过来：令$\mathbb{P}_T$为集合$T$，其中当且仅当$s \le t$在树中位于$s = t$或$s$的上方时，$t$的顺序成立。根是最大的条件。两个节点有共同的扩展当且仅当它们在树中可比较。在给定节点下方的节点构成一条链。因此，偏序集的反链就是树的反链，且$\mathbb{P}_T$具有ccc性质。

对$\alpha < \omega_1$，令$D_\alpha$为高度至少为$\alpha$的节点组成的集合。由于$T$是正规的，每个节点在每一更高层上都有一个位于其上方的节点（@def:gchl-normal-tree）。所以$D_\alpha$是稠密的。由$\mathrm{MA}(\aleph_1)$存在一个滤子$G$，它与所有这些$\aleph_1$集合相交。$G$中任意两个元素都相容，所以$G$是$T$中的一条链。它有任意大的可数高度的节点，因而是不可数的。但Suslin树没有不可数链。这就产生矛盾。
:::

## 许多相容条件

在具有ccc性质的偏序集中，不可数集含有两个相容的条件。在$\mathrm{MA}(\aleph_1)$下，它含有不可数多个两两相容的条件。我们想要一个滤子，它含有给定条件中的不可数多个。为此，我们必须从正确的地方开始：从某个始终与该族保持联系的条件的下方开始。

::: lemma lem:itma-often (一个始终相容的条件)
设$\mathbb{P}$具有ccc性质，设$(p_\alpha)_{\alpha < \omega_1}$是一族条件。则存在一个$\beta < \omega_1$，使得每个$q \le p_\beta$都对不可数多个$\alpha$与$p_\alpha$相容。
:::

::: proof
假设不存在这样的$\beta$。那么对每个$\beta < \omega_1$，都存在一个$q_\beta \le p_\beta$，它只对可数个$\alpha$与$p_\alpha$相容。因此存在一个$h(\beta) < \omega_1$，使得
$$ q_\beta \perp p_\alpha \quad \text{for all } \alpha \ge h(\beta) . $$ {#eq:itma-lost}
通过递归选取$\beta_\xi$作为$\xi < \omega_1$：令$\beta_\xi$是对每个$\eta < \xi$都不小于$h(\beta_\eta)$的最小序数。这是一个可数序数。令$\eta < \xi$。由@eq:itma-lost知，$q_{\beta_\eta}$与$p_{\beta_\xi}$不相容，因而也与更强的条件$q_{\beta_\xi}$不相容。所以当$\xi < \omega_1$时，条件$q_{\beta_\xi}$两两不相容。它们也两两不同，因为一个条件与自身相容。于是它们构成一个不可数反链。这与ccc矛盾。
:::

::: lemma lem:itma-knaster (有不可数多个相容条件)
假设$\mathrm{MA}(\aleph_1)$。设$\mathbb{P}$具有ccc性质，设$(p_\alpha)_{\alpha < \omega_1}$是一族条件。则存在$\mathbb{P}$上的滤子$G$，以及不可数集$K \subseteq \omega_1$，使得对所有$\alpha \in K$都有$p_\alpha \in G$。特别地，当$\alpha \in K$时，$p_\alpha$两两相容。
:::

::: proof
取$\beta$如@lem:itma-often中，令$\mathbb{Q} = \{q \in \mathbb{P} : q \le p_\beta\}$，其最大条件为$p_\beta$。$\mathbb{Q}$中两个元素的公共扩张属于$\mathbb{Q}$。所以$\mathbb{Q}$具有ccc性质。对$\gamma < \omega_1$，令
$$ D_\gamma = \{q \in \mathbb{Q} : q \le p_\alpha \text{ for some } \alpha \ge \gamma\} . $$
每个$q \in \mathbb{Q}$都对某个$\alpha \ge \gamma$与$p_\alpha$相容，并且其公共扩张属于$D_\gamma$。所以$D_\gamma$在$\mathbb{Q}$中稠密。由$\mathrm{MA}(\aleph_1)$存在$\mathbb{Q}$上的滤子$H$，它与每个$D_\gamma$相交。令$G$为$\mathbb{P}$中位于$H$某个元素上方的所有条件组成的集合。它是$\mathbb{P}$上的滤子。集合$K = \{\alpha : p_\alpha \in G\}$对每个$\gamma < \omega_1$都含有一个序数$\alpha \ge \gamma$，所以它是不可数的。
:::

这兑现了第7.6节的一个承诺：在$\mathrm{MA}(\aleph_1)$下，每个具有ccc性质的偏序集都具有Knaster性质（@def:pcar-knaster）。所以两个这样的偏序集的乘积是安全的。

::: theorem thm:itma-product (MA与乘积)
假设 $\mathrm{MA}(\aleph_1)$。若 $\mathbb{P}$ 和 $\mathbb{Q}$ 具有 ccc，则 $\mathbb{P} \times \mathbb{Q}$ 具有 ccc。
:::

::: proof
设$(p_\alpha, q_\alpha)$（$\alpha < \omega_1$）为乘积中的条件。我们证明其中两个相容。由@lem:itma-knaster存在不可数集$K \subseteq \omega_1$，使得当$\alpha \in K$时，$p_\alpha$两两相容。由于$\mathbb{Q}$具有ccc性质，存在$\alpha \ne \beta$属于$K$，使得$q_\alpha$与$q_\beta$相容。（若$q_\alpha = q_\beta$，这也成立。）所以$(p_\alpha, q_\alpha)$与$(p_\beta, q_\beta)$相容。
:::

没有MA时，这可以不成立。如果$T$是一棵正规Suslin树，那么$\mathbb{P}_T \times \mathbb{P}_T$不具有ccc（@prop:pcar-suslin-square）。所以该定理给出了@thm:itma-suslin的第二个证明。

## 几乎不相交的集合

大小为$\aleph_1$的集合有多少个子集？共有$2^{\aleph_1}$个，这至少是$2^{\aleph_0}$。我们证明在$\mathrm{MA}(\aleph_1)$下这两个数相等。为此，我们用$\omega$的*一个*子集来编码$\omega_1$的每个子集。这种编码用一族几乎不相交的自然数无限集。

::: definition def:itma-almost-disjoint (几乎不相交族)
设$C$是可数集。$C$上的**几乎不相交族**是$C$的无限子集组成的集合$\mathcal{A}$，使得对$\mathcal{A}$中所有$A \ne B$，都有$A \cap B$是有限的。
:::

可数集的两两*不相交*的非空子集族是可数的。几乎不相交族可以大得多。

::: lemma lem:itma-branches (二叉树的分支)
在$\omega$上存在一个大小为$2^{\aleph_0}$的几乎不相交族。
:::

::: proof
设$C = 2^{<\omega}$为所有由0和1组成的有限序列组成的集合。对$x \in 2^\omega$，令
$$ A_x = \{x \restriction n : n \in \omega\} , $$
由$x$生成的、在二叉树中走过的分支。它是无限的。设$x \ne y$，令$k$为第一个满足$x(k) \ne y(k)$的位置。那么$x \restriction n = y \restriction n$当且仅当$n \le k$。所以$A_x \cap A_y$恰好有$k + 1$个元素。集合$C$是可数的，一个从$C$到$\omega$的双射把这个族映到$\omega$上。
:::

@fig:itma-almost-disjoint展示了这个族中的两个成员。

::: figure fig:itma-almost-disjoint {fig=f9-itma-almost-disjoint width=0.9}
二叉树的两个分支。它们共有三个节点$\emptyset$、$0$和$01$。在两个序列首次不同的位置之后，它们不再有共同节点。
:::

现在设$\mathcal{A}$是定义在$C$上的几乎不交族，且设$X \subseteq C$。集合$X$将该族分为两部分：那些与$X$相交于有限集的成员，以及其余成员。因此$X$是子集的一个编码。
$$ \mathcal{A}_X = \{A \in \mathcal{A} : A \cap X \text{ is finite}\} $$ {#eq:itma-code}
的$\mathcal{A}$。

::: example ex:itma-ones (手工编码)
设 $\mathcal{A}$ 为所有分支 $A_x$ 的集合，设 $X$ 为末项为 $1$ 的有限序列的集合。节点 $x \restriction (n + 1)$ 属于 $X$ 当且仅当 $x(n) = 1$。因此，$A_x \cap X$ 是有限的当且仅当 $x$ 中仅有限多个 1。集合 $X$ 编码一个可数的分支集合，其中包含 $2^{\aleph_0}$ 个分支。在 @fig:itma-coding 中，最左的分支在任何位置都不与 $X$ 相交，而最右的分支从第二个节点开始属于 $X$。
:::

::: figure fig:itma-coding {fig=f9-itma-coding width=0.95}
节点集合$X$以$1$结束，绘为实心方块。$000\dots$的分支不与$X$相交，而$1000\dots$的分支与之相交一次。$0101\dots$和$111\dots$的分支与$X$无限次相交。
:::

哪些$\mathcal{A}$的子集有码？如果$\mathcal{A}$有$2^{\aleph_0}$个成员，则并非所有情况：只有$2^{\aleph_0}$个$X$集合，而$\mathcal{A}$的子集更多。对于较小的家族，MA为每个子集提供一个码。

::: theorem thm:itma-almost-disjoint (几乎不相交的编码)
假设$\mathrm{MA}(\kappa)$对无穷基数$\kappa$成立。

1. 设$\mathcal{A}$是关于$\omega$的几乎不相交族，且满足$|\mathcal{A}| \le \kappa$，令$\mathcal{B} \subseteq \mathcal{A}$。则存在一个集合$X \subseteq \omega$，使得对每个$A \in \mathcal{B}$，$X \cap A$是有限集，而对每个$A \in \mathcal{A} \setminus \mathcal{B}$，$X \cap A$是无限集。
2. $2^\kappa = 2^{\aleph_0}$.
:::

::: proof
*第一部分.* 一个条件是一对 $(s, F)$，其中 $s$是$\omega$的一个有限子集，$F$是$\mathcal{B}$的一个有限子集。集合$s$是集合$X$的一部分。集合$F$是一个承诺：$X$中的任何新元素都不会出现在$F$的任何一个成员中。因此，设$(s', F') \le (s, F)$若
$$ s \subseteq s', \qquad F \subseteq F', \qquad (s' \setminus s) \cap B = \emptyset \text{ for each } B \in F . $$
这是一个自反且传递的关系，且$(\emptyset, \emptyset)$是最大的条件。

*ccc* 条件 $(s, F \cup F')$ 包含 $(s, F)$ 和 $(s, F')$。有限集 $s$ 的个数是可数的。因此，这个偏序集具有 ccc。

*稠密集合。* 对于$B \in \mathcal{B}$，设$D_B$为满足条件$(s, F)$的集合，且$B \in F$成立。它是稠密的，因为$(s, F \cup \{B\}) \le (s, F)$。对于$A \in \mathcal{A} \setminus \mathcal{B}$和$n \in \omega$，设$E_{A, n}$为满足条件$(s, F)$的集合，其中$s \cap A$至少有一个元素大于$n$。它也是稠密的。给定$(s, F)$，对每个有限个$B \in F$，集合$A \cap B$都是有限的，因为$A \ne B$。因此，无限集合$A$中存在一个元素$k > n$，它不在任何$B \in F$中，也不在$s$中。于是$(s \cup \{k\}, F) \le (s, F)$属于$E_{A, n}$。

*代码。* 这些是至多$\kappa$个密集集。设$G$是一个包含它们全部的滤子，设$X$为所有$s$与$(s, F) \in G$的并集。若$A \in \mathcal{A} \setminus \mathcal{B}$，则由于集合$E_{A, n}$，$X \cap A$是无限的。设$B \in \mathcal{B}$。存在一个$(s, F) \in G$，使得$B \in F$成立。我们断言$X \cap B \subseteq s$。设$k \in X \cap B$，不妨设$k \in s'$与$(s', F') \in G$。设$(s'', F'') \in G$是$(s, F)$与$(s', F')$的一个公共扩张。则$k \in s''$。由于$B \in F$，$s'' \setminus s$中的任意元素都不在$B$中。因此$k \in s$。

*第 2 部分。* 由@prop:itma-bounds，有$\kappa < 2^{\aleph_0}$。所以由@lem:itma-branches，存在$\omega$上的几乎不相交族$\mathcal{A}$，恰有$\kappa$个成员。由第 1 部分，@eq:itma-code的映射$X \mapsto \mathcal{A}_X$从$\mathcal{P}(\omega)$*到*$\mathcal{P}(\mathcal{A})$上是满射。所以$2^\kappa \le 2^{\aleph_0}$。另一个方向是$\aleph_0 \le \kappa$。
:::

::: corollary cor:itma-regular (在MA假设下，连续统的性质)
假设 $\mathrm{MA}$。则对每个无穷基数 $\kappa < 2^{\aleph_0}$，都有 $2^\kappa = 2^{\aleph_0}$，且 $2^{\aleph_0}$是正则基数。
:::

::: proof
第一部分是定理。设 $\kappa = \operatorname{cf}(2^{\aleph_0})$，且假设 $\kappa < 2^{\aleph_0}$。则 $2^\kappa = 2^{\aleph_0}$，所以 $\operatorname{cf}(2^\kappa) = \operatorname{cf}(2^{\aleph_0}) = \kappa$。但 $\operatorname{cf}(2^\kappa) > \kappa$由 @cor:cof-cof-power得来。这是一矛盾。
:::

所以MA排除了$2^{\aleph_0} = \aleph_{\omega_1}$这个值，而第6.5节的方法允许这个值。

::: pitfall
每个子集$\mathcal{B}$的$\mathcal{A}$对应一个偏序集，且每次使用MA得到一个码。我们从不要求一个滤子同时适用于所有$\mathcal{B}$。
:::

::: check chk:itma-consequences
1. 在@thm:itma-almost-disjoint的偏序集中，设$B_0 \in \mathcal{B}$为偶数的集合。$(\{1\}, \{B_0\})$与$(\{1, 4\}, \emptyset)$相容吗？若将第二个元素换成$(\{1, 3\}, \emptyset)$呢？
2. $A_x \cap A_y$有多少个元素，当$x = 0011000\dots$和$y = 0010111\dots$成立时？
3. @thm:itma-suslin 的证明中何时使用了 $T$ 是正规的这一条件？
4. 假设 $\mathrm{MA}(\aleph_1)$。$\operatorname{Fn}(\omega_1, \omega_1)$中每个$\aleph_1$类条件是否包含不可数多个两两相容的条件？
:::
