---
title: 答案与解法
---

## 自我检测

::: answer chk:sset-opening
1. 有32个子集，各个层次有$1, 5, 10, 10, 5, 1$个成员。
2. 这个数是$j! \, (5-j)!$，当$j = 0, \dots, 5$时，它的值依次为$120, 24, 12, 12, 24, 120$。它在$j = 2$和$j = 3$处取得最小值。因此，不含包含关系的集合族最多有$120/12 = 10$个成员。
3. 是的。由三对组成的集合族，要从三对中各取一对，所以共有 8 个集合族。其中四个是星形，每个对应一个元素；四个是三角形，每个对应一种选三个元素的方式。
:::

::: answer chk:sset-sperner
1. 不为空时，除了$\emptyset$以外都不可以，因为$\emptyset$是每个集合的子集。LYM 不等式中$\emptyset$对应的项是$1/\binom{n}{0} = 1$，因此不能再有别的项。
2. 最大规模是$\binom{7}{3} = 35$。这样的集合族有两个：3 元集层和 4 元集层。
3. 五个二元集给出$\frac{5}{15} = \frac{1}{3}$。所以$x$个三元集需要满足$\frac{x}{20} \le \frac{2}{3}$，即$x \le 13$。
:::

::: answer chk:sset-symmetric-chains
1. 有$\binom{6}{3} = 20$条链。根据@eq:sset-chain-lengths，有1条、5条、9条、5条链，分别包含7个、5个、3个、1个成员。总和是$7 + 25 + 27 + 5 = 64$。
2. 集合$A_{n-r} \cup \{x\}$有$n - r + 1$个元素。$n + 1$中终止于这个大小的对称链，必须从大小$r$开始。第一列从那里开始，第二列从大小$r + 1$开始。
3. 至多有$\binom{n}{\lfloor n/2 \rfloor}$种选择。如果$S$是正号对应的下标集合，那么和是$2 v_S - v_{[n]}$。这个和恰好落在长度为 2 的开区间内，当且仅当$v_S$落在某个长度为 1 的开区间内。现在对$d = 1$使用@thm:sset-littlewood-offord。
:::

::: answer chk:sset-intersecting
1. 五个，即星形。这是@thm:sset-ekr在$n = 5 > 4 = 2k$时的等号情形，此时界为$\binom{4}{1} = 4$。
2. 它是$7! = 5040$个循环序中$3! \cdot 5! = 720$内的一个弧。所以$\lvert \mathcal{F} \rvert \le 3 \cdot 5040 / 720 = 21$。
3. 集合$\{2\}$变为$\{1\}$。集合$\{1, 3\}$保持不变，因为它不包含2。集合$\{2, 3\}$保持不变，因为$\{1, 3\}$已经存在于这个家族中。
:::

::: answer chk:sset-hilton-milner
1. 对所有$n > 4$，这个界都是$(n - 1) - (n - 3) + 1 = 3$。这就是三角形。
2. 在情形 2 中。我们要加入所有包含$x$和$y$的$k$元集。如果缺少其中任何一个，集合族就不是最大的。
3. $\lvert \mathcal{F}_0 \rvert = \binom{7}{2} = 21$，以及$\lvert \mathcal{F}_1 \rvert = 1 + 4 \cdot 5 = 21$。这里$n = (t+1)(k-t+1) = 9$，这是使$\mathcal{F}_0$最优的最小$n$。
:::

::: answer chk:sset-shadows
1. 它们不同的最大元素是 5，它属于$\{2, 5, 7\}$。所以$\{3, 4, 7\}$排在前面。
2. $23 = \binom{6}{3} + \binom{3}{2} = 20 + 3$，所以 $\partial_3(23) = \binom{6}{2} + \binom{3}{1} = 18$。
3. 它前面有23个三元组，因此是$b_3 = 7$、$b_2 = 4$和$b_1 = 1$。这个三元组是$\{1, 4, 7\}$。
:::

::: answer chk:sset-kruskal-katona
1. $12 = \binom{5}{3} + \binom{2}{2} + \binom{1}{1}$，所以图至少有 $10 + 2 + 1 = 13$ 条边。
2. 前6个三元组是 $123, 124, 134, 234, 125, 135$。取 $124, 134, 234, 125, 135, 235$。两个家族中所有对都出现在 $[5]$ 中，除了 $45$ 在阴影部分。在第一个家族中，元素1出现在5个三元组中。在第二个家族中，没有任何元素出现在超过4个三元组中。
3. 在情况2中，对$m$的归纳需要$\mathcal{F}_0$的成员数少于$m$。
:::

