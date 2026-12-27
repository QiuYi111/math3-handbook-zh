---
title: 练习
---

::: exercise exr:enum-table {level=1}
计算 $a_5$、$b_5$、$a_6$ 和 $b_6$，精确到小数点后三位。它们给出的 $e$ 的区间是哪一个？两个区间中哪一个更短？
:::

::: exercise exr:enum-daily {level=1}
开仓的利率为每年100%，利息每日计算。一年后1会变成多少？这个金额与$e$相差多少？
:::

::: exercise exr:enum-three-banks {level=1}
你把2500存入银行，年利率8%，存3年。分别计算银行每季度、每月和连续加一次利息时的本利和。
:::

::: exercise exr:enum-powers {level=1}
使用计算器计算$2^{1.5}$、$e^{1.5}$和$3^{1.5}$，然后计算$2^{-2}$、$e^{-2}$和$3^{-2}$。每行三个数的顺序是怎样的？用@prop:rexp-base-order解释这两种顺序。
:::

::: exercise exr:enum-factorials {level=1}
计算 $7!$ 和 $s_7 = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{7!}$。使用 @thm:enum-series 给出 $e$ 的一个区间，该区间的长度为 $\frac{1}{7! \cdot 7}$。
:::

::: exercise exr:enum-present {level=1}
年利率3%，连续复利，要在6年后得到5000，今天需要存入多少钱？
:::

::: exercise exr:enum-offers {level=1}
三家银行各自对一年期给出一个报价：一是一次性支付7%；二是6.8%连续复利；三是6.9%按月复利。请分别算出每个报价的实际增长率，哪个报价最好？
:::

::: exercise exr:enum-chord-bounds {level=1}
用@prop:enum-chord分别给出$e^{0.5}$、$e^{0.25}$和$e^{0.1}$的区间，并与计算器的结果比较。
:::

::: exercise exr:enum-any-rate {level=2}
设 $r > 0$ 和 $c_n = \left(1 + \frac{r}{n}\right)^n$，证明$c_{n-1} < c_n$对$n \ge 2$成立。参照@prop:enum-rise的证明，先证明
$$\frac{1 + \frac{r}{n}}{1 + \frac{r}{n-1}} = 1 - \frac{r}{n(n - 1 + r)}.$$
:::

::: exercise exr:enum-ratio-one {level=2}
设$r > 0$，设$k$为整数且$k \ge r$，设$m$为整数且$m \ge k$。

（a）解释为何 $\left(1 + \frac1m\right)^r \le \left(1 + \frac1m\right)^k$。

（b）使用$1 + \frac1m = \frac{1}{1 - \frac{1}{m+1}}$和伯努利不等式证明$\left(1 + \frac1m\right)^k \le \frac{m + 1}{m + 1 - k}$。

（c）为什么这说明当$m$增大时，$\left(1 + \frac1m\right)^r$趋近于1？当$r = 0.05$时，$m$取多大，比值才会小于$1.0001$？
:::

::: exercise exr:enum-left-chords {level=2}
设 $h = \frac1k$ 且 $k \ge 2$。曲线 $y = e^x$ 从 $(-h, e^{-h})$ 到 $(0, 1)$ 的弦的斜率为 $\frac{1 - e^{-h}}{h}$。用 @prop:enum-chord 证明这个斜率在 $\frac{1}{1+h}$ 和 $1$ 之间。
:::

::: exercise exr:enum-minus {level=2}
（a）当$n = 2$分别取$10$和$100$时，计算$\left(1 - \frac1n\right)^n$，并与$\frac1e \approx 0.3679$比较。

（b）证明 $\left(1 - \frac1n\right)^n = \frac{1}{b_{n-1}}$ 对于 $n \ge 2$。用 @prop:enum-fall 解释为何这些数值趋近于 $\frac1e$。
:::

::: exercise exr:enum-e-squared {level=2}
（a）证明 $\left(1 + \frac{2}{2m}\right)^{2m} = a_m^2$。为什么这个数小于 $e^2$？

（b）计算 $\left(1 + \frac{2}{1000}\right)^{1000}$ 和和式 $1 + 2 + \frac{2^2}{2!} + \dots + \frac{2^{10}}{10!}$，在计算器上把两者与 $e^2$ 比较。
:::

::: exercise exr:enum-doubling-time {level=2}
钱以每年5%的利率连续复利增长。计算$e^{0.65}$和$e^{0.7}$，并说明钱在第13年到第14年之间翻倍。当利率为$p$%时，为什么钱大约过$\frac{70}{p}$年翻倍？
:::

::: exercise exr:enum-not-fraction {level=3}
证明$e$不是分数。假设$e = \frac{p}{q}$为整数$p$与$q \ge 2$的比。使用@thm:enum-series与$j = q$，再乘以$q!$。
:::

::: exercise exr:enum-factorial-bounds {level=3}
（a）证明 $a_1 a_2 \cdots a_{n-1} = \frac{n^n}{n!}$ 和 $b_1 b_2 \cdots b_{n-1} = \frac{n^n}{(n-1)!}$。

(b) 使用@prop:enum-between证明$e \left(\frac{n}{e}\right)^n < n! < e\,n \left(\frac{n}{e}\right)^n$对$n \ge 2$成立。检验$n = 5$和$n = 10$的界限。
:::

::: exercise exr:enum-pi {level=3}
哪一个更大，$e^\pi$ 还是 $\pi^e$？设$e^x > 1 + x$对任意实数$x \ne 0$都成立，请直接采用这一事实，它由N1微积分证明。使用$x = \frac{\pi}{e} - 1$。
:::

## 谈谈它

1. 银行会公布两个利率：一个是它们报价的利率，另一个是一年的实际利率。为什么两者并存？找出两个真实的银行报价并加以比较。
2. 引言表明，付息次数越多，钱就越多，但并非没有尽头。请不用公式向朋友解释其中的原因。
3. 当计数系统是以10为基数时，数学家为什么称$e$为“自然底数”？回答时请用@sec:enum-natural-exp的斜率。
4. 项目：在电子表格中，为$n, j = 1, \dots, 30$计算$a_n$、$b_n$和$s_j$，分别放在三个列中。每列给出$e$多少位小数？哪一列最快？为什么？
