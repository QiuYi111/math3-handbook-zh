---
title: 二项式公式
---

在掷骰子4次中，出现恰好2个6点的概率是多少？序列$SFFS$的概率为$\frac{25}{1296}$，依据@ex:bdi-sequence。但两个6点也可能会出现在其他位置，每种位置对应一个不同的序列。要计算出现2个6点的概率，我们需要统计这些序列。

## 序列计数

一个包含$n$项、其中有$k$次成功的序列，由成功发生的$k$位置集合确定。这样的序列数目等于从$n$个位置中选取$k$个元素的子集数目，即二项式系数$\binom{n}{k}$的@def:cmb-combination。@fig:bdi-sequences列出了$n = 4$的所有16种序列。

::: figure fig:bdi-sequences {fig=s21-bdi-sequences width=0.95}
4次试验的16个序列，按成功次数$k$分列。每列有$\binom{4}{k} = 1, 4, 6, 4, 1$个序列。对于以六点为成功的骰子，第$k$列中每个序列的概率为$\left(\frac{1}{6}\right)^k \left(\frac{5}{6}\right)^{4-k}$。最后一行给出每列的总概率。
:::

::: theorem thm:bdi-formula (二项式公式)
设$X$为$n$次伯努利试验中的成功次数，每次成功的概率为$p$，且设$q = 1 - p$。当$k = 0, 1, \dots, n$时，
$$ P(X = k) = \binom{n}{k} p^k q^{n-k}. $$
:::

::: proof
事件$X = k$是恰有$k$次成功的序列组成的集合。这样的序列有$\binom{n}{k}$个，不同的序列是不同的结果，因此这些事件两两互斥。由@thm:bdi-sequence可知，每个事件的概率均为$p^k q^{n-k}$。将这$\binom{n}{k}$个相等的概率相加。
:::

::: definition def:bdi-binomial (二项分布) {lean="none: the school form of PMF.binomial for n trials with the success probability p"}
@thm:bdi-formula的分布是参数为$n$和$p$的**二项分布**。我们记作$\operatorname{Bin}(n, p)$，并说$X$服从$\operatorname{Bin}(n, p)$的分布。
:::

::: example ex:bdi-four (四次投掷中的六点)
掷一枚骰子4次，设$X$为出现6点的次数。则$X$服从分布$\operatorname{Bin}(4, \frac{1}{6})$，且
$$ P(X = k) = \binom{4}{k} \frac{5^{4-k}}{6^4} = \binom{4}{k} \frac{5^{4-k}}{1296}. $$

| $k$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X = k)$ | $\frac{625}{1296}$ | $\frac{500}{1296}$ | $\frac{150}{1296}$ | $\frac{20}{1296}$ | $\frac{1}{1296}$ |

分子相加得到$625 + 500 + 150 + 20 + 1 = 1296$。出现两个六点的概率为$\frac{150}{1296} \approx 0.116$，是单个序列$SFFS$概率的六倍。
:::

::: example ex:bdi-free-throws (开篇问题)
对于10次罚球，每次命中概率为$p = 0.7$。
$$ P(X = 7) = \binom{10}{7} (0.7)^7 (0.3)^3 = 120 \cdot 0.0823543 \cdot 0.027 \approx 0.267. $$
该球员至少投中8次罚球的概率为$P(X = 8) + P(X = 9) + P(X = 10) \approx 0.233 + 0.121 + 0.028 = 0.383$。
:::

## 概率相加等于1

这个分布的名称来自第五章的二项式定理。数字$P(X = k)$是$(q + p)^n$展开式中的各项。

::: theorem thm:bdi-sum-one (总和为1)
对每一个$n \ge 1$和每一个$p$，只要满足$0 \le p \le 1$，
$$ \sum_{k=0}^{n} \binom{n}{k} p^k q^{n-k} = 1. $$
:::

::: proof
将$a = q$和$b = p$代入@thm:bnt-binomial：
$$ \sum_{k=0}^{n} \binom{n}{k} q^{n-k} p^k = (q + p)^n = 1^n = 1. $$
:::

当$p = \frac{1}{2}$时，每一项都是$\binom{n}{k} \frac{1}{2^n}$，该定理再次说明帕斯卡三角第$n$行之和为$2^n$，如@prop:bnt-row-sum所示。

## 至少和至多

许多问题要求至少或至多$k$次成功。将公式中的各项相加，或当另一侧项数较少时使用补集法则。

::: example ex:bdi-pepys (六颗、十二颗和十八颗骰子)
哪一个更可能：6颗骰子中至少出现一个六，12颗骰子中至少出现两个六，还是18颗骰子中至少出现三个六？每种情况下，六点数的均值正好等于所问的个数。对于6颗骰子，
$$ P(X \ge 1) = 1 - \left(\frac{5}{6}\right)^6 \approx 0.665. $$
对于12颗骰子，其对立事件是出现0个或1个六：
$$ P(X \ge 2) = 1 - \left(\frac{5}{6}\right)^{12} - 12 \cdot \frac{1}{6} \left(\frac{5}{6}\right)^{11} \approx 1 - 0.112 - 0.269 = 0.619. $$
用18颗骰子做同样的计算，对三项求和得到约0.597。因此第一个赌注最好。萨缪尔·佩皮斯曾向艾萨克·牛顿提出这个问题，牛顿给出了这个答案[@mosteller1965]。
:::

::: pitfall pit:bdi-coefficient (被遗忘的系数)
掷4次出现两个六的概率不是$\left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^2 = \frac{25}{1296}$。那个数是一个序列（例如$SSFF$）的概率。事件“出现两个六”有$\binom{4}{2} = 6$个序列，所以它的概率是$\frac{150}{1296}$。在使用$p^k q^{n-k}$之前，先问一问成功的位置是否固定。
:::

::: check chk:bdi-formula
1. 抛掷五枚硬币。求恰好出现3次正面和至少出现1次正面的概率。
2. 一次测验有8道题，一名学生独立地知道每道题的答案，每道题知道答案的概率为0.9。求她8道题都知道答案的概率，以及她至少知道其中7道题答案的概率。
3. 制作$\operatorname{Bin}(3, 0.4)$的表格，并验证概率之和为1。
4. 展开 $(q + p)^3$，并说明其四个项分别是 $\operatorname{Bin}(3, p)$的四个概率。
:::
