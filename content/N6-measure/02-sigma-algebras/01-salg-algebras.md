---
title: 哪些集合可以作为测度对象
---

第1章表明，$\mathbb{R}$的所有子集上不存在满足勒贝格三条规则的长度。因此，测度仅对某些集合赋予大小。本节探讨哪些集合族是足够好的：如果我们能测量某些集合，那么我们应当能够测量哪些其他集合？

## 一个实例解析

再看 $X = \{1, 2, \dots, 8\}$ 这个集合 @fig:salg-opening，它被分成三个单元 $A = \{1, 2, 3\}$、$B = \{4, 5\}$ 和 $C = \{6, 7, 8\}$。观察者只能看到某个点所在的单元，而不是这个点本身。她能判断一个点是否属于 $\{1, 2, 3, 4, 5\}$：如果该单元是 $A$ 或 $B$，它就属于。她不能判断它是否属于 $\{1, 2\}$，因为点 $2$ 和 $3$ 位于同一单元。她能判定的集合是单元的并。这样的集合一共有 $2^3 = 8$ 个，每个单元的选取方式对应一个：
$$ \emptyset, \quad A, \quad B, \quad C, \quad A \cup B, \quad A \cup C, \quad B \cup C, \quad X . $$
@fig:salg-opening右图中画出了这些集合，每个集合都连线到一个细胞多一个的集合。

这个集合族包含$X$。一个由单元格组成的集合，其补集是其余单元格的并；由单元格组成的集合的并的并，还是由单元格组成的集合的并。用文字说：如果观察者能判定$E$和$F$，她就能判定$E^c$和$E \cup F$。这些就是下一个定义中的规则。

## 代数与σ-代数

设$X$为一个集合。对于$E \subseteq X$，我们用$E^c = X \setminus E$表示$E$在$X$中的补集。

::: definition def:salg-algebra (集合的代数)
集合$X$的一族子集$\mathcal{A}$称为$X$上的 **集代数**，如果

1. $X \in \mathcal{A}$;
2. $E^c \in \mathcal{A}$ 每当 $E \in \mathcal{A}$；
3. $E \cup F \in \mathcal{A}$ 每当 $E, F \in \mathcal{A}$。
:::

从这三条规则可以推出其他结论。空集$\emptyset = X^c$属于$\mathcal{A}$。由数学归纳法，有限个成员的并$E_1 \cup \dots \cup E_n$是成员。由德摩根定律，$E \cap F = (E^c \cup F^c)^c$，所以有限交是成员，同样$E \setminus F = E \cap F^c$也是成员。

第一章的极限需要更多内容。极限 $f = \lim f_n$ 的集合 $\{f > 0\}$ 由可数多个集合 $\{f_n > t\}$ 构成，而函数的勒贝格和需要其在可数多个水平上的水平集。因此，我们要求可数并。

::: definition def:salg-sigma-algebra (σ-代数)
一个集合族 $\mathcal{A}$ 的 $X$ 的子集被称为在 $X$ 上的 **σ-代数**，如果

1. $X \in \mathcal{A}$;
2. 每当$E \in \mathcal{A}$时，$E^c \in \mathcal{A}$；
3. 每当$E_1, E_2, \dots \in \mathcal{A}$时，$\bigcup_{n=1}^\infty E_n \in \mathcal{A}$。

这对$(X, \mathcal{A})$构成一个**可测空间**，$\mathcal{A}$中的元素是$(X, \mathcal{A})$的**可测集**。
:::

字母 σ 是“sum”的缩写，这是“并”的旧称，如$\sigma$中的$\sum$。σ-代数是代数：对$n \ge 3$，取$E_1 = E$、$E_2 = F$和$E_n = \emptyset$即可。可数交也是成员，因为$\bigcap_n E_n = \left(\bigcup_n E_n^c\right)^c$。有限代数都是 σ-代数，因为其成员组成的序列只取有限多个值，所以其并是有限并。

可数并和可数交给出了极限所需的集合。下面是后面章节会用到的一个。设$E_1, E_2, \dots$为可测集。点$x$属于无穷多个$E_n$，当且仅当对每个$n$，存在$k \ge n$使$x \in E_k$。所以
$$ \{x : x \in E_k \text{ for infinitely many } k\} = \bigcap_{n=1}^\infty \bigcup_{k=n}^\infty E_k , $$
而且这个集合是可测的。集合$\bigcup_n \bigcap_{k \ge n} E_k$也是可测的，它是从某个下标起属于所有$E_k$的点组成的集合。

