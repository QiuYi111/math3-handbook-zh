---
title: 练习
---

::: exercise exr:tstb-turan-plus-edge {level=1}
在$T_2(8)$上添加一条边。新图有多少个三角形？将这个数与@thm:tstb-rademacher以及@eq:tstb-moon-moser比较。然后在$T_3(9)$上添加一条边，并数出含4个顶点的完全子图。
:::

::: exercise exr:tstb-five-vertices {level=1}
找出所有有5个顶点、5条边且不含三角形的图（同构意义下）。每个图至少要删除多少条边才能成为二部图？
:::

::: exercise exr:tstb-prism {level=1}
这个棱柱有两个三角形$1, 2, 3$和$1', 2', 3'$，以及边$11'$、$22'$、$33'$。求棱柱到$T_2(6) = K_{3,3}$的距离（按@def:tstb-edit-distance的意义）。
:::

::: exercise exr:tstb-23-edges {level=1}
一个图有10个顶点、23条边，且不含三角形。由@thm:tstb-furedi可知至少要删除多少条边才能成为二部图？@thm:tstb-efps给出什么数？@prop:tstb-nonbipartite怎么说？
:::

::: exercise exr:tstb-dense-conjecture {level=1}
用@thm:tstb-efps证明@rem:tstb-conjecture中关于$m \ge \frac{n^2}{5}$条边的图的猜想。在这个范围内，哪些$m$能让证明得到完整的数$\frac{n^2}{25}$？
:::

::: exercise exr:tstb-rademacher-sharp {level=2}
设$n \ge 3$，且$0 \le q \le \lceil n/2 \rceil - 1$。

1. 找出一个有$n$个顶点、$\lfloor n^2/4 \rfloor + q$条边且恰好有$q \lfloor n/2 \rfloor$个三角形的图。由此说明，对每个$n \ge 3$，@thm:tstb-rademacher的上界都能取到。
2. 设$n \ge 5$为奇数。在$T_2(n)$的较小部中添加一条边。这个图有多少个三角形？
3. $q$较大时，三角形会更少。找出一个有6个顶点、$9 + 3$条边且三角形少于$3 \cdot 3$个的图。
:::

::: exercise exr:tstb-moon-moser-edges {level=2}
设$G$是一个有$n$个顶点和$m \ge 1$条边的图。

1. 证明：@eq:tstb-moon-moser在$s = 2$时就是@prop:tur-triangle-count的界。
2. 回顾@thm:tstb-moon-moser在$s = 2$时的证明过程。证明：等号成立当且仅当所有顶点的度数都相等，并且每条边之外的每个顶点都至少与该边的一个端点相邻。
3. 证明这些图是具有至少两个部分且各部分大小相等的完全多部图。
:::

::: exercise exr:tstb-majorizing-graphs {level=2}
@thm:tstb-degree-majorization中的支配图$H$依赖于选择，其他图也可以支配$G$。

1. 设$G$为5圈，$r = 2$。求构造能产生的所有图$H$。在固定顶点集$\{1, 2, 3, 4, 5\}$上共有多少个这样的图？
2. 设$G$由两条不相交的边$ab$和$cd$组成，且$r = 2$。证明$K_{1,3}$的一个副本和$K_{2,2}$的一个副本都支配$G$。构造能得到其中哪一个？
3. 设$G$是一个三角形与一条有3个顶点的路径的不相交并，且$r = 3$。证明：选两种不同的$x_1$会得到边数不同的图$H$。
:::

::: exercise exr:tstb-best-nonbipartite {level=2}
1. 对每个$n \ge 5$，找出一个有$n$个顶点、$\lfloor \frac{(n-1)^2}{4} \rfloor + 1$条边且不含三角形的图，该图不是二部图。
2. 将5圈的顶点按顺序分别替换为含1、2、2、2、1个顶点的独立集，并把相邻的集合完全连接。证明这个有8个顶点的图的边数等于第1部分中的图，且它与你在$n = 8$时得到的图不同构。
:::

::: exercise exr:tstb-pentagon-clique {level=2}
设$r \ge 2$，并设$G$为5圈与$K_{r-2}$的联图。

