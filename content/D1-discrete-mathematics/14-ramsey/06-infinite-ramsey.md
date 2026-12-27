---
title: 无限拉姆齐与等差数列
---

到目前为止，每个命题都关于有限图和某个数，例如$R(s, t)$。拉姆齐定理的无限版本中完全没有数。它的证明比有限版本更短，并且用无限抽屉原理（@thm:pigeonhole-infinite）代替计数。

## 无限定理

设$K_{\mathbb{N}}$是顶点集为$\mathbb{N}$的完全图：每两个自然数之间都有一条边。把它的边染成红色和蓝色。

::: proposition prop:ramsey-infinite-pairs (无穷拉姆齐定理（二元情形）)
对$K_{\mathbb{N}}$的边作任意两色染色，都存在无穷集$H \subseteq \mathbb{N}$，使得$H$中任意两个元素之间的边都同色。
:::

::: proof
我们逐步选取顶点$v_1, v_2, \dots$、颜色$c_1, c_2, \dots$和无穷集$X_0 \supseteq X_1 \supseteq X_2 \supseteq \cdots$。从$X_0 = \mathbb{N}$开始。

在第$i \ge 1$步，集合$X_{i-1}$是无穷集。设$v_i$是它的最小元素。$X_{i-1} \setminus \{v_i\}$中的每个元素都通过红边或蓝边与$v_i$相连。这把无穷集$X_{i-1} \setminus \{v_i\}$分成两部分，所以由@thm:pigeonhole-infinite，其中一部分是无穷集。设$X_i$是其中的无穷部分，$c_i$是它的颜色。

现在取$i < j$。则$v_j \in X_{j-1} \subseteq X_i$，所以边$\{v_i, v_j\}$的颜色是$c_i$。一条边的颜色只取决于它较早的那个端点。序列$c_1, c_2, \dots$只取两个值，所以由@thm:pigeonhole-infinite，其中一个值，比如红色，对无穷多个$i$出现。设$H$是使得$c_i$为红色的所有$v_i$组成的集合。这些$v_i$互不相同，所以$H$是无穷集。$H$中的每条边都有一个较早的端点$v_i$，其$c_i$为红色，所以这条边是红色的。
:::

::: lean prop:ramsey-infinite-pairs
:::

@fig:infinite-ramsey展示了证明的最初几步。每选定一个顶点，就保留分割中仍然无穷的那一部分，并取这一部分的颜色。

::: figure fig:infinite-ramsey {fig=d1-infinite-ramsey width=0.95}
证明的前四步，对$0, \dots, 27$中各对的随机染色，用较大的部分代替无穷部分。顶点$v_i$是$X_{i-1}$的最小元素，$X_i$是$X_{i-1} \setminus \{v_i\}$中与$v_i$通过颜色为$c_i$的边相连的无穷部分。从$v_i$到其后每个顶点的边颜色都是$c_i$，所以$c_i$为红色的顶点构成一个红集。
:::

证明与@prop:pig-infinite-monotone的证明相同，只是将两个数的比较替换为一般性的染色。为此，将配对$\{i, j\}$按$i < j$染成红色，若$a_i < a_j$则染成蓝色，若$a_i \ge a_j$则染成蓝色。一个红色的无穷子集给出一个严格递增的子列，一个蓝色的无穷子集则给出一个不递增的子列。因此@prop:pig-infinite-monotone是@prop:ramsey-infinite-pairs（@exr:ram-infinite-monotone）的一个特例。

::: remark rem:ram-infinite-to-finite (从无限到有限)
无限定理也能推出有限定理，但给不出界。假设对某个$s$，对每个$n$都存在$K_n$的一种染色，没有单色$K_s$。用紧致性论证可以把这些染色合并成$K_{\mathbb{N}}$的一种染色，其中没有单色$K_s$，这与@prop:ramsey-infinite-pairs矛盾。这个论证给不出$R(s, s)$的值。@thm:ramsey-upper-bound的直接证明给出了界$4^{s-1}$。
:::

无穷定理对任意有限种颜色都成立。对数对染色，它也就适用于把数对换成$\mathbb{N}$的$k$元子集。这正是拉姆齐在1930年证明的形式[@ramsey1930]。

## 范德瓦尔登定理

舒尔定理在一种颜色中找到$x$、$y$、$x + y$。另一种模式是等差数列。一个$k$项等差数列是一组$\{a, a + d, \dots, a + (k - 1)d\}$，满足$d \ge 1$。1927年，B. L. van der Waerden 证明了以下定理[@waerden1927]。

::: theorem thm:van-der-waerden (范德瓦尔登定理)
对于每一个$r \ge 1$和$k \ge 1$，都存在一个数$W(r, k)$，使得用$r$种颜色对$\{1, \dots, W(r, k)\}$进行着色时，必存在一个单色的$k$项等差数列。
:::

::: lean thm:van-der-waerden
:::

我们此处不证明该定理。其证明采用对$k$的归纳，其中颜色数量迅速增长，由此得出的界限极为庞大[@graham1990]。最简单的情况很容易表述。

::: example ex:ram-vdw (两种颜色和三个项)
$R\,R\,B\,B\,R\,R\,B\,B$ 的着色方式中，$1, \dots, 8$ 没有单色的三项等差数列。红色的数是 $1, 2, 5, 6$。等差数列的前两项决定了第三项。红色数对生成了 $(1, 2) \to 3$、$(1, 5) \to 9$、$(1, 6) \to 11$、$(2, 5) \to 8$、$(2, 6) \to 10$ 和 $(5, 6) \to 7$，而 $3, 7, 8, 9, 10, 11$ 中没有红色数。蓝色的数是红色数加上 2，因此它们也不存在等差数列。因此有 $W(2, 3) > 8$。事实上还有 $W(2, 3) = 9$（@exr:ram-vdw-9）。
:::

拉姆齐定理、舒尔定理和范德瓦尔登定理形式相同。每个定理都说明：只要结构足够大，并被分成固定的若干部分，那么其中必有一部分包含给定的模式。这个模式可以是一个团，一个解$x + y = z$，或一个等差数列。这是拉姆齐理论@graham1990的研究内容。

::: check chk:ram-infinite
1. 在证明@prop:ramsey-infinite-pairs时，为何$X_{i-1}$必须是无限的，而不仅仅是非空的？
2. 若自然数对$\{i, j\}$中$i + j$为偶数，则染红色；若为奇数，则染蓝色。找出一个无限的红数对集合。是否存在一个无限的蓝数对集合？
3. 验证染色 $R\,R\,B\,B\,R\,R\,B\,B$ 中不存在蓝色三元等差数列。
:::
