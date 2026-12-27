---
title: 两步方程
---

在方程$3x + 5 = 20$中，对$x$做了两步：先把$x$乘以3，再加上5，结果是20。@fig:und-machine把这两步画成机器。上一行是正向计算。下一行往回算，从20回到$x$。

::: figure fig:und-machine {fig=s11-und-machine width=0.6}
(a) 正向：$x$进入“乘3”，再进入“加5”，输出20。(b) 反向：20先进入“减5”，再进入“除以3”，输出5。(c) 同样的过程写在一行。
:::

往回算时，先撤销最后一步。想想鞋子和袜子：早上先穿袜子，再穿鞋；晚上先脱鞋，再脱袜子。方程也是一样：最后做的一步，最先撤销。

::: algorithm alg:und-two-step (解一个两步方程)
1. 找出对未知数所进行的操作步骤，并按顺序列出。使用运算顺序。
2. 撤销最后一步：在两边做它的逆运算。
3. 用同样的方法撤销它的前一步。
4. 检验第一个方程的答案。
:::

算法中的每一步，都是在两边加上同一个数，或两边乘以同一个非零数。由@thm:bal-moves可知，每一步都不改变解集。所以最后得到的$x = 5$，与原方程的解相同。

::: example ex:und-two-step (解方程3x + 5 = 20)
正向的步骤是“乘3”，然后“加5”。先撤销“加5”。

$$
\begin{aligned} 3x + 5 &= 20 && \text{the equation} \\ 3x &= 15 && \text{subtract 5 from both sides} \\ x &= 5 && \text{divide both sides by 3} \end{aligned}
$$

检验：$3 \cdot 5 + 5 = 15 + 5 = 20$。
:::

条形图显示同样的两步。在@fig:und-bar-two中，三个相等的部分和一个5合起来是20。去掉5，三个部分合起来是15。把15平均分成三个相等的部分，每部分是5。

::: figure fig:und-bar-two {fig=s11-und-bar-two width=0.55}
(a) 三个部分$x$和一个部分$5$合起来是$20$。(b) 没有这个$5$，三个部分合起来是$15$。(c) $15$平均分成三份，其中一份是$5$。
:::

::: example ex:und-two-step-minus (解方程2x - 7 = 15)
正向的步骤是“乘2”，然后“减7”。先撤销“减7”。

$$
\begin{aligned} 2x - 7 &= 15 && \text{the equation} \\ 2x &= 22 && \text{add 7 to both sides} \\ x &= 11 && \text{divide both sides by 2} \end{aligned}
$$

检验：$2 \cdot 11 - 7 = 22 - 7 = 15$。
:::

::: example ex:und-two-step-divide (解方程x/4 + 3 = 8)
正向的步骤是“除以4”，然后“加3”。先撤销“加3”。

$$
\begin{aligned} \frac{x}{4} + 3 &= 8 && \text{the equation} \\ \frac{x}{4} &= 5 && \text{subtract 3 from both sides} \\ x &= 20 && \text{multiply both sides by 4} \end{aligned}
$$

检验：$20 \div 4 + 3 = 5 + 3 = 8$。
:::

## 括号改变运算顺序

括号告诉你哪一步先做。在$\frac{x + 3}{2} = 9$中，分数线就像包围$x + 3$的括号。所以正向的步骤是先“加3”，再“除以2”。现在除法是最后一步，要先撤销它。

::: example ex:und-brackets (解方程(x + 3)/2 = 9)
$$
\begin{aligned} \frac{x + 3}{2} &= 9 && \text{the equation} \\ x + 3 &= 18 && \text{multiply both sides by 2} \\ x &= 15 && \text{subtract 3 from both sides} \end{aligned}
$$

检验：$(15 + 3) \div 2 = 18 \div 2 = 9$。
:::

::: example ex:und-not-two-step (反例：未知数在两边)
方程$3x + 5 = x + 9$的两边都有未知数。没有哪一行机器能把$x$变成已知的数，所以不能从已知的数一步一步倒推。第七章将介绍怎样解这类方程。
:::

::: pitfall pit:und-order (逆转顺序错误)
解$3x + 5 = 20$时，有的学生先除以3：$20 \div 3 = \frac{20}{3}$，再$\frac{20}{3} - 5 = \frac{5}{3}$。这样做是在撤销最后一步之前就撤销了第一步。@fig:und-order比较了两种顺序。只有正确的顺序能通过检验。
:::

::: figure fig:und-order {fig=s11-und-order width=0.75}
(a) 先减5，再除以3：答案5代入检验得20。(b) 先除以3，再减5：答案$\frac{5}{3}$代入检验得10，而不是20。
:::

::: check chk:und-two-step
1. 解方程$4x + 1 = 29$。
2. 解方程$5x - 12 = 23$。
3. 解方程$\frac{x}{3} - 2 = 4$。
4. 在$\frac{x - 6}{5} = 2$中，首先要撤销哪一步？解这个方程。
:::
