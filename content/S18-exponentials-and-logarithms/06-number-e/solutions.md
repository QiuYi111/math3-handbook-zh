---
title: 答案与解法
---

## 自测

::: answer chk:enum-more-often
1. $a_3 = \frac{64}{27} \approx 2.370$.
2. 四分之一对应的因子是$1.01$，所以金额是$5000 \cdot 1.01^4 \approx 5203.02$。
3. $\left(\frac34\right)^2 = 0.5625$，$1 + 2 \cdot \left(-\frac14\right) = 0.5$。所以$0.5625 > 0.5$。
4. 哪个更大：@prop:enum-rise取$n = 100$，得到$a_{99} < a_{100}$。
:::

::: answer chk:enum-limit
1. $b_4 = \frac{3125}{1024} \approx 3.052$. 所以 $e < 3.052$.
2. $2.594 < e < 2.853$，一个宽度为$0.259$的区间。
3. $a_{1000} \approx 2.7169$，并且$e > a_{1000} > 2.7$。
4. $\frac3n \le 0.0001$对于$n \ge 30\,000$。所以$n = 30\,000$成立。
:::

::: answer chk:enum-continuous
1. $2000 e^{0.12} \approx 2254.99$.
2. 一年的增长因子是$e^{0.1} \approx 1.105\,17$，所以利率约为 10.517 %。
3. $\frac{0.5}{n} = \frac{1}{2n} = \frac1m$和$n = \frac{m}{2}$，所以金额是$a_m^{0.5}$。
4. 每月：$1.005^{12} \approx 1.061\,68$。连续复利：$e^{0.059} \approx 1.060\,78$。6% 的优惠更有利。
:::

::: answer chk:enum-natural-exp
1. $2^{0.5} < e^{0.5} < 3^{0.5}$，因为$2 < e < 3$和$0.5 > 0$。$x = -1$的情况则相反：$3^{-1} < e^{-1} < 2^{-1}$。
2. $1.2 < e^{0.2} < \frac{1}{0.8} = 1.25$。计算器给出的结果是$1.2214$。
3. $\frac{e - 1}{1} \approx 1.718$，大于1。
4. $y = 1 + x$。在$x = 1$处，这条直线的高度为 2，而$e > 2$。
:::

::: answer chk:enum-series
1. $5! = 120$，$6! = 720$和$\frac{8!}{6!} = 7 \cdot 8 = 56$。
2. $a_4 = 1 + 1 + \frac12 \cdot \frac34 + \frac16 \cdot \frac34 \cdot \frac24 + \frac{1}{24} \cdot \frac34 \cdot \frac24 \cdot \frac14 = 2 + \frac38 + \frac{1}{16} + \frac{1}{256} = \frac{625}{256}$.
3. $s_5 = \frac{163}{60} \approx 2.716\,67$。取$\frac{1}{5! \cdot 5} = \frac{1}{600}$，得到$2.716\,66 < e \le \frac{1631}{600} \approx 2.718\,33$。
4. 对于$k \ge 2$，该项是$\frac{1}{k!}$个因子$1 - \frac{i}{n}$，且每个因子都小于1。
:::

## 练习题

::: solution exr:enum-table
$a_5 \approx 2.488$、$b_5 \approx 2.986$、$a_6 \approx 2.522$和$b_6 \approx 2.942$。所以$2.522 < e < 2.942$，而$n = 6$的区间是较短的那个。
:::

::: solution exr:enum-daily
$\left(1 + \frac{1}{365}\right)^{365} \approx 2.714\,57$，比$e$约少$0.0037$。
:::

::: solution exr:enum-three-banks
季度复利：$2500 \cdot 1.02^{12} \approx 3170.60$。月度复利：$2500 \left(1 + \frac{0.08}{12}\right)^{36} \approx 3175.59$。连续复利：$2500 e^{0.24} \approx 3178.12$。
:::

::: solution exr:enum-powers
$2^{1.5} \approx 2.828 < e^{1.5} \approx 4.482 < 3^{1.5} \approx 5.196$，但$3^{-2} \approx 0.111 < e^{-2} \approx 0.135 < 2^{-2} = 0.25$。若$0 < a < c$，则由@prop:rexp-base-order，当$x > 0$时$a^x < c^x$，当$x < 0$时顺序相反。
:::

