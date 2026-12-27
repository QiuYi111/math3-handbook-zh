---
title: 练习
---

::: exercise exr:sets-list-elements {level=1}
列出每个集合的元素。

1. $\{x \in \mathbb{Z} \mid \lvert x \rvert \leq 2\}$.
2. $\{x \in \mathbb{R} \mid x^2 = 2x\}$.
3. $\{3k + 1 \mid k \in \{0, 1, 2, 3\}\}$.
4. $\{n \in \mathbb{N} \mid n \text{ divides } 30 \text{ and } n \text{ is odd}\}$.
5. $\{x \in \mathbb{N} \mid x + 5 = 2\}$.
:::

::: exercise exr:sets-member-or-subset {level=1}
设 $A = \{1, \{1\}, \{2, 3\}\}$。真或假？

1. $1 \in A$.
2. $\{1\} \in A$ 和 $\{1\} \subseteq A$。
3. $2 \in A$.
4. $\{2, 3\} \subseteq A$.
5. $\varnothing \in A$ 和 $\varnothing \subseteq A$。
6. $\lvert A \rvert = 3$.
:::

::: exercise exr:sets-operations-compute {level=1}
设$U = \{1, 2, \dots, 12\}$、$A = \{n \in U \mid n \text{ is even}\}$、$B = \{n \in U \mid n \text{ divides } 12\}$和$C = \{n \in U \mid n \geq 8\}$。求$A \cap B$、$A \cup C$、$B \setminus A$、$C^{c}$、$(A \cup B)^{c}$和$A \cap B \cap C$。
:::

::: exercise exr:sets-intervals {level=1}
把每个集合写成区间或区间的并集。

1. $[-1, 4) \cap (2, 6]$.
2. $[-1, 4) \cup (2, 6]$.
3. $[-1, 4) \setminus (2, 6]$.
4. $(0, 1]$在$\mathbb{R}$中的补集。
5. $\{x \in \mathbb{R} \mid x^2 > 4\}$.
:::

::: exercise exr:sets-power-set-compute {level=1}
1. 列举$\mathcal{P}(\{a, b, c\})$的元素。
2. 列举$\mathcal{P}(\varnothing)$和$\mathcal{P}(\mathcal{P}(\varnothing))$的元素。
3. $\mathcal{P}(\{1, 2, 3, 4, 5\})$和$\mathcal{P}(\mathcal{P}(\{1, 2\}))$各有几个元素？
:::

::: exercise exr:sets-product-compute {level=1}
设 $A = \{1, 2\}$ 和 $B = \{x, y, z\}$。

1. 列举$A \times B$和$B \times A$的元素。
2. 列举$A \times A$的元素，并给出$\lvert A \times B \times A \rvert$。
3. 求 $(A \times B) \cap (B \times A)$。
:::

::: exercise exr:sets-union-subset {level=2}
设$A$和$B$为集合。证明$A \subseteq B$当且仅当$A \cup B = B$。
:::

::: exercise exr:sets-difference-laws {level=2}
设$A$、$B$和$C$为集合。用元素追踪法证明：

1. $A \setminus (B \cup C) = (A \setminus B) \cap (A \setminus C)$;
2. $A \setminus (B \cap C) = (A \setminus B) \cup (A \setminus C)$;
3. $A \setminus (A \setminus B) = A \cap B$.
:::

::: exercise exr:sets-false-laws {level=2}
每个公式都会对某些集合不成立。找出能说明这一点的集合，并画一张维恩图解释错在哪里。

1. $(A \setminus B) \cup B = A$.
2. $A \cup (B \cap C) = (A \cup B) \cap C$.
3. $A \setminus (B \setminus C) = (A \setminus B) \setminus C$.
4. 如果 $A \cup C = B \cup C$，那么 $A = B$。
:::

::: exercise exr:sets-power-set-laws {level=2}
设$A$和$B$为集合。

1. 证明$A \subseteq B$当且仅当$\mathcal{P}(A) \subseteq \mathcal{P}(B)$。
2. 证明 $\mathcal{P}(A \cap B) = \mathcal{P}(A) \cap \mathcal{P}(B)$。
3. 证明 $\mathcal{P}(A) \cup \mathcal{P}(B) \subseteq \mathcal{P}(A \cup B)$，并举一例说明两个集合可能不同。
:::

::: exercise exr:sets-product-laws {level=2}
设$A$、$B$和$C$为集合。证明$A \times (B \cup C) = (A \times B) \cup (A \times C)$和$A \times (B \cap C) = (A \times B) \cap (A \times C)$。仿照@fig:product-grid画一个网格，来表示第一条定律。
:::

::: exercise exr:sets-lean-laws {level=2 lean=true}
在配有Mathlib的Lean中，集合`A : Set α`是类型`α`的对象的一个性质，而`x ∈ A`就是这个性质作用于`x`。两个集合元素相同就相等：这是引理`Set.ext`，即@prop:extensionality规则。

1. 证明集合的@prop:distributive-sets中的第一条分配律，其中集合记为`A B C : Set α`。先用`ext x`把等式化归为单个元素`x`的`↔`。
2. 证明@thm:de-morgan-sets中德摩根定律的第一条，其中Lean把`A`的补集写作`Aᶜ`。
:::

