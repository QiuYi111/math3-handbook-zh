---
title: 序数作为序类型
---

序数构成一条直线，且每个序数都是良序集。本节说明这条直线能容纳每一个良序集：每一个良序集都与恰好一个序数同构。该证明是本书中替换公理首次真正发挥作用的地方。

## 每一个良序都有一个序数。

::: theorem thm:wo-ordinal-type (每一个良序都与一个序数同构。)
每一个良序集$(W, <)$都与恰好一个序数同构。这个同构是唯一的，它将每个$a \in W$映射到与$W_a$同构的序数。
:::

::: proof
唯一性：如果$W \cong \alpha$和$W \cong \beta$，则$\alpha \cong \beta$，所以$\alpha = \beta$由@prop:wo-ordinal-elements得出。同构是唯一的，由@prop:wo-iso-unique可知。

存在性。设$D$是由所有满足如下条件的$a \in W$构成的集合：$W_a$与某个序数同构。对于$a \in D$，这个序数是唯一的；称之为$F(a)$。公式“$\gamma$是序数且$W_a \cong \gamma$”在$D$上定义了函数$F$，因此由替换公理（@def:zfc-replacement）可知，其像
$$ \alpha = \{F(a) : a \in D\} $$
是一个集合。下面证明$D = W$，$\alpha$是一个序数，且$F$是$W$到$\alpha$的同构。

*$F$是递增的，且$D$是一个初始段。* 设$a \in D$，其中$g : W_a \to F(a)$是同构映射，并设$b < a$。那么$g$将$W_b$（$W_a$的一段）映到$F(a)$中位于$g(b)$之下的那段，而由@prop:wo-ordinal-elements可知，这段就是序数$g(b)$。所以$b \in D$，并且$F(b) = g(b) \in F(a)$。

$\alpha$是一个序数。它的元素都是序数。它具有传递性：如果$\delta \in F(a)$，则存在$\delta = g(b)$，使得$b < a$成立，其中$g$如上所述，且$g(b) = F(b) \in \alpha$。由@prop:wo-sup可知，$\alpha$是一个序数。

*$D = W$.* 现在 $F$是$D$到$\alpha$的递增映射，因此是一个同构。若 $D \ne W$，则 $D = W_c$对某个 $c \in W$成立，由 @prop:wo-segments-are-wa可知。于是 $W_c \cong \alpha$，所以 $c \in D = W_c$，这与事实矛盾。故 $D = W$且 $W \cong \alpha$。
:::

::: lean thm:wo-ordinal-type
:::

证明遵循@thm:wo-comparison的证明，将所有序数的类代替$B$。该类不是集合，因此无法通过分离从积中截出匹配。替换公理发挥作用：它将每一个$a$对应的值$F(a)$收集到一个集合中。

此处不能省略替换。第10章构建了其他公理的模型，在该模型中存在良序$\{0, 1\} \times \omega$的@ex:wo-first-examples，且没有序数与之同构。该模型是累积层次的阶段$V_{\omega + \omega}$。

## 序类型

::: definition def:wo-order-type (序类型)
良序集$W$的**序型**是同构于$W$的那个唯一序数。我们把它记作$\operatorname{type}(W)$。
:::

::: lean def:wo-order-type
:::

该定理同时给出两个事实。首先，两个良序是同构的，当且仅当它们具有相同的序型。因此，序型对良序而言，正如元素个数对有限集而言一样。其次，$W$到其序型的同构映射将$a$映射为$\operatorname{type}(W_a)$。因此，对于$a, b \in W$，
$$ a < b \iff \operatorname{type}(W_a) < \operatorname{type}(W_b) . $$ {#eq:wo-typein}
序数$\operatorname{type}(W_a)$是$a$在$W$中的位置，从0开始计数。对于有限良序，这是$a$在@alg:wo-check列表中的位置。

::: example ex:wo-order-types (序类型)
1. 一个包含$n$个元素的线性序型为$n$，依据@ex:wo-isomorphisms。
2. $\operatorname{type}(\mathbb{N}) = \omega$，和 $\operatorname{type}(\mathbb{N} \cup \{\infty\}) = \omega + 1 = \omega \cup \{\omega\}$。
3. $\{0, 1\} \times \mathbb{N}$在词典序中的序型是下面这个序数：
$$ \omega \cdot 2 = \{0, 1, 2, \dots, \omega, \omega + 1, \omega + 2, \dots\} , $$
其中$\omega + n$是$\omega$之后的第$n$个序数，且$\omega + 0 = \omega$。点$(0, n)$对应$n$，点$(1, n)$对应$\omega + n$。
4. 词序中的$\mathbb{N} \times \mathbb{N}$类型称为$\omega^2$。点$(m, n)$对应序数$\omega \cdot m + n$，该序数有$m$个$\omega$，然后下方有$n$个点。
:::

名字$\omega + 1$、$\omega \cdot 2$和$\omega^2$暗示了序数的运算。第五章会定义这种运算，包含任意两个序数的和、积与幂，此时上述名字将成为真正的等式。在本章中，它们只是@fig:wo-opening中顺序类型的名称。

::: pitfall
序型取决于顺序，而不仅取决于集合本身。集合$\mathbb{N}$以通常顺序排列时，其序型为$\omega$。以顺序$1 < 2 < 3 < \dots < 0$排列，将0移到末尾时，其序型为$\omega + 1$。以先排列偶数再排列奇数的顺序时，其序型为$\omega \cdot 2$。这三个集合的元素个数相同。
:::

## 再次比较

借助序类型，@thm:wo-comparison可表述为：对良序$A$和$B$，$\operatorname{type}(A) < \operatorname{type}(B)$，或者它们的序类型相等，或者$\operatorname{type}(A) > \operatorname{type}(B)$。第一种情况就是$A \cong B_b$的情况，此时$b$是$B$中序类型为$\operatorname{type}(A)$的元素。序数是直线上的位置，而每个良序都是沿直线连续排列的初始一段位置。

Lean 的库从一开始就采用这种观点。它把序数定义为良序的同构类，并以“序数是线性有序的”这一形式证明比较定理。@sec:wo-lean展示了这些命题。

::: check chk:wo-order-types
1. 在通常顺序下，给出下列每个集合的序类型（$\mathbb{Q}$是不是有序集？请逐个说明）：$\{0, 1, 2, 3\}$，$\{1 - 2^{-n} : n \in \mathbb{N}\} \cup \{1\}$，$\{-n : n \in \mathbb{N}\}$。
2. 在$\{0, 1\} \times \mathbb{N}$中，位于$(1, 3)$下方线段的序型是什么？
3. 为什么@thm:wo-ordinal-type的证明需要替换，而不仅仅是分离？
:::
