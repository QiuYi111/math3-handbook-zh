---
title: 图论中的图论定理
---

D1 提出了图论中的图论定理，并证明了其条件是必要条件。这里我们证明该条件也是充分条件。证明采用洛瓦兹的方法，形式如迪斯泰尔所给出的[@diestel2017, 第2.2节]。

## 证明

::: theorem thm:gmat-tutte (图论中的图论定理)
一个图$G$有完美匹配当且仅当$\operatorname{odd}(G - S) \le \lvert S \rvert$对$G$中的每一个顶点集$S$成立。
:::

::: lean thm:gmat-tutte
:::

证明在没有出现完美匹配的情况下，不断添加边到$G$。边不会使条件失效。设边$e$连接$G - S$的两个连通分支。则两个奇数分支合并为一个偶数分支，一个奇数分支与一个偶数分支合并为一个奇数分支，或两个偶数分支合并为一个偶数分支。因此，对每一个$S$都有$\operatorname{odd}(G + e - S) \le \operatorname{odd}(G - S)$。

::: proof
@eq:match-tutte-condition给出了必要性。对于逆命题，设$G$满足该条件，且假设$G$不存在完美匹配。集合$S = \emptyset$给出$\operatorname{odd}(G) = 0$，因此$n$是偶数。逐步向$G$添加边，只要图仍无完美匹配即可。最终得到一个在$G$顶点上的图$G^*$，它没有完美匹配，但每添加一条新边都会产生一个完美匹配。根据上述说明，$G^*$也满足该条件。设$S$为$G^*$中与所有其他顶点相邻的顶点集合。

首先假设$G^* - S$的每一个成分都是完全图。我们构造$G^*$的一个完美匹配，得到矛盾。条件表明至多有$\lvert S \rvert$个奇数成分。将每个奇数成分中的一个顶点与其在$S$中的对应顶点配对；这是可能的，因为$S$中的每个顶点都与所有顶点相邻。其余部分的顶点数为偶数，且是完全图，因此存在完美匹配。仍未配对的$S$中的顶点构成一个完全图。其数量$\lvert S \rvert - \operatorname{odd}(G^* - S)$由@prop:gmat-deficiency-parity可知是偶数，因此也存在完美匹配。@fig:gmat-tutte-proof展示了这种情况。

::: figure fig:gmat-tutte-proof {fig=d3-gmat-tutte-proof width=0.6}
证明的第一个情形。空顶点$s_1$和$s_2$构成$S$，而$G^* - S$的各个部分都是完整的。粗线边构成了该证明所构建的完美匹配：$s_1$与$x$配对，$s_2$与$a$从三角形中配对，其余部分在各个组件内部配对。
:::

现在假设$K$是$G^* - S$的某个成分且不完整。那么$K$有两个距离为2的顶点，因此存在$a, b, c \in K$，其中$ab$和$bc$是边，而$ac$不是边。由于$b \notin S$，某个顶点$d$不与$b$相邻。顶点$a$和$c$都与$b$相邻，所以$d \ne a, c$。由$G^*$的选择可知，图$G^* + ac$有一个完美匹配$M_1$，图$G^* + bd$也有一个完美匹配$M_2$，满足$ac \in M_1$和$bd \in M_2$。

从$d$出发，其边为$M_1$，然后依次取$M_2$和$M_1$的边，直到遇到第一条不在$G^*$中的边为止。每个顶点有一条$M_1$的边和一条$M_2$的边，因此这条路径遵循一个$M_1 \cup M_2$的环路，且无法回到$d$，因为$d$的$M_2$边是$bd$。所以它是一条$P$的$G^*$路径，其后一条边是$ac$或$bd$。若为$bd$，则$P$以边$M_1$终止于$b$，且$C = P + bd$构成一个环。若为$ac$，则$P$终止于顶点$v \in \{a, c\}$，其边为$M_2$，且$C = P + vb + bd$构成一个环；此处$b \notin P$，因为$bd$是$b$的$M_2$边。

在两种情况下，$C$是一个边交替位于$M_2$和$M_2$之外的环，且$bd$是它唯一一条位于$G^*$之外的边。将$M_2$在$C$上的边替换为$C$的其他边。结果是$G^*$的一个完美匹配，矛盾。
:::

