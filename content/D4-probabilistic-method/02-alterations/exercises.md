---
title: 练习
---

::: exercise exr:altr-ramsey-k6 {level=1}
对于$k = 6$，计算$n - \binom{n}{6} 2^{-14}$在$n = 17, \dots, 22$上的值，并找出使该值最大的$n$。@thm:altr-ramsey-deletion给出的$R(6, 6)$的下界是多少？将其与使得$\binom{n}{6} 2^{-14} < 1$成立的最大$n$比较，并与埃尔多斯的界限$2^{k/2}$比较。
:::

::: exercise exr:altr-dominating-cubic {level=1}
计算最小度为$\delta = 3$的图的@thm:altr-dominating的上界，作为$n$的一部分。将其应用于彼得森图，并与下界$n / (\Delta + 1)$进行比较。找出彼得森图的一个包含3个顶点的支配集。
:::

::: exercise exr:altr-crossing-k6 {level=1}
计算@prop:altr-crossing-euler在$K_6$和$K_7$情况下的界限$m - 3n + 6$。使用@fig:altr-crossing求出$\operatorname{cr}(K_6)$。对于$K_7$，将该界限与希尔的计数$H(7)$进行比较。
:::

::: exercise exr:altr-codes-15 {level=1}
对于$n = 15$和$d = 5$，计算$V(15, 4)$，即@thm:altr-codes的界限，贪心界限$2^{15} / V(15, 4)$以及汉明界限。
:::

::: exercise exr:altr-independent-p {level=2}
设$G$有$n$个顶点和$m \ge n/2$条边。

1. 重做@thm:altr-independent的证明，让$p$自由变化，并证明对每个$p \in [0, 1]$，有$\alpha(G) \ge np - mp^2$。
2. 证明最佳 $p$ 得到 $\alpha(G) \ge n^2 / (4m)$，即定理的界。
3. 证明为什么需要$m \ge n/2$？
:::

::: exercise exr:altr-hypergraph-independent {level=2}
一个3-均匀超图$H$有$n$个顶点和$m \ge n/3$条边，每条边是3个顶点的集合。若一个顶点集不包含任何边，则称其为独立集。通过随机选取一个顶点集，并从该集合中每条边各删去一个顶点，可证明$H$有一个独立集，它至少包含
$$ \frac{2}{3} \, n \sqrt{\frac{n}{3m}} $$
个顶点。
:::

::: exercise exr:altr-short-cycles-count {level=2}
1. 证明$K_4$在$G(n, p)$中的平均副本数为$\binom{n}{4} p^6$。
2. 证明经过顶点1的长度为$\ell$的圈在$G(n, p)$中的平均个数为$(n - 1)^{\underline{\ell - 1}} \, p^\ell / 2$。
3. 将第2部分的结果对所有$n$个顶点求和，并解释为何结果等于$\ell$倍的@eq:altr-cycles-mean。
:::

::: exercise exr:altr-greedy-steps {level=2}
设$u_t$为执行@alg:altr-greedy-dominating的$t$步后未被支配的顶点数。

1. 证明对每个$t \ge 0$，贪心集合至多有$t + u_t$个顶点。
2. 证明$u_t \le n \bigl( 1 - (\delta + 1)/n \bigr)^t$。
3. 对于$n = 100$和$\delta = 9$，求使$t + 100 \cdot 0.9^t$最小的$t$。将结果与@thm:altr-dominating的界比较。
:::

::: exercise exr:altr-crossing-bipartite {level=2}
1. 由@prop:planar-edge-bound知，一个具有$n \ge 3$个顶点且不含三角形的连通平面图至多有$2n - 4$条边。证明该上界也适用于每个具有$n \ge 3$个顶点且不含三角形的平面图（无论是否连通）。
2. 如同@prop:altr-crossing-euler的证明，证明对每个有$n \ge 3$个顶点且不含三角形的图，有$\operatorname{cr}(G) \ge m - 2n + 4$。
3. 推出$\operatorname{cr}(K_{3,3}) \ge 1$和$\operatorname{cr}(K_{4,4}) \ge 4$。
:::

::: exercise exr:altr-rich-lines {level=2}
设$P$为平面上的$n$个点的集合，且设$r \ge 2$。使用@thm:altr-szemeredi-trotter证明，包含$P$中至少$r$个点的直线数目至多为
$$ \frac{4096 \, n^2}{r^3} + \frac{16 n}{r} . $$
:::

