---
title: 答案与解法
---

## 自我检测

::: answer chk:hcon-opening
1. 有七种：四个星形图$K_{1,3}$和三个4圈图，它们就是图$K_{2,2}$。在四个顶点上，不含三角形的极大图没有奇数圈，因此它是二部图，而且是完全二部图。
2. 然后@eq:hcon-short-list给出界$2^{(1/2 + \varepsilon) n^2}$。这比$[n]$上所有图的个数$2^{\binom n2}$更差。
3. 假设没有$y_j$同时连接$x_1$和$x_2$。那么我们可以添加边$x_1 x_2$，且不会产生三角形。
:::

::: answer chk:hcon-graphs
1. 我们询问顶点1，答案是“否”。路径$2, 3, \dots, 8$仍然存在。第一个有两个开放邻点的顶点是3，答案是“否”。现在$2, 4, 5, 6, 7, 8$是开放的，5是第一个有两个开放邻点的顶点。答案是“是”，所以移除$4, 5, 6$。还剩三个顶点是开放的：$S(I) = \{5\}$、$A(I) = \{2, 7, 8\}$。
2. 在每个开集中，所有度数都相等，因此我们按此顺序询问$v_1, v_2, \dots$。最后一个顶点$v_n$永远不会被询问。所以当$1 \le i \le n - 1$时，指纹是$\emptyset$和$\{v_i\}$。集合$\emptyset$和$\{v_n\}$的指纹都是$\emptyset$。
3. 它给出了$F_m$中所有次数的下界$d - 1$。这个下界用于界$d \le \sqrt m + 2$和不等式$\sum_z d_U(z) \ge D \lvert U \rvert$，从而使$G$变得稠密。
:::

::: answer chk:hcon-lemma
1. $\Delta_\ell$中的三个数都是1。对于$\ell = 1$，我们需要$1 \le \frac1r$，所以$r = 1$。对于$\ell = 3$，我们需要$(b/7)^2 \ge 1$，所以$b \ge 7$。
2. $\ell = 1$的那个。
3. 这句话定义了一个关于$I$的函数。但这个定义要求的是关于$S(I)$的函数。我们必须证明具有相同指纹的两个独立集有相同的容器。若不具备这一性质，就无法对容器进行计数。
:::

::: answer chk:hcon-proof
1. 三元组$235, 246, 257$和$347$仍然存在。数字2出现在其中三个三元组里，其他每个数字最多出现在两个三元组中。因此接下来询问数字2。
2. @alg:hcon-round的第5步需要它，@lem:hcon-round的第二部分也需要它。没有它，集合$T$在$\mathcal{G}^*$中可能有很大的度。那么下一个族不满足它的度界，我们也就不知道下一轮会排除很多顶点。
3. 至多有两轮。第一轮从边列出单个顶点。如果第一轮本身没有排除足够多的顶点，第二轮就询问这个列表中的顶点。所有回答都是“否”，所以第二轮排除了全部这些顶点。
:::

::: answer chk:hcon-main
1. 这个图有4个顶点和5条边，因此$\frac{5-1}{4-2} = 2$。它内部的三角形也给出2。其他子图给出的值更小。所以$m_2 = 2$。
2. 过程立刻停止。所以$S = \emptyset$和$f(S) = V$。
3. 由@ex:hcon-two-densities$m_2(C_4) = \frac32$，所以幂是$n^{2 - 2/3} = n^{4/3}$。不含4圈的图可以有约$\frac12 n^{3/2}$条边。所以当$n$很大时，指纹只是这种图的一小部分。
:::

::: answer chk:hcon-counting
1. 极限是$\frac13$。由 Turán 定理，$\operatorname{ex}(n, K_4) = \big( \frac13 + o(1) \big) n^2$。
2. 我们取$\varepsilon' = 0.001$。然后$D \le (0.25 - 0.24 + 0.006)\, n^2 = 0.016\, n^2$。
3. 所有这些容器合起来最多包含$2^{(1/4 - \eta) n^2 + o(n^2)}$个子图。这只是$2^{\lfloor n^2/4 \rfloor}$个或更多无三角形图的一小部分。
:::

::: answer chk:hcon-random-turan
1. 由@ex:hcon-two-densities$m_2(K_4) = \frac52$。所以它对$0 \le a < \frac25$成立：此时对所有大的$n$，都有$n^{-a} \ge C n^{-2/5}$。对于$a = \frac25$，常数$C$是关键。
2. 在第一步中，如果$V_p$包含$I$，那么它也包含$S(I)$，这一情况的概率是$p^{\lvert S \rvert}$。正是这个因子使所有指纹的总和变得很小。
3. 三角形。它给出最大值 2，而整个图只给出$\frac{4-1}{4-2} = \frac32$。
:::

::: answer chk:hcon-applications
1. 容器$\{2, 3, 4, 5\}$。容器里的和是$2 + 2 = 4$和$2 + 3 = 5$。
2. 两个元素的和至少为$2 \lfloor n/2 \rfloor + 2 > n$。因此它不属于这个集合。这个集合有$n - \lfloor n/2 \rfloor = \lceil n/2 \rceil$个元素。
3. 这样一条边$\{x, 2x\}$只有两个元素，但所有边都必须有三个元素。我们只需要每个无和集都是独立集。如果去掉一些禁止集，这一性质仍成立。
:::

