---
title: 70法则
---

计算金钱的人不用计算器也能估算翻倍时间：用70除以年利率的百分数。年利率为5%时，得到$\frac{70}{5} = 14$年，精确值为14.21年。下面我们来看看这个法则为什么成立，以及它的误差能有多大。

## 70从何而来

设一个量每期增长$p$%，其增长因子为$b = 1 + r$（$r = \frac{p}{100}$）。根据@thm:hlf-doubling，它以期为单位的翻倍时间为
$$ T = \frac{\ln 2}{\ln(1 + r)}, $$
其中$\ln$是自然对数。有两个事实使它接近$\frac{70}{p}$。第一，$\ln 2 \approx 0.693$。第二，当$r$很小时，$\ln(1 + r) \approx r$。于是$T \approx \frac{0.693}{r} = \frac{69.3}{p}$，而70是接近69.3的整数。为了第二个事实，我们需要一个关于$e^x$的不等式。

::: remark rem:hlf-tangent (e^x 的图像位于其切线上方)
对每个实数$x \ne 0$，$e^x > 1 + x$。第六章已证明，当$k$为整数时，这对$x = \pm\frac1k$成立（@prop:enum-above）。N1 Calculus 证明它对每个$x$都成立，我们以此为基础。
:::

::: proposition prop:hlf-ln-bounds (ln(1 + r) 的界限)
设$r > -1$，$r \ne 0$。则
$$ \frac{r}{1 + r} < \ln(1 + r) < r. $$
:::

::: proof
令$x = \ln(1 + r)$，则$e^x = 1 + r$。由于$r \ne 0$，$1 + r \ne 1$，所以$x \ne 0$。由@rem:hlf-tangent，$e^x > 1 + x$，即$1 + r > 1 + \ln(1 + r)$。所以$\ln(1 + r) < r$。接下来，对$-x$使用@rem:hlf-tangent：$e^{-x} > 1 - x$。这里$e^{-x} = \frac{1}{1 + r}$，所以$\frac{1}{1 + r} > 1 - \ln(1 + r)$，并且
$$ \ln(1 + r) > 1 - \frac{1}{1 + r} = \frac{r}{1 + r}. $$
:::

@fig:hlf-ln-bounds展示了三条曲线。

::: figure fig:hlf-ln-bounds {fig=s18-hlf-ln-bounds width=0.65}
$y = \ln(1 + r)$的图像（实线）在直线$y = r$下方、曲线$y = \frac{r}{1 + r}$上方。三条线都经过$(0, 0)$，斜率都是1。
:::

## 规则及其误差

::: theorem thm:hlf-seventy-bounds (倍增时间的界限)
设一个量每期增长$p$%，且$p > 0$。其翻倍时间$T$以期为计，满足
$$ \frac{100 \ln 2}{p} < T < \frac{100 \ln 2}{p} + \ln 2. $$
:::

::: proof
令$r = \frac{p}{100} > 0$。由@prop:hlf-ln-bounds，$\frac{r}{1 + r} < \ln(1 + r) < r$，三个数都是正数。正数的倒数大小顺序相反：
$$ \frac1r < \frac{1}{\ln(1 + r)} < \frac{1 + r}{r} = \frac1r + 1. $$
乘以$\ln 2 > 0$。中间项变为$T$，且$\frac{\ln 2}{r} = \frac{100 \ln 2}{p}$。
:::

::: definition def:hlf-rule-of-70 (70法则)
**70法则**：一个量每期增长$p$%，约经过$\frac{70}{p}$期后翻倍。
:::

::: proposition prop:hlf-seventy-error (70法则的误差)
设一个量每期增长$p$%，且$p \ge 1$。则其翻倍时间$T$与$\frac{70}{p}$相差不到0.7期。
:::

::: proof
令$L = \frac{100 \ln 2}{p}$。由@thm:hlf-seventy-bounds，$T$在$L$与$L + \ln 2$之间。由于$100 \ln 2 < 69.32$，有$\frac{70}{p} - L > \frac{0.68}{p} > 0$；又由于$100 \ln 2 > 69.31$，当$p \ge 1$时$\frac{70}{p} - L < \frac{0.69}{p} \le 0.69 < \ln 2$。所以$\frac{70}{p}$也在$L$与$L + \ln 2$之间。长度不超过$\ln 2 < 0.7$的区间中，两个数之差小于0.7。
:::

::: example ex:hlf-prices (上涨的价格)
价格每年上涨3%。什么时候涨到两倍？每年涨10%时呢？

年涨3%时，法则给出$\frac{70}{3} \approx 23.3$年，精确值为$\frac{\ln 2}{\ln 1.03} \approx 23.45$年。年涨10%时，法则给出7年，精确值为$\frac{\ln 2}{\ln 1.1} \approx 7.27$年。两个误差都小于0.7年，正如@prop:hlf-seventy-error所说。
:::

@fig:hlf-rule-error比较了利率从2%到20%时，法则的值与精确的翻倍时间。

::: figure fig:hlf-rule-error {fig=s18-hlf-rule-error width=0.75}
(a) 利率为$p = 2, 3, \ldots, 20$%时的精确翻倍时间$T$（圆点）以及估计值$\frac{70}{p}$和$\frac{72}{p}$。(b) 以期为单位的误差$\frac{70}{p} - T$和$\frac{72}{p} - T$。72法则在接近8%时最好，70法则在接近2%时最好。
:::

区间的中点是$\frac{69.3}{p} + 0.35$，当$p = 8$时它等于$\frac{72}{8} = 9$。因此银行家常用72法则；另外72有很多约数（因数）。72法则出自卢卡·帕乔利1494年在威尼斯印行的算术书[@vacca1915]。

## 连续增长与衰减

以利率$r$连续计息时，金额为$P e^{rt}$；由$e^{rT} = 2$恰好可得$T = \frac{\ln 2}{r}$。所以对连续增长，69.3法则没有误差（与@exr:enum-doubling-time比较）。

每期衰减$p$%，其因子为$1 - s$，其中$s = \frac{p}{100}$。对$r = -s$使用@prop:hlf-ln-bounds，再乘以$-1$：$s < -\ln(1 - s) < \frac{s}{1 - s}$。与@thm:hlf-seventy-bounds的证明一样，这可得出
$$ \frac{100 \ln 2}{p} - \ln 2 < H < \frac{100 \ln 2}{p}. $$
所以70法则也能估算半衰期，但给出的值略偏大。

::: pitfall pit:hlf-large-rates (利率较大时的法则)
70法则适用于较小的利率。@sec:hlf-half-life中的药物每小时减少30%。法则给出$\frac{70}{30} \approx 2.33$小时，但半衰期为1.94小时，误差为20%。
:::

::: check chk:hlf-rule-of-70
1. 用70法则估算年利率为2%、7%和14%时的翻倍时间。然后计算精确值。
2. 某国人口每年增长1.2%。如果这样继续增长，大约多少年后人口会翻倍？
3. 按70法则，百分之几的利率能使一笔钱在10年内翻倍？按精确公式又是多少？
4. 用@thm:hlf-seventy-bounds给出 35% 时翻倍时间的区间。
:::
