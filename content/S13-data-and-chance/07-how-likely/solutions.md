---
title: 答案与解法
---

::: answer chk:prb-outcomes
1. M、A、T、H 和 S。这五张卡片完全相同，所以五个结果等可能。
2. 不对。和为2的情况有36种中的1种，和为7的情况有6种。
3. 把它切成4等份。然后其中3份是白色的。
4. 6 出现在「large」中，也出现在「six」中，因此被计算了两次。列表应为 1、2、3、4、5 和 6，每个数字仅出现一次。
:::

::: answer chk:prb-ratio
1. 5 和 6 都大于 4，所以概率是 $\tfrac{2}{6} = \tfrac{1}{3}$，或 $33\tfrac{1}{3}\%$。
2. 袋子里有10个筹码。$P(\text{white}) = \tfrac{5}{10} = \tfrac{1}{2}$和$P(\text{black}) = \tfrac{1}{10}$。
3. $P(\text{blue}) = \tfrac{4}{8} = 0.5$.
4. 利奥用女生人数除以男生人数，这是一个部分对部分的比。班上共有$12 + 18 = 30$名学生，所以$P(\text{girl}) = \tfrac{12}{30} = \tfrac{2}{5}$。
:::

::: answer chk:prb-scale
1. $P(\text{blue}) = \tfrac{5}{5} = 1$，所以蓝色是必然的。$P(\text{red}) = \tfrac{0}{5} = 0$，所以红色是不可能的。
2. “6”有$\tfrac{1}{6}$，“1或2”有$\tfrac{2}{6}$，“大于1的数”有$\tfrac{5}{6}$。
3. 概率绝不小于 0，由@thm:prb-zero-one可知。她犯了错误，因此应重新计算。
4. $\tfrac{2}{5} = \tfrac{14}{35}$ 和 $\tfrac{3}{7} = \tfrac{15}{35}$。旋钮2出现红色的可能性更大。
:::

::: answer chk:prb-not
1. $P(\text{not black}) = 1 - \tfrac{2}{7} = \tfrac{5}{7}$.
2. 数对 (2, 6)、(3, 5)、(4, 4)、(5, 3) 和 (6, 2) 的和都是 8。所以 $P(\text{sum } 8) = \tfrac{5}{36}$和$P(\text{not sum } 8) = \tfrac{31}{36}$。
3. 第一个对：“1”和“2”没有共同结果，且$\tfrac{1}{6} + \tfrac{1}{6} = \tfrac{2}{6}$。第二个不对：两个事件都包含1。“奇数或小于3”这个事件包含1、2、3和5，所以它的概率是$\tfrac{4}{6}$，但$\tfrac{3}{6} + \tfrac{2}{6} = \tfrac{5}{6}$。
4. 六对 (1, 1)、(2, 2)、…、(6, 6) 都显示相同的数字，因此概率是 $\tfrac{6}{36} = \tfrac{1}{6}$。
:::

::: solution exr:prb-list
1. 结果 1、2、3、4 和 5 是等可能的，因为各部分相等。
2. 六张卡片是等可能的结果，但字母不等可能：C 出现在两张卡片上，所以它的可能性是 H 的两倍。
3. 结果是像白色、黑色、灰色、红色和蓝色这样的颜色。这些颜色并不等可能：某些颜色的汽车远比其他颜色更常见。
:::

::: solution exr:prb-die
$P(\text{a 3}) = \tfrac{1}{6}$，$P(\text{an odd number}) = \tfrac{3}{6} = \tfrac{1}{2}$，$P(\text{a number greater than 2}) = \tfrac{4}{6} = \tfrac{2}{3}$和$P(\text{a 9}) = 0$。
:::

::: solution exr:prb-bag
袋子里有10个筹码。$P(\text{red}) = \tfrac{5}{10} = \tfrac{1}{2} = 0.5 = 50\%$、$P(\text{green}) = \tfrac{3}{10} = 0.3 = 30\%$和$P(\text{yellow}) = \tfrac{2}{10} = \tfrac{1}{5} = 0.2 = 20\%$。
:::

::: solution exr:prb-cards
5的倍数是5、10、15和20，所以概率是$\tfrac{4}{20} = \tfrac{1}{5}$。质数是2、3、5、7、11、13、17和19，所以概率是$\tfrac{8}{20} = \tfrac{2}{5}$。16到20的数都大于15，所以概率是$\tfrac{5}{20} = \tfrac{1}{4}$。
:::