1. 证明$G$不含$K_{r+1}$，且不是$r$-部图。求出$\delta(G)/n$，并与$\frac{3r - 4}{3r - 1}$比较。
2. 设$r \ge 3$、$a \ge 1$和$b \ge 1$。将五边形的爆破部分与大小为$a$和$r - 2$的独立集连接，这些独立集的大小分别为$b$，且任意两个之间完全连接。证明$\delta(G)/n \le \frac{3r - 4}{3r - 1}$，等号成立当且仅当$b = 3a$。
3. 在第二部分中，我们使用独立集而非单个顶点，是因为独立集可以同时表示多个互不相邻的顶点，从而更有效地刻画图的结构特性。单个顶点无法反映整体的连接关系，而独立集能够体现一组彼此之间无边相连的顶点集合，这在分析图的性质时更为有力。因此，@ex:tstb-join采用独立集以增强表达的准确性和完整性。
:::

::: exercise exr:tstb-large-cut {level=2}
每个图都有一个二部子图，至少含原图一半的边（@prop:large-cut）。设$G$是连通图，有$n \ge 1$个顶点和$m$条边。本题中你将把这个下界提高约$\frac{n}{4}$。

1. 设$V$是若干非空集合$W_1, \dots, W_k$的不相交并，使得每个诱导子图$G[W_i]$是星图或单个顶点。设$f$为集合$W_i$内部的边数。证明$G$存在一个二部子图，其边数至少为$\frac{m}{2} + \frac{f}{2}$。（对每个$i$，随机选择星图的哪一侧属于左侧。）
2. 证明$V$有这样一个划分，至多只有一个单点集。（取一棵有根生成树，并选一个离根尽可能远的叶子。）
3. 由此推出$G$有一个二部子图，至少含$\frac{m}{2} + \frac{n-1}{4}$条边；并证明当$K_n$中的$n$为奇数时等号成立。
:::

::: exercise exr:tstb-compute-distance {level=2 compute=true}
用`examples/D7/stability`中的`TriangleFree`和`Distance`。对每个$n \le 9$，求有$n$个顶点的不含三角形图要变成二部图最多需要删除的边数，以及达到这个最大值的边数。与$\lfloor n^2/25 \rfloor$比较。对哪些$n$，Erdős 的猜想不成立？
:::

::: exercise exr:tstb-lean-five {level=2 lean=true}
在 Mathlib 中，`G.CliqueFree 3`表示图`G`不含三角形，`G.edgeFinset`是它的边集，`SimpleGraph.turanNumber n r`是数$t_r(n)$。

1. 证明 `turanNumber 5 2 = 6`。
2. 证明：有5个顶点的不含三角形图最多有6条边。使用 Turán 定理`SimpleGraph.CliqueFree.card_edgeFinset_le`。
:::

::: exercise exr:tstb-majorization-equality {level=3}
设$r \ge 1$，设$G$是有$n \ge 1$个顶点且不含$K_{r+1}$的图。若在同顶点集上，每个在度数上支配$G$的$r$部图$H$都与$G$的度数相同，则称$G$为 *紧* 的。

1. 证明紧图是完全多部图。证明它恰好有$r$个非空部分，或者它是满足$n < r$的$K_n$。
2. 设$G$是完全多部图，恰好有$r$个非空部分。证明$G$是紧的。（若$W(v)$是$H$中包含$v$的独立集，那么$\sum_v \frac{1}{\lvert W(v) \rvert}$是什么？）
3. 找出一个紧图$G$和一个$2$部图$H \ne G$，它支配$G$。
:::

::: exercise exr:tstb-stability-k4 {level=3}
本题讨论不含$K_4$的图的@thm:tstb-stability。

1. 证明当$0 < \varepsilon \le 1$时$\delta = \frac{\varepsilon^2}{6}$成立。对$\varepsilon = 0.1$和$n = 600$，它允许比$t_3(n)$少多少条边？
2. 设$0 \le a < k$，且$n = 3k$，并设$H$是各部分顶点数分别为$k + a$、$k$、$k - a$的完全三分图。证明$H$有$t_3(n) - a^2$条边，且它到$T_3(n)$的距离恰好是$2ak - a^2$。
3. 设$0 < \varepsilon < \frac{1}{9}$，并设$\delta$是使该定理在$r = 3$和这个$\varepsilon$下成立的任意数。证明$\delta \le 9 \varepsilon^2$。所以第1部分中的平方是必要的。
:::

::: exercise exr:tstb-turan-plus-one {level=3}
设$r \ge 2$，并设$n \ge 2r$能被$r$整除；设$G$有$n$个顶点和$t_r(n) + 1$条边。

