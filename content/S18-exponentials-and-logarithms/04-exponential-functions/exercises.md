---
title: 练习
---

::: exercise exr:expf-which {level=1}
哪些函数是指数函数？给出每一个函数的底数。

(a) $y = 7^x$ (b) $y = x^7$ (c) $y = \left(\frac{1}{3}\right)^x$ (d) $y = 2^{-x}$ (e) $y = \pi^x$ (f) $y = (-3)^x$ (g) $y = 1^x$
:::

::: exercise exr:expf-values {level=1}
设$f(x) = 4^x$。计算$f(-2)$、$f\left(-\frac{1}{2}\right)$、$f(0)$、$f\left(\frac{1}{2}\right)$和$f\left(\frac{3}{2}\right)$。然后不用重新计算，直接写出$g(x) = \left(\frac{1}{4}\right)^x$的相同值。
:::

::: exercise exr:expf-moves {level=1}
给出每个图形的渐近线、值域和$y$截距。

(a) $y = 2^x + 3$ (b) $y = 5 - 3^x$ (c) $y = -2^{x + 1}$ (d) $y = \left(\frac{1}{2}\right)^x - 4$
:::

::: exercise exr:expf-through {level=1}
求经过这两个点的曲线$y = a \cdot b^x$。

(a) $(0, 3)$ 和 $(2, 12)$ (b) $(1, 10)$ 和 $(3, 2.5)$ (c) $(-1, \frac{1}{2})$ 和 $(2, 32)$
:::

::: exercise exr:expf-percent {level=1}
写出一个指数模型，并给出5年后的值。

（a）某价格从400起，每年上涨4%。（b）面积为50$\text{km}^2$的湖泊每年缩小6%。
:::

::: exercise exr:expf-tables {level=1}
判断每个表格符合线性模型还是指数模型，并给出该模型。

| $t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P$ | 80 | 60 | 45 | 33.75 | 25.3125 |
| $R$ | 80 | 65 | 50 | 35 | 20 |
:::

::: exercise exr:expf-shift {level=2}
（a）把$8 \cdot 2^x$写成$2^{x + h}$的形式。（b）把$3^{x - 2}$写成$a \cdot 3^x$的形式。（c）说明$y = 4 \cdot 2^x$的图像是$y = 2^x$的图像向左平移2个单位得到的。
:::

::: exercise exr:expf-stretch {level=2}
（a）说明$y = 9^x$的图像是$y = 3^x$的图像横向压缩为原来的因子2。（b）哪个横向伸缩把$y = 2^x$的图像变成$y = 8^x$的图像？（c）哪个横向伸缩把它变成$y = \sqrt{2}^{\,x}$的图像？
:::

::: exercise exr:expf-gap {level=2}
（a）用@prop:expf-left找出一个整数$n$，使得对所有$x \le -n$都有$2^x < 0.001$。然后找出满足条件的最小整数$n$。（b）用底数为$\frac{10}{9}$的@prop:expf-left找出一个整数$n$，使得对所有$x \ge n$都有$0.9^x < 0.01$。用计算器可得到满足条件的最小$n$，请把它找出来。
:::

::: exercise exr:expf-halving {level=2}
用@thm:expf-range的二分法，把$2^x = 10$的解锁定在宽度为$\frac{1}{8}$的区间内。从$[3, 4]$开始，用计算器计算幂。
:::

::: exercise exr:expf-colony {level=2}
某种群在3小时后有1200个细胞，5小时后有4800个。求指数模型、初始细胞数，以及该种群达到19200个细胞时的时间。
:::

::: exercise exr:expf-cube {level=2}
用梯子证明，对每一个整数$n \ge 10$，$2^n > n^3$都成立。
:::

::: exercise exr:expf-paper {level=2}
一张纸厚0.1毫米。折叠$x$次后，厚度为$0.1 \cdot 2^x$毫米。折叠多少次后厚度超过1米？超过100千米呢？真实的纸最多只能折叠约7或8次。模型中的哪一部分失效了？
:::

::: exercise exr:expf-world {level=2}
1950年世界人口约为25亿，1987年约为50亿。求通过这两个数据的指数模型，其中$t$表示1950年后经过的年数。该模型对2022年的预测值是多少？2022年的实际人口约为80亿。这说明了什么？
:::

::: exercise exr:expf-three {level=3}
设$x_1$、$x_2 = x_1 + d$和$x_3 = x_1 + 2d$等距，且$d \ne 0$，并设$y_1$、$y_2$、$y_3$为正数。证明：$y = a \cdot b^x$型曲线经过三个点$(x_i, y_i)$，当且仅当$y_2^2 = y_1 y_3$。
:::

::: exercise exr:expf-near-four {level=3}
不使用计算器，证明：对每一个满足$4.75 \le x \le 5$的$x$，都有$2^x > x^2$。利用$2^{4.75} = 16 \cdot 2^{3/4}$。
:::

::: exercise exr:expf-slow {level=3}
找出一个整数$N$，使得对所有$n \ge N$都有$1.5^n > n^2$，并用梯子法证明。
:::

## 讨论一下

1. 本说：“函数$2^x$的图像一定会在很远的左侧触及$x$轴，因为它离得那么近。”你怎样说服他并非如此？
2. 报纸写道，房价“呈指数增长”。要验证这一说法，你需要哪些数据？在相同的数据中，线性增长会呈现什么样子？
3. 项目。把热水倒入杯中，每2分钟测一次水温，持续30分钟。从每个值中减去室温。这些差值符合指数模型吗？求出它2分钟的衰减因子。
