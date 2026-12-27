---
title: 一条关键边
---

对于哪些图$H$，Turán 图对所有充分大的$n$都是极值的？在$T_r(n)$的部分内部添加一条边。若这不产生$H$的副本，则$T_r(n)$不是极值的。它只有在$H$具有一条特殊边时才产生副本。

::: definition def:rmvl-critical (关键边)
设$H$是含有边$e$的图，$H - e$是删去这条边后的图。如果$\chi(H - e) < \chi(H)$，则称边$e$是*关键的*。含有临界边的图称为**色临界图**。
:::

如果$e = uv$是临界的，那么$\chi(H - e) = \chi(H) - 1$，因为只要给$u$一种新颜色就够了。在$H - e$的每个用$\chi(H) - 1$种颜色的染色中，顶点$u$和$v$颜色相同。

::: example ex:rmvl-critical-list (含有临界边和不含临界边的图)
- 在奇数环中，每条边都是关键边：缺少它后，环就变成一条路径。色数从3降为2。
- 在$K_{r+1}$中，每条边都是关键边。
- 一个轮图有一个顶点，即轮心，它与一个环的全部顶点相邻。如果环的长度是奇数，则该图的色数为4。删除环上的一条边会得到一个色数为3的图。因此，这条边是关键边。
- 轮图的轮缘有偶数个顶点$k \ge 4$时，色数为3，并且有$k$个三角形。每条边至多属于其中两个三角形，所以删除任何一条边后仍有三角形。它没有临界边。
- 正八面体的色数为3，有8个三角形，每条边属于其中两个三角形。它没有关键边。
:::

::: theorem thm:rmvl-critical (西蒙诺维奇)
设$H$是满足$\chi(H) = r + 1 \ge 2$的图。

1. 如果$H$有临界边，那么存在$n_0$，使得对一切$n \ge n_0$都有$\operatorname{ex}(n, H) = t_r(n)$，并且$T_r(n)$是唯一一个有$n$个顶点、$t_r(n)$条边且不含$H$的图。
2. 如果$H$没有临界边，那么对一切$n > r$都有$\operatorname{ex}(n, H) \ge t_r(n) + 1$。
:::

所以对奇圈，当$n$充分大时，最大值为$\lfloor \frac{n^2}{4} \rfloor$，与三角形的情况相同。对轮缘为奇数的轮图，最大值为$t_3(n)$，与$K_4$相同。

设$K_r^+(t)$是把完全$r$部图$K_r(t)$的一个部分内加一条边$t \ge 2$得到的图。@fig:rmvl-critical说明了这个图为什么重要。

::: figure fig:rmvl-critical {fig=d7-rmvl-critical width=0.62}
Turán图$T_2(10)$在上部区域内多一条边$uv$，并用粗线画出一个经过这条边的五边形。去掉$uv$后，五边形成为一条有5个顶点的路，两端落在同一部分。
:::

::: lemma lem:rmvl-plus (一个图，适用于所有情形)
设$H$有$h$个顶点、一条临界边，且$\chi(H) = r + 1 \ge 2$。那么$K_r^+(h)$包含$H$。
:::

::: proof
用$r$种颜色给$H - e$染色，其中$e = uv$是临界边。于是$u$和$v$同色。每个颜色类至多有$h$个顶点。把每个类映到$K_r^+(h)$的相应部分。$u$和$v$所在的类放进带额外边的部分，其中$u$和$v$在这条边的两端。
:::

我们还需要一个简短引理，用来找出缺少边很少的$K_r(t)$。

::: lemma lem:rmvl-rich (缺少的配对很少)
设$c > 0$、$\beta > 0$和$t \ge 1$，且$t^2 \beta < c^2$。设$N_1, \dots, N_r$是有$n$个顶点的图中互不相交的顶点集，每个集合至少有$cn$个顶点且至少有$t$条边。假设来自两个不同集合的顶点对中，至多有$\beta n^2$对不相邻。那么存在集合$P_i \subseteq N_i$，每个有$t$个顶点，使得对$i \ne j$，$P_i$和$P_j$的所有顶点都两两相邻。
:::

::: proof
对每个$i$，独立地按均匀随机方式从$N_i$的所有$t$顶点子集中选取一个集合$P_i$。选定一对顶点$x \in N_i$和$y \in N_j$的概率为$\frac{t}{\lvert N_i \rvert} \cdot \frac{t}{\lvert N_j \rvert} \le \frac{t^2}{c^2 n^2}$。所以选出的不相邻对的期望数至多为$\frac{t^2}{c^2 n^2} \cdot \beta n^2 < 1$。因此存在一种选法，使一对不相邻的顶点都不会被同时选到。
:::

