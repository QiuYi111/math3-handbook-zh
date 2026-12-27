---
title: 苏斯林直线
---

实数直线可由它的序来描述。它是稠密的，没有端点，是完备的，并且有可数稠密子集。按康托尔定理，这四条性质在同构意义下唯一确定它（@exr:gchl-dense-orders）。苏斯林在 1920 年问：最后一条性质能否换成更弱的条件，即*每个互不相交的开区间族都是可数的* [@suslin1920]？这样的序还是实数直线吗？

答案并非由ZFC决定。本节将关于直线的问题转化为关于树的问题，然后在$\mathbf{L}$中构造一棵树，给出“否”的答案。

线性序 $(K, <)$ 是*稠密的*，如果任意两点之间还有第三点。*开区间*是形如 $(a, b) = \{x : a < x < b\}$ 且满足 $a < b$ 的集合。集合 $D \subseteq K$ 在 $K$ 中*稠密*，如果它与每个非空开区间相交。有序是*可分的*，如果它有可数稠密子集。有序满足*可数链条件*（ccc），如果每个两两不相交的非空开区间族都是可数的。可分的序满足 ccc：该族中每个区间都含有可数稠密集中的一点，不同区间含不同的点。

::: definition def:gchl-suslin-line (苏斯林直线)
**苏斯林直线**是没有端点的稠密线性序，它满足 ccc 但不可分。**苏斯林假设**（SH）说：不存在苏斯林直线。
:::

我们不要求这个序是完备的，这并不影响什么。设 $K$ 是苏斯林直线，$\bar{K}$ 是它按切口得到的完备化。$\bar{K}$ 的每个非空开区间都含有 $K$ 的点，所以 $\bar{K}$ 也满足 ccc。如果 $\bar{K}$ 有可数稠密集 $\bar{D}$，我们可以在 $\bar{D}$ 的任意两点之间取 $K$ 的一点。这将得到 $K$ 的可数稠密集。所以 $\bar{K}$ 是完备的苏斯林直线。SH 成立，当且仅当苏斯林问题的答案是肯定的。

## 不可数高度的树

::: definition def:gchl-tree (树)
集合论中的**树**是一个偏序集 $(T, <_T)$，使得对每个 $x \in T$，集合 $\{y \in T : y <_T x\}$ 按 $<_T$ 是良序的。它的元素称为*节点*。

1. $x$ 的*高度*是 $\{y : y <_T x\}$ 的序型。*层* $T_\alpha$ 是高度为 $\alpha$ 的节点组成的集合。*树的高度*是最小的 $\alpha$，使 $T_\alpha = \emptyset$。我们用 $T \restriction \alpha$ 表示高度小于 $\alpha$ 的所有节点组成的集合。
2. *链*是任意两个节点都可比较的子集。*分支*是极大的链。如果一条分支与每个层 $T_\alpha$ 都相交，其中 $\alpha$ 小于 $T$ 的高度，就称它是*共尾的*。
3. 反链是一个集合，其中任意两个节点都不可比较。（两个节点可比较是指它们相等，或其中一个在另一个的下方。）
4. **阿隆斯扎因树**是高度为 $\omega_1$ 的树，它的层都是可数的，且没有不可数链。
5. **苏斯林树**是高度为 $\omega_1$ 的树，它没有不可数链，也没有不可数反链。
:::

@fig:gchl-tree 展示了这些词。树向上生长。

::: figure fig:gchl-tree {fig=f9-gchl-tree width=0.9}
树的一部分。层 $T_2$ 的节点排成一行。粗的路径是一段分支。三个标出的节点组成反链：其中没有一个在另一个之上。它们位于不同的层。
:::

在图中，树没有这样的序；而在本章中，“树”始终指定义中的树。每一层都是反链，因为可比较的节点高度不同。所以苏斯林树的层都是可数的，每个苏斯林树都是阿隆斯扎因树（@exr:gchl-suslin-is-aronszajn）。

对高度 $\omega$，这类树不存在。König 引理说：高度为 $\omega$、层有限的树有共尾分支（@exr:gchl-konig）。人们会期望，层可数、高度为 $\omega_1$ 时也是如此。但在 ZFC 中这是错的。

