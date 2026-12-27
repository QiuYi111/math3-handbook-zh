---
title: 储蓄与借贷
---

小金想要一辆500元的自行车，但他没有钱。银行借给他500元。他必须还500元，还必须付给银行一笔钱，作为使用这笔钱的代价。兰兰有2000元闲钱。她把它存进银行。银行用她的钱，并为此付给她一笔钱。储蓄和借贷是同一件事的两面：借钱的人付出代价，存钱的人得到回报。

## 三个词

::: definition def:sint-principal (本金) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
**本金**是指一个人借款，或存入银行储蓄的金额。
:::

::: definition def:sint-interest (利息) {lean="none: the name of a sum of money in a problem; the propositions of this chapter state the facts"}
**利息**是借款人为了使用本金而支付的钱。银行付利息给存钱的人，借钱的人则向银行支付利息。
:::

::: definition def:sint-rate (利息率) {lean="none: the name of a percent in a problem; the propositions of this chapter state the facts"}
**利率**是指一年的利息，用占本金的百分比表示。年利率5%表示一年的利息是本金的5%。
:::

所以本金是整体，一年的利息是它的一部分。利率就是这一部分对应的百分比。本章中的利率都指一年的利率，除非题目另有说明。

## 一年的利息

一年的利息是本金乘以利率。这是一个量的百分之几，如@prop:pct-of所示。兰兰的本金是2000，年利率是5%。@fig:sint-rate在比例表中找出2000的5%。

::: figure fig:sint-rate {fig=s9-sint-rate width=1}
本金2000，年利率5%，一年的利息是多少。本金的100%是2000。两边都除以100：1%是20。两边都乘以5：5%是100。
:::

一步算出，一年的利息是$\tfrac{5}{100} \times 2000 = 100$。银行每年付给兰兰100元。

::: example ex:sint-loan (一辆自行车的贷款)
小金以年利率8%借了500元。一年的利息是多少？

500的1%是5，所以8%是$8 \times 5 = 40$。小金借款的每一年都要付给银行40元。
:::

::: example ex:sint-compare-banks (两家银行)
A银行年利率是3%。B银行年利率是4%。兰兰有2500元要存。在B银行存一年，她能多拿到多少利息？

在银行A，她得到$0.03 \times 2500 = 75$。在银行B，她得到$0.04 \times 2500 = 100$。银行B多支付25。利率的差额是1%，而1%的2500等于25。
:::

利率让你能够比较任何规模的贷款和储蓄，就像百分比比较整体的任意部分一样。年利率为4%表示每年每100元本金对应4元。

::: pitfall pit:sint-rate-not-money (利率不是一笔钱)
小金以年利率8%借了500元。他以为一年只要付8元。但8%是本金的一部分所占的比例，不是一笔钱。利息是500的8%，也就是40元。
:::

::: check chk:sint-words
1. 兰兰以年利率2%存入3000元。指出本金和利率，并求一年的利息。
2. 一家商店以年利率15%借出1200元。一年的利息是多少？
3. A银行以年利率4%给1500元付利息。B银行以年利率5%给1200元付利息。哪家银行一年付的利息更多？
:::