::: answer chk:sset-traces
1. 它打散$\emptyset$、$\{1\}$、$\{2\}$和$\{3\}$。一个含两个元素的集合$x < y$没有被完全打散，因为没有任何一个成员包含$y$而不包含$x$。因此，共有4个集被完全打散，数量与成员数相同。
2. $1 + 10 + 45 + 1 = 57$.
3. 这个上界是$3 \log_2 6 \approx 7.75$，因此最多有7条边。从3维超立方体中移除两个邻居。这会移除$3 + 3 - 1 = 5$条边，剩下7条边。
:::

::: answer chk:sset-computing
1. 这个块是$1, 2$。我们移除它，加上3，再加最小的正整数。结果是$\{1, 3, 5, 6\}$。
2. 下一组仅依赖于该组本身。但一个64位的字只能容纳有限多个元素（该包支持最多63个），因此列表必须在某个元素过大之前停止。
3. 除去一个成员外，所有成员共有的元素有7种选择；在其余元素中，$K$有$\binom{6}{3} = 20$种选择。这个族这两项都能确定。
:::

## 练习题

::: solution exr:sset-two-sizes
大小 0 和 4 都不可能，因为$\emptyset$和$[4]$与所有集合都可比。

大小 1 和 2：有$i \ge 1$个单元素集时，各个二元组必须落在其余$4 - i$个元素中。对于$i = 1$和$i = 2$，最多得到$1 + 3$和$2 + 1$个成员；对于$i \ge 3$，不可能有二元组。因此最大为 4，例如$\{1\}, 23, 24, 34$。大小 2 和 3：在$[4]$中取补集。这保持该性质，并把大小 1 和 3 互换。因此最大仍为 4，例如$234, 12, 13, 14$。大小 1 和 3：每个单元素集$\{x\}$只允许不含$x$的那个三元组。因此一个单元素集和一个三元组，最大为 2。

因此大小 1、2 和大小 2、3 都能达到 4。
:::

::: solution exr:sset-chains-by-hand
1. 有 6 个。三个单元素集和三个二元组构成一个包含关系的循环$1, 12, 2, 23, 3, 13$。一个分解把每个单元素集与一个二元组配对，三个配对中的一个还被$\emptyset$和$[3]$延伸。这个循环有两个匹配：$1 \subset 12, \; 2 \subset 23, \; 3 \subset 13$和$1 \subset 13, \; 2 \subset 12, \; 3 \subset 23$。每个匹配有 3 种方式选长链。因此得到$2 \cdot 3 = 6$。
2. 由@eq:sset-chain-lengths知，有 1 条含 6 个成员的链、$5 - 1 = 4$条含 4 个成员的链和$10 - 5 = 5$条含 2 个成员的链。总数为$6 + 16 + 10 = 32$。
3. 集合$\{5\}$是$\emptyset \cup \{5\}$。因此我们需要链$\emptyset \subset 1 \subset 12 \subset 123 \subset 1234$的第二个序列。它是$5 \subset 15 \subset 125 \subset 1235$。
:::

::: solution exr:sset-ten-triples
1. 列表是 $123, 124, 134, 234, 125, 135, 235, 145, 245, 345$。数字是 7、11、13、14、19、21、22、25、26、28。
2. 由@eq:sset-place知，它之前有$\binom{6}{3} + \binom{3}{2} + \binom{1}{1} = 20 + 3 + 1 = 24$个三元组。因此它的位置是 25。
3. 它之前有49个三元组，且$49 = \binom{7}{3} + \binom{5}{2} + \binom{4}{1} = 35 + 10 + 4$。因此这个三元组是$\{5, 6, 8\}$。
:::

::: solution exr:sset-cascade-hundred
$\binom{8}{4} = 70$和$\binom{9}{4} = 126$，所以$a_4 = 8$，剩下 30。$\binom{6}{3} = 20$和$\binom{7}{3} = 35$，所以$a_3 = 6$，剩下 10。$\binom{5}{2} = 10$，所以$a_2 = 5$，没有剩余。所以
$$ 100 = \binom{8}{4} + \binom{6}{3} + \binom{5}{2} , \qquad \partial_4(100) = \binom{8}{3} + \binom{6}{2} + \binom{5}{1} = 56 + 15 + 5 = 76 . $$
最小的影子有 76 个三元组。第 101 位的集合有$b_4 = 9$、$b_3 = 7$、$b_2 = 6$和$b_1 = 1$，因此它是$\{1, 6, 7, 9\}$。
:::

