---
title: 练习
---

::: exercise exr:cgt-take-three {level=1}
在减法游戏中，对于$S = \{1, 2, 3\}$，证明P点是4的倍数。从21个石子和40个石子的堆中，谁会赢？若有获胜的第一步，请给出该步骤。
:::

::: exercise exr:cgt-powers-two {level=1}
一步操作是从一堆中移除一个 2 的幂次的石子：1、2、4、8 或更多。证明 P 点是 3 的倍数。
:::

::: exercise exr:cgt-sub-25 {level=1}
在取走方案为 $S = \{2, 5\}$ 的减法游戏中，计算 0 到 13 个石子的SG值。用 @lem:cgt-subtraction-period 之后的检验说明这些值从一开始就以 7 为周期，并列出所有P-位置。找出从 100 个石子的堆出发的所有必胜走法。
:::

::: exercise exr:cgt-nim-small {level=1}
3, 5 和 6 个石子的 Nim 游戏是 P 位置吗？找出从 2, 5 和 6 个石子堆出发的所有必胜走法。
:::

::: exercise exr:cgt-mex-small {level=1}
每步从一个有 $n$ 个石子的堆中至少取 1 个石子，至多取一半，即至多 $\lfloor n/2 \rfloor$ 个。用 @eq:cgt-grundy 计算 0 到 15 个石子的SG值。哪些堆是P-位置？猜一猜其中的规律。
:::

::: exercise exr:cgt-tetrahedron {level=1}
在四面体（有四个面，每个顶点有三条棱）上玩 @prop:cgt-polyhedron 的游戏。证明无论玩家怎么走，游戏都会以没有胜者结束。
:::

::: exercise exr:cgt-wythoff-small {level=1}
按 @prop:cgt-wythoff，列出满足 $b_k \le 20$ 的威斯夫游戏P-位置 $(a_k, b_k)$。然后找出从 $(5, 9)$ 出发的所有必胜走法。
:::

::: exercise exr:cgt-chomp-square {level=2}
在 $n$ 行 $n$ 列的正方形棋盘上，找出先手在切块游戏（Chomp）中的必胜策略，其中 $n \ge 2$。（第一步下在 $(1, 1)$，并说明之后的应对。）
:::

::: exercise exr:cgt-chomp-two-rows {level=2}
考虑两行的切块游戏（Chomp），其中上行长度不超过下行。将一个位置表示为$(t, b)$，其中上行有$t$个格子，下行有$b$个格子，其中有一个毒格。证明P-位置是那些满足$b = t + 1$的位置。在两行、共$n$列的完整棋盘上，第一步的必胜走法是什么？
:::

::: exercise exr:cgt-kayles-first {level=2}
不用凯勒斯的数值，证明先手在每一排 $n \ge 1$ 个钉子的游戏中都能获胜。（先走一步使剩下的两排相等，然后用配对策略。）
:::

::: exercise exr:cgt-nim-sum-props {level=2}
设$a$、$b$和$c$为自然数。

1. 证明 $a + b = (a \oplus b) + 2 d$，其中 $d$ 是一个数：当 $a$ 和 $b$ 在某一位上都是 1 时，该位上的二进制数字就取 1。
2. 由此推出 $a \oplus b \le a + b$，并且 $a \oplus b$ 和 $a + b$ 同为偶数或同为奇数。
3. 若$a \oplus b \oplus c = 0$，则$a$、$b$和$c$中最大的一个至多等于其余两个的和。
:::

::: exercise exr:cgt-dominoes {level=2}
两位玩家轮流在一块有$m$行和$n$列的棋盘上放置多米诺骨牌。每块多米诺骨牌覆盖两个相邻的空格（共享一条边），无法放置多米诺骨牌的玩家输。证明当$m$和$n$均为偶数时，第二位玩家获胜；当$m$为偶数且$n$为奇数时，第一位玩家获胜。
:::

::: exercise exr:cgt-pegs-small {level=2}
在@prop:cgt-pegs中取$n = 4$和$k = 2$。对艾丽丝的四种第一步走法，分别给出证明中鲍勃的应答，并把游戏下完。然后取$n = 5$和$k = 2$，通过搜索找出艾丽丝所有能获胜的第一步走法。
:::

::: exercise exr:cgt-sum-values {level=2}
一个局面是减法游戏（规则$S = \{1, 2\}$）中一个有 11 颗石子的堆，与减法游戏（规则$S = \{1, 3, 4\}$）中一个有 12 颗石子的堆之和。求这个和的 Grundy 值，以及所有必胜走法。
:::

