---
title: 进位是多少？
---

设$K$关于离散赋值完备，特征为$0$，剩余域$k$完美，特征为$p$。本节还假设$p$是素元，如$\mathbb{Q}_p$中那样。由@eq:lcdv-teichmuller-digits，每个$x \in \mathcal{O}_K$都是级数$\sum [a_i]p^i$，且$a_i \in k$的序列唯一。两个数字的乘积仍是数字，因为$[a][b] = [ab]$。两个数字的和是
$$ [a] + [b] = [a + b] + p[c] + p^2[d] + \cdots $$ {#eq:lwit-first-carry}
有$c, d, \ldots \in k$。$c$是什么？

::: proposition prop:lwit-carry (第一次进位) {lean="none: the statement uses the first carry of the opening, which this library has not stated yet"}
设$\alpha, \beta \in k$为$a$和$b$的$p$次根，则@eq:lwit-first-carry中的元素$c$是
$$ c = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, \alpha^i\beta^{p - i} . $$ {#eq:lwit-carry}
:::

::: proof
这些数$\frac1p\binom pi$在$1 \leq i \leq p - 1$时是整数。元素$[\alpha + \beta]$和$[\alpha] + [\beta]$模$p$同余。由@lem:lcdv-congruence可知，它们的$p$次幂模$p^2$同余。因此
$$ [a + b] = [\alpha + \beta]^p \equiv ([\alpha] + [\beta])^p = [a] + [b] + p\sum_{i = 1}^{p - 1} \frac1p\binom pi\, [\alpha]^i[\beta]^{p - i} \pmod{p^2} . $$
我们相减，除以$p$，再模$p$约化。
:::

对于$p = 2$，公式给出$c = -\alpha\beta = \alpha\beta$，即$ab$的平方根。对于$p = 3$，公式给出$c = -(\alpha^2\beta + \alpha\beta^2)$，其中$\alpha$和$\beta$是立方根。

::: example ex:lwit-first-carries (三次进位)
在$\mathbb{Z}_3$中取$a = b = 2$。$\mathbb{F}_3$的每个元素都是它自己的立方根，所以$c = -(8 + 8) = -16$，而这就是$2$在$\mathbb{F}_3$中的值。这是@fig:lwit-opening右部的第一个进位：$-2 = 1 + 3 \cdot (-1)$。

在$\mathbb{Z}_5$中取$a = b = 1$。@eq:lwit-carry中的和是$\frac15(2^5 - 2) = 6$，所以$c = -6 = 4$。事实上，由@ex:lcdv-digits-of-two可知$2 = [2] + [4]5 + \cdots$。

设$\omega$是$x^2 + x + 1$的根，且$\mathcal{O} = \mathbb{Z}_2[\omega]$中的剩余域为$\mathbb{F}_4$。我们也用$\omega$表示它的类。由于$\omega^3 = 1$，我们有$[\omega] = \omega$和$[\omega^2] = \omega^2$。取$a = 1$和$b = \omega$。平方根是$\alpha = 1$和$\beta = \omega^2$，所以$c = \omega^2$。作为检验，在$\mathcal{O}$中$1 + \omega = -\omega^2$，而$-\omega^2 - [\omega^2] = -2\omega^2 = 2(1 + \omega)$除以$2$后的类是$1 + \omega = \omega^2$。
:::

图@fig:lwit-carry给出了$c$在$\mathbb{F}_5$中所有数对处的值。数字$0, \dots, 4$的普通进位只会取$0$和$1$。

::: figure fig:lwit-carry {fig=t5-lwit-carry width=0.7}
$[a] + [b]$在$\mathbb{Z}_5$中的第一进位$c$，对应$\mathbb{F}_5$中第$a$行、第$b$列。这张表是对称的。当$a = 0$、$b = 0$或$a + b = 0$时，进位是$0$。当$(1, 1), (1, 3)$时，进位是$4$；当$(1, 2), (2, 2)$时，是$3$；当$(3, 3), (3, 4)$时，是$2$；当$(2, 4), (4, 4)$时，是$1$。
:::

@eq:lwit-carry中出现根，说明我们用的坐标不对。$c$的$p$次幂是
$$ c^p = - \sum_{i = 1}^{p - 1} \frac1p\binom pi\, a^ib^{p - i} , $$ {#eq:lwit-carry-power}
因为整数$\frac1p\binom pi$在$k$的弗罗贝尼乌斯映射下保持不变。这个方程没有根。所以，我们用序列$x_i = a_i^{p^i}$代替$a_i$来描述$x = \sum [a_i]p^i$。那么
$$ x = [x_0] + [x_1^{1/p}]p + [x_2^{1/p^2}]p^2 + \cdots $$ {#eq:lwit-coordinates}

我们怎样找出和的所有坐标的规律？固定$n$，取$y_i = x_i^{1/p^n} \in k$。那么$x_i^{1/p^i} = y_i^{p^{n - i}}$，并且
$$ x \equiv \sum_{i = 0}^{n} p^i\,[y_i]^{p^{n - i}} \pmod{p^{n + 1}} . $$ {#eq:lwit-why-ghost}
这里，提升$[y_i]$可以换成$y_i$的任意其他提升。这由@lem:lcdv-congruence得出：$p^{n - i}$次幂把模$p$的同余改进为模$p^{n - i + 1}$的同余，因子$p^i$其余部分。所以$x$模$p^{n + 1}$的类，等于固定多项式$\sum p^iX_i^{p^{n - i}}$在$y_i$的任意提升处的值。这些多项式是下一节的主题。在其中，元素$x$像数一样相加、相乘，这将迫使我们得到坐标的规律。

::: check chk:lwit-opening
1. 由@eq:lwit-carry计算$[3] + [3]$在$\mathbb{Z}_5$中的进位$c$，并与@fig:lwit-carry比较。
2. 由@eq:lwit-carry说明：当$p$是奇数时，若$b = -a$，则$c = 0$。当$p = 2$时如何？
3. 在$\mathbb{Z}_3$中，数字是$-1, 0, 1$。用这些数字写出$7$和$10$，再相加。
:::
