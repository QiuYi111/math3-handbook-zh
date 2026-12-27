---
title: 每个图的计数与移除
---

现在设$H$为任意固定的图，顶点为$1, \dots, h$。我们要在正则对中找$H$，数出它的副本，并把它们移除。第一个引理能找到一份副本；只要度数小，即使$H$很大也行。

## 找一份副本

::: lemma lem:rmvl-embedding (嵌入引理)
设$H$是一个顶点为$1, \dots, h$、最大度为$\Delta \ge 1$的图。设$0 < \varepsilon < d \le 1$与
$$ (d - \varepsilon)^{\Delta} \ge 2 \Delta \varepsilon . $$ {#eq:rmvl-embedding-condition}
设$V_1, \dots, V_h$为图$G$的顶点集，它们不必互不相同，使得对$H$的每条边$ij$，对$(V_i, V_j)$是$\varepsilon$-正则的，密度至少为$d$。如果对每个$i$都有$\lvert V_i \rvert \ge \frac{h}{\Delta \varepsilon}$，那么存在$h$个不同的顶点$x_i \in V_i$，使得对$H$的每条边$ij$，$x_i x_j$都是$G$的一条边。
:::

这是**嵌入引理**。我们依次选择$x_1, x_2, \dots, x_h$。对于$H$中尚未有像的顶点$j$，我们保持一个候选集$C_j \subseteq V_j$，其中包含所有与已选的$x_i$相邻的顶点$ij \in E(H)$。每次选择都会使这些集合中的某些变小，我们选择的方式是确保没有任何集合缩小太多。@fig:rmvl-embedding展示了4环的候选集。

::: figure fig:rmvl-embedding {fig=d7-rmvl-embedding width=1}
当顶点为1、2、3、4的4环被放置时，各集合中候选顶点的变化。每个面板都有四个集合$V_1, \dots, V_4$，集合中的阴影部分表示其候选顶点。（a）选定$x_1$后，集合$V_2$和$V_4$中的候选顶点是$x_1$的邻居。（b）选定$x_2$后，集合$V_3$中的候选顶点减少。（c）选定$x_3$后，集合$V_4$中的候选顶点减半，这些候选顶点必须同时与$x_1$和$x_3$相邻。剩下的任何顶点都可以选为$x_4$。
:::

::: proof
开始时 $C_j = V_j$。当 $x_i$被选定时，$i$的每个邻居 $j > i$获得新的集合 $C_j \cap N(x_i)$。我们保持以下性质：
$$ \lvert C_j \rvert \ge (d - \varepsilon)^{s_j} \lvert V_j \rvert , $$ {#eq:rmvl-candidates}
其中$s_j$是$j$的具有选定图像的邻居数量。如同$s_j \le \Delta$和$0 < d - \varepsilon < 1$，条件@eq:rmvl-embedding-condition始终给出$\lvert C_j \rvert \ge 2 \Delta \varepsilon \lvert V_j \rvert$。

假设$x_1, \dots, x_{i-1}$被选中。设$j > i$是$i$的邻点。集合$C_j$至少有$\varepsilon \lvert V_j \rvert$个顶点。因此由@lem:szrl-degrees可知，$V_i$中少于$\varepsilon \lvert V_i \rvert$个顶点在$C_j$中的邻居数少于$(d - \varepsilon) \lvert C_j \rvert$个。至多有$\Delta$个这样的$j$。所以$V_i$中少于$\Delta \varepsilon \lvert V_i \rvert$个顶点对某个$j$是不良的。我们还必须不再使用$x_1, \dots, x_{i-1}$。集合$C_i$仍有多于
$$ 2 \Delta \varepsilon \lvert V_i \rvert - \Delta \varepsilon \lvert V_i \rvert - (h - 1) \ge h - (h - 1) = 1 $$
既不是坏点、也未被使用的顶点。从中选择$x_i$。于是@eq:rmvl-candidates再次成立。顶点$x_i \in C_i$与所有满足$j < i$和$ij \in E(H)$的$x_j$相邻。
:::

$V_i$集合可能相等，例如对于$H$中不相邻的两个顶点。这样，一个具有许多顶点的图可以被分成少数几部分。数量$h$甚至可能随各部分大小成比例增长，而$d$、$\varepsilon$和$\Delta$保持不变。

## 数副本

嵌入引理给出一个副本。下一个定理给出副本的数量的上界和下界。

::: theorem thm:rmvl-counting (计数引理)
设$H$是一个顶点为$1, \dots, h$的图，设$\varepsilon > 0$，并设$V_1, \dots, V_h$是图$G$的非空顶点集，不必互不相同。对$H$的每条边$ij$，令顶点对$(V_i, V_j)$是$\varepsilon$-正则的，密度为$d_{ij}$。设$N$是满足下列条件的$h$元组$(x_1, \dots, x_h) \in V_1 \times \dots \times V_h$的个数：对$H$的每条边$ij$，$x_i x_j$都是$G$的边。则
$$ \Bigl\lvert N - \prod_{ij \in E(H)} d_{ij} \cdot \prod_{i=1}^{h} \lvert V_i \rvert \Bigr\rvert \le \varepsilon \, e(H) \prod_{i=1}^{h} \lvert V_i \rvert . $$
:::

这是**计数引理**。这里的顶点$x_i$不必互不相同。证明思路：我们依次将$H$的边替换为其密度。每次替换使计数的变化至多为$\varepsilon \prod \lvert V_i \rvert$。

::: proof
*一对。* 设$(A, B)$为$\varepsilon$-正则，密度为$d$。则对所有$X \subseteq A$和$Y \subseteq B$
$$ \bigl\lvert e(X, Y) - d \lvert X \rvert \lvert Y \rvert \bigr\rvert \le \varepsilon \lvert A \rvert \lvert B \rvert . $$ {#eq:rmvl-one-pair}
若$\lvert X \rvert \ge \varepsilon \lvert A \rvert$和$\lvert Y \rvert \ge \varepsilon \lvert B \rvert$成立，由正则性可知左边至多为$\varepsilon \lvert X \rvert \lvert Y \rvert$。若其中一个集合更小，则$\lvert X \rvert \lvert Y \rvert \le \varepsilon \lvert A \rvert \lvert B \rvert$成立。$e(X, Y)$和$d \lvert X \rvert \lvert Y \rvert$都介于0与$\lvert X \rvert \lvert Y \rvert$之间，所以它们的差至多为$\varepsilon \lvert A \rvert \lvert B \rvert$。

*一个替换。* 若$xy$是$G$的边，记$E(x, y) = 1$；否则记$E(x, y) = 0$。设$e_1, \dots, e_m$为$H$的边，对边$e_s = ij$记$E_s(x) = E(x_i, x_j)$和$d_s = d_{ij}$。对$0 \le s \le m$，令
$$ N_s = \sum_{x \in V_1 \times \dots \times V_h} d_1 \cdots d_s \cdot E_{s+1}(x) \cdots E_m(x) . $$
然后 $N_0 = N$，以及 $N_m = \prod d_{ij} \prod \lvert V_i \rvert$。我们比较 $N_{s-1}$ 与 $N_s$。设 $e_s = ij$。我们有
$$ N_{s-1} - N_s = \sum_x d_1 \cdots d_{s-1} \, \bigl( E(x_i, x_j) - d_{ij} \bigr) \, E_{s+1}(x) \cdots E_m(x) . $$
固定$x$除$x_i$和$x_j$外的所有坐标。边$e_{s+1}, \dots, e_m$中没有一条同时包含$i$和$j$。因此乘积$E_{s+1} \cdots E_m$是一个关于$x_i$的因子、一个关于$x_j$的因子和一个常数的乘积，每个因子为0或1。这两个因子分别在集合$X \subseteq V_i$和$Y \subseteq V_j$上等于1。因此对$x_i$和$x_j$求和得$e(X, Y) - d_{ij} \lvert X \rvert \lvert Y \rvert$，再乘以一个介于0和1之间的数。由@eq:rmvl-one-pair，其绝对值至多为$\varepsilon \lvert V_i \rvert \lvert V_j \rvert$。对其余坐标求和得$\lvert N_{s-1} - N_s \rvert \le \varepsilon \prod \lvert V_i \rvert$。

对$s = 1, \dots, m$求和即得该定理。
:::

::: example ex:rmvl-cycle-count (一对顶点中的4环)
设$(A, B)$为$\varepsilon$-正则，密度为$d$。取$H = C_4$，满足$V_1 = V_3 = A$和$V_2 = V_4 = B$。沿一个4环排列的$(x_1, x_2, x_3, x_4)$的个数（允许$x_1 = x_3$或$x_2 = x_4$）介于$(d^4 - 4 \varepsilon) \lvert A \rvert^2 \lvert B \rvert^2$和$(d^4 + 4 \varepsilon) \lvert A \rvert^2 \lvert B \rvert^2$之间。当$d = \frac{1}{2}$和$\varepsilon = \frac{1}{100}$时，这一数量占所有四元组的比例介于$0.0225$和$0.1025$之间。
:::

::: pitfall pit:rmvl-epsilon-small ($\varepsilon$必须远小于该乘积)
仅当$\varepsilon \, e(H)$小于密度的乘积时，@thm:rmvl-counting的下界才为正。对于三个密度$\frac{2}{5}$和$\varepsilon = \frac{1}{20}$，其下界为$0.064 - 0.15 < 0$，而@lem:rmvl-triangle-counting仍给出$0.038$。该引理把误差相乘，定理则把误差相加。因此，先根据$d$和$H$选择$\varepsilon$。
:::

## 移除

::: theorem thm:rmvl-graph-removal (图移除引理)
设$H$是一个有$h$个顶点、且至少有一条边的图。对每个$\varepsilon > 0$，存在一个只依赖于$H$和$\varepsilon$的$\delta > 0$，具有如下性质：对所有$n \ge 1$，任一有$n$个顶点、且至多含$\delta n^h$个$H$的图，都可以通过删除至多$\varepsilon n^2$条边变成不含$H$的图。
:::

这就是**图移除引理**。对于三角形，它就是@thm:rmvl-triangle-removal。证明的思路相同。新的一点是：一个$H$的两个顶点可能落在同一部分。因此，计数引理要在相等的集合$V_i$上使用，并减去某个顶点被重复使用的元组。

::: proof
我们可以假设 $\varepsilon \le 1$。设 $m = e(H) \ge 1$ 和
$$ \eta = \frac{\varepsilon^m}{2m} \le \frac{\varepsilon}{2} . $$
设$M$为$\eta$对应的@lem:rmvl-cleaning的个数。我们定义
$$ \kappa = \frac{\varepsilon^m}{2 (2M)^h} , \qquad n_1 = \max\left( M, \left\lceil \frac{h^2}{\kappa} \right\rceil \right) , \qquad \delta = \min\left( \frac{\kappa}{4 \, h!}, \frac{1}{2 \, n_1^h} \right) . $$
设$G$是一个有$n$个顶点、且至多含$\delta n^h$个$H$的图。若$n < n_1$，则$\delta n^h < 1$，因此$G$不含$H$。

设$n \ge n_1$。取@lem:rmvl-cleaning关于$\eta$和$\rho = \varepsilon$的划分及图$G'$。至多删除$(\eta + \frac{\varepsilon}{2}) n^2 \le \varepsilon n^2$条边。假设$G'$中有一个$H$的副本，其顶点为$y_1, \dots, y_h$，并令$U_i$为包含$y_i$的部分。对$H$的每条边$ij$，数对$(U_i, U_j)$在$G$中是$\eta$-正则的，密度至少为$\varepsilon$。由@thm:rmvl-counting，$U_1 \times \dots \times U_h$中使得$H$的所有边都存在的元组至少有
$$ (\varepsilon^m - m \eta) \prod_{i=1}^{h} \lvert U_i \rvert \ge \frac{\varepsilon^m}{2} \left( \frac{n}{2M} \right)^h = \kappa n^h . $$
至多有$\binom{h}{2} n^{h-1}$个元组重复使用某个顶点。当$n \ge \frac{h^2}{\kappa}$时，这个数至多为$\frac{\kappa}{2} n^h$。因此至少有$\frac{\kappa}{2} n^h$个元组的顶点互不相同，每个这样的元组都在$G$中给出一个$H$的副本。每个副本有$h$个顶点，所以最多对应$h!$个元组。因此$G$至少含$\frac{\kappa}{2 h!} n^h > \delta n^h$个$H$的副本，矛盾。所以$G'$不含$H$。
:::

若$H$是二部图，定理就容易证明了：由超饱和性（@thm:esst-supersaturation），含有少量$H$的图至多有$\varepsilon n^2$条边，我们把这些边全部删去。定理的强大之处在于处理色数更大的图。

::: pitfall pit:rmvl-deletion (删除不会产生副本)
一个$H$-自由图的子图是$H$-自由的。因此在证明中，当我们删除一条边时不会产生新的副本。这一点对诱导副本不成立：如果我们从一个完全图中删除一条边，会得到一个具有3个顶点的诱导路径。诱导子图在@sec:rmvl-testing中的移除引理需要更复杂的证明。
:::

::: check chk:rmvl-graph-removal
1. 在@lem:rmvl-embedding中令$H = K_3$和$d = \frac{1}{2}$。$\varepsilon = \frac{1}{20}$足够小吗？$\varepsilon = \frac{1}{10}$呢？
2. 对只有一个边的图$H$应用@thm:rmvl-counting。它说明了什么？最好的界是什么？
3. 有多少个不同顶点的元组会得到相同的$C_4$？
:::
