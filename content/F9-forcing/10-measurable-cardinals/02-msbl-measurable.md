---
title: 可测基数
---

对可数交封闭的超滤子，也可以对更大的交封闭。我们给这样的超滤子起一个名字，名字里含有一个基数。

::: definition def:msbl-measurable (可测基数)
设$\kappa$是无限基数，$U$是集合$S$上的超滤子。如果对每个由$U$中的集合组成的、满足$|I| < \kappa$的族$(A_i)_{i \in I}$，都有$\bigcap_{i \in I} A_i \in U$，就称$U$是 **κ-完备超滤子**。

一个*不可数*基数$\kappa$称为**可测基数**，如果$\kappa$上存在一个非主$\kappa$-完备超滤子。
:::

在$\kappa$-完备的定义中，允许有少于$\kappa$个集合，不允许有$\kappa$个集合。每个超滤子都是$\aleph_0$-完备的，因为它在有限交下封闭。“在可数交下封闭”等同于“$\aleph_1$-完备”。我们也称它为*可数完备*。对于集合$A \in U$，我们说$A$是*大的*，或者说$A$的测度为$1$；而不在$U$中的集合测度为$0$。

由德·摩根定律，超滤子$U$是$\kappa$-完备的，当且仅当少于$\kappa$个测度为$0$的集合之并有测度$0$（@exr:msbl-small-unions）。我们主要使用这种形式：

*如果一个大集合被分成少于$\kappa$部分，那么恰有一部分是大的。*

有一部分是大的，因为如果所有部分都有测度，则它们的并集的测度为$0$。两部分不能都大，因为它们是互不相交的。

ZFC中没有定理说存在可测基数。在本节其余部分，我们会看到原因：这样的基数是不可达的。

## 具有可数完备超滤子的最小基数

乌拉姆的问题只要求对可数交封闭。能给出肯定回答的最小基数，给出的性质要多得多。

::: proposition prop:msbl-least (最小的基数是可测的)
假设某个集合有一个非主的可数完备超滤子。设$\kappa$是这种集合的最小基数。那么$\kappa$上的每个非主可数完备超滤子都是$\kappa$-完备的。因此$\kappa$是可测的。
:::

::: proof
由第10.1节，$\kappa$是不可数的。设$U$是$\kappa$上的非主可数完备超滤子。假设$U$不是$\kappa$-完备的。那么存在$\gamma < \kappa$，以及对每个$\alpha < \gamma$都有测度$0$的集合$N_\alpha$，使得$N = \bigcup_{\alpha < \gamma} N_\alpha$的测度是$1$。如下定义$f : \kappa \to \gamma$：如果$\xi \in N$，则$f(\xi)$是满足$\xi \in N_\alpha$的最小$\alpha$；如果$\xi \notin N$，则$f(\xi) = 0$。集合$f^{-1}(\{\alpha\})$在$\alpha > 0$时包含于$N_\alpha$，在$\alpha = 0$时包含于$N_0 \cup (\kappa \setminus N)$。因此在两种情况下，它的测度都是$0$。

设$D = \{X \subseteq \gamma : f^{-1}(X) \in U\}$。原像保持补集和交集，因此$D$是$\gamma$上的可数完备超滤子。它不包含单元素集，所以是非主的。于是元素个数少于$\kappa$的集合也有这样的超滤子，与$\kappa$的选取矛盾。
:::

证明将一个超滤子从$\kappa$沿映射$f$移动到$\gamma$。超滤子$D$是$U$在$f$下的像。我们将在下一节再次遇到它。

因此，如果乌拉姆问题对二值函数的回答是肯定的，就存在可测基数，而且这类集合中最小的那个具有可测的大小。如果不存在可测基数，则对一切集合，答案都是否定的。

## 可测基数是不可达的

固定$\kappa$上的一个非主$\kappa$-完备超滤子$U$。每个集合$\{\xi\}$的测度都是$0$。满足$|A| < \kappa$的集合$A \subseteq \kappa$是少于$\kappa$个这样的集合的并。所以它的测度也是$0$，并且每个大集合都恰有$\kappa$个元素。

::: theorem thm:msbl-inaccessible (可测基数是不可达的)
每一个可测基数都是不可达的。
:::

