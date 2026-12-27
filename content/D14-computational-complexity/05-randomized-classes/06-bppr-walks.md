---
title: 小内存中的随机游走
---

图中从$s$到$t$有没有路？这个问题对有向图是$\mathrm{NL}$-完全的（@thm:spcx-path-nl-complete）；截至 2026 年 12 月 25 日，还没有已知能用$O(\log n)$个单元解决它的机器。在无向图中，每一步都可以退回，游走不会卡住。因此，用硬币选择步数的游走会到达它能到达的每个顶点。问题是：需要多长时间。

## 游走及其矩阵

从本章起，*图*指有限无向图，可以带自环和平行边。它的*邻接矩阵*$A$中，元素$A(u, v)$等于$u$与$v$之间的边数。位于$v$的自环在$A(v, v)$中只算一次，在$v$的度数中也只算一次。如果$A$的每一行之和都是$d$，就称该图是$d$-正则的。

在$d$-正则图中，*游走*每一步从所在顶点出发，在它的$d$条边中均匀随机选一条走过去。自环表示停在原地。若$p$是当前的概率向量，则$\frac1d A p$是下一步后的概率向量。

矩阵$A$是实对称矩阵。由@thm:spectral-real，它有一组正交归一的特征向量。其中一个是全 1 向量，对应特征值$d$。我们称它为*第一*特征值。没有其他特征值的绝对值更大：取一个绝对值最大的特征向量，设$f_v$是一个分量，则$|\mu f_v| = \bigl| \sum_u A(v, u) f_u \bigr| \leq d \, |f_v|$。我们用$\lambda(G)$表示*除第一个外*的特征值的最大绝对值。如果特征值$d$出现两次，那么$\lambda(G) = d$。若图只有一个顶点，我们规定$\lambda(G) = 0$。

::: lemma lem:bppr-converge (游走会忘记起点) {lean="none: the spectral bound for a walk is not in Mathlib"}
设$G$是$d$-正则图，有$n$个顶点。对于从$u$出发的游走，设$p_t(v)$是$t$步后到达$v$的概率，则满足
$$ \Bigl| p_t(v) - \frac1n \Bigr| \leq \Bigl( \frac{\lambda(G)}{d} \Bigr)^t . $$
:::

::: proof
设向量$e_v$在$v$处为$1$，在其他位置为$0$；设向量$\mathbf{1}$的所有分量都是$1$。令$f = e_u - \frac1n \mathbf{1}$。它与$\mathbf{1}$正交，且$\|f\|^2 = 1 - \frac1n \leq 1$。设$W = \frac1d A$。则$W^t e_u = \frac1n \mathbf{1} + W^t f$。在特征向量组成的基下，$f$只含对应特征值（对$W$而言）绝对值不超过$\lambda(G)/d$的分量。所以$\| W^t f \| \leq (\lambda(G)/d)^t$。向量$W^t f$的每个分量都不超过它的长度。
:::

有两侧的图（例如一条没有自环的边）上的游走会永远从一侧走到另一侧。这时有$-d$和$\lambda(G) = d$两个特征值。只要有一个自环就能阻止这种情况。

::: lemma lem:bppr-walk-gap (每个连通图都有间隙) {lean="none: Mathlib does not have this bound"}
设$G$是连通的$d$-正则图，有$n$个顶点，且至少有一个自环。则
$$ \frac{\lambda(G)}{d} \leq 1 - \frac{1}{d n^2} . $$
:::

思路：把$d - \mu$和$d + \mu$都写成边上的平方和。特征向量在某处有一个较大的分量，它沿着从那里出发的路径一定发生变化。

::: proof
当$n = 1$时，不用证。设$n \geq 2$，$f$是$A$的特征向量，满足$\|f\| = 1$，与$\mathbf{1}$正交，对应特征值$\mu$。设$a$是$|f_a|$取最大值的顶点。则$f_a^2 \geq \frac1n$。不妨设$f_a > 0$。

