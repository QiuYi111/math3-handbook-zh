---
title: 答案与解法
---

::: answer chk:tre-table
1. 这些结果是 HH、HT、TH 和 TT。一个正面和一个反面是 HT 或 TH，所以概率是$\tfrac{2}{4} = \tfrac{1}{2}$。
2. 是 T5 和 T6 两个格子，所以概率是$\tfrac{2}{12} = \tfrac{1}{6}$。
3. 是数对 (4, 6)、(5, 5) 和 (6, 4)，所以概率是$\tfrac{3}{36} = \tfrac{1}{12}$。由@prop:tre-mirror可知，和$14 - 10 = 4$的概率相同。
4. 表格有 9 个格子，其中 3 个格子 (1, 1)、(2, 2) 和 (3, 3) 的两个数相同。概率是$\tfrac{3}{9} = \tfrac{1}{3}$。
:::

::: answer chk:tre-tree
1. 路径是 GG、GB、BG 和 BB。一个女孩一个男孩是 GB 或 BG，所以概率是$\tfrac{1}{2}$。
2. 4 条初始分支，每条之后再分 3 条分支：共 12 条路径。
3. 兰兰排第一的有 3 条路径，排第二的有 3 条路径，所以概率是$\tfrac{6}{12} = \tfrac{1}{2}$。
4. 把棋子记为 R、$\text{W}_1$、$\text{W}_2$和$\text{W}_3$。有放回时共有 16 条路径，其中 9 条有两个白棋子：$\tfrac{9}{16}$。无放回时共有 12 条路径，其中$3 \times 2 = 6$条有两个白棋子：$\tfrac{6}{12} = \tfrac{1}{2}$。
:::

::: answer chk:tre-product
1. 有$4 \times 3 = 12$种选择。
2. $\tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$.
3. $0.3 \times 0.3 = 0.09$.
4. $\tfrac{2}{5} \times \tfrac{2}{5} = \tfrac{4}{25}$.
:::

::: answer chk:tre-three
1. 共有$2 \times 6 \times 4 = 48$种结果。
2. 至多一个正面是 0 个或 1 个正面：$\tfrac{1}{8} + \tfrac{3}{8} = \tfrac{1}{2}$。
3. 三个孩子的情况共有 8 条路径，其中一条是 GGG，所以概率是$\tfrac{1}{8}$。
4. 大约是$\tfrac{3}{8} \times 800 = 300$次投掷。
:::

::: solution exr:tre-two-coins
这些结果是 HH、HT、TH 和 TT。$P(\text{two heads}) = \tfrac{1}{4}$。至少有一个反面就是“不是两个正面”，所以概率是$1 - \tfrac{1}{4} = \tfrac{3}{4}$。
:::

::: solution exr:tre-coin-spinner
表格有 2 行 4 列，共 8 个格子：H1 到 H4 和 T1 到 T4。$P(\text{T3}) = \tfrac{1}{8}$。一个正面和一个偶数是 H2 或 H4，所以概率是$\tfrac{2}{8} = \tfrac{1}{4}$。
:::

::: solution exr:tre-dice-same
6 个数对从 (1, 1) 到 (6, 6) 的两个数相同，所以概率是$\tfrac{6}{36} = \tfrac{1}{6}$。和为 10 的是 (4, 6)、(5, 5) 和 (6, 4)，所以概率是$\tfrac{3}{36} = \tfrac{1}{12}$。
:::

::: solution exr:tre-children
树上的路径是 GG、GB、BG 和 BB。$P(\text{two boys}) = \tfrac{1}{4}$，并且$P(\text{at least one girl}) = 1 - \tfrac{1}{4} = \tfrac{3}{4}$。
:::

::: solution exr:tre-lunch
由@prop:tre-three可知，兰兰吃了$3 \times 4 \times 2 = 24$种午餐。
:::

::: solution exr:tre-pin-code
三位数的号码有$10 \times 10 \times 10 = 1000$个，四位数的号码有$10 \times 10 \times 10 \times 10 = 10{,}000$个。一次猜中并打开锁的概率是$\tfrac{1}{10000}$。
:::

::: solution exr:tre-head-six
$P(\text{head, then 6}) = \tfrac{1}{2} \times \tfrac{1}{6} = \tfrac{1}{12}$. $P(\text{tail, then not 6}) = \tfrac{1}{2} \times \tfrac{5}{6} = \tfrac{5}{12}$.
:::

::: solution exr:tre-mirror
和为 4 的是 (1, 3)、(2, 2) 和 (3, 1)。翻转后变成 (6, 4)、(5, 5) 和 (4, 6)。这些是和为$14 - 4 = 10$的三个数对。
:::

::: solution exr:tre-spinner-sum
表格的第一行是和 2、3、4、5；第二行是 3、4、5、6；第三行是 4、5、6、7。在 12 个格子中，2 和 7 各出现一次，3 和 6 各出现两次，4 和 5 各出现三次。最可能的和是 4 和 5，每个的概率都是$\tfrac{3}{12} = \tfrac{1}{4}$。
:::

::: solution exr:tre-bag-without
由@thm:tre-product可知，共有$5 \times 4 = 20$种结果。两红：$3 \times 2 = 6$种结果，所以概率是$\tfrac{6}{20} = \tfrac{3}{10}$。两蓝：$2 \times 1 = 2$种结果，所以概率是$\tfrac{2}{20} = \tfrac{1}{10}$。一红一蓝：$1 - \tfrac{6}{20} - \tfrac{2}{20} = \tfrac{12}{20} = \tfrac{3}{5}$。
:::

