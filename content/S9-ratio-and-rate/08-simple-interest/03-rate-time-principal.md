---
title: 利率、时间与本金
---

公式$I = P \times \tfrac{r}{100} \times t$将四个数值联系在一起：利息、本金、利率和时间。如果你已知其中三个数值，就可以求出第四个。本节的每道题都要求出其中一个数值。

## 求利率

一家银行在一年内对1500元支付90元利息。利率是90占1500的百分比。@fig:sint-find-rate通过双数轴求出它。

::: figure fig:sint-find-rate {fig=s9-sint-find-rate width=1}
求利率。1500 的 1% 是 15。利息 90 是 6 个 15，所以利息是本金的 6%。
:::

用@prop:pct-what：$\tfrac{90}{1500} \times 100 = 6$，所以年利率是6%。当时间超过一年时，先将利息除以时间，得到一年的利息。

::: proposition prop:sint-unknowns (利率、时间和本金)
设$I$为本金$P$按年利率$r$%存$t$年所得的简单利息，其中$P$、$r$和$t$都不为0。那么
$$r = \frac{100 \times I}{P \times t}, \qquad t = \frac{100 \times I}{P \times r}, \qquad P = \frac{100 \times I}{r \times t}.$$
:::

::: proof
由@prop:sint-formula得$I = P \times \tfrac{r}{100} \times t$。两边乘以100：$100 \times I = P \times r \times t$。为求$r$，两边除以$P \times t$。为求$t$，两边除以$P \times r$。为求$P$，两边除以$r \times t$。
:::

你不需要记忆三种形式。从$100 \times I = P \times r \times t$出发，除以你知道的两个数。

::: example ex:sint-find-rate (贷款的利率)
一笔 2000 元的贷款，为期 3 年，产生 360 元的简单利息。利率是多少？

一年的利息是$360 \div 3 = 120$。而且$\tfrac{120}{2000} \times 100 = 6$。年利率是6%。用@prop:sint-unknowns的形式：$r = \tfrac{100 \times 360}{2000 \times 3} = \tfrac{36{,}000}{6000} = 6$。
:::

## 求时间

小美存入800，年利率为5%。要增长到1000需要多少年？一年的利息是800的5%，即40。她需要$1000 - 800 = 200$的利息。@fig:sint-find-time数出年数。

::: figure fig:sint-find-time {fig=s9-sint-find-time width=1}
求时间。每年增加40。从800到1000有5个40的步长，因此需要5年。
:::

一步写出：$t = \tfrac{100 \times 200}{800 \times 5} = \tfrac{20{,}000}{4000} = 5$年。

::: example ex:sint-double (多久能翻倍)
一笔钱按年利率4%计算简单利息，多少年才能翻倍？

要翻倍，利息需等于本金：$I = P$。每年增加$P$的4%。因此需要$100 \div 4 = 25$年。答案与本金无关。
:::

## 求本金

本希望3年获得150的利息，年利率为5%。他一年的利息是$150 \div 3 = 50$。50是本金的5%。由@prop:pct-whole可知，本金是$50 \times \tfrac{100}{5} = 1000$。

::: example ex:sint-find-principal (该存多少钱)
一个家庭想从一家按年利率3%付息的银行每年获得600的利息。他们必须存多少钱？

600是本金的3%。1%是$600 \div 3 = 200$，所以100%是$100 \times 200 = 20{,}000$。这个家庭必须存$20{,}000$。
:::

::: pitfall pit:sint-time-first (用一年的利息)
一笔 1000 的贷款 4 年的利息是 240。利奥说利率是 $\tfrac{240}{1000} \times 100 = 24$%。但 240 是 4 年的利息，而利率是一年的。一年的利息是 $240 \div 4 = 60$，所以年利率是 6%。
:::

::: check chk:sint-unknowns
1. 2500 存 4 年的单利是 300。求利率。
2. 1200 元，年利率 5%，要产生 240 元的简单利息，需要多少年？
3. 多少本金在两年内按每年3%的利率获得90的简单利息？
:::