::: answer chk:hcon-computing
1. 当达到$z = 2$且集合中有1时，因为$1 + 1 = 2$，`sums`的第2位是1。所以测试失败，2不会被放入集合。
2. 顶点$v$有两个开放邻点。回答“是”会移除$v$以及这两个邻点。
3. 它是$R = 20$。当$R < 20$时，算法先询问顶点1，集合$\{1\}$的指纹是$\{1\}$。
:::

## 练习题

::: solution exr:hcon-two-densities
*图 $K_{3,3}$。* 它有 6 个顶点和 9 条边，给出 $\frac{9-1}{6-2} = 2$。一个含 5 个顶点的子图最多有$K_{2,3}$的 6 条边，最多给出 $\frac53$。一个含 4 个顶点的子图最多有 4 条边，最多给出 $\frac32$。一个含 3 个顶点的子图最多给出 1。因此 $m_2(K_{3,3}) = 2$，幂是 $n^{-1/2}$。

*图 $K_5$。* 一个含$v$个顶点的子图最多有$\binom v2$条边，并且
$$ \frac{\binom v2 - 1}{v - 2} = \frac{(v-2)(v+1)}{2(v-2)} = \frac{v+1}{2} . $$
这在$v = 5$时最大。所以$m_2(K_5) = 3$，幂是$n^{-1/3}$。
:::

::: solution exr:hcon-four-cycles
1. 它有$N = \binom n2$个顶点。四个点组成三个4圈。所以它有$3 \binom n4$条边。
2. 一对$xy$位于4圈$x, y, z, w$中，其中另外两个点$z, w$的有序选取。因此$\Delta_1 = (n-2)(n-3)$。两个有公共点的对$xy, yz$位于$n - 3$个圈中，每选一个第四点就对应一个圈。两个没有公共点的对位于2个圈中。对于$n \ge 5$，我们有$n - 3 \ge 2$，所以$\Delta_2 = n - 3$。4圈的三条边构成一条路径，这三条边决定了第四条边。因此$\Delta_3 = \Delta_4 = 1$。
3. 我们需要 $r \le e/\Delta_1$。$\mathcal{C}_n$的每个顶点的度都是 $\Delta_1$，所以 $4 e = N \Delta_1$。因此条件是 $r \le \frac N4$，最大值是 $\big\lfloor \frac14 \binom n2 \big\rfloor$。
:::

::: solution exr:hcon-maximal-five
1. 假设$G$包含一个5圈。第六条边是这个圈的弦，会形成一个三角形。因此$G$就是这个5圈。假设$G$不含5圈。它不含三角形，因此没有奇圈，是二部图，两部分为$A$和$B$。在$A$与$B$之间的所有边都可以添加而不形成三角形，因此它们都在$G$中。两部分都非空，因为不含边的图不是极大图。
2. 这些图都是极大的：在完全二部图的一侧添加一条新边，会与另一侧的每个顶点构成一个三角形。共有5个星图$K_{1,4}$，$\binom52 = 10$个$K_{2,3}$图，以及$\frac{4!}{2} = 12$个圈图。合起来共有27个。
:::

::: solution exr:hcon-sum-free-four
它们是
$$ \emptyset, \ \{1\}, \ \{2\}, \ \{3\}, \ \{4\}, \ \{1, 3\}, \ \{1, 4\}, \ \{2, 3\}, \ \{3, 4\} . $$
$\{1, 2\}$和$\{2, 4\}$没有出现，是因为$1 + 1 = 2$和$2 + 2 = 4$。一个有三个元素的集合，要么包含其中一对，要么是$\{1, 3, 4\}$，而$1 + 3 = 4$。因此共有9个无和子集。列表中的四对都不包含在更大的集合中。
:::

::: solution exr:hcon-path-seven
1. *集合$\{2, 5, 7\}$。* 第一个度为2的顶点是2，答案是“是”。所以移除$1, 2, 3$。在路径$4, 5, 6, 7$中，第一个度为2的顶点是5。答案是“是”，所以移除$4, 5, 6$。因此得到$S = \{2, 5\}$和$A = \{7\}$。

*集合$\{1, 3, 7\}$。* 对2、4和6的回答都是“否”。现在$1, 3, 5, 7$是开放的。这四个顶点之间没有边，我们询问顶点1。答案是“是”。所以得到$S = \{1\}$和$A = \{3, 5, 7\}$。

2. 其他的运行过程也以同样的方式得到。

| $S(I)$ | $A(I)$ | 独立集的个数 $I$ |
| --- | --- | --- |
| $\emptyset$ | $\{3, 5, 7\}$ | 8 |
| $\{1\}$ | $\{3, 5, 7\}$ | 8 |
| $\{2\}$ | $\{4, 6, 7\}$ | 6 |
| $\{4\}$ | $\{1, 6, 7\}$ | 6 |
| $\{6\}$ | $\{1, 3\}$ | 4 |
| $\{2, 5\}$ | $\{7\}$ | 2 |

