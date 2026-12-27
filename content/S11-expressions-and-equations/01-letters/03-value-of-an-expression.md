---
title: 一个表达式的值
---

表达式$3n + 2$像一台机器。一个数输入后，机器将它乘以3，再加2，然后输出一个数。@fig:let-machine把5输入机器：$5 \cdot 3 = 15$，然后$15 + 2 = 17$。

::: figure fig:let-machine {fig=s11-let-machine width=0.6}
表达式$3n + 2$可视为一台具有两步的机器。当$5$输入时，$17$输出：$17$是$3n + 2$在$n = 5$处的值。
:::

::: definition def:let-value (代入与值) {lean="none: a word of school algebra; in Lean the value is a computation"}
把一个字母换成数，叫作**代入**。就是在每个有该字母的位置，都写上这个数。把表达式里的每个字母都换成数再计算，得到的数就是该表达式在这些数下的**值**。
:::

$3n + 2$在$n = 5$中的值是$17$，在$n = 10$中的值是$32$。一个表达式有许多值，每一个数代入后对应一个值。表达式$7$对每一个$n$都有相同的值。

## 用括号代入

代入时，用括号把数括起来写。括号把数连在一起，对负数和幂特别重要。然后按通常的顺序算：括号、乘方、乘除、加减。

::: example ex:let-value-steps (按命名步骤中的值)
求$2a^2 - 3a + 1$在$a = 4$和$a = -2$时的值。

对于$a = 4$：

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (4)^2 - 3 \cdot (4) + 1 && \text{substitute with brackets} \\ &= 2 \cdot 16 - 3 \cdot 4 + 1 && \text{powers first} \\ &= 32 - 12 + 1 && \text{then products} \\ &= 21 && \text{then sums, from left to right} \end{aligned}
$$

对于$a = -2$：

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (-2)^2 - 3 \cdot (-2) + 1 && \text{substitute with brackets} \\ &= 2 \cdot 4 + 6 + 1 && \text{powers and products} \\ &= 15 && \text{then sums} \end{aligned}
$$

遮住每行的右边部分，然后在纸上重新进行这些步骤。
:::

一个表达式可以包含多个字母。那么你需要为每个字母赋予一个数字。

::: example ex:let-two-letters (两个字母)
一个边长为$a$和$b$的矩形的周长是$2a + 2b$。对于$a = 7$和$b = 4$，其值为$2 \cdot 7 + 2 \cdot 4 = 14 + 8 = 22$。对于$a = 2.5$和$b = 1.5$，其值为$5 + 3 = 8$。
:::

## 幂运算优先于乘法运算

在$2n^2$中，幂只属于$n$，不属于$2n$。所以$2n^2$表示$2 \cdot n \cdot n$。要平方$2n$，你写括号：$(2n)^2 = 2n \cdot 2n$。@fig:let-powers展示了$n = 3$的差异。

::: figure fig:let-powers {fig=s11-let-powers width=0.6}
对于$n = 3$：$2n^2$是由两个$9$的小方格组成的，共$18$个。$(2n)^2$是一个边长为$6$的正方形，包含$36$个小方格。
:::

::: pitfall pit:let-digits (3n 不是一组数字。)
对于$n = 5$，$3n$的值是$3 \cdot 5 = 15$，不是$35$。简写形式$3n$隐藏了乘法的符号。代入时要还原符号：$3n = 3 \cdot (5)$。
:::

::: pitfall pit:let-minus-square (负数需要加括号)
对于$x = -3$，$x^2$的值是$(-3)^2 = 9$。如果省略括号写出$-3^2$，运算顺序会先对3进行平方，得到$-9$。务必使用括号代入。
:::

::: pitfall pit:let-equals-chain (等号“=”不是“下一个结果是”。)
要求$n = 5$时$3n + 2$的值，有些学习者写成$3 \cdot 5 = 15 + 2 = 17$。从头读：“$3 \cdot 5$等于$17$”，这是错的。符号“$=$”表示它两边的式子值相等，不是“结果是”的意思。每一步都要写成与前一步相等的新式子：$3 \cdot 5 + 2 = 15 + 2 = 17$。这里的每个“$=$”都是对的。
:::

::: check chk:let-value
1. 求$x = 3$和$x = -1$时的$4x - 7$值。
2. 求$5n^2$和$(5n)^2$在$n = 2$中的值。
3. 求$a = 6$和$b = 3$时$ab - a$的值。
4. 算式$2 \cdot 4 = 8 + 1 = 9$成立吗？请写出正确的写法。
:::