## 最小度大时的证明

主要步骤处理没有小度数顶点的图。$T_r(n)$的最小度为$n - \lceil \frac{n}{r} \rceil$。

::: lemma lem:rmvl-critical-degree (最小度大的情形)
设$H$有一个临界边和$\chi(H) = r + 1 \ge 3$。存在一个$n_1$，使得对所有$n \ge n_1$成立。若$G$是一个不含$H$的图，有$n$个顶点，满足$e(G) \ge t_r(n)$和$\delta(G) \ge n - \lceil \frac{n}{r} \rceil$，则$G = T_r(n)$。
:::

该方案分三步。由稳定性可知$G$接近$T_r(n)$。若某顶点在本部分内有很多邻居，就会得到一个$K_r^+(h)$的副本。部分内部的一条边也是如此。

::: proof
设 $h = v(H) \ge 3$、$c = \frac{1}{4r}$ 和 $\varepsilon = \frac{1}{(48 r h)^2}$。则 $h^2 \cdot 2 \varepsilon < c^2$ 且 $6 \sqrt{\varepsilon} \le \frac{1}{8r}$。由 @lem:rmvl-plus 知，图 $G$ 不包含 $K_r^+(h)$。我们取 $n$ 足够大，以满足每一步的需求。

*第一步：划分。* 根据@thm:rmvl-stability，图$G$到$T_r(n)$的距离至多为$\varepsilon n^2$。因此，顶点可以划分为$r$个部分，其中每部分内部的边数至多为$\varepsilon n^2$。设$V_1, \dots, V_r$为内部边数最少的划分，其边数为$i$，所以$i \le \varepsilon n^2$。每个顶点$v \in V_j$在其他各个部分中的邻居数量不少于在$V_j$中的数量，否则将$v$移动后会使$i$变小。

