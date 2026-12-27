---
title: 停机问题
---

通用程序运行$P_e$，输入为$x$，然后等待。如果运行停机，它在有限步后就能知道。如果一直运行下去，等待永远不会告诉它结果。**停机问题**要求得更多：一个算法，给定$e$和$x$，如果$P_e$在$x$上停机就回答“是”，否则回答“否”。本节证明这样的算法不存在。

::: definition def:halt-halting-set (停机集)
**停机集**是$K = \{ e \in \mathbb{N} : \varphi_e(e) \downarrow \}$，即在自身编号上能停止运行的程序集合。配对的停机集是
$$ K_0 = \{ \pi(e, x) : \varphi_e(x) \downarrow \}. $$
:::

::: lean def:halt-halting-set
:::

$K_0$就是上面说的停机问题，以数字集合的形式表示。$K$是它的对角线部分，其中输入就是程序自身的编号。从@sec:halt-indices、$2 \in K$和$56 \in K$这些例子可见，$22 \notin K$而$3566 \notin K$。

::: theorem thm:halt-halting (停机问题的不可解性)
$K$不可判定。
:::

::: proof
假设$K$可判定，因此它的特征函数$\chi_K$可计算（@def:rgm-decidable）。设$D$是这样一个程序：在输入$e$上，它先计算$\chi_K(e)$，然后
- 如果$\chi_K(e) = 1$，就运行 Loop，它永不停机；
- 若$\chi_K(e) = 0$，则停止并输出$0$。

$D$是一个程序，所以$D = P_d$对某个$d$成立，且$P_d$在$e$上停机当且仅当$e \notin K$。取$e = d$：$P_d$在$d$上停机当且仅当$d \notin K$，也就是说，当且仅当$P_d$在$d$上不停机。这是矛盾，所以$K$不可判定。
:::

::: lean thm:halt-halting
:::

@fig:halt-diagonal画出了$D$以及它在自身编号上的运行。这个证明就是@thm:rgm-uncomputable-exists的对角论证，用在@fig:halt-opening的表格上。$D$把表格的对角线变成它自己的那一行，并且每个格子都改了，所以它的行不在表格中。新之处在于：如果$K$可判定，那么$D$就会是一个程序。所以矛盾落在判定器上，而不在$D$上。

::: figure fig:halt-diagonal {fig=f5-halt-diagonal width=1.0}
证明中的程序$D$。它问假定的判定器$P_e$是否在$e$上停机，然后反着做：回答“是”就循环，回答“否”就停机。给它自己的编号$d$时，判定器的两个回答都是错的。
:::

::: proposition prop:halt-pairs (数对的停机问题)
$K_0$不可判定。因此，没有程序能对所有$e$和$x$判断$P_e$是否在$x$上停机。
:::

::: proof
$e \in K$当且仅当$\pi(e, e) \in K_0$。如果$\chi_{K_0}$可计算，那么由@thm:rgm-pairing-computable和复合，$\chi_K(e) = \chi_{K_0}(\pi(e, e))$也可计算。这与@thm:halt-halting矛盾。
:::

::: lean prop:halt-pairs
:::

这是本书第一个归约：一个可计算的映射，把关于$K$的问题变成关于$K_0$的问题。第七章把它发展为归约理论。

由@thm:turm-equivalence和图灵-丘奇论题，没有算法能判定一台图灵机在给定磁带上是否停机。对于固定的$e$，集合$W_e$可能是可判定的，例如当$P_e$没有向后跳转时。该定理排除的是一种对$e$通用的方法，尽管每次单独的运行要么停机，要么不停机。

Mathlib 证明了固定输入$n$的编码形式：`ComputablePred.halting_problem n`说明“编码$c$在$n$上停机”这个谓词不可计算。

::: check chk:halt-halting
1. $0 \in K$吗？$22 \in K$吗？$\pi(56, 0) \in K_0$吗？
2. 在@thm:halt-halting的证明中，如果$D$在两种情况下都停机，且输出$1 - \chi_K(e)$，会出什么问题？
3. 证明：如果$K_0$可判定，那么$\{ e : P_e \text{ halts on } 0 \}$也可判定。
:::
