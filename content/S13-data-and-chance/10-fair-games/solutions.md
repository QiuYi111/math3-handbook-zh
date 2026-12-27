---
title: 答案与解法
---

::: answer chk:fair-game
1. 每位玩家获胜的概率为$\tfrac{3}{6} = \tfrac{1}{2}$，因此这个游戏是公平的。
2. 兰兰以$\tfrac{2}{6}$获胜，本以$\tfrac{1}{6}$获胜，所以游戏不公平。
3. “正面更多”是指出现2个或3个正面：$\tfrac{3}{8} + \tfrac{1}{8} = \tfrac{1}{2}$。出现“反面更多”的概率也是$\tfrac{1}{2}$，因此游戏是公平的。
4. 共有6个数对，从(1, 1)到(6, 6)，所以兰兰获胜的概率是$\tfrac{6}{36} = \tfrac{1}{6}$。本获胜的概率是$\tfrac{5}{6}$，因此游戏不公平。
:::

::: answer chk:fair-expected
1. $\tfrac{1}{5} \times 10 + \tfrac{4}{5} \times 0 = 2$.
2. $\tfrac{1}{2} \times 4 + \tfrac{1}{2} \times 1 = 2.5$.
3. $\tfrac{1}{3} \times 3 + \tfrac{1}{3} \times 6 + \tfrac{1}{3} \times 0 = 3$.
4. 每局平均赢$120 \div 50 = 2.4$分，所以期望值约为2.4。
:::

::: answer chk:fair-price
1. $\tfrac{1}{4} \times 10 = 2.5$.
2. 公平价格是3.5，高于售价2。玩家每局大约赢$3.5 - 2 = 1.5$。
3. $q : p = \tfrac{1}{3} : \tfrac{2}{3}$，相当于$1 : 2$，所以Leo应得2分。
4. 玩家们每局大约输$3 - 2 = 1$，所以这个班大约留下$400 \times 1 = 400$。
:::

::: answer chk:fair-memory
1. $\tfrac{1}{6}$。骰子没有记忆。
2. 两者的概率都是$\tfrac{1}{16}$。
3. TT、H、TTT 和 HH。这个列表有3次变化。
4. 有20对相邻的项，所以大约有$20 \div 2 = 10$次变化。
:::

::: solution exr:fair-die-high
兰兰获胜的概率是$\tfrac{2}{6} = \tfrac{1}{3}$，本获胜的概率是$\tfrac{4}{6} = \tfrac{2}{3}$，所以游戏不公平。如果兰兰掷出4、5或6就获胜，那么每位玩家的获胜概率都是$\tfrac{1}{2}$，由@prop:fair-half，游戏是公平的。
:::

::: solution exr:fair-two-heads
HH、HT、TH 和 TT 是等可能的。出现 HH 时兰兰获胜，出现 TT 时本获胜，两人的获胜概率都是$\tfrac{1}{4}$。所以游戏是公平的，尽管有一半的局是平局。
:::

::: solution exr:fair-coin-win
$E = \tfrac{1}{2} \times 5 + \tfrac{1}{2} \times 1 = 3$.
:::

::: solution exr:fair-spinner-win
$E = \tfrac{1}{2} \times 0 + \tfrac{1}{4} \times 4 + \tfrac{1}{4} \times 8 = 0 + 1 + 2 = 3$.
:::

::: solution exr:fair-mean-games
赢得的分数总和是$10 \times 6 + 12 \times 2 + 18 \times 0 = 84$，所以每局的平均得分是$84 \div 40 = 2.1$。由@prop:fair-mean，它也等于$\tfrac{10}{40} \times 6 + \tfrac{12}{40} \times 2 + \tfrac{18}{40} \times 0 = 1.5 + 0.6 = 2.1$。
:::

::: solution exr:fair-price-die
公平价格是$E = 3.5$，售价4高于它。所以游戏不公平。长期来看，摊位每局大约赚$4 - 3.5 = 0.5$。
:::

::: solution exr:fair-next-toss
由@prop:fair-memory，概率是$\tfrac{1}{2}$。硬币不会记得8次反面。
:::

::: solution exr:fair-sum-seven
和为7的有6个数对，所以兰兰获胜的概率是$\tfrac{6}{36}$。和为2、3和12的共有$1 + 2 + 1 = 4$个数对，所以本获胜的概率是$\tfrac{4}{36}$。游戏不公平。和为11的有2个数对，即(5, 6)和(6, 5)。若兰兰赌2、3和12，本赌11，那么本有6个数对，游戏就是公平的。
:::

::: solution exr:fair-six-low
没有6的数对有$5 \times 5 = 25$个，所以至少有一个6的数对有$36 - 25 = 11$个，且$p = \tfrac{11}{36}$。两个骰子都不大于3的数对有$3 \times 3 = 9$个，所以$q = \tfrac{9}{36}$。游戏不公平。比例$q : p$为$9 : 11$，所以兰兰赢时得9分，本赢时得11分。这样双方的期望值都是$\tfrac{11 \times 9}{36} = \tfrac{9 \times 11}{36} = \tfrac{99}{36}$。
:::

