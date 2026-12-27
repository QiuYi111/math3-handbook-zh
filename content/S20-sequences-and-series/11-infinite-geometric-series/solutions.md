---
title: 答案与解法
---

## 自我检测

::: answer chk:igs-formula
1. $a = 6$和$r = \frac13$，所以和是$\frac{6}{2/3} = 9$。
2. $a = 5$和$r = -\frac14$，所以和是$\frac{5}{5/4} = 4$。
3. 不。公比是$-1.1$，且$|r| > 1$，所以由@prop:igs-no-sum可知没有和。
4. $S = \frac32$，$S - S_n = \frac32 \cdot \frac{1}{3^n} = \frac{1}{2 \cdot 3^{n-1}}$。当$3^{n-1} > 500$时，它小于$0.001$。因为$3^5 = 243$且$3^6 = 729$，第一个这样的$n$是7。
:::

::: answer chk:igs-decimals
1. $0.\overline{7} = \frac79$ 和 $0.\overline{27} = \frac{27}{99} = \frac{3}{11}$。
2. $0.8\overline{3} = \frac{8}{10} + \frac{3/100}{9/10} = \frac{8}{10} + \frac{1}{30} = \frac{25}{30} = \frac56$.
3. $1.2\overline{9} = 1.2 + \frac{9/100}{9/10} = 1.2 + 0.1 = 1.3$.
:::

::: answer chk:igs-pictures
1. 追及的距离是 $120$米，$12$米和 $1.2$米，以此类推，所以距离是 $\frac{120}{0.9} = 133\frac13$米，时间是 $13\frac13$秒。验算：$10t = 120 + t$得到 $t = \frac{40}{3}$。
2. $\frac{(4 - 1)^3}{6} = \frac{27}{6} = 4.5$.
3. 两步之后面积是 $A_0\left(1 + 3 \cdot \frac19 + 12 \cdot \frac{1}{81}\right) = A_0\left(1 + \frac13 + \frac{4}{27}\right) = \frac{40}{27}A_0$。
:::

::: answer chk:igs-bounce
1. $3 + 2 \cdot \frac{1.8}{1 - 0.6} = 3 + 9 = 12$ m.
2. 根据@prop:igs-dose，服药后药量趋近于$\frac{50}{0.3} \approx 166.7$毫克，服药前药量趋近于$0.7 \cdot 166.7 \approx 116.7$毫克。
:::

::: answer chk:igs-money
1. $\frac{250}{0.04} = 6250$.
2. $P = 5000 \cdot 0.06 = 300$ 每年。
3. $k = \frac{1}{0.25} = 4$，总数是$4 \cdot 40\,000 = 160\,000$。
:::

## 练习题

::: solution exr:igs-sums
(a) $\frac{12}{2/3} = 18$. (b) $\frac{1}{4/3} = \frac34$. (c) $\frac{0.5}{0.9} = \frac59$. (d) 这个比值是 $-1.5$，因此根据 @prop:igs-no-sum，不存在和。
:::

::: solution exr:igs-find-ratio
$\frac{6}{1 - r} = 10$给出$r = 0.4$。各项为$6$、$2.4$、$0.96$。
:::

::: solution exr:igs-decimals
(a) $\frac49$. (b) $\frac{36}{99} = \frac{4}{11}$. (c) $\frac{142857}{999999} = \frac17$，因为 $7 \cdot 142857 = 999999$. (d) $2 + \frac{1}{10} + \frac{5/100}{9/10} = 2 + \frac{1}{10} + \frac{1}{18} = 2 + \frac{7}{45} = \frac{97}{45}$.
:::

::: solution exr:igs-two-forms
$0.24\overline{9} = 0.24 + \frac{9/1000}{9/10} = 0.24 + 0.01 = 0.25$。还有$3.7 = 3.6\overline{9}$和$0.006 = 0.005\overline{9}$。
:::

::: solution exr:igs-ball-short
球下落1.8米，然后上升并下落$1.2, 0.8, \dots$米。路程是$1.8 + 2 \cdot \frac{1.2}{1/3} = 1.8 + 7.2 = 9$米。
:::

::: solution exr:igs-perpetuity
$\frac{1200}{0.03} = 40\,000$和$\frac{1200}{0.06} = 20\,000$。比率加倍时，数值减半。
:::

::: solution exr:igs-dose
这里$D = 200$和$f = 0.3$。由@prop:igs-dose可知，服药后药量趋近于$\frac{200}{0.7} \approx 285.7$毫克，服药前药量趋近于$0.3 \cdot 285.7 \approx 85.7$毫克。
:::