和为34，这正是该路径的所有独立集的个数。
:::

::: solution exr:hcon-same-fingerprint
1. 如果$J$与$S(J) = S$独立，那么由@lem:hcon-graph-container可得$A(J) = A$，且$S \subseteq J \subseteq S \cup A$。所以$J = S \cup T$，其中$T = J \setminus S \subseteq A$，且$T$是独立的。

现在设$T \subseteq A$是独立的，且设$J = S \cup T$。由于$S$中成员的邻居已被移除，$A$中没有顶点是$S$中成员的邻居。因此$J$是独立的。我们比较$I$和$J$的运行过程。在$I$的运行过程中被询问的顶点$v$已被移除，所以$v \notin A$，于是$v \notin T$。因此$v \in J$当且仅当$v \in S$，而这当且仅当$v \in I$时成立。所有答案一致。所以运行过程相同，且$S(J) = S$。

在8-圈的表格中，我们计算独立子集的个数$A(I)$。集合$\{2, 4, 6, 8\}$没有边，贡献$2^4 = 16$。集合$\{3\} \cup \{5, 6, 7\}$贡献$2 \cdot 5 = 10$。路径$5, 6, 7, 8$贡献8。集合$\{2\} \cup \{7, 8\}$贡献$2 \cdot 3 = 6$。集合$\{2, 4\}$和$\{6, 7\}$分别贡献4和3。

2. 设$S = S(I)$为新规则。我们证明$S$的运行结果等于$I$的运行结果。假设它们在某一步之前一致，令$M$为开顶点中度数最大的顶点集合。若$M \cap I$为空，则$M \cap S$也为空，两个运行均取$M$的第一个顶点并回答“否”。若$M \cap I$非空，则$I$的运行取其第一个顶点$v$并将其放入$S$。因此$v \in M \cap S$。由于$M \cap S \subseteq M \cap I$，顶点$v$也是$M \cap S$的第一个顶点。因此$S$的运行也会取该顶点。故集合$A(I)$是仅使用$S$的运行结果，容器$S \cup A(I)$由$S$决定。
:::

::: solution exr:hcon-regular
1. $U$中顶点度数之和为$d \lvert U \rvert$。它统计了$U$内部每条边两次，统计了$U$到$V \setminus U$的每条边一次。第二种类型的边至多有$d(n - \lvert U \rvert)$条。因此$2 e(G[U]) \ge d \lvert U \rvert - d (n - \lvert U \rvert)$。
2. 设$A$为满足$\lvert A \rvert > R$的开放集。由第1部分可知，它的平均度至少为
$$ d \Big( 2 - \frac{n}{\lvert A \rvert} \Big) \ge d \Big( 2 - \frac{2}{1 + \varepsilon} \Big) = \frac{2 \varepsilon d}{1 + \varepsilon} \ge \varepsilon d . $$
所以每个“是”的回答都会移除超过$\varepsilon d$个顶点。所有被移除的顶点互不相同。因此“是”的回答最多有$\frac{n}{\varepsilon d}$个。
3. 一个独立集由它的指纹$S$和$A(I)$的一个子集给出，而$A(I)$只依赖于$S$。我们对$0 < x \le n$使用$\sum_{s \le x} \binom ns \le \big( \frac{en}{x} \big)^x$。取$\varepsilon = d^{-1/2}$和$x = \frac{n}{\sqrt d}$，独立集的个数至多为
$$ \big( e \sqrt d\, \big)^{n / \sqrt d} \cdot 2^{(1 + 1/\sqrt d)\, n/2} . $$
所以$\eta(d) = \frac{1}{\sqrt d} \log_2 (e \sqrt d) + \frac{1}{2 \sqrt d}$，而它趋于0。
4. 取$\frac{n}{2d}$个互不相交的$K_{d,d}$。所有度数都是$d$。每个副本都有超过$2^d$个独立集，即它两侧的所有子集。所以至少有$(2^d)^{n/(2d)} = 2^{n/2}$个独立集。
:::

::: solution exr:hcon-few-triangles
1. 设$D$为删去后能使$W$成为二部图的最少边数。由@lem:tstb-far可知
$$ \frac{1000}{6} \big( 245\,000 + D - 250\,000 \big) \le 10^6 . $$
所以 $D \le 6000 + 5000 = 11\,000$。
2. 取$D = 0$，得到$m \le 250\,000 + 6000 = 256\,000$。
3. 共有$\binom{1000}{3} = 166\,167\,000$个三角形，其中$10^6$约占$0.6$%。
:::

