---
title: 初段与同构
---

两个良序可以有相同的形状但元素不同。$\mathbb{N}$的序与偶数$0, 2, 4, \dots$的序就是这样：映射$n \mapsto 2n$把前一个双射到后一个，并保持顺序。本节精确定义“相同形状”，并证明三个基本事实，其余章节都以此为基础。良序中不存在把自身映射到自身且向下走的保序映射。它不与自身的任何真初段同形。两个同形的良序只有一种匹配方式。

## 序同构

::: definition def:wo-isomorphism (序同构)
设$(A, <_A)$和$(B, <_B)$为严格的线性序。映射$f : A \to B$是*递增*的，如果$x <_A y$蕴含$f(x) <_B f(y)$。一个**序同构**是递增的双射$f : A \to B$。若存在这样的映射，则$A$和$B$称为*同构*，记作$A \cong B$。
:::

::: lean def:wo-isomorphism
:::

线性序之间的递增映射是单射：如果$x \ne y$，则$x < y$或$y < x$，所以$f(x) \ne f(y)$。它也反映序关系：如果$f(x) < f(y)$，则$x < y$，因为$x = y$和$y < x$会推出$f(x) = f(y)$和$f(y) < f(x)$。因此，序同构的逆也是序同构。恒等映射是一个序同构，两个序同构的复合仍是序同构，所以$\cong$在线性序上如同一个等价关系。

::: example ex:wo-isomorphisms (同构与非同构)
1. 序$\mathbb{N}$和$\{1 - 2^{-n} : n \in \mathbb{N}\}$是$\mathbb{Q}$的子集，由$n \mapsto 1 - 2^{-n}$给出同构。图中绘制$\mathbb{N}$时用的就是这个方法。
2. 两个有限线性序同构，当且仅当它们的元素个数相同。把每个序的元素按递增顺序排列；该映射把其中一个序的第$k$个元素对应到另一个序的第$k$个元素。
3. @ex:wo-first-examples上的序$\mathbb{N}$和$\mathbb{N} \cup \{\infty\}$等势，但它们不同构。第二个序有最大元，第一个序没有最大元，而同构把最大元映为最大元。
:::

例3表明，序同构的要求比双射更强。等势的集合（@def:equinumerous）可以带有形状不同的良序。@sec:wo-countable表明，一个可数集可以带有很多这样的良序。

## 初始段

::: definition def:wo-initial-segment (初始段)
设$(W, <)$是线性序。子集$I \subseteq W$是$W$的**初始段**，如果它向下封闭：若$y \in I$且$x < y$，则$x \in I$。对$a \in W$，*位于*$a$*下方*的段是
$$ W_a = \{x \in W : x < a\} . $$
初始段$I$如果不是$I \ne W$，就称为*真*初始段。
:::

::: lean def:wo-initial-segment
:::

集合$W_a$是一个初始段，而且它是真初始段，因为$a \notin W_a$。在良序中，只有这些真初始段。

::: proposition prop:wo-segments-are-wa (良序的分段)
设$W$是良序的。$W$的每一个真初始段$I$都是$W_a$，其中$a$是$W \setminus I$的最小元。
:::

::: proof
集合$W \setminus I$非空，因此有最小元$a$。若$x < a$，则由$a$的选取可知$x \notin W \setminus I$，所以$x \in I$。若$x \in I$且$x \not< a$，则$a \le x$，而由于$I$向下封闭，有$a \in I$。这是错的。所以$I = W_a$。
:::

::: lean prop:wo-segments-are-wa
:::

在@fig:wo-segments中，段$W_a$是无限的，尽管$a$只是$\mathbb{N}$的副本之后的一个点。对$\mathbb{N}$本身，$\mathbb{N}_n = \{0, 1, \dots, n - 1\}$。在$\mathbb{Q}$中，集合$I = \{x \in \mathbb{Q} : x < \sqrt{2}\}$是真初始段，且不是$\mathbb{Q}_a$的形式，因为$\mathbb{Q} \setminus I$没有最小元。