::: proof
设$\kappa$和$U$如上所述。由定义，$\kappa$是不可数的。

*$\kappa$是正则的。* 如果不是，那么$\kappa = \bigcup_{\alpha < \gamma} A_\alpha$，其中$\gamma < \kappa$，并且对每个$\alpha$都有$|A_\alpha| < \kappa$。每个$A_\alpha$的测度都是$0$。由于$U$是$\kappa$-完备的，这些少于$\kappa$个集合的并$\kappa$的测度是$0$。这是错误的。

*$\kappa$是强极限基数。* 假设$\lambda < \kappa$是与$2^\lambda \ge \kappa$同时成立的基数，那么我们可以选择$\kappa$个不同的函数$s_\xi : \lambda \to 2$（$\xi < \kappa$）。对每个$\alpha < \lambda$，集合$\kappa$是两个集合的不交并
$$ \{\xi < \kappa : s_\xi(\alpha) = 0\} \quad \text{and} \quad \{\xi < \kappa : s_\xi(\alpha) = 1\} . $$ {#eq:msbl-decision}
其中恰有一个是大的。记它为$A_\alpha$，并令$t(\alpha) \in \{0, 1\}$为它的值。这就定义了一个函数$t : \lambda \to 2$。集合$A = \bigcap_{\alpha < \lambda} A_\alpha$是$\lambda < \kappa$个大集合的交，因此是大的。但$\xi \in A$意味着对所有$\alpha < \lambda$都有$s_\xi(\alpha) = t(\alpha)$，所以$s_\xi = t$。至多有一个$\xi$具有这一性质。因此$A$至多有一个元素，而它的测度为$0$。这是矛盾。
:::

第二部分是在所有长度不超过$\lambda$的0-1序列构成的树中行走。@fig:msbl-inaccessible展示了这一点。在每个节点，超滤子决定向左走还是向右走。行走共$\lambda$步，走完后集合仍然是大的。但它只由一条分支组成。

::: figure fig:msbl-inaccessible {fig=f9-msbl-inaccessible width=0.75}
决策树的最初几层。每个$\xi < \kappa$都是一条分支$s_\xi$。每一步中，两半之一是大集，粗路径$t$通向它。经过$\lambda < \kappa$步后，仍在路径上的点构成大集，但它们都有同一条分支。
:::

除关于小集合的说明外，证明两次使用了完备性。正则性用到的是$\gamma = \operatorname{cf} \kappa$个集合，强极限用到的是$\lambda$个集合。这两个数都小于$\kappa$，不需要更多。

由@prop:gchl-inaccessible-strength可知，如果ZFC一致，那么它不能证明存在不可达基数。所以它也不能证明存在可测基数。我们也不能指望在ZFC中证明：如果ZFC一致，则可测基数也一致。每次使用可测基数都是一种假设。我们在定理的陈述中写出这一假设。

::: pitfall
“可测”是基数的性质，不是实数集的性质。可测基数$\kappa$远大于连续统，因为$2^{\aleph_0} < \kappa$。所以这种二值测度永远不会定义在$[0, 1]$上。对取值在$[0, 1]$中的测度，情况就不同了，如@exr:msbl-real-valued所示。
:::

最小的不可达基数可测吗？三十年来无人能回答。答案是否定的。由@prop:msbl-many-inaccessibles可知，可测基数$\kappa$之下有$\kappa$个不可达基数。证明需要一个更好的超滤子，或者一个嵌入。

::: check chk:msbl-measurable
1. $\omega_1$上的主超滤子$\langle \{0\} \rangle$是$\aleph_7$-完备的吗？为什么可测基数的定义中说“非主”？
2. 设$\kappa$关于超滤子$U$可测，且设$\kappa = \bigcup_{n \in \omega} B_n$。你对集合$B_n$有什么了解？
3. 设$U$是定义在$\kappa$上的一个非主$\kappa$-完备超滤子。证明$U$不是$\kappa^+$-完备的。
4. 如果$U$仅是$\aleph_1$-完备的，那么证明$\kappa$是强极限的论证在$\kappa = \omega_1$和$\lambda = \omega$处会在哪里失效？（若找不到失效之处，会推出什么？）
:::
