---
title: 随机顺序
---

随机对象不必是一个着色。有限集的一个均匀随机顺序，即一个随机排列，有一个简单性质：它在任何固定子集上诱导的顺序仍然是均匀的。本节两次用到它，一次用于一对集合的定理，一次用于图中的独立集。

## 集合对

假设我们有一对对有限集$(A_1, B_1), \dots, (A_h, B_h)$，其中对每个$i$有$A_i \cap B_i = \emptyset$，且对所有$i \ne j$有$A_i \cap B_j \ne \emptyset$。当$|A_i| = a$且对所有$i$有$|B_i| = b$时，能有多少对？取$\{1, \dots, a + b\}$的任意一个$a$元子集$A$及其补集$B$。这$\binom{a+b}{a}$对都符合条件，因为$A_i \cap B_j = \emptyset$意味着$A_i \subseteq A_j$，而对同样大小的集合，这意味着$i = j$。Bollobás 证明了没有集合族能做得更好[@bollobas1965]。

::: theorem thm:fmm-set-pairs (博尔拉博) {lean="none: the random-permutation proof is long, and Mathlib does not have the theorem"}
设$(A_1, B_1), \dots, (A_h, B_h)$为有限集的配对，满足$|A_i| = a$和$|B_i| = b$对所有$i$成立。若$A_i \cap B_j = \emptyset$当且仅当$i = j$，则
$$
h \le \binom{a + b}{a}.
$$
:::

::: proof
设$V$是所有集合$A_i$和$B_i$的并集，并对$V$取一个均匀随机的顺序。设$E_i$为事件：在这个顺序中，$A_i$的每个元素都排在$B_i$的每个元素之前。

顺序在$a + b$的$A_i \cup B_i$元素上诱导出一个均匀顺序，这些元素互不相同，因为$A_i \cap B_i = \emptyset$。在这些$(a + b)!$种顺序中，有$a! \, b!$种将$A_i$排在第一位。所以
$$
\mathbb{P}(E_i) = \frac{a! \, b!}{(a + b)!} = \binom{a + b}{a}^{-1}.
$$
接下来，事件$E_i$是互斥的。设$i \ne j$，并选择$x \in A_i \cap B_j$和$y \in A_j \cap B_i$。若$E_i$成立，则$x \in A_i$发生在$y \in B_i$之前。若$E_j$成立，则$y \in A_j$发生在$x \in B_j$之前。两者不能同时成立。

设$X$为事件$E_i$发生的次数。则每种结果中都有$X \le 1$，因此$\mathbb{E} X \le 1$。由@eq:fmm-mean-count得，
$$
\frac{h}{\binom{a+b}{a}} = \sum_{i=1}^{h} \mathbb{P}(E_i) = \mathbb{E} X \le 1.
$$
:::

这里的方法方向相反。我们知道计数处处至多为1，此时均值则能界事件的数量。@fig:fmm-set-pairs给出了一个精确的例子，其中包含$a = 2$和$b = 1$。

::: figure fig:fmm-set-pairs {fig=d4-fmm-set-pairs width=0.9}
$A_i = \{1, 2, 3\} \setminus \{i\}$与$B_i = \{i\}$对应$i = 1, 2, 3$，以及$\{1, 2, 3\}$的六种顺序。在每种顺序中，事件$E_i$——$A_i$全部出现在$B_i$全部之前——恰好对一个$i$成立，即最后一个元素。每个$E_i$在6种顺序中出现2次，因此$\mathbb{P}(E_i) = 1/3 = \binom{3}{2}^{-1}$。
:::

证明从未使用过所有$A_i$都具有同一尺寸这一事实。如果$|A_i| = a_i$和$|B_i| = b_i$，同样的论证也成立。
$$
\sum_{i=1}^{h} \binom{a_i + b_i}{a_i}^{-1} \le 1.
$$ {#eq:fmm-lym}
D7 给出了集合族的若干推论，其中包括 LYM 不等式和 Sperner 定理。

## 用随机顺序找独立集

Caro-Wei 界（@thm:tur-caro-wei）指出，图$G$至少有一个大小为
$$
\sum_{v \in V(G)} \frac{1}{\deg v + 1}
$$
的独立集，即 Caro-Wei 界。它用顶点的随机顺序给出了证明。

取$V(G)$的一个均匀随机顺序。设$I$为排在所有邻居之前的顶点组成的集合。两个相邻顶点不可能都排在对方之前，所以$I$是独立集。顶点$v$属于$I$，当且仅当它在自己的闭邻域的$\deg v + 1$个顶点中排第一。这些顶点上的顺序是均匀的，所以$\mathbb{P}(v \in I) = 1/(\deg v + 1)$。由@eq:fmm-mean-count，
$$
\mathbb{E}|I| = \sum_{v} \frac{1}{\deg v + 1},
$$
再由@prop:dp-first-moment可知，某个顺序给出一个至少这么大的独立集。

::: check chk:fmm-set-pairs
1. 在$\{1, \dots, 6\}$的随机顺序中，$1$和$2$都排在$3$、$4$和$5$之前的概率是多少？
2. 检验@fig:fmm-set-pairs中的三对集合是否满足@thm:fmm-set-pairs的条件。
3. 循环$C_5$的 Caro-Wei 界是多少？$\alpha(C_5)$是多少？
:::