::: theorem thm:gchl-aronszajn (阿隆斯扎因)
存在阿隆斯扎因树。
:::

思路如下。节点是有理数的严格递增序列，节点 $t$ 在 $s$ 之上，当且仅当 $t$ 是 $s$ 的延伸。不可数链会给出长度为 $\omega_1$ 的递增有理数序列，而这样的序列不存在。我们必须确保各层仍是可数的，并且树不会在极限层停住。初读时，只看条件 (a) 到 (c)，跳过对极限步的验证。

::: proof
对函数 $s : \alpha \to \mathbb{Q}$，令 $\sup s$ 为它在 $\mathbb{R} \cup \{\infty\}$ 中的值的上确界，并令 $\sup \emptyset = -\infty$。我们对 $\alpha < \omega_1$ 递归构造集合 $T_\alpha$，满足以下条件。

- (a) $T_\alpha$ 是一族可数的严格递增函数 $s : \alpha \to \mathbb{Q}$。对 $\alpha > 0$，数 $\sup s$ 是有理数。
- (b) 若 $s \in T_\alpha$ 且 $\beta < \alpha$，则 $s \restriction \beta \in T_\beta$。
- (c) 若 $\beta < \alpha$，$s \in T_\beta$，且 $q > \sup s$ 是有理数，则存在 $t \in T_\alpha$，使 $s \subseteq t$ 且 $\sup t = q$。

*起始。* $T_0 = \{\emptyset\}$。

*后继步。* 令 $T_{\alpha + 1}$ 为所有形如 $s^\frown r$ 的函数组成的集合，其中 $s \in T_\alpha$，$r \in \mathbb{Q}$，$r > \sup s$。这里 $s^\frown r$ 是把新末值 $r$ 加到 $s$ 上得到的。条件 (a) 和 (b) 成立，且 $\sup s^\frown r = r$。对 (c)，设 $s \in T_\beta$ 和 $q > \sup s$。若 $\beta = \alpha$，取 $t = s^\frown q$。若 $\beta < \alpha$，取有理数 $q'$，使 $\sup s < q' < q$。由对 $\alpha$ 的 (c)，存在 $t' \in T_\alpha$，使 $s \subseteq t'$ 且 $\sup t' = q'$。取 $t = t'^\frown q$。

*极限步。* 设 $\alpha$ 是可数极限序数。对每个 $\beta < \alpha$，每个 $s \in T_\beta$ 和每个有理数 $q > \sup s$，我们构造一个函数 $t = t(s, q)$。取序数 $\beta = \alpha_0 < \alpha_1 < \alpha_2 < \dots$，使上确界为 $\alpha$；取有理数 $\sup s < q_1 < q_2 < \dots$，使上确界为 $q$。令 $s_0 = s$。若 $s_n \in T_{\alpha_n}$ 已知且 $\sup s_n < q_{n+1}$，则由 (c) 存在 $s_{n+1} \in T_{\alpha_{n+1}}$，使 $s_n \subseteq s_{n+1}$ 且 $\sup s_{n+1} = q_{n+1}$。令 $t = \bigcup_n s_n$。这是从 $\alpha$ 到 $\mathbb{Q}$ 的严格递增函数，且 $\sup t = q$。令 $T_\alpha$ 为所有这些 $t(s, q)$ 的集合。对 $(s, q)$ 只有可数多个，所以 $T_\alpha$ 是可数的。条件 (c) 由构成自然成立。对 (b)，设 $\gamma < \alpha$。则对某个 $n$ 有 $\gamma < \alpha_n$，且 $t \restriction \gamma = s_n \restriction \gamma \in T_\gamma$。

*这棵树。* 令 $T = \bigcup_{\alpha < \omega_1} T_\alpha$，序关系取“$s \subset t$”。由 (b)，$t \in T_\alpha$ 下方的节点是函数 $t \restriction \beta$，满足 $\beta < \alpha$。所以 $t$ 的高度为 $\alpha$，且 $T_\alpha$ 是高度为 $\alpha$ 的层。由 (c)，没有一层是空的。所以 $T$ 是高度为 $\omega_1$、层都可数的树。

