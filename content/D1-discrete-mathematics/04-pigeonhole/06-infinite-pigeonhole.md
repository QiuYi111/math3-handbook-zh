---
title: 无限鸽笼原理
---

把无穷多个物体放入有限个盒子中，则至少有一个盒子包含无穷多个物体。这是该原理的无穷形式。它不涉及计数，但其形式与@thm:pigeonhole相同，并且它是第14章拉姆齐理论的第一步。

::: theorem thm:pigeonhole-infinite (无限抽屉原理)
设$A$为无限集，$B$为有限集，$f : A \to B$为一个函数。则某个纤维$f^{-1}(b)$（其中$b \in B$）是无限的。
:::

::: lean thm:pigeonhole-infinite
:::

这就是**无限鸽笼原理**。换句话说：有限个有限集合的并集是有限的。

::: proof
假设每条纤维$f^{-1}(b)$都是有限的。这些纤维互不相交，且它们的并集是$A$，因此由@thm:sum-rule可知，集合$A$是有限的，且有$\lvert A \rvert = \sum_{b \in B} \lvert f^{-1}(b) \rvert$。这与假设$A$是无限的矛盾。
:::

证明并未说明哪条纤维是无限的，而且通常没有人知道。写出$\pi = 3.14159\ldots$的小数数字。小数的位数有无穷多个，数字只有十个，因此某个数字在无穷多个数位上出现。由于$\pi$是无理数，其小数展开不会以重复块结束，所以至少有两个数字出现无穷多次。但至今无人证明数字7出现无穷多次。Mathlib将@thm:pigeonhole-infinite表述为`Finite.exists_infinite_fiber`。

对于数列，该定理的内容如下。

::: corollary cor:pig-constant-subsequence (一个常数子列)
设$(a_n)_{n \ge 1}$是一个仅取有限多个值的序列。则$(a_n)$包含一个常值子列。
:::

::: proof
将@thm:pigeonhole-infinite应用于从正整数到有限值集合的映射$n \mapsto a_n$。某个值$v$具有无穷纤维$\{n_1 < n_2 < n_3 < \cdots\}$，而$a_{n_1}, a_{n_2}, \dots$是一个所有项都等于$v$的子列。
:::

::: lean cor:pig-constant-subsequence
:::

## 无穷单调子列

Erdős-Szekeres 定理有一个无穷形式。它的证明反复使用@thm:pigeonhole-infinite，这种重复使用正是第14章无限拉姆齐定理的模式。

::: proposition prop:pig-infinite-monotone (无穷单调子列)
每一个实数序列$(a_n)_{n \ge 1}$都包含一个严格递增的子列，或一个不递增的子列。
:::

::: proof
对于下标$i < j$，若$a_i < a_j$，则称数对$(i, j)$为“向上”；若$a_i \ge a_j$，则称其为“向下”。我们逐步选取下标$i_1 < i_2 < \cdots$和无限集$S_0 \supseteq S_1 \supseteq \cdots$。

从$S_0 = \{1, 2, 3, \dots\}$开始。在第$k \ge 1$步，令$i_k$为$S_{k-1}$的最小元素。对于$S_{k-1}$中每个满足$j > i_k$的$j$，数对$(i_k, j)$都有“向上”或“向下”的颜色。这给出了一个从无限集到两色集合的映射。由@thm:pigeonhole-infinite可知，有一种颜色（记作$c_k$）对应的纤维是无限的，我们令$S_k$为该纤维。于是$S_k \subseteq S_{k-1}$，$S_k$中的所有元素都大于$i_k$，并且对每个$j \in S_k$，数对$(i_k, j)$的颜色都是$c_k$。

由于对$l > k$有$i_l \in S_{l-1} \subseteq S_k$，所以对$k < l$中的每一对$(i_k, i_l)$，其颜色都是$c_k$：颜色只取决于第一个下标。现在对映射$k \mapsto c_k$再次应用@thm:pigeonhole-infinite。某种颜色$c$是无穷多个$k$对应的颜色$c_k$，不妨设这些下标为$k_1 < k_2 < \cdots$。如果$c$是向上的，则$a_{i_{k_1}} < a_{i_{k_2}} < \cdots$；如果$c$是向下的，则$a_{i_{k_1}} \ge a_{i_{k_2}} \ge \cdots$。
:::

::: lean prop:pig-infinite-monotone
:::

N1第3章用“峰”证明了同一件事，所谓“峰”是指不小于其后所有项的项，并把这一事实用于波尔查诺-魏尔斯特拉斯定理。这里的证明只用到两项之间的大小比较，不涉及实数上的其他顺序关系，因此它对任何“给每一对对象染上两种颜色之一”的规则都成立。这就是关于数对的无限拉姆齐定理，第14章用同样的步骤证明它。

@thm:erdos-szekeres是这一命题带界的有限形式：$rs + 1$项就足够。无穷形式则没有界可写。在第14章，两种形式在拉姆齐数中再次汇合。

::: check chk:pig-infinite
1. 证明：在任意无穷多个整数中，有无穷多个除以7的余数相同。
2. 当$B$是无限集时，@thm:pigeonhole-infinite是否成立？请举一个例子。
3. 对$a_n = (-1)^n/n$按@prop:pig-infinite-monotone的证明做三步。会得到哪些颜色$c_1, c_2, c_3$？该证明给出哪一个单调子列？
:::
