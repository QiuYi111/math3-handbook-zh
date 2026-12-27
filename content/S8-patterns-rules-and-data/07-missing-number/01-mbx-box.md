---
title: 一个数的盒子
---

本的句子$\square + 7 = 15$有一个等号，因此它表示两样东西是同一个数。这样的句子叫做方程。方框代表一个尚未知道的数：未知数。要解这个方程，就要找出使句子成立的数。

你在 S1、S2 和 S3 中学过只有一步的方框。想一想部分与整体（@sec:find-a-part）。在$\square + 7 = 15$中，整体是 15，其中一部分是 7。所以方框是另一部分：$15 - 7 = 8$。@fig:mbx-box画出了四种一步方框的条形图。

::: figure fig:mbx-box {fig=s8-mbx-box width=1}
每种方框的条形图。（a）方框和7合起来是15。（b）从方框里减去4，剩下9：方框代表整体。（c）4个相同的方框合起来是28。（d）方框平均分成3份，每份是6。
:::

::: proposition prop:mbx-one-step (撤销一步)
要找出方框里的数，就对另一边做相反的运算：

- 如果 $\square + a = b$，那么 $\square = b - a$。
- 如果 $\square - a = b$，那么 $\square = b + a$。
- 如果 $a \times \square = b$，那么 $\square = b \div a$。
- 如果 $\square \div a = b$，那么 $\square = b \times a$。
:::

::: proof (为何可行)
看这些条形图。在（a）中，15 是整体，方框是其中一部分，所以减去另一部分。在（b）中，方框是整体，它的部分是 9 和 4，所以相加。在（c）中，28 被分成 4 个相等的部分，方框是其中一部分，所以除以 4。在（d）中，方框被分成 3 个相等的部分，每部分是 6，所以方框是 3 乘 6。
:::

盒子也可以是一个字母（@sec:ltr-number）。方程$n + 7 = 15$表达的意思与$\square + 7 = 15$和$n = 8$相同。当有多个未知数，或未知数出现在规则中时，使用字母会很有用。

::: example ex:mbx-four (四个盒子)
（a）$\square + 26 = 40$，所以$\square = 40 - 26 = 14$。（b）$\square - 15 = 27$，所以$\square = 27 + 15 = 42$。（c）$6 \times \square = 54$，所以$\square = 54 \div 6 = 9$。（d）$\square \div 5 = 7$，所以$\square = 7 \times 5 = 35$。把数代回方框检验：$14 + 26 = 40$、$42 - 15 = 27$、$6 \times 9 = 54$和$35 \div 5 = 7$。
:::

::: pitfall pit:mbx-answer-sign (等号不是“答案是”)
对于$8 + 4 = \square + 5$，本在方框里写了 12。但等号表示两边是同一个数。左边是 12，所以$\square + 5$必须是 12，方框里就是 7。@fig:mbx-equal中的两条线段一样长。
:::

::: figure fig:mbx-equal {fig=s8-mbx-equal width=0.58}
$8 + 4$和$\square + 5$的线段都长 12。所以方框里是 7。
:::

::: check chk:mbx-box
1. 找一找这个盒子。 (a) $\square + 18 = 50$ (b) $\square - 9 = 23$ (c) $7 \times \square = 63$ (d) $\square \div 4 = 12$
2. 找盒子：$6 + 9 = \square + 10$
3. 求$n$：$n - 25 = 75$。
:::
