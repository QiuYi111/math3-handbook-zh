---
title: 稀疏二部图的拉姆齐数
---

D1第14章定义了完全图的拉姆齐数$R(s, t)$（@def:ramsey-number）。对每个图$H$，同样的问题也有意义。要使完全图$K_N$的每条边的每种2色着色都有一个单色的$H$的副本，$N$必须多大？

::: definition def:drch-graph-ramsey (图的拉姆齐数)
设$H$为一个图。图$H$的**拉姆齐数**，记作$r(H)$，是使得对$K_N$的每条边以红、蓝两色着色时，都存在一个单色子图$H$的最小正整数$N$。单色子图是指$K_N$的一个子图，与$H$同构，且所有边颜色相同。
:::

::: lean def:drch-graph-ramsey
:::

设$H$有$k$个顶点。则$H$是$K_k$的子图，所以$r(H) \le R(k, k)$，且由@thm:ramsey-finite可知$r(H)$存在。另外$r(H) \ge k$，因为$K_{k-1}$的顶点数太少。对于完全图，$r(K_k) = R(k, k)$，且由@thm:erdos-lower-bound得$R(k, k) > 2^{k/2}$。因此$r(H)$可以关于$H$的顶点数呈指数增长。

对于稀疏图，情况不同。布尔与埃尔多斯[@burrerdos1975]猜想：对任意一个具有$n$个顶点、最大度为$\Delta$的图$H$，其边数满足$r(H) \le c(\Delta) \, n$，其中$c(\Delta)$仅依赖于$\Delta$。奇瓦塔、罗德、塞梅雷迪和特罗特证明了这一猜想，且某些二部图需要$c(\Delta) \ge 2^{c \Delta}$，其中$c > 0$为常数[@foxsudakov2011，第6节]。对于二部图，依赖随机选择法给出的上界形式为$2^{c \Delta} n$。

::: theorem thm:drch-ramsey-bipartite (度数有界的二部图) {lean="none: rests on dependent random choice for colorings and an embedding; the proof is long"}
设$H$是一个二部图，有$n$个顶点，最大度为$\Delta \ge 1$。则
$$ r(H) \le \Delta \, 2^{\Delta + 3} \, n \le 2^{2 \Delta + 3} \, n . $$
:::

该证明归功于福克斯和苏达科夫[@foxsudakov2009]，见[@foxsudakov2011，定理 6.1 和推论 6.2]。它先证明关于稠密图的一个命题，再由边数较多的那种颜色得到该定理。

::: proof
$d = \Delta$。由于$H$有一条边，$n \ge 2$。我们证明以下命题。设$0 < \varepsilon \le 1$，设$G$是一个有$N \ge 8d \, \varepsilon^{-d} n$个顶点且至少有$\varepsilon \binom{N}{2}$条边的图。则$G$包含$H$。

在$K_N$的$N \ge d \, 2^{d+3} n$染色中，有一种颜色至少有$\frac{1}{2} \binom{N}{2}$条边。这里$\varepsilon = 1/2$的命题需要$N \ge 8d \, 2^d n = d \, 2^{d+3} n$，因此这种颜色包含$H$。又有$d \le 2^d$，从而得到第二个上界。

第一步：一个包含少数坏集合的集合。设$\varepsilon_1 = (1 - 1/N) \, \varepsilon$。$G$的平均度至少为$\varepsilon (N - 1) = \varepsilon_1 N$。由于$N \ge 16 d$，我们有$(1 - 1/N)^d \ge 1 - d/N > 1/2$，因此$\varepsilon_1^d N > \varepsilon^d N / 2 \ge 4dn$。

随机独立且有放回地选择 $G$ 的 $d$ 个顶点，令 $A$ 为它们的公共邻域。如同在 @thm:drch-lemma、$\mathbb{E} \lvert A \rvert \ge \varepsilon_1^d N$ 的证明中一样，称 $d$ 的顶点集合 $S$ 为“坏集”当且仅当 $\lvert N(S) \rvert < n$，令 $Z$ 为 $A$ 内部的坏集数量。由 @eq:drch-subset 可知，
$$ \mathbb{E}[Z] \le \binom{N}{d} \left( \frac{n}{N} \right)^d \le \frac{n^d}{d!} . $$
设 $\mu = (\mathbb{E} \lvert A \rvert)^d$。首先假设 $\mathbb{E}[Z] > 0$。函数 $z \mapsto \max(z, 0)^d$ 是凸函数，因此詹森不等式给出 $\mathbb{E} \lvert A \rvert^d \ge \mu$。所以
$$ \mathbb{E} \left[ \lvert A \rvert^d - \frac{\mu \, Z}{2 \, \mathbb{E}[Z]} - \frac{\mu}{2} \right] \ge \mu - \frac{\mu}{2} - \frac{\mu}{2} = 0 . $$
固定一个取值至少为 0 的选择。则$\lvert A \rvert^d \ge \mu / 2$，且$Z \le 2 \lvert A \rvert^d \, \mathbb{E}[Z] / \mu$。若$\mathbb{E}[Z] = 0$，则总有$Z = 0$，我们固定一个满足$\lvert A \rvert \ge \mathbb{E} \lvert A \rvert$的选择。

