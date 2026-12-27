---
title: 许多公共邻居
---

设$G$是一个二部图，其两部分分别为$X$和$Y$，每部分各有$n$个顶点，共有$e$条边。我们寻找一个较大的集合$U \subseteq X$，其中任意$r$个顶点至少有$m$个公共邻居。这样的集合包含稀疏二部图的副本，如@sec:drch-embedding所示。

::: definition def:drch-common-neighborhood (公共邻域)
设$G$为图，$S$为$G$的顶点集。称$S$的公共邻域为
$$ N(S) = \{ v \in V(G) : v \text{ is adjacent to every vertex of } S \} . $$
只有一个顶点时，$N(\{v\}) = N(v)$就是$v$的邻域。对于空集，$N(\emptyset) = V(G)$，因为每个顶点都与$\emptyset$中的每个顶点相邻。对于顶点列表$T$（可以有重复），$N(T)$就是列表中所有元素构成的集合的公共邻域。
:::

::: lean def:drch-common-neighborhood
:::

一个图没有自环，因此当$S$不为空时，顶点$S$永远不会在$N(S)$中。在二部图$G$中，集合$Y$中非空集合的公共邻域位于$X$。

## 一个随机公共邻域

从$Y$中独立、均匀地随机选取$t$个顶点，每次选取允许重复，记为$y_1, \dots, y_t$。令$T$为列表$(y_1, \dots, y_t)$，令$A = N(T)$。顶点$x \in X$属于$A$当且仅当每个$y_i$都是$x$的邻居。每个$y_i$是邻居的概率为$d(x)/n$，其中$d(x)$是$x$的度数。因此
$$ \mathbb{P}(x \in A) = \left( \frac{d(x)}{n} \right)^t , \qquad \mathbb{E} \lvert A \rvert = \sum_{x \in X} \left( \frac{d(x)}{n} \right)^t . $$ {#eq:drch-mean-a}
第二个公式是期望的线性性质（@thm:linearity-expectation-finite）。图$X$中顶点的平均度是$e/n$。函数$z \mapsto \max(z, 0)^t$在$\mathbb{R}$上是凸函数，因此对$X$中的均匀随机顶点应用 Jensen 不等式（@thm:jensen），得到
$$ \mathbb{E} \lvert A \rvert \ge n \left( \frac{e}{n^2} \right)^t . $$ {#eq:drch-mean-bound}
在@fig:drch-opening中，$n = 12$，$e = 74$，$t = 2$。和@eq:drch-mean-a是$3.74$，而界@eq:drch-mean-bound是$12 \cdot (74/144)^2 = 3.17$。

现在设$S$是$X$的顶点集合。集合$S$位于$A$当且仅当每个$y_i$都与$S$中的每一个相邻，即当且仅当每个$y_i$都在$N(S)$中。所以
$$ \mathbb{P}(S \subseteq A) = \left( \frac{\lvert N(S) \rvert}{n} \right)^t . $$ {#eq:drch-subset}
公共邻居很少的集合也很少包含在$A$中，而且随着$t$增大，这种可能性迅速下降。这种随机选集合的方法称为**依赖随机选择**。事件$x \in A$并不独立：两个顶点若有很多公共邻居，它们往往同时包含在$A$中。

::: example ex:drch-two-blocks (两个块)
设$n$为偶数。把$X$分成两半$X_1, X_2$，把$Y$分成两半$Y_1, Y_2$，并将$X_i$的每个顶点与$Y_i$的每个顶点相连。于是$e = n^2/2$，且每个顶点的度为$n/2$。$x_1 \in X_1$与$x_2 \in X_2$这对顶点没有公共邻居。从$X$中随机取$a$个顶点，其中约有$a^2/4$个这样的顶点对。

依赖随机选择可避免这种情况。若$T$全部落在$Y_1$中，则$A = X_1$，且$A$中每个非空顶点集都有$n/2$个公共邻居。若$T$全部落在$Y_2$中，则$A = X_2$。否则，$A$为空集。因此$\mathbb{P}(A \ne \emptyset) = 2 \cdot 2^{-t}$，且$\mathbb{E} \lvert A \rvert = 2^{1-t} \cdot n/2 = n \, 2^{-t}$，这等于@eq:drch-mean-a的值。
:::

这个例子说明了该方法的代价。$\lvert A \rvert$的均值按$(e/n^2)^t$的规律下降，所以$t$必须保持很小。例中坏的顶点对从不进入$A$，但在一般图中，有些坏集合确实会进入。@sec:drch-lemma统计这些坏集合，并从每个坏集合中删去一个顶点，这与第2章的删除法相同。

::: check chk:drch-opening
1. 为何$Y$中的任意顶点都不在$A$中？
2. 设$t = 1$。此时$A$是什么？$\mathbb{E} \lvert A \rvert$是什么？界@eq:drch-mean-bound是紧的吗？
3. 在@ex:drch-two-blocks中，代入$n = 100$和$t = 3$，求$\mathbb{P}(A \ne \emptyset)$和$\mathbb{E} \lvert A \rvert$。
:::
