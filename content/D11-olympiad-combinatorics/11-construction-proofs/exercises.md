---
title: 练习
---

::: exercise exr:cons-kings-seven {level=1}
在一个$7 \times 7$棋盘上，求最多可以放置多少个国王，使得任意两个国王互不攻击。给出一种摆放方式，并将棋盘分割成若干块，每块至多包含一个国王。
:::

::: exercise exr:cons-rooks-small {level=1}
(a) 在一个$6 \times 6$棋盘上找出一组6个车的互不攻击的摆法，使得没有空的$3 \times 3$格。(b) 证明：5个车的互不攻击摆法总会留下一个空的$3 \times 3$格。验证两部分都与@prop:cons-rooks相符。
:::

::: exercise exr:cons-gray-four {level=1}
写出@def:cons-gray的代码$G_4$。在从位置$t$到位置$t + 1$的每一步中，找出哪一位发生变化，位的位置从右往左从0开始编号。将结果与$t + 1$的二进制形式末尾零的个数进行比较。
:::

::: exercise exr:cons-de-bruijn-small {level=1}
验证$0011$是阶数为 2 的德布鲁因序列，并验证$0000100110101111$是阶数为 4 的德布鲁因序列。对于后者，按顺序列出 16 个窗口。
:::

::: exercise exr:cons-egyptian-run {level=1}
对@prop:cons-egyptian进行贪婪规则运算，应用于$\frac{3}{7}$、$\frac{5}{6}$和$\frac{2}{9}$。通过相加单位分数来验证每个答案。
:::

::: exercise exr:cons-coins-seven {level=1}
硬币的面值为1、7和10。求最小的金额，使得贪心法则使用的硬币不是最少的，并证明对于所有更小的金额该法则都是最优的。
:::

::: exercise exr:cons-gray-formula {level=2}
证明：$G_d$中从0开始计数的位置$t$上的词，是$t \oplus \lfloor t/2 \rfloor$的二进制形式。这里$\oplus$逐位组合两个数，其中$0 \oplus 0 = 1 \oplus 1 = 0$和$0 \oplus 1 = 1 \oplus 0 = 1$。（对$d$进行归纳，并利用$G_{d+1}$后半部分的反射对称性。）
:::

::: exercise exr:cons-de-bruijn-letters {level=2}
设 $q \ge 2$ 和 $k \ge 1$。证明存在一个长度为 $q^k$ 的循环序列，其元素来自 $\{0, 1, \dots, q - 1\}$，其中每个长度为 $k$ 的字恰好出现一次作为窗口。写出一个满足 $q = 3$ 和 $k = 2$ 的例子。
:::

::: exercise exr:cons-de-bruijn-three {level=2}
证明恰好有两个阶数为3的德布鲁因序列以$000$开头。（先找出第四个和最后一个字母。）
:::

::: exercise exr:cons-egyptian-split {level=2}
(a) 验证$\frac{1}{n} = \frac{1}{n + 1} + \frac{1}{n(n + 1)}$对$n \ge 1$成立。(b) 证明：对每个$k \ge 3$，数1可以写成$k$个分母互不相同的单位分数之和。(c) 为什么这对$k = 2$不成立？
:::

::: exercise exr:cons-boxes-finite {level=2}
在游戏 @prop:cons-boxes 中，从任意状态开始，证明每一条移动序列都是有限的。（使用 @def:mono-lex 和 @thm:mono-lex-wellfounded。）
:::

::: exercise exr:cons-knights {level=2}
在$8 \times 8$棋盘上，最多可以放置多少个骑士，使得任意两个骑士互不攻击？（为求上界，将棋盘分成八个部分，每部分包含$2 \times 4$个格子，并将每部分的格子配对。）
:::

::: exercise exr:cons-stones-small {level=2}
在$(x, y)$处玩@prop:cons-stones游戏，使用$1 \le x, y \le 4m$，对于整数$m \ge 1$。求艾米可以确保放置的红色石子的最大数量。
:::