::: solution exr:prb-line
$P(\text{blue}) = \tfrac{4}{8} = \tfrac{1}{2}$、$P(\text{white}) = \tfrac{3}{8}$、$P(\text{black}) = \tfrac{1}{8}$、$P(\text{red}) = 0$和$P(\text{not red}) = 1$。在直线上，红色位于0，黑色位于$\tfrac{1}{8}$，白色位于$\tfrac{3}{8}$，蓝色位于$\tfrac{1}{2}$，“非红色”位于1。
:::

::: solution exr:prb-not1
1. $P(\text{not } A) = 1 - 0.35 = 0.65$.
2. $P(B) = 1 - \tfrac{3}{8} = \tfrac{5}{8}$.
3. $100\% - 70\% = 30\%$.
:::

::: solution exr:prb-shares
分母是6：$\tfrac{1}{2} = \tfrac{3}{6}$、$\tfrac{1}{3} = \tfrac{2}{6}$和$\tfrac{1}{6}$。把转盘平均分成6份：红色占3份，蓝色占2份，白色占1份。所以$P(\text{red}) = \tfrac{3}{6}$、$P(\text{blue}) = \tfrac{2}{6}$和$P(\text{white}) = \tfrac{1}{6}$，且$\tfrac{3}{6} + \tfrac{2}{6} + \tfrac{1}{6} = 1$。
:::

::: solution exr:prb-compare
用小数表示：$\tfrac{7}{20} = 0.35$、$\tfrac{9}{25} = 0.36$和$\tfrac{4}{12} \approx 0.333$。从第2个盒子获胜的可能性最大。
:::

::: solution exr:prb-word
这些字母是 P、R、O、B、A、B、I、L、I、T 和 Y。B 出现在 2 张卡片上，所以 $P(\text{B}) = \tfrac{2}{11}$。元音字母是 O、A、I 和 I，共出现在 4 张卡片上，所以 $P(\text{a vowel}) = \tfrac{4}{11}$和$P(\text{not a vowel}) = 1 - \tfrac{4}{11} = \tfrac{7}{11}$。
:::

::: solution exr:prb-sums
和为6来自(1, 5)、(2, 4)、(3, 3)、(4, 2)和(5, 1)，所以$P(\text{sum } 6) = \tfrac{5}{36}$。和为10、11、12分别来自3、2、1对，所以$P(\text{sum } 10 \text{ or more}) = \tfrac{6}{36} = \tfrac{1}{6}$。一个骰子是奇数、另一个是偶数时，和为奇数。第一个骰子是奇数时有$3 \times 3 = 9$对，是偶数时有9对，所以$P(\text{an odd sum}) = \tfrac{18}{36} = \tfrac{1}{2}$。
:::

::: solution exr:prb-difference
在表中，差值 0 出现了 6 次，1 出现了 10 次，2 出现了 8 次，3 出现了 6 次，4 出现了 4 次，5 出现了 2 次。验证：$6 + 10 + 8 + 6 + 4 + 2 = 36$。因此概率分别为 $\tfrac{6}{36}$、$\tfrac{10}{36}$、$\tfrac{8}{36}$、$\tfrac{6}{36}$、$\tfrac{4}{36}$ 和 $\tfrac{2}{36}$。最可能的差值是 1，其概率为 $\tfrac{10}{36} = \tfrac{5}{18}$。
:::

::: solution exr:prb-add-red
1. 加上2个红色筹码。这时袋子里10个筹码中有5个红色，且$\tfrac{5}{10} = \tfrac{1}{2}$。
2. 再加上$x$个红色筹码，则$P(\text{red}) = \dfrac{3 + x}{8 + x}$。我们需要$4 \times (3 + x) = 3 \times (8 + x)$，所以$12 + 4x = 24 + 3x$和$x = 12$。验证：20个筹码中有15个红色，得到$\tfrac{15}{20} = \tfrac{3}{4}$。
:::

::: solution exr:prb-missing
$P(\text{green}) = 1 - \tfrac{1}{4} - \tfrac{1}{3} = \tfrac{12}{12} - \tfrac{3}{12} - \tfrac{4}{12} = \tfrac{5}{12}$。所以10个筹码是袋子里的$\tfrac{5}{12}$，袋子里的$\tfrac{1}{12}$是2个筹码。袋子里共有24个筹码：6个红色、8个蓝色和10个绿色。
:::