两种情形下都有$\lvert A \rvert \ge 2^{-1/d} \, \mathbb{E} \lvert A \rvert \ge \varepsilon_1^d N / 2 > 2dn$。又由$\mu \ge (\varepsilon_1^d N)^d$和$n / (\varepsilon_1^d N) < 1/(4d)$，
$$ Z \le \frac{2 \lvert A \rvert^d n^d}{d! \, (\varepsilon_1^d N)^d} < \frac{2 \lvert A \rvert^d}{d! \, (4d)^d} . $$
设$u = \lvert A \rvert$。由于$u > 2(d - 1)$，对每个满足$1 \le i \le d - 1$的$u - i$，都有它大于$u/2$。因此$u^d \le 2^{d-1} d! \binom{u}{d}$，且$Z < (2d)^{-d} \binom{u}{d}$。

因此，$G$中存在一个由$u > 2dn \ge 4d$个顶点组成的点集$U = A$，其中坏成员的个数少于$(2d)^{-d} \binom{u}{d}$个，每个坏成员由$d$个顶点组成。

*第2步：好集合。* 对于$S \subseteq U$与$\lvert S \rvert = j \le d$，设$\beta(S)$为包含$S$的$U$中坏$d$-集的数量。称$S$为*好*的，如果
$$ \beta(S) < (2d)^{j - d} \binom{u}{d - j} . $$
空集是好的，由第一步可知。一个有$d$个顶点的好集合有$\beta(S) < 1$，因此它不是坏的，并且至少有$n$个公共邻居。

设$S$与$j < d$良好，且设$k = d - j$。包含$S$的$U$中的$d$集个数为$\binom{u - j}{k}$。由于$u > 3d - 1$，每个因子在
$$ \frac{\binom{u - j}{k}}{\binom{u}{k}} = \prod_{i = 0}^{k - 1} \left( 1 - \frac{j}{u - i} \right) $$
大于 $1/2$。所以 $\binom{u-j}{k} > 2^{-k} \binom{u}{k} \ge (2d)^{-k} \binom{u}{k} > \beta(S)$。存在一个$d$-集，包含$S$，且该集合不是坏的，而$N(S)$包含其公共邻域。因此，每个好集合至少有 $n$ 个公共邻居。

再设$S$满足$j < d$且$k = d - j$，且它是好的。设$B_S$为满足“$S \cup \{v\}$不是好的”的$v \in U \setminus S$的集合。每个包含$S$的坏$d$-集都在$S$外有$k$个顶点，所以$\sum_{v \in U \setminus S} \beta(S \cup \{v\}) = k \, \beta(S)$。每个$v \in B_S$都至少给总和增加$(2d)^{1 - k} \binom{u}{k - 1}$。由$\binom{u}{k} / \binom{u}{k-1} = (u - k + 1)/k$，
$$ \lvert B_S \rvert < \frac{k \, (2d)^{-k} \binom{u}{k}}{(2d)^{1 - k} \binom{u}{k - 1}} = \frac{u - k + 1}{2d} \le \frac{u}{2d} . $$

*第3步：嵌入。* 设$V_1$和$V_2$是$H$的组成部分，将$V_1$列成$w_1, \dots, w_p$。我们通过一个单射映射$f$，逐个将$w_1, \dots, w_p$映射到$U$。我们保持如下规则：对于每一个$w \in V_2$，其已嵌入邻居的像$f(N(w) \cap \{w_1, \dots, w_i\})$是良好的。初始时每个像都是$\emptyset$，这是良好的。

