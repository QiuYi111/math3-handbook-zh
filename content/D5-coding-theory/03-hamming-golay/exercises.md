---
title: 练习
---

::: exercise exr:hgol-decode-seven {level=1}
用@eq:hamming-matrix的$[7, 4]$码解码$1011001$、$0101010$和$1111110$。
:::

::: exercise exr:hgol-ham-three-three {level=1}
按@alg:hgol-hamming的顺序写出$\operatorname{Ham}(3, 3)$的校验矩阵的13列。用数字验证该码是完美的。解码一个字：第1位是字母2，第13位是字母1，其余位置是0。
:::

::: exercise exr:hgol-simplex-distribution {level=1}
求$[7, 3]$单纯形的权重分布。然后求它的扩展码，以及在第1位删元和缩短所得码的权重分布。
:::

::: exercise exr:hgol-football {level=1}
一种足球彩票要求猜$n$场比赛的结果：每场是胜、平或负。一注是一个$\{0, 1, 2\}^n$中的码字。说明怎样为4场比赛选9注，使其中总有一注至少猜对3场。完全三元码分别为13场比赛至少猜对12场、11场比赛至少猜对9场给出了多少注？
:::

::: exercise exr:hgol-hamming-order {level=2}
换一种顺序证明@thm:hgol-hamming-perfect。先由列的选取说明：$\mathbb{F}_q^n$中的每个字都恰好与一个码字距离不超过1。由此推出码字的个数和最小距离。
:::

::: exercise exr:hgol-modify-many {level=2}
证明@prop:hgol-modify对多个位置也成立。设$C$是$[n, k, d]_q$码。证明删去$s < d$个位置后得到$[n - s, k]_q$码，最小距离至少为$d - s$。证明在$s < k$个位置上缩短后得到的码，维数至少为$k - s$，最小距离至少为$d$。
:::

::: exercise exr:hgol-simplex-induction {level=2}
对$r$作归纳来证明@thm:hgol-simplex-weights。取$(h, 0)$作为$r + 1$行矩阵的各列，其中$h$是$r$行矩阵的一列，并取向量$(v, 1)$，其中$v \in \mathbb{F}_q^r$。
:::

::: exercise exr:hgol-extend-converse {level=2}
证明@prop:hgol-extend-odd。由此推出：当$d$为奇数且$k \ge 1$时，二元$[n, k, d]$码存在当且仅当二元$[n + 1, k, d + 1]$码存在。
:::

::: exercise exr:hgol-shorten-dual {level=2}
设$C$是长度为$n \ge 2$的线性码。证明$C$在第$i$位删元所得码的对偶码，是$C^{\perp}$在第$i$位缩短所得码。由此推出：$C$的缩短码的对偶码，是$C^{\perp}$的删元码。用$[7, 3, 4]$单纯形码检验这一结论。
:::

::: exercise exr:hgol-hats {level=2}
有$n = 2^r - 1$名玩家，每人戴一顶帽子，帽上写0或1，由各自独立的公平硬币决定。每人能看到其他所有人的帽子，但看不到自己的。同时，每人说0、说1或跳过。若至少有一人猜对自己的帽子且没人猜错，则全组获胜。用汉明码可使获胜概率达到$n/(n + 1)$。证明没有固定策略能做得更好。
:::

::: exercise exr:hgol-golay-from-eight {level=3}
用另一种方法证明由长度8的码构造的@thm:hgol-golay24。设$A$是由$1101000$的七个循环移位生成的二元码，每个移位都添上它的奇偶校验位。$A'$是用$1011000$同样得到的码。两者都是自对偶$[8, 4, 4]$码，且$A \cap A' = \{0, 11 \dots 1\}$。证明：$(a + x, \ b + x, \ a + b + x)$，其中$a, b \in A$且$x \in A'$，这样的字组成一个自对偶$[24, 12, 8]$码。
:::

::: exercise exr:hgol-golay-cover {level=3}
由@thm:hgol-golay23-perfect证明：$\mathbb{F}_2^{24}$中每个奇数重量的字都恰好与$\mathcal{G}_{24}$的一个码字距离不超过3。证明：偶数重量的字恰好与一个码字距离不超过2，或者恰好与六个码字距离为4。
:::

::: exercise exr:hgol-golay-size {level=3}
设$C$是长度为23、半径为3的二元完美码，不假设它是线性的。证明它有$2^{12}$个码字。假设$0 \in C$。证明$C$中恰好有253个重量为7的字。
:::

::: exercise exr:hgol-golay-note {level=4 source=golay1949}
高莱在帕斯卡三角形的各行中寻找完美码。

1. 对$n < 200$和$n > 2t + 1$，用程序搜索使$V_2(n, t)$是2的幂的情形，其中$t = 2$和$t = 3$。
2. 假设存在$[90, 78, 5]$码，设$\rho$是校验矩阵中奇数重量列的个数。计算奇数重量的伴随式，并求出关于$\rho$的方程。证明该码不存在。
3. 为何相同的计数不排除长度为23的情况？
:::

::: exercise exr:hgol-golay-words {level=2 compute=true}
列出$\mathcal{G}_{24}$中的4096个字，以及$\mathcal{G}_{23}$中满足@alg:hgol-weights的4096个字，并打印两者的权重分布。然后直接验证@eq:hgol-octads：对每组五个位置，统计在这五个位置上为1的重量为8的字。
:::

::: exercise exr:hgol-lean-ball {level=2 lean=true}
在 Lean 4 中借助 Mathlib，通过计算证明$\sum_{i \le 3} \binom{23}{i} = 2^{11}$。把和写成对`Finset.range 4`求和，用`Nat.choose`表示。然后利用`Finset.sum_range_succ`分出最后几项，再证明一次。
:::
