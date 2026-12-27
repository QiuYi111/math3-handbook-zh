---
title: 答案与解法
---

## 自我检测

::: answer chk:gsm-formula
1. 最后一项是$2 \cdot 5^7$，因此共有8项，和为$2 \cdot \frac{5^8 - 1}{4} = 195\,312$。
2. $4 \cdot \frac{3^n - 1}{2} = 4372$给出$3^n = 2187 = 3^7$，所以$n = 7$。
3. $S_n = 2\left(2^n - 1\right)$，所以由@prop:gsm-sums-rule结合$c = 2$和$r = 2$，得$a_1 = 2$，其比值为2。
:::

::: answer chk:gsm-factor
1. $x^4 - 1 = (x - 1)\left(x^3 + x^2 + x + 1\right)$也 $x^3 + x^2 + x + 1 = x^2(x + 1) + (x + 1)$，所以 $x^4 - 1 = (x - 1)(x + 1)\left(x^2 + 1\right)$。
2. $15 = 3 \cdot 5$，所以由@prop:gsm-not-prime可知，$2^3 - 1 = 7$和$2^5 - 1 = 31$都整除$2^{15} - 1 = 32\,767$。
3. $a = 2$, $r = -3$, $n = 6$: $2 \cdot \frac{1 - (-3)^6}{1 + 3} = \frac{2(1 - 729)}{4} = -364$.
4. 八个含有$a = 3^5$和$r = 3$的项：$243 \cdot \frac{3^8 - 1}{2} = 243 \cdot 3280 = 797\,040$。
:::

::: answer chk:gsm-savings
1. $n = 20$四分之一：$250 \cdot \frac{1.01^{20} - 1}{0.01} \approx 5504.75$。
2. $P = \frac{30\,000 \cdot 0.04}{1.04^{10} - 1} \approx 2498.73$.
3. 对于$g = i$，比值$q$为1，且@thm:gsm-sum中没有分数。这$n$项每项都是$D(1 + i)^{n-1}$，因此该方案中存有的钱为$nD(1 + i)^{n-1}$。
:::

::: answer chk:gsm-loans
1. $5000 \cdot 1.03^{-4} \approx 4442.44$.
2. $300 \cdot \frac{1 - 1.005^{-60}}{0.005} \approx 15\,517.67$.
3. $P = \frac{9000 \cdot 0.01}{1 - 1.01^{-24}} \approx 423.66$。第一行：利息90.00，已还333.66，剩余欠款8666.34。
4. $3547.93 \cdot 1.06^4 \approx 4479.18$，四舍五入后与表格结果一致。
:::

::: answer chk:gsm-how-long
1. $n = -\frac{\log(1 - \frac{50}{150})}{\log 1.01} \approx 40.7$，因此共41期付款。
2. 一个月的利息为160，超过付款额。由@prop:gsm-how-many可知，债务永远不会减少，反而会增加。
3. B 方案现在值$3600 \cdot \frac{1 - 1.04^{-3}}{0.04} \approx 9990.33$，所以 B 方案稍便宜一些。
:::

## 练习题

::: solution exr:gsm-sums
(a) 共8项：$5 \cdot \frac{3^8 - 1}{2} = 16\,400$。(b) 共7项：$\frac{1 - 3^{-7}}{1 - \frac13} = \frac{3}{2} \cdot \frac{2186}{2187} = \frac{1093}{729}$。(c) 因为$1024 = 2 \cdot 2^9$，所以当$r = -2$时共有10项：$2 \cdot \frac{1 - (-2)^{10}}{3} = -682$。
:::

::: solution exr:gsm-count-terms
(a) $2916 = 4 \cdot 3^6$，所以有7项，和为$4 \cdot \frac{3^7 - 1}{2} = 4372$。(b) $31.25 = 1000 \cdot \left(\frac12\right)^5$，所以有6项，和为$2000\left(1 - \frac{1}{64}\right) = 1968.75$。
:::

::: solution exr:gsm-st-ives
$7 + 49 + 343 + 2401 = 7 \cdot \frac{7^4 - 1}{6} = 2800$。这等于$2801 - 1$：纸草书上的数2801正是这个和前面再加一项1。如果那个人也算在内，总数就是2801。
:::

