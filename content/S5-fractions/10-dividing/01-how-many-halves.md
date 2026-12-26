---
title: 3里面有多少个二分之一？
---

对整数来说，$12 \div 3$可以表示“12里面有多少个3？”也就是数一数12里有几组3，得到4组。除以分数时，我们用到的就是这个意思。

## 数一数跳跃的次数

3里面有多少个二分之一？看@fig:fdiv-halves-line。我们从0开始，每次跳$\frac{1}{2}$。数一数跳多少次才能到3。

::: figure fig:fdiv-halves-line {fig=s5-div-halves-line width=0.95}
从0跳到3，每次跳$\frac{1}{2}$。一共有6次跳跃。
:::

一共有6次跳跃。所以$3 \div \frac{1}{2} = 6$。每个整体有2个二分之一，有3个整体，所以有$3 \times 2 = 6$个二分之一。

## 数一数份数

2里面有多少个三分之一？看@fig:fdiv-thirds-strips。两个整体每个都平均分成三份，一共分成6份。所以$2 \div \frac{1}{3} = 6$。

::: figure fig:fdiv-thirds-strips {fig=s5-div-thirds-strips width=0.85}
两个整体每个都平均分成三份。2里面有6个三分之一。
:::

每个整体有3个三分之一。两个整体有$2 \times 3 = 6$个三分之一。

::: proposition prop:fdiv-whole-by-unit (整数除以单位分数)
对于整数$n$和$b$，其中$b$不为0，$n \div \frac{1}{b} = n \times b$。
:::

::: proof (为什么这样做)
$n \div \frac{1}{b}$问的是$n$里面有多少个大小为$\frac{1}{b}$的部分。一个整体就是$b$个大小为$\frac{1}{b}$的部分，如@fig:fdiv-thirds-strips所示。所以$n$个整体就是$n \times b$个这样的部分。
:::

::: example ex:fdiv-four-by-fifth (几杯果汁)
一瓶有4升果汁。一个杯子装$\frac{1}{5}$升。小金能倒满几杯？每升能倒满5杯。所以4升能倒满$4 \div \frac{1}{5} = 4 \times 5 = 20$杯。
:::

::: example ex:fdiv-ribbon-quarters (丝带段数)
本有6米丝带。他把丝带剪成每段$\frac{1}{4}$米。他得到几段？每米有4个四分之一米，所以是$6 \div \frac{1}{4} = 6 \times 4 = 24$段。
:::

## 除法可以得出更大的数

用整数来算，$12 \div 3$比12小。但$3 \div \frac{1}{2}$比3大。为什么？当我们除以一个小于1的数时，我们是在数小份，而一个整体里能装下很多小份。份越小，份数就越多。

::: pitfall pit:fdiv-half-not-two (除以二分之一不是除以2)
有些人会写成$3 \div \frac{1}{2} = 1\frac{1}{2}$。那其实是$3 \div 2$，也就是3的一半。“除以$\frac{1}{2}$”问的是3里面有多少个二分之一。“除以2”问的是把整体平均分成2份后每份是多少。这是两个不同的问题。
:::

::: check chk:fdiv-how-many
1. 2里面有多少个四分之一？画一条数轴。
2. 求$5 \div \frac{1}{3}$。
3. $6 \div \frac{1}{2}$和$6 \div 2$，哪一个更大？为什么？
:::
