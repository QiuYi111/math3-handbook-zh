---
title: 练习
---

::: exercise exr:match-find {level=1}
对于每一张图，找出一个最大匹配和一个最小顶点覆盖，并利用它们得到$\nu(G)$和$\beta(G)$。

1. 二部图，其中$X = \{a, b, c, d\}$，$Y = \{1, 2, 3, 4\}$，$N(a) = \{1, 2\}$，$N(b) = \{1\}$，$N(c) = \{2, 3, 4\}$，$N(d) = \{2\}$。
2. 立方体 $Q_3$。
3. 圈$C_7$。
:::

::: exercise exr:match-hall-check {level=1}
判断这些集合是否具有互异代表元。给出代表元，或指出违反霍尔条件的一组集合。

1. $A_1 = \{1, 2\}$, $A_2 = \{1, 2\}$, $A_3 = \{1, 2, 3, 4\}$, $A_4 = \{3\}$.
2. $A_1 = \{1, 2\}$, $A_2 = \{2, 3\}$, $A_3 = \{1, 3\}$, $A_4 = \{3, 4, 5\}$, $A_5 = \{1, 2, 3\}$.
:::

::: exercise exr:match-gs-run {level=1}
1. 对@fig:stable-blocking的列表运行@alg:gale-shapley，以接收方作为提议方。证明结果就是@fig:gale-shapley-rounds的匹配。
2. 四个提议方$a$、$b$、$c$、$d$和四个接收方$1$、$2$、$3$、$4$的列表是
$$ \begin{gathered} a\colon 1, 2, 3, 4 \quad b\colon 1, 4, 3, 2 \quad c\colon 2, 1, 3, 4 \quad d\colon 4, 2, 3, 1 \\ 1\colon d, c, b, a \quad 2\colon a, c, d, b \quad 3\colon b, a, d, c \quad 4\colon c, b, a, d . \end{gathered} $$
用$a$、$b$、$c$、$d$作为提议者运行该算法，并统计提议数量。然后用$1$、$2$、$3$、$4$作为提议者运行该算法。两次的结果相同吗？
:::

::: exercise exr:match-tutte-small {level=1}
1. 设$G$由三个三角形和一个额外顶点$s$组成，从$s$向每个三角形引一条边。用@eq:match-tutte-condition证明$G$不存在完美匹配。
2. 证明$K_{2,4}$不存在完美匹配，其中$S$是由两个顶点组成的集合。
3. 找出一个集合$S$，以证明具有边$12$、$23$、$24$、$45$、$46$的树没有完美匹配。
:::

::: exercise exr:match-regular {level=2}
1. 设 $G$ 是一个二部图，其两部分分别为 $X$ 和 $Y$，且存在 $k \ge 1$。每个 $X$ 中的顶点度数至少为 $k$，每个 $Y$ 中的顶点度数至多为 $k$。证明 $G$ 存在一个匹配，覆盖 $X$。
2. 在一所学校里，每个俱乐部至少有3名成员，每个学生最多参加3个俱乐部。证明：可以为每个俱乐部选出一名成员担任其主席，且没有学生同时担任两个俱乐部的主席。
3. 由@sec:hall-theorem可知，一个$k$-正则二部图的边可划分为$k$个完美匹配。证明这对非二部图不成立：彼得森图有一个完美匹配，但其边无法划分为三个完美匹配。（提示：在这种划分中，其中两个匹配的并构成经过所有十个顶点的偶长环。彼得森图没有长度小于5的环，且由@exr:conn-petersen-hamilton可知它不存在哈密顿环。）
:::

::: exercise exr:match-latin-square {level=2}
1. 证明每一个具有$r < n$的$r \times n$拉丁矩形都可以逐行扩展为一个$n \times n$拉丁方阵。
2. 把@fig:latin-rectangle所示的矩形扩展一行，得到一个$5 \times 5$拉丁方阵。
3. 证明至少有$n! \, (n-1)! \cdots 2! \, 1!$个阶为$n$的拉丁方阵。可以直接使用这个结论而不加证明：一个$k$-正则二部图至少有$k!$个完美匹配。该结论来自马歇尔·霍尔1948年的一个定理 [@hall1948]。
:::

::: exercise exr:match-greedy-half {level=2}
设$M$是图$G$的一个极大匹配，设$M^*$是一个最大匹配。

1. 证明：以$M$中边的$2 \lvert M \rvert$个端点为元素的集合构成一个顶点覆盖。
2. 由此推出$\lvert M^* \rvert \le 2 \lvert M \rvert$和$\beta(G) \le 2 \nu(G)$。
3. 给出一个图和一个极大匹配，使得$\lvert M^* \rvert = 2 \lvert M \rvert$。
:::

::: exercise exr:match-chessboard {level=2}
一块多米诺骨牌覆盖棋盘上共用一条边的两个方格。用多米诺骨牌铺满一个棋盘，就是这样一个图的完美匹配：图的顶点是方格，边连接共用一条边的两个方格。

1. 证明这个图是二部图。
2. 从一个$8 \times 8$棋盘上切掉两个对角的方格。证明剩下的62个方格无法用多米诺骨牌铺满，并找出一个白格集合$S$，使得$\lvert N(S) \rvert < \lvert S \rvert$。
3. 证明一个 $2 \times n$ 板有 $F_{n+1}$ 种铺法，其中 $F_1 = F_2 = 1$ 和 $F_{k+1} = F_k + F_{k-1}$ 是斐波那契数。
:::