::: exercise exr:altr-dominating-exact {level=3}
设$G$有$n$个顶点且最小度为$\delta \ge 1$。

1. 如同@thm:altr-dominating的证明，对每个$p \in [0, 1]$，证明$\gamma(G) \le np + n (1 - p)^{\delta + 1}$，但不使用步骤$1 - p \le e^{-p}$。
2. 找出使右边最小的$p$，并证明其最小值是
$$ n \left( 1 - \frac{\delta}{\delta + 1} (\delta + 1)^{-1/\delta} \right) . $$
3. 对$\delta = 3$，将它与@eq:altr-dominating比较。
:::

::: exercise exr:altr-crossing-best-p {level=3}
在@thm:altr-crossing-lemma的证明中，对于每个$p \in (0, 1]$，不等式$\operatorname{cr}(G) \ge m/p^2 - 3n/p^3$成立。找出使$p$最大的值，并证明当$m \ge 9n/2$时，有$\operatorname{cr}(G) \ge 4 m^3 / (243 n^2)$。将该常数与$1/64$比较。
:::

::: exercise exr:altr-unit-circles {level=3}
设$P$是平面上的$n$个点的集合。

1. 设$C$为一组半径为1的圆。证明$I(P, C) \le c \bigl( n^{2/3} \lvert C \rvert^{2/3} + n + \lvert C \rvert \bigr)$对某个常数$c$成立。仿照@thm:altr-szemeredi-trotter的证明，用圆弧作为边。
2. 推出$P$中至多有$c' n^{4/3}$对点的距离为1。
:::

::: exercise exr:altr-r4k {level=3}
仿照@prop:altr-r3k的证明，用$K_4$的副本代替三角形，且$p = n^{-1/2}$。证明对某个常数$c > 0$和所有足够大的$k$，有$R(4, k) \ge c (k / \ln k)^2$。
:::

::: exercise exr:altr-ajtai-averaging {level=4 source=ajtai1982}
第一个交叉引理的证明没有用到概率[@ajtai1982]。用对固定大小集合取平均的方法证明一个交叉引理。设$G$有$n$个顶点和$m \ge 4n$条边，固定一个有$\operatorname{cr}(G)$个交叉的良画，并令$4 \le s \le n$。对所有有$s$个顶点的诱导子图$H$，对界$x_H \ge m_H - 3 n_H$取平均。选择$s$，证明对某个常数$c > 0$，有$\operatorname{cr}(G) \ge c \, m^3 / n^2$。
:::

::: exercise exr:altr-distinct-distances {level=4 source=szekely1997}
Székely 把交叉引理用于 Erdős 关于距离数的一个问题@szekely1997。设$P$是平面上$n$个点的集合，$t$是这些点之间不同距离的个数。证明：存在常数$c > 0$，使$t \ge c \, n^{4/5}$成立。以$P$中各点为圆心、以$t$个距离为半径作$nt$个圆。在每一个包含至少 3 个$P$中点的圆上，把这些点按顺序相邻地连接起来。再估计连接同一对点的边最多能重复多少次。
:::

::: exercise exr:altr-dominating-compute {level=2 compute=true}
使用`examples/D4/deletion`中的`Random`、`RandomDominating`和`GreedyDominating`。对于$n = 400$和$q = 0.02, 0.05, 0.1, 0.2$，画出图$G(n, q)$，求它的最小度$\delta$，并计算@thm:altr-dominating的界。以$p = \ln(\delta + 1)/(\delta + 1)$为参数运行随机方法20次，把随机集合的平均大小和贪心集合的大小分别与这个界比较。哪种方法得到的集合更小？随机方法的平均值是否始终低于这个界？
:::

::: exercise exr:altr-lean-complement {level=2 lean=true}
在 Mathlib 中，图是`SimpleGraph V`，其补图是`Gᶜ`，而`G.IsIndepSet s`表示集合`s`中没有两个顶点在`G`中相邻。用 Lean 陈述并证明：`s`是`G`的独立集，当且仅当它是`Gᶜ`的团。使用`SimpleGraph.isClique_compl`。然后解释为什么@thm:altr-independent给出了$\overline{G}$的一个团，它至少有$n/(2d)$个顶点。
:::
