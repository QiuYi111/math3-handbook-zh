---
title: 答案与解法
---

## 自我检测

::: answer chk:hlf-doubling-time
1. $T = \frac{\log 2}{\log 1.08} \approx 9.01$年。
2. 6年内因子是1.3，因此为$T = \frac{6 \log 2}{\log 1.3} \approx 15.9$年。
3. $2^{12/3} = 16$，和 $2^{1/3} \approx 1.26$。
4. $8 = 2^3$，因此三次加倍：$Q(t + 3T) = 2^3 Q(t)$。
:::

::: answer chk:hlf-half-life
1. $H = \frac{\log 2}{\log \frac{1}{0.9}} \approx 6.58$小时。
2. $80 \left(\frac12\right)^{40/8.02} \approx 2.5$毫克
3. 一天是6个半衰期：$\frac{1}{64}$。
4. $2 - \frac{1}{2^{n-1}} > 1.99$，即$2^{n-1} > 100$，所以从$n = 8$开始。
:::

::: answer chk:hlf-rule-of-70
1. 规则：35年、10年和5年。精确值：35.0年、10.24年和5.29年。
2. 大约$\frac{70}{1.2} \approx 58$年。
3. 规则：7%。精确值：$2^{0.1} - 1 \approx 7.18$%。
4. $1.98 < T < 2.67$。精确值为2.31。
:::

::: answer chk:hlf-dating
1. $\frac14 = \left(\frac12\right)^2$，两个半衰期：11 460年。
2. $5730 \log_2 1.25 \approx 1840$年。
3. $\left(\frac12\right)^{1000/5730} \approx 0.886$.
4. $5730 \log_2 \frac{0.62}{0.60} \approx 270$年。
:::

::: answer chk:hlf-semi-log
1. $\log 3 \approx 0.477$ 和 $\log 30 \approx 1.477$ 步。
2. 5单位中的因子16是4次加倍，所以$T = 1.25$和$Q(t) = 40 \cdot 2^{t/1.25}$。
3. $Q(t) = 1000 \cdot 10^{-0.15t} \approx 1000 \cdot 0.708^t$，和 $H = \frac{0.301}{0.15} \approx 2.0$。
4. 对于小的$t$，图像在$\log 101$附近几乎平坦；对于大的$t$，它接近直线$t \log 2$。
:::

## 练习题

::: solution exr:hlf-compute
1. 3.80 小时。2. 10.24 小时。3. 0.63 小时。4. 半衰期 13.5 小时。5. 半衰期 3 小时。6. 半衰期 $\frac{\ln 2}{0.1} \approx 6.93$ 小时。
:::

::: solution exr:hlf-table
640克，320克，160克，80克，40克和20克。当$640 \left(\frac12\right)^{t/3} < 1$时，质量小于1克，即$t > 3 \log_2 640 \approx 28.0$天。
:::

::: solution exr:hlf-forms
$T = \frac{\log 2}{\log 1.26} \approx 3.00$，所以 $Q(t) \approx 5 \cdot 2^{t/3}$。$H = \frac{\log 2}{\log 1.25} \approx 3.11$，所以 $R(t) \approx 80 \left(\frac12\right)^{t/3.11}$。
:::

::: solution exr:hlf-mental
规则：70、20、10 和 2 年。精确：69.66、20.15、10.24 和 2.31 年。在 35% 时，误差为 13%。
:::

::: solution exr:hlf-carbon-quick
5730年、17 190年和22 920年。11 460年是两个半衰期，因此剩下$\frac14$。
:::

::: solution exr:hlf-caffeine
1. $5 \log_2 100 \approx 33.2$小时后，于次日大约17时13分。
2. 23:00时，第一杯有$100 \left(\frac12\right)^3 = 12.5$毫克，第二杯有$100 \left(\frac12\right)^2 = 25$毫克。两者共37.5毫克。
:::

::: solution exr:hlf-two-doses
3小时内因子为$\frac{45}{120} = 0.375$，因此半衰期为$H = \frac{3 \log 2}{\log \frac{1}{0.375}} \approx 2.12$小时。每小时因子为$b = 0.375^{1/3} \approx 0.721$，剂量为$\frac{120}{b} \approx 166$毫克。
:::

::: solution exr:hlf-factor-k
由@prop:hlf-base-two，得$Q(t + s) = Q(t) \, 2^{s/T}$。当且仅当$2^{s/T} = k$时，这个值等于$k \, Q(t)$，即$s = T \log_2 k$。在6%的情况下，$T \approx 11.90$和$T \log_2 3 \approx 18.9$年。
:::

::: solution exr:hlf-transistors
这个因子是$\frac{5.7 \cdot 10^{10}}{2300} \approx 2.48 \cdot 10^7$。它的以2为底的对数约为24.6，因此在50年内有24.6次翻倍，倍增时间为$T \approx 2.0$年。
:::

::: solution exr:hlf-any-interval
归纳：$A_1 = D$，且$A_{n+1} = q A_n + D = D(1 + q + \cdots + q^n)$。将和$S = 1 + q + \cdots + q^{n-1}$乘以$1 - q$：各项成对抵消，得$(1 - q) S = 1 - q^n$。由于$q^n > 0$，故$A_n < \frac{D}{1 - q}$。此处$q = 2^{-4/3} \approx 0.397$，水平值约为166毫克。
:::

::: solution exr:hlf-continuous
$e^{0.02T} = 2$给出$T = \frac{\ln 2}{0.02} \approx 34.66$年。70法则给出35年，而使用69.3时结果是精确的。
:::

::: solution exr:hlf-cloth
$5730 \log_2 \frac{1}{0.92} \approx 690$年。用$0.92 \cdot 1.01$和$\frac{0.92}{1.01}$计算，年龄约为610年和770年。
:::

::: solution exr:hlf-fit
对数是 3.08、3.28、3.49、3.68、3.90 和 4.10，几乎在一条直线上。经过$(0, 3.08)$和$(5, 4.10)$的趋势线斜率为$0.204$。因此$b \approx 10^{0.204} \approx 1.60$、$N(t) \approx 1200 \cdot 1.60^t$，且$T \approx \frac{0.301}{0.204} \approx 1.48$小时。
:::

::: solution exr:hlf-half-from-slope
从800到50是因子$\frac{1}{16}$，12个单位内四次减半，所以$H = 3$。然后$Q(t) = a \left(\frac12\right)^{t/3}$，其中$a = 800 \cdot 2^{2/3} \approx 1270$。
:::

::: hint exr:hlf-seventy-two
由$L = \frac{100 \ln 2}{p}$，证明当$\frac{72 - 69.31}{p} < 0.693$时$L < \frac{72}{p} < L + \ln 2$。对于第二个问题，将$\frac{69.3}{p} + 0.35$与$L$以及$L + \ln 2$比较。对每个$p > 0.05$，它都介于两者之间。
:::

::: hint exr:hlf-uranium
回溯$t$百万年会使每个数值乘以$2^{t/H}$。因此，比值乘以$2^{t/704 - t/4470}$。解$2^{t/704 - t/4470} = \frac{3}{0.72}$。答案约为1700百万年前。
:::

::: hint exr:hlf-not-converse
若$n \le t < n + 1$，则$n + 1 \le t + 1 < n + 2$。指数模型是递增的，但$Q$在每小时都是常数。该定理说的是：一个模型有倍增时间，并不是说：有倍增时间的函数就是模型。
:::