::: solution exr:fair-three-coins
8种结果中，HHH 和 TTT 三个面相同，所以兰兰获胜的概率是$\tfrac{2}{8}$。HHT、HTH 和 THH 恰好有两个正面，所以本获胜的概率是$\tfrac{3}{8}$。比例$q : p$为$3 : 2$，因此兰兰得3分，本得2分，双方的期望值都是$\tfrac{2}{8} \times 3 = \tfrac{3}{8} \times 2 = \tfrac{6}{8}$。
:::

::: solution exr:fair-raffle-two
$E = \tfrac{1}{200} \times 100 + \tfrac{10}{200} \times 5 = 0.5 + 0.25 = 0.75$，所以公平价格是0.75。200张票共收入$200 \times 1.5 = 300$，奖品共花$100 + 50 = 150$，抽奖活动留下150。
:::

::: solution exr:fair-find-win
游戏公平的条件是$E = 3$，即$\tfrac{1}{4} \times (8 + x) = 3$。所以$8 + x = 12$，$x = 4$。
:::

::: solution exr:fair-same-points
兰兰获胜的概率是$p = \tfrac{1}{6}$，本获胜的概率是$q = \tfrac{5}{6}$。比例$q : p$为$5 : 1$，所以本得1分时，兰兰应得5分。双方的期望值都是$\tfrac{1}{6} \times 5 = \tfrac{5}{6} \times 1 = \tfrac{5}{6}$。
:::

::: solution exr:fair-digits
$E = \tfrac{2}{10} \times 3 + \tfrac{3}{10} \times 1 + \tfrac{5}{10} \times 0 = 0.6 + 0.3 = 0.9$。在20个数字中，0或1出现了4次，2、3或4出现了7次。赢得的总分是$4 \times 3 + 7 \times 1 = 19$，所以每局的平均得分是$19 \div 20 = 0.95$，接近0.9。
:::

::: solution exr:fair-streak-list
连续段是 HH、TTT、H、T、HHHH 和 T，长度分别为2、3、1、1、4和1。这个列表有5次变化和6个连续段，且$6 = 5 + 1$。
:::

::: solution exr:fair-hot-coin
由@prop:fair-memory可知，一枚均匀硬币在连续出现五次正面后，下一次出现正面的概率为$\tfrac{1}{2}$，与出现任何其他结果序列后的概率相同。硬币没有记忆，因此不会变“热”。硬币本身是否均匀是另一个问题。梅可以多次抛掷它，并把正面的相对频率与$\tfrac{1}{2}$进行比较。
:::

::: solution exr:fair-bag-game
把计数器命名为$\text{R}_1$、$\text{R}_2$和B。不放回地抽取时共有$3 \times 2 = 6$条路径，其中两种情况下两个计数器都是红色，即$\text{R}_1\text{R}_2$和$\text{R}_2\text{R}_1$。不可能出现两个蓝色计数器。因此，梅获胜的情况是$\tfrac{2}{6} = \tfrac{1}{3}$，科奥获胜的情况是$\tfrac{2}{3}$，游戏不公平。比例$q : p$是$2 : 1$，所以梅每赢一次得2分，科奥每赢一次得1分。
:::

::: hint exr:fair-spinner-n
将和$1 + 2 + \ldots + n$写两遍，一遍正序，一遍倒序，然后把两行逐项相加。
:::

::: solution exr:fair-spinner-n
每个数的概率都是$\tfrac{1}{n}$，所以$E = \tfrac{1}{n} \times (1 + 2 + \ldots + n)$。设$S = 1 + 2 + \ldots + n$。将$S$正着写一遍，再倒着写一遍：
$$S = 1 + 2 + \ldots + n, \qquad S = n + (n - 1) + \ldots + 1.$$
同一位置上的项相加得$n + 1$，共有$n$个位置。所以$2 \times S = n \times (n + 1)$，且$S = \tfrac{n \times (n + 1)}{2}$。于是$E = \tfrac{1}{n} \times \tfrac{n \times (n + 1)}{2} = \tfrac{n + 1}{2}$。对于骰子，$n = 6$和$E = 3.5$，如@ex:fair-die所示。
:::

::: hint exr:fair-shift
使用期望值的定义，以及$p_1 + p_2 + \ldots + p_k = 1$这一事实。
:::

::: solution exr:fair-shift
1. 新的获胜得分是$w_1 + d, \ldots, w_k + d$，概率不变。所以新的期望值是$p_1 \times (w_1 + d) + \ldots + p_k \times (w_k + d)$。它等于$p_1 \times w_1 + \ldots + p_k \times w_k$加$(p_1 + \ldots + p_k) \times d$，即$E + 1 \times d = E + d$。
2. 新的期望值是$p_1 \times (k \times w_1) + \ldots + p_k \times (k \times w_k) = k \times (p_1 \times w_1 + \ldots + p_k \times w_k) = k \times E$。
:::

::: hint exr:fair-streak-count
从左到右读这个列表。每一段连续相同的结果从哪里开始？
:::

::: solution exr:fair-streak-count
每段连续相同的结果要么从列表的第一个结果开始，要么从一个与前一个结果不同的结果开始，也就是从一次变化开始。第一段从列表的第一个结果开始。每一次变化恰好开始一个新段，其余每一段都恰好从一次变化开始。所以列表开头算一段，每次变化再算一段：一共$c + 1$段。
:::