::: solution exr:prb-two-coins
利奥的三个结果不等可能。用一枚红色硬币和一枚蓝色硬币，有四种结果：HH、HT、TH和TT，第一个字母是红色硬币的结果。这四种结果等可能。一个正面和一个反面出现在其中的HT和TH。所以$P(\text{two heads}) = \tfrac{1}{4}$，$P(\text{two tails}) = \tfrac{1}{4}$和$P(\text{one head and one tail}) = \tfrac{2}{4} = \tfrac{1}{2}$。
:::

::: solution exr:prb-class
$30 - 14 - 9 = 7$名学生坐车来，所以$P(\text{car}) = \tfrac{7}{30}$。$P(\text{not walk}) = 1 - \tfrac{14}{30} = \tfrac{16}{30} = \tfrac{8}{15}$。$P(\text{bus or car}) = \tfrac{9}{30} + \tfrac{7}{30} = \tfrac{16}{30} = \tfrac{8}{15}$。最后两个事件是同一个事件。
:::

::: solution exr:prb-or-not
由@prop:prb-or，得$P(A \text{ or } B) = 0.3 + 0.45 = 0.75$。“既不A也不B”就是事件“非（A或B）”，所以由@thm:prb-not可知它的概率是$1 - 0.75 = 0.25$。
:::

::: solution exr:prb-design
这些部分分别占$360^\circ$的$\tfrac{1}{2}$、$\tfrac{1}{3}$和$\tfrac{1}{6}$：红色$180^\circ$、蓝色$120^\circ$、绿色$60^\circ$。对袋子，把分数通分，分母为6：$\tfrac{3}{6}$、$\tfrac{2}{6}$和$\tfrac{1}{6}$。最小的袋子里有3个红色、2个蓝色和1个绿色筹码。
:::

::: hint exr:prb-seven
对于和为$s$，第一个骰子上的$a$决定第二个骰子上的$s - a$。求$a$的取值，使两个骰子的点数都在1到6之间。
:::

::: solution exr:prb-seven
一对$(a, b)$的和为$s$，当且仅当$b = s - a$。因此，数一数从1到6的$a$，使$s - a$也在1到6之间。

取$s$从2到7。则$a$可以是$1, 2, \ldots, s - 1$，因为这时$b = s - a$从1到$s - 1$，且$s - 1 \leq 6$。更大的$a$会使$b \leq 0$。所以共有$s - 1$对。

取$s$从7到12。我们需要$s - a \leq 6$，即$a \geq s - 6$，且$a \leq 6$。所以$a$是$s - 6, s - 5, \ldots, 6$中的一个，共有$6 - (s - 6) + 1 = 13 - s$个。对其中每一个，$b = s - a$从$s - 6$到6，所以它是一个骰子的面。

当$s \leq 7$时，$s - 1$最多是6；当$s \geq 7$时，$13 - s$最多是6。两者都等于6只在$s = 7$时。所以和为7的对数最多，它是最可能的和。
:::

::: hint exr:prb-pour
把每个分数不等式都展开。两个不等式都变成$a \times m < b \times n$。
:::

::: solution exr:prb-pour
所有的数都是计数，且$n$和$m$是正数。条件$\tfrac{a}{n} < \tfrac{b}{m}$意味着$a \times m < b \times n$，这是两边同乘$n \times m$后得到的。

新袋中有$a + b$个红计数器，共$n + m$个。不等式$\dfrac{a}{n} < \dfrac{a + b}{n + m}$表示$a \times (n + m) < (a + b) \times n$，即$a \times n + a \times m < a \times n + b \times n$。这是$a \times m < b \times n$，成立。

不等式$\dfrac{a + b}{n + m} < \dfrac{b}{m}$意味着$(a + b) \times m < b \times (n + m)$，即$a \times m + b \times m < b \times n + b \times m$。这又是$a \times m < b \times n$，成立。
:::

::: hint exr:prb-share
假设没有结果同时属于A和B，并使用@prop:prb-or和@thm:prb-zero-one。
:::

::: solution exr:prb-share
假设没有任何结果同时属于 A 和 B。那么 @prop:prb-or给出 $P(A \text{ or } B) = P(A) + P(B)$，且这个值大于 1。但“A 或 B”是一个事件，因此由 @thm:prb-zero-one可知其概率至多为 1。这不可能成立。所以有些结果同时属于 A 和 B。
:::