::: solution exr:hcon-lower-bound
1. $A$中任意两个顶点在$B$中有公共邻居，除非出现概率为$\big( \frac34 \big)^{\lvert B \rvert}$的例外，因为每个$y \in B$以概率$\frac14$与二者都相连。同理，$B$中任意两个顶点也有公共邻居，只是指数换成$\lvert A \rvert$。这样的顶点对最多有$n^2$个。所以以至少$1 - n^2 \big( \frac34 \big)^{\lfloor n/2 \rfloor}$的概率，同一侧的任意两个顶点都有公共邻居。于是图是连通的：$A$的所有顶点在同一个连通分量中，$B$的所有顶点在同一个连通分量中，并且$A$与$B$之间有一条边。
2. 由第1部分可知，对每种二分，以这两侧为两侧的$2^{\lfloor n^2/4 \rfloor}$个二部图中，有$1 - o(1)$个是连通的。在连通的二部图中，两侧由图本身确定。因此不同的二分给出不同的连通图。分成大小为$\lfloor n/2 \rfloor$和$\lceil n/2 \rceil$的两侧的二分个数，当$n$为奇数时为$\binom{n}{\lfloor n/2 \rfloor}$，当$n$为偶数时则为其一半。
3. 新增的因子至多为$2^n$，且$2^n = 2^{o(n^2)}$。该定理看不到这样的因子。
:::

::: solution exr:hcon-density
1. 设$H$包含一个有$\ell$个顶点的环。这个子图产生$m_2(H) \ge \frac{\ell - 1}{\ell - 2} > 1$。
2. 设$v = v(H)$，$e = e(H)$。若$e \le v$，则$\frac ev \le 1 < m_2(H)$。设$e > v$，则
$$ v(e - 1) - e(v - 2) = 2e - v > 0 , $$
所以 $m_2(H) \ge \frac{e-1}{v-2} > \frac ev$。现在设 $F$ 是一个子图。如果它有环，则 $m_2(H) \ge m_2(F) > \frac{e(F)}{v(F)}$，因为 $F$ 的每一个子图都是 $H$ 的子图。如果它没有环，则 $e(F) < v(F)$，且商小于 1。
3. 设$\mu$为最大的商$e(F)/v(F)$。$H$的阈值是$n^{-1/\mu}$。由第2部分可知，它比$n^{-1/m_2(H)}$小一个$n$的幂的因子。因此当$p \ge C n^{-1/m_2(H)}$时，随机图通常包含$H$的副本。
4. 由第2部分可知，图$H$无圈，所以$\frac{e(H)}{v(H)} < 1$。如果$H$含有度数至少为2的顶点，那么$m_2(H) \ge 1$。所以最大度数不超过1，且$H$有$s \ge 1$条互不相邻的边。如果$s \ge 2$，那么其中两条给出$m_2(H) \ge \frac{2-1}{4-2} = \frac12 \ge \frac{s}{v(H)}$。如果$s = 1$，那么$m_2(H) = 0 < \frac{1}{v(H)}$。所以答案是：恰好是只有一条边的图。
:::

::: solution exr:hcon-progression-degrees
1. 设$D = \big\lfloor \frac{n-1}{k-1} \big\rfloor$为最大的可能$d$。对每一个$d \le D$，都有$n - (k-1)d$个等差数列。由$(k-1) D \le n - 1$可知
$$ e(\mathcal{P}) = \sum_{d=1}^{D} \big( n - (k-1) d \big) = D \Big( n - \frac{(k-1)(D+1)}{2} \Big) \ge \frac{D (n - k + 2)}{2} . $$
又有$D \ge \frac{n - 1 - (k-2)}{k-1} = \frac{n - (k-1)}{k-1}$。由$k - 1 \le \frac n4$可知，$n - (k-1)$和$n - k + 2$都至少为$\frac34 n$。所以$e(\mathcal{P}) \ge \frac{9 n^2}{32 (k-1)} \ge \frac{n^2}{4(k-1)}$。
2. 一个数可以是第一项、第二项、……或第$k$项。每个位置至多有$D$种$d$的选择。所以$\Delta_1 \le k D \le \frac{k}{k-1} n \le 2n$。如果一个等差数列含有两个给定的数，那么这两个数所在的位置就确定了它，而位置对共有$\binom k2$个。所以$\Delta_2 \le \binom k2$，并且由@eq:hcon-delta-falls可知，同样的上界对$\ell \ge 2$也成立。
3. 我们有$r \ge 1$和$\frac{e(\mathcal{P})}{r} \ge \frac{n^2}{4(k-1)} \cdot \frac{8(k-1)}{n} = 2n$。这是$\ell = 1$的条件。对于$\ell \ge 2$，我们有$\frac bn \ge k^2 n^{-1/(k-1)}$和$\ell - 1 \le k - 1$。所以
$$ \Big( \frac bn \Big)^{\ell - 1} \frac{e(\mathcal{P})}{r} \ge 2 k^{2(\ell - 1)}\, n^{1 - (\ell-1)/(k-1)} \ge 2 k^2 \ge \binom k2 \ge \Delta_\ell(\mathcal{P}) . $$
:::