::: solution exr:sset-lym-equality
由@thm:sset-lym知，每条极大链都包含一个成员。特别地，$\mathcal{F}$非空。设$k$为成员的最大大小。

假设某个$k$元集不在$\mathcal{F}$中。如同@thm:sset-sperner的证明，存在两个$k$元集$A \in \mathcal{F}$和$B \notin \mathcal{F}$，它们只差一次交换。于是$D = A \cap B$有$k - 1$个元素。取一条经过$D$和$B$的极大链，它包含一个成员$F$。$F$的大小至多为$k$，且$F \ne B$。因此$F \subseteq D \subset A$。这是两个成员之间的包含关系，矛盾。

所以所有$k$-集都属于$\mathcal{F}$。元素个数少于$k$的集合是$k$-集的子集，因此不属于$\mathcal{F}$。
:::

::: solution exr:sset-divisors
1. 将$N$的每个约数映到它的质因数集合。这是从约数到含$n$个元素的集合的所有子集的双射；并且$c$整除$d$当且仅当$c$的集合是$d$的集合的子集。由@thm:sset-sperner知，最大大小为$\binom{n}{\lfloor n/2 \rfloor}$。
2. 六条链是
$$ \begin{aligned} & 1, 2, 4, 8, 24, 72, 360; & & 5, 10, 20, 40, 120; & & 3, 6, 12, 36, 180; \\ & 15, 30, 60; & & 9, 18, 90; & & 45 . \end{aligned} $$
它们共有$7 + 5 + 5 + 3 + 3 + 1 = 24$个成员，因此每个约数恰好出现一次。自由集在每条链中至多含一个成员，因此至多含 6 个成员。恰好含三个质因数（计重数）的约数是$8, 12, 18, 20, 30, 45$。若两个不同的数中一个整除另一个，则前者质因数更少。因此这 6 个数构成自由集，最大大小为 6。
:::

::: solution exr:sset-half
$[2k]$中的两个$k$元集不相交当且仅当它们互为补集。因此$\binom{2k}{k}$个集合构成$\frac{1}{2} \binom{2k}{k} = \binom{2k-1}{k-1}$对补集，而$k$元集族是相交的当且仅当每对中至多取一个。最大规模的集族每对恰好取一个。每对有两种独立选择，因此有$2^{\binom{2k-1}{k-1}}$个这样的集族。

以$2k$个元素为中心的星形各不相同，因此其中$2k$个集族是星形族。当$k = 2$时，有$2^3 = 8$个集族含 4 个星形；当$k = 3$时，有$2^{10} = 1024$个集族含 6 个星形，如表所示。
:::

::: solution exr:sset-any-size
1. $2^n$个子集构成$2^{n-1}$对补集。互补的集合不相交，因此$\mathcal{F}$每对中至多含一个集合。
2. 假设$A$和$B = [n] \setminus A$都不在$\mathcal{F}$中。先设二者都非空。由于$A$不能加入，存在成员$C$满足$C \cap A = \emptyset$，因此$C \subseteq B$。同样存在成员$D \subseteq A$。于是$C \cap D = \emptyset$，矛盾。再设$A = \emptyset$且$B = [n]$。集合$[n]$与每个非空集合相交，因此可以加入，矛盾。所以$\mathcal{F}$每对中恰含一个集合。
3. 三角形$12, 13, 23$有 3 个成员。不在三角形中的二元组$\{x, y\}$至多含$\{1, 2, 3\}$中的一个元素。因此它与三角形中的某个二元组不相交，不能加入。但星形有 4 个成员。第 2 部分的证明不成立，因为$[5]$中二元集的补集不是二元集。
:::

::: solution exr:sset-two-families
1. 若$A \in \mathcal{A}$，则$[n] \setminus A \notin \mathcal{B}$，因为这些集合不相交。因此$\mathcal{A}$中各成员的$\lvert \mathcal{A} \rvert$个补集都不在$\mathcal{B}$中。这给出$\lvert \mathcal{A} \rvert + \lvert \mathcal{B} \rvert \le 2^n$。两个非负数的乘积至多是它们和的一半的平方，因此至多为$(2^{n-1})^2 = 4^{n-1}$。
2. 假设$\lvert \mathcal{A} \rvert \ge \binom{n-1}{k-1}$。我们证明$\lvert \mathcal{B} \rvert \le \binom{n-1}{k-1}$，这就足够了。$\mathcal{A}$中各成员的补集至少有$\binom{n-1}{n-k}$个，大小均为$n - k$。我们取$n - 2k$次影子。由@cor:sset-lovasz-form取$x = n - 1$可知，至少有$\binom{n-1}{k}$个大小为$k$的集合位于$\mathcal{A}$中某个成员的补集里。它们都不在$\mathcal{B}$中。因此$\lvert \mathcal{B} \rvert \le \binom{n}{k} - \binom{n-1}{k} = \binom{n-1}{k-1}$。
:::

