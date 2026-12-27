---
title: 除法抵消乘法
---

兰兰有12个负计数器。她把它们平均分成3组。每组得到4个负计数器，所以每组的值是$-4$，如@fig:idv-share所示。3组$-4$合起来是$-12$。所以，把$-12$平均分成3份，每份是$-4$。

::: figure fig:idv-share {fig=s10-idv-share width=0.7}
将十二个负计数器平均分成3组。每组的值是$-4$，所以$(-12) \div 3 = -4$。
:::

把数平均分成几组，是除以一个整数时做的事。可是如果要分成$-3$组，平均分就没有意义了。有一个更好的想法对所有数都适用：除法是乘法的逆运算。在以前的书中，$12 \div 3 = 4$，因为$4 \times 3 = 12$。现在所有的数仍然这样理解除法。

::: definition def:idv-quotient (商) {lean="none: the school meaning of a / b as the missing factor; Mathlib defines division on Rat as multiplication by the inverse"}
对于两个数$a$和$b$，当$b$不为0时，商$a \div b$就是满足$c \times b = a$的数$c$。
:::

所以，求$a \div b$时，可以问：“什么数乘以$b$等于$a$？”求$(-12) \div 3$时，就问：“什么数乘以3等于$-12$？”由第5章可知，$(-4) \times 3 = -12$，所以$(-12) \div 3 = -4$。

定义说“这个数是$c$”。两个不同的数都能满足吗？下一个命题表明，当$b$不等于0时，这种情况不会发生。

::: proposition prop:idv-one-quotient (仅有一个商)
设$b$是一个非零数。若$c \times b = a$且$d \times b = a$，则$c = d$。
:::

::: proof
假设$c$和$d$不同。则$c - d$不等于0。由分配律，得$(c - d) \times b = c \times b - d \times b = a - a = 0$。但$c - d$和$b$均不为0。由第五章可知，它们乘积的大小是两个正数的乘积，即$\lvert c - d \rvert \times \lvert b \rvert$，且该值不为0。这产生矛盾。所以$c = d$。
:::

一个乘法算式可以得出两个除法算式。由$(-4) \times 3 = -12$得$(-12) \div 3 = -4$。根据交换律，$3 \times (-4) = -12$也成立，所以$(-12) \div (-4) = 3$。@fig:idv-family展示了这组三个算式。

::: figure fig:idv-family {fig=s10-idv-family width=0.65}
一组三个算式。用顶部的积$-12$，除以底部的一个因数，就得到底部的另一个因数。
:::

::: example ex:idv-quotient (积的商)
1. $(-15) \div 5 = -3$，因为 $(-3) \times 5 = -15$。
2. $15 \div (-5) = -3$，因为 $(-3) \times (-5) = 15$。
3. $(-15) \div (-5) = 3$，因为 $3 \times (-5) = -15$。
4. $0 \div (-5) = 0$，因为 $0 \times (-5) = 0$。
5. $(-7) \div 2 = -3.5$，因为$(-3.5) \times 2 = -7$。两个整数的商不一定是整数。
:::

::: example ex:idv-quotient-non (一个反例)
本写下了$(-12) \div 3 = 4$，因为$12 \div 3 = 4$。他通过乘法验证：$4 \times 3 = 12$。但他需要的是$-12$，而不是12。所以4不是商。正确的商是$-4$，且$(-4) \times 3 = -12$。
:::

## 方法：提出乘法问题

::: example ex:idv-method-check (通过乘回去求商)
求 $(-35) \div 7$。

第一步：写出乘法问题：“什么乘以7等于$-35$？”

步骤2：求大小。去掉符号后，$5 \times 7 = 35$。所以答案是5或$-5$。

第3步：确定符号。$5 \times 7 = 35$，但$(-5) \times 7 = -35$。所以答案是$-5$。

第4步：写出商并验算：$(-35) \div 7 = -5$，因为$(-5) \times 7 = -35$。
:::

::: pitfall pit:idv-order (数的顺序很重要)
乘法中，顺序不会改变积。除法中，顺序很重要。$(-12) \div 3 = -4$，但$3 \div (-12) = -0.25$，因为$(-0.25) \times (-12) = 3$。始终问：“哪个数乘以第二个数得到第一个数？”
:::

::: check chk:idv-division-undoes-multiplication
1. 求 $(-24) \div 6$，并通过乘法验证。
2. 由事实$(-9) \times 5 = -45$，写出两个除法算式。
3. 兰兰说 $(-20) \div 4 = 5$。用乘法说明她错了。
4. 求 $(-9) \div 2$ 和 $2 \div (-8)$。
:::
