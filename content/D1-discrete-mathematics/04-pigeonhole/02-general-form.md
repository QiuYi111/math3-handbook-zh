---
title: 一般形式
---

如果13个物体放入4个盒子，某个盒子至少得到2个，但我们可以说得更多。如果每个盒子至多放3个物体，那么所有盒子至多容纳12个。因此某个盒子至少放4个。该原理的一般形式使这个计数精确化。它需要一种将分数向上取整的方法。

::: definition def:pig-ceiling (向上取整)
**天花板** $\lceil x \rceil$ 是一个实数 $x$ 的最小整数 $c$ 且 $c \ge x$。
:::

::: lean def:pig-ceiling
:::

所以$\lceil 13/4 \rceil = 4$，$\lceil 3 \rceil = 3$和$\lceil -1.5 \rceil = -1$。向上取整是向下取整$\lfloor x \rfloor$的对应概念，后者是不超过$x$的最大整数，F1第5章用过它。由定义可直接得到两个事实：$\lceil x \rceil - 1 < x \le \lceil x \rceil$；并且对整数$c$，不等式$c \ge x$成立当且仅当$c \ge \lceil x \rceil$。

::: theorem thm:pigeonhole-general (抽屉原理的一般形式)
设$f \colon A \to B$为两个有限集之间的函数，其中$\lvert A \rvert = m$，$\lvert B \rvert = n \ge 1$。则存在某个$b \in B$，它至少对应$\lceil m/n \rceil$个元素$a$，满足$f(a) = b$。换句话说：如果$m$个物体放入$n$个盒子，那么至少有一个盒子收到$\lceil m/n \rceil$个物体。
:::

::: proof
如同证明@thm:pigeonhole时一样，纤维$A_b$满足$m = \sum_{b \in B} \lvert A_b \rvert$。假设每个纤维都有$\lvert A_b \rvert \le \lceil m/n \rceil - 1$。由于$\lceil m/n \rceil - 1 < m/n$，每个$\lvert A_b \rvert < m/n$，于是$n$个纤维的和小于$n \cdot m/n = m$。这与$m = \sum_b \lvert A_b \rvert$矛盾。因此，某个纤维有$\lvert A_b \rvert \ge \lceil m/n \rceil$。
:::

::: lean thm:pigeonhole-general
:::

由此证明的是**广义鸽巢原理**。对$m = n + 1$，它给出$\lceil (n+1)/n \rceil = 2$，即@thm:pigeonhole。上界是紧的：取$m = qn + r$及$0 \le r < n$，将$q + 1$个物体放入$r$个盒子，其余$n - r$个盒子各放$q$个物体。此时没有盒子装有超过$\lceil m/n \rceil$个物体，因为当$r > 0$时$\lceil m/n \rceil$为$q + 1$，当$r = 0$时$q$满足相应条件。

证明只用了一个想法，即平均值。$n$个数$\lvert A_b \rvert$的平均值是$m/n$，其中至少有一个数不小于平均值。这一点对实数同样成立。

::: proposition prop:pig-average (某个数至少等于平均值)
设$x_1, \dots, x_n$为实数，其平均值为$\mu = (x_1 + \dots + x_n)/n$。则对某个$i$，有$x_i \ge \mu$；且对某个$j$，有$x_j \le \mu$。
:::

::: proof
若对所有$i$都有$x_i < \mu$，则$x_1 + \dots + x_n < n\mu = x_1 + \dots + x_n$，这是不可能的。第二个命题同理可得。
:::

::: lean prop:pig-average
:::

对于整数，一般原理是@prop:pig-average：某个纤维至少有$m/n$个元素；又因它是整数，所以至少有$\lceil m/n \rceil$个。

::: example ex:pig-months (按月份统计生日)
在100人中，某个月份至少有$\lceil 100/12 \rceil = 9$人的生日。由于$100 = 8 \cdot 12 + 4$，这个界限是紧的：往4个月份的每个里放9个生日，往其余8个月份的每个里放8个生日。
:::

::: example ex:pig-circle (圆周上的数字)
将数字$1, 2, \dots, 10$按任意顺序排成一个圆圈。那么圆圈上必有三个相邻的数，其和至少为17。共有10个相邻三元组，每个位置作为一个起始点，每个数恰好出现在3个三元组中。因此，这10个三元组的和加起来是$3(1 + 2 + \dots + 10) = 165$，它们的平均值是$16.5$。由@prop:pig-average可知，某个三元组的和至少为$16.5$；又因和是整数，所以至少为17。
:::

在@ex:pig-circle中，物体根本没有被放进盒子。证明像第1章的双重计数那样用两种方式计算总和，然后取平均值。鸽巢原理的许多应用都是这种形式。

::: check chk:pig-general
1. 计算$\lceil 7/3 \rceil$、$\lceil 12/4 \rceil$、$\lceil 0.01 \rceil$和$\lceil -2.7 \rceil$。
2. 一所学校有400名学生。证明至少2名学生的生日在同一天，并且今年至少58名学生的生日落在同一个星期几。
3. 从一副52张牌的牌堆中（4种花色，每种13张牌）至少抽出多少张牌，才能保证有5张同花色的牌？
:::