::: solution exr:sset-seven-pairs
1. 一个有4个顶点的图最多有6条边，因此7条边需要5个顶点，5个顶点是足够的。级联过程是$7 = \binom{4}{2} + \binom{1}{1}$，所以$\partial_2(7) = 4 + 1 = 5$。
2. 这些是 5 个顶点上有 7 条边的图。没有顶点是孤立的，因为 7 条边放不进 4 个顶点。它在$K_5$中的补图有 3 条边。5 个顶点上 3 条边的图是三角形、3 条边的星形图、3 条边的路径，或 2 条边的路径加一条独立的边。因此共有 4 种图。
3. 三角形构成一个三元组族，这个族的影子是一组边。由于$\partial_3(5) = 8 > 7$，三角形至多有 4 个。图$K_4$再多一条边，就有 4 个三角形和 7 条边。
:::

::: solution exr:sset-cube-equality
取一个方向 $x \in [n]$。设 $a \ge b$ 为集合 $\mathcal{A}$ 在两侧的成员数量，不含 $x$ 且含 $x$ 或相反情况。命题 @thm:sset-edge-isoperimetry 的证明对每个方向都成立，因此等式给出 $g(b) = 0$。函数 $g$ 在 0 到 $a$ 之间严格凹，所以在这两点之间为正。因此 $b = 0$ 或 $b = a$。

若$b = a$，等号成立也说明方向$x$上有$b$条边。因此，$\mathcal{A}$的每个顶点沿方向$x$的邻点也在$\mathcal{A}$中。

设$Z$为满足$b = a$的方向集合。当$x \notin Z$时，或所有成员都含$x$，或没有成员含$x$。当$x \in Z$时，可以在每个成员中加或去掉$x$，并仍在$\mathcal{A}$中。设$B$为属于所有成员的$x \notin Z$组成的集合，并设$C = B \cup Z$。每个成员$A$满足$B \subseteq A \subseteq C$。从一个成员出发，通过在$Z$中的元素上作改变，可到达$B$与$C$之间的所有集合。
:::

::: solution exr:sset-shatters-nothing
1. 一个家族被打散$\{x\}$，当且仅当某个成员包含$x$而某个成员不包含。若两个成员不同，则它们在某个$x$上不同，于是$\{x\}$被打散。所以这样的家族只有空家族和单成员家族。这与@eq:sset-sauer在$d = 1$时的情形一致。
2. 区间截出的非空子集由一排点组成。它由首点和末点确定，所以有$n + \binom{n}{2}$个。加上空集，数量为$1 + n + \binom{n}{2}$。对三个点，包含两端点的区间也包含中间点，所以没有一个三点集被打散。这个数量等于@eq:sset-sauer在$d = 3$时的和。所以区间族的大小达到了可能的最大值。
:::

::: solution exr:sset-no-long-chain
1. 一条最长链上的成员按包含关系排序，因此其数量至多为$k$。我们计算最长链与其上一个成员的配对数：$\sum_{F} \lvert F \rvert! \, (n - \lvert F \rvert)! \le k \cdot n!$。然后除以$n!$。
2. 设$M_1 \ge M_2 \ge \dots \ge M_{n+1}$为递减顺序的二项式系数$\binom{n}{i}$，设$x_i$为规模为$M_i$的层级中的成员数量。因此$0 \le x_i \le M_i$和$\sum_i x_i / M_i \le k$。然后
$$ \sum_{i} x_i - \sum_{i \le k} M_i = \sum_{i > k} x_i - \sum_{i \le k} (M_i - x_i) \le M_k \left( \sum_{i > k} \frac{x_i}{M_i} - \sum_{i \le k} \frac{M_i - x_i}{M_i} \right) = M_k \left( \sum_i \frac{x_i}{M_i} - k \right) \le 0 . $$
这里，对$i > k$用了$M_i \le M_k$，对$i \le k$用了$M_i \ge M_k$。$k$个最大层的并集具有这个大小，而不同集合构成的链在每一层中至多有一个成员。
3. 设$\mathcal{F}$为所有和属于$[a, a + k)$的集合$S$的族。若$F_0 \subset F_1 \subset \dots \subset F_k$是不同的成员，则每一步至少使和增加1。因此，$F_0$与$F_k$的和至少相差$k$，二者不可能同时落在该区间内。现在使用第2部分。
:::

