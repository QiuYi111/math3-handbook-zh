---
title: 本章小结
---

- 集合是若干对象组成的整体，这些对象叫做它的元素；$x \in A$表示$x$是$A$的元素（@def:set）。我们可以列出元素，也可以用性质来定义一个集合，如$\{x \in A \mid P(x)\}$。空集$\varnothing$没有元素。
- $A \subseteq B$是指$A$的每个元素都在$B$中（@def:subset）。要证明它，任取一个$x \in A$，证明$x \in B$。只要找到$A$中一个不在$B$里的元素，就能证明它不成立。空集是任何集合的子集。
- 两个集合相等当且仅当它们含有相同的元素。因此$A = B$当且仅当$A \subseteq B$和$B \subseteq A$（@prop:extensionality），元素的顺序和重复不会改变一个集合。
- 并集$A \cup B$、交集$A \cap B$和差集$A \setminus B$分别对应“或”“和”“且非”。$A^{c}$是$U$的补集，即$U \setminus A$。维恩图把它们画成区域。
- 集合的定律源自逻辑的定律：交换律、结合律和分配律（@prop:distributive-sets）以及德摩根定律（@thm:de-morgan-sets）。我们通过元素追踪或一系列等价关系来证明它们。反例可以驳斥一个错误的定律。
- 一族集合$(A_i)_{i \in I}$的并集包含某个$A_i$的元素，交集包含所有$A_i$的元素。对于区间，有$\bigcup_{n \geq 2} (\tfrac1n, 1] = (0, 1]$和$\bigcap_{n \geq 1} (0, \tfrac1n) = \varnothing$。
- 幂集$\mathcal{P}(A)$是$A$的所有子集组成的集合；有$n$个元素的集合有$2^n$个子集。笛卡尔积$A \times B$是有序对$(a, b)$组成的集合，并且$\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$。
- 不是每个性质都能确定一个集合：不存在一个集合，它恰好由所有满足$x$的$x \notin x$组成（@thm:russell）。我们只能在已有的集合$A$内构造$\{x \in A \mid P(x)\}$，就像策梅洛公理那样；或者像 Lean 那样，给每个对象一个类型。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\in$| 属于，例如$x \in A$ |@sec:sets-and-elements |
| $\notin$ | 不属于，例如$x \notin A$ | @sec:sets-and-elements |
| $\{x \in A \mid P(x)\}$ | $A$ 中满足条件 $P$ 的所有元素 $x$ 组成的集合 | @sec:sets-and-elements |
| $\varnothing$ | 空集，不含任何元素的集合 | @sec:sets-and-elements |
| $\lvert A \rvert$ | 有限集合的元素个数 $A$ | @sec:sets-and-elements |
| $\subseteq$ | 是子集，例如 $A \subseteq B$，即$A$的每个元素都属于$B$ | @sec:subsets-and-equality |
| $\subsetneq$ | 是真子集，例如 $A \subsetneq B$ | @sec:subsets-and-equality |
| $A \cup B$ | $A$与$B$的并集 | @sec:set-operations |
| $A \cap B$ | $A$与$B$的交集 | @sec:set-operations |
| $A \setminus B$ | $A$与$B$的差，$A$中不在$B$中的元素 | @sec:set-operations |
| $A^{c}$ | 全集中的$A$的补集 | @sec:set-operations |
| $\bigcup_{i} A_i$ | 一个索引族集合的并集 | @sec:indexed-families |
| $\bigcap_{i} A_i$ | 一个索引族集合的交集 | @sec:indexed-families |
| $\mathcal{P}(A)$ | $A$的幂集，即其所有子集组成的集合 | @sec:power-sets-and-products |
| $A \times B$ | $A$与$B$的笛卡尔积，即所有有序对组成的集合 | @sec:power-sets-and-products |
