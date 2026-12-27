---
title: 练习
---

::: exercise exr:logd-compute {level=1}
根据定义计算：$\log_2 64$，$\log_5 \frac{1}{125}$，$\log 10^7$，$\log_4 2$，$\log_9 27$和$\log_{1/2} 16$。
:::

::: exercise exr:logd-forms {level=1}
把每个幂的形式改写为对数形式，把每个对数形式改写为幂的形式：$7^2 = 49$，$2^{-5} = \frac{1}{32}$，$100^{1/2} = 10$，$\log_3 243 = 5$，$\log 0.1 = -1$和$\ln 1 = 0$。
:::

::: exercise exr:logd-solve {level=1}
解各方程：$\log_3 x = 5$，$\log_x 81 = 4$，$\log_2 (x + 1) = 3$，$\log_6 (2x) = 0$和$2^x = 7$。
:::

::: exercise exr:logd-search {level=1}
用计算器，借助@sec:logd-question的搜索，求$3^x = 20$的解，保留两位小数。把结果与计算器上$\frac{\log 20}{\log 3}$的值比较。第八章证明这个商是$\log_3 20$。
:::

::: exercise exr:logd-digits {level=1}
已知$\log 2 \approx 0.30103$、$\log 5 \approx 0.69897$和$\log 7 \approx 0.84510$，求$2^{64}$、$5^{100}$和$7^{20}$的位数。可参考@ex:logd-power-digits。
:::

::: exercise exr:logd-domain {level=1}
给出$y = \log_2 (x + 4)$、$y = \log (5 - x)$和$y = \ln (2x - 6)$的定义域及其垂直渐近线。
:::

::: exercise exr:logd-bounds {level=2}
证明 $2 < \log_3 10 < 2.1$。利用 $3^2 < 10$ 和 $3^{21} = 10\,460\,353\,203$ 以及 @prop:logd-estimate。
:::

::: exercise exr:logd-compare-logs {level=2}
不用计算器，将数字$\log_2 10$、$\log_3 25$和$3$排序。然后将$\log_2 3$、$\log_3 2$和$1$排序。
:::

::: exercise exr:logd-irrational-log2 {level=2}
证明$\log 2$不是分数。依照@prop:logd-irrational的证明过程。
:::

::: exercise exr:logd-irrational-more {level=2}
证明$\log_2 5$和$\log_3 2$不是分数。$\log_4 8$是分数吗？
:::

::: exercise exr:logd-slope-three {level=2}
对$b = 3$和$k = 10$使用@prop:logd-slope。计算$h$，并给出$y = 3^x$从$(0, 1)$到$(h, 3^h)$的弦的斜率区间。用计算器检验。$y = 10^x$在$(0, 1)$处的斜率是多少？
:::

::: exercise exr:logd-inverse {level=2}
设 $f(x) = 3 \cdot 2^x - 1$。求 $f$的取值范围。求反函数 $f^{-1}$及其定义域，并验证 $f\left(f^{-1}(y)\right) = y$。
:::

::: exercise exr:logd-bacteria {level=2}
细菌群体每20分钟翻倍。经过多少分钟时，其数量变为原来的1000倍？用对数表示答案，并用$2^9 < 1000 < 2^{10}$将其夹在两个整数分钟之间。
:::

::: exercise exr:logd-first-digit {level=3}
设$n \ge 1$是整数，设$f$是$\log n$的小数部分，于是$\log n = k + f$，其中$k$是整数，$0 \le f < 1$。证明$n$的首位数字是满足$\log d \le f < \log (d + 1)$的数字$d$。利用这一结论和$\log 2^{100} = 30.103$，求$2^{100}$的首位数字。
:::

::: exercise exr:logd-not-power {level=3}
设$n \ge 2$为一个整数。证明$\log_2 n$是分数当且仅当$n$是2的幂。
:::

::: exercise exr:logd-slower {level=3}
证明对每个$x > 0$，都有$\log_2 x < x$。先对每个实数$x$证明$2^x > x$，对$x$的整数部分用伯努利不等式。
:::

## 谈谈它

1. 朋友说：“对数是一个幂。” 这说法正确吗？ 请用例子$\log_2 8 = 3$说明幂与指数之间的区别。
2. 为什么计算器有$\log$按钮和$\ln$按钮，却没有为每种底数都设按钮？如果没有底数为7的按钮，你会怎么求$\log_7 100$？
3. 地震、声音的响度和水的酸度都用常用对数来计量。请找一种这样的计量标准，并说明它上面增加1表示什么。
4. 项目：列出满足$(p, q)$与$q \le 60$的数对，使得$3^q$和$2^p$接近。哪些分数$\frac{p}{q}$最接近$\log_2 3$？解释为何音乐使用12个音符，以及为何某些音乐理论将八度分为53个音步。