::: exercise exr:cgt-hex-small {level=2}
将六边形棋盘的各行从顶部起编号为 0，每行的格子从左边起编号为 0。每一行比上一行向右错开半个格子，如@fig:cgt-hex所示，因此格子$(r, c)$与$(r, c \pm 1)$、$(r - 1, c)$、$(r - 1, c + 1)$、$(r + 1, c - 1)$和$(r + 1, c)$相接。先手连接顶部和底部。

1. 在 2 行的棋盘上，找出一个能获胜的第一步走法，以及之后相应的应答。
2. 在 3 行的棋盘上，证明先手把第一颗棋子放在中心$(1, 1)$处能获胜。
:::

::: exercise exr:cgt-rook-queen {level=2}
一个大棋盘的格子$(a, b)$上有一枚车，棋盘的列和行都从左下角起编号为 0。一步可以把车向左或向下走到任意正数格。不能走的人输。

1. 证明这个游戏等价于两个堆的尼姆游戏，并找出其必败位置。
2. 现在$(a, b)$格上有一枚皇后，它还可以向左下方沿对角线移动任意格数。证明这个游戏是威佐夫游戏，并找出从$(9, 14)$出发的必胜走法。
:::

::: exercise exr:cgt-grundy-code {level=2 compute=true}
使用程序 examples/D11/grundy 中的 Subtraction 函数，计算减法游戏（规则$S = \{2, 5, 6\}$）在 0 到 40 颗石子时的 Grundy 值。找出周期，并用@lem:cgt-subtraction-period之后的检验来证明它。
:::

::: exercise exr:cgt-nim-player {level=2 compute=true}
编写一个程序，与人下尼姆游戏。程序读入各堆的石子数，轮到自己时使用 examples/D11/grundy 中的 NimMove 函数。没有能获胜的走法时，它从最大的堆中取走一颗石子，等对方犯错。从三堆 3、4、5 开始，分别作为先手和后手下这个程序。
:::

::: exercise exr:cgt-misere {level=3}
在“误杀尼姆”游戏中，规则与尼姆游戏相同，但取走最后一颗石子的玩家会输。设一个位置至少有一颗石子。证明该位置是P位（先手必败位）恰好在以下两种情况下成立：要么某个堆中至少有2颗石子且尼姆和为0，要么每个堆中至多有1颗石子，且大小为1的堆的个数为奇数。
:::

::: exercise exr:cgt-staircase {level=3}
证明第 4 节末尾关于一行硬币的命题：按那里的定义记空隙为$g_1, g_2, \dots$，一个局面是 P-位置，当且仅当$g_1 \oplus g_3 \oplus g_5 \oplus \dots = 0$。
:::

::: exercise exr:cgt-two-moves {level=3}
设$1 \le a < b$，考虑规则为$S = \{a, b\}$的减法游戏。设$r$为$n$除以$a + b$的余数。证明：堆$n$是 P-位置，当且仅当$r < b$成立，且$r$除以$2a$的余数小于$a$。用@exr:cgt-sub-25检验这条规则。
:::

::: exercise exr:cgt-wythoff-mex {level=3}
计算威佐夫游戏中$a, b \le 5$的位置$(a, b)$的 Grundy 值。然后证明：在完整表格的每一行中，即对固定的$a$，位置$(a, 0), (a, 1), (a, 2), \dots$中每个自然数恰好出现一次。
:::

::: exercise exr:cgt-kayles-period {level=4 source=guy1956}
设$n_0 \ge 0$和$p \ge 1$，并假设对所有满足$n_0 \le n < 2 n_0 + p + 2$的$n$都有$K(n + p) = K(n)$。证明对所有$n \ge n_0$都有$K(n + p) = K(n)$。然后用程序 examples/D11/grundy 对$n_0 = 71$和$p = 12$检验该条件，并得出凯勒斯游戏的值从 71 起以 12 为周期 [@guy1956]。
:::

::: exercise exr:cgt-hex-theorem {level=4 source=gale1979}
证明@thm:cgt-hex：在填满的 Hex 棋盘上，两名玩家中恰有一人的棋链连接两边 [@gale1979]。
:::

## 讨论

- @thm:cgt-chomp和@prop:cgt-hex-first的证明说明了必胜策略的存在，但没有给出这个策略。和朋友讨论：这样的证明对下棋的人有没有用，它告诉你关于这个游戏的什么信息。
- 用三堆硬币教朋友下尼姆游戏。先下几局，每局你都从 N-位置出发并取胜，然后请朋友从各堆的二进制形式中找出你的规律。
- 小项目：用程序 examples/D11/grundy 计算你自己设计的一个允许拆分堆的游戏的函数值，就像凯勒斯游戏那样。例如，玩一个凯勒斯变体，每步必须同时击倒两个相邻的钉子。找一个比凯勒斯游戏的周期更长的周期，并按@exr:cgt-kayles-period的方法检验。
