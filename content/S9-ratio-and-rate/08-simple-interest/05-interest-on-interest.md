---
title: 利息产生的利息
---

许多银行以另一种方式支付利息。每年末，他们会将利息加到本金上。第二年，利息便按新的、更大的金额计算。因此，第一年的利息也会产生利息。

::: definition def:sint-compound (复利) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
**复利**是指每年末将利息加入本金，使得下一年的利息基于本金加上已产生的利息计算。
:::

## 年复一年

兰兰存入$10{,}000$，年利率为10%，按复利计算。第一年利息是$10{,}000$的10%，即1000，她共有$11{,}000$。第二年利息是$11{,}000$的10%，即1100，她共有$12{,}100$。第三年利息是$12{,}100$的10%，即1210，她共有$13{,}310$。@fig:sint-compound将此与单利进行比较。

::: figure fig:sint-compound {fig=s9-sint-compound width=1}
$10{,}000$按年利率10%存3年。单利（S）每年增加1000。复利（C）除了对本金增加相同的1000，还加上已有10%的利息：第2年加100，第3年加210。深色方块是利息产生的利息。
:::

每年，总和增加10%。因此，每年都是以乘数1.1（@prop:pch-increase）进行的百分比增长，且年份是连续的变化（@prop:pch-row）。

::: proposition prop:sint-compound (复利)
本金$P$以每年$r$%的利率计算复利。设$m = 1 + \tfrac{r}{100}$，则经过$t$个整年后的本息总额为
$$A = P \times \underbrace{m \times m \times \cdots \times m}_{t \text{ factors}},$$
简称写作$P \times m^t$。
:::

::: proof
每年的总额增加其自身的$r$%。到@prop:pch-increase时，年末的总额是年初总额的$m$倍。因此，1年后金额为$P \times m$，2年后为$P \times m \times m$，此后每过一年都多一个因子$m$。经过$t$年后，共有$t$个因子。
:::

对小美来说：$10{,}000 \times 1.1 \times 1.1 \times 1.1 = 10{,}000 \times 1.331 = 13{,}310$。复利是$13{,}310 - 10{,}000 = 3310$。用单利则是$3 \times 1000 = 3000$。

::: example ex:sint-compound-small (三年期，年利率5%)
本存入8000，年利率为5%，存3年。比较复利与单利。

乘数是1.05。复利：$8000 \times 1.05 = 8400$，然后$8400 \times 1.05 = 8820$，然后$8820 \times 1.05 = 9261$。单利：每年的利息是400，所以$8000 + 3 \times 400 = 9200$。复利比单利多$9261 - 9200 = 61$。
:::

## 为何复利能赚得更多

头一年，两种利息相同。从第二年起，复利也会对已产生的利息计息。@fig:sint-square展示了两年的面积。

::: figure fig:sint-square {fig=s9-sint-square width=1}
两年复利用面积表示，其中$r$代表本金的$\tfrac{r}{100}$。边长为$1 + r$的正方形由本金1、两条$r$的条带（每年本金的利息）和一个小正方形$r \times r$（第1年利息再产生的利息）组成。
:::

::: proposition prop:sint-two-years (复利两年)
本金$P$按年利率$r$%存2年。那么复利比单利多$P \times \left(\tfrac{r}{100}\right)^2$。
:::

::: proof
设 $s = \tfrac{r}{100}$。由 @prop:sint-compound，本息和为 $P \times (1 + s) \times (1 + s)$。由分配律，得 $(1 + s) \times (1 + s) = 1 + s + s + s \times s = 1 + 2 \times s + s^2$。由 @prop:sint-formula，单利本息和为 $P \times (1 + 2 \times s)$。差额为 $P \times s^2$。
:::

对小美来说，$P \times s^2 = 10{,}000 \times 0.1 \times 0.1 = 100$：即第2年的深色块，见@fig:sint-compound。年数越多，差距增长得越快。@fig:sint-compare显示了1000元按10%计算10年的情况。

::: figure fig:sint-compare {fig=s9-sint-compare width=1}
1000元按年利率10%计算10年。按单利计算，各点落在一条直线上，从1000到2000。按复利计算，每个点都是前一个点的1.1倍，所以各点向上弯。10年后的本息和约为2594。
:::

按单利计算，1000元每年增长同样的100元。按复利计算，每年增长相同的百分比，所以每年增长得越来越多。按单利计算，1000元在年利率10%时，10年翻倍。按复利计算，7年后本息和约为1949元，8年后约为2144元，所以在第8年翻倍。

::: pitfall pit:sint-compound-add (不要把利率相加)
兰兰说，3年按10%的复利计算得到30%。那是单利。乘数相乘：$1.1 \times 1.1 \times 1.1 = 1.331$，因此复利是本金的33.1%。
:::

::: check chk:sint-compound
1. 求5000元按年利率4%计算2年后的本息和，分别用复利和单利计算。
2. 用@prop:sint-two-years求问题1中的差额，不必先求出本息和。
3. 在同样的本金、利率和时间下，复利有可能比单利少吗？说明理由。
:::
