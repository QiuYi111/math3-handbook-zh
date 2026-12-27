---
title: 脱殊滤子
---

同一个集合$b$可以来自许多条件序列。本节把序列换成圈定$b$的*所有*条件构成的集合。

## 从集合到滤子

取$b = \{0, 2, 3\}$及其函数$g: \omega \to 2$，满足$g(k) = 1$当且仅当$k \in b$。在$\operatorname{Fn}(\omega, 2)$中，对$b$成立的条件构成集合$G_b = \{p : p \subseteq g\}$。例如，$\{(0, 1), (1, 0)\} \in G_b$且$\{(1, 1)\} \notin G_b$。集合$G_b$有三个性质。什么都不说的条件是成立的。如果$p$对$b$成立，那么每个更弱的条件都对$b$成立。如果$p$和$q$都对$b$成立，那么$p \cup q$也对$b$成立。

::: definition def:fpos-generic (滤子与脱殊滤子)
设$\mathbb{P}$为一个力迫偏序集。$\mathbb{P}$上的*滤子*是满足下列条件的集合$G \subseteq \mathbb{P}$：

1. $\mathbb{1} \in G$;
2. 如果$p \in G$和$p \le q$，那么$q \in G$；
3. 如果$p, q \in G$，则存在一个$r \in G$，满足$r \le p$和$r \le q$。

设$\mathcal{D}$是$\mathbb{P}$的一族稠密子集。如果对每个$D \in \mathcal{D}$都有$G \cap D \ne \emptyset$，就称滤子$G$是*$\mathcal{D}$-脱殊的*。

设$M$是ZFC的一个传递模型，且$\mathbb{P} \in M$。在$\mathbb{P}$上、相对于$M$的**脱殊滤子**，是$\mathbb{P}$上的一个滤子$G$，使得对每个满足$D \in M$的$\mathbb{P}$的稠密子集$D$，都有$G \cap D \ne \emptyset$。我们也说$G$在$M$上是$\mathbb{P}$-脱殊的。
:::

@fig:fpos-filter展示了第二和第三个性质。注意，公共扩张$r$必须*在*$G$中。因此，滤子中任意两个元素都相容，且滤子与每个反链至多有一个公共元素。

::: figure fig:fpos-filter {fig=f9-fpos-filter width=0.8}
一个用颜色表示的滤子。有$p$和$q$时，它包含二者的公共扩张$r$；有$r$时，它包含$r$之上的所有元素。条件$s$和$t$不在滤子中：$s$与$r$不相容；而$t$比$r$更强，但没有任何条件要求它。
:::

你在F3中已经知道“滤子”这个词。集合$S$（@def:club-filter）上的集合滤子，就是在$S$的非空子集构成的偏序集上的滤子，该偏序集按包含关系排序，最大元素为$S$。

## 模型能看到什么

在本章其余部分，$M$是ZFC的一个可数传递模型。和第1.7节一样，这指的是它是某个有限公理列表中公理的一个模型，这个列表足够长，足以支持论证（@rem:absm-finite-list）。偏序集$\mathbb{P}$及其序关系都是$M$的元素。

“$D$是稠密的”有两种读法：在$\mathbf{V}$中为真，或在$M$中为真。对$D \in M$而言，两者相同。事实上，“$D$在$\mathbb{P}$中是稠密的”这个命题的公式是$\forall p \in \mathbb{P}\ \exists d \in D\ (d \le p)$，其中$d \le p$表示有序对$(d, p)$属于该关系。所有量词都有界，所以这是一个$\Delta_0$公式，并且由@thm:absm-delta-zero和@prop:absm-basic-notions可知它对$M$是绝对的。同样，“力迫偏序集”、“相容”、“反链”、“极大反链”（用@lem:fpos-maximal-antichain的第2部分）、“预稠密”、“开集”和“滤子”这些概念都是绝对的。但稠密集的*全体*不是。模型只有$\mathbb{P}$的可数多个稠密子集，而$\mathbf{V}$可能有更多。

