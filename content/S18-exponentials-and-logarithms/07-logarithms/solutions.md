---
title: 答案与解法
---

## 自我检测

::: answer chk:logd-question
1. 在3到4之间，因为$3^3 = 27 < 50 < 81 = 3^4$。
2. $x = 3$，$x = -2$和$x = \frac{1}{2}$。
3. $2^{2.3} \approx 4.92 < 5 < 5.10 \approx 2^{2.35}$，所以 $x \approx 2.3$。
4. 每一个$\frac{1}{3}$的幂都是正数，所以没有一个是0。
:::

::: answer chk:logd-definition
1. $2$，$-4$，$0$和$\frac{1}{3}$。
2. $\log_6 216 = 3$，和 $4^{1/2} = 2$。
3. $12$和$-4$，由@prop:logd-cancel。
4. $x = 5^{-1} = \frac{1}{5}$。由 $x^4 = 16$ 和 $x > 0$，得 $x = 2$。
:::

::: answer chk:logd-common-natural
1. $5$，$-3$，$5$和$0$。
2. $1000 \le 4321 < 10\,000$，所以 $3 \le \log 4321 < 4$，4321 有 4 位数字。
3. $\log 3^{50} = 50 \log 3 \approx 23.86$，所以$3^{50}$有24位数字。
4. 更大：$e < 10$，所以$\ln 10 > \ln e = 1 = \log 10$，因为$\ln$是递增的。
:::

::: answer chk:logd-graphs
1. 定义域是所有 $x > 0$，值域是所有实数，且该点为 $(5, 1)$。
2. $\log_3 10 > \log_3 9 = 2$，和 $\log_{1/3} 10 < \log_{1/3} 9 = -2$。
3. 定义域是 $x > -2$，渐近线是 $x = -2$。
4. 对于$x > 2^{20} = 1\,048\,576$。
:::

::: answer chk:logd-estimate
1. $2^5 > 5^2$，所以 $\frac{5}{2} > \log_2 5$，一个上界。
2. $10^2 > 3^4$，所以 $\log 3 < \frac{2}{4} = 0.5$。
3. $8 = 2^3$，所以 $\log_2 8 = 3$。如果 $\log_2 3 = \frac{p}{q}$，那么 $2^p = 3^q$，甚至等于奇数。
4. 更大：$3^{12} = 531\,441 > 524\,288 = 2^{19}$。除以$2^{12}$。
:::

## 练习题

::: solution exr:logd-compute
$6$，$-3$，$7$，$\frac{1}{2}$，$\frac{3}{2}$（因为$9^{3/2} = 27$）和$-4$（因为$\left(\frac{1}{2}\right)^{-4} = 16$）。
:::

::: solution exr:logd-forms
$\log_7 49 = 2$，$\log_2 \frac{1}{32} = -5$，$\log_{100} 10 = \frac{1}{2}$，$3^5 = 243$，$10^{-1} = 0.1$和$e^0 = 1$。
:::

::: solution exr:logd-solve
$x = 3^5 = 243$。由 $x^4 = 81$ 和 $x > 0$，得 $x = 3$。由 $x + 1 = 8$，得 $x = 7$。由 $2x = 6^0 = 1$，得 $x = \frac{1}{2}$。最后，$x = \log_2 7 \approx 2.807$。
:::

::: solution exr:logd-search
$3^2 = 9 < 20 < 27 = 3^3$。于是 $3^{2.7} \approx 19.42$ 且 $3^{2.8} \approx 21.67$，所以 $2.7 < x < 2.8$。于是 $3^{2.72} \approx 19.85$ 且 $3^{2.73} \approx 20.07$，所以 $2.72 < x < 2.73$。这个商给出 $2.7268\ldots$。
:::

::: solution exr:logd-digits
$64 \log 2 \approx 19.27$，所以$2^{64}$有20位数字。$100 \log 5 \approx 69.90$，所以$5^{100}$有70位数字。$20 \log 7 \approx 16.90$，所以$7^{20}$有17位数字。
:::