::: solution exr:gsm-annuity-values
(a) $150 \cdot \frac{1.0035^{180} - 1}{0.0035} \approx 37\,523.42$。(b) $1.0035 \cdot 37\,523.42 \approx 37\,654.75$。她总共支付了$180 \cdot 150 = 27\,000$，因此（a）中的 10 523.42 是利息。
:::

::: solution exr:gsm-present-values
$2000 \cdot \frac{1 - 1.04^{-8}}{0.04} \approx 13\,465.49$的最后一次付款单独来看，现在值$2000 \cdot 1.04^{-8} \approx 1461.38$。
:::

::: solution exr:gsm-loan-payment
$P = \frac{15\,000 \cdot 0.006}{1 - 1.006^{-48}} \approx 360.59$的付款总额为$48 \cdot 360.59 = 17\,308.32$，因此利息约为2308.32。
:::

::: solution exr:gsm-table
$P = \frac{6000 \cdot 0.08}{1 - 1.08^{-3}} \approx 2328.20$。第1年：利息480.00，还款1848.20，欠款4151.80。第2年：利息332.14，还款1996.06，欠款2155.74。第3年：利息172.46，还款2155.74，欠款0.00。还款金额每次乘以1.08。
:::

::: solution exr:gsm-factor-numbers
(a) $12 = 2 \cdot 6 = 3 \cdot 4 = 4 \cdot 3 = 6 \cdot 2$。由@prop:gsm-not-prime，$2^2 - 1 = 3$，$2^3 - 1 = 7$，$2^4 - 1 = 15$和$2^6 - 1 = 63$都能整除$2^{12} - 1$。(b) $2^{12} - 1 = 4095 = 63 \cdot 65 = 3^2 \cdot 5 \cdot 7 \cdot 13$。
:::

::: solution exr:gsm-find-ratio
$3\left(1 + r + r^2\right) = 39$给出$r^2 + r - 12 = 0$，所以$(r - 3)(r + 4) = 0$。对于$r = 3$：$3 + 9 + 27$。对于$r = -4$：$3 - 12 + 48$。
:::

::: solution exr:gsm-from-sums
$S_n = 1 \cdot \left(4^n - 1\right)$，所以由@prop:gsm-sums-rule结合$c = 1$和$r = 4$，得$a_1 = 3$，比值为4。然后$a_6 = 3 \cdot 4^5 = 3072$。验证：$S_2 - S_1 = 15 - 3 = 12 = 3 \cdot 4$。
:::

::: solution exr:gsm-divides
由@prop:gsm-difference可知，$x - y$整除$x^n - y^n$。(a) $7 - 1 = 6$。(b) $11 - 4 = 7$。(c) 对于奇数$n$，$5^n + 1 = 5^n - (-1)^n$，$5 - (-1) = 6$能整除它。
:::

::: solution exr:gsm-pension
(a) 养老金的现值：$1500 \cdot \frac{1 - 1.003^{-240}}{0.003} \approx 256\,361.41$。(b) $P \cdot \frac{1.004^{420} - 1}{0.004} = 256\,361.41$给出每月$P \approx 235.86$。
:::

::: solution exr:gsm-how-long-loan
第一个月的利息是60。每月还400时：$n = -\frac{\log 0.85}{\log 1.005} \approx 32.6$，因此共33期。每月还250时：$n = -\frac{\log 0.76}{\log 1.005} \approx 55.0$，因此共56期。起初只有超过利息的部分用来偿还债务：340对190，几乎是两倍。
:::

::: solution exr:gsm-phone
这些付款目前的价值为$40 \cdot \frac{1 - 1.01^{-24}}{0.01} \approx 849.74$，少于900，因此按月支付更便宜。它们的总额是960，但这忽略了资金在每次付款到期前所获得的利息。
:::

::: hint exr:gsm-perfect
$N = 2^{n-1}p$的约数是$2^k$和$2^k p$，其中$k = 0, 1, \dots, n - 1$。用@thm:gsm-sum把它们全部相加，并证明总和是$2N$。
:::

::: hint exr:gsm-weighted-sum
计算 $T - xT$。结果是一个几何级数减去一项。答案是 $T = \frac{1 - (n + 1)x^n + nx^{n+1}}{(1 - x)^2}$。
:::

::: hint exr:gsm-bound
每笔追加支付都增加一个正的现值。在@thm:gsm-present中，数字$(1 + i)^{-n}$是正数。金额为$\frac{P}{i}$的资金每期支付利息$P$，且永不减少。
:::
