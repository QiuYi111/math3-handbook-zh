---
title: 并集、交集和差集
---

从两个集合中可以构造出新的集合。再次取12和18的因数集合@fig:sets-opening：
$$ A = \{1, 2, 3, 4, 6, 12\}, \qquad B = \{1, 2, 3, 6, 9, 18\} . $$
我们可以收集至少在一个集合中的数、在两个集合中的数，或者在$A$中但不在$B$中的数。这三个新集合分别对应第一章中的三个连接词：“或”、“和”以及“和非”。

::: definition def:union (并集)
两个集合$A$和$B$的**并集**，是所有在$A$中或在$B$中的对象组成的集合：
$$ A \cup B = \{x \mid x \in A \text{ or } x \in B\} . $$
:::

::: definition def:intersection (交集)
两个集合$A$和$B$的**交集**，是所有既在$A$中又在$B$中的对象组成的集合：
$$ A \cap B = \{x \mid x \in A \text{ and } x \in B\} . $$
如果两个集合没有公共元素，即$A \cap B = \varnothing$，就称它们是**不相交**的。
:::

::: definition def:set-difference (差集)
两个集合$A$和$B$的**差集**，是$A$中不在$B$中的元素组成的集合：
$$ A \setminus B = \{x \in A \mid x \notin B\} . $$
:::

把$A \cup B$读作“$A$并$B$”，把$A \cap B$读作“$A$交$B$”，把$A \setminus B$读作“$A$减$B$”。对于12和18的因数，
$$ A \cup B = \{1, 2, 3, 4, 6, 9, 12, 18\}, \quad A \cap B = \{1, 2, 3, 6\}, \quad A \setminus B = \{4, 12\}, \quad B \setminus A = \{9, 18\} . $$
集合$A \setminus B$不是集合$B \setminus A$，因此两个集合的顺序对差集有影响。对于并集和交集，顺序无关紧要：$A \cup B = B \cup A$和$A \cap B = B \cap A$。

::: pitfall pit:sets-inclusive-or
在数学中，“或”总是包含“两者都”的情况。所以$A \cup B$包含$A \cap B$的所有元素：在上面的例子中，6在$A \cup B$中，而且只列一次。日常说话中，“茶还是咖啡？”常常指“二选一，不能都要”。数学中只有明确说“恰好一个”时，才用这种排他的意思。
:::

::: example ex:sets-interval-operations (区间的运算)
设$I = [0, 2]$，$J = [1, 3]$。数$x$在$I \cup J$中，当且仅当$0 \leq x \leq 2$或$1 \leq x \leq 3$，而这恰好就是$0 \leq x \leq 3$。所以$I \cup J = [0, 3]$。同样地，$I \cap J = [1, 2]$，$I \setminus J = [0, 1)$，$J \setminus I = (2, 3]$。在$I \setminus J$中，端点1被去掉，因为$1 \in J$。区间$[0, 1)$和$[1, 2]$不相交，它们的并集是$[0, 2]$。
:::

## 韦恩图与补集

在许多问题中，所有集合都是某个固定集合的子集。在关于整数的问题中，这个集合是$\mathbb{Z}$，而在关于平面内点的问题中，它是平面。

::: definition def:complement (补集)
设$U$为问题的**全集**，设$A \subseteq U$。$A$的**补集**是$U$中不在$A$中的元素组成的集合：
$$ A^{c} = U \setminus A = \{x \in U \mid x \notin A\} . $$
:::

::: lean def:complement
:::

维恩图把$U$画成一个矩形，把集合画成矩形里的圆。图中的点代表一个可能的元素，涂色的区域代表我们构造的集合。@fig:venn-two展示了这四种运算。

::: figure fig:venn-two {fig=f1-venn-two width=1.0}
两个集合$A$和$B$在全集$U$上的运算。（a）并集。（b）交集。（c）差集$A \setminus B$：集合$A$中位于集合$B$外部的部分。（d）集合$A$的补集：集合$U$中位于集合$A$外部的部分。
:::

补集取决于全集。若 $U = \mathbb{Z}$，则 $\mathbb{N}$ 的补集是负整数集合 $\{-1, -2, -3, \dots\}$。若 $U = \mathbb{R}$，则 $\mathbb{N}$ 的补集包含 $\tfrac12$、$\pi$ 以及所有不是自然数的其他实数。所以我们总是先说明 $U$ 是什么。对每个 $A \subseteq U$，有两条事实成立：$(A^{c})^{c} = A$，因为“不在 $A$ 中”的否定就是“在 $A$ 中”；并且当 $B \subseteq U$ 时，$A \setminus B = A \cap B^{c}$。

## 三个集合

有三个集合 $A$、$B$ 和 $C$ 时，全集 $U$ 中的每个元素有八种可能的情况：属于或不属于 $A$，属于或不属于 $B$，属于或不属于 $C$，并且这三种可能共有 $2 \cdot 2 \cdot 2 = 8$ 种组合。用三个圆画出的维恩图把 $U$ 分成八个区域，每个区域对应一种情况，如@fig:venn-three所示。我们用这些运算从 $A$、$B$ 和 $C$ 作出的每一个集合，都是这八个区域中某几个的并集。

::: figure fig:venn-three {fig=f1-venn-three width=0.5}
全集 $U$ 中的三个集合把它分成八个区域：1、2、3 各属于恰好一个集合，4、5、6 各属于恰好两个集合，7 属于全部三个集合（阴影部分），8 哪个集合都不属于。
:::

例如，$A \cap B$包含区域4和区域7，而$(A \cap B) \setminus C$是区域4。集合$A \cup B \cup C$包含区域1到区域7，其补集是区域8。这里我们写出了$A \cup B \cup C$而不使用括号。下一节将说明$(A \cup B) \cup C = A \cup (B \cup C)$，因此括号并不重要。

::: check chk:sets-operations
1. 设 $U = \{1, 2, \dots, 10\}$、$A = \{1, 2, 3, 4, 5\}$ 和 $B = \{2, 4, 6, 8, 10\}$。求 $A \cup B$、$A \cap B$、$A \setminus B$、$B \setminus A$ 和 $A^{c}$。
2. 求 $(0, 5) \cap [3, 8)$ 和 $(0, 5) \setminus [3, 8)$。
3. @fig:venn-three的哪些区域构成$A \setminus (B \cup C)$？哪些区域构成$(A \cup B) \cap C$？
:::
