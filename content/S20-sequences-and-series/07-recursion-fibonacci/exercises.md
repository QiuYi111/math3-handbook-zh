---
title: 练习
---

::: exercise exr:rcs-first-terms {level=1}
写出每个数列的前五项。(a)$a_1 = 3$和$a_{n+1} = 2a_n - 1$；(b)$a_1 = 1$和$a_{n+1} = a_n + 2n$；(c)$a_1 = 1$和$a_{n+1} = \frac{1}{1 + a_n}$。(c)中的分数有什么特点？
:::

::: exercise exr:rcs-to-rule {level=1}
为每个数列给出递推规则和显式公式。(a) 5, 8, 11, 14, ……。(b) 3, 6, 12, 24, ……。(c) 1, 4, 9, 16, ……，规则中只使用加法。
:::

::: exercise exr:rcs-fib-table {level=1}
继续填写@sec:rcs-rabbits到$F_{25}$的表格。然后使用@prop:rcs-sum求出$F_1 + F_2 + \dots + F_{20}$。
:::

::: exercise exr:rcs-backwards {level=1}
反向使用规则$F_{n+2} = F_{n+1} + F_n$计算$F_0, F_{-1}, F_{-2}, \dots, F_{-6}$。比较$F_{-n}$与$F_n$。有什么规律？
:::

::: exercise exr:rcs-stairs-five {level=1}
列出所有用步长为1和2的方式爬5级台阶的方法。验证共有$F_6$种方法，并按第一步的步长排序，如同@prop:rcs-stairs的证明那样。
:::

::: exercise exr:rcs-pond-limit {level=1}
一个水箱里有100升水。每天有10%的水漏出，然后有50升水流入。所以$a_1 = 100$，$a_{n+1} = 0.9a_n + 50$。求不动点、显式公式，以及$a_{10}$（结果保留一位小数）。
:::

::: exercise exr:rcs-lucas {level=1}
卢卡斯数满足$L_1 = 1$、$L_2 = 3$和$L_{n+2} = L_{n+1} + L_n$。写出$L_1$到$L_{10}$。验证当$n = 2$到$6$时，$L_n = F_{n-1} + F_{n+1}$都成立。
:::

::: exercise exr:rcs-odd-sum {level=2}
计算$n = 1, 2, 3, 4$时的$F_1 + F_3 + F_5 + \dots + F_{2n-1}$，并猜测公式。然后用@thm:sig-telescope证明它。使用$F_{2k-1} = F_{2k} - F_{2k-2}$。
:::

::: exercise exr:rcs-even-sum {level=2}
证明 $F_2 + F_4 + \dots + F_{2n} = F_{2n+1} - 1$。使用 @prop:rcs-sum 和 @exr:rcs-odd-sum，或用裂项求和法。
:::

::: exercise exr:rcs-three {level=2}
写出$F_1, F_2, \dots, F_{16}$除以3的余数。证明余数每8项循环一次，并且当且仅当$n$能被4整除时，$F_n$能被3整除。
:::

::: exercise exr:rcs-strings {level=2}
长度为$n$的字符串是由$n$个数字组成的列表，每个数字都是0或1。对$n = 1, 2, 3, 4$，统计长度为$n$且没有两个相邻数字都为1的字符串个数。观察第一位数字，证明这些个数遵循斐波那契规律。这个个数是哪个斐波那契数？
:::

::: exercise exr:rcs-three-steps {level=2}
现在每次可以爬1、2或3级台阶。设$t_n$为爬$n$级台阶的方法数。求$t_1$、$t_2$和$t_3$，给出$t_{n+3}$的递推规则，并计算$t_4$到$t_7$。
:::

::: exercise exr:rcs-dose {level=2}
一位病人每天早晨服用100毫克药物。一天内，身体会清除体内药物的25%。设$a_n$为第$n$天服药后体内药物的质量，因此$a_1 = 100$。给出$a_{n+1}$的规则、不动点以及显式公式。服药多少次后，$a_n$会超过390毫克？
:::

::: exercise exr:rcs-golden-power {level=2}
利用$\phi^2 = \phi + 1$将$\phi^3$、$\phi^4$和$\phi^5$写成形式$a\phi + b$，其中$a$和$b$为整数。证明：若$\phi^n = F_n \phi + F_{n-1}$，则$\phi^{n+1} = F_{n+1}\phi + F_n$。利用此结果计算$\phi^{10}$，结果保留三位小数。
:::

::: exercise exr:rcs-puzzle-two {level=2}
按照@ex:rcs-puzzle的方法剪开$13 \times 13$的正方形，把其中的3和5换成5和8。剪出的几块似乎正好能拼成一个$8 \times 21$的矩形。比较两个面积，并用卡西尼恒等式解释这个差异。是出现了空隙，还是重叠？
:::

::: exercise exr:rcs-gap {level=3}
设 $d_n = F_{n+1} - \phi F_n$。利用 $\phi + \psi = 1$ 和 $\phi\psi = -1$ 证明 $d_{n+1} = \psi d_n$。然后证明对任意 $n \ge 1$，都有 $d_n = \psi^n$。
:::

::: exercise exr:rcs-gcd {level=3}
证明相邻两个斐波那契数$F_n$和$F_{n+1}$没有大于1的公约数。
:::

::: exercise exr:rcs-pell {level=3}
一条长度为$n$的条带用多米诺骨牌和正方形铺满，每个正方形是红色或蓝色。设$p_n$为铺法数。证明$p_1 = 2$、$p_2 = 5$和$p_{n+2} = 2p_{n+1} + p_n$。计算$p_3$到$p_6$。比值$\frac{p_{n+1}}{p_n}$趋近于哪个数？
:::

## 讨论

1. 递推规则和显式公式可以表示同一个数列。什么时候用递推规则更方便，什么时候用公式更方便？想想电子表格和计算器。
2. 人们常说花朵、贝壳和著名建筑中存在黄金比例。你会怎样用尺子和数字来检验这种说法？什么才算是证据？
3. 远早于莱昂纳多，印度就已经知道斐波那契数（见注释）。你认为这些数为什么以他的名字命名？
