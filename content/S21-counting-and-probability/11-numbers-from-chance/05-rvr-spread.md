---
title: 与平均值相差多远
---

在游乐会上，三个游戏每局的花费都一样。游戏A总是支付2。游戏B支付0或4，概率都是$\frac{1}{2}$。游戏C以概率$\frac{1}{10}$支付20，否则支付0。每个游戏的期望收益都是2。但它们并不相同。游戏A在玩之前就知道能赢多少。游戏C十次有九次什么都赢不到，偶尔才赢一大笔。期望值看不出这种差别。我们还需要一个数，来衡量各数值偏离平均值有多远。@fig:rvr-spread展示了这三个游戏。

::: figure fig:rvr-spread {fig=s21-rvr-spread width=0.95}
游戏A、B、C中赢得的钱的分布。虚线标出每个游戏的期望收益2。标准差分别为0、2和6。
:::

## 方差与标准差

一个数值到平均值的距离是$X - E(X)$。它的平均值是$E(X) - E(X) = 0$，由@prop:rvr-linear可知，因为正距离和负距离相互抵消。所以我们先把距离平方。

::: definition def:rvr-variance (方差与标准差) {lean="none: the school form of ProbabilityTheory.variance for a random variable with finitely many values"}
设$X$为随机变量，它的期望值为$E(X)$。$X$的**方差**是它与$E(X)$之差的平方的平均值：
$$ \operatorname{Var}(X) = E\Big(\big(X - E(X)\big)^2\Big). $$
$X$的**标准差**是$\sigma = \sqrt{\operatorname{Var}(X)}$。
:::

方差至少为0，因为它是平方数的平均值。只有当$X$以概率1等于$E(X)$时，方差才为0。标准差与$X$有相同的单位：如果$X$是以米为单位的长度，那么$\operatorname{Var}(X)$的单位是平方米，$\sigma$的单位是米。粗略地说，$\sigma$是$X$到它的平均值的一个典型的距离。

::: example ex:rvr-three-games (三个游戏)
在游戏A中，赢得的钱总是2，所以$\operatorname{Var}(A) = 0$，$\sigma = 0$。在游戏B中，与2的距离是$-2$或2，它的平方总是4，所以$\operatorname{Var}(B) = 4$，$\sigma = 2$。在游戏C中，与2之差的平方以概率$\frac{9}{10}$为$(0 - 2)^2 = 4$，以概率$\frac{1}{10}$为$(20 - 2)^2 = 324$。所以
$$ \operatorname{Var}(C) = 4 \cdot \frac{9}{10} + 324 \cdot \frac{1}{10} = 3.6 + 32.4 = 36, $$
以及$\sigma = 6$。
:::

## 一种更短的方法

::: theorem thm:rvr-shortcut (用平方来求方差)
对每个随机变量$X$，
$$ \operatorname{Var}(X) = E(X^2) - E(X)^2. $$
:::

::: proof
令$m = E(X)$为一个数。那么$(X - m)^2 = X^2 - 2mX + m^2$。由期望的线性性质和@prop:rvr-linear，
$$ \operatorname{Var}(X) = E(X^2) - 2m E(X) + m^2 = E(X^2) - 2m^2 + m^2 = E(X^2) - m^2. $$
:::

::: example ex:rvr-die-var (一颗骰子)
对于一颗骰子，由@pit:rvr-square得$E(X) = \frac{7}{2}$，$E(X^2) = \frac{91}{6}$。所以
$$ \operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{182 - 147}{12} = \frac{35}{12} \approx 2.92, $$
以及$\sigma \approx 1.71$。
:::

对于指示变量$I_A$，若$P(A) = p$，我们有$I_A^2 = I_A$，因为$0^2 = 0$和$1^2 = 1$。所以$E(I_A^2) = p$，并且
$$ \operatorname{Var}(I_A) = p - p^2 = p(1 - p). $$
当$p = \frac{1}{2}$时它最大，为$\frac{1}{4}$；当$p = 0$和$p = 1$时它为0，这时完全没有机会。