*没有不可数链。* 设 $B$ 是不可数链。各层都可数，每层至多含 $B$ 的一个元素。所以 $B$ 中含定义域在 $\omega_1$ 中无界的函数，且 $\bigcup B$ 是从 $\omega_1$ 到 $\mathbb{Q}$ 的严格递增函数。它是单射，而 $\mathbb{Q}$ 是可数的。矛盾。
:::

在极限层，构造必须扔掉大多数分支。穿过 $T \restriction \omega$ 的分支有 $2^{\aleph_0}$ 条，但只有可数多条能在顶上得到一个节点。所以树可以失掉不可数链，同时仍不断生长。

::: example ex:gchl-aronszajn-levels (开头几层)
这棵树的前四个层级是：

| 层 | 节点 | 其中一个 |
| --- | --- | --- |
| $T_0$ | 空序列 | $\emptyset$ |
| $T_1$ | 所有满足 $r_0 \in \mathbb{Q}$ 的 $(r_0)$ | $(0)$ |
| $T_2$ | 所有满足 $r_0 < r_1$ 的 $(r_0, r_1)$ | $(0, \tfrac{1}{2})$ |
| $T_3$ | 所有 $(r_0, r_1, r_2)$ 与 $r_0 < r_1 < r_2$ | $(0, \tfrac{1}{2}, \tfrac{2}{3})$ |

在有限层级中，所有递增序列都存在。层级$T_\omega$是首次做出选择的地方。对于$s = (0)$和$q = 1$，取$\alpha_n = n + 1$和$q_n = n/(n+1)$。我们可以选择
$$ t = \left(0, \tfrac{1}{2}, \tfrac{2}{3}, \tfrac{3}{4}, \dots\right), \qquad \sup t = 1 . $$
这是层级$\omega$的一个节点。下一层包含每个有理数$r > 1$对应的$t^\frown r$。由$\sum 1/n!$的部分和构成的序列$(1, 1 + \tfrac{1}{2}, 1 + \tfrac{1}{2} + \tfrac{1}{6}, \dots)$也构成一条贯穿所有有限层级的分支。其上确界$e - 1$不是有理数，因此这条分支上方没有节点。
:::

这棵树有一个不可数反链（@exr:gchl-special和@exr:gchl-union-antichains）。因此它不是Suslin树。要避免不可数反链，我们需要精细得多的构造。

## 从直线到树形结构，再返回

::: theorem thm:gchl-suslin-line (直线与树)
存在Suslin线当且仅当存在Suslin树。
:::

证明分为三部分。从一条线得到一个区间树。然后我们证明，任何Suslin树都可以替换为一棵形状规整的树。最后，规整树的各条分支构成一条线。第一部分很短，初读时可以在此停下。@fig:gchl-line-tree展示了第一部分和最后一部分。

::: figure fig:gchl-line-tree {fig=f9-gchl-line-tree width=0.95}
左：一条线上的区间构成一棵树。后来的区间不包含先前区间的端点，因此两个区间要么嵌套，要么不相交。右：一棵树的分支构成一条线。两个分支$b$和$b'$在节点$x$上方分叉，而$x$的两个后继的顺序决定哪条分支在左侧。
:::

::: proof
第一部分：从一条线到一棵树。设$K$为一条Suslin线。按序数$\alpha < \omega_1$递归，选取闭区间$I_\alpha = [a_\alpha, b_\alpha]$，满足$a_\alpha < b_\alpha$。假设对$\gamma < \alpha$，已选取$I_\gamma$。集合$E_\alpha = \{a_\gamma, b_\gamma : \gamma < \alpha\}$是可数的。由于$K$不可分，$E_\alpha$不稠密。因此存在一个非空开区间，其中不含$E_\alpha$的任何点。由于$K$稠密，我们可以在这个区间中选取$a_\alpha < b_\alpha$。于是$I_\alpha$不含任何先前区间的端点。

