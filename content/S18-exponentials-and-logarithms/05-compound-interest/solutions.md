---
title: 答案与解法
---

## 自我检查

::: answer chk:cmpd-yearly
1. $2500 \cdot 1.03^8 \approx 3166.93$.
2. $20\,000 \cdot 1.05^{-6} \approx 14\,924.31$.
3. $(1 + r)^5 = \frac{5000}{4000} = 1.25$，所以$1 + r = 1.25^{1/5} \approx 1.0456$，利率约为 4.56%。
4. 复利账户每年的利息是本金的$r$倍；在@prop:cmpd-beats-simple之后，这个金额大于单利金额，而单利金额至少为$P$。单利账户每年只赚$rP$。所以复利账户每年赚得更多，差距越来越大。
:::

::: answer chk:cmpd-periods
1. $8000 \cdot 1.005^{24} \approx 9017.28$.
2. 每期的利率为 2.5%，4 年共有 8 期。
3. 取$r = 0.12$、$n = 6$和$k = 2$代入@prop:cmpd-split：$1.01^{12} > 1.02^6$。计算器给出$1.01^{12} \approx 1.12683$和$1.02^6 \approx 1.12616$。
4. 当$s$很小时，它的平方$s^2$比$s$小得多。例如，$s = 0.01$得到$\frac{s^2}{4} = 0.000025$，它比$s$小400倍。
:::

::: answer chk:cmpd-effective
1. $1.02^4 - 1 \approx 0.0824$，所以是 8.24%。
2. $\left(1 + \frac{0.049}{12}\right)^{12} \approx 1.05012$。所以按月加息的 4.9% 更好，只是略好一点。
3. $1.015^{12} - 1 \approx 0.1956$，所以是19.56%。
4. 9个月是$\frac34$年：$2000 \cdot 1.06^{3/4} \approx 2089.34$。
:::

::: answer chk:cmpd-saving
1. $\frac{3^8 - 1}{3 - 1} = \frac{6560}{2} = 3280$.
2. $500 \cdot \frac{1.03^6 - 1}{0.03} \approx 3234.20$.
3. $R = \frac{4000 \cdot 0.06 \cdot 1.06^3}{1.06^3 - 1} \approx 1496.44$.
4. 每年的利息是债务的$r$倍。债务减少，利息也跟着减少，所以同样的还款中用于还债的部分更大。
:::

::: answer chk:cmpd-depreciation
1. $600 \cdot 0.75^3 = 253.125 \approx 253.13$.
2. $0.88^5 \approx 0.5277$，所以约为 52.77%。
3. $1000 \cdot 1.02^{-10} \approx 820.35$.
4. $1.1^{10} \approx 2.5937$。是的，它在$2.4414$和$2.6130$之间。注意，@prop:cmpd-split并不能证明这一点，因为10不是4的倍数，12也不是10的倍数。
:::

## 习题

::: solution exr:cmpd-amounts
(a) $3000 \cdot 1.04^6 \approx 3795.96$. (b) $3000 \cdot 1.01^{24} \approx 3809.20$. (c) $3000 \cdot \left(1 + \frac{0.04}{12}\right)^{72} \approx 3812.23$.
:::

::: solution exr:cmpd-present-values
3%时：$15\,000 \cdot 1.03^{-10} \approx 11\,161.41$。6%时：$15\,000 \cdot 1.06^{-10} \approx 8375.92$。利率较高时，较少的存款也能增长到同样的15 000。
:::

::: solution exr:cmpd-effective-rates
(a) $\left(1 + \frac{0.09}{12}\right)^{12} - 1 \approx 9.381$ %. (b) $1.045^2 - 1 = 9.2025$ %. (c) $1.025^4 - 1 \approx 10.381$ %.
:::

::: solution exr:cmpd-sums
(a) $\frac{1.1^5 - 1}{0.1} = 6.1051$。(b) 取$m = \frac12$和$n = 10$：$\frac{(1/2)^{10} - 1}{1/2 - 1} = 2 - \frac{1}{2^9} = 1.998046875$。
:::

::: solution exr:cmpd-laptop
1至4年后的数值分别为1050、735、514.50和360.15。5年后约为252.10，所以5年后首次低于300。
:::

::: solution exr:cmpd-simple-compound
单利：$5000 \cdot 1.7 = 8500$。复利：$5000 \cdot 1.07^{10} \approx 9835.76$。利息的利息约为1335.76。
:::

