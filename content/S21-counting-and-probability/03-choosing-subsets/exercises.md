---
title: 练习
---

::: exercise exr:cmb-compute {level=1}
计算 $\binom{7}{3}$、$\binom{9}{0}$、$\binom{11}{9}$ 和 $\binom{20}{1}$。
:::

::: exercise exr:cmb-books {level=1}
先用@sec:cmb-order中的检验，再计数。(a) 从 9 本书中选 3 本假期读，有多少种选法？(b) 从 9 本书中取 3 本排成一排放在书架上，有多少种放法？
:::

::: exercise exr:cmb-choir {level=1}
一个 12 人的合唱团派 5 人参加音乐节。有多少种选派方法？
:::

::: exercise exr:cmb-handshakes {level=1}
在一个 20 人的聚会上，每人和其他每人各握手一次。共有多少次握手？
:::

::: exercise exr:cmb-bits {level=1}
由 8 个数字 0 或 1 组成的串中，恰好有三个数字 1 的有多少个？
:::

::: exercise exr:cmb-toppings {level=1}
一家披萨店有 8 种配料。恰好有 3 种不同配料的披萨有多少个？至多有 3 种不同配料的披萨有多少个？
:::

::: exercise exr:cmb-committee {level=2}
一个俱乐部有 8 名女性和 6 名男性。选 5 人组成委员会，其中有 3 名女性和 2 名男性的委员会有多少个？至少有 4 名女性的委员会有多少个？
:::

::: exercise exr:cmb-two-pairs {level=2}
一手 5 张牌中，如果有两张牌点数相同，另有两张牌点数相同，还有一张牌的点数与它们都不同，就称这手牌为“两对”。有多少手牌是“两对”？
:::

::: exercise exr:cmb-points {level=2}
平面上有 12 个点，其中任意三点都不共线。经过其中两个点的直线有多少条？以这些点为顶点的三角形有多少个？
:::

::: exercise exr:cmb-diagonals {level=2}
证明一个有 $n$ 条边的多边形有 $\frac{n (n - 3)}{2}$ 条对角线。哪个多边形有 35 条对角线？
:::

::: exercise exr:cmb-pairs {level=2}
6个人两两配成3对，有多少种配法？每一对没有名字，也没有编号。
:::

::: exercise exr:cmb-sweets {level=2}
12块相同的糖果分给4个孩子，每个孩子至少得到2块糖果，有多少种分法？
:::

::: exercise exr:cmb-gaps {level=3}
可以从$\{1, 2, \dots, 10\}$中选出多少个含3个元素的子集，使其中没有两个相邻的数，例如 4 和 5？
:::

::: exercise exr:cmb-boys-girls {level=3}
一个班有$m$个女生和$n$个男生。用两种方法数同学的两人组，并证明$\binom{m + n}{2} = \binom{m}{2} + \binom{n}{2} + mn$。
:::

::: exercise exr:cmb-dice {level=3}
三个相同颜色的骰子一起投掷，我们只看到每个数字出现的次数。有多少种不同的结果？
:::

::: exercise exr:cmb-weighted-sum {level=4}
证明：
$$ 1 \cdot \binom{n}{1} + 2 \cdot \binom{n}{2} + \dots + n \cdot \binom{n}{n} = n \cdot 2^{n - 1} $$
对每个非负整数$n \ge 1$都成立。用两种方法数带主席且人数任意的委员会。
:::

## 讨论

1. 公式$\frac{n!}{k! \, (n - k)!}$是一个分数。为什么$\binom{n}{k}$总是整数？请给出两个理由。
2. 在日常生活里找出三样被称为“组合”或“选择”的事物。对它们各自应用@sec:cmb-order的检验。
3. 项目。查一查你所在国家或邻国的彩票规则。数一数带不同标记的彩票有多少张。如果一个人每周买一张彩票，平均要多少年才能中一等奖？