::: solution exr:sset-lovasz-steps
1. 对$j$归纳。当$j = 1$时，即@cor:sset-lovasz-form。设$j \ge 2$且$r = k - j + 1 \ge 1$。由归纳法有$\lvert \partial^{j-1} \mathcal{F} \rvert \ge \binom{x}{r}$，且这个家族有$\binom{y}{r}$个成员，其中$y \ge x \ge r$。它的影子是$\partial^j \mathcal{F}$，并且至少有$\binom{y}{r-1} \ge \binom{x}{r-1} = \binom{x}{k-j}$个成员。
2. 当$r = 2$时，无须证明。设$r \ge 3$，并假设有超过$\binom{x}{r}$个含$r$个顶点的完全子图。由$x \ge r$，其数量超过$\binom{y}{r}$，其中$y > x$。在第1部分中取$j = r - 2$，则至少有$\binom{y}{2} > \binom{x}{2}$条边落在其中一个子图内。这些点对都是边，矛盾。
3. 由$\binom{x}{2} = 100$得$x = \frac{1}{2}(1 + \sqrt{801}) \approx 14.651$，且$\binom{x}{3} \approx 421.7$。所以三角形至多421个。要得到精确上界，100条边等于$\binom{14}{2} + \binom{9}{1}$。数$m = \binom{14}{3} + \binom{9}{2} = 364 + 36 = 400$具有性质$\partial_3(m) = 91 + 9 = 100$。下一个数是$401 = \binom{14}{3} + \binom{9}{2} + \binom{1}{1}$，且$\partial_3(401) = 101$。所以含100条边的图至多有400个三角形。
:::

::: solution exr:sset-ekr-ratio
1. 设$c_j = \binom{n-k-j}{k-j}$。由帕斯卡法则，对$j < k$的$c_j = \binom{n-k-j-1}{k-j} + c_{j+1} \ge c_{j+1}$成立。负特征值是$-c_j$，其中$j$为奇数，所以最小的一个是$-c_1 = -\binom{n-k-1}{k-1}$。
2. 一个交集族是克纳泽尔图的一个独立集。该图有$N = \binom{n}{k}$个顶点，每个顶点有$c_0 = \binom{n-k}{k} = \frac{n-k}{k} c_1$个邻居。比值界给出
$$ \lvert \mathcal{F} \rvert \le N \cdot \frac{c_1}{c_0 + c_1} = \binom{n}{k} \cdot \frac{1}{\frac{n-k}{k} + 1} = \frac{k}{n} \binom{n}{k} = \binom{n-1}{k-1} . $$
3. 对$S$的邻居求$f$的和，等于对$S$的补集中的所有$k$元集$T$求$f(T)$的和。每个$x \notin S$落在其中$\binom{n-k-1}{k-1}$个集合里。所以这个和是
$$ \binom{n-k-1}{k-1} \sum_{x \notin S} a_x = - \binom{n-k-1}{k-1} f(S) , $$
由于所有 $a_x$ 的和为 0，只需证明 $f \ne 0$。若 $f = 0$，则交换 $x \in S$ 和 $y \notin S$ 可得 $a_x = a_y$ 对所有 $x \neq y$ 成立。于是所有 $a_x$ 相等，且和为 0，故它们均为 0。
:::

::: solution exr:sset-complexes
1. 设$\mathcal{K}$是这样的复形，并设$\mathcal{K}_i$是由其含$i$个元素的成员组成的家族。由于$\mathcal{K}$是下集，$\partial \mathcal{K}_{i+1} \subseteq \mathcal{K}_i$。所以由@thm:sset-kruskal-katona得$\partial_{i+1}(f_{i+1}) \le f_i$。现在设这些不等式都成立。令$\mathcal{K}$由$\emptyset$组成，并对每个$i \le r$取按 colex 序排在前面的$f_i$个$i$元集。由@prop:sset-first-sets，前$f_{i+1}$个集合的影子由前$\partial_{i+1}(f_{i+1})$个$i$元集组成。这些集合都在$\mathcal{K}$中。所以$\mathcal{K}$是下集；当$n$足够大时，它落在$\mathcal{P}([n])$中。
2. 第一个存在。我们有$\partial_4(2) = \binom{4}{3} + \binom{3}{2} = 7$，$\partial_3(7) = 9$由@ex:sset-seven-triples得到，而$9 = \binom{4}{2} + \binom{3}{1}$给出$\partial_2(9) = 4 + 1 = 5$。第二个不存在：$8 = \binom{4}{3} + \binom{3}{2} + \binom{1}{1}$给出$\partial_3(8) = 6 + 3 + 1 = 10 > 9$。
:::

