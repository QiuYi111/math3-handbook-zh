---
title: 整除
---

一位面包师把12个小面包装袋，每袋个数相同，没有剩余。她可以用每袋装1、2、3、4、6或12个的袋子。但每袋装5个不行：装两袋还剩2个，装三袋又需要15个。符合条件的数是这样的数：$d$满足$12 = d \cdot k$，其中$k$是整数的袋数。本节把这些想法讲清楚，适用于所有整数（包括负整数），并证明本章后面会用到的规则。

## 约数与倍数

::: definition def:divides (整除)
设$a$和$b$为整数。如果存在整数$k$，使$b = ak$，就说$a$**整除**$b$，记作$a \mid b$。这时$a$是$b$的**因数**，$b$是$a$的**倍数**。如果$a$不整除$b$，就记作$a \nmid b$。
:::

要证明$a \mid b$，就找出整数$k$。要证明$a \nmid b$，就说明没有整数$k$满足条件。看几个例子：

- $3 \mid 12$，因为$12 = 3 \cdot 4$。同样，$-3 \mid 12$，因为$12 = (-3)(-4)$；还有$3 \mid -12$。
- $5 \nmid 12$。如果$12 = 5k$，那么$k$在2和3之间，因为$5 \cdot 2 < 12 < 5 \cdot 3$，而2和3之间没有整数（@ex:int-between）。
- 对每个整数$a$，都有$a \mid 0$，因为$0 = a \cdot 0$。所以每个整数（包括0）都整除0。
- $0 \mid b$只对$b = 0$成立，因为对每个$k$，都有$0 \cdot k = 0$。
- 对每个$b$，都有$1 \mid b$和$-1 \mid b$，因为$b = 1 \cdot b = (-1)(-b)$。
- $a \mid b$当且仅当$-a \mid b$，也当且仅当$a \mid -b$。所以符号不影响整除，我们常常可以假设$a, b \geq 0$。

第三章里的偶数（@def:even）是2的倍数。12的因数是$\pm 1, \pm 2, \pm 3, \pm 4, \pm 6$和$\pm 12$，共十二个；其中正因数是面包师可以用的每袋个数。

::: pitfall pit:div-bar-not-slash
符号$a \mid b$是一个命题，非真即假。分数$a / b$是一个数。所以$3 \mid 12$为真，$12 \mid 3$为假，而$12 / 3 = 4$。不要写“$3 \mid 12 = 4$”，它把两者混在了一起。注意顺序：在$a \mid b$中，除数在前；在$b / a$中，除数在后。还要注意，“$a \mid b$”对$a = 0$有意义，而“$b / 0$”没有意义。
:::

## 整除的法则

我们从定义出发证明这些规则。每个证明都照着同一个步骤：把每个条件$a \mid b$写成等式$b = ak$，给$k$起个名字，进行计算，找出结论需要的整数。

::: proposition prop:divides-rules (整除的规则)
对所有整数$a$、$b$、$c$、$x$和$y$：

1. $a \mid a$;
2. 如果$a \mid b$和$b \mid c$，那么$a \mid c$；
3. 如果$a \mid b$和$a \mid c$，那么$a \mid bx + cy$；
4. 如果$a \mid b$和$b \neq 0$，那么$\lvert a \rvert \leq \lvert b \rvert$；
5. 如果$a \mid b$且$b \mid a$，则$a = b$或$a = -b$。
:::

::: proof
1. $a = a \cdot 1$.
2. 设 $b = ak$ 和 $c = bl$，其中 $k$ 与 $l$ 为整数。则 $c = (ak)l = a(kl)$，且 $kl$ 为整数。
3. 设$b = ak$和$c = al$。则$bx + cy = akx + aly = a(kx + ly)$，且$kx + ly$为整数。
4. 设$b = ak$。因为$b \neq 0$，所以$a \neq 0$且$k \neq 0$，从而$\lvert a \rvert > 0$且$\lvert k \rvert \geq 1$。把不等式$1 \leq \lvert k \rvert$两边同乘$\lvert a \rvert$（@prop:int-order-rules第3部分），得$\lvert a \rvert \leq \lvert a \rvert \lvert k \rvert = \lvert b \rvert$。
5. 若$b = 0$，则$a = bl = 0$对某个$l$成立，故$a = b$。若$b \neq 0$，则$a \neq 0$也成立，因为$0$仅整除$0$。由第4部分知$\lvert a \rvert \leq \lvert b \rvert$且$\lvert b \rvert \leq \lvert a \rvert$。所以$\lvert a \rvert = \lvert b \rvert$，且$a = \pm b$。
:::

::: lean prop:divides-rules
:::

第3部分是我们最常用的规则。形如$bx + cy$的式子（其中$x$和$y$是整数）叫作$b$和$c$的整数线性组合。这条规则是说：$b$和$c$的任何一个公因数，都整除它们的每个整数线性组合。两个特例是$a \mid b + c$和$a \mid b - c$。第4部分说明，非零整数只有有限个因数，且这些因数都介于$-\lvert b \rvert$和$\lvert b \rvert$之间。在正整数中，第1、2和5部分说明整除关系具有自反性、传递性和反对称性：它是@ex:rel-divides-order上的偏序关系。

::: example ex:div-consecutive (相邻整数)
设$n$为整数，$d$为正整数，且$d \mid n$和$d \mid n + 1$。在第3部分中取$x = -1$和$y = 1$，得$d$整除$(n + 1) - n = 1$。由第4部分，$d \leq 1$，所以$d = 1$。两个相邻整数除1外没有其他正公因数。
:::

::: example ex:div-combination (整数线性组合)
假设$7 \mid 2n + 3$。7是否整除$5n + 4$？找一个能消去$n$的组合：$5(2n + 3) - 2(5n + 4) = 15 - 8 = 7$。所以$2(5n + 4) = 5(2n + 3) - 7$，而由第3部分，7整除右边。所以$7 \mid 2(5n + 4)$。要得到$7 \mid 5n + 4$，需要消去因数2。这一步要用到关于7和2的一个结论，我们将在@sec:bezout（@lem:div-coprime-divides）中证明。现在先检查一个情形：$n = 2$，得到$2n + 3 = 7$和$5n + 4 = 14$。
:::

::: example ex:div-not-rule (一个失效的规则)
如果$a \mid bc$，那么$a \mid b$或$a \mid c$，对吗？不对：$6 \mid 4 \cdot 9 = 36$，但$6 \nmid 4$和$6 \nmid 9$。第九章会证明，当$a$是质数时，这条规则成立。要说明一条规则不对，一个反例就够了。
:::

::: check chk:div-divides
1. $-4 \mid 20$成立吗？$20 \mid -4$成立吗？$0 \mid 0$成立吗？每个都说明理由。
2. 列出18和30的正因数，以及它们共同的正因数。
3. 证明：如果$a \mid b$，那么$a^2 \mid b^2$。
4. 找出整数$a$、$b$和$c$，满足$a \mid b + c$，但不满足$a \nmid b$和$a \nmid c$。
:::