::: exercise exr:cons-japanese-four {level=2}
(a) 画出@prop:cons-japanese在$n = 4$时的例子。列出它的8条忍者路径，并数出每条路径上的红色圆圈。(b) 对于任意有4行的日本三角形，利用@lem:cons-ninja-sum求$S_2$、$S_3$和$S_4$的下界，并推出存在某条路径上有3个红色圆圈。
:::

::: exercise exr:cons-coins-best {level=2}
硬币的面值为1、2、5和10。证明贪心法则对每一笔金额都使用最少的硬币。（取一笔使用最少硬币的付款。证明它至多有一个1分硬币，至多有两个2分硬币，不能同时有两个2分硬币和一个1分硬币，且至多有一个5分硬币。）
:::

::: exercise exr:cons-egyptian-code {level=2 compute=true}
使用 examples/D11/debruijn 中的函数`Egyptian`。对于每个最简分数$p/q$，其中$1 \le p < q \le 50$，求其贪心展开的项数。最大的项数是多少？哪些分数达到它？其中最后一个分母最大的是哪一个？
:::

::: exercise exr:cons-fleas {level=3}
这是在大田举行的奥林匹克竞赛的第3题@imo2000：

$k$ 是一个正实数。$N$ 是大于 1 的整数。在一条直线上放置 $N$ 个点，且不全重合。操作过程如下：任选两个不重合的点 $A$ 和 $B$。假设 $A$ 在 $B$ 的右侧。将 $B$ 替换为另一个位于 $A$ 右侧的点 $B'$，使得 $AB' = kBA$。对于哪些 $k$ 值，可以通过反复操作将这些点任意地向右移动？
:::

::: exercise exr:cons-caro-wei {level=3}
设$G$为一个图，设$d(v)$为顶点$v$的度数。证明$G$中存在一个独立集，其顶点数至少为$\sum_v \frac{1}{d(v) + 1}$。证明该上界给出的下界为@ex:cons-independent，并找出一个图使得该下界更大。
:::

::: exercise exr:cons-line-graph {level=3}
$D_{k+1}$中遵循箭头且恰好访问每个顶点一次的环称为$D_{k+1}$的哈密顿环。证明阶为$k$的德布鲁因序列，以$k$个零开头，与$D_{k+1}$的哈密顿环一一对应，其中环无起点顶点。$D_4$有多少个哈密顿环？
:::

::: exercise exr:cons-prefer-one {level=3}
设$k \ge 2$。写下$k$个零。然后逐个添加字母：若最后$k$个字母构成一个此前未出现过的词，则添加1；否则若添加0能得到一个新词，则添加0；否则停止。证明长度为$k$的每个词恰好出现一次，因此该序列的长度为$2^k + k - 1$。M. H. Martin 于1934年提出此规则@martin1934。
:::

::: exercise exr:cons-de-bruijn-count {level=4 source=debruijn1946}
证明：以$k$个零开头的阶为$k$的德布鲁因序列的个数为$2^{2^{k-1} - k}$。用程序 examples/D11/debruijn 验证$k = 2, 3, 4$时的公式。
:::

::: exercise exr:cons-cape-town {level=4 source=imo2014}
这是开普敦举行的奥林匹克竞赛的第5题@imo2014：

<!-- mhb:allow W003 该题目的题干引自国际数学奥林匹克竞赛（IMO）-->
对于每一个正整数$n$，开普敦银行发行面值为$\frac{1}{n}$的硬币。给定一个有限的硬币集合（面值可能相同也可能不同），其总价值不超过$99 + \frac{1}{2}$，证明可以将这个集合分成100组或更少的组，使得每组的总价值不超过1。
:::

## 谈谈它

- 本章中的几个证明是算法。与朋友讨论，哪些算法可以在计算机上运行，哪些会耗费太长时间，并说明即使运行缓慢的算法也能证明某个对象的存在。
- 把阶为3的德布鲁因序列用桌上的8张卡片教给朋友，每张卡片上写0或1。请你的朋友沿圆圈读出这八个窗口，然后根据图$D_4$构造阶为4的序列。
- 一个小项目：编写一个程序来玩@prop:cons-stones的石子游戏，用 Ben 的策略对抗随机选择的 Amy，并验证她放置的石子从不超过100颗。