## 例子

::: example ex:salg-examples (四个σ-代数)
设$X$为一个集合。

1. 幂集 $\mathcal{P}(X)$，即 $X$ 的所有子集的集合，是一个 σ-代数。它是 $X$ 上最大的一个 σ-代数。
2. $\{\emptyset, X\}$是σ-代数，是$X$上的最小一个。
3. 设$X$是可数多个胞腔$P_1, P_2, \dots$的不相交并。对每个指标集$I$，对应一个并集$\bigcup_{i \in I} P_i$，这些并集构成一个σ-代数。此类并集的补集，是其余指标对应的并集；而若干此类并集的并集，等于把这些并集对应的指标集先取并后再取并集。@fig:salg-opening的集族就是三个胞腔的情形。
4. 设由满足$E$或$E^c$的集合$E \subseteq X$所组成的集族，这是一个σ-代数。它包含$X$，其补集$\emptyset$是可数的；它也对补集封闭，因为规则对$E$和$E^c$同样适用。设$E_1, E_2, \dots$是该集族中的成员。若它们都可数，则它们的并集也可数（@prop:card-countable-union）。若某个$E_m^c$可数，则$\left(\bigcup_n E_n\right)^c \subseteq E_m^c$可数。
:::

当$X$可数时，第四类是幂集。当$X = \mathbb{R}$时，它要小得多：区间$[0, 1]$不在其中，因为$[0, 1]$及其补集都是不可数的。

现在来看一个不是σ-代数的代数。设$X = (0, 1]$，令$\mathcal{E}$为有限个区间$(a, b]$之并的集族，其中$0 \le a \le b \le 1$，且$(a, a] = \emptyset$。

::: proposition prop:salg-intervals-algebra (区间的有限并)
集族$\mathcal{E}$是$(0, 1]$上的代数。它不是σ-代数。
:::

::: proof
集合$(0, 1]$属于$\mathcal{E}$，有限个成员的并集是有限个区间的并集。两个区间$(a, b]$与$(c, d]$的交集是区间$(\max(a, c), \min(b, d)]$，或为空集，因此$\mathcal{E}$中任意两个成员的交集仍是有限个区间的并集。$(a, b]$的补集是$(0, a] \cup (b, 1]$，是一个成员。因此$(a_1, b_1] \cup \dots \cup (a_n, b_n]$的补集是$n$个成员的交集，仍是一个成员。所以$\mathcal{E}$是一个代数。

对每个$k \ge 1$，设$E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$。这些区间两两不相交，且在$E_{k+1}$与$E_k$之间有空隙$\left(\frac1{2k+2}, \frac1{2k+1}\right]$，如图@fig:salg-not-sigma所示。假设$U = \bigcup_k E_k$是$n$个区间$I_1, \dots, I_n$的并集。每个$I_j$都在$U$内，因此不与空隙相交，所以每个$I_j$都落在某个$E_k$内。于是这$n$个区间至多与$n$个集合$E_k$相交，所以它们覆盖不了$U$。故$U \notin \mathcal{E}$。
:::

::: figure fig:salg-not-sigma {fig=n6-salg-not-sigma width=0.9}
区间$E_k = \left(\frac1{2k+1}, \frac1{2k}\right]$的并集$E_1 \cup \dots \cup E_n$（其中$n = 1, 2, 3, 6$），以及最下方的全部并集。每个有限并都是代数$\mathcal{E}$的成员。全部并集有无穷多个部分堆聚在$0$处，没有任何有限个区间能表示它。
:::

因此，可数可加性（极限所需的规则）甚至无法对$\mathcal{E}$中的所有序列陈述。第三章把长度从$\mathcal{E}$推广到σ-代数上。下一节找出包含给定集族（例如$\mathcal{E}$）的最小σ-代数。

::: check chk:salg-algebras
1. 设$X = \{1, 2, 3, 4\}$。$\{\emptyset, \{1\}, \{2, 3, 4\}, X\}$是一个代数吗？$\{\emptyset, \{1\}, \{2\}, X\}$呢？
2. 证明：若代数$\mathcal{A}$对递增序列$E_1 \subseteq E_2 \subseteq \dots$的并封闭，则它是σ-代数。
3. 设$X = \mathbb{N}$。有限集及其补集构成的集族是代数吗？是σ-代数吗？
:::