证明并未提供快速寻找匹配的方法。@sec:gmat-blossom给出了一个方法。安德森利用霍尔定理找到了另一个简短证明（@exr:gmat-anderson）。

## 彼得森定理再次

D1 利用图论中的图论定理推导出彼得森定理：一个无桥的三正则图具有完美匹配（@thm:match-petersen）。相同的计数方法也适用于存在两个桥的情况。

::: corollary cor:gmat-petersen-again (具有少数桥的立方图) {lean="none: Mathlib has Tutte's theorem, but the count of the edges from odd components in a cubic graph is a long proof"}
每个最多有两个桥的立方图都有一个完美匹配。
:::

::: proof
设$S$为顶点集合，设$K$是$G - S$的一个奇数分量，且有$m_K$条边连接至$S$。如同@thm:match-petersen的证明一样，$m_K$是奇数。若$m_K = 1$，则这条边是桥，不同分量给出不同的桥。因此，最多有两个奇数分量具有$m_K = 1$，其余的具有$m_K \ge 3$。$S$的顶点至多有$3 \lvert S \rvert$条边的端点，所以
$$ 3 \operatorname{odd}(G - S) - 4 \le \sum_K m_K \le 3 \lvert S \rvert . $$
所以 $\operatorname{odd}(G - S) \le \lvert S \rvert + 4/3$，且 $\operatorname{odd}(G - S) \le \lvert S \rvert + 1$。一个立方图有 $3n = 2m$，因此 $n$是偶数，而 @prop:gmat-deficiency-parity使得 $\operatorname{odd}(G - S) - \lvert S \rvert$为偶数。所以 $\operatorname{odd}(G - S) \le \lvert S \rvert$，且 @thm:gmat-tutte成立。
:::

三座桥可以阻止完美匹配：D1中的图@fig:tutte-odd是立方图且不存在完美匹配。

## Tutte 的 Hall 定理

图论中的图论定理包含霍尔定理（@thm:hall）。

::: proposition prop:gmat-hall-from-tutte (塔特的兰兰)
设$G$是二部图，两部分别为$X$和$Y$，且对每个$T \subseteq X$有$\lvert N(T) \rvert \ge \lvert T \rvert$。则$G$存在一个匹配，覆盖$X$。
:::

::: proof
集合$T = X$给出$\lvert Y \rvert \ge \lvert X \rvert$。在$X$上添加$\lvert Y \rvert - \lvert X \rvert$个新顶点，每个新顶点都与$Y$中的所有顶点相邻。Hall条件仍然成立，因为包含新顶点的任意集合的所有邻点都是$Y$。因此我们可以假设$\lvert X \rvert = \lvert Y \rvert$。设$H$为$G$，其中添加了$Y$内所有顶点之间的边，设$S$为$H$的一个顶点集合。

在$H - S$中，$Y - S$的顶点位于一个连通分量内。其他每个连通分量都是一个孤立顶点$x \in X - S$，并连接着$N(x) \subseteq S$。设$T$为这些顶点的集合。则$N(T) \subseteq S \cap Y$，且霍尔条件给出$\lvert T \rvert \le \lvert S \rvert$。因此$\operatorname{odd}(H - S) \le \lvert S \rvert + 1$。现在$H$有$2 \lvert X \rvert$个顶点，所以@prop:gmat-deficiency-parity得出$\operatorname{odd}(H - S) \le \lvert S \rvert$。由@thm:gmat-tutte可知，$H$存在完美匹配。$X$中的任意顶点均不会在$X$内部配对，因此$X$的$\lvert X \rvert$个顶点使用了全部的$Y$。所以$Y$内部没有边被使用，该匹配完全位于$G$中。
:::

::: lean prop:gmat-hall-from-tutte
:::

::: check chk:gmat-tutte
1. 连接$G - S$中两个奇数分量的边会使得$\operatorname{odd}(G - S)$减少2。
2. 在@thm:gmat-tutte的证明中，为何$M_1$的边在$d$处是$G^*$的边？
3. 画出一个恰好有一个桥的立方图，并找出它的完美匹配。
:::