设 $a_j = \lvert V_j \rvert$。两部分中顶点的配对共有 $\frac{1}{2}(n^2 - \sum_j a_j^2)$ 对。设其中 $m$ 对不相邻。则
$$ t_r(n) \le e(G) = i + \frac{1}{2} \Bigl( n^2 - \sum_j a_j^2 \Bigr) - m . $$ {#eq:rmvl-critical-count}
$T_r(n)$各部分的大小与$\frac{n}{r}$相差小于1，因此$t_r(n) \ge \left(1 - \frac{1}{r}\right) \frac{n^2}{2} - \frac{r}{2}$。由于$\sum_j a_j^2 - \frac{n^2}{r} = \sum_j (a_j - \frac{n}{r})^2$，由不等式@eq:rmvl-critical-count可得
$$ m + \frac{1}{2} \sum_j \Bigl( a_j - \frac{n}{r} \Bigr)^2 \le i + \frac{r}{2} \le 2 \varepsilon n^2 $$
对于大的$n$。因此，不同部分中不相邻的顶点对至多有$2 \varepsilon n^2$对，且对每个$j$都有$\lvert a_j - \frac{n}{r} \rvert \le 2 \sqrt{\varepsilon} \, n$。

*第2步：本部分内邻居很少。* 假设顶点$v \in V_1$在$V_1$中至少有$cn$个邻居。那么它在每个部分中至少有$cn$个邻居。对集合$N_j = N(v) \cap V_j$（取$\beta = 2 \varepsilon$，$t = h$）应用@lem:rmvl-rich。得到集合$P_1, \dots, P_r$，每个有$h$个顶点，它们构成$K_r(h)$，且$v$与其中所有顶点相邻。取一个顶点$p \in P_1$，将$P_1$中的另一个顶点替换为$v$。这就得到$K_r(h)$，其中第一部分多出一条边$vp$，因此$G$包含$K_r^+(h)$，矛盾。其他部分同理。所以每个顶点在本部分中的邻居少于$cn$个。

*第3步：部分内部没有边。* 假设$uv$是一条边，且$u, v \in V_1$。顶点$u$至少有$n - \frac{n}{r} - 1$个邻居，其中少于$cn$个在$V_1$中。在$V_1$之外至多有$n - \frac{n}{r} + 2 \sqrt{\varepsilon} \, n$个顶点。因此，其中不与$u$相邻的至多有$(c + 2\sqrt{\varepsilon}) n + 1$个。对$v$同理。令$N_j$为$u$和$v$在$V_j$中的公共邻居集合（$j \ge 2$），并令$N_1 = V_1 \setminus \{u, v\}$。那么对每个$j$
$$ \lvert N_j \rvert \ge \frac{n}{r} - 2 \sqrt{\varepsilon} \, n - 2 (c + 2 \sqrt{\varepsilon}) n - 2 = \frac{n}{2r} - 6 \sqrt{\varepsilon} \, n - 2 \ge \frac{3n}{8r} - 2 \ge cn $$
对于大的$n$。由@lem:rmvl-rich可知，存在集合$P_j \subseteq N_j$，每个有$h$个顶点，它们构成$K_r(h)$。将$P_1$的两个顶点替换为$u$和$v$。二者都与$P_2, \dots, P_r$的所有顶点相邻，所以这是$K_r^+(h)$，多出一条边$uv$，矛盾。

所以$G$是$r$部图，并且是具有部$V_j$的完全$r$部图的子图。由@prop:tur-edge-count，该图至多有$t_r(n)$条边，且仅当它是$T_r(n)$时取等号。由于$e(G) \ge t_r(n)$，我们得到$G = T_r(n)$。
:::

## 证毕

::: proof (@thm:rmvl-critical的证明)
*第二部分。* 设$n > r$。那么$T_r(n)$的某个部分有两个顶点，我们在它们之间加一条边$f$。假设新图包含一个$H$的副本。去掉$f$后的副本在$T_r(n)$中，所以它可以用$r$种颜色着色。由于$\chi(H) = r + 1$，该副本必含$f$，且$f$是它的关键边。所以如果$H$没有关键边，新图就不含$H$，且有$t_r(n) + 1$条边。

*$r = 1$时的第1部分。* 这里$H - e$的色数为1，所以$H$有一条边。当$n \ge v(H)$时，不含$H$的图没有边，$T_1(n)$也没有边。

*$r \ge 2$时的第1部分。* 图$T_r(n)$不含$H$，因为它可以用$r$种颜色着色。设$n_1 \ge 2$为@lem:rmvl-critical-degree的个数，并设$n \ge n_0 = n_1^2$。设$G$是一个$H$个顶点的图，不含$n$，且满足$e(G) \ge t_r(n)$。我们要证明$G = T_r(n)$。

记$\delta_m = m - \lceil \frac{m}{r} \rceil$为$T_r(m)$的最小度。若从$T_r(m)$中删去这样一个度数的顶点，就得到$T_r(m - 1)$。所以$t_r(m - 1) = t_r(m) - \delta_m$。从$G_n = G$开始。只要$m > n_1$，且$G_m$中有度数至多为$\delta_m - 1$的顶点，就删去该顶点，得到$G_{m-1}$。那么
$$ e(G_{m-1}) - t_r(m-1) \ge e(G_m) - (\delta_m - 1) - t_r(m) + \delta_m = e(G_m) - t_r(m) + 1 . $$
所以序列中的每个图都满足$e(G_m) \ge t_r(m) + (n - m)$。如果序列到达$m = n_1$，那么$G_{n_1}$将至少有$n - n_1 \ge n_1^2 - n_1 > \binom{n_1}{2}$条边，这是不可能的。所以序列停在某个$m > n_1$，且$\delta(G_m) \ge \delta_m$。由@lem:rmvl-critical-degree，$G_m = T_r(m)$，所以$e(G_m) = t_r(m)$。由此得到$n - m \le 0$。所以$m = n$，且$G = T_r(n)$。
:::

::: example ex:rmvl-pentagon (五边形)
圈$C_5$有一条关键边，且$r = 2$，所以对所有大的$n$，$\operatorname{ex}(n, C_5) = \lfloor \frac{n^2}{4} \rfloor$。对小的$n$，这不成立。在4个顶点上，没有图包含$C_5$，所以$\operatorname{ex}(4, C_5) = 6 > 4$。在5个顶点上，$K_4$再加一个顶点和它的一条边，共有7条边，$\lfloor \frac{25}{4} \rfloor = 6$。在7个顶点上，两个$K_4$的副本共用一个顶点，共有$12 = \lfloor \frac{49}{4} \rfloor$条边。所以$T_2(7)$不是唯一具有这么多条边且不含$C_5$的图。
:::

::: pitfall pit:rmvl-large-n ($n$的条件)
证明中的$n_0$来自正则性引理，因此它极大。对给定的图$H$，直接证明可以给出小得多的数。该定理只说明例外在哪里结束。
:::

::: check chk:rmvl-critical
1. 一个有5个顶点的轮图中，哪些边是关键边？
2. 彼得森图的色数为3，且有很多奇圈。它有关键边吗？这对$\operatorname{ex}(n, H)$意味着什么？
3. 在@lem:rmvl-critical-degree的证明中，第3步在哪里用到了$G$的最小度？
:::