::: solution exr:hcon-count-containers
设$m = m_2(H)$。由@cor:hcon-number可知，容器至多有$\exp \big( C' n^{2 - 1/m} \log n \big)$个。对$n \ge 2$有$\binom n2 \ge \frac{n^2}{4}$。所以由并集界最多得到
$$ \exp \Big( C' n^{2 - 1/m} \log n - \frac{\varepsilon^2}{80}\, p n^2 \Big) . $$
如果$p \ge C n^{-1/m} \log n$且$C = 160\, C'/\varepsilon^2$，则它趋于0。所以这个简短证明对这些$p$成立。该定理改善了一个因子$\log n$。@lem:hcon-union中的因子$p^{\lvert S \rvert}$用于抵消对数项。
:::

::: solution exr:hcon-two-uniform
1. 我们有$e = \frac{dN}{2}$，$\Delta_1 = d$和$\Delta_2 = 1$。$\ell = 1$的条件是$r \le \frac N2$，所以$r = \lfloor \frac N2 \rfloor$。$\ell = 2$的条件是$1 \le \frac bN \cdot \frac{dN}{2r}$，即$b \ge \frac{2r}{d}$。所以$b = \lceil \frac{2r}{d} \rceil$，它大约是$\frac Nd$。该引理给出至多有$b$个元素的指纹，以及至多有$N - 2^{-6} \lfloor \frac N2 \rfloor$个元素的容器。
2. 设$\lvert A \rvert > \frac34 N$。由@exr:hcon-regular的第1部分可知，$G[A]$的平均度至少为$d \big( 2 - \frac{N}{\lvert A \rvert} \big) > \frac23 d$。所以每个“是”的回答都会移除超过$\frac23 d$个顶点。在最后一次回答“是”之前，被移除的顶点少于$\frac N4$个。所以$(\lvert S \rvert - 1) \cdot \frac23 d \le \frac N4$，且$\lvert S \rvert \le \frac{3N}{8d} + 1$。容器$S \cup A$至多有$\frac34 N + \frac{3N}{8d} + 1$个元素。$S$的界在两部分的阶相同，但这个容器小得多。
3. @alg:hcon-graph-container会立即排除所选顶点的邻居。该引理的第一轮只是把它们列入一张表。它们仍留在$V$中，仍可能被问到。它们在第二轮才被排除。表中一个顶点可以出现多次。所以该引理需要全集的规则，而@lem:hcon-round的证明中第（c）部分正是统计这条规则删去的内容。这部分在@sec:hcon-graphs中没有对应的内容。
:::

::: solution exr:hcon-k2t
如同证明@thm:hcon-c4-free一样，只需对所有足够大的$m$证明$g(m) \le e^{c \sqrt m}$。对其他$m$，我们使用$g(m) \le 2^m$。对$d \le \sqrt m / \log(m+1)$，至多有$e^{\sqrt m}$个有$d$个元素的集合$I$。所以设$d$大于这个数。

1. 如果$I$中的$t$个成员在$F_m$中有一个共同邻居$z$，那么$z$和$u_{m+1}$都会与它们全部相连。这是$K_{2,t}$。如果$F_m$的两个顶点有$t$个共同邻居，这也是$K_{2,t}$。超过两个的顶点，其共同邻居数不会比其中两个顶点更多。
2. $F_m$的每个顶点至少有$D$个邻点，因此这样选择是可行的。我们有$\frac{Du}{2m} \ge t$，所以$w \ge t$。数$\lvert U_z \rvert$的和是$Du$。其余各部分合起来少于$mw \le \frac{Du}{2}$个元素。因此，这些块合起来至少有$\frac{Du}{2}$个元素，且这样的块至少有$\frac{Du}{2w}$个。
3. 同一个$z$中的块互不相交。取自两个不同$z$的块中的$t$个顶点会构成一个$K_{2,t}$。因此，每条边恰好属于一个块，并且
$$ e(\mathcal{H}) \ge \frac{Du}{2w} \binom wt = \frac{Du}{2t} \binom{w-1}{t-1} . $$
顶点$x$至多属于$D$个块，每个块对应一个选定的邻点。在每个块中，它属于$\binom{w-1}{t-1}$条边。设$\ell \ge 2$。由第1部分可知，由$\ell$个顶点组成的集合至多属于$t - 1$个块，并且在每个块中属于$\binom{w-\ell}{t-\ell}$条边。
4. 取$r = \lfloor \frac{u}{2t} \rfloor$。它是正数，因为$\frac mD \ge 1$。于是$e(\mathcal{H})/r \ge D \binom{w-1}{t-1}$，并且$\ell = 1$的条件成立。对于$\ell \ge 2$，我们有
$$ \binom{w - \ell}{t - \ell} \Big/ \binom{w-1}{t-1} = \prod_{i=1}^{\ell-1} \frac{t - i}{w - i} \le \Big( \frac tw \Big)^{\ell-1} . $$
因此，只要$\frac{t-1}{D} \big( \frac tw \big)^{\ell - 1} \le \big( \frac bu \big)^{\ell-1}$对$2 \le \ell \le t$成立就足够了。当$m$很大时，有$D \ge t - 1$。这时$\ell = t$的条件最强，我们取
$$ b = \Big\lceil \frac{tu}{w} \Big( \frac{t-1}{D} \Big)^{1/(t-1)} \Big\rceil . $$
由$w \ge \frac{Du}{4m}$得到$b \le 1 + c_1 m D^{-1 - 1/(t-1)}$，其中常数$c_1$。当$m$很大时，有$D \ge \frac{\sqrt m}{2 \log(m+1)}$。所以
$$ b \le 1 + 4 c_1 m^{1/2 - 1/(2t-2)} \log^2(m+1) . $$
由第1部分可知，集合$I \cap U$在$\mathcal{H}$中是独立的。引理把$U$替换为容器，并至少移除$2^{-t(t+1)} r \ge 2^{-t(t+1)} \frac{u}{4t}$个顶点。因此，每一步中$\lvert U \rvert$都按一个常数因子缩小，总共至多$c_2 \log(m+1)$步。每个指纹至多有$(t-1) b$个元素。所以当$m$很大时，例如取$\gamma = \frac{1}{4t}$，它们合起来至多有$m^{1/2 - \gamma}$个元素。
5. 我们从$U = V(F_m)$开始。当$m$很大时，它至少有$2tm/D$个顶点。如果我们固定第2部分的选择，每一步的超图都由$U$决定。因此，最后得到的集合$U$由指纹序列决定。我们把这一序列写成一个词，在每个指纹末尾加一个新字母$\ast$。它至多有$m^{1/2 - \gamma} + c_2 \log(m+1)$个字母，字母表有$m + 1$个字母。所以当$m$很大时，这样的序列至多有$e^{\sqrt m}$个。

集合$I$是最后一个$U$的子集，后者少于$R = 2tm/D$个元素。若$d > R$，则不存在这样的$I$。若不然，则由$D \ge \frac d2$可知，至多有
$$ \binom{\lfloor R \rfloor}{d} \le \Big( \frac{eR}{d} \Big)^d \le \Big( \frac{4etm}{d^2} \Big)^d \le \exp \Big( \frac 2e \sqrt{4etm} \Big) $$
种选择$I$，每种对应一个序列。我们对$d$的至多$c_0 \sqrt m$个值求和。于是$g(m) \le e^{c \sqrt m}$，再由@eq:hcon-c4-product完成证明。
:::

::: solution exr:hcon-random-progressions
1. 设$d \le \frac{\eta n}{4M}$。满足$(M-1) d < x \le n - (M-1) d$的数$x$恰好属于$M$个等差数列$Q$。集合$A$中不属于这一类的元素至多有$2(M-1) d \le \frac{\eta n}{2}$个。所以$\sum_Q \lvert A \cap Q \rvert \ge \frac{\eta n}{2} M$。$Q$这类等差数列至多有$n$个。其中，在$A$中元素少于$\frac \eta4 M$个的等差数列对总和至多贡献$\frac{\eta n}{4} M$。因此其余的至少贡献$\frac{\eta n}{4} M$，而每个至多贡献$M$。
2. 当$n \ge 4M/\eta$时，至少有$\frac{\eta n}{8M}$个$d$值。因此，至少有$\frac{\eta n}{8M} \cdot \frac{\eta n}{4}$个等差数列$Q$在$A$中至少有$\frac \eta4 M$个元素。每个都形如$[M]$，所以它在$A$中包含一个三项等差数列。一个三项等差数列至多属于$M^2$个$Q$中的这么多：它在$Q$中前两项的位置决定了$Q$。所以$A$至少包含$\frac{\eta^2 n^2}{32 M^3}$个三项等差数列。
3. 数$v$至多作为$\frac n2$个等差数列的中项，至多作为$\frac n2$个等差数列的首项或末项。所以$\Delta_1 \le n$。两个数至多属于3个等差数列，每个对应一对位置，并且$\Delta_3 \le 1$。我们用@cor:hcon-iterate，取$k = 3$、$N = n$以及
$$ E = c n^2 , \qquad r = \lfloor c n \rfloor , \qquad b = \lceil \sqrt n\, \rceil , $$
对$n \ge \max(9, \frac1c)$。于是$\frac Er \ge n$。条件为$n \le n$、$3 \le b$和$1 \le \frac{b^2}{n}$，它们都成立。因此，每个不含三项等差数列的集合$I \subseteq [n]$都有一个子集$S$，满足$I \subseteq f(S)$，其中$f(S)$包含少于$c n^2$个三项等差数列。由第2部分，当$n \ge 4M/\eta$时$\lvert f(S) \rvert < \eta n = \frac \delta4 n$。取$b \le 2 \sqrt n$和$r \ge \frac{cn}{2}$，我们得到
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bn}{r} \le K \sqrt n , \qquad K = \frac{2^{15}}{c} . $$
4. 我们对$V = [n]$、$\alpha = 0$和$\varepsilon = \delta$用@lem:hcon-union。族$\mathcal{I}$由不含三项等差数列的集合组成。设$C = 400 K/\delta^3$。对$p \ge C n^{-1/2}$，有$\frac{\delta^3}{400}\, p n \ge K \sqrt n \ge \lvert S \rvert$。所以$V_p$包含$\mathcal{I}$中一个至少$\delta p n$个元素的集合的概率至多为$e^{-\delta^2 p n/40}$。这趋于0，因为$p n \ge C \sqrt n$。
:::

::: solution exr:hcon-two-colors
1. 设$n \ge 6$。在$[n]$中取六个点，使其中任意两点都不在$D$中。如果一对点在$W_1$中，就给它颜色1，否则给颜色2。于是这对点属于$W_2$。存在一个单色三角形，所以这六个点中包含颜色为$W_1$或颜色为$W_2$的三角形。每个三角形属于$\binom{n-3}{3}$个六点集，每对点属于$\binom{n-2}{4}$个六点集。所以
$$ \binom n6 \le 2 \varepsilon n^3 \binom{n-3}{3} + \lvert D \rvert \binom{n-2}{4} . $$
两边除以$\binom{n-2}{4}$，得到
$$ \lvert D \rvert \ge \frac{n(n-1)}{30} - \frac{8 \varepsilon n^3}{n-2} = \Big( \frac{1}{30} - \frac{8}{1000} + o(1) \Big) n^2 . $$
由于$\frac{1}{30} - \frac{8}{1000} > 0.025 > \frac{1}{60}$，当$n$足够大时，断言成立。
2. 设$G_1$和$G_2$是两种颜色的图，$S_i$是$G_i$的指纹。则$S_1 \cup S_2 \subseteq G(n, p)$。$G(n, p)$的每条边都属于$f(S_1)$或$f(S_2)$。所以$D$中没有一对是$G(n, p)$的边。由第1部分可知，对充分大的$n$有$\lvert D \rvert \ge \frac{n^2}{60}$。
3. 集合$D$与集合$T = S_1 \cup S_2$不相交。所以给定$S_1$和$S_2$时，第2部分两个事件的概率是$p^{\lvert T \rvert} (1 - p)^{\lvert D \rvert} \le p^{\lvert T \rvert} e^{-p n^2/60}$。由$s$个元素组成的集合$T$至多是$3^s$对$(S_1, S_2)$的并，因为每个元素只属于$S_1$、只属于$S_2$，或者同时属于两者。我们有$s \le 2 K n^{3/2}$。对所有对求和，就得到习题中的上界。

设$N = \binom n2$和$\mu = \frac{1}{2000}$，并设$q = 3 \mu p N$。我们取$C = 6000 K$。对$n \ge 2$，有$N \ge \frac{n^2}{4}$，所以$q \ge \frac{3}{8000}\, C n^{3/2} \ge 2 K n^{3/2}$。如同@lem:hcon-union的证明中那样，
$$ \sum_{s \le q} \binom Ns (3p)^s \le \sum_{s \le q} \frac{(3pN)^s}{s!} \le \mu^{-q} e^q = \exp \big( \mu ( 1 + \log 2000 ) \cdot 3 p N \big) . $$
这里$\log 2000 < 7.7$，$3N \le \frac32 n^2$，所以指数至多为$0.0066\, p n^2$。由于$\frac{1}{60} > 0.0166$，概率至多为$e^{-0.01 p n^2}$。这趋于0，因为$p n^2 \ge C n^{3/2}$。
:::

::: solution exr:hcon-explicit
1. 我们有$\Delta_1 \le n$和$\Delta_2 = \Delta_3 = 1$，以及$\frac Er \ge n$。此外$\frac bN \ge \frac{2 b}{n^2} \ge 2 n^{-1/2}$。所以$\frac bN \cdot n \ge 2 \sqrt n \ge 1$和$\big( \frac bN \big)^2 n \ge 4 \ge 1$，并且@eq:hcon-iterate-condition成立。当$n$很大时，有$b \le 2 n^{3/2}$、$r \ge \frac12 \varepsilon' n^2$和$N \le \frac12 n^2$。所以
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bN}{r} \le 2^{13} \cdot \frac{2 n^{3/2}}{\varepsilon'} = \frac{100 \cdot 2^{14}}{\varepsilon}\, n^{3/2} . $$
2. 设容器有$m$条边。它少于$\varepsilon' n^3$个三角形。对@lem:tstb-far取$D = 0$，得到$m < \frac{n^2}{4} + 6 \varepsilon' n^2 = \frac{n^2}{4} + 0.06\, \varepsilon n^2$。另一方面，
$$ \Big( \frac12 + \frac \varepsilon4 \Big) N = \frac{n^2}{4} + 0.125\, \varepsilon n^2 - \frac n4 - \frac{\varepsilon n}{8} . $$
因此只要$0.065\, \varepsilon n \ge \frac14 + \frac \varepsilon8$成立就足够了。对$n \ge 6/\varepsilon$，左边至少为$0.39$，右边至多为$0.375$。
3. 随机图必须包含$S$，其概率为$p^s$。它还必须在$f(S) \setminus S$中至少有$\big( \frac12 + \varepsilon \big) p N - s \ge \big( \frac12 + \frac{3 \varepsilon}{4} \big) p N$条边。这两个事件相互独立。@lem:hcon-union的证明中的第二步取$\alpha = \frac12$，把第二个事件的概率上界估计为$e^{-\varepsilon^2 p N/20}$。
4. 当$n \ge 2$时，有$N \ge \frac{n^2}{4}$，所以
$$ \lambda p N \ge \frac{\varepsilon^3}{1600}\, C n^{3/2} = \frac{3 \cdot 10^9}{1600\, \varepsilon}\, n^{3/2} = \frac{1\,875\,000}{\varepsilon}\, n^{3/2} \ge \frac{1\,638\,400}{\varepsilon}\, n^{3/2} = q . $$
设$q' = \lambda p N$。当$s \le q'$时，有$\binom Ns p^s \le \frac{(pN)^s}{s!} = \lambda^{-s} \frac{q'^s}{s!} \le \lambda^{-q'} \frac{q'^s}{s!}$。对所有$s$求和，至多为$\lambda^{-q'} e^{q'}$。
5. 由第4部分，每个指纹至多有$\lambda p N \le \frac \varepsilon4 p N$条边，所以第3部分对它成立。所有指纹上的$P_S$之和至多为
$$ e^{-\varepsilon^2 p N/20} \Big( \frac e\lambda \Big)^{\lambda p N} \le e^{-\varepsilon^2 p N/40} , $$
因为$\lambda \big( 1 + \log \frac1\lambda \big) \le \frac{\varepsilon^2}{40}$，正如@lem:hcon-union的证明中那样。由于$p N \ge \frac C4 n^{3/2}$，这趋于0。
:::

::: solution exr:hcon-count-sum-free
1. @sec:hcon-computing中的程序给出了这些值。

| $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ | $n$ | $s(n)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 5 | 16 | 10 | 151 | 15 | 1400 | 20 | 9583 |
| 1 | 2 | 6 | 24 | 11 | 253 | 16 | 1954 | 21 | $15\,456$ |
| 2 | 3 | 7 | 42 | 12 | 369 | 17 | 3139 | 22 | $20\,982$ |
| 3 | 6 | 8 | 61 | 13 | 607 | 18 | 4398 | 23 | $32\,816$ |
| 4 | 9 | 9 | 108 | 14 | 847 | 19 | 6976 | 24 | $45\,417$ |

2. 当$n$为偶数时，商从$n = 0$时的1增长到$n = 10$时的$4.72$，再增长到$n = 24$时的$11.09$。当$n$为奇数时，商从$n = 1$时的$1.41$增长到$n = 11$时的$5.59$，再增长到$n = 23$时的$11.33$。对从13到23的每个奇数$n$，商都大于$n - 1$和$n + 1$处的商。所以这两种情形应分别考察。表格并未说明商有界。这是 Green 和 Sapozhenko 的定理。
3. 数$s(n) - s(n-1)$表示包含$n$的$[n]$的和自由子集的个数。设$n$为奇数。每个包含$n$的奇数集合都是其中之一。共有$\frac{n-1}{2} = \lfloor \frac n2 \rfloor$个更小的奇数，因此有$2^{\lfloor n/2 \rfloor}$这样的集合。
:::

::: solution exr:hcon-lean-path
`SimpleGraph.pathGraph 5`的顶点是`Fin 5`的元素，一个顶点紧跟在另一个之后时，这两个顶点相邻。一个顶点集是独立集，当且仅当它不含满足$i + 1 = j$的$i$和$j$。这是第二个定理。第一个定理统计了在$2^5 = 32$个满足`decide +kernel`的子集中，有多少个具有这一性质。最后一个定理把两个定理联系起来。

```lean
/-- The check of the 32 subsets of the vertices. -/
theorem path_count :
    (Finset.univ.filter fun s : Finset (Fin 5) =>
      ∀ i ∈ s, ∀ j ∈ s, i.val + 1 ≠ j.val).card = 13 := by
  decide +kernel

/-- Independence in the path means that no two members follow each other. -/
theorem indep_iff (s : Finset (Fin 5)) :
    (SimpleGraph.pathGraph 5).IsIndepSet (s : Set (Fin 5)) ↔
      ∀ i ∈ s, ∀ j ∈ s, i.val + 1 ≠ j.val := by
  constructor
  · intro h i hi j hj hij
    have hne : i ≠ j := by
      rintro rfl
      omega
    exact h (Finset.mem_coe.2 hi) (Finset.mem_coe.2 hj) hne
      (SimpleGraph.pathGraph_adj.2 (Or.inl hij))
  · intro h i hi j hj _ hadj
    rcases SimpleGraph.pathGraph_adj.1 hadj with hij | hij
    · exact h i (Finset.mem_coe.1 hi) j (Finset.mem_coe.1 hj) hij
    · exact h j (Finset.mem_coe.1 hj) i (Finset.mem_coe.1 hi) hij

/-- The path with 5 vertices has exactly 13 independent sets. -/
theorem path_independent_sets :
    {s : Finset (Fin 5) |
      (SimpleGraph.pathGraph 5).IsIndepSet (s : Set (Fin 5))}.ncard = 13 := by
  simp only [indep_iff]
  rw [← path_count, ← Set.ncard_coe_finset]
  congr 1
  ext s
  simp
```
:::
