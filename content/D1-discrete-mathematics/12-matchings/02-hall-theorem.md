---
title: 霍尔定理
---

## 条件

设$G$是两部为$X$和$Y$的二部图。对集合$S \subseteq X$，令$N(S)$为与$S$中至少一个顶点相邻的顶点组成的集合。如果一个匹配覆盖$X$，它就给$S$的每个顶点在$N(S)$中配一个各自的搭档，所以
$$ \lvert N(S) \rvert \ge \lvert S \rvert \quad \text{for every } S \subseteq X . $$ {#eq:match-hall-condition}
这就是[Hall 条件]{.idx}。它在@fig:hall-violator中不成立：$X$的三个顶点合起来只有两个邻点。

::: figure fig:hall-violator {fig=d1-hall-violator width=0.45}
图@fig:matching。集合$S = \{x_2, x_4, x_5\}$的邻域是$N(S) = \{y_1, y_3\}$，只有两个元素。任何匹配都会使$S$中有一个顶点落单。
:::

霍尔在 1935 年证明了该条件也是充分的 [@hall1935]。下面这个用归纳法的证明，是 Halmos 和 Vaughan 在 1950 年发表的 [@halmos1950]。

::: theorem thm:hall (霍尔定理)
两部为$X$和$Y$的二部图有一个覆盖$X$的匹配，当且仅当对每个$S \subseteq X$都有$\lvert N(S) \rvert \ge \lvert S \rvert$。
:::

::: proof
前面已经说明该条件是必要的。反过来，我们对$\lvert X \rvert$作强归纳。若$\lvert X \rvert = 1$，则$X$的顶点有一个邻点，而这条边就是匹配。设$\lvert X \rvert \ge 2$，并假设@eq:match-hall-condition成立。分两种情况。

情形 1：对每个满足$\emptyset \ne S \subsetneq X$的集合$S$，都有$\lvert N(S) \rvert \ge \lvert S \rvert + 1$。选取$x \in X$和$x$的一个邻点$y$，把两者都从$G$中删去。在缩小后的图中，非空集合$S \subseteq X \setminus \{x\}$最多失去邻点$y$，因此仍至少有$\lvert S \rvert + 1 - 1 = \lvert S \rvert$个邻点。由归纳假设，缩小后的图有一个覆盖$X \setminus \{x\}$的匹配。加上边$xy$后，它就覆盖了$X$。

情形 2：存在某个满足$\emptyset \ne S_0 \subsetneq X$的集合$S_0$，使得$\lvert N(S_0) \rvert = \lvert S_0 \rvert$。令$G_1$是以$S_0 \cup N(S_0)$为顶点、以$G$中这些集合之间的边为边的图。集合$S \subseteq S_0$的邻点全在$N(S_0)$中，所以$G_1$满足 Hall 条件；由归纳假设，它有覆盖$S_0$的匹配$M_1$。令$G_2$是以$(X \setminus S_0) \cup (Y \setminus N(S_0))$为顶点、以$G$中这些集合之间的边为边的图。对$T \subseteq X \setminus S_0$，$T$在$G_2$中的邻域是$N(T) \setminus N(S_0)$，并且
$$ \lvert N(T) \setminus N(S_0) \rvert = \lvert N(T \cup S_0) \rvert - \lvert N(S_0) \rvert \ge \lvert T \rvert + \lvert S_0 \rvert - \lvert S_0 \rvert = \lvert T \rvert . $$
所以$G_2$满足 Hall 条件，由归纳假设，它有覆盖$X \setminus S_0$的匹配$M_2$。图$G_1$和图$G_2$没有公共顶点，所以$M_1 \cup M_2$是匹配。它覆盖$X$。
:::

::: lean thm:hall
:::

这个定理常被讲成婚姻的故事。一组女士中的每位都认识一些男士，所有女士都能嫁给认识的男士，当且仅当这组女士中任意$k$位女士合起来至少认识$k$位男士。霍尔最初是用集合族来陈述的。集合$A_1, \dots, A_n$有[互异代表]{.idx}，是指存在元素$a_i \in A_i$，使得当$i \ne j$时$a_i \ne a_j$。这成立，当且仅当任意$k$个集合的并至少含$k$个元素。这正是把$i$与$A_i$中的元素连接的图上的@thm:hall。

::: pitfall pit:match-hall-all-sets (所有集合都必须检查)
Hall 条件涉及$X$的所有$2^{\lvert X \rvert}$个子集，不只是单个顶点，也不只是$X$本身。在@fig:hall-violator中，$X$的每个顶点都有邻点，并且$\lvert N(X) \rvert = 5 = \lvert X \rvert$，但中间的集合$S$不满足条件。对大图，检查所有子集太费时；@sec:augmenting-paths能在多项式时间内找到一个覆盖$X$的匹配，或者找出一个不满足条件的集合。
:::

## 正则图

::: corollary cor:match-regular (正则二部图)
设$k \ge 1$。每个$k$-正则二部图都有完美匹配。
:::

::: proof
设两部为$X$和$Y$。每条边在$X$中有一个端点，所以图有$k \lvert X \rvert$条边；同理也有$k \lvert Y \rvert$条边。所以$\lvert X \rvert = \lvert Y \rvert$。令$S \subseteq X$。从$S$的顶点出发的$k \lvert S \rvert$条边都终止于$N(S)$，而$N(S)$的顶点总共只有$k \lvert N(S) \rvert$条边。所以$k \lvert S \rvert \le k \lvert N(S) \rvert$，从而 Hall 条件成立。覆盖$X$的匹配也覆盖$Y$，因为$\lvert X \rvert = \lvert Y \rvert$。
:::

::: lean cor:match-regular
:::

删去一个完美匹配后，剩下的仍是$(k-1)$-正则二部图。所以$k$-正则二部图的边可分成$k$个完美匹配。这是 Kőnig 在 1916 年证明的。

## 拉丁矩形

阶为$n$的[拉丁方]{.idx}，是符号$1, \dots, n$排成的$n \times n$表格，其中每个符号在每行出现一次，在每列也出现一次。[拉丁矩形]{.idx}是由$r \le n$个这样的行组成的表格，其中没有符号在一列中出现两次。拉丁矩形总能扩充成拉丁方吗？

把每一列$j$与列$j$中还没出现的符号相连，如@fig:latin-rectangle所示。一列有$r$个符号，所以缺$n - r$个。每个符号在每行出现一次，所以它出现在$r$列中，并在$n - r$列中缺失。所以该图是$(n - r)$-正则二部图。对$r < n$，@cor:match-regular给出一个完美匹配，而列$j$的搭档可以放在新的一行的第$j$列。新行每个符号用一次，且同一列不重复。这样一步步地，矩形就变成正方形（@exr:match-latin-square）。

::: figure fig:latin-rectangle {fig=d1-latin-rectangle width=0.8}
左：一个拉丁矩形，行$1\,2\,3\,4\,5$和行$3\,1\,4\,5\,2$，以及新增的第三行$2\,3\,5\,1\,4$。右：列$c_j$连接到列$j$缺失的三个符号上。这张图是3-正则图，彩色的完美匹配给出了新行。
:::

::: check chk:match-hall
1. 找出一个含有四个元素的集合$S \subseteq X$，使得$\lvert N(S) \rvert < \lvert S \rvert$在@fig:hall-violator中成立。
2. 设$X = \{a, b, c\}$和$Y = \{1, 2, 3\}$，且$N(a) = \{1, 2\}$、$N(b) = \{2, 3\}$、$N(c) = \{1, 3\}$。用@cor:match-regular说明这张图有完美匹配，并找出两个。
3. 构造一个具有$\lvert X \rvert = \lvert Y \rvert = 3$的二部图，使得每个顶点的度至少为1，但该图没有完美匹配。
:::
