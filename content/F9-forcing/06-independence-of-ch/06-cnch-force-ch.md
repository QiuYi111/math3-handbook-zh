---
title: 强迫连续统假设
---

我们换一个方向。设$M$是一个 CH 为假的模型，比如$2^{\aleph_0} = \aleph_7$。能否有一个$M$的扩张满足 CH？我们需要一个列出所有实数的列表，有$\omega_1$个条目。$M$的实数太多，容不下这样的列表，但通用滤子可以写出一个。危险仍在于滤子做了超出我们意愿的事。如果它在列出旧实数的同时加入新实数，列表就不完整。

## 可数的条件

取一张有$\omega_1$行、$\omega$列的表格。我们用 0 和 1 填它，但现在一个条件可以决定*可数多个*格。一个条件可以填满一整行。设$x$是$M$中任意一个实数，设$p$是一个条件。它是可数的，所以有的行在$p$中是空的，于是我们可以把$x$写进这一行。所以$x$作为一行是稠密的。这将成为列表。下一条引理说明为什么不会出现新实数。

为了少用下标，我们把各行一个接一个排成一条长为$\omega_1$的长行。每个小于$\omega_1$的序数都恰好等于$\omega \cdot \alpha + n$，对应唯一的$\alpha < \omega_1$和$n \in \omega$。这个偏序集是
$$ \mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M , $$
所有$p \in M$构成的集合，是定义在$\omega_1^M$以下可数序数集合到$2$的函数，其中“可数”按$M$来理解。

::: lemma lem:cnch-union-condition (可数步数)
设$(p_n)_{n \in \omega}$是$M$中$\mathbb{P}$的条件序列，且满足$p_0 \ge p_1 \ge p_2 \ge \dots$。那么$q = \bigcup_n p_n$是一个条件，并且对每个$n$都有$q \le p_n$。
:::

::: proof
每个 $p_{n + 1}$ 都是扩展 $p_n$ 的函数。因此 $q$ 也是一个函数，它属于 $M$，因为该序列如此。在 $M$ 中，它的定义域是可数个可数集的可数并，因此是可数的。
:::

对有限条件，这不成立。$\operatorname{Fn}(\omega, 2)$中的条件$\{(0, 0)\}$、$\{(0, 0), (1, 0)\}, \dots$没有公共扩张。我们像在@fig:cnch-countable-conditions中那样使用引理：一个条件$q$决定无穷多个值。

::: figure fig:cnch-countable-conditions {fig=f9-cnch-countable-conditions width=0.92}
一个递减的可数条件序列，画成表格中一行越来越长的片段。每个$p_{n + 1}$决定函数$f$的又一个值。并集$q$仍是一个条件，它决定了所有值。所以整个函数$f$已经在$M$中。
:::

## CH 在扩展中

::: theorem thm:cnch-force-ch (强迫连续统假设)
设$M$是 ZFC 的一个可数传递模型，设$\mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$，且设$G$在$\mathbb{P}$上关于$M$是通用的。

1. 如果$A \in M$且$f \in M[G]$是从$\omega$到$A$的函数，那么$f \in M$。特别地，$M$和$M[G]$有相同的实数，且$\omega_1^{M[G]} = \omega_1^M$。
2. CH 在$M[G]$中成立。
:::

::: proof
*第 1 部分.* 设$\dot{f}$是一个名字，其值为$f$。由@thm:fnam-truth可知，某个$p \in G$迫使“$\dot{f}$是从$\check{\omega}$到$\check{A}$的函数”。设$D$为所有条件$q \le p$的集合，使得存在$h: \omega \to A$属于$M$且满足$q \Vdash \dot{f} = \check{h}$。由@thm:fnam-definability可知，这个集合属于$M$。我们证明它在$p$之下是稠密的。

设$r \le p$。我们在$M$中工作。设$p_0 = r$。如果选定$p_n \le p$，那么$p_n$迫使$\dot{f}(\check{n})$是$\check{A}$的元素。最大原理（@lem:fnam-maximum）为这个元素给出一个名字。由@lem:fnam-decide可知，存在条件$p_{n + 1} \le p_n$和$a_n \in A$，使得$p_{n + 1} \Vdash \dot{f}(\check{n}) = \check{a}_n$。利用$M$中的选择公理，我们像在@fig:cnch-countable-conditions中那样，在$M$中得到两个序列$(p_n)$和$(a_n)$。设$q = \bigcup_n p_n$。由@lem:cnch-union-condition可知，它是所有$p_n$之下的条件。设$h(n) = a_n$。那么$h \in M$，并且对每个$n \in \omega$，$q$迫使$\dot{f}(\check{n}) = \check{h}(\check{n})$。所以$q \Vdash \dot{f} = \check{h}$：在滤子包含$q$的每个扩张中，两个函数都有定义域$\omega$，且在每个$n$处相同。因此$q \in D$且$q \le r$。

由@prop:fpos-dense-below可知，滤子$G$与$D$相交。所以$f = h \in M$。

