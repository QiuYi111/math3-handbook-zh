---
title: 读、写大数
---

你已经会读 1 到 999 中的任何数了。学会分级以后，你就可以读更大的数了。

## 读出每一级，再说出级的名称

要读一个大数，就从左边开始。读出第一级里的数，再说这一级的名称。然后对下一级做同样的事。个级的名称不用说出来。@fig:s4-grp-read展示了怎样读$245\,368\,107$。

::: figure fig:s4-grp-read {fig=s4-grp-read width=0.9}
一级一级地读$245\,368\,107$：245 million（两亿四千五百万），368 thousand（三十六万八千），107（一百零七）。
:::

所以$245\,368\,107$读作"two hundred forty-five million, three hundred sixty-eight thousand, one hundred seven"。

::: example ex:grp-read-aloud (大声读出来)
大声读出$56\,020$和$8\,400\,316$。

*答案。*$56\,020$有两位数级，分别是 56 和 020。读作"fifty-six thousand, twenty"。$8\,400\,316$有三个级，分别是 8、400 和 316。读作"eight million, four hundred thousand, three hundred sixteen"。
:::

## 数字中间的 0

现在读小金牌子上写的数，$3\,040\,500$。它的三个级是 3、040 和 500。读第一级："three million"（三百万）。下一级是 040，也就是四十，所以读作"forty thousand"（四万）。最后一级是 500，读作"five hundred"（五百）。所以这个数读作"three million, forty thousand, five hundred"。

这些 0 不用大声读出来，但它们占着数位。看@fig:s4-grp-zeros(a) 中的数位表。这些 0 表示没有十万、没有千、没有十，也没有个。

::: figure fig:s4-grp-zeros {fig=s4-grp-zeros width=1}
(a) 数位表中的$3\,040\,500$。(b) 数位表中的$5\,000\,207$。涂了阴影的格子表示 0。三个全是 0 的级不用读出来，但这三个 0 一定要写出来。
:::

在@fig:s4-grp-zeros(b) 中，千级是 000。这里一个千也没有，所以我们不说"thousand"。我们把$5\,000\,207$读作"five million, two hundred seven"。

## 从文字到数字

根据文字写数时，一次写一个级。第一级后面的每一级都要写成三位数字。空着的数位用 0 填满。

::: example ex:grp-words-to-digits (用数字写出来)
用数字写出来："six million, seventy thousand, nine"。

*答案。*百万级是 6。千级是七十，也就是 70，但它需要三位数字：070。个级是九，也就是 9，所以写成 009。这个数是$6\,070\,009$。它有七位数字，因为它有百万位。
:::

::: pitfall pit:grp-lost-zeros (不要丢掉 0)
兰听到"five million, two hundred seven"，写成了 5207。但是 5207 小于一万，所以它没有百万。一百万有七位数字，所以这个数必须有七位数字。千级是空的，必须写成 000：$5\,000\,207$。
:::

## 展开式

在 S2 第 1 章里，你把一个数写成了展开式，也就是它各个数位上的数的和。这对大数同样适用。值为 0 的数字省略不写，因为它们不表示任何值。

$$3\,040\,500 = 3\,000\,000 + 40\,000 + 500$$

@fig:s4-grp-expanded用箭头卡片展示了这一点。每张卡片表示一个数字的值。把这些卡片右端对齐、叠放在一起时，大卡片上的 0 被小卡片遮住，你就能看到这个数。

::: figure fig:s4-grp-expanded {fig=s4-grp-expanded width=1}
(a) 三张箭头卡片：$3\,000\,000$、$40\,000$ 和 500。(b) 把这些卡片右端对齐叠放起来，得到$3\,040\,500$。
:::

::: example ex:grp-from-expanded (从展开式还原)
$2\,000\,000 + 600\,000 + 8000 + 30$是哪个数？

*答案。*2 在百万位，6 在十万位，8 在千位，3 在十位。其他所有数位都填 0。这个数是$2\,608\,030$。
:::

::: check chk:grp-read
1. 大声读出$407\,060$。
2. 用数字写出来："one million, three thousand, twenty"。
3. 把$9\,050\,400$写成展开式。
:::