1. 证明：给$T_r(n)$添加一条边后，恰好有$\left( \frac{n}{r} \right)^{r-1}$个含$r + 1$个顶点的完全子图。
2. 设实数$x$满足$t_r(n) + 1 = \left( 1 - \frac{1}{x} \right) \frac{n^2}{2}$。证明$\frac{1}{x} = \frac{1}{r} - \frac{2}{n^2}$，且$x > r$。
3. 用@cor:tstb-many-cliques证明$G$至少有$\frac{2}{r + 1} \left( \frac{n}{r} \right)^{r-1}$个含$r + 1$个顶点的完全子图。所以第1部分的图在相差因子$\frac{r+1}{2}$的范围内是最优的。这对$r = 2$说明了什么？
:::

::: exercise exr:tstb-pentagon-map {level=3}
从$G$到$\{1, 2, 3, 4, 5\}$上的5圈的同态是一个映射$f$：$V$→$\{1, 2, 3, 4, 5\}$，使得对$G$的每条边$uv$，$f(u)$和$f(v)$在圈上相邻。设$G$是一个有$n \ge 1$个顶点、不含三角形且满足$\delta(G) > \frac{3n}{8}$的图。你需证明$G$有到5圈的同态。下标都按模5计算。

1. 证明$G$是二部图或包含一个5圈$v_1 v_2 v_3 v_4 v_5$。
2. 设$A_i$是与$v_{i-1}$和$v_{i+1}$都相邻的顶点集合，设$B$是不属于任何$A_i$的顶点集合。证明$\lvert B \rvert < \frac{n}{8}$和$\lvert A_i \rvert < \frac{n}{4}$。证明$A_1 \cup \dots \cup A_5$内每条边都连接某个$A_i$和$A_{i+1}$。
3. 设$b$与$a_1 \in A_1$及$a_2 \in A_2$相邻。证明$G$的每一个顶点至多与列表$b, a_1, a_2, v_1, \dots, v_5$中的8个项中的3个相邻。推导出矛盾。
4. 对每一个$b \in B$，都存在唯一的$i$，使得$b$在$A_{i-1}$和$A_{i+1}$中有邻居，并且在其他任何集合$A_j$中都没有邻居。完成证明。对于一条端点都在$B$的边$bb'$，一个包含8个条目的列表再次有所帮助。
5. 证明@ex:tstb-run中有8个顶点的图的最小度为$\frac{3n}{8}$，且不存在到5圈的同态。
:::

::: exercise exr:tstb-book {level=4 source=bollobasnikiforov2005}
设$G$有$n$个顶点和$m > \frac{n^2}{4}$条边。由@thm:tur-mantel，它有三角形。你需证明：存在一条边属于多于$\frac{n}{6}$个三角形；更强的结果见[@bollobasnikiforov2005]。对边$e$，令$t_e$为包含$e$的三角形数，令$b$为最大的$t_e$。令$T$为三角形的总数，令$t(v)$为包含$v$的三角形数。

1. 证明$\sum_e t_e = 3T$，以及$\sum_{e = uv} t_e (d(u) + d(v)) = 2 S$且$S = \sum_v t(v) d(v)$。
2. 设$x, y, z$构成一个三角形。证明$d(x) + d(y) + d(z) \le n + t_{xy} + t_{yz} + t_{xz}$。推得$S \le nT + \sum_e t_e^2$。
3. 说明为何$\sum_{e = uv} (b - t_e)(n + t_e - d(u) - d(v)) \ge 0$。
4. 展开这个和，并证明 $b \left( nm - \sum_v d(v)^2 \right) + (6b - n) T \ge 0$。
5. 证明 $\sum_v d(v)^2 > nm$，并结束。
:::

## 谈谈它

- 告诉朋友，以$K_{5,5}$为例说明稳定性是什么意思。在10个顶点且不含三角形的图中，哪些图接近它？哪一个有20条边却不接近？
- Rademacher的证明删去一个顶点，Moon和Moser的不等式计算配对，Füredi的定理构建部分。这些方法各自最适合哪些问题？
- 编辑距离是否能很好地表示两个图相似？找出两个在你看来相似但编辑距离较大的图。
- *教学* 用五边形的扩张（blow-up）在黑板上讲解@thm:tstb-furedi的证明。画出各个部分，说明不等式@eq:tstb-greedy在每个顶点处都取等号。定理允许删除5个顶点，而构造只删除了4个。证明在哪一步失去了一个？
- 项目：寻找有11个或12个顶点、需要删去许多顶点才能变成无三角形图的图。可以从各部分大小不等的五边形扩张图出发，也可以小步改动一个图，保留效果好的改动。把你的最佳结果与$\frac{n^2}{25}$以及@thm:tstb-efps给出的界比较。