::: exercise exr:sets-symmetric-difference {level=3}
两个集合的对称差是$A \mathbin{\triangle} B = (A \setminus B) \cup (B \setminus A)$，即在$A$和$B$中恰好属于其中一个的元素组成的集合。

1. 计算$\{1, 2, 3, 4\} \mathbin{\triangle} \{3, 4, 5\}$，并在维恩图中给$A \mathbin{\triangle} B$涂色。
2. 证明 $A \mathbin{\triangle} B = (A \cup B) \setminus (A \cap B)$、$A \mathbin{\triangle} \varnothing = A$ 和 $A \mathbin{\triangle} A = \varnothing$。
3. 证明$(A \mathbin{\triangle} B) \mathbin{\triangle} C = A \mathbin{\triangle} (B \mathbin{\triangle} C)$。
4. 证明对给定的集合$A$和$B$，$A \mathbin{\triangle} X = B$有唯一解$X$。
:::

::: exercise exr:sets-interval-families {level=3}
求每个并集或交集，并通过两个包含关系来证明你的答案。

1. $\bigcup_{n=1}^{\infty} [\tfrac1n, 2 - \tfrac1n]$.
2. $\bigcap_{n=1}^{\infty} (-\tfrac1n, \tfrac1n)$.
3. $\bigcap_{n=1}^{\infty} [n, \infty)$.
4. $\bigcup_{n=1}^{\infty} [-n, n]$ 和 $\bigcap_{n=1}^{\infty} (1 - \tfrac1n, 1 + \tfrac1n)$。
:::

::: exercise exr:sets-kuratowski {level=3}
按@rem:sets-kuratowski中的方式定义$(a, b) = \{\{a\}, \{a, b\}\}$。证明$\{\{a\}, \{a, b\}\} = \{\{c\}, \{c, d\}\}$成立，当且仅当$a = c$和$b = d$都成立。把$a = b$和$a \neq b$两种情形分开讨论。然后说明更简单的选择$\{a, \{b\}\}$不成立：找出$a$、$b$、$c$、$d$，使$\{a, \{b\}\} = \{c, \{d\}\}$成立，但$(a, b) \neq (c, d)$不成立。
:::

::: exercise exr:sets-count-union {level=3}
对于有限集合，$\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$。

1. 证明这个法则。将$A \cup B$表示为不相交的集合$A \setminus B$、$A \cap B$和$B \setminus A$的并集。
2. 仿照@fig:venn-three中的区域，找出$\lvert A \cup B \cup C \rvert$的规律。
3. 1到1000的整数中，有多少个能被2、3或5整除？
:::

::: exercise exr:sets-power-set-induction {level=3 lean=true}
换一种方法证明@prop:sets-power-set-size。设$A$有$n + 1$个元素，固定其中一个元素$a \in A$。把$A$的子集分成两组，一组含有$a$，另一组不含。证明每一组的成员数都和$\mathcal{P}(A \setminus \{a\})$一样多，由此推出$\lvert \mathcal{P}(A) \rvert = 2 \lvert \mathcal{P}(A \setminus \{a\}) \rvert$。第 7 章会用这一步做归纳证明。对有限集`s : Finset α`，Lean 的 Mathlib 中有相应的引理`Finset.card_powerset`。找出它，读一读它的陈述。
:::

::: exercise exr:sets-no-universal-set {level=4 source=vanheijenoort1967}
罗素1902年写给弗雷格的信[@vanheijenoort1967，第124至125页]表明，弗雷格的规则会导致矛盾。使用@sec:russell-paradox中的分离公理：对每个集合$A$和每个性质$P$，$\{x \in A \mid P(x)\}$都是一个集合。

1. 设$A$为一个集合，且设$R_A = \{x \in A \mid x \notin x\}$。证明$R_A \notin A$。
2. 由此可知，没有任何集合把所有集合都作为元素包含在内。
3. 证明：对于每一个集合$A$，都存在一个不属于$A$的集合，且当$A = \{\varnothing\}$时，找出这样一个集合。
4. 解释为什么所有单元素集合组成的集合不是一个集合。（证明：由它和集合的并，你能构造出所有集合组成的集合。）
:::

## 讨论一下

- 与同伴讨论为何$\{1, 2\} = \{2, 1\}$但$(1, 2) \neq (2, 1)$。找出日常生活中顺序重要的三个例子，以及顺序不重要的三个例子。
- 用一个装着小盒子的盒子，向朋友解释$\in$和$\subseteq$的区别。然后问朋友：$\varnothing \in \varnothing$成立吗？$\varnothing \subseteq \varnothing$成立吗？
- 讨论为什么用三个圆盘画成的维恩图能证明关于三个集合的定律，而四个圆盘不足以表示四个集合。试着画出四个集合的全部十六个区域。
- 用两个包含关系来教授$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$的证明。在每一步中，让对方说出所使用的逻辑定律或定义。
- 小项目：找一找图书馆或商店里用到的集合族，比如每层书架上的书，或每张清单上的物品。写出其中一些并集和交集，并找出两个不相交的集合。