::: solution exr:enum-factorials
$7! = 5040$ 和 $s_7 \approx 2.718\,254$。由 $\frac{1}{5040 \cdot 7} \approx 0.000\,028$，得 $2.718\,253 < e < 2.718\,283$。
:::

::: solution exr:enum-present
$5000 e^{-0.18} \approx 4176.35$.
:::

::: solution exr:enum-offers
7%; $e^{0.068} - 1 \approx 7.037$%; $\left(1 + \frac{0.069}{12}\right)^{12} - 1 \approx 7.122$%. 月度优惠方案最佳。
:::

::: solution exr:enum-chord-bounds
$1.5 < e^{0.5} < 2$、$1.25 < e^{0.25} < 1.334$和$1.1 < e^{0.1} < 1.112$。计算器给出$1.6487$、$1.2840$和$1.1052$。
:::

::: solution exr:enum-any-rate
商是$\frac{(n + r)(n - 1)}{n(n - 1 + r)}$，分子比分母少$r$。设$x = -\frac{r}{n(n-1+r)}$，则$-1 < x < 0$，由伯努利的严格不等式得$(1 + x)^n > 1 + nx = \frac{n - 1}{n - 1 + r}$。所以
$$\frac{c_n}{c_{n-1}} = \left(1 + \frac{r}{n-1}\right)(1 + x)^n > \frac{n - 1 + r}{n - 1} \cdot \frac{n - 1}{n - 1 + r} = 1.$$
:::

::: solution exr:enum-ratio-one
(a) 底数大于 1，且$r \le k$；用@prop:rexp-order-real。(b) 由伯努利不等式得$\left(1 - \frac{1}{m+1}\right)^k \ge 1 - \frac{k}{m+1} > 0$，再取倒数。(c) 这个界是$1 + \frac{k}{m + 1 - k}$，它接近 1。对$r = 0.05$，取$k = 1$：当$m > 10\,000$时，界$1 + \frac1m$小于$1.0001$。
:::

::: solution exr:enum-left-chords
对$1 + h < e^h < \frac{1}{1-h}$取倒数：$1 - h < e^{-h} < \frac{1}{1+h}$。所以$1 - e^{-h}$介于$1 - \frac{1}{1+h} = \frac{h}{1+h}$和$h$之间。再除以$h$。
:::

::: solution exr:enum-minus
(a) $0.25$，$0.3487$和$0.3660$。(b) $1 - \frac1n = \frac{n-1}{n} = \frac{1}{1 + \frac{1}{n-1}}$，而$n$次幂给出$\frac{1}{b_{n-1}}$。数列$b_{n-1}$向$e$下降，所以它们的倒数向$\frac1e$上升。
:::

::: solution exr:enum-e-squared
(a) $\left(1 + \frac1m\right)^{2m} = a_m^2$，且由$0 < a_m < e$得$a_m^2 < e^2$。(b) $7.3743$和$7.388\,995$；而$e^2 \approx 7.389\,056$。级数更接近。
:::

::: solution exr:enum-doubling-time
$e^{0.65} \approx 1.916 < 2 < e^{0.7} \approx 2.014$，所以对介于 13 和 14 之间的$t$，有$e^{0.05t} = 2$。在$p$ % 的利率下，时间$t = \frac{70}{p}$给出因子$e^{0.7} \approx 2$。
:::

::: hint exr:enum-not-fraction
数$q! \, e = p \cdot (q-1)!$和$q! \, s_q$都是整数。它们的差大于 0，且不超过$\frac1q < 1$。
:::

::: hint exr:enum-factorial-bounds
(a) 在乘积中，因子$\frac{(k+1)^k}{k^k}$依次约去。(b) 每个$a_k$都小于$e$，每个$b_k$都大于$e$，所以两个乘积分别位于$e^{n-1}$的两侧。
:::

::: hint exr:enum-pi
$e^{\pi/e - 1} > \frac{\pi}{e}$。两边同时取$e$次幂。
:::
