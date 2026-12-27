---
title: 练习
---

::: exercise exr:rvr-diff {level=1}
掷两个骰子，$D$是较大数减去较小数，$D = 0$表示点数相同。制作$D$的分布表，并求$E(D)$。
:::

::: exercise exr:rvr-missing {level=1}
随机变量$X$取值为 0、1、2 和 3，对应的概率分别为 0.1、0.3、$p$和 0.2。求$p$、$P(X \ge 2)$、$E(X)$、$\operatorname{Var}(X)$以及$X$的标准差。
:::

::: exercise exr:rvr-spinner {level=1}
一个转盘分成三个部分。它以概率$\frac{1}{2}$停在第一部分，得到1；以概率$\frac{1}{3}$停在第二部分，得到3；以概率$\frac{1}{6}$停在第三部分，得到12。求期望收益。玩一次要花4。求玩家每局的期望净得。
:::

::: exercise exr:rvr-scale {level=1}
设随机变量$X$满足$E(X) = 4$，$\operatorname{Var}(X) = 9$。求$E(3X - 2)$、$\operatorname{Var}(3X - 2)$、$3X - 2$的标准差以及$E(X^2)$。
:::

::: exercise exr:rvr-four-faces {level=1}
一个四面骰子显示数字 1、2、3 或 4，每个数字出现的概率为 $\frac{1}{4}$。求该骰子显示的数字的期望值、方差和标准差。
:::

::: exercise exr:rvr-red {level=1}
一个袋子中有3个红球和2个蓝球。不放回地抽取两个球，$X$是抽出的红球数量。制作$X$的分布表，并求$E(X)$。然后使用两个指示变量再次求$E(X)$。
:::

::: exercise exr:rvr-max-var {level=2}
求两个骰子中较大数$M$的方差和标准差。利用@ex:rvr-max和@ex:rvr-max-mean。
:::

::: exercise exr:rvr-insurance {level=2}
一家公司以50的价格卖出一份保险。公司以概率0.02向投保人赔付2000，否则不赔。求公司从一份保险中所得利润的平均值和标准差。公司卖出1000份这样的保险，各份的赔付相互独立。求总利润的平均值和标准差。
:::

::: exercise exr:rvr-same-mean {level=2}
游戏A以概率$\frac{1}{2}$支付10。游戏B以概率$\frac{1}{20}$支付100。否则，两个游戏均支付0。证明这两个游戏的期望收益相同，并比较它们的标准差。
:::

::: exercise exr:rvr-heads-pairs {level=2}
一枚硬币抛掷10次。求出现“正面后接正面”的位置的期望数量。例如，HHHTH中有两个这样的位置。
:::

::: exercise exr:rvr-birthday {level=2}
一个班有23名学生，每名学生的生日等可能地是365天中的任意一天，且与其他人相互独立。求生日相同的学生对数的期望值。把结果与@thm:eql-birthday比较。
:::

::: exercise exr:rvr-bridge {level=2}
从一副52张的牌中发13张牌。求这手牌中A的期望张数、红桃的期望张数，以及花牌（J、Q、K）的期望张数。
:::

::: exercise exr:rvr-boxes {level=2}
把五个球扔进五个盒子，每个球等可能地落入任意一个盒子，且与其他球相互独立。求空盒子的期望个数。
:::

::: exercise exr:rvr-own-var {level=3}
在@ex:rvr-own-cards中，证明对每个$n \ge 2$都有$\operatorname{Var}(X) = 1$。用数44、45、20、10、0和1检查$n = 5$的答案。
:::

::: exercise exr:rvr-best-guess {level=3}
设$X$为随机变量，$c$为一个数。证明
$$ E\big((X - c)^2\big) = \operatorname{Var}(X) + \big(E(X) - c\big)^2. $$
哪个数$c$能使$X$到$c$的均方距离最小？
:::

::: exercise exr:rvr-two-indicators {level=3}
设事件$A$和$B$满足$P(A) = p$，$P(B) = q$。证明
$$ \operatorname{Var}(I_A + I_B) = p(1 - p) + q(1 - q) + 2\big(P(A \cap B) - pq\big). $$
检验一枚硬币的规则，其中$A$表示“正面”事件，$B$表示“反面”事件。
:::

::: exercise exr:rvr-records {level=4}
把数$1, 2, \dots, n$随机排成一行。一个数如果比它前面的所有数都大，就叫做记录。第一个数总是记录。证明期望的记录个数为$1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n}$。用6种排列检验$n = 3$的规则。
:::

::: exercise exr:rvr-chebyshev {level=4}
（a）设随机变量$X$不取负值，设$a > 0$。证明$P(X \ge a) \le \frac{E(X)}{a}$。

（b）设$X$的标准差为$\sigma > 0$，设$k > 0$。利用（a）中的随机变量$\big(X - E(X)\big)^2$来证明
$$ P\big(|X - E(X)| \ge k\sigma\big) \le \frac{1}{k^2}. $$

（c）对于两颗骰子点数之和$S$，在$k = 2$时比较（b）两边的值。
:::

## 讨论

1. 为什么“随机变量”这个名字很奇怪？想一个更好的名字，并说明理由。
2. 每个班的学生人数都一样时，拿到自己卡片的学生的期望人数是1。恰好有一名学生拿到自己卡片的概率小于$\frac{1}{2}$。这两个说法怎么会同时成立？
3. 两个投资的预期收益相同，但其中一个的标准差大得多。如果你明年就需要这笔钱，你会选择哪一个？如果你40年后才需要这笔钱，你会选择哪一个？
4. 项目：把编号从1到10的10张卡片洗匀，排成一行，数一数有几张卡片在自己的位置上。这样做50次，或者在班里分工合作。求你这50次统计结果的平均值和标准差，并与@ex:rvr-own-cards和@exr:rvr-own-var中1和1这两个值比较。
