---
title: 倍增时间
---

第一章中，某个数量在每一步都翻倍：棋盘上的米粒，或每20分钟分裂一次的细菌。自然界中的大多数数量，每单位时间都会乘上一个固定的倍数，例如每小时乘1.15，或每年乘1.05。它们同样会翻倍，但所需的时间必须由我们计算出来。我们会证明，这个时间与起始值无关。

## 无论从哪个时刻开始，倍增时间都相同

取一个指数模型 $Q(t) = a \cdot b^t$，初始值为 $a > 0$，增长因子为 $b > 1$，因此 $Q$表示指数增长。在时间 $t$时，数量为 $Q(t)$。经过多长时间，数量会翻倍？

::: theorem thm:hlf-doubling (倍增时间)
设$Q(t) = a \cdot b^t$，其中$a > 0$，$b > 1$。存在唯一的数$T > 0$，使得对任意实数$t$，都有$Q(t + T) = 2\,Q(t)$。这个数就是
$$ T = \log_b 2 = \frac{\log 2}{\log b} = \frac{\ln 2}{\ln b}. $$
:::

::: proof
固定一个时间 $t$，设 $s$ 为一个实数。根据指数的和法则（@thm:rexp-laws），有 $Q(t + s) = a \, b^{t + s} = a \, b^t \, b^s = Q(t) \, b^s$。数 $Q(t) = a \, b^t$ 为正数，因此可以除以它：
$$ Q(t + s) = 2\,Q(t) \quad \text{exactly when} \quad b^s = 2. $$
指数方程$b^s = 2$不包含$t$。由@thm:xeq-solve可知，它有且仅有一个解，即$s = \log_b 2$，以$b$为底的2的对数。由于$2 > 1 = b^0$且$x \mapsto b^x$是递增的（@thm:expf-shape），故$s > 0$。换底公式（@thm:logl-change）得到两个商。
:::

::: definition def:hlf-doubling-time (倍增时间)
**倍增时间**是指数增长模型$Q(t) = a \cdot b^t$中的数$T = \log_b 2$。每经过一段长度为$T$的时间，无论从何时开始，数量都翻倍。
:::

@fig:hlf-same-time展示了这个定理。时间轴上每一段长度为$T$的步骤，都会使图形的高度翻倍。

::: figure fig:hlf-same-time {fig=s18-hlf-same-time width=0.7}
模型$Q(t) = 3 \cdot 1.5^t$具有翻倍时间$T = \frac{\log 2}{\log 1.5} \approx 1.71$。从开始$t = 0.5$起，高度$3.67$、$7.35$、$14.7$和$29.4$依次是前一个高度的两倍。时间轴上的间隔相等。
:::

::: example ex:hlf-culture (细菌培养)
细菌培养物每小时增长15 %。求它的倍增时间。

增长因子是 $b = 1.15$。所以 $T = \frac{\log 2}{\log 1.15} \approx \frac{0.30103}{0.06070} \approx 4.96$小时。验证：$1.15^{4.96} \approx 2.00$。
:::

同样的方法可以求出资金翻倍所需的时间。年利率为5%，按年复利计算，此时$b = 1.05$，翻倍时间为$T = \frac{\log 2}{\log 1.05} \approx 14.21$年。这是第八章中问题的答案（@ex:logl-calculator）。

## 倍增时间与底数为2

::: proposition prop:hlf-base-two (以2为底的模型)
设$Q(t) = a \cdot b^t$，其中$a > 0$，$b > 1$，倍增时间为$T$。那么
$$ Q(t) = a \cdot 2^{t/T} \qquad \text{for every real number } t. $$
:::

::: proof
由@thm:hlf-doubling得$b^T = 2$。两边同时取$\frac1T$次幂，并运用幂的乘方法则（@thm:rexp-laws）：$b = \left(b^T\right)^{1/T} = 2^{1/T}$。因此$b^t = \left(2^{1/T}\right)^t = 2^{t/T}$，且$Q(t) = a \cdot 2^{t/T}$。
:::

指数$\frac{t}{T}$表示时间$t$内的倍增次数。10小时内，@ex:hlf-culture的培养物倍增$\frac{10}{4.96} \approx 2.02$次，生长因子为$2^{2.02} \approx 4.05$。

## 从两次测量之间的翻倍时间

我们常常不知道$b$。我们测量该数量两次，并从比值中找出倍增时间。

::: example ex:hlf-two-counts (两个细胞计数)
一位生物学家在2小时时数到500个细胞，在8小时时数到4500个细胞。假设增长是指数型的，求倍增时间。

6小时内数值增长了$\frac{4500}{500} = 9$倍。6小时内发生加倍的次数是$\log_2 9 = \frac{\log 9}{\log 2} \approx 3.17$次。因此需要$T \approx \frac{6}{3.17} \approx 1.89$小时。
:::

例中的方法适用于每一对测量值。如果$Q$在时间$D$内增长为原来的$F > 1$倍，那么$F = 2^{D/T}$，所以$\frac{D}{T} = \log_2 F$，并且
$$ T = \frac{D}{\log_2 F} = \frac{D \log 2}{\log F}. $$
同样的思路可得三倍所需时间：它是 $T \log_2 3 \approx 1.585\,T$。

::: check chk:hlf-doubling-time
1. 求$Q(t) = 7 \cdot 1.08^t$的倍增时间，其中$t$的单位是年。
2. 一个城镇在6年内从20000人增长到26000人。假设增长是指数型的，求其倍增时间。
3. 一个模型的倍增时间是3天。12天内这个数量增长为原来的多少倍？1天内呢？
4. 证明：扩大到原数量的8倍需要的时间，是3个倍增时间。
:::