设$\gamma < \alpha$。则$a_\gamma$和$b_\gamma$都不在$I_\alpha$中。于是$I_\alpha$位于$I_\gamma$的一侧，或满足$a_\gamma < a_\alpha < b_\alpha < b_\gamma$。换句话说：*较晚的区间与较早的区间不相交，或者包含在较早区间的内部。* 设$T = \{I_\alpha : \alpha < \omega_1\}$，若$J \subset I$，则令$I <_T J$。

$T$是一棵树。若$I_\gamma <_T I_\alpha$，则$\gamma < \alpha$，因为较晚的区间不包含较早的区间。位于$I_\alpha$下方的两个区间都包含$I_\alpha$中的点，因此它们可比较。位于$I_\alpha$下方的节点构成一条链，其顺序与下标顺序一致，因此是良序的。

*没有不可数反链。* 两个不可比较的区间不相交。它们的内部是互不相交的非空开区间。因此由ccc可知，每个反链都是可数的。

*没有不可数链。* 假设存在不可数链。它是良序的，因此有一个长度为$\xi < \omega_1$的初始段$J_0 \supset J_1 \supset \dots \supset J_\xi \supset \dots$。设$c_\xi$为$J_\xi$的左端点。则$c_\xi < c_{\xi + 1}$，因为$J_{\xi + 1}$在$J_\xi$的内部。开区间$(c_\xi, c_{\xi+1})$非空且两两不相交，共有$\aleph_1$个。这与ccc矛盾。

*高度。* 高度为$\omega_1$的节点下方会有一条不可数链，因此高度至多为$\omega_1$。各层都是反链，所以可数，而$T$不可数。因此高度是$\omega_1$。
:::

回程时我们需要一棵形状良好的树。

::: definition def:gchl-normal-tree (正规树)
高度为$\omega_1$的树$T$称为*正规*的，如果

1. 它恰好有一个高度为$0$的节点，即*根节点*，其层级是可数的；
2. 每个节点都有无穷多个直接后继。
3. 每个节点在每个更高的层级$T_\alpha$上方都有一个节点，$\alpha < \omega_1$；
4. 若$x$和$y$具有相同的极限高度，且它们下方的节点相同，则$x = y$。
:::

::: lemma lem:gchl-normal-tree (Suslin树可以是正规的)
若存在Suslin树，则存在正规的Suslin树。
:::

::: proof
设$T$为Suslin树。它的各层都是可数的。

*第1步：去掉不再生长的部分。* 设$T'$是由这样的节点$x \in T$组成的集合：$x$上方有不可数多个节点。若$x \in T'$且$y <_T x$，则$y \in T'$。因此$T'$与$T$的高度相同。设$x \in T'$，并设$\alpha < \omega_1$大于$x$的高度。集合$T \restriction (\alpha + 1)$是可数的。因此$x$上方有不可数个节点的高度大于$\alpha$。其中每个节点都位于$z \in T_\alpha$（满足$x <_T z$的节点）中的某一个上方，而这些节点只有可数多个。因此，这些$z$中有一个上方有不可数多个节点。我们已在层级$\alpha$上找到$z \in T'$，位于$x$上方。同样，$T_0$包含一个节点$x_0 \in T'$，因为$T$不可数。设$T^1 = \{x \in T' : x_0 \le_T x\}$。这棵树满足条件1和3。它是$T$的一部分，因此没有不可数链和不可数反链。

*第2步：保留一些层。* 设$x \in T^1$。在$T^1$中，$x$上方的节点不构成链，因为这样的链将是不可数的。因此在$x$上方有两个不可比较的节点$y_0$和$z_0$。同样，在$y_0$上方有不可比较的节点$y_1$和$z_1$，接着在$y_1$上方有$y_2$和$z_2$，依此类推。节点$z_0, z_1, z_2, \dots$两两不可比较。设$\alpha$为大于它们所有高度的一个可数序数。每个$z_n$在层级$\alpha$上都有一个位于其上方的节点，而且这些节点互不相同。因此在层级$\alpha$上，$x$上方有无穷多个节点，并且在$\alpha$之后的每一层上也是如此。由于$T^1 \restriction (\xi + 1)$是可数的，存在一个序数$g(\xi) > \xi$，对所有高度不超过$\xi$的节点$x$都适用。设
$$ c_0 = 0, \qquad c_{\xi + 1} = g(c_\xi), \qquad c_\lambda = \sup_{\xi < \lambda} c_\xi \ \text{ for limits } \lambda < \omega_1 . $$
设$T^2$为$T^1$中高度属于$c_\xi$的节点组成的集合。在$T^2$中，这样的节点高度为$\xi$。现在条件1、2和3都成立，且$T^2$仍是$T$的一部分。