::: proposition prop:rvr-var-linear (单位的改变)
对于每个随机变量$X$以及所有数$a$和$b$，$\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$，$aX + b$的标准差是$X$的标准差的$|a|$倍。
:::

::: proof
由@prop:rvr-linear，$aX + b - E(aX + b) = a\big(X - E(X)\big)$。它的平方是$a^2 \big(X - E(X)\big)^2$，它的平均值是$a^2 \operatorname{Var}(X)$。再取平方根。
:::

平移$b$会把所有数值一起移动相同的量，所以不会改变数据的分散程度。单位的改变，比如从米换成厘米，会使标准差乘以100。

## 独立随机变量的和

对于和的平均值，@thm:rvr-linearity不需要任何条件。对于和的方差，我们需要一个条件。在第9章中，当$P(A \cap B) = P(A)P(B)$时，两个事件$A$和$B$是独立的。对于$X$的每个值$x$和$Y$的每个值$y$，如果事件$X = x$和$Y = y$都是独立的，我们就称两个随机变量$X$和$Y$是独立的。两个骰子的点数是按这种意义独立的。

::: theorem thm:rvr-independent (独立随机变量的乘积与和)
如果$X$和$Y$是独立的随机变量，那么$E(XY) = E(X)E(Y)$和
$$ \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y). $$
:::

::: proof
按$X$和$Y$取值组成的一对数$(x, y)$将结果排序。如同@thm:rvr-outcomes的证明一样，
$$ E(XY) = \sum_{x, y} xy\, P(X = x \text{ and } Y = y) = \sum_{x, y} xy\, P(X = x) P(Y = y) = \Big(\sum_x x P(X = x)\Big)\Big(\sum_y y P(Y = y)\Big). $$
这是$E(X)E(Y)$。对于方差，展开$(X + Y)^2$并使用@thm:rvr-shortcut：
$$ \operatorname{Var}(X + Y) = E(X^2) + 2E(XY) + E(Y^2) - \big(E(X) + E(Y)\big)^2 = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big). $$
最后一个括号是0。
:::

同样的展开式对$n$个随机变量$X_1, \dots, X_n$也成立，只要其中任意两个都是独立的：那么$\operatorname{Var}(X_1 + \dots + X_n) = \operatorname{Var}(X_1) + \dots + \operatorname{Var}(X_n)$。对于两颗骰子的和$S$，有$\operatorname{Var}(S) = \frac{35}{12} + \frac{35}{12} = \frac{35}{6}$，且$\sigma \approx 2.42$。第12章把这条规则用于$n$次试验中成功的次数。

::: pitfall pit:rvr-double (两次投同一个骰子)
小金说：“$\operatorname{Var}(X + X) = \operatorname{Var}(X) + \operatorname{Var}(X) = 2 \operatorname{Var}(X)$。”但$X + X = 2X$，而由@prop:rvr-var-linear得到$\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$。求和的规则要求随机变量相互独立，而$X$与它自己并不独立。把一次掷骰的结果翻倍，比把两次掷骰的结果相加，数值分布得更散：一次掷骰翻倍后的$2X$有$\sigma \approx 3.42$，而两颗骰子之和有$\sigma \approx 2.42$。
:::

::: check chk:rvr-spread
1. 一个随机变量取值为 1 和 5，每个值的概率是 $\frac{1}{2}$。求它的方差及其标准差。
2. 求掷两次骰子时出现六点次数的方差，参考@chk:rvr-distribution的表格。用@thm:rvr-independent检查答案。
3. 设随机变量$X$满足$E(X) = 10$，$\sigma = 3$。求$Y = 2X - 5$和$Z = 100 - X$的平均值及标准差。
4. 你会选择游戏 A、B 还是 C？为什么？期望值是否能帮助你做出选择？
:::
