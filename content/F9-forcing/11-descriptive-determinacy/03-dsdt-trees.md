---
title: 析集的树
---

析集由一棵树给出。因此，关于该集合的问题就变成关于有限序列的问题。本节使用带可数选择的ZF。

## 点上的树

设$T$是$\omega \times \omega$上的树。对$x \in \mathcal{N}$，我们只保留符合$x$的第二坐标：

$$ T_x = \{t \in \omega^{<\omega} : (x \restriction \operatorname{len}(t), \, t) \in T\} . $$ {#eq:dsdt-section-tree}

这是一棵$\omega$上的树。一棵树如果没有分支，就称为*良基*的。这等价于说这棵树上的关系“$t$真扩展$s$”是良基的：无限的扩展链就是分支。

::: lemma lem:dsdt-tree-form (规范形式)
集合$A \subseteq \mathcal{N}$是$\Sigma^1_1(a)$当且仅当存在一棵$\omega \times \omega$上的树$T$，它可由$a$判定，满足
$$ x \in A \iff T_x \text{ has a branch} . $$ {#eq:dsdt-tree-form}
所以$A$是$\Pi^1_1(a)$当且仅当存在这样的树：$x \in A$当且仅当$T_x$是良基的。对于粗体类，对任意树也有同样的结论。
:::

::: proof
实数$y$是$T_x$的分支当且仅当$(x \restriction n, y \restriction n) \in T$对所有$n$成立，从而当且仅当$(x, y) \in [T]$。这正是@def:dsdt-lightface。
:::

::: example ex:dsdt-trees (两棵树)
*闭集。* 设$F \subseteq \mathcal{C}$为比特序列中不含两个连续1的序列所成的集合。只要看有限个比特，就能判断一个序列不在$F$中，所以$F$是闭集。它的树由不含块$1, 1$的有限序列组成。在第$0$到$4$层，它有$1, 2, 3, 5, 8$个节点。这些是斐波那契数：以$0$结尾的节点有两个子节点，以$1$结尾的节点有一个子节点。

*无穷多个1。* 集合$P$中的@ex:dsdt-infinitely-many不是闭集。我们需要见证。设$y$为1出现的位置的列表：对所有$i$，$y_0 < y_1 < \dots$且$x(y_i) = 1$。树$T$包含长度至少为$n$的节点对$(s, t)$，当且仅当$t_0 < t_1 < \dots < t_{n - 1}$成立，且对每个满足$t_i < n$的$i$，$s(t_i) = 1$成立。如果$x$有无穷多个1，那么$T_x$有分支。如果$x$在位置$m$之后没有1，那么$T_x$没有分支$y$，因为$y_{m + 1} > m$是一个假的断言。但$T_x$是无限的。它包含对每个$n$的$(n, n + 1, \dots, 2n - 1)$，因为这些断言在长度$n$时还没有被检查。所以$P$之外的点上的树可以有任意长的节点，却仍然是良基的。
:::

## 良基树与良序

良基树可以转成良序。对$s, t \in \omega^{<\omega}$，令$s <_{\mathrm{KB}} t$表示$s$真扩展$t$，或者$s$与$t$在某个位置$i < \operatorname{len}(s), \operatorname{len}(t)$不同且$s_i < t_i$在第一个这样的位置。这称为*克莱尼–布劳威尔序*。它是$\omega^{<\omega}$上的线性序，空序列是它的最大元。

::: lemma lem:dsdt-kb (克莱尼与布劳威尔)
一棵树$T$在$\omega$上是良基的，当且仅当$<_{\mathrm{KB}}$是$T$的一个良序。
:::

::: proof
如果$x$是分支，那么$x \restriction 0, x \restriction 1, \dots$是递减序列。反之，设$t^0 >_{\mathrm{KB}} t^1 >_{\mathrm{KB}} \dots$属于$T$。从$t^1$起，这些序列不为空，而且它们的首项不增。所以从某处起首项是常数，记为$x_0$。在此之后，至多有一个序列就是$(x_0)$本身。所以从某处起有第二项，它们不增，并且变为常数，记为$x_1$。就这样继续。对每个$n$，几乎所有的$t^i$都扩展$(x_0, \dots, x_{n - 1})$，所以这个序列属于$T$。因此$x$是$T$的分支。
:::

::: proposition prop:dsdt-wo (良序的编码)
对于$x \in \mathcal{N}$，让$m <_x n$表示$x(\langle m, n \rangle) = 1$。集合
$$ \mathrm{WO} = \{x \in \mathcal{N} : \ <_x \text{ is a well-order of } \omega\} $$ {#eq:dsdt-wo}
是$\Pi^1_1$。每个实数的余析集都是某个连续$f : \mathcal{N} \to \mathcal{N}$下的$f^{-1}(\mathrm{WO})$。所以$\mathrm{WO}$不是析集，也不是博雷尔集。
:::

::: proof
“$<_x$是$\omega$上的线性序”是算术的。如果还对每个$y \in \mathcal{N}$存在$n$使$y(n + 1) <_x y(n)$为假，它就是良序。由@prop:dsdt-closure，这等价于$\Pi^1_1$。

设$A$是余析的，其树$T$来自@lem:dsdt-tree-form。设$s_0, s_1, \dots$是$\omega^{<\omega}$的无重复列表。对$x \in \mathcal{N}$，我们给$\omega$排序：先排满足$s_m \in T_x$的数$m$，按$s_m$的顺序$<_{\mathrm{KB}}$排列。其后按通常顺序排其余所有数。设$f(x)$是这个序的编码。它是良序当且仅当$T_x$是良基的，即当且仅当$x \in A$。求$f(x)$的一个值只需$x$的有限多项，所以$f$是连续的。

如果$\mathrm{WO}$是析的，那么每个余析集都是析的。而由@thm:dsdt-analytic-not-borel所确定的$D$的补集不是析的。
:::

所以这个自然的集合和余析集能达到的一样复杂。

## 分离

两个不相交的析集之间有一个博雷尔集（@fig:dsdt-separation）。

::: theorem thm:dsdt-lusin-separation (卢津分离定理)
设$A$和$B$是互不相交的实数析集。那么存在一个博雷尔集$C$，满足$A \subseteq C$和$B \cap C = \emptyset$。
:::

::: proof
如果 $A' \subseteq C$ 且 $B' \cap C = \emptyset$，就说 $C$ *分离* $A'$ 与 $B'$。如 @lem:dsdt-tree-form 中那样，设 $S$ 和 $T$ 分别是 $A$ 和 $B$ 的树。对长度相同的 $(s, u) \in \omega^{<\omega} \times \omega^{<\omega}$，设 $A_{s, u}$ 是由满足以下条件的 $x \in [s]$ 组成的集合：存在 $S$ 的分支 $(x, y)$，使得 $u \subseteq y$。用 $T$ 以同样的方式定义 $B_{s, u}$。

*分块。* 假设 $A' = \bigcup_i A'_i$ 和 $B' = \bigcup_j B'_j$ 都是可数并，并且对每个 $i, j$，都有一个博雷尔集 $C_{i, j}$ 把 $A'_i$ 与 $B'_j$ 分开。那么 $\bigcup_i \bigcap_j C_{i, j}$ 把 $A'$ 与 $B'$ 分开。所以，如果不存在博雷尔集把 $A'$ 与 $B'$ 分开，那么也就不存在博雷尔集把某个 $A'_i$ 与某个 $B'_j$ 分开。

*两条分支。* 假设没有博雷尔集把 $A$ 与 $B$ 分开。我们有 $A = A_{\emptyset, \emptyset}$，并且 $A_{s, u}$ 是集合 $A_{s^\frown k, u^\frown m}$ 的并，其中 $k, m \in \omega$。对 $B$ 也成立同样的情况。因此我们逐步找到 $x, y, x', y' \in \mathcal{N}$，使得对每个 $n$，都没有博雷尔集把 $A_{x \restriction n, y \restriction n}$ 与 $B_{x' \restriction n, y' \restriction n}$ 分开。这些块都不是空集，因为否则 $\emptyset$ 或 $\mathcal{N}$ 就会把它们分开。非空块 $A_{s, u}$ 满足 $(s, u) \in S$。所以 $(x, y)$ 是 $S$ 的一条分支，并且 $x \in A$。同理，$x' \in B$。

*结尾。* 由 $A \cap B = \emptyset$，我们有 $x \ne x'$。设 $n$ 充分大，使得 $x \restriction n \ne x' \restriction n$。那么既开又闭的集合 $[x \restriction n]$ 把 $A_{x \restriction n, y \restriction n}$ 与 $B_{x' \restriction n, y' \restriction n}$ 分开。这就矛盾了。
:::

::: figure fig:dsdt-separation {fig=f9-dsdt-separation width=0.85}
博雷尔集 $C$（虚线）：$A$ 在里面，$B$ 在外面。如果没有这样的 $C$，两串小块就会收缩到不同的点 $x \ne x'$。但互不相交的基本集（点线）把小块分开。
:::

::: theorem thm:dsdt-suslin (苏斯林定理)
一个实数集是博雷尔集，当且仅当它既是解析集又是余解析集。
:::

::: proof
由 @prop:dsdt-closure 可知，博雷尔集都是 $\boldsymbol{\Delta}^1_1$ 的。设 $A$ 及其补集都是解析集。则有一个博雷尔集 $C$ 把它们分开，它包含 $A$，且不含补集中的任何点。所以 $C = A$。
:::

这就是**苏斯林定理**。用可数步从下方描述一个集合，等价于做两次见证搜索：一次回答“是”，一次回答“否”。可以和可计算集比较：一个数集是可计算的，当且仅当它和它的补集都能由程序列出。

## 完备集

如果集合 $P \subseteq \mathcal{N}$ 是闭的、非空的，并且没有孤立点，就称它是*完备的*。如果一个实数集可数，或者含有完备子集，就说它具有**完备集性质**。

设 $f : \mathcal{C} \to \mathcal{N}$ 连续且单射。空间 $\mathcal{C}$ 是紧致的（@thm:tych-cantor-cube）。所以 $f$ 是从 $\mathcal{C}$ 到一个闭集的同胚，并且这个闭集是完备集。反过来，每个完备集都含有这样的像，因为我们可以把每一块 $P \cap [s]$ 一次又一次地分成两个更小的块。所以含有完备子集的集合有 $2^{\aleph_0}$ 个元素。

::: theorem thm:dsdt-perfect-set (完备集定理)
每个不可数的解析实数集都含有完备子集。
:::

::: proof
设 $A$ 不可数，具有树 $T$，以及上一个证明中的块 $A_{s, u}$。如果 $A_{s, u}$ 不可数，就称节点 $(s, u) \in T$ 是*大*的。空节点是大节点。

*分裂。* 设 $(s, u)$ 很大。我们来证明，存在两个与它同长度的巨大节点 $(s', u')$ 和 $(s'', u'')$ 延长它，并且 $s' \ne s''$。节点只有可数多个。所以所有可数块 $A_{t, v}$ 的并 $N$ 是可数的。由于 $A_{s, u}$ 不可数，$A_{s, u} \setminus N$ 中有两个不同的点 $x, x'$。设 $(x, y)$ 和 $(x', y')$ 是 $T$ 的两条分支，满足 $u \subseteq y$ 和 $u \subseteq y'$。设 $n > \operatorname{len}(s)$ 充分大，使得 $x \restriction n \ne x' \restriction n$。节点 $(x \restriction n, y \restriction n)$ 很大，因为它的块含有 $x$ 和 $x \notin N$。对 $(x' \restriction n, y' \restriction n)$ 也一样。

*完备树*（@fig:dsdt-perfect）。对所有有限的位串 $e$，我们选取大节点 $p_e = (s_e, u_e)$。设 $p_\emptyset$ 为空节点。如果已有 $p_e$，就在所有节点对的一个固定列表中，取第一对把 $p_e$ 分成 $p_{e^\frown 0}$ 和 $p_{e^\frown 1}$ 的节点。对 $z \in \mathcal{C}$，节点 $p_{z \restriction n}$ 逐一延长彼此，它们的并是 $T$ 的一条分支 $(x, y)$。设 $f(z) = x$。所以 $f(z) \in A$。如果 $z$ 和 $z'$ 第一次在第 $n$ 位不同，那么 $s_{z \restriction (n + 1)}$ 和 $s_{z' \restriction (n + 1)}$ 是两个不同的位串，且长度相同，所以 $f(z) \ne f(z')$。$z$ 的前 $n$ 位至少确定了 $f(z)$ 的 $n$ 项，所以 $f$ 连续。因此 $f(\mathcal{C})$ 是 $A$ 的完备子集。
:::

::: figure fig:dsdt-perfect {fig=f9-dsdt-perfect width=0.85}
阴影中的完备树。每个大节点都分裂成两个第一坐标不同的大节点。细节点的块是可数的，证明从不进入这些块。
:::

所以，没有任何解析集是连续统假设的反例。

::: check chk:dsdt-trees
1. 画出闭集 $\{x \in \mathcal{C} : x_{n + 1} \ge x_n \text{ for all } n\}$ 到第 $3$ 层为止的树。第 $n$ 层有多少个节点？
2. 把序列 $(0)$、$(0, 5)$、$(1)$、$(0, 2, 7)$、$\emptyset$ 按 $<_{\mathrm{KB}}$ 排序。
3. 集合 $A$ 和 $B$ 都是余解析集，且互不相交。在 @thm:dsdt-lusin-separation 的证明中，哪一步对它们不成立？
4. 在@thm:dsdt-perfect-set的证明中，我们何时使用了可数个可数集的并仍然是可数的这一性质？
:::
