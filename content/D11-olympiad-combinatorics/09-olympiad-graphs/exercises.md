---
title: 练习
---

::: exercise exr:ogr-regular-count {level=1}
(a) 对哪些$n$，存在一个$n$个顶点的图，每个顶点的度数都是3？(b) 七个人各自与其中一些其他人握手。能否让每个人都恰好与另外5人握手？恰好与4人握手呢？
:::

::: exercise exr:ogr-insert-run {level=1}
在@fig:ogr-opening的竞赛中，选手$u$击败选手$v$，当$v - u \bmod 6$为1或2时，或者当它为3且$u \le 2$时。按顺序$0, 1, 4, 2, 5, 3$运行@alg:ogr-insertion。第4步的搜索检查了哪些比赛？最后得到哪条路径？
:::

::: exercise exr:ogr-transitive {level=1}
一个竞赛图是传递的。(a) 证明有一位选手击败所有其他选手。(b) 证明可以给选手排序，使每位选手击败排在后面的每位选手，并且得分是$0, 1, \dots, n - 1$。(c) 证明逆命题：如果得分是$0, 1, \dots, n - 1$，这个竞赛图是传递的。
:::

::: exercise exr:ogr-label-small {level=1}
用@prop:ogr-imo1991的证明中的走法，给$K_4$和环$C_5$的边标号。在每个顶点处检验条件。
:::

::: exercise exr:ogr-goodman-values {level=1}
对$n = 10$、$11$和$12$计算@eq:ogr-goodman给出的下界，并向上取整。当$n = 12$时，这是全部三角形的几分之几？
:::

::: exercise exr:ogr-cards-three {level=1}
在一个小魔术中，观众从一副$N$张的牌中选三张，助手按顺序展示其中两张。(a) 求@prop:ogr-card-trick的图中“手牌”和“牌表”的度数。(b) 证明对$N = 8$存在策略，并且每张两张牌的牌表都恰好被一只手牌使用。(c) 证明对$N = 9$不存在这样的策略。
:::

::: exercise exr:ogr-complement-connected {level=2}
证明：对每个图$G$，图$G$或其补图是连通的。（如果$G$不连通，取$u$和$v$，看它们是否在$G$的同一连通分支中。）
:::

::: exercise exr:ogr-three-cycle {level=2}
证明：如果竞赛图含有一个环$v_1 \to v_2 \to \dots \to v_k \to v_1$，其中$k \ge 3$，那么它也含有三人组成的环。由此推出：不含三人环的竞赛图是传递的。
:::

::: exercise exr:ogr-king-source {level=2}
在一个比赛中，没有一名选手击败所有其他选手。（a）设 $x$ 是一个国王，设 $W$ 是击败 $x$ 的选手集合。证明在 $W$ 的选手集合上，该国王也是整个比赛的国王。（b）由此推知至少有三个国王。
:::

::: exercise exr:ogr-rademacher {level=2}
设$n$为偶数，$n$个顶点的图有$n^2/4 + 1$条边。(a) 用@prop:ogr-many-triangles证明它有多于$n/3$个三角形。(b) 当$n = 4$时，找出一个有5条边、三角形个数恰好等于所给下界的图。
:::

::: exercise exr:ogr-landau-necessary {level=2}
一个包含$n$名选手的锦标赛，其得分是$s_1 \le s_2 \le \dots \le s_n$。证明对每个$k$都有$s_1 + \dots + s_k \ge \binom{k}{2}$，当且仅当$k = n$成立。（考察得分最小的$k$名选手之间的比赛。）
:::

::: exercise exr:ogr-gallai-odd {level=2}
设$G$为一个图。添加一个新顶点$w$，并将其与$G$中的每一个顶点相连。对新图应用@thm:ogr-gallai-even，可推得$G$的顶点被划分为两个集合$A$和$B$，使得$A$内部的所有度数为奇数，$B$内部的所有度数为偶数。
:::