::: solution exr:sset-kk-equality
我们用$\binom{A}{k}$表示集合$A$中所有$k$元集的家族。若$\mathcal{F}$是极值的，则$S_{ij}(\mathcal{F})$也是极值的，因为它的影子不会更大。我们常用*交换路径*：集合$A$中任意两个$r$元集，都可以用$A$中的一列$r$元集连起来，其中相邻两个只差一次交换。

*第1和第2部分。* 设$m = \binom{a}{k} - e$，其中$e \in \{0, 1\}$，这里$a \ge k$对$e = 0$成立，而$a > k$对$e = 1$成立。我们证明每个极值家族$\mathcal{F}$都是$\binom{A}{k}$去掉它的$e$个成员，其中$A$是一个含$a$个元素的集合。这就证明了这两部分，因为所有这样的家族只差元素名称。我们有$\partial_k(m) = \binom{a}{k-1}$。当$e = 1$时这成立，因为前$m$个集合是$\binom{[a]}{k}$去掉最后一个集合，而$[a]$中每个$(k-1)$元集都至少落在$[a]$的两个$k$元集中。我们对$k$归纳。当$k = 1$和$e = 0$时命题显然成立，而起步只需这一情形。

*稳定族。* 设$\mathcal{F}$是极值的，且在所有$S_{1j}$下不变。前$m$个集合满足$\lvert \mathcal{I}_1 \rvert = \binom{a-1}{k-1}$，因为对$e = 1$缺少的那个集合不含1。由@thm:sset-kruskal-katona的证明，我们处于情形1，并且其中所有不等式都是等式。所以$\lvert \mathcal{F}_1 \rvert = \binom{a-1}{k-1}$且$\lvert \partial \mathcal{F}_1 \rvert = \binom{a-1}{k-2}$。归纳可得：存在含$a - 1$个元素的集合$B$，使$\mathcal{F}_1 = \binom{B}{k-1}$。由于$\partial \mathcal{F}_0 \subseteq \mathcal{F}_1$，$\mathcal{F}_0$的所有成员都在$B$中。其数量是$\binom{a-1}{k} - e$。所以$\mathcal{F}$是$\binom{B \cup \{1\}}{k}$去掉$e$个成员。

*退一次平移。* 平移$S_{1j}$可以把每个极值家族变成稳定族。所以只需证明：若$\mathcal{F}$是极值的，且$\mathcal{G} = S_{ij}(\mathcal{F})$是$\binom{A}{k}$去掉$e$个成员，则$\mathcal{F}$也是这种形式。我们使用@eq:sset-shift-rule。

若$A$不含$i, j$中任何一个，则$\mathcal{F} = \mathcal{G}$。设$j \in A$且$i \notin A$。$\mathcal{G}$的某个成员包含$j$：当$e = 1$时，在$\binom{A}{k}$中有$\binom{a-1}{k-1} \ge 2$个集合含$j$。把$j$换成$i$所得集合也在$\mathcal{G}$中，但它不在$A$中，矛盾。若$i, j \in A$，则$\mathcal{F}$和$\mathcal{G}$在每一对$\{X, X^*\}$中集合数相同。所有满足$X$且$X^*$的集合$X \in \mathcal{G}$都在$A$中。所以$\mathcal{F} \subseteq \binom{A}{k}$，并且缺$e$个集合。

现在设$i \in A$、$j \notin A$和$A' = A \setminus \{i\}$。$\mathcal{G}$中没有成员含$j$。所以对每个满足$R \cup \{i\} \in \mathcal{G}$的$R$，$R \cup \{i\}$和$R \cup \{j\}$中恰有一个属于$\mathcal{F}$。设$\mathcal{P}_i$和$\mathcal{P}_j$分别是第一类和第二类集合$R$构成的家族。则$\mathcal{P}_i \cup \mathcal{P}_j$是$\binom{A'}{k-1}$去掉至多$e$个集合。我们来数$\partial \mathcal{F}$。