::: exercise exr:match-sdr {level=2}
1. 一副牌有52张牌，分成13堆，每堆4张。证明可以每堆选一张牌，使选出的13张牌恰好是13种不同的点数$A, 2, \dots, 10, J, Q, K$。
2. 设$A_1, \dots, A_n$是某个$n$元集的子集，每个子集有$k \ge 1$个元素，且每个元素恰好属于$k$个子集。证明这些子集有互不相同的代表元。
:::

::: exercise exr:match-tutte-hall {level=2}
设$G$是一个二部图，两部分分别为$X$和$Y$，满足@eq:match-tutte-condition。

1. 对于$S \subseteq X$，证明$S$中的每个顶点都是$G - N(S)$中一个只有一个顶点的连通分支。由此推出$\lvert S \rvert \le \lvert N(S) \rvert$。
2. 由@thm:hall可得$G$存在完美匹配。这证明了@thm:tutte对二部图成立。
:::

::: exercise exr:match-bipartite-compute {level=2 compute=true}
使用`examples/D1/matching`中的`Max`。在随机二部图$G(n, n, p)$中，共有$n^2$对$xy$，其中$x \in X$、$y \in Y$，每一对各自以概率$p$成为一条边，互不影响。

1. 设$n = 100$，且$p = (\ln n + c)/n$。对$c = 0.5, 1, 1.5, 2$中的每种取值，估计存在完美匹配的概率，每种取值取2000个图。
2. 将结果与 Erdős 和 Rényi 求出的、$n$很大时的极限$e^{-2 e^{-c}}$进行比较。
3. 估计有某个顶点的度为 0 的概率，并与第 1 部分比较。这说明了什么？
:::

::: exercise exr:match-gs-compute {level=2 compute=true}
使用`examples/D1/galeshapley`中的`Match`。给这$2n$个人每人一份随机的列表，每种排列出现的可能性相同。

1. 对于$n = 100$和$n = 1000$，求200次运行中提议次数的平均值，并与$n \ln n$比较。
2. 求每位提议者的搭档在其列表中的平均位置，以及每位接收者的搭档在其列表中的平均位置。将它们分别与$\ln n$和$n / \ln n$比较。
:::

::: exercise exr:match-konig-hall {level=3}
@thm:konig由@thm:hall证明。证明逆命题：假设@thm:konig，设$G$满足@eq:match-hall-condition。设$C$是最小顶点覆盖，并设$S = X \setminus C$。

1. 证明$N(S) \subseteq C \cap Y$。
2. 推导出$\lvert C \rvert \ge \lvert X \rvert$，并证明$G$存在一个匹配，覆盖$X$。
:::

::: exercise exr:match-gs-optimal {level=3}
如果存在某个稳定匹配把$p$和$r$配成一对，就称接收者$r$是提议者$p$的[可能]{.idx}搭档。

1. 证明：提议者永远不会被它的可能接收者拒绝。（提示：考虑第一次这样的拒绝：接收者$r$拒绝$p$，而选择了$q$。再考虑一个把$p$与$r$配成对的稳定匹配。）
2. 由此推出：@alg:gale-shapley对每个提议者都给出它可能得到的最佳接收者，无论提议的顺序如何。
3. 在此匹配中，每位接收者都获得其最差的提议者。
4. 利用@exr:match-gs-run的第 1 部分，证明@fig:stable-blocking的列表恰好有一个稳定匹配。
:::

::: exercise exr:match-tree-perfect {level=3}
1. 证明一棵树至多有一个完美匹配。（提示：叶子必须与它的邻接点配对。）
2. 证明：树$T$有完美匹配，当且仅当对每个顶点$v$，都有$\operatorname{odd}(T - v) = 1$。
:::

::: exercise exr:match-receiver-lies {level=3}
三位提议者$A$、$B$、$C$和三位接收者$1$、$2$、$3$有各自的偏好列表
$$ A\colon 3, 2, 1 \quad B\colon 3, 2, 1 \quad C\colon 2, 3, 1 \qquad 1\colon C, B, A \quad 2\colon A, C, B \quad 3\colon C, A, B . $$

1. 运行@alg:gale-shapley，找出接收者$2$的搭档。
2. 接收者$2$报了虚假的列表$A, B, C$。重新运行算法，并证明$2$得到的搭档是它真正更喜欢的。
3. 对真实的列表，求出所有稳定匹配。
:::

::: exercise exr:match-birkhoff {level=4}
本练习用到A1中的矩阵，可以跳过。一个所有元素满足$a_{ij} \ge 0$的方阵，如果每行、每列的和都是1，就称为双随机矩阵。置换矩阵的每一行和每一列都只有一个1，其余元素都是0。比克霍夫在1946年[@birkhoff1946]证明：每个双随机矩阵$A$都能写成$t_1 P_1 + \dots + t_k P_k$的形式，其中每个$t_i > 0$，且$t_1 + \dots + t_k = 1$。

1. 当$a_{ij} > 0$时，把第$i$行与第$j$列连起来。对一组行$S$，用两种方法求这些行中元素的和，并证明$\lvert N(S) \rvert \ge \lvert S \rvert$。
2. 设$P$是该图一个完美匹配所对应的置换矩阵，设$t$是$A$在$P$中1所在位置上的最小元素。证明：若$t < 1$，则$(A - tP)/(1 - t)$是双随机矩阵，且非零元素的个数比$A$少。对非零元素的个数进行归纳，以证明该定理。
3. 把行向量依次为$(\tfrac12, \tfrac12, 0)$、$(0, \tfrac12, \tfrac12)$、$(\tfrac12, 0, \tfrac12)$的矩阵写成上述形式。
:::