::: exercise exr:ogr-even-half {level=2}
(a) 证明每个$n$个顶点的图都有一个至少$n/2$个顶点的诱导子图，其中每个顶点的度数都是偶数。(b) 在5个顶点的路径中，找出一个满足条件的3顶点诱导子图。三角形的哪些诱导子图的所有度数都是偶数？
:::

::: exercise exr:ogr-timetable-run {level=2}
教师$t_1$给$c_1, c_2, c_3$各上一次课。教师$t_2$给$c_1, c_2, c_4$各上一次课。教师$t_3$给$c_3$上一次，给$c_4$上两次。画出二部多重图，求它的最大度，并写出节数等于该最大度的课表。
:::

::: exercise exr:ogr-cheney-run {level=2}
使用@ex:ogr-cheney的规则。(a) 手牌是 2♠, 9♦, K♠, 5♥, 10♣。助手展示哪四张牌？顺序是什么？(b) 魔术师按这个顺序看到 6♦, 8♣, 3♥, Q♠。哪张牌被藏起来了？
:::

::: exercise exr:ogr-piles {level=2}
一副52张牌被分成13组，每组4张牌。（a）证明可以从每组中选出一张牌，使得选出的13张牌具有13个不同的点数。（b）证明整副牌可以被分成4组，每组满足上述条件。
:::

::: exercise exr:ogr-random {level=2 compute=true}
将程序 examples/D11/tournament 扩展，使其能够统计经过所有选手的路径数量。对5名编号选手的所有$2^{10}$场锦标赛，找出所有可能出现的路径数量及其最大值，并验证每个路径数量都是奇数。有多少场锦标赛恰好有一条这样的路径？
:::

::: exercise exr:ogr-camion {level=3}
在一场有$n \ge 3$名选手的锦标赛中，每位选手都能沿一条路径到达其他任何选手。证明存在一个经过所有选手的循环。这是P. 卡米翁的定理[@camion1959]。
:::

::: exercise exr:ogr-k4-free {level=3}
证明：一个具有$n$个顶点、不含$K_4$的图至多有$n^2/3$条边。（去掉三角形的三个顶点，并对$n$以3为步长进行归纳。）当$n$能被3整除时，找出一个能达到该上界的图。
:::

::: exercise exr:ogr-cards-general {level=3}
在有$k \ge 2$张牌手牌的魔术中，助手按顺序展示其中的$k - 1$张牌。证明：存在一种策略，当且仅当$N \le k! + k - 1$。
:::

::: exercise exr:ogr-goodman-sharp {level=3}
设$n = 2k$。将$K_n$的边染色如下：把顶点分成两个大小均为$k$的集合，集合内的边染成红色，集合之间的边染成蓝色。统计单色三角形的个数，并证明它等于上界@eq:ogr-goodman。
:::

::: exercise exr:ogr-friendship {level=4 source=erdos1966}
在一个有限的人群中，任意的两个人恰好有一个共同朋友。证明：存在一个人和所有人都是朋友。这是P. Erdős、A. Rényi 和 V. T. Sós 的友谊定理。
:::

::: exercise exr:ogr-two-rooms {level=4 source=imo2007}
在一场数学竞赛中，一些参赛者是朋友，且友谊是相互的。一个团（clique）是指一组参赛者，其中每两个人都是朋友；少于两个人的组也视为一个团。最大的团的大小是偶数。证明：这些参赛者可以被分成两个房间，使得每个房间中最大的团的大小相等。这是2007年在河内举行的第48届国际数学奥林匹克竞赛的第3题。
:::

## 讨论

- 本章的每个问题都从选择顶点和边开始。与朋友讨论@ex:ogr-committees和@ex:ogr-knights的其他选择，并说明这些选择为何使问题更难。
- 教朋友一个五张牌的魔术，使用真实的扑克牌。按照规则@ex:ogr-cheney进行表演，让朋友猜出方法，然后解释为什么124张牌是可能的，而125张牌不行。
- 一个小项目：扩展程序`examples/D11/tournament`，列出锦标赛中的所有“国王”。在许多随机锦标赛上运行它，寻找每位选手都是“国王”的锦标赛。
