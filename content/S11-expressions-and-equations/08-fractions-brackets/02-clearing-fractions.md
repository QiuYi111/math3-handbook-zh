---
title: 去分母
---

一个数的三分之一和这个数的四分之一合起来是7。方程是$\frac{x}{3} + \frac{x}{4} = 7$。@fig:fra-bar-thirds用条形图表示它。将条形$x$平均分成12份，因为12是3和4的公倍数。条形的三分之一是4份，四分之一是3份。它们合起来是7份，共等于7，所以每份是1。这个数是12。

::: figure fig:fra-bar-thirds {fig=s11-fra-bar-thirds width=0.8}
把条形$x$平均分成12份。粗线把它分成三等份。三分之一是4份，四分之一是3份，所以$\frac{x}{3} + \frac{x}{4}$是7份。这7份是7，所以一份是1，$x = 12$。
:::

条块的大小为$\frac{x}{12}$。以十二分之一为单位计数，相当于乘以12。用方程来完成：将等式两边同时乘以12。每个分数都变成$x$的整数倍，如@fig:fra-times12所示。

::: figure fig:fra-times12 {fig=s11-fra-times12 width=0.6}
将$\frac{x}{3} + \frac{x}{4} = 7$中的每一项乘以12。于是$12 \cdot \frac{x}{3} = 4x$，$12 \cdot \frac{x}{4} = 3x$，$12 \cdot 7 = 84$。新方程中没有分数。
:::

新方程是$4x + 3x = 84$，所以$7x = 84$，于是$x = 12$。方程两边同乘一个不为0的数，得到等价方程，所以解不变。

::: definition def:fra-clear (去分母) {lean="none: a name for a step; the fact behind it is that multiplying both sides by a nonzero number gives an equivalent equation"}
**去分母**是指将方程的两边同时乘以所有分母的公倍数。你需要将两边的所有项都乘上这个数。得到的新方程没有分数，且解与原方程相同。
:::

任何公倍数都可以使用，但最小公倍数能保持数值较小。对于$\frac{x}{3} + \frac{x}{4} = 7$，你也可以乘以24。这样得到$8x + 6x = 168$，然后再得到$x = 12$。

::: example ex:fra-clear (先通分，再展开，最后求解)
解$\frac{x + 1}{2} - \frac{x}{5} = 2$。

分母是 2 和 5。它们的最小公倍数是 10。

$$
\begin{aligned} \frac{x + 1}{2} - \frac{x}{5} &= 2 && \text{the equation} \\ 5(x + 1) - 2x &= 20 && \text{multiply every term by } 10 \\ 5x + 5 - 2x &= 20 && \text{expand the bracket} \\ 3x + 5 &= 20 && \text{collect like terms} \\ 3x &= 15 && \text{take away } 5 \\ x &= 5 && \text{divide by } 3 \end{aligned}
$$

验算：$\frac{5 + 1}{2} - \frac{5}{5} = 3 - 1 = 2$。
:::

## 每一项，包括整数项

去分母时，你要把方程两边都乘同一个数，而每一边都是几项的和。所以每一项都要乘，包括不含分数的项。@fig:fra-every-term用$\frac{x}{2} + 3 = 5$说明了这一点。左边乘2后是$x + 6$，右边乘2后是10。

::: figure fig:fra-every-term {fig=s11-fra-every-term width=0.85}
(a) $\frac{x}{2} + 3 = 5$的两边用条形表示。(b) 每边各两份。左边乘2后是$x + 6$，不是$x + 3$。右边乘2后是$10$。
:::

::: pitfall pit:fra-every-term (每一项都要乘)
为了解$\frac{x}{2} + 3 = 5$，一些学生将分数乘以2，却忘了3。他们写出$x + 3 = 10$，得到$x = 7$。验算：$\frac{7}{2} + 3 = 6.5$，不是5。正确的方程是$x + 6 = 10$，所以$x = 4$。验算：$2 + 3 = 5$。
:::

## 分数线相当于括号

$\frac{x + 1}{2}$是分子$x + 1$的一半。分数线相当于把分子括起来：$\frac{x + 1}{2} = \frac{1}{2}(x + 1)$。它不是$\frac{x}{2} + 1$。@fig:fra-numerator在$x = 6$时比较了这两个式子。

::: figure fig:fra-numerator {fig=s11-fra-numerator width=0.7}
对于$x = 6$，条形$x + 1$的一半是$\frac{7}{2}$。条形$\frac{x}{2} + 1$是$3 + 1 = 4$。两个表达式值不同。
:::

去分母时，要保留括号。将$\frac{x - 3}{3}$乘以6，得到$2(x - 3)$，也就是$2x - 6$。

::: pitfall pit:fra-numerator (保留分子的括号)
在$\frac{x}{2} - \frac{x - 3}{3} = 1$中，乘以6。第二项变为$-2(x - 3) = -2x + 6$。如果去掉括号并写成$-2x - 3$，或$-2x - 6$，答案是错误的。必须先写括号，再展开。正确的方程是$3x - 2x + 6 = 6$，所以$x = 0$。检验：$0 - \frac{-3}{3} = 1$。
:::

## 方程，不是表达式

你可以将等式两边同时乘以某个数，因为等式两边都会以相同的方式发生变化。你不能将一个代数式乘以某个数并保持其值不变。

::: example ex:fra-not-expression (不是表达式)
表达式$\frac{x}{3} + 2$在$x = 3$时的值是3。如果你“去分母”，写成$x + 6$，那么它在$x = 3$时的值是9。表达式$\frac{x}{3} + 2$和$x + 6$不等价。要化简含分数的表达式，就把它写成一个分母的形式：$\frac{x}{3} + 2 = \frac{x + 6}{3}$。
:::

::: check chk:fra-clear
1. 解$\frac{x}{2} + \frac{x}{5} = 14$。
2. 解$\frac{x}{3} - 1 = \frac{x}{4}$。
3. 解$\frac{x - 4}{3} = 2$。分子外的括号会怎样？
:::
