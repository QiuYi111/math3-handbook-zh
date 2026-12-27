---
title: 练习
---

::: exercise exr:wo-which-orders {level=1}
下列哪些是良序？对其中不是良序的，给出一个没有最小元素的非空子集。

1. 带有通常序的集合$\{n^2 : n \in \mathbb{N}\}$。
2. 带有$\mathbb{Q}$的通常序的集合$\{-\tfrac{1}{n} : n \ge 1\}$。
3. 集合$\mathbb{N}$，排序方式为：先按通常顺序排偶数，再按通常顺序排奇数。
4. 集合$\mathbb{N} \times \mathbb{N}$，当$m + n < m' + n'$，或当$m + n = m' + n'$且$m < m'$时，令$(m, n) < (m', n')$。
5. 集合$\mathbb{Z}$，按$0, -1, 1, -2, 2, -3, 3, \dots$排序
6. 由字母 a 和 b 组成的有限字符串，按字典序排列，其中以某字符串开头的较长字符串排在其之后。
:::

::: exercise exr:wo-finite-types {level=1}
1. 给出每个有限良序的序型：$\{3, 7, 11\}$，取通常序；$\{1, 2\}$的全体子集，先按大小、再按字典序排列；空序。
2. 证明$\mathbb{N}$在序$1 < 2 < 3 < \dots < 0$下的类型是$\omega + 1$。给出与$\omega + 1 = \omega \cup \{\omega\}$的同构。
3. 证明第 2 部分中的序与$\mathbb{N}$在通常序下不同构，尽管两个集合相同。
:::

::: exercise exr:wo-successor-limit {level=1}
对每个序数，说出它是$0$、后继序数还是极限序数。对每个后继序数$\beta + 1$，给出$\beta$。

1. $5$
2. $\omega$
3. $\omega + 1$
4. $\omega \cdot 2$，即$\{0, 1\} \times \mathbb{N}$的类型
5. $\{0, 1\} \times \mathbb{N}$的类型，在其末尾再添一个点
6. $\omega^2$，即$\mathbb{N} \times \mathbb{N}$在字典序下的类型
7. $\sup \{2, 4, 6\}$和$\sup \{2n : n \in \omega\}$
:::

::: exercise exr:wo-segments-small {level=1}
1. 列出$\omega + 1$的初始段。哪些是真初始段？哪些形如$(\omega + 1)_a$？
2. 在$\{0, 1\} \times \mathbb{N}$中，证明集合$\{0\} \times \mathbb{N}$是初始段，并把它写成某个点下方的初始段。
3. 证明线性序的初始段之并是初始段，其交也是初始段。
:::

::: exercise exr:wo-increasing {level=2}
用另一种方法证明@lem:wo-increasing。假设$f : W \to W$是递增的，且对某个$x$有$f(x) < x$。证明$x > f(x) > f(f(x)) > \dots$，并由@prop:wo-basic-facts的第4部分得出矛盾。然后通过一个例子说明该引理在$[0, 1]$中的有理数上不成立，其中该序具有最小元。
:::

::: exercise exr:wo-iso-unique {level=2}
证明@prop:wo-iso-unique，不使用@lem:wo-increasing。设$f, g : A \to B$是同构，且二者不同。设$a$是$A$中满足$f(a) \ne g(a)$的最小元素，并设$f(a) < g(a)$。证明$f(a)$不在$g$的像中，然后得出结论。
:::

::: exercise exr:wo-lex-not-iso {level=2}
设$2 = \{0, 1\}$，其中$0 < 1$。考虑$\omega \times 2$和$2 \times \omega$上的字典序。

1. 证明$\omega \times 2$与$\omega$同构，并给出该同构映射。
2. 证明$2 \times \omega$不与$\omega$同构。
3. 画出两种顺序，如同@fig:wo-opening中的点列。
:::

::: exercise exr:wo-transitive-ordinals {level=2}
1. 以下哪些集合是序数的传递集，从而依据@prop:wo-sup是序数：$\{0, 1, 2, \omega\}$、$\omega \cup \{\omega, \omega + 1\}$、$\{\alpha \in \omega + 1 : \alpha \ne 3\}$？
2. 证明：当$\alpha$和$\beta$是序数时，$\alpha \cap \beta$是序数，且$\alpha \cup \beta$也是序数。
3. 举出一个传递集，它不是序数。
:::

::: exercise exr:wo-descending {level=2}
设 $(L, <)$ 是一个没有无穷递减序列的线性序 $x_0 > x_1 > x_2 > \dots$。证明 $L$ 是一个良序。使用如下选择原理：若 $S \subseteq L$ 非空，且每个 $S$ 中的元素都有 $S$ 中一个在其下方的元素，则存在一个函数 $g : S \to S$，使得对每个 $x \in S$ 都有 $g(x) < x$。第七章陈述了这一原理——依赖选择，并说明它可以从选择公理推出。
:::

