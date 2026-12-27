---
title: 随机变量的平均值
---

在S13第10章中，你求出了游戏的期望值：将每一次胜利乘以其概率，再将所有乘积相加。胜利是一个随机变量，因此对每一个随机变量都适用同样的规则。

## 期望值

::: definition def:rvr-expected (随机变量的期望值) {lean="none: the school form of the expectation of a random variable with finitely many values, a finite sum of values times probabilities"}
设随机变量$X$在各个可能取值$x_1, \dots, x_k$上的概率已知。$X$的期望值为……
$$ E(X) = x_1 P(X = x_1) + x_2 P(X = x_2) + \dots + x_k P(X = x_k). $$
:::

期望值也称为平均值或期望值$X$。如同S13所述，它是实验多次重复时$X$的平均值：在$n$次重复中，数值$x_i$出现$n P(X = x_i)$次，因此数值的总和约为$n E(X)$。

::: example ex:rvr-die-mean (一颗骰子，四枚硬币)
对于一个骰子，从1到6每个数字出现的概率都是$\frac{1}{6}$，因此$E(X) = \frac{1 + 2 + \dots + 6}{6} = \frac{21}{6} = 3.5$。对于四枚硬币出现$X$个正面的情况，@sec:rvr-distribution表给出
$$ E(X) = 0 \cdot \frac{1}{16} + 1 \cdot \frac{4}{16} + 2 \cdot \frac{6}{16} + 3 \cdot \frac{4}{16} + 4 \cdot \frac{1}{16} = \frac{32}{16} = 2. $$
:::

## 平衡点

把条形图想象成一块薄板，上面放着砝码：重量为$P(X = x_i)$的砝码放在位置$x_i$。薄板在支点$E(X)$处保持平衡。如果该图关于某个数值$c$对称，例如两枚骰子点数之和的图关于 7 对称，那么薄板会在$c$处平衡，所以$E(S) = 7$。数值$c - d$和$c + d$对应的概率相同，它们与概率的乘积相加，等于$2c$乘该概率。

::: example ex:rvr-max-mean (较大的数)
对于两枚骰子中较大的数$M$，由@ex:rvr-max可得$P(M = m) = \frac{2m - 1}{36}$。所以
$$ E(M) = \frac{1 \cdot 1 + 2 \cdot 3 + 3 \cdot 5 + 4 \cdot 7 + 5 \cdot 9 + 6 \cdot 11}{36} = \frac{161}{36} \approx 4.47. $$
条形图向右倾斜，平衡点在中间值 3.5 的右侧。@fig:rvr-balance展示了这一点。
:::

::: figure fig:rvr-balance {fig=s21-rvr-balance width=0.8}
两枚骰子中较大数$M$的分布，以马来板上的砝码表示。薄板在三角形支点$E(M) = \frac{161}{36} \approx 4.47$处保持平衡。
:::

## 对所有可能结果的求和

我们也可以在结果上求和，而无需使用分布表。这种形式我们在证明中会使用。

::: theorem thm:rvr-outcomes (所有可能结果的期望值)
在概率模型中，样本空间为$\Omega$，各结果的概率为$p(\omega)$。
$$ E(X) = \sum_{\omega \in \Omega} X(\omega)\, p(\omega). $$
:::

::: proof
按$X$的值对结果进行排序。值为$X(\omega) = x_i$的结果构成事件$\{X = x_i\}$。这些结果在求和中的项是$x_i p(\omega)$，它们相加得到$x_i P(X = x_i)$。每个结果恰好属于这些组中的一个，因此所有结果的总和为$x_1 P(X = x_1) + \dots + x_k P(X = x_k) = E(X)$。
:::

对于两枚骰子点数之和，该定理给出$E(S) = \frac{1}{36} \sum (r + b)$，对 36 组点对求和。从 1 到 6 的每个数都作为第一个数出现 6 次，也作为第二个数出现 6 次，所以和为$12 \cdot 21 = 252$，且$E(S) = \frac{252}{36} = 7$。

::: proposition prop:rvr-linear (比例变换)
对于每个随机变量 $X$ 和所有数值 $a$ 与 $b$，
$$ E(aX + b) = aE(X) + b. $$
:::

::: proof
由@thm:rvr-outcomes可得$E(aX + b) = \sum (aX(\omega) + b)\, p(\omega) = a \sum X(\omega)\, p(\omega) + b \sum p(\omega) = aE(X) + b$，因为各个$p(\omega)$之和等于 1。
:::

::: example ex:rvr-game-mean (公平游戏)
在@ex:rvr-game中，奖金$W$以概率$\frac{6}{36} = \frac{1}{6}$为 10，其他情况为 0。因此$E(W) = \frac{10}{6} = \frac{5}{3}$，而收益$G = W - 3$有$E(G) = \frac{5}{3} - 3 = -\frac{4}{3}$。平均来说，玩家每局约输 1.33，摊主就赚 1.33。公平的票价是$\frac{5}{3} \approx 1.67$，即让$E(G) = 0$成立的价格。
:::

::: pitfall pit:rvr-square (平方的平均值)
Sam 说：“掷骰子时$E(X) = 3.5$，所以$E(X^2) = 3.5^2 = 12.25$。”但根据定义，
$$ E(X^2) = \frac{1 + 4 + 9 + 16 + 25 + 36}{6} = \frac{91}{6} \approx 15.17. $$
@prop:rvr-linear只适用于$aX + b$。对于其他规则，例如$X^2$，应先求出新随机变量的各个取值，再按定义计算。还要注意，$E(X)$不一定是$X$的取值：骰子永远不会显示 3.5。
:::

::: check chk:rvr-expected
1. 使用@chk:rvr-distribution中第 1 题的表格，求出掷一枚骰子两次出现六点的期望次数。
2. 一个随机变量取值为$-2$、0 和 5，对应的概率分别为 0.5、0.3 和 0.2。求$E(X)$和$E(4X - 1)$。
3. 一张票售价为2。它以概率0.01赢得100，以概率0.05赢得10，其他情况下不得任何奖。求一张票的期望收益。
4. 在两张大牌（A）$A$中（@ex:rvr-aces），求$E(A)$，并把分数化简。
:::
