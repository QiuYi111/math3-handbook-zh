---
title: 稠密图含有高度连通的子图
---

两个不相交的$K_{100}$副本有$\delta = 99$和$\kappa = 0$，但每个副本都是99-连通的。马德尔证明，边很多时总会出现一个高度连通的子图[@mader1972]。

具有 $n$ 个顶点和 $m$ 条边的图的平均度为 $2m/n$，由握手引理（@thm:handshake）可得。对于子图 $H$，我们用 $n_H$ 和 $m_H$ 表示其顶点数和边数。

::: theorem thm:kcon-mader (马德尔定理) {lean="none: needs the vertex connectivity of subgraphs; the extremal proof is long"}
设$k \ge 1$。每个平均度至少为$4k$的图$G$都包含一个$(k + 1)$-连通的子图$H$，其具有$m_H/n_H > m/n - k$。
:::

下面的证明取自[@diestel2017, 1.4节]。它选取一个在适当意义下最稠密的最小子图。一个至多$k$个顶点的分离集会把它分成两部分，其中一部分在同样意义下也稠密。

::: proof
设$\gamma = m/n \ge 2k$。当子图$H$（它属于$G$）满足下面条件时，称它为[稠密]{.idx}的：
$$ n_H \ge 2k \quad \text{and} \quad m_H > \gamma\,(n_H - k) . $$ {#eq:kcon-rich}
图$G$是稠密的：它有一个度数至少为$4k$的顶点，所以$n \ge 4k + 1$，且$m = \gamma n > \gamma(n - k)$。选取一个顶点数尽量少的稠密子图$H$。

没有稠密子图恰好有$2k$个顶点，因为那样它会有超过$\gamma k \ge 2k^2$条边，而$K_{2k}$只有$k(2k - 1) < 2k^2$条边。所以$n_H \ge 2k + 1$。若$H$的顶点$v$在$H$中的度数至多为$\gamma$，则$H - v$有$n_H - 1 \ge 2k$个顶点，且
$$ m_{H - v} \ge m_H - \gamma > \gamma(n_H - k) - \gamma = \gamma\bigl((n_H - 1) - k\bigr) $$
条边，所以$H - v$会是一个顶点更少的稠密子图。因此$H$的每个顶点在$H$中的度数都大于$\gamma$，从而$n_H > \gamma$。

假设$H$不是$(k + 1)$-连通的。由于$n_H \ge 2k + 1 > k + 1$，存在一个顶点数至多为$k$的集合$S$，使得$H - S$不连通。设$V_1$为$H - S$的一个连通分支的顶点集，$V_2$为$H - S$的其余部分。设$H_1$为$H$中由$V_1 \cup S$诱导出的子图，$H_2$为由$V_2 \cup S$诱导出的子图。$H$中的每条边要么在$H_1$中，要么在$H_2$中，因为没有边连接$V_1$与$V_2$。顶点$v \in V_1$的所有邻接点都在$H_1$中，因此$n_{H_1} \ge \deg_H(v) + 1 > \gamma \ge 2k$；同理，$n_{H_2} \ge 2k$也成立。所以$H_1$和$H_2$满足@eq:kcon-rich的第一条件，且它们的顶点数少于$H$。由$H$的选择可知，它们不富足：$m_{H_i} \le \gamma(n_{H_i} - k)$。然后
$$ m_H \le m_{H_1} + m_{H_2} \le \gamma\,(n_{H_1} + n_{H_2} - 2k) \le \gamma\,(n_H - k) , $$
由于$n_{H_1} + n_{H_2} = n_H + \lvert S \rvert \le n_H + k$。这与$H$的丰富性相矛盾。所以$H$是$(k + 1)$-连通的。

最后，$m_H > \gamma(n_H - k)$给出$m_H/n_H > \gamma - \gamma k/n_H > \gamma - k$，因为$n_H > \gamma$。
:::

常数 4 并不是最好的选择，但这个上界必须随 $k$线性增长。图 $K_{k, N}$的平均度接近 $2k$，且它没有 $(k + 1)$-连通的子图，因为其大侧上的一个顶点的度为 $k$。@exr:kcon-edge-mader证明了边连通性的对应结论。

::: check chk:kcon-mader
1. 该证明在$K_9$中找到了用于$k = 2$的子图，它是否是3连通的？
2. 证明中使用了 $n_H \ge 2k$ 中的 @eq:kcon-rich 条件吗？在缺少该条件的情况下，$K_1$ 会出什么问题？
:::