::: exercise exr:wo-compute-type {level=2 compute=true}
使用包`examples/F3/wellorder`或自己的程序。

1. 在$\{0, 1, 2, 3, 4\}$上运行@alg:wo-check，该集合上的关系为：当$(3x \bmod 5) < (3y \bmod 5)$时，$x \mathrel{R} y$。给出它返回的列表以及每个段的序型。
2. 通过添加有序对$(4, 0)$，使第1部分的关系不再成立。算法在第几轮找不到最小元素？
3. 用@alg:wo-compare比较第1部分的序与$\{0, 1, 2\}$上的序$2 < 0 < 1$。哪种情况成立？对应的匹配是什么？
:::

::: exercise exr:wo-comparison {level=3}
本题通过序数给出@thm:wo-comparison的另一种证明。

1. 直接证明@prop:wo-ordinal-trichotomy。证明$\gamma = \alpha \cap \beta$是序数。若$\gamma \ne \alpha$，证明$\gamma$是$\alpha \setminus \gamma$的最小元素，因此$\gamma \in \alpha$。得出$\gamma = \alpha$或$\gamma = \beta$，否则$\gamma \in \alpha \cap \beta = \gamma$。
2. 验证@prop:wo-ordinal-elements、@prop:wo-sup和@thm:wo-ordinal-type的证明仅通过@prop:wo-ordinal-trichotomy使用@thm:wo-comparison。
3. 由@thm:wo-ordinal-type及第1部分推导出@thm:wo-comparison。
:::

::: exercise exr:wo-embed-in-q {level=3}
若一个线性序的任意两个元素之间都有第三个元素，就称它是*稠密的*；若它既没有最小元也没有最大元，就称它*没有端点*。设 $A$ 和 $B$ 是非空、可数、稠密且没有端点的线性序。证明 $A \cong B$。将 $A$ 列为 $a_0, a_1, \dots$，将 $B$ 列为 $b_0, b_1, \dots$，并仿照 @thm:wo-countable-in-q 的证明，分步构建同构。在偶数步，为 $a_i$ 中尚未配对的首个元素在 $B$ 中找伙伴；在奇数步，为 $b_j$ 中尚未配对的首个元素在 $A$ 中找伙伴。由此得出 $\mathbb{Q} \cong \mathbb{Q} \cap (0, 1)$。
:::

::: exercise exr:wo-bounded {level=3}
1. 设$S$是序数集。证明存在最小的序数不在$S$中。
2. 证明一个向下的序数集合$S$，即满足$\beta < \alpha \in S$蕴含$\beta \in S$，是一个序数。
3. 证明所有极限序数的类不是集合。提示：对每个序数$\alpha$，在序$\alpha + 1$后接一个$\mathbb{N}$的副本，依据@thm:wo-ordinal-type，该序有唯一的序型。证明该序型是大于$\alpha$的极限序数。
4. 证明所有后继序数的类不是集合。
:::

::: exercise exr:wo-real-countable {level=3}
设$W \subseteq \mathbb{R}$按$\mathbb{R}$的通常顺序成为良序。对每个不是最大元的$x \in W$，令$x'$为其在$W$中的直接后继（@prop:wo-basic-facts）。按一条不涉及选择的规则，选一个有理数$q_x$，使得$x < q_x < x'$。证明$x \mapsto q_x$是单射，从而得出$W$是可数的。推知$\omega_1$不是$\mathbb{R}$的任何子集的序型。
:::

::: exercise exr:wo-order-preserving-type {level=3}
设 $A$ 和 $B$ 是良序，且 $f : A \to B$ 是递增映射，但不一定映满某个初始段。证明 $\operatorname{type}(A) \le \operatorname{type}(B)$。提示：若不然，则对某个 $a$ 有 $B \cong A_a$，从而得到 $A$ 到 $A_a$ 的递增映射。由此得出：序数 $\alpha$ 的每个子集的序型至多为 $\alpha$。
:::

::: exercise exr:wo-burali-forti-paper {level=4 source=buraliforti1897}
阅读布拉利-福尔蒂1897年的论文，可参考 van Heijenoort 编纂的英文译本@vanheijenoort1967及其引言。布拉利-福尔蒂把何种序称为完全有序类？它与康托尔的良序有何不同？他从这一论证中得出了什么结论？将他的结论与@thm:wo-burali-forti比较，并利用 Moore 和 Garciadiego 的论文@moore1981，说明这一论证如何被称为悖论。
:::

::: exercise exr:wo-von-neumann-paper {level=4 source=vonneumann1923}
阅读冯·诺伊曼1923年关于超限数的论文，可参考德语原文或冯·海伊诺特《来源集》的英文译本 [@vanheijenoort1967]。陈述冯·诺伊曼对序数的定义，并将其与 @def:wo-ordinal 和 @prop:wo-ordinal-elements 的第一部分进行比较。本章中的哪一命题说明每个良序集都有一个序数？为什么该命题的证明需要替换公理？
:::
