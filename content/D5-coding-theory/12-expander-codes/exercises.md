---
title: 练习
---

::: exercise exr:expc-extended-tanner {level=1}
给@ex:expc-seven的码添加一个奇偶校验位，并给它的三个校验位各增加一个校验，覆盖全部八个位置。求这个$[8, 4, 4]$码的Tanner图中各节点的度数。证明不存在含有8个位置的$(2, 4)$-正则图具有这个码。
:::

::: exercise exr:expc-rate-36 {level=1}
含有1200个位置的$(3, 6)$-正则图有多少个校验位？@prop:expc-ldpc-rate对其码的维数说了什么？对$(4, 8)$-正则图回答同样的问题。
:::

::: exercise exr:expc-no-unique {level=1}
在图@ex:expc-seven中找一个没有唯一邻居的最小非空位置集合。然后找一个这样的集合，它不等于某个码字中字母1对应的集合。为什么这不违背@thm:expc-distance的证明？
:::

::: exercise exr:expc-flip-seven {level=1}
在@ex:expc-seven的图上运行@alg:expc-flip。发送的是零字，但第7个位置收到一个错误的字母。对第3个位置重复这一过程。该算法能纠正哪些单错误？与$[7, 4, 3]$码的综合征解码器比较。
:::

::: exercise exr:expc-irregular {level=2}
在至少有一条边的Tanner图中，设$\bar{c}$为位置的平均度，$\bar{d}$为校验的平均度。证明该码的速率至少为$1 - \bar{c}/\bar{d}$。一半的位置度为2，另一半度为3，所有校验的度均为5。这个下界是多少？
:::

::: exercise exr:expc-one-or-two {level=2}
设$G$为$(c, \gamma, \alpha)$双部扩张图，$S$为至多含$\gamma n$个位置的非空集合。证明有超过$(3\alpha - 1)c|S|/2$个校验节点与$S$之间有一条或两条边。对于哪些$\alpha$，这个结论给出了@thm:expc-unique没有给出的内容？
:::

::: exercise exr:expc-inner-checks {level=2}
设$G$为$(c, \gamma, \alpha)$双部扩张图，其校验节点的度恰好为$d$。在每个校验节点处，我们要求$d$个字母按某个固定顺序构成一个内码的码字，该内码的最小距离为$d_0 \ge 2$。证明：若$\alpha \ge 1/d_0$，则该码的每个非零码字的权重都大于$\gamma n$。本章中的哪条陈述对应$d_0 = 2$的情形？
:::

::: exercise exr:expc-greedy {level=2}
一个比特翻转程序没有队列。每次翻转后，它遍历所有位置，寻找下一个就绪的位置。对固定的$c$和$d$，给出其操作次数的上界。然后描述一个程序，它总是翻转未满足校验数最多的位置，并且仍然只需$O(n)$次操作。
:::

::: exercise exr:expc-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，设 `G`为一个 $d$-正则图，其顶点集为有限非空类型。陈述并证明：$d$是邻接矩阵在 $\mathbb{R}$上的一个特征值。使用 `SimpleGraph.IsRegularOfDegree.mem_spectrum_adjMatrix`。然后直接证明全一向量是一个特征向量。
:::

::: exercise exr:expc-compute {level=2 compute=true}
用@alg:expc-random-graph构建一个含1000个位置的随机$(5, 10)$-正则图，种子为1。对每个不超过60的错误数，在错误位置随机的1000个码字上运行@alg:expc-flip。绘制被纠正的码字所占的比例。每次运行都检查翻转次数不超过开始时未满足校验的数目。然后比较$c = 3, 4, 6, 7$和$d = 2c$的正则图。
:::

::: exercise exr:expc-cycles {level=3}
1. 设图$G$的所有位置的度均为$c \ge 2$，且$G$有一个经过$s$个位置的环。证明这些位置至多有$(c - 1)s$个邻居。
2. 设$G$为$(c, d)$-正则图，$c \ge 3$，$d \ge 2$，有$n$个位置，并设$b = (c - 1)(d - 1)$。证明$G$有一个经过至多$2(1 + \log_b n)$个位置的环。
3. 由此推出：对于固定的$c \ge 3$、$d \ge 2$、$\gamma > 0$和$\alpha \ge 1 - 1/c$，不存在$n$足够大的$(c, d)$-正则图是$(c, \gamma, \alpha)$双部扩张图。
:::

::: exercise exr:expc-larger-radius {level=3}
设$G$为$(c, \gamma, \alpha)$双部扩张图，$\alpha \ge 3/4$，并设$k = \lfloor \gamma n \rfloor$。证明比特翻转算法能纠正至多含$(2\alpha - 1)k$个错误的任何错误模式。将它与当$\alpha$接近1时@thm:expc-distance的距离界的一半进行比较。
:::

::: exercise exr:expc-independent {level=3}
设$G$为一个$d$-正则图，共有$N \ge 2$个顶点，具有$d \ge 1$，且设$\lambda$如@eq:expc-lambda所述。

1. 由@lem:expc-mixing可得，独立集至多包含$\lambda N/d$个顶点。
2. 在引理的证明中保留第一个坐标，把界改进为$\lambda N/(d + \lambda)$。
3. 证明第2部分的界可由$K_N$达到，也可由圈$C_4$达到。
:::

::: exercise exr:expc-bipartite-edges {level=3}
设$G$为$d$-正则二部图，每侧有$N$个顶点，设$\lambda \ge 0$为其第二大特征值。在它的$n = Nd$条边上放置字母，使每个顶点处都有一个相对距离为$\delta_0$的内码。

1. 设$S$为左顶点的集合，$T$为右顶点的集合。证明$e(S, T) \le d|S||T|/N + \lambda\sqrt{|S||T|}$。
2. 证明每个非零码字的权重至少为$n\delta_0(\delta_0 - \lambda/d)$。
:::

::: exercise exr:expc-peel {level=3}
设图中所有位置的度均为$c$，$S$为由$r \ge 2$个位置组成的集合，其损失为$\ell = c|S| - |N(S)|$。

1. 证明存在某个$i \in S$，其具有如下性质：$S \setminus \{i\}$的损失至少为$\ell - \lfloor 2\ell/r \rfloor$。
2. 证明@alg:expc-expansion找出所有大小为$s$的集合，其损失至少为$\ell_s$。
3. 在具有$c = 5$的图中，我们希望所有4个位置的集合至多有13个邻居。该算法使用哪些损失$\ell_3, \ell_2, \ell_1$？
:::

::: exercise exr:expc-paper {level=4 source=sipserspielman1996}
西普瑟和斯皮尔曼还给出了一种并行解码器。一轮同时翻转所有就绪位置。设$G$为$(c, \gamma, 3/4 + \varepsilon)$双部扩张图，$0 < \varepsilon < 1/4$，并设$k = \lfloor \gamma n \rfloor$。设$V$为某一轮之前$v \ge 1$个错误位置的集合。

1. 设$A \subseteq V$为没有被翻转的错误位置，$a = |A|$。证明$|N(V)| \le cv - ca/4$。
2. 设$B$为被翻转的正确位置，$b = |B|$。证明$|N(V \cup B)| \le |N(V)| + cb/2$。
3. 设 $v \le (1/2 + 2\varepsilon)k$。证明 $v + b \le k$，然后证明经过一轮后错误的位置少于 $(1 - 4\varepsilon)v$个。
4. 需要多少轮次才够？找出论文中的并行算法，将其假设及其错误率与你的结果进行比较。
:::