在步骤$i$中，设$w \in V_2$是$w_i$的邻点。它的集合$S_w = f(N(w) \cap \{w_1, \dots, w_{i-1}\})$是良集，且顶点数少于$d$，因为$w_i$是位于列表外的$w$的邻点。我们选择$f(w_i)$属于$U$，且不在已使用的$i - 1$顶点中，也不在每个这样的$w$对应的$B_{S_w}$中。由于$w_i$至多有$d$个邻居，因此被排除的顶点数少于$u/2 + i$。此外，$u/2 > dn \ge n > i$成立，故被排除的顶点数少于$u$，因此存在这样的选择。然后每个新的像$S_w \cup \{f(w_i)\}$都是良集，而其他像保持不变。

步骤$p$之后，集合$f(N(w))$对每个$w \in V_2$都是良集，因此它至少有$n$个公共邻点。如果$w$没有邻点，那么$f(N(w)) = \emptyset$，且$N(\emptyset) = V(G)$。逐个取$V_2$中的顶点，把每个$w$映射到$N(f(N(w)))$中一个未使用的顶点。每一步使用的顶点都少于$n$个，所以这是可行的。$H$的每条边都连接$V_1$和$V_2$，并被映为$G$的一条边。所以$G$包含$H$。
:::

第一步选取与@thm:drch-lemma相同的随机集合$A$，但坏集合可能比$U$的顶点还多，因此无法全部去掉。第三步引导嵌入绕开它们。

@fig:drch-ramsey展示了立方体$Q_3$的命题，该图是二部图，有8个顶点，最大度为3。

::: figure fig:drch-ramsey {fig=d4-drch-ramsey width=1}
（a）对$K_{10}$的45条边随机着色（随机种子为1），其中23条为实线，22条为虚线。（b）通过搜索找到的一个虚线颜色的单色$Q_3$，占用10个顶点中的8个。一次着色不能证明$r(Q_3) \le 10$，而定理只保证在$N \ge 1536$时存在单色$Q_3$。
:::

## 立方体的拉姆齐数

超立方体$Q_d$的顶点是长度为$d$的$2^d$个二进制词。当两个词仅在一个位置上不同（@def:graph-hypercube）时，它们相邻。每个顶点的度为$d$。具有偶数个1的词构成一部分，其余的构成另一部分，因此$Q_d$是二部图。@fig:drch-cube展示了$Q_3$和$Q_4$。

::: figure fig:drch-cube {fig=d4-drch-cube width=1}
立方体$Q_3$和$Q_4$，偶重量的词用强调色，奇重量的词用墨色。（a）$Q_3$有8个顶点，分属两个4个顶点的部分，有12条边。（b）$Q_4$有16个顶点，分属两个8个顶点的部分，有32条边。
:::

::: corollary cor:drch-cube (立方体的拉姆齐数) {lean="none: rests on thm:drch-ramsey-bipartite"}
对于每一个$d \ge 1$，
$$ r(Q_d) \le d \, 2^{2d + 3} . $$
:::

::: proof
立方体$Q_d$是二部图，有$n = 2^d$个顶点，最大度为$d$。由@thm:drch-ramsey-bipartite可知，$r(Q_d) \le d \, 2^{d+3} \, 2^d = d \, 2^{2d + 3}$。
:::

对$Q_3$，界为$3 \cdot 2^9 = 1536$；对$Q_4$，界为$4 \cdot 2^{11} = 8192$。基本引理给出$r(Q_d) \le 2^{3d}$，其中$t = 3d/2$是随机顶点数[@foxsudakov2011，定理3.4]，这就是@exr:drch-cube-basic。

$Q_d$的顶点数是$2^d$，所以$r(Q_d) \ge 2^d$。布尔与埃尔德什猜想：对某个常数$c$，$r(Q_d) \le c \, 2^d$成立。OpenAI一份日期为2026年9月23日的预印本声称证明了这一点[@openai2026z]。撰写本章时，该预印本尚未经过同行评审，本章也未使用它。推论给出$r(Q_d) \le 2^{2d + 3 + \log_2 d}$，所以指数约为猜想值指数的两倍。

::: check chk:drch-ramsey
1. 为何对每一个图$H$，式$r(H) \ge \lvert V(H) \rvert$成立？
2. 在证明的第3步中，为什么当$w_i$是$w$的邻居时，每个集合$S_w$的顶点数少于$d$？
3. 对哪些$d$，$2^{3d}$比$d \, 2^{2d+3}$更好？对$Q_{10}$呢？
:::