::: solution exr:igs-nested
面积$1, \frac12, \frac14, \dots$合计为2。边长为$1, \frac{1}{\sqrt2}, \frac12, \dots$，因此周长合计为$\frac{4}{1 - 1/\sqrt2} = \frac{4\sqrt2}{\sqrt2 - 1} = 4\sqrt2\left(\sqrt2 + 1\right) = 8 + 4\sqrt2 \approx 13.66$。
:::

::: solution exr:igs-odd-even
这两个级数的公比都是$r^2$，且$r^2 < 1$。所以和分别为$\frac{1}{1 - r^2}$和$\frac{r}{1 - r^2}$。相加得$\frac{1 + r}{(1 - r)(1 + r)} = \frac{1}{1 - r}$。
:::

::: solution exr:igs-which-x
公比是$2x$。由@thm:igs-sum和@prop:igs-no-sum，当且仅当$|2x| < 1$时存在和，即$-\frac12 < x < \frac12$，和为$\frac{1}{1 - 2x}$。和为3给出$1 - 2x = \frac13$，所以$x = \frac13$，它在范围内。
:::

::: solution exr:igs-achilles
第一次追上是75米，耗时$\frac{75}{8}$秒。在这段时间内，哥哥走了$\frac{75}{16}$米，因此每次追上的距离是前一次的$\frac{1}{16}$。总距离是$\frac{75}{15/16} = 80$米，总时间是$\frac{80}{8} = 10$秒。验证：@ex:igs-race得$\frac{75}{8 - 0.5} = 10$秒。
:::

::: solution exr:igs-ball-time
每次弹起的高度依次为$0.8, 0.512, \dots$米，所以总路程是$1.25 + 2 \cdot \frac{0.8}{0.36} \approx 5.69$米。第一次下落用时$t_0 = \sqrt{2.5/9.8} \approx 0.505$秒，各段时间按比例$q = \sqrt{0.64} = 0.8$缩短。总时间是$t_0\left(1 + \frac{1.6}{0.2}\right) = 9t_0 \approx 4.55$秒。
:::

::: solution exr:igs-growing
第$k$期末的付款为$P(1 + g)^{k-1}$，现值为$\frac{P}{1 + i}\left(\frac{1 + g}{1 + i}\right)^{k-1}$。比率$\frac{1 + g}{1 + i}$在0与1之间，所以由@thm:igs-sum可知，总和为$\frac{P/(1 + i)}{1 - \frac{1 + g}{1 + i}} = \frac{P}{i - g}$。例如，$\frac{3}{0.05} = 60$。
:::

::: solution exr:igs-later
第9年末的付款构成一个永续年金，现值为$\frac{1000}{0.05} = 20\,000$。9年前，它的现值为$20\,000 \cdot 1.05^{-9} \approx 12\,892$。
:::

::: solution exr:igs-rounds
总和是$\frac{50\,000}{0.4} = 125\,000$。经过$n$轮后，支出为$125\,000\left(1 - 0.6^n\right)$，因此需要满足$0.6^n \le 0.01$。由于$0.6^9 \approx 0.0101$且$0.6^{10} \approx 0.0060$，所以需要10轮。
:::

::: solution exr:igs-holes
第1步剪去$\frac14$。第$k$步从每个面积为$\frac{1}{4^{k-1}}$的$3^{k-1}$个三角形中剪去四分之一，所以剪去$\frac{3^{k-1}}{4^k}$。总面积是$\frac{1/4}{1 - 3/4} = 1$。经过$n$步后，剩下的面积是$\left(\frac34\right)^n$，它比任何正数都小，所以没有面积剩下。
:::

::: solution exr:igs-dice
萨拉在第$k$次掷时获胜，条件是前$2(k - 1)$次都没掷出6，而这次掷出6。其概率为$\left(\frac56\right)^{2(k-1)}\frac16$。总和为$\frac{1/6}{1 - 25/36} = \frac{6}{11}$。
:::

::: hint exr:igs-weighted
由@exr:gsm-weighted-sum可知，部分和为$\frac{1 - (n + 1)r^n + nr^{n+1}}{(1 - r)^2}$。若$r = 0$，则级数为$1 + 0 + 0 + \dots = 1$。若$r \ne 0$，写$\frac{1}{|r|} = 1 + h$，其中$h > 0$。当$n \ge 2$时，二项式展开给出$(1 + h)^n \ge \frac{n(n - 1)}{2}h^2$，所以$n|r|^n \le \frac{2}{(n - 1)h^2}$。
:::

::: hint exr:igs-not-fraction
这个小数不终止，因为它有无穷多个1。假设从某一位起，每一位数字都与后面第$k$位相同。取该位之后的一个1，它后面有超过$k$个零。再用@prop:rep-repeat。
:::
