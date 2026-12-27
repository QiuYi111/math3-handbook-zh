---
title: 独立集
---

边数较少的图具有较大的独立集：一个小的随机顶点集包含很少的边，我们移除每条边的一个端点。

::: theorem thm:altr-independent (用删除法构造独立集) {lean="none: the deletion proof uses a random subset with a real probability; the proof is long"}
设$G$是$n$个顶点、平均度为$d \ge 1$的图。则
$$ \alpha(G) \ge \frac{n}{2d} . $$
:::

::: proof
图有$m = nd/2$条边。设$0 < p \le 1$，并让每个顶点以概率$p$独立地（各顶点彼此独立）放入集合$S$。设$X = \lvert S \rvert$，令$Y$为两端都在$S$中的边数。每个顶点在$S$中的概率是$p$，每条边的两个端点都在$S$中的概率是$p^2$。由期望的线性性，
$$ \mathbb{E}[X - Y] = np - m p^2 = np - \frac{nd}{2} p^2 . $$
取$p = 1/d$，它至多为1。则$\mathbb{E}[X - Y] = n/d - n/(2d) = n/(2d)$。因此对某个结果，$X - Y \ge n/(2d)$。固定这样的$S$，并移除$S$内部每条边的一个端点。最多有$Y$个顶点被移除。剩下的集合至少有$X - Y \ge n/(2d)$个顶点，且没有一条边的两个端点都在其中。
:::

$p = 1/d$的选择最适合这个证明。函数$np - ndp^2/2$的$p$在其导数$n - ndp$为零处取得最大值，即在$p = 1/d$。@fig:altr-independent展示了小图上的两个步骤。

::: figure fig:altr-independent {fig=d4-altr-independent width=1}
一个有16个顶点和24条边的图，所以$d = 3$。（a）随机集合$S$取$p = 1/3$，并用强调色标出；$S$内部的三条边画成粗线。（b）每条粗边删去一个端点（画成空心）。剩下的四个顶点构成一个独立集。
:::

D3 证明了更好的界。由 Caro 和 Wei 的定理（@thm:tur-caro-wei），
$$ \alpha(G) \ge \sum_{v} \frac{1}{\deg(v) + 1} \ge \frac{n}{d + 1} , $$
第二步是@cor:tur-independence。当$d$很大时，它大约是@thm:altr-independent这一界的两倍。$n/(d + 1)$个互不相交的$K_{d + 1}$的并表明$n/(d + 1)$是最优的。

那么证明为何较弱？它只需要两个计数的平均值，并且在还没有序论证方法的地方也能用。@exr:altr-hypergraph-independent给出了三个顶点的集合的情形，而@sec:altr-girth的圈长证明以同样的方式去掉圈。

::: example ex:altr-independent-small (两个小图)
彼得森图有$n = 10$和$d = 3$。@thm:altr-independent给出$\alpha \ge 10/6$，所以$\alpha \ge 2$；而卡罗与魏的界给出$\alpha \ge 10/4$，所以$\alpha \ge 3$。真实值是$\alpha = 4$。圈$C_{12}$有$d = 2$。这两个界分别给出 3 和 4，而真实值是 6。在这些图上界之所以弱，是因为它们对所有图都成立，而若干个$K_{d+1}$的并是最坏的情形。
:::

$G$的一个独立集是补图$\overline{G}$的一个团，因为两个顶点在$\overline{G}$中相邻，当且仅当它们在$G$中不相邻。所以@thm:altr-independent也给出$\overline{G}$中至少含$n/(2d)$个顶点的团。@exr:altr-lean-complement在 Lean 中表述了这一事实。

::: check chk:altr-independent
1. 证明中在何处用到了$d \ge 1$？
2. 一个图有 1000 个顶点和 3000 条边。@thm:altr-independent和卡罗与魏的界分别对$\alpha(G)$给出什么值？
3. 在证明中，为什么$S$内两条共用一个顶点的边只需去掉一条？
:::