$\operatorname{Fn}(I, J)$在$M$中吗？设$I, J \in M$。$I \times J$的每个有限子集都在$M$中，因为$M$对二元组封闭，也对两个集合的并封闭。所以$M$和$\mathbf{V}$有相同的有限部分函数，且$\operatorname{Fn}(I, J)^M = \operatorname{Fn}(I, J)$。对$\kappa > \omega$，这通常不成立：$\operatorname{Fn}(I, J, \kappa)^M$只包含那些属于$M$的小部分函数。

## 存在性

::: lemma lem:fpos-rasiowa-sikorski (拉肖瓦-西科尔斯基)
设$\mathbb{P}$为一个力迫偏序集，设$p \in \mathbb{P}$，设$D_0, D_1, D_2, \dots$为$\mathbb{P}$的稠密子集。则存在$\mathbb{P}$上的滤子$G$，满足$p \in G$，且对每个$n$都有$G \cap D_n \ne \emptyset$。
:::

这就是**拉肖瓦-西科尔斯基引理**。证明就是第4.1节的构造。

::: proof
设$p_0 = p$。若已选定$p_n$，则选取$p_{n + 1} \in D_n$，满足$p_{n + 1} \le p_n$。这是可行的，因为$D_n$是稠密的。连续无穷多次选择需要依赖选择原理（@def:cho-dependent-choice）。若$\mathbb{P}$是可数的，就在$\mathbb{P}$的一个固定列表中取第一个合适的条件，无需选择。得到$p = p_0 \ge p_1 \ge p_2 \ge \cdots$。设$G = \{q \in \mathbb{P} : p_n \le q \text{ for some } n\}$。则$p \in G$，且$p_{n + 1} \in G \cap D_n$。集合$G$包含$\mathbb{1}$，并且向上封闭，因为$\le$是传递的。若$p_m \le q$和$p_n \le q'$满足$m \le n$，则$p_n \le p_m \le q$，所以$p_n$是$q$和$q'$在$G$中的公共扩张。
:::

::: corollary cor:fpos-generic-exists (脱殊滤子存在)
设$M$是ZFC的一个可数传递模型，设$\mathbb{P} \in M$为一个力迫偏序集，设$p \in \mathbb{P}$。则存在$\mathbb{P}$上在$M$上的脱殊滤子$G$，满足$p \in G$。
:::

::: proof
由$\mathbb{P}$的稠密子集构成、且属于$M$的那些集合整体是$M$的子集，所以是可数的。把它们列成$D_0, D_1, \dots$，并使用@lem:fpos-rasiowa-sikorski。
:::

列表 $D_0, D_1, \dots$存在于 $\mathbf{V}$中，一般不在 $M$中。因此该证明并未说明 $G$在 $M$中，通常也并不在。

::: example ex:fpos-run (五个要求)
我们在$\operatorname{Fn}(\omega, 2)$中讨论下面五个稠密集$D_1, \dots, D_5$：

1. 数字3属于定义域。
2. 数值1出现在位置$\ge 5$。
3. 值1、1、0连续出现在三个位置。
4. 该条件不是偶数集合的函数的一部分。
5. 数值 0 出现的次数与数值 1 相同。

我们把一个条件写成一串符号，没有取值的位置用点表示。这一串如@fig:fpos-run所示。

| $n$ | $p_n$ | 为什么 |
|---|---|---|
| 0 | $\emptyset$ | 起点 |
| 1 | ${\cdot}{\cdot}{\cdot}0$ | 3 在定义域内 |
| 2 | ${\cdot}{\cdot}{\cdot}0{\cdot}1$ | 5 时的值是 1 |
| 3 | $1100{\cdot}1$ | 块 1, 1, 0 从位置 0 开始 |
| 4 | $1100{\cdot}1$ | 无需操作：在 1 处的值是 1，而 1 不是偶数 |
| 5 | $110001$ | 0 出现三次，1 也出现三次 |

集合$D_5$不是开集，因此后续步骤可能会破坏平衡。但这无关紧要：滤子仍包含$p_5$。
:::

::: figure fig:fpos-run {fig=f9-fpos-run width=0.95}
一个递减的条件序列进入五个稠密集。$D_k$行中的条形覆盖了处于$D_k$且在$p_k$处有环标记的条件。前四个集合是开集，因此该序列保留在其中。集合$D_5$不是开集：$p_2$在其中，而$p_3$不在其中。
:::