::: figure fig:wo-segments {fig=f3-wo-segments width=0.8}
一个良序，含有一个$\mathbb{N}$的副本和另外三个点。点$a$下方的段$W_a$，就是$a$左侧的全部点：整个$\mathbb{N}$的副本，再加上三个点中的第一个。
:::

点下方的段按点的顺序嵌套：若$a < b$，则$W_a \subseteq W_b$，且$(W_b)_a = W_a$。一个段的段仍是段。

## 递增映射只增不减

::: lemma lem:wo-increasing (递增映射只增不减)
设$W$是良序的，且$f : W \to W$是递增的。则对每个$x \in W$，有$f(x) \ge x$。
:::

::: proof
假设集合$S = \{x \in W : f(x) < x\}$非空，设$x$是它的最小元。令$y = f(x)$。则$y < x$；又因$f$是递增的，$f(y) < f(x) = y$。所以$y \in S$且$y < x$，与$x$的选取矛盾。
:::

::: lean lem:wo-increasing
:::

证明很短，只用了一处良序性质：$S$的最小元。对$\mathbb{Z}$，引理不成立，因为$x \mapsto x - 1$是递增的。对$\mathbb{Q}$，它在正有理数上不成立，反例是$x \mapsto x / 2$。@exr:wo-increasing要求你把证明写成递降过程：若$f(x) < x$，则$x > f(x) > f(f(x)) > \dots$。

::: proposition prop:wo-no-segment-iso (良序不可能是自身的段)
良序集$W$不同构于任何$a \in W$的$W_a$。更一般地，它不同构于$W_a$的任何子集。
:::

::: proof
设$f : W \to W$是到$W_a$某个子集上的同构。则$f$是从$W$到$W$的递增映射，因此由@lem:wo-increasing得$f(a) \ge a$。但$f(a) \in W_a$，所以$f(a) < a$。
:::

::: lean prop:wo-no-segment-iso
:::

这正是良序与F1中有限集合的不同之处。集合$\mathbb{N}$与其真子集——偶数集——等势，却对任何$n$都与$\mathbb{N}_n$不等势。无限集可以与自身的一部分等势。良序无论有限与否，都不可能同构于自身的段。同一个引理还给出同构的唯一性。

::: proposition prop:wo-iso-unique (同构唯一)
若$A$和$B$是良序的且$A \cong B$成立，则仅有唯一的同构$f : A \to B$。特别地，$A$到自身的唯一同构是恒等映射。
:::

::: proof
设$f, g : A \to B$为同构。映射$g^{-1} \circ f : A \to A$是递增的，因此对每个$x$有$g^{-1}(f(x)) \ge x$由@lem:wo-increasing得出。应用递增的$g$：$f(x) \ge g(x)$。同样地，$f^{-1} \circ g$给出$g(x) \ge f(x)$。所以$f = g$。
:::

::: lean prop:wo-iso-unique
:::

该命题对其他线性序也不成立。映射$x \mapsto x + 1$是$\mathbb{Z}$到自身的同构，而非恒等映射，因此在$\mathbb{Q}$上是$x \mapsto 2x$。良序没有对称性：每个元素都因其在序中的位置而被固定。正是这一点使得下一节能够通过逐点匹配来构建同构，且无需做出选择。

::: proposition prop:wo-segments-distinct (不同点对应的段不同)
设$W$是良序的，且设$a, b \in W$。若$W_a \cong W_b$，则$a = b$。
:::

::: proof
若$a < b$，则$W_a$是$W_b$的段，即$(W_b)_a$。由@prop:wo-no-segment-iso，$W_b$不同构于它。情形$b < a$相同。所以$a = b$。
:::

::: lean prop:wo-segments-distinct
:::

::: check chk:wo-segments
1. 列出良序$0 < 1 < 2$的初始段。一共有多少个？其中哪些具有形式$W_a$？
2. 映射$n \mapsto n + 1$是否是$\mathbb{N}$到$\mathbb{N}$的一个初段的同构？这是否与@prop:wo-no-segment-iso一致？
3. 在$\mathbb{N} \cup \{\infty\}$中，位于$\infty$下方的段是什么？它与整个序同构吗？
:::
