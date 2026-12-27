---
title: 利息公式
---

兰兰把2000元存入银行，存期4年，年利率5%。银行每年付给她100元。4年共付给她$4 \times 100 = 400$。这种利息有个名称。

::: definition def:sint-simple (单利) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
**单利**是指仅在本金上计算的利息。每年的利息都相同：是本金乘以利率。
:::

## 两步

@fig:sint-chain展示了两个步骤。第一步，求一年的利息。第二步，乘以年数。

::: figure fig:sint-chain {fig=s9-sint-chain width=1}
单利分两步计算。本金2000乘以$\tfrac{5}{100}$得100，这是一年的利息。再乘以4得400，这是4年的利息。
:::

当你用字母表示这两步时，就得到一个公式。设$P$为本金，$r$% 为每年的利率，$t$为年数。

::: proposition prop:sint-formula (单利)
本金$P$以年利率$r$%计息，计期为$t$年，所得利息为
$$I = P \times \frac{r}{100} \times t.$$
期末金额，即本金与利息之和，是$A = P + I$。
:::

::: proof
一年的利息是$r$%的$P$，即$P \times \tfrac{r}{100}$被@prop:pct-of乘得。简单利息每年相同，因此$t$年的利息是$t$倍：$P \times \tfrac{r}{100} \times t$。最后，借款人偿还本金和利息，总额为$P + I$。
:::

对兰兰来说，$I = 2000 \times \tfrac{5}{100} \times 4 = 400$，并且$A = 2000 + 400 = 2400$，这是@fig:sint-opening的最后一列。

::: example ex:sint-leo (小金偿还他的贷款)
小金以年利率8%借了500元，借期3年，按单利计息。他一共要还多少？

利息是$I = 500 \times \tfrac{8}{100} \times 3 = 40 \times 3 = 120$。他一共要还$A = 500 + 120 = 620$。
:::

::: example ex:sint-half-rate (利率里带有小数)
一个社团以年利率2.5%存入4000元，存期6年。简单利息是多少？

一年的利息是$4000 \times \tfrac{2.5}{100} = 100$。6年的是$6 \times 100 = 600$。
:::

## 与时间和本金成正比

这个公式是乘积形式。所以如果时间变为原来的两倍，其他条件不变，利息也变为原来的两倍。如果本金变为原来的三倍，利息也变为原来的三倍。

::: proposition prop:sint-proportional (利息与时间成正比)
本金和利率固定时，$t$年的单利为$k \times t$，其中$k = P \times \tfrac{r}{100}$是一年的利息。所以任意两个时间的利息之比，等于这两个时间之比。
:::

::: proof
由@prop:sint-formula得，$I = \left(P \times \tfrac{r}{100}\right) \times t = k \times t$。取两个时间$t_1$和$t_2$，所得利息分别为$k \times t_1$和$k \times t_2$。它们的比$k \times t_1 : k \times t_2$等于$t_1 : t_2$，因为比的两项同时除以$k$，比值不变。
:::

同样的证明适用于本金，只需把$k$换成$\tfrac{r}{100} \times t$；也适用于利率。因此，像第2章和第5章那样，可以用比例表或双数轴来求单利。

::: example ex:sint-table (由已知例子的利息推算)
一笔钱在2年内获得150的简单利息。在相同利率下，5年能获得多少利息？

1年获得$150 \div 2 = 75$。5年获得$5 \times 75 = 375$。
:::

::: pitfall pit:sint-amount-or-interest (求的是利息还是本息和？)
题目可能问利息，也可能问本息合计。利奥算出 500 存 3 年、年利率 8% 的利息是 120。题目问他一共要还多少，他却答 120。但他还要还本金：$500 + 120 = 620$。给出答案前，再把题目读一遍。
:::

::: check chk:sint-formula
1. 求 1500 存 5 年、年利率 4% 的单利，以及 5 年后到期的本息合计。
2. 一笔2400的贷款，年利率为6%，期限为2年。总共需偿还多少？
3. 800 存 3 年的单利是 96。按同样利率，存 7 年能得多少单利？
:::
