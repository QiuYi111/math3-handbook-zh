---
title: 集合的指标族
---

两个集合的并集推广到三个集合，由@prop:sets-basic-laws可知括号无关紧要。我们常常需要同时对许多集合求并，甚至对无限多个集合求并。我们为每个集合赋予一个下标名称，如$A_1, A_2, A_3, \dots$，然后形成所有集合的并。

::: definition def:indexed-union (族的并集与交集)
设 $I$ 是一个集合，对每个 $i \in I$，设 $A_i$ 是一个集合。这些集合 $A_i$ 组成一个**索引族** $(A_i)_{i \in I}$，它的索引集是 $I$。这个族的并集和交集分别是
$$ \bigcup_{i \in I} A_i = \{x \mid x \in A_i \text{ for some } i \in I\}, \qquad \bigcap_{i \in I} A_i = \{x \mid x \in A_i \text{ for all } i \in I\} . $$
对于交集，我们要求$I$非空。
:::

族的并集对应量词“存在”，交集对应量词“对所有”，见第二章。当 $I = \{1, 2\}$ 时，这个族的并集是 $A_1 \cup A_2$，交集是 $A_1 \cap A_2$。所以这个定义推广了 @sec:set-operations 中的运算。当 $I = \{1, 2, 3, \dots\}$ 时，我们也写作 $\bigcup_{n=1}^{\infty} A_n$ 和 $\bigcap_{n=1}^{\infty} A_n$。上面的符号 $\infty$ 只表示下标取遍所有正整数。

为什么求交集时需要 $I \neq \varnothing$？如果 $I$ 是空集，那么命题“对所有 $i \in I$，$x \in A_i$”对每一个对象 $x$ 都成立，这叫做空真。这时交集会包含所有对象，而@sec:russell-paradox说明这样的全体对象不能构成集合。

::: example ex:sets-finite-family (三集合族)
设 $A_1 = \{1, 2\}$、$A_2 = \{2, 3, 4\}$ 和 $A_3 = \{3, 4, 5, 6\}$，组成一个族，索引集为 $I = \{1, 2, 3\}$。并集是 $\{1, 2, 3, 4, 5, 6\}$。交集是空集：没有哪个数同时属于这三个集合。不过族中任意两个相邻的集合都有公共元素，如 $A_1 \cap A_2 = \{2\}$ 和 $A_2 \cap A_3 = \{3, 4\}$。一个数要进入交集，必须通过每一道检验。
:::

## 一族区间

::: example ex:sets-union-intervals (区间的并集)
对 $n = 2, 3, 4, \dots$，设 $A_n = (\tfrac1n, 1]$。我们断言
$$ \bigcup_{n=2}^{\infty} \left(\tfrac1n, 1\right] = (0, 1] . $$
@fig:indexed-union画出了最初的几个区间。它们不断向左扩大，但始终不会到达 0。

先证包含关系 $\subseteq$。设 $x$ 属于这个并集。那么对某个 $n \geq 2$，$x \in (\tfrac1n, 1]$ 成立。所以 $0 < \tfrac1n < x \leq 1$，从而 $x \in (0, 1]$。

再证包含关系 $\supseteq$。设 $x \in (0, 1]$。那么 $1/x$ 是一个正实数，因此存在整数 $n$，使得 $n \geq 2$ 且 $n > 1/x$。于是 $\tfrac1n < x$，所以 $x \in (\tfrac1n, 1] = A_n$，即 $x$ 属于这个并集。0 不属于任何 $A_n$，所以并集中没有 0。
:::

::: figure fig:indexed-union {fig=f1-indexed-union width=0.9}
区间 $A_n = (\tfrac1n, 1]$ 对应 $n = 2$ 到 $8$，每个区间都是左端开、右端在 1 处闭。最下面的一条横条是所有这些区间对所有 $n \geq 2$ 取并的结果，即区间 $(0, 1]$，左端在 0 处开。
:::

证明用到了实数的一个事实：对每个实数$t$，都有一个整数$n > t$。这个事实叫做阿基米德性质。你在学校里就学过它，而实数这一卷从$\mathbb{R}$的公理出发证明了它。

::: example ex:sets-intersection-intervals (空交集)
对于$n = 1, 2, 3, \dots$设$B_n = (0, \tfrac1n)$。我们断言
$$ \bigcap_{n=1}^{\infty} \left(0, \tfrac1n\right) = \varnothing . $$
假设某个$x$在交集中。那么$x \in B_1$，所以$x > 0$。取一个整数$n > 1/x$。于是$\tfrac1n < x$，所以$x \notin B_n$，这样$x$其实并不在交集中。这产生矛盾，所以交集为空。
:::

@fig:indexed-intersection展示了这些条形$B_n$。每个正数都会在某个位置脱离这些条形：数$x = 0.3$在$B_1$、$B_2$和$B_3$中，但不在$B_4 = (0, 0.25)$中。把它和这个集族的有限部分比较一下。对每个$N$，交集$B_1 \cap \dots \cap B_N$是$B_N = (0, \tfrac1N)$，不为空。所以这个集族的每个有限部分都有非空交集，而整个集族的交集是空的。

::: figure fig:indexed-intersection {fig=f1-indexed-intersection width=0.9}
这些区间$B_n = (0, \tfrac1n)$，其中$n = 1$取到$7$，两端都是开的。位于$x = 0.3$的虚线与$B_1$、$B_2$和$B_3$相交，但不与$B_4$相交，因为$\tfrac14 < 0.3$。没有任何数出现在所有条形中。
:::

## 集合族上的德摩根定律

@sec:set-algebra的定律可以推广到集合族。下面是德摩根定律。它们的证明用第二章中量词的否定，代替了关于“与”和“或”的德摩根定律。

::: proposition prop:sets-de-morgan-families (集合族上的德摩根定律)
设$(A_i)_{i \in I}$是全集$U$的一族子集，其中$I \neq \varnothing$。那么
$$ \Bigl(\bigcup_{i \in I} A_i\Bigr)^{c} = \bigcap_{i \in I} A_i^{c} \quad\text{and}\quad \Bigl(\bigcap_{i \in I} A_i\Bigr)^{c} = \bigcup_{i \in I} A_i^{c} . $$
:::

::: proof
对每个$x \in U$，命题$x \notin \bigcup_i A_i$的意思是“不存在$i$使得$x \in A_i$”。根据第二章的否定规则，它等价于“对所有$i$，$x \notin A_i$”，也就是$x \in \bigcap_i A_i^{c}$。第二个定律同样可以由“对所有”的否定得到。
:::

::: lean prop:sets-de-morgan-families
:::

索引集可以是任意集合，不一定是整数集合。对于每一个实数$r$，直线$L_r = \{(x, y) \in \mathbb{R}^2 \mid y = x + r\}$是一组点，而$(L_r)_{r \in \mathbb{R}}$是以$\mathbb{R}$为索引集的族。该族的并集是整个平面，且族中不同的两条直线互不相交。第五章说明，一个族是从索引集到集合的函数。

::: check chk:sets-families
1. 设$A_n = \{n, n + 1\}$，其中$n \in \mathbb{N}$。求$\bigcup_{n \in \mathbb{N}} A_n$和$A_3 \cap A_4$。
2. 求 $\bigcup_{n=1}^{\infty} [0, n]$ 和 $\bigcap_{n=1}^{\infty} [0, \tfrac1n]$。
3. 为什么第2部分的交集不为空，而@ex:sets-intersection-intervals的交集为空？
:::