*上界。* 设$E'$是不包括自环的边组成的集合。对$E'$中每条边$uv$，有$(f_u - f_v)^2 = f_u^2 + f_v^2 - 2 f_u f_v$；而位于$v$的自环在下面两式两边都加上$f_v^2 - f_v^2 = 0$。所以
$$ d - \mu = \langle (d I - A) f, f \rangle = \sum_{uv \in E'} (f_u - f_v)^2 . $$ {#eq:bppr-dirichlet}
$f$的各分量之和是$0$，所以存在某个$b$使$f_b \leq 0$。取一条有$l \leq n - 1$条边的路径$a = v_0, v_1, \dots, v_l = b$。由柯西—施瓦茨不等式（@thm:orth-cauchy-schwarz），
$$ \frac1n \leq (f_a - f_b)^2 = \Bigl( \sum_{i < l} (f_{v_i} - f_{v_{i+1}}) \Bigr)^2 \leq l \sum_{i < l} (f_{v_i} - f_{v_{i + 1}})^2 \leq (n - 1)(d - \mu) . $$
因此$d - \mu \geq \frac{1}{n(n-1)} > \frac{1}{n^2}$。

*下界。* 设$\ell_v$是$v$处的自环个数。同理
$$ d + \mu = \langle (d I + A) f, f \rangle = \sum_{uv \in E'} (f_u + f_v)^2 + 2 \sum_v \ell_v f_v^2 . $$
取一条到带自环的顶点$v_l$的路径$a = v_0, \dots, v_l$，它有$l \leq n - 1$条边。则
$$ f_a = \sum_{i < l} (-1)^i (f_{v_i} + f_{v_{i+1}}) + (-1)^l f_{v_l} . $$
共有$l + 1 \leq n$项，其平方之和至多为$d + \mu$。所以$\frac1n \leq f_a^2 \leq n (d + \mu)$，从而$d + \mu \geq \frac{1}{n^2}$。

合起来，对除第一特征值外的每个特征值都有$|\mu| \leq d - \frac{1}{n^2}$。
:::

::: example ex:bppr-cycles (圈图)
对于具有$n$个顶点的环图，该行走有$d = 2$种，第二大的特征值是$\lambda_2 = 2 \cos \frac{2 \pi}{n}$。数值$2 - \lambda_2$对应于$n = 16$、$64$和$1024$，分别为$0.1522$、$0.00963$和$0.0000376$。当$n$以因子$16$增长时，间隙以因子$256$减小。在每个顶点处添加一个环时，度数为$3$，引理适用，且差值$3 - \lambda_2$是同一个数值。其他特征值至少为$-1$。因此，引理中$n$的指数$2$是正确的，长环上的行走所需时间数量级为$n^2$。
:::

## 无向路径问题

::: definition def:bppr-rl (RL 类与无向路径) {lean="none: Mathlib has no such classes"}
集合$A$属于$\mathrm{RL}$，如果有一台概率机器$M$，它以$\mathrm{RP}$的误差判定它，并且存在常数$c$和多项式$p$，使得：对每个长度为$n \geq 2$或更长的输入，以及*每一种*硬币序列，$M$都在$p(n)$步内停机，且最多访问工作带上的$c \log n$个单元。

**无向路径问题**$\mathrm{UPATH}$是这样的字符串$\langle G, s, t \rangle$的集合：在图$G$中，顶点$s$和$t$之间有路径。这里$G$没有自环，也没有平行边，并由它的邻接矩阵给出。
:::

对时间的限制很重要。没有它，机器可以一直抛硬币，直到连续出现$n$次正面。为此它只需要一个计数器，但期望时间大于$2^n$。至于$\mathrm{RP}$和$\mathrm{NP}$，我们有$\mathrm{L} \subseteq \mathrm{RL} \subseteq \mathrm{NL}$。

::: theorem thm:bppr-walk (阿莱利纳斯、卡普、利普顿、洛瓦兹、拉科夫) {lean="none: Mathlib has no machines with bounded space"}
$\mathrm{UPATH} \in \mathrm{RL}$.
:::

思路：加上自环使图成为正则图，然后引理适用于游走能到达的那部分图。@aleliunas1979的作者用另一种方法估计游走时间；我们的证明用到了间隙。

::: proof
*游走。* 设$G$的顶点是$0, \dots, n - 1$。当$n = 1$时，机器接受，因为$s = t$。设$n \geq 2$，并设$D = 2^\tau$是满足$2n \leq D < 4n$的 2 的幂。在$v$处走一步的方法是：用$\tau$枚硬币选出$j \in \{ 0, \dots, D - 1 \}$。如果$j < n$，且$j$是$v$的邻居，就走到$j$。其他情况都留在$v$。

*机器。* 它先检查矩阵是否对称，且对角线上的元素都是零。它从$v = s$开始，走$2n \cdot k$步，其中$k = D n^2 \tau$。如果某一步之后或一开始就在$t$，它就接受。若这种情况从不发生，它就拒绝。

*磁带。* 一条工作带放$v$，一条放$j$，一条放已走的步数，一条放矩阵中的位置编号。这些数都小于$n$的某个固定次幂，所以机器访问$O(\log n)$个单元。每枚硬币落下后都记为$j$，不需要保存旧的$j$。要判断$j$是否为$v$的邻居，机器把输入头移到元素$(v, j)$。无论硬币怎么出现，它最多走$2nk < 8 n^4 \log(4n)$步，每步都在多项式时间内完成。

*误差。* 游走只沿$G$的边走，所以若没有路径，它永远到不了$t$。假设存在路径。设$C$是从$s$能到达的$m$个顶点组成的集合。在$C$上的游走是在$D$-正则图上的游走：每个$v \in C$的边都在$G$中，且至少有$D - (n - 1) \geq 1$个自环。这个图是连通的。由@lem:bppr-walk-gap，它的值$\lambda / D$至多为$1 - \frac{1}{D m^2} \leq 1 - \frac{1}{D n^2}$。由@lem:bppr-converge，从$C$的*每个*顶点出发，经过$k$步后位于$t$的概率至少为
$$ \frac1m - \Bigl( 1 - \frac{1}{D n^2} \Bigr)^k \geq \frac1n - e^{-\tau} \geq \frac1n - 2^{-\tau} \geq \frac1n - \frac{1}{2n} = \frac{1}{2n} . $$
将$2nk$步分成$2n$块，每块$k$步。在每一块中，无论从哪个顶点开始，行走结束时遗漏$t$的概率至多为$1 - \frac{1}{2n}$。在所有块都结束时，遗漏$t$的概率至多为$\bigl( 1 - \frac{1}{2n} \bigr)^{2n} \leq \frac1e < \frac12$。
:::

硬币可以被移除吗？对于这个问题，是可以的。

::: theorem thm:bppr-reingold (雷因戈尔德) {lean="none: stated only; the proof is long"}
$\mathrm{UPATH} \in \mathrm{L}$.
:::

我们不证明这一点。O. Reingold 的算法@reingold2008在$O(\log n)$轮内改变图，直到每个连通分量都成为像@sec:bppr-expanders中那样的常数度图。在那里，所有顶点之间的距离都不超过$O(\log n)$，机器可以尝试所有短路径。

对于一般机器，设$\mathrm{BPL}$为类似于$\mathrm{RL}$的类，但其误差为$\mathrm{BPP}$。在2026年9月23日的一份手稿中，OpenAI 声称$\mathrm{L} = \mathrm{RL} = \mathrm{BPL}$@openai2026am；到2026年12月25日，这一声称尚未经过同行评审。本书中我们不用它。

::: check chk:bppr-walks
1. 设$G$是有两个顶点、它们之间有一条边、每个顶点各有一个环的图。$\lambda(G)$是什么？
2. @thm:bppr-walk的证明在哪里用到了$G$是无向图这一条件？
3. 为什么最后的式子给出的界必须对$C$的每个顶点都成立，而不仅对$s$成立？
:::
