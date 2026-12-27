---
title: 天平法
---

第五章把方程表示成水平的天平。左盘放左边，右盘放右边。方程$3x + 5 = 20$是一个天平，左边有三个盒子$x$和5个单位，右边有20个单位。每个盒子装同样多的未知单位。@fig:und-balance-one显示了第一步：从两盘各取走5个单位。两盘减少的一样多，所以天平仍然水平。

::: figure fig:und-balance-one {fig=s11-und-balance-one width=0.8}
(a) $3x + 5 = 20$的水平天平，两盘各划去5个单位。(b) 剩下的部分：三个盒子对15个单位，仍然水平。
:::

现在三个盒子平衡了15个单位。@fig:und-balance-two展示了第二步。把每个托盘分成三个相等的份额，各保留一份。一个盒子平衡5个单位。

::: figure fig:und-balance-two {fig=s11-und-balance-two width=0.8}
(a) 三个盒子与15个单位平衡。(b) 两边各取三分之一：一个盒子与5个单位平衡，所以$x = 5$。
:::

这些平衡步骤与上一节的机器步骤相同。平衡的道理说明了为什么每一步都必须同时改动两个托盘：只有当两个托盘发生相同的变化时，天平才能保持水平。

## 把步骤排成一列

我们把每个新方程写在上一行的下面，让等号对齐成一列。在每行旁边，写出你对两边所做的运算。这份记录能让读者看懂你的推导过程，也能发现错误。

::: example ex:und-column (一列步骤)
解 $5x - 3 = 27$。

$$
\begin{aligned} 5x - 3 &= 27 && \text{the equation} \\ 5x - 3 + 3 &= 27 + 3 && \text{add 3 to both sides} \\ 5x &= 30 && \text{compute both sides} \\ \frac{5x}{5} &= \frac{30}{5} && \text{divide both sides by 5} \\ x &= 6 && \text{compute both sides} \end{aligned}
$$

检验：$5 \cdot 6 - 3 = 30 - 3 = 27$。当你对步骤有把握时，可以省略显示步骤的行，只写出结果。
:::

::: pitfall pit:und-one-side (只在一边做一步)
从$3x + 5 = 20$出发，有些学生从左边减去5，写出$3x = 20$。右边没有变，所以天平倾斜了。@fig:und-one-side画出了$x = 5$的情况：左边托盘现在是15，右边托盘是20。新方程的解变了。每一步都要对两边同时做。
:::

::: figure fig:und-one-side {fig=s11-und-one-side width=0.8}
（a）$3x + 5 = 20$的平衡状态。（b）只从左边托盘取走5个单位：当$x = 5$时，左边托盘是15，右边托盘是20，所以天平倾斜了。
:::

## 答案是负数

方程的答案可以是负数，步骤是一样的。在$x + 9 = 4$中，从$x$向右跳9落在4上，所以$x$在4左边9个单位处。@fig:und-neg-line画出了这两次跳跃。

::: figure fig:und-neg-line {fig=s11-und-neg-line width=0.7}
从$x$向右跳9落在4上。从4向左跳9的虚线箭头落在$x = -5$。
:::

::: example ex:und-negative (小于零的答案)
解$x + 9 = 4$、$-2x = 10$和$7 - x = 3$。

$$
\begin{aligned} x + 9 &= 4 && \text{the equation} \\ x &= -5 && \text{subtract 9 from both sides} \end{aligned}
$$

检查：$-5 + 9 = 4$.

$$
\begin{aligned} -2x &= 10 && \text{the equation} \\ x &= -5 && \text{divide both sides by } -2 \end{aligned}
$$

检查：$-2 \cdot (-5) = 10$.

在$7 - x = 3$中，未知数是减去的。先在两边同时加上$x$，让未知数的符号变为加号。

$$
\begin{aligned} 7 - x &= 3 && \text{the equation} \\ 7 &= 3 + x && \text{add } x \text{ to both sides} \\ 4 &= x && \text{subtract 3 from both sides} \end{aligned}
$$

检验：$7 - 4 = 3$。最后一行$4 = x$与$x = 4$的意思相同。
:::

用盒子和单位表示的天平画不出$x = -5$，因为托盘里不能放比0个还少的单位。数轴和第五章中的移动步骤对任何数都适用。所以答案是负数时，步骤仍然一样。

## 分数作为答案

答案也可以是分数。在$4x + 1 = 7$中，两边都减去1：$4x = 6$。四份相等的部分合起来是6，所以每份是$\frac{6}{4} = \frac{3}{2}$。@fig:und-fraction-bar把6个单位分成了四等份。

::: figure fig:und-fraction-bar {fig=s11-und-fraction-bar width=0.6}
（a）四份$x$再加1合起来是7，所以四份合起来是6。（b）把6个单位分成四等份：每份是$\frac{3}{2}$。
:::

::: example ex:und-fraction (答案是分数)
解$4x + 1 = 7$。

$$
\begin{aligned} 4x + 1 &= 7 && \text{the equation} \\ 4x &= 6 && \text{subtract 1 from both sides} \\ x &= \frac{3}{2} && \text{divide both sides by 4} \end{aligned}
$$

检验：$4 \cdot \frac{3}{2} + 1 = 6 + 1 = 7$。答案$\frac{3}{2}$与$1.5$是同一个数。
:::

::: pitfall pit:und-one-term (只除了一项)
从$3x + 6 = 12$出发，有些学生除以3，写出$x + 6 = 4$。他们除的是$3x$，没有除$6$。要把一边除以3，就要把这一边的每一项都除以3。@fig:und-groups把每边的各项分成三个相等的组。左边每组是$x + 2$，右边每组是4。所以$x + 2 = 4$，进而$x = 2$。检验：$3 \cdot 2 + 6 = 12$。错的那一行$x + 6 = 4$得到$x = -2$，而$3 \cdot (-2) + 6 = 0$，不等于12。
:::

::: figure fig:und-groups {fig=s11-und-groups width=0.7}
$3x + 6 = 12$的方块在每边分成三个相等的组。左边每组有$x$和2个单位，右边每组有4个单位。
:::

更稳妥的顺序和上一节一样：先减去6，再除以3。这样只要除一项。

::: check chk:und-balance
1. 解$6x + 4 = 40$，把步骤写成一列。
2. 解$x + 12 = 5$和$-3x = 21$。
3. 解$2x + 3 = 6$。用分数表示答案。
4. 有学生先写出$4x + 8 = 20$，再写出$x + 8 = 5$。错在哪里？解这个方程。
:::