- 不含$i$和$j$的集合恰好构成$\binom{A'}{k-1}$。集合$R \in \mathcal{P}_i \cup \mathcal{P}_j$在影子中。若$R$是缺少的那个集合，则$e = 1$，且$\binom{A'}{k}$中的集合都是$\mathcal{F}$的成员。由于$a - 1 \ge k$，其中有一个含$R$。
- 含$i$的集合来自$\partial \mathcal{P}_i$，含$j$的集合来自$\partial \mathcal{P}_j$。

所以$\binom{a}{k-1} = \binom{a-1}{k-1} + \lvert \partial \mathcal{P}_i \rvert + \lvert \partial \mathcal{P}_j \rvert$，且$\lvert \partial \mathcal{P}_i \rvert + \lvert \partial \mathcal{P}_j \rvert = \binom{a-1}{k-2}$。但$A'$中每个$(k-2)$元集都在$\partial \mathcal{P}_i \cup \partial \mathcal{P}_j$中。当$e = 1$时，这是因为它至少落在$A'$的两个$(k-1)$元集中。所以$\partial \mathcal{P}_i$和$\partial \mathcal{P}_j$不相交。

设$\mathcal{P}_i$和$\mathcal{P}_j$都非空。在$\binom{A'}{k-1}$中取一条从$\mathcal{P}_i$的集合到$\mathcal{P}_j$的集合、无重复的交换路径。我们可以避开缺少的集合$R_0$：若$R_0$夹在$(R_0 \setminus \{x\}) \cup \{y\}$和$(R_0 \setminus \{x'\}) \cup \{y'\}$之间，就用$(R_0 \setminus \{x\}) \cup \{y'\}$替换它。这个集合等于这两者之一，或与它们各自只差一次交换。所以路径上有相邻的$R \in \mathcal{P}_i$和$R' \in \mathcal{P}_j$。集合$R \cap R'$含$k - 2$个元素，且同时属于两个影子，矛盾。

