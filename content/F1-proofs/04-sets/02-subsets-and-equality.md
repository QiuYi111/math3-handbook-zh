---
title: 子集与相等
---

6的每个因数也都是12的因数。所以，集合$\{1, 2, 3, 6\}$包含于集合$\{1, 2, 3, 4, 6, 12\}$。这种两个集合之间的关系在数学中最常见，它有一个专门的名称。

::: definition def:subset (子集)
设$A$和$B$为集合。如果$A$的每个元素都是$B$的元素，那么集合$A$是$B$的**子集**，记作$A \subseteq B$：
$$ \text{for all } x, \quad x \in A \implies x \in B . $$
如果$A \subseteq B$并且$A \neq B$，那么集合$A$是$B$的**真子集**，记作$A \subsetneq B$。
:::

我们也说$A$包含于$B$，或者说$B$包含$A$。如果$A$不是$B$的子集，就记作$A \not\subseteq B$。下面是一些子集的例子：$\{1, 2\} \subseteq \{1, 2, 3\}$，并且这种包含是真包含。偶数组成的集合是$\mathbb{Z}$的子集。区间$[1, 2]$是$[0, 3]$的子集。@sec:sets-and-elements中的几个数集构成一条链，
$$ \mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} , $$
每一个包含都是真包含：$-2 \in \mathbb{Z}$但$-2 \notin \mathbb{N}$，以此类推。@fig:subset-chain构成了这个链。

::: figure fig:subset-chain {fig=f1-subset-chain width=0.8}
数集$\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$。每个数都位于包含它的四个集合中最小的那一个里。所以$-2$是整数但不是自然数，而$\tfrac12$是有理数但不是整数。数$\sqrt{2}$和$\pi$是实数但不是有理数。
:::

## 如何证明一个包含关系

$A \subseteq B$的定义是：“对所有$x$，如果$x \in A$，那么$x \in B$”。第3章会告诉你怎样证明这样的命题。你先任取一个$x$，假设$x \in A$，再推出$x \in B$。因此，证明$A \subseteq B$时，开头写“设$x \in A$”。然后用$A$的定义推出关于$x$的结论，用$B$的定义证明$x \in B$。最后写“由于$x$是$A$中的任意元素，所以$A \subseteq B$”。

::: example ex:sets-six-even (6的倍数都是偶数)
设$S = \{n \in \mathbb{Z} \mid n = 6k \text{ for some } k \in \mathbb{Z}\}$为6的倍数组成的集合，$E = \{n \in \mathbb{Z} \mid n = 2m \text{ for some } m \in \mathbb{Z}\}$为偶数组成的集合。我们证明$S \subseteq E$。

设 $n \in S$。则 $n = 6k$对某个整数 $k$成立。所以 $n = 2(3k)$，且 $3k$为整数。取 $m = 3k$：则 $n = 2m$，因此 $n \in E$。由于 $n$是 $S$中的任意元素，故 $S \subseteq E$。
:::

要说明$A \not\subseteq B$，就否定“对所有”：存在一个$x$，使得$x \in A$且$x \notin B$。有一个这样的元素就够了，它叫反例。例如$E \not\subseteq S$，因为$2 \in E$且$2 \notin S$：没有整数$k$满足$6k = 2$。

::: proposition prop:sets-subset-basics (关于子集的基本事实)
设$A$、$B$和$C$为集合。

1. $\varnothing \subseteq A$.
2. $A \subseteq A$.
3. 如果$A \subseteq B$和$B \subseteq C$，那么$A \subseteq C$。
:::

::: proof
1. 我们要证明：对所有$x$，如果$x \in \varnothing$，那么$x \in A$。对每个$x$，条件$x \in \varnothing$都不成立。条件不成立的“如果……那么……”命题为真（第1章）。所以这个命题成立。我们说它空洞地成立。
2. 如果 $x \in A$，那么 $x \in A$。
3. 设 $x \in A$。由于 $A \subseteq B$，故 $x \in B$。由于 $B \subseteq C$，故 $x \in C$。所以 $A \subseteq C$。
:::