::: example ex:fpos-misses-one (三个稠密集，以及第四个集合)
设 $r = \{(0, 1), (1, 0), (2, 1)\}$ 和 $G = \{p : p \subseteq r\}$。这是一个 $\operatorname{Fn}(\omega, 2)$ 上的滤子，有 8 个元素。它满足所有满足 $n = 0, 1, 2$ 的稠密集 $D_n = \{p : n \in \operatorname{dom}(p)\}$，但不与 $D_3$ 相交。因此它是 $\{D_0, D_1, D_2\}$-通用的，不是 $\{D_0, D_1, D_2, D_3\}$-通用的。

现在设$a$是偶数集合上的函数，且$G_a = \{p : p \subseteq a\}$。这个滤子满足每一个$D_n$。但它不与这样一个稠密集相交：这些条件在某处与$a$不同。由于$a \in M$，这个稠密集属于$M$，因此$G_a$不是关于$M$的通用集。
:::

## 这个通用滤子在模型中吗？

::: example ex:fpos-three-conditions (一个无需重复作出决定的偏序集)
设 $\mathbb{P} = \{\mathbb{1}, a, b\}$ 且 $a \perp b$。一个稠密集必须包含 $a$ 和 $b$，因为 $a$ 是 $a$ 唯一的真扩张。所以稠密集只有 $\{a, b\}$ 和 $\mathbb{P}$。共有三个滤子：$\{\mathbb{1}\}$、$\{\mathbb{1}, a\}$ 和 $\{\mathbb{1}, b\}$。第一个不与稠密集 $\{a, b\}$ 相交。另外两个关于 $M$ 是通用的，且都是 $M$ 的元素。这样的偏序集不会给 $M$ 增加任何内容。
:::

如果总有某件事需要决定，那么结果就会不同。

::: proposition prop:fpos-not-in-model (一个通用滤子是新的)
设$\mathbb{P} \in M$是一个力迫偏序集，其中每个条件都有两个不相容的扩张，且设$G$在$\mathbb{P}$上关于$M$是通用的。那么$G \notin M$。
:::

::: proof
假设 $G \in M$。则集合 $D = \mathbb{P} \setminus G$属于 $M$。它是稠密的：设 $p \in \mathbb{P}$，且设 $q, r$是 $p$的两个不相容的扩张。滤子中的任意两个元素总是相容的，所以 $q$和 $r$不能同时属于 $G$。因此 $q \in D$或 $r \in D$。现在 $G$关于 $M$是通用的，所以 $G \cap D \ne \emptyset$。但 $G$和 $\mathbb{P} \setminus G$没有公共元素。这就产生了矛盾。
:::

要求$D$表示“不同于$G$”，如第4.1节所述。证明还表明，这样的偏序集上没有滤子会与$\mathbf{V}$中的*所有*稠密子集相交：取$\mathbf{V}$代替$M$。

这个假设是必要的。如果$p \in \mathbb{P}$没有两个不相容的扩张，那么与$p$相容的条件构成一个滤子，它属于$M$，并与所有稠密集相交（@exr:fpos-minimal）。

::: pitfall
“$G$与所有稠密集相交”并不是定义。对于无原子偏序集，没有任何滤子能做到这一点。一个关于$M$的通用滤子只与那些*属于$M$的*稠密集相交。所以先要检查你的稠密集是否属于$M$。为此，只需在$M$中用$M$的元素来定义它。
:::

::: check chk:fpos-generic
1. $\operatorname{Fn}(2, 2)$上有多少个滤子？其中有多少个关于$M$是通用的？
2. 设$G$在$\operatorname{Fn}(\omega, 2)$上关于$M$是通用的。是否存在一个$p \in G$，其元素恰好有1000个？是否存在一个$p \in G$，其中值1连续出现1000次？
3. 设$D \in M$是稠密开集，设$G$关于$M$是通用的。证明：如果$\mathbb{P}$是无原子的，那么$G \cap D$有无穷多个元素。
:::
