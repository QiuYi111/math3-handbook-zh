---
title: 练习
---

::: exercise exr:cmpd-amounts {level=1}
求3000元按年利率4%在6年后的金额，利息按（a）每年一次、（b）每季度一次、（c）每月一次加入。
:::

::: exercise exr:cmpd-present-values {level=1}
求15000元在10年后的现值，年利率分别为3%和6%。为什么利率越高，现值越小？
:::

::: exercise exr:cmpd-effective-rates {level=1}
求每种方案的年度有效利率：（a）年利率9%，每月加入；（b）年利率9%，每半年加入；（c）每季度2.5%。
:::

::: exercise exr:cmpd-sums {level=1}
使用@prop:cmpd-sum计算（a）$1 + 1.1 + 1.1^2 + 1.1^3 + 1.1^4$，（b）$1 + \frac12 + \frac14 + \dots + \frac{1}{2^9}$。
:::

::: exercise exr:cmpd-laptop {level=1}
一台笔记本电脑价格1500元，每年贬值其价值的30%。求它4年后的价值。经过多少个整年后，它的价值首次低于300元？
:::

::: exercise exr:cmpd-simple-compound {level=1}
求5000元按年利率7%存10年后的金额，分别按单利和每年加入一次利息的复利计算。利息所产生的利息有多少？
:::

::: exercise exr:cmpd-double-rate {level=2}
哪个年利率能使一笔钱在8年后翻倍？哪个年利率能使一笔钱在20年后变成三倍？利率精确到百分数的两位小数。
:::

::: exercise exr:cmpd-not-multiple {level=2}
(a) 计算1000元按年利率12%，每月加入利息和每日加入利息时一年后的金额，其中$n = 365$。

(b) 解释为什么仅凭@prop:cmpd-split无法判断这两个金额中哪个更大。

(c) 使用@prop:cmpd-split说明$n = 24$比$n = 12$支付更多，且$n = 730$比$n = 365$支付更多。
:::

::: exercise exr:cmpd-three-offers {level=2}
方案A年利率7%，每年加入一次利息。方案B年利率6.8%，每月加入利息。方案C年利率6.85%，每日加入利息，其中$n = 365$。给这些方案排序。
:::

::: exercise exr:cmpd-monthly-plan {level=2}
本每月末向一个账户存入100元，共存5年。账户年利率6%，每月加入利息。最后一次存款后，他有多少钱？其中利息有多少？
:::

::: exercise exr:cmpd-car-loan {level=2}
一笔15000元的汽车贷款，期限3年，年利率6%，每月加入利息。分36次在每月末等额还清。求每次的还款额和总利息。
:::

::: exercise exr:cmpd-real-growth {level=2}
一个储蓄账户年利率4%，物价每年上涨2.5%。储蓄的实际价值每年按什么因子增长？现在存入的10000元，10年后按今天的钱算值多少？
:::

::: exercise exr:cmpd-half-value {level=2}
一辆车每年贬值其价值的15%。经过多少个整年后，它的价值首次低于原来的一半？哪个折旧率恰好使价值在4年后减半？
:::

::: exercise exr:cmpd-start-of-year {level=2}
兰兰在每年年初存入$D$，连续存$n$年，年利率为$r$。证明她在第$n$年末有$D(1 + r) \cdot \frac{(1 + r)^n - 1}{r}$。并与@prop:cmpd-savings比较。
:::

::: exercise exr:cmpd-two-accounts {level=2}
账户A起初有10000元，年利率3%；账户B起初有6000元，年利率6%。两者都每年加入一次利息。解释为什么B一定会在某个时刻超过A，并求出B的金额首次多于A的整年。
:::

::: exercise exr:cmpd-loan-present {level=3}
一笔贷款$L$，年利率为$r$，分$n$次在每年年末还款，每次$R$，如@prop:cmpd-loan所示。证明这些还款的现值加起来等于$L$：
$$ \frac{R}{1 + r} + \frac{R}{(1 + r)^2} + \dots + \frac{R}{(1 + r)^n} = L. $$
:::

::: exercise exr:cmpd-forever {level=3}
一个基金现有$L$，年利率为$r$，并在每年年末支付$R$。使用@prop:cmpd-loan证明：若$R = rL$，基金永远保持为$L$；若$R < rL$，基金增长；若$R > rL$，基金在若干年后用尽。一个基金按4%的利率，要永远每年支付5000元奖金，那么基金必须有多少钱？
:::

::: exercise exr:cmpd-ceiling {level=3}
设$0 < r < 1$。证明对每个整数$n \ge 1$，
$$ \left(1 + \frac{r}{n}\right)^n < \frac{1}{1 - r}. $$
1000元按年利率12%计算，无论利息何时复利，一年后最多只能增长到约1136.36元。
:::

## 讨论一下

1. 一家银行在广告中用名义利率宣称“全城最高利率”。另一家银行则宣传其有效利率。法律应要求银行公布哪个数字？为什么？
2. 如果银行允许，提前还清贷款是否更好？谈一谈节省的利息和你不再拥有的那笔钱。
3. 项目：查找两个真实储蓄账户和一笔贷款的年利率和复利周期。计算有效利率，并与银行公布的利率比较。
4. 一位祖辈在1950年以年利率5%存了100元，后来把这件事忘了。到2050年它会变成多少？为什么这样的故事在现实中很少见？