::: pitfall pit:sets-in-versus-subset
符号$\in$和$\subseteq$不同，把它们弄混是集合中最常见的错误。在$\in$的左边是一个对象，在$\subseteq$的左边是一个集合。以$A = \{1, 2\}$为例：$1 \in A$和$\{1\} \subseteq A$为真，但$\{1\} \in A$为假，因为$A$的元素是数1和2，而不是集合$\{1\}$。对于$B = \{1, \{1\}\}$，$\{1\} \in B$和$\{1\} \subseteq B$都为真，但理由不同。
:::

## 集合相等

一个集合由它的元素唯一确定，别的都不能决定它。这是集合论的第一条法则，我们把它作为集合相等的含义。如果两个集合$A$和$B$有完全相同的元素，即对所有$x$都有$x \in A \iff x \in B$，那么它们相等。这条法则是外延公理。它说，一个集合只取决于它包含的对象，即它的外延，而不取决于描述它的说法。所以$\{x \in \mathbb{R} \mid x^2 - 5x + 6 = 0\}$和$\{2, 3\}$是同一个集合，尽管我们用不同的方式描述它们。

::: proposition prop:extensionality (由两个包含关系得等式)
对于集合$A$和$B$，$A = B$当且仅当$A \subseteq B$和$B \subseteq A$。
:::

::: proof
根据相等的法则，$A = B$意味着对所有$x$都有$x \in A \iff x \in B$。一个双条件命题$P \iff Q$为真，当且仅当$P \implies Q$和$Q \implies P$都为真（第1章）。所以$A = B$意味着：对所有$x$，$x \in A \implies x \in B$；并且对所有$x$，$x \in B \implies x \in A$。这两个命题就是$A \subseteq B$和$B \subseteq A$。
:::

::: lean prop:extensionality
:::

要证明$A = B$，只需证明两个包含关系：先取$A$中的一个元素，证明它在$B$中；再取$B$中的一个元素，证明它在$A$中。数学家把这种方法叫做双重包含法，也叫元素追踪法。

由此立即得到两个结论。第一，顺序和重复都不改变集合：$\{1, 2, 3\} = \{3, 1, 1, 2\}$，因为这两个集合互为子集。第二，空集只有一个。如果$E$和$E'$都是不含元素的集合，那么由@prop:sets-subset-basics的第一部分可得$E \subseteq E'$和$E' \subseteq E$，所以$E = E'$。另外，$A \subsetneq B$成立当且仅当$A \subseteq B$，并且$B$中有某个元素不在$A$中。

::: example ex:sets-interval-equality (一个等于区间的集合)
我们证明$\{x \in \mathbb{R} \mid x^2 - 3x + 2 < 0\} = (1, 2)$。把左边记为$L$。注意$x^2 - 3x + 2 = (x - 1)(x - 2)$。

先证$L \subseteq (1, 2)$。设$x \in L$，则$(x - 1)(x - 2) < 0$。两个实数的积为负，当且仅当其中一个为正，另一个为负。因为$x - 1 > x - 2$，所以正因数是$x - 1$，负因数是$x - 2$。于是$x > 1$且$x < 2$，即$x \in (1, 2)$。

再证$(1, 2) \subseteq L$。设$x \in (1, 2)$。则$x - 1 > 0$且$x - 2 < 0$，所以$(x - 1)(x - 2) < 0$，从而$x \in L$。由@prop:extensionality得$L = (1, 2)$。
:::

证明集合相等时，只验证一个包含关系是不够的，因为缺少的另一半可能不成立。集合$\{x \in \mathbb{R} \mid x^2 < 4\}$是集合$(-3, 3)$的子集，但这两个集合不相等。

::: check chk:sets-subsets
1. 下列哪些是正确的？$\varnothing \subseteq \{1\}$；$\varnothing \in \{1\}$；$\{2\} \subseteq \{1, \{2\}\}$；$\{2\} \in \{1, \{2\}\}$；$[0, 1] \subseteq (0, 2)$。
2. 证明 $\{n \in \mathbb{Z} \mid n = 4k \text{ for some } k \in \mathbb{Z}\} \subseteq \{n \in \mathbb{Z} \mid n \text{ is even}\}$，并说明这个包含关系是严格的。
3. 列出 $\{a, b\}$ 的所有子集。
:::