*第3步：极限。* 对极限序数$\lambda$和高度为$\lambda$的节点$x \in T^2$，设$b_x$为$x$下方的节点组成的集合。我们去掉所有极限高度的节点，对每个集合$b_x$，用一个新节点$n(b_x)$替代所有满足$b_{x'} = b_x$的$x'$。新节点位于仍保留的$b_x$中的节点上方，并位于所有满足$b_{x'} = b_x$的某个$x'$上方（那些原本位于该节点之上的节点）之下。两个新节点的顺序由传递性确定。设$T^3$为新树。$T^2$中高度不是极限序数的节点在$T^3$中高度不变。因此条件1、3和4成立。条件2对$n(b_x)$成立，因为$x$的直接后继也是$n(b_x)$的直接后继。

*$T^3$是Suslin树。* 它的高度是$\omega_1$。设$A$是$T^3$中的反链。把$A$中的每个新节点替换为它的一个直接后继。结果仍是同样大小的反链，并且是$T^2$的子集。因此$A$可数。设$B$是$T^3$中的不可数链。位于$B$中节点下方的所有节点也构成一条链，并且在每个后继高度上都包含一个节点。因此它给出$T^2$中的一条不可数链。这是不可能的。
:::

下一个证明是@thm:gchl-suslin-line证明的最后一部分。

::: proof
*最后一部分：从一棵树到一条线。* 由@lem:gchl-normal-tree可知，我们可以从一棵正规树开始。设$T$为正规Suslin树。对每个节点$x$，选择一个与$\mathbb{Q}$同构的序$<_x$给它的直接后继集合排序。这个集合是可数无限的，因此这是可以做到的。设$K$为$T$的所有分支组成的集合。每条分支都是可数的，并且没有最后一个节点，因为每个节点都有后继。

*序。* 设$b \ne b'$为分支。分支是极大链，因此两条分支互不包含。于是存在一个最小的序数高度，使它们在该高度的节点不同。它不可能是$0$，因为只有一个根。它也不可能是极限序数，因为根据条件4，下方的节点决定该节点。因此它是$\zeta + 1$，其中$\zeta$为某序数，并且$b$与$b'$在高度$\zeta$上有相同的节点$x$。设$y \in b$和$y' \in b'$为接下来的节点。若$y <_x y'$，则令$b < b'$。这是字典序，因此是$K$上的线性序。

*稠密，没有端点。* 设$b < b'$，其中$x$、$y$、$y'$如上。存在$x$的一个直接后继$z$，满足$y <_x z <_x y'$。集合$\{x' : x' \le_T z\}$是一条链，由Zorn引理，它包含在一条分支中。对每个节点$z$，设$K_z$为经过$z$的分支组成的集合。我们已经证明
$$ \emptyset \ne K_z \subseteq (b, b') . $$ {#eq:gchl-cone}
因此$K$稠密。同样，若根节点的一个后继位于$b$中那个后继的左侧，它就给出一条小于$b$的分支；若位于右侧，则给出一条更大的分支。

*ccc。* 考虑一族两两不相交的非空开区间。由@eq:gchl-cone，对其中每个区间，我们都能找到节点$z$，使得$K_z$是该区间的非空子集。若其中两个节点可比较，则两个集合$K_z$中一个会包含另一个，从而对应的区间不相交。因此这些节点构成一个反链，该族是可数的。

*不可分离。* 设$D \subseteq K$可数。$D$中的每条分支都可数，因此存在$\alpha < \omega_1$，使得$D$中任何分支在高度$\alpha$处都没有节点。设$x$是高度为$\alpha$的节点，则$K_x \cap D = \emptyset$。取$x$的两个直接后继$y <_x y'$，以及分支$b \in K_y$和$b' \in K_{y'}$。从$b$到$b'$的分支经过$x$，所以$(b, b')$是$K_x$内的非空开区间，且不含$D$中的点。因此$D$不稠密，且$K$是一条Suslin线。
:::

## ◆给出了一棵Suslin树

我们用$\omega_1$步构建一棵树。它的各层必须可数，且每个反链必须永远可数。可能的反链有$2^{\aleph_1}$个。如果我们在极限步$\alpha$找到一个反链，并且它到那时为止是极大的，我们就能*封存*它。为此，我们选择第$\alpha$层的节点，使其中每个节点都在该反链的某个元素之上。这样，此后每个节点也都在某个元素之上，该反链就不能再添加元素了。原则$\Diamond$告诉我们每一步应封存哪个反链。图@fig:gchl-seal展示了一个这样的步骤。

::: figure fig:gchl-seal {fig=f9-gchl-seal width=0.95}
极限步$\alpha$。猜测$A_\alpha$是树$\alpha$中的极大反链（带环的节点）。对每个节点$x$，我们选一条经过$x$的分支，该分支含有一个带环的节点，并在它上面放一个新节点。此后所有节点都在第$\alpha$层之上，所以都在某个带环节点之上。
:::

::: lemma lem:gchl-chain-antichain (链给出反链)
设$T$是一棵高度为$\omega_1$的树，其中每个节点至少有两个直接后继。如果$T$没有不可数反链，那么它也没有不可数链。
:::

::: proof
设$B$是一条不可数链。如果我们把$B$中节点以下的所有节点都加进来，那么$B$仍是一条链。所以可以设$B$在每一层都有节点。对每个$x \in B$，令$z_x$为$x$的一个不在$B$中的直接后继。设$x <_T x'$∈$B$。如果$z_x$与$z_{x'}$可比较，则$z_x <_T z_{x'}$，因为$z_x$的高度更小。$z_{x'}$以下的节点是$x'$和$x'$以下的节点。因此$z_x \le_T x'$，进而$z_x \in B$。这不可能。所以$\{z_x : x \in B\}$是不可数反链。
:::

::: theorem thm:gchl-suslin-tree (詹森)
若$\Diamond$成立，则存在一个Suslin树。
:::

::: proof
设$(A_\alpha : \alpha < \omega_1)$是一个菱形序列。我们树的节点是可数序数。第$T_\alpha$层是集合$\{\omega \cdot \alpha + n : n \in \omega\}$。所以作为集合，$T \restriction \alpha = \omega \cdot \alpha$，我们需要定义序。我们逐层来做，并保持下面的条件。

- 如果$x \in T_\beta$且$\beta < \alpha$，那么在$x$上方、第$T_\alpha$层上有一个节点。

*后继步。* 把无限集$T_{\alpha + 1}$分成无穷多个无限部分，每个节点$x \in T_\alpha$对应一部分。把$x$中那部分位于$x$之上的节点放在$x$以下所有节点的上方。条件（E）对$\alpha + 1$成立。

*极限步骤。* 设 $\alpha$ 为一个可数的极限序数。$T \restriction \alpha$ 上的顺序已知。我们称处于“封顶情形”当且仅当 $A_\alpha \subseteq T \restriction \alpha$ 且 $A_\alpha$ 是树 $T \restriction \alpha$ 中的一个极大反链。对每个 $x \in T \restriction \alpha$，我们选择一条$T \restriction \alpha$的共终分支 $b_x$，满足 $x \in b_x$，具体如下。在封顶情形下，存在 $a \in A_\alpha$ 与 $x$ 可比较，因为 $A_\alpha$ 是极大的。令 $y_0$ 为 $x$ 和 $a$ 中较大的一个。在其他情形下令 $y_0 = x$。选取序数 $\alpha_1 < \alpha_2 < \dots$，其上确界为 $\alpha$，且所有这些序数均大于 $y_0$ 的高度。由 (E) 知，存在节点 $y_0 <_T y_1 <_T y_2 <_T \dots$ 满足 $y_n \in T_{\alpha_n}$ 对于 $n \ge 1$。令 $b_x$ 为所有节点 $z \le_T y_n$ 的集合，其中对应某个 $n$。这是一个在 $\alpha$ 以下各层均有交集的链。

集合$T \restriction \alpha = \omega \cdot \alpha$是可数的。把它列出为不重复的序列$x_0, x_1, x_2, \dots$，并把节点$\omega \cdot \alpha + n$放在$b_{x_n}$的所有节点之上。这样对$\alpha$得到（E）。

*封存步骤之后。* 在封存情形中，$T_\alpha$的每个节点都在$A_\alpha$的某个元素之上。高度大于$\alpha$的每个节点都在$T_\alpha$的某个节点之上。所以，无论以后怎么做，*高度至少为$\alpha$的每个节点都在$A_\alpha$的某个元素之上*。

*没有不可数反链。* 树的高度为$\omega_1$。设$A$是$T$中的反链。由Zorn引理，它包含在一个极大反链中，所以可以假设$A$是极大的。对每个$x \in \omega_1$，令$h(x)$为与$x$可比较的最小$a \in A$。令$C$为满足$\omega \cdot \alpha = \alpha$且对每个$x < \alpha$都有$h(x) < \alpha$的极限序数$\alpha < \omega_1$的集合。

*$C$是闭无界集。* 它是闭的，因为两个条件在极限处都仍成立。设$\gamma_0 < \omega_1$。选取$\gamma_{n + 1} < \omega_1$大于$\omega \cdot \gamma_n$，且对每个$x < \gamma_n$大于$h(x)$，并满足$\gamma_{n+1} > \gamma_n$。这是可能的，因为可数个可数序数有可数上界。于是$\sup_n \gamma_n$属于$C$。所以$C$无界。

设 $\alpha \in C$。则 $T \restriction \alpha = \omega \cdot \alpha = \alpha$。集合 $A \cap \alpha$是$T \restriction \alpha$中的反链，且每个$x \in T \restriction \alpha$与$h(x) \in A \cap \alpha$可比较。因此$A \cap \alpha$是$T \restriction \alpha$中的一个*极大*反链。

使得$A$被捕获的位置构成平稳集，所以存在$\alpha \in C$满足$A \cap \alpha = A_\alpha$。在这一步我们处于封存情形。所以高度至少为$\alpha$的每个节点都在$A \cap \alpha$的某个元素之上。如果$A$有一个元素$a \ge \alpha$，那么$a$至少有高度$\alpha$，并且它会在$A$的另一个元素之上。但$A$是反链。所以$A = A \cap \alpha$是可数的。

*没有不可数链。* 这由@lem:gchl-chain-antichain得到。
:::

::: corollary cor:gchl-suslin-in-l (在L中，Suslin假设不成立)
如果$\mathbf{V} = \mathbf{L}$，那么就存在一条Suslin线。所以，若ZF一致，则ZFC不能证明SH。
:::

::: proof
第一个命题由@thm:gchl-diamond、@thm:gchl-suslin-tree和@thm:gchl-suslin-line推出。第二个命题由第一个命题和@thm:gchl-consistency推出。
:::

SH也一致吗？是的，这需要力迫法。S. Tennenbaum 以及独立地 T. Jech 最先用力迫法得到一棵Suslin树 [@tennenbaum1968; @jech1967]。随后 R. Solovay 和 Tennenbaum 找到了一个没有Suslin树的模型 [@solovaytennenbaum1971]。第7.6节把Suslin树看作偏序集，第9章构造一个没有Suslin树的模型。

::: check chk:gchl-suslin
1. 设$T$为所有有限零一序列的树。它的高度是多少？找出一个无限反链和一个共终分支。
2. 为什么Suslin树在同一层上不能有$\aleph_1$个节点？
3. @thm:gchl-suslin-tree的证明中，什么地方用到了$\Diamond$在平稳集上猜测，而不仅仅是在一个点处猜测？
4. 在从一条线到一棵树的证明中，为什么取避开前面所有端点的闭区间？
:::
