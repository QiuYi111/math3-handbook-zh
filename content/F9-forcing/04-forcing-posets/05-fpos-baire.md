---
title: 博雷尔范畴
---

巴尔列分类定理指出，在一个完备度量空间中，可数多个稠密开集的交集仍是稠密的。拉西奥瓦与西科斯基引理说明，一个滤子会与可数多个稠密集相交。对于一个偏序集而言，这两个定理是等价的。你可以首次阅读时略过这一节。

## 节点与支路

设$D$为$2^{<\omega}$中所有包含一个0后面紧接一个1的序列的集合。这是@fig:fpos-dense左侧的稠密集。哪些无限序列$x \in 2^\omega$会经过$D$中的节点？除了那些不存在0后面跟着1的序列外的所有序列。这些是$000\dots$、$1000\dots$、$11000\dots$等等，以及$1111\dots$。因此，稠密集的节点构成大量分支（@fig:fpos-baire），而避开它的分支仅有可数多个。

::: figure fig:fpos-baire {fig=f9-fpos-baire width=0.95}
树中一组密集的节点$2^{<\omega}$，以彩色表示，以及穿过这些节点的分支集合。在底部，这些分支是直线上的点，彩色的线段是第一个节点集合对应的集合$N_s$。所有节点的线段共同构成一个密集的开集。
:::

空间$2^\omega$是所有函数$x: \omega \to 2$的集合。它带有康托尔立方体的拓扑结构（@def:tych-cantor-cube）。对于$p \in \operatorname{Fn}(\omega, 2)$，令$N_p = \{x \in 2^\omega : p \subseteq x\}$。集合$N_p$构成该拓扑的一个基。若$q \le p$，则$N_q \subseteq N_p$。此外，$N_p \cap N_q \ne \emptyset$当且仅当$p$与$q$相容，且此时$N_p \cap N_q = N_{p \cup q}$。

## 词典

::: theorem thm:fpos-baire (稠密集合与稠密开集合)
设 $\mathbb{P} = \operatorname{Fn}(\omega, 2)$。对于 $D \subseteq \mathbb{P}$，设 $U_D = \bigcup_{p \in D} N_p$。对于 $U \subseteq 2^\omega$，设 $D_U = \{p \in \mathbb{P} : N_p \subseteq U\}$。对于 $x \in 2^\omega$，设 $G_x = \{p \in \mathbb{P} : p \subseteq x\}$。

1. 集合$U_D$是开集。它在$2^\omega$中稠密当且仅当$D$是预稠密的。特别地，对于每个稠密集$D$，$U_D$都是稠密且开的。
2. 设$U$为开集。则$U = U_{D_U}$，且$D_U$是条件的开集。$U$在$2^\omega$中稠密当且仅当$D_U$在$\mathbb{P}$中稠密。
3. $G_x$是一个满足所有集合$\{p : n \in \operatorname{dom}(p)\}$的滤子，且$G_x \cap D \ne \emptyset$当且仅当$x \in U_D$。
:::

::: proof
*第一部分。* $U_D$是开集的并集。它稠密当且仅当它与每个基本集$N_q$相交。这意味着对于每个$q$，存在一个$p \in D$，使得$N_p \cap N_q \ne \emptyset$成立，即$p$和$q$相容。因此它说明了$D$是预稠密的。

*第二部分.* 如果$q \le p$和$N_p \subseteq U$，则$N_q \subseteq U$。所以$D_U$是开集。开集是它所包含的基本集的并集，因此$U = U_{D_U}$。如果$D_U$是稠密的，则由第一部分可知$U$也是稠密的。现在设$U$是稠密的，且设$p \in \mathbb{P}$。开集$N_p \cap U$非空。因此它包含一个点$x$和一个基本集$N_q$，满足$x \in N_q$。条件$p$和$q$都是$x$的组成部分，因此$p \cup q$是一个条件。它扩展了$p$，并且$N_{p \cup q} \subseteq N_q \subseteq U$，所以$p \cup q \in D_U$。

*第三部分.* 过滤器的三个性质与第4.3节相同。条件$p$属于$G_x \cap D$当且仅当$p \in D$且$x \in N_p$。
:::

现在我们可以比较这两个定理。空间$2^\omega$具有完备度量：$d(x, y) = 2^{-n}$如果$n$是第一个满足$x(n) \ne y(n)$的位置。因此@thm:baire-category适用于它。设$U_0, U_1, \dots$为稠密开集，设$N_p$为基本集。由第2部分可知，集合$D_{U_n}$都是稠密的。我们将稠密集合$\{p : n \in \operatorname{dom}(p)\}$加入列表中。由@lem:fpos-rasiowa-sikorski可知，存在一个滤子$G$，满足$p \in G$，且与所有这些集合相交。于是$x = \bigcup G$是从$\omega$到$2$的一个函数，对每个$n$都有$x \in N_p$和$x \in U_n$。这证明了$2^\omega$上的巴拿赫分类定理。在另一个方向，第1部分将稠密集合$D_n$转化为稠密开集$U_{D_n}$。它们的交集中有一点$x \in N_p$，由此得到该引理所要求的滤子$G_x$。

对于可数模型，我们得到的不仅是一个通用滤子的存在。

::: corollary cor:fpos-generic-residual (大多数实数都是广义的)
设$M$是ZFC的一个可数传递模型。所有满足$G_x$在$\operatorname{Fn}(\omega, 2)$上关于$M$为泛集的$x \in 2^\omega$的集合，在$2^\omega$中构成一个余集。
:::