::: solution exr:cmpd-double-rate
$(1 + r)^8 = 2$给出$1 + r = 2^{1/8} \approx 1.0905$，约为9.05%。$(1 + r)^{20} = 3$给出$1 + r = 3^{1/20} \approx 1.0565$，约为5.65%。
:::

::: solution exr:cmpd-not-multiple
(a) 按月：$1000 \cdot 1.01^{12} \approx 1126.83$。按日：$1000 \cdot \left(1 + \frac{0.12}{365}\right)^{365} \approx 1127.47$。(b) 该命题比较的是整数$k$的$n$与$kn$。但365不是12的倍数，所以找不到合适的$k$。(c) 取$n = 12$、$k = 2$，然后取$n = 365$、$k = 2$。两值约为1127.16和1127.49。
:::

::: solution exr:cmpd-three-offers
A：7%。B：$\left(1 + \frac{0.068}{12}\right)^{12} - 1 \approx 7.016$%。C：$\left(1 + \frac{0.0685}{365}\right)^{365} - 1 \approx 7.089$%。所以C最好，A最差，虽然A的名义利率最高。
:::

::: solution exr:cmpd-monthly-plan
用@prop:cmpd-savings，以月为计息期：$D = 100$，利率$0.005$，$n = 60$。则$S = 100 \cdot \frac{1.005^{60} - 1}{0.005} \approx 6977.00$。存款共6000，所以利息约为977.00。
:::

::: solution exr:cmpd-car-loan
以月为计息期，$m = 1.005$和$n = 36$：$R = \frac{15\,000 \cdot 0.005 \cdot 1.005^{36}}{1.005^{36} - 1} \approx 456.33$。还款总额约为$36 \cdot 456.33 = 16\,427.88$，所以利息约为1428。
:::

::: solution exr:cmpd-real-growth
一年内储蓄的增长因子为1.04，物价的增长因子为1.025。所以实际价值的增长因子为$\frac{1.04}{1.025} \approx 1.0146$，约为每年1.46%。10年后：$10\,000 \cdot \left(\frac{1.04}{1.025}\right)^{10} \approx 11\,563.64$。
:::

::: solution exr:cmpd-half-value
$0.85^4 \approx 0.522$和$0.85^5 \approx 0.444$，所以价值在5年后首次低于一半。要恰好4年后减半，需要$(1 - d)^4 = \frac12$，所以$1 - d = \left(\frac12\right)^{1/4} \approx 0.8409$，$d \approx 15.91$%。
:::

::: solution exr:cmpd-start-of-year
设$m = 1 + r$。第$k$年年初存入的钱生息$n - k + 1$年，所以增长为$D m^{n-k+1}$。总和为$D(m + m^2 + \dots + m^n) = D m (1 + m + \dots + m^{n-1}) = D(1 + r) \cdot \frac{(1 + r)^n - 1}{r}$，这正是@prop:cmpd-sum。每笔存款都比@prop:cmpd-savings中的早一年，所以总额是$1 + r$倍。
:::

::: solution exr:cmpd-two-accounts
本持有$6000 \cdot 1.06^t$，兰兰持有$10\,000 \cdot 1.03^t$。它们的比值是$0.6 \cdot \left(\frac{1.06}{1.03}\right)^t$，因子$\frac{1.06}{1.03} > 1$使它无界增长，所以会超过1。17年后，本约持有16 156.64，兰兰约持有16 528.48。18年后，本约持有17 126.03，兰兰约持有17 024.33。所以本在第18年首次持有更多。
:::

::: hint exr:cmpd-loan-present
提出因子$\frac{R}{m}$，用@prop:cmpd-sum并取因子$\frac1m$。然后与@prop:cmpd-loan中关于$R$的公式比较。
:::

::: hint exr:cmpd-forever
写成$B_k = \left(L - \frac{R}{r}\right) m^k + \frac{R}{r}$。$L - \frac{R}{r}$的符号决定三种情况；由@prop:dbl-bernoulli可得$m^k \ge 1 + kr$。奖金基金需要$\frac{5000}{0.04} = 125\,000$。
:::

::: hint exr:cmpd-ceiling
先证明$\left(1 + \frac{r}{n}\right)\left(1 - \frac{r}{n}\right) < 1$，再两边取$n$次方。然后用@prop:dbl-bernoulli：$\left(1 - \frac{r}{n}\right)^n \ge 1 - r$。当$r = 0.12$时，上界为$\frac{1}{0.88} \approx 1.13636$。
:::