::: solution exr:logd-domain
$x > -4$，具有渐近线$x = -4$。$x < 5$，具有渐近线$x = 5$。$x > 3$，具有渐近线$x = 3$。
:::

::: solution exr:logd-bounds
$3^2 = 9 < 10 = 10^1$，所以 $\frac{2}{1} < \log_3 10$ 由 @prop:logd-estimate。$3^{21} > 10^{10}$，所以 $\frac{21}{10} > \log_3 10$。
:::

::: solution exr:logd-compare-logs
$25 < 27 = 3^3$，所以$\log_3 25 < 3$，且$10 > 8 = 2^3$，所以$\log_2 10 > 3$。所以$\log_3 25 < 3 < \log_2 10$。同样地，$2 < 3$给出$\log_3 2 < 1 < \log_2 3$。
:::

::: solution exr:logd-irrational-log2
因为 $1 < 2 < 10$，所以 $0 < \log 2 < 1$。假设 $\log 2 = \frac{p}{q}$ 用整数 $p, q \ge 1$。根据 @prop:logd-estimate，$10^p = 2^q$。数 5 整除 $10^p$。它不整除 $2^q$，后者的唯一质因数是 2。这是不可能的。
:::

::: solution exr:logd-irrational-more
若$\log_2 5 = \frac{p}{q}$，则$p \ge 1$且$2^p = 5^q$，出现奇数等于偶数。若$\log_3 2 = \frac{p}{q}$，则$0 < \frac{p}{q} < 1$且$3^p = 2^q$，出现奇数等于偶数。但$\log_4 8 = \frac{3}{2}$是分数，因为$4^{3/2} = 8$。
:::

::: solution exr:logd-slope-three
$c = \ln 3 \approx 1.0986$和$h = \frac{1}{10c} \approx 0.0910$。斜率位于$1.0986$与$\frac{10}{9} \cdot 1.0986 \approx 1.2207$之间。计算器给出约$1.1554$。函数$10^x$在$(0, 1)$处的斜率为$\ln 10 \approx 2.303$。
:::

::: solution exr:logd-inverse
$2^x$的值域是全体正数，所以$f$的值域是全体满足$y > -1$的数。由$y = 3 \cdot 2^x - 1$可得$2^x = \frac{y + 1}{3}$，所以$f^{-1}(y) = \log_2 \frac{y + 1}{3}$，其定义域为$y > -1$。于是$f\left(f^{-1}(y)\right) = 3 \cdot \frac{y + 1}{3} - 1 = y$。
:::

::: solution exr:logd-bacteria
经过$t$分钟，菌落数量变为原来的$2^{t/20}$倍。由$2^{t/20} = 1000$可得$t = 20 \log_2 1000 \approx 199.3$。由于$9 < \log_2 1000 < 10$，所以$180 < t < 200$。
:::

::: hint exr:logd-first-digit
设$a = 10^f$，于是$n = a \cdot 10^k$，其中$1 \le a < 10$：这就是科学记数法，而$n$的首位数字是$a$的整数部分。现在$d \le a < d + 1$当且仅当$\log d \le f < \log (d + 1)$。对$2^{100}$而言，$f = 0.103 < 0.301 = \log 2$，所以首位数字是 1。
:::

::: hint exr:logd-not-power
由 $\log_2 n = \frac{p}{q}$ 得到 $2^p = n^q$。把 $n = 2^a m$ 写成 $m$ 为奇数的形式。若 $m > 1$，则 $m$ 整除 $2^p$，但 2 的幂的唯一奇因数只有 1。
:::

::: hint exr:logd-slower
对于$x < 0$，$2^x > 0 > x$。对于$x \ge 0$，设$n$为$x$的整数部分，因此$n \le x < n + 1$。由@prop:dbl-bernoulli得$2^x \ge 2^n \ge 1 + n > x$。然后对$2^x > x$应用增函数$\log_2$，作用于$x > 0$次。
:::