所以其中一个家族为空，且$\mathcal{F}$是$\binom{A}{k}$或$\binom{A' \cup \{j\}}{k}$去掉$e$个成员。

*第三部分.* 我们有$\binom{a_2}{2} + a_1 + q = \binom{a_2}{2} + a_2 = \binom{a_2 + 1}{2}$。因此，在关于$m$的级联中，最后两项合并为一项$\binom{a_2+1}{2}$。这一项给出影子的$a_2 + 1$个集合，而原来的两项给出$\binom{a_2}{1} + \binom{a_1}{0} = a_2 + 1$个。若$a_2 + 1 = a_3$，我们用同样的方式合并$\binom{a_3}{3} + \binom{a_3}{2} = \binom{a_3 + 1}{3}$，由帕斯卡法则可知，影子的和不变。我们一直进行下去，直到得到一个级联。因此$\partial_k(m + q) = \partial_k(m)$。

*第四部分.* 设$\mathcal{U}$为前$m + q$个集合构成的集合族。由$\mathcal{U}$中$m$个成员组成的每个子族，其影子至多包含$\partial_k(m)$个集合，因此它是极值的。假设$m$是刚性的。对于集合族$\mathcal{W}$，设$d_{\mathcal{W}}(x)$为包含$x$的成员数。任取$\mathcal{U}$中的$m + 1$个成员$\mathcal{W}$。对$F \in \mathcal{W}$，诸集合族$\mathcal{W} \setminus \{F\}$在名称替换下相同。所以它们的度数平方和对每个$F$都相同。这个和是
$$ \sum_x d_{\mathcal{W}}(x)^2 - 2 \sum_{x \in F} d_{\mathcal{W}}(x) + k . $$
所以$\sum_{x \in F} d_{\mathcal{W}}(x)$对所有$F \in \mathcal{W}$都相同。

*$q \ge 2$的情形。* 这里$a_2 \ge a_1 + 2 \ge 3$，于是$2 \le i \le k$时$a_i \ge i + 1$。设$w = a_k + 1 \ge k + 2$。则$\mathcal{U}$包含$[k+1]$中的全部$k$元集以及集合$F' = [k-1] \cup \{w\}$。设$F = [k]$，$E_1 = [k+1] \setminus \{1\}$，$E_2 = [k+1] \setminus \{k\}$。我们选取$\mathcal{W}$，使它包含$F$、$F'$和$E_2$，但不含$E_1$。这是可行的，因为$m + 1 \ge 3$和$q - 1 \ge 1$个集合被排除在外。设$\mathcal{W}'$为同一集合族，但把$E_2$换成$E_1$。差值
$$ \sum_{x \in F} d_{\mathcal{W}}(x) - \sum_{x \in F'} d_{\mathcal{W}}(x) = d_{\mathcal{W}}(k) - d_{\mathcal{W}}(w) $$
是0，且$\mathcal{W}'$也是0。但$E_1$包含$k$而不包含$w$，而$E_2$一个都不包含。因此两个差值不相等，矛盾。

*$q = 1$的情形。* 这里$\mathcal{W} = \mathcal{U}$，并用$d$表示它的度数。设$x < y$，$y \in F \in \mathcal{U}$，$x \notin F$。则$(F \setminus \{y\}) \cup \{x\}$在 colex 序中排得更靠前，所以它在$\mathcal{U}$中，由度数和为常数可得$d(x) = d(y)$。设$v = a_k + 1$为出现过的最大元素。

若$v = k + 1$，则对所有$i$有$a_i = i$，且$m = k = \binom{k+1}{k} - 1$。这是第二部分的情形。因此$v \ge k + 2$，且$[k+1]$中的所有$k$元集都在$\mathcal{U}$中。集合$[k-1] \cup \{v\}$在$\mathcal{U}$中，所以对$k \le x < v$有$d(x) = d(v)$。对$x < k$，集合$[k+1] \setminus \{x\}$给出$d(x) = d(k+1) = d(v)$。因此$[v]$上所有元素的度数都相等。

映射$F \mapsto (F \setminus \{v\}) \cup \{1\}$把含$v$而不含1的成员，映到含1而不含$v$的成员，并且它是单射。由于$d(1) = d(v)$，两类成员一样多，所以这个映射是双射。集合$\{1\} \cup \{v-k+1, \dots, v-1\}$包含于$[v-1]$，所以它在$\mathcal{U}$中。它的原像是$\{v-k+1, \dots, v\}$，即$[v]$中最后一个$k$元集。因此$\mathcal{U} = \binom{[v]}{k}$且$m = \binom{v}{k} - 1$。这是第二部分的情形，矛盾。

所以，具$s = 1$的数只有在具有第二部分的形式时才刚性。具$s \ge 2$的数此处不予讨论，第一部分中的情形除外。Mörs 的论文给出了所有$m$的充要条件。我们用计算机列出了$[6]$中所有的三元集极值族，范围为$1 \le m \le 20$。在这个范围内，只要$s \ge 2$，同样大小的所有族在名称替换下都相同。
:::

::: solution exr:sset-count-families
1. 函数`MaximalIntersecting(6, 3, 10, visit)`访问了1024个集合族。这正是$2^{10}$，如@exr:sset-half所述。
2. 有13种类型。我们选取一个家族，对其应用$[6]$的所有720种排列，将结果从列表中删除，然后重复此过程。各类家族的数量为
$$ 6, \; 6, \; 12, \; 20, \; 20, \; 60, \; 60, \; 90, \; 90, \; 120, \; 180, \; 180, \; 180 , $$
总和为1024。具有6个家庭的两种类型是星型结构以及在5个元素集合中所有三元组构成的家庭。在这两种结构中，一个元素具有特殊角色，其余五个元素的任意排列都保持该家庭不变。
3. 有12个家庭，其中每个元素恰好出现在5个三元组中。这样的家庭由$720/12 = 60$个排列保持。一个例子是$123, 125, 134, 146, 156, 236, 245, 246, 345, 356$。
:::

::: solution exr:sset-lean-sperner
在 Mathlib 中，定理说大小至多为$\binom{c}{\lfloor c/2 \rfloor}$，其中$c$是该类型的大小。对于类型`Fin 4`，它是$\binom{4}{2} = 6$。对于第二部分，我们取所有含两个元素的集合。若$A \subseteq B$，且两者都含两个元素，则$A = B$。

```lean
import Mathlib.Combinatorics.SetFamily.LYM

open Finset

theorem four_le (F : Finset (Finset (Fin 4)))
    (hF : IsAntichain (· ⊆ ·) (F : Set (Finset (Fin 4)))) : #F ≤ 6 := by
  have h := hF.sperner
  simp only [Fintype.card_fin] at h
  exact h.trans (by decide)

theorem four_sharp : ∃ F : Finset (Finset (Fin 4)),
    IsAntichain (· ⊆ ·) (F : Set (Finset (Fin 4))) ∧ #F = 6 := by
  refine ⟨powersetCard 2 univ, ?_, by decide⟩
  intro A hA B hB hne hsub
  simp only [mem_coe, mem_powersetCard] at hA hB
  exact hne (eq_of_subset_of_card_le hsub (by rw [hA.2, hB.2]))
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