::: solution exr:tre-bag-with
共有$5 \times 5 = 25$种结果。两红：$\tfrac{9}{25}$。两蓝：$\tfrac{4}{25}$。一红一蓝：$1 - \tfrac{13}{25} = \tfrac{12}{25}$。有放回时，两红（$\tfrac{9}{25} = 0.36 > 0.3$）和两蓝（$0.16 > 0.1$）更可能，一红一蓝（$0.48 < 0.6$）的可能性较小。
:::

::: solution exr:tre-three-children
8 条路径的可能性相等。恰好两个女孩：GGB、GBG 和 BGG，所以概率是$\tfrac{3}{8}$。至少一个男孩就是“不是三个女孩”，所以概率是$1 - \tfrac{1}{8} = \tfrac{7}{8}$。
:::

::: solution exr:tre-dice-max
两个骰子都显示 1 到 5 时，较大的数至多为 5，共$5 \times 5 = 25$个数对。所以较大的数是 6 的有$36 - 25 = 11$个数对，概率是$\tfrac{11}{36}$。两个骰子都显示 1 到 3 时，较大的数是 1、2 或 3，共$3 \times 3 = 9$个数对，所以概率是$\tfrac{9}{36} = \tfrac{1}{4}$。
:::

::: solution exr:tre-two-of-three
恰好进两个球的情况是 GGM、GMG 或 MGG。在 1,000 个三位数块中，每种情况都来自其中$7 \times 7 \times 3 = 147$个。所以概率是$\tfrac{3 \times 147}{1000} = 0.441$。
:::

::: solution exr:tre-check-dice
如果骰子公平，应大约掷出$\tfrac{6}{36} \times 180 = 30$次和为 7、掷出$\tfrac{1}{36} \times 180 = 5$次和为 12。33 次和为 7 与 30 很接近。但 15 次和为 12 是预测值的 3 倍，相对频率约为 0.083，而预测约为 0.028。这一检验让人有理由怀疑骰子不公平，小金应该再多掷几次来检验。
:::

::: solution exr:tre-plates
这种车牌共有$26 \times 26 \times 10 \times 10 \times 10 = 676 \times 1000 = 676{,}000$个。
:::

::: solution exr:tre-at-least-six
两次投掷都不是 6 的情况有$5 \times 5 = 25$种（共 36 种）。所以概率是$P(\text{at least one 6}) = 1 - \tfrac{25}{36} = \tfrac{11}{36}$。在表格中，第二次是 6 的那一列有 6 个格子，第一次是 6 的那一行也有 6 个格子。Leo 数了$6 + 6 = 12$个格子，但格子 (6, 6) 两边都算了，所以只有 11 个。
:::

::: hint exr:tre-four-rolls
先数四次投掷都没有出现 6 的结果数，再用对立事件。
:::

::: solution exr:tre-four-rolls
由四阶段的乘法法则可知，四个骰子共有$6 \times 6 \times 6 \times 6 = 1296$种等可能的结果。其中没有 6 的有$5 \times 5 \times 5 \times 5 = 625$种。所以$P(\text{at least one 6}) = \tfrac{1296 - 625}{1296} = \tfrac{671}{1296}$。1296 的一半是 648，而$671 > 648$，所以概率大于$\tfrac{1}{2}$。
:::

::: hint exr:tre-n-coins
每次增加一枚硬币，每一步都用@thm:tre-product。
:::

::: solution exr:tre-n-coins
1. 一枚硬币有 2 种结果。当$k$枚硬币有$2^k$种结果时，每增加一枚硬币，结果数就乘以 2，因此由@thm:tre-product和$k + 1$枚硬币共有$2^k \times 2 = 2^{k + 1}$种结果。一步步推下去，$n$枚硬币有$2^n$种结果。这些结果等可能，只有一种没有正面，所以概率是$P(\text{no head}) = \tfrac{1}{2^n}$。
2. $P(\text{at least one head}) = 1 - \tfrac{1}{2^n}$。它大于 0.99 当且仅当$\tfrac{1}{2^n} < \tfrac{1}{100}$，也就是$2^n > 100$。因为$2^6 = 64$而$2^7 = 128$，所以最小的$n$是 7。
:::

::: hint exr:tre-without-less
用乘法法则求出两个概率。再通过交叉相乘来比较$\tfrac{r - 1}{n - 1}$和$\tfrac{r}{n}$。
:::

::: solution exr:tre-without-less
有放回时共有$n \times n$个数对，其中$r \times r$个是两个红子，所以概率是$\tfrac{r}{n} \times \tfrac{r}{n}$。无放回时共有$n \times (n - 1)$个数对，其中$r \times (r - 1)$个是两个红子，所以概率是$\tfrac{r}{n} \times \tfrac{r - 1}{n - 1}$。

两者都有正因式$\tfrac{r}{n}$，所以只需比较$\tfrac{r - 1}{n - 1}$和$\tfrac{r}{n}$。两边都乘以正数$n \times (n - 1)$。左边得到$n \times (r - 1) = n \times r - n$，右边得到$r \times (n - 1) = n \times r - r$。因为$r < n$，所以有$n \times r - n < n \times r - r$。因此$\tfrac{r - 1}{n - 1} < \tfrac{r}{n}$，无放回时两个红子更不容易出现。
:::