由$A = 2$可知，$M[G]$中的每个实数都属于$M$。由$A = \omega_1^M$可知，$M[G]$中从$\omega$到$\omega_1^M$的映射属于$M$，所以它不是满射。因此$\omega_1^M$在$M[G]$中不可数。所有更小的序数在$M$中可数，从而在$M[G]$中也可数。所以$\omega_1^{M[G]} = \omega_1^M$。我们用$\omega_1$表示它。

*第 2 部分.* 设$g = \bigcup G$。由@prop:fpos-generic-function可知，它是从$\omega_1$到$2$的函数，且属于$M[G]$。对$\alpha < \omega_1$，设$g_\alpha(n) = g(\omega \cdot \alpha + n)$。我们证明映射$\alpha \mapsto g_\alpha$到$M[G]$的所有实数构成的集合上是满射。

设$x \in 2^\omega$属于$M[G]$。由第 1 部分可知，$x \in M$。设$D_x$为所有条件$p$的集合，使得存在$\alpha < \omega_1$，对所有$n \in \omega$都有$p(\omega \cdot \alpha + n) = x(n)$。它属于$M$。它是稠密的：条件$r$的定义域在$M$中可数，所以它的所有元素都小于某个$\alpha < \omega_1$下的$\omega \cdot \alpha$。于是$r$在位置$\omega \cdot \alpha + n$上不决定任何值，而函数$r \cup \{(\omega \cdot \alpha + n, x(n)) : n \in \omega\}$是$D_x$中的一个条件。所以$G$与$D_x$相交，并且对某个$\alpha$，$x = g_\alpha$成立。

所以$M[G]$有一个从$\omega_1$到$2^\omega$的满射。因此$M[G]$中$2^{\aleph_0} \le \aleph_1$成立，且 CH 在那里成立。
:::

对$M$没有关于 CH 的假设。如果 CH 在$M$中成立，它就保持成立。如果不成立，那么别的什么地方必须出问题。

::: example ex:cnch-collapse-continuum (代价)
令$2^{\aleph_0} = \aleph_7$在$M$中。在$M$中，$\omega_7^M$与$2^\omega \cap M$之间存在双射，且在$M[G]$中仍为双射。但$M[G]$有从$\omega_1$到$2^\omega \cap M$的满射，因此也有从$\omega_1$到$\omega_7^M$的满射。序数$\omega_2^M, \dots, \omega_7^M$在$M[G]$中的大小均为$\aleph_1$。它们是$M$的基数，而非$M[G]$的基数。

所以$\mathbb{P}$在$M$中没有 ccc。我们可以直接看出这一点。对每个$x \in 2^\omega \cap M$，令$p_x$为定义域是$\omega$、满足$p_x(n) = x(n)$的条件。其中两个这样的条件不相容，而这样的条件共有$2^{\aleph_0}$个。
:::

表格比较了本章中的两个偏序集。

| | $\operatorname{Fn}(\omega_2 \times \omega, 2)$ | $\operatorname{Fn}(\omega_1, 2, \omega_1)$ |
|---|---|---|
| 条件的大小 | 有限 | 可数 |
| 不可比集 | 可数 | 有些集合的大小为$2^{\aleph_0}$ |
| 递减序列的并集 $(p_n)$ | 不总是成立的条件 | 总是成立的条件 |
| 新实数 | $\aleph_2$ 或更多 | 无 |
| $\omega_1$保持为基数，因为 | 不可比集较小 | 序列有下界 |
| 在$M[G]$中CH | 假 | 真 |

保护$\omega_1$主要有两种方法。第一种是控制一个问题有多少个答案。第二种是让一个条件可以回答可数多个问题。第7.4节对所有基数研究了第二种方法。

## 两个证明说明CH是一致的

由@thm:fnam-consistency可知：*若ZFC一致，则ZFC加上CH也一致。*此证明不使用$\mathbf{L}$。第三章的证明在一点上更强：它从ZF出发，并且也得到了选择公理。本节的证明说明了另一点：*每一个*ZFC的可数传递模型，无论其连续统的值如何，都有一个扩展，其中CH成立，且实数相同。因此，$M$中的实数不能决定CH。能决定CH的是是否存在这些实数的一个列表。

现在我们可以来回进行。从一个$M$开始，其中 CH 为假，用可数条件强制 CH，然后添加$\aleph_2$行，使用有限条件，再对 CH 进行一次强制，如此循环。每一步都得到一个可数的传递模型，且 CH 的真假值在每一步都会改变。

::: pitfall
“没有新实数”并不意味着“没有新集合”。函数$g: \omega_1 \to 2$不在$M$中，因此$M[G]$有$\omega_1$的新子集。部分$g \restriction \beta$对每个$\beta < \omega_1$都在$M$中。新颖之处仅在于整体。
:::

::: check chk:cnch-force-ch
1. 在第2部分的证明中，为何对每个$\alpha$都有$g_\alpha \in M$？使用第1部分，或给出一个稠密集。
2. 找出一个长度为 $\omega_1$、递减的 $\operatorname{Fn}(\omega_1, 2, \omega_1)^M$条件序列，它没有公共扩展。
3. 设$M$成立。$M$中$\mathbb{P}$有多少个条件？
4. 对$\operatorname{Fn}(\omega, 2)$，第1部分的证明中哪里出了错？
:::