::: proof
由第 3 部分，这个集合是所有稠密 $D \in M$ 所对应的集合 $U_D$ 的交集。这类集合有可数多个，并且每一个都是稠密开集。所以这个交集是剩余的（@prop:baire-residual-dense-open）。
:::

“大多数”在这里指类别。在第4.1节中，我们看到一个典型的实数不像抛硬币的结果。从概率的角度看，几乎不存在典型的实数。事实上，设$p_0, p_1, \dots$为$M$中的条件列表，且设$k \in \omega$。在$M$中选择$q_n \le p_n$，使其至少包含$n + k + 1$个元素。集合$\{q_0, q_1, \dots\}$是稠密的，并且属于$M$，因此每个典型实数都位于某个$N_{q_n}$之中。一个抛硬币序列落入这些集合中的概率至多为$\sum_n 2^{-(n + k + 1)} = 2^{-k}$，对每个$k$而言。

## Cantor 定理与偏序集

其他分步构造也可以同样理解。稠密线性序中，任意两个元素之间都有第三个元素；若不存在第一个元素也不存在最后一个元素，则该序无端点。康托尔证明，如果两个这样的序是可数且非空的，则它们是同构的。在F3中，这表示为@exr:wo-embed-in-q。

顺序$\mathbb{Q}$和$\mathbb{Q} \setminus \{0\}$是一个例子。假设我们已将$1$送到$5$，并将$2$送到$6$。$3/2$可以去往哪里？任何介于5与6之间的数都是可能的。那么哪个数可以前往$-7$？任何小于1的数都是可能的。每一个有限的部分都可以被延伸。

::: theorem thm:fpos-back-and-forth (同构的有限部分)
设 $A$ 和 $B$ 为非空可数稠密线性序且无端点。设 $\mathbb{P}$ 为所有从 $p$ 到 $B$ 的有限函数的集合，这些函数的定义域为 $\operatorname{dom}(p) \subseteq A$，且满足 $a < a'$ 给出 $p(a) < p(a')$。该序为 $p \le q \iff p \supseteq q$。

1. 对每个$a \in A$，集合$D_a = \{p : a \in \operatorname{dom}(p)\}$都是稠密的。对每个$b \in B$，集合$E_b = \{p : b \in \operatorname{ran}(p)\}$都是稠密的。
2. 如果$\mathbb{P}$上的滤子$G$与每个$D_a$和每个$E_b$都相交，则$\bigcup G$是从$A$到$B$的同构。
3. 每一个$p \in \mathbb{P}$都对应一个同构$f: A \to B$，且具有$p \subseteq f$。
:::

::: proof
*第一部分。* 设 $p = \{(a_1, b_1), \dots, (a_n, b_n)\}$，其中 $a_1 < \dots < a_n$，于是 $b_1 < \dots < b_n$。设 $a \notin \operatorname{dom}(p)$。若 $a_i < a < a_{i + 1}$，就选取 $b$，满足 $b_i < b < b_{i + 1}$。若 $a < a_1$ 或 $a_n < a$，就选取 $b < b_1$ 或 $b > b_n$。若 $n = 0$，就任取一个 $b \in B$。这些元素都存在，因为 $B$ 是稠密的、没有端点，而且是【非空的】。于是 $p \cup \{(a, b)\} \in D_a$。把 $A$ 和 $B$ 互换，用同样的论证可知 $E_b$ 是稠密的。

*第二部分。* 设 $f = \bigcup G$。两对 $(a, b), (a', b') \in f$ 分别属于 $G$ 的两个元素，所以它们同属某个公共扩张 $r \in G$。因为 $r$ 是严格递增函数，由 $a = a'$ 可得 $b = b'$，由 $a < a'$ 可得 $b < b'$。所以 $f$ 是严格递增函数。它的定义域是 $A$，因为 $G$ 与每个 $D_a$ 相交；它的值域是 $B$，因为 $G$ 与每个 $E_b$ 相交。

*第三部分。* 集合 $D_a$ 和 $E_b$ 只有可数多个。由@lem:fpos-rasiowa-sikorski，一个满足$p \in G$的滤子$G$与它们全部相交。
:::

在F3的证明中，$A$和$B$的元素轮流出现。现在我们看到，步骤的顺序无关紧要。而且，只要新增的要求是稠密的，并且只有可数多个，就不必重新证明。习题@exr:fpos-two-colors做到了这一点。

“可数”不能省略。设$A = \mathbb{R}$，$B = \mathbb{R} \setminus \{0\}$。第一部分及其证明仍然成立，所以所有集合$D_a$和$E_b$都是稠密的。但没有滤子与它们全部相交。这样的滤子会给出一个同构；而在$\mathbb{R}$中，每个有上界的非空集合都有最小上界，在$\mathbb{R} \setminus \{0\}$中却不存在负数的最小上界。哪些偏序集允许可数多个以上的稠密集？这就是第9.2节讨论的问题。

::: pitfall
在这个偏序集$\mathbb{P}$上，关于$M$的通用滤子给出一个不属于$M$的同构，因为$\mathbb{P}$是无原子的。但$M$已经知道，如果$A$和$B$在$M$中可数，它们就是同构的。
:::

::: check chk:fpos-baire
1. 设 $D = \{p \in \operatorname{Fn}(\omega, 2) : p(k) = 1 \text{ for some } k\}$。$U_D$是什么？它是稠密的吗？
2. 设 $a \in 2^\omega$。哪个条件集合 $D$ 给出 $U_D = 2^\omega \setminus \{a\}$？
3. 是否存在将序$\mathbb{Q}$映射到自身的同构，使得 0 映射到 1，1 映射到 5，2 映射到 6？是否存在将 0 映射到 1，1 映射到 0 的同构？
:::
