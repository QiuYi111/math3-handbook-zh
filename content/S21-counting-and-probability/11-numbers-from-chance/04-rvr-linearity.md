---
title: 和的平均数
---

要根据定义求$E(X)$，需要使用$X$的完整分布。对于开头问题中拿到自己卡片的学生人数，其分布要用到第 6 章的错排。在本节中，我们完全不用分布就能求出均值。所用的工具只有一条规则：和的均值等于均值的和。

## 期望的线性性质

::: theorem thm:rvr-linearity (和的平均数)
设$X$和$Y$是定义在同一样本空间上的随机变量。
$$ E(X + Y) = E(X) + E(Y). $$
更一般地，$E(X_1 + X_2 + \dots + X_n) = E(X_1) + E(X_2) + \dots + E(X_n)$适用于同一样本空间上的随机变量$X_1, \dots, X_n$。
:::

::: proof
由@thm:rvr-outcomes，
$$ E(X + Y) = \sum_{\omega} \big(X(\omega) + Y(\omega)\big)\, p(\omega) = \sum_{\omega} X(\omega)\, p(\omega) + \sum_{\omega} Y(\omega)\, p(\omega) = E(X) + E(Y). $$
对于$n$个随机变量，把两变量相加的规则使用$n - 1$次：$E(X_1 + \dots + X_n) = E(X_1 + \dots + X_{n-1}) + E(X_n)$，依此类推。
:::

这条规则叫作**期望的线性性**。借助@prop:rvr-linear可得$E(aX + bY + c) = aE(X) + bE(Y) + c$。这条规则没有条件限制。随机变量$X$和$Y$可以有任何关联方式。例如，$Y$可以是$X$的函数。

对于两个骰子，总和是$S = R + B$，即红骰的点数加上蓝骰的点数。每个骰子的期望值为3.5，所以$E(S) = 3.5 + 3.5 = 7$，无需表格。对于十个骰子，期望总和是$10 \cdot 3.5 = 35$，尽管该总和的分布计算起来较为复杂。

## 指示变量

::: definition def:rvr-indicator (指示变量) {lean="none: the school name for the indicator function of an event, Set.indicator with the value 1 in Mathlib"}
设$A$是一个事件。$A$的**指示变量**是随机变量$I_A$，满足：若$\omega$属于$A$，则$I_A(\omega) = 1$；若$\omega$不属于$A$，则$I_A(\omega) = 0$。
:::

也就是说，当$A$发生时$I_A = 1$，不发生时$I_A = 0$。它的分布只有两个取值：$P(I_A = 1) = P(A)$和$P(I_A = 0) = 1 - P(A)$。因此
$$ E(I_A) = 1 \cdot P(A) + 0 \cdot (1 - P(A)) = P(A). $$

现在设$X$表示事件$A_1, \dots, A_n$中发生的个数。对每个结果，和$I_{A_1} + \dots + I_{A_n}$对每个发生的事件加 1，对每个未发生的事件加 0。因此$X = I_{A_1} + \dots + I_{A_n}$，再由线性性可得
$$ E(X) = P(A_1) + P(A_2) + \dots + P(A_n). $$
求计数的期望，只需将该计数所包含的事件的概率相加。我们不需要知道这些事件之间的关联方式。

::: example ex:rvr-own-cards (学生拿到自己的卡片)
把写有$n$名学生名字的$n$张卡片随机分发，每名学生一张。设$A_i$表示第$i$名学生拿到自己的卡片。发生这种情况时，其余$n - 1$张卡片的排法有$P(A_i) = \frac{(n - 1)!}{n!} = \frac{1}{n}$种。拿到自己卡片的人数$X$为$I_{A_1} + \dots + I_{A_n}$，因此
$$ E(X) = n \cdot \frac{1}{n} = 1. $$
这就是开头问题的答案，适用于每个$n$。@fig:rvr-table以$n = 3$为例进行了检验。对于$n = 5$，@prop:inx-fixed给出，固定$k = 0, 1, \dots, 5$取 0 到 5 时，满足条件的发牌数分别为 44、45、20、10、0 和 1，确实有$\frac{45 + 2 \cdot 20 + 3 \cdot 10 + 5 \cdot 1}{120} = \frac{120}{120} = 1$。
:::

::: figure fig:rvr-table {fig=s21-rvr-table width=0.75}
6 组，每组发 3 张牌给 3 名学生，每行一组。列 $I_1$、$I_2$ 和 $I_3$ 在学生 1、2 或 3 得到自己卡片时显示 1，最后一列是它们的和 $X$。每列 $I_1$、$I_2$ 和 $I_3$ 都有两个 1，因此列 $X$ 的和为 $2 + 2 + 2 = 6$，且等于 $E(X) = \frac{6}{6} = 1$。
:::

::: example ex:rvr-faces (掷六次看到的点数)
掷一枚骰子6次。你期望看到多少个不同的面？设事件$A_j$表示面$j$至少出现一次。根据补集法则，有$P(A_j) = 1 - \left(\frac{5}{6}\right)^6 = 1 - \frac{15\,625}{46\,656} \approx 0.665$。不同面的数量为$I_{A_1} + \dots + I_{A_6}$，因此其期望值为$6 \cdot 0.665 \approx 3.99$。平均而言，6次投掷只能显示出约4个面。
:::

::: example ex:rvr-aces-five (五张牌中的 A)
发 5 张牌，设$A$为 A 的张数。设$C_i$表示所发牌中第$i$张是 A。每张牌是 A 的概率为$\frac{4}{52} = \frac{1}{13}$，与@ex:eql-second-card中相同。所以$E(A) = \frac{5}{13}$。对于两张牌，该规则给出$\frac{2}{13}$，即@chk:rvr-expected第 4 题的答案。
:::

::: pitfall pit:rvr-product (乘积的平均值)
线性是关于和的法则。对于乘积，$E(XY) = E(X)E(Y)$一般不成立。抛一枚硬币，设$X = Y$为出现正面的指示变量。则$XY = X$，因为$1 \cdot 1 = 1$和$0 \cdot 0 = 0$。所以$E(XY) = \frac{1}{2}$，但$E(X)E(Y) = \frac{1}{4}$。@sec:rvr-spread说明乘积法则在什么情况下成立。
:::

::: check chk:rvr-linearity
1. 求4个骰子点数的期望和。
2. 一次测验有 20 道题，每题有 4 个选项。Lan 随机猜测每道题的答案。求答对题数的期望值。
3. 抛一枚硬币 10 次。一次“变化”是指某次抛掷的结果与前一次不同。求变化次数的期望值。
4. 六位朋友玩 Secret Santa。用第 6 章的$D_6 = 265$，求没有人拿到自己名字的概率。拿到自己名字的人数的期望值是多少？
:::
