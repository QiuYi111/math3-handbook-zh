---
title: 答案与解法
---

## 自我检测

::: answer chk:logl-product
1. $16 \cdot 32 = 512 = 2^9$，而$\log_2 16 + \log_2 32 = 4 + 5 = 9$。
2. $\log 12 = 2 \log 2 + \log 3 \approx 1.0791$ 和 $\log 0.5 = -\log 2 \approx -0.3010$。
3. $\log_5 (4 \cdot 6.25) = \log_5 25 = 2$.
4. 在$10 \log 4 \approx 6.02$厘米处。由于$4 = 2 \cdot 2$，因此$\log 4 = 2 \log 2$。
:::

::: answer chk:logl-quotient-power
1. $\log_6 36 = 2$.
2. $\sqrt[3]{16} = 2^{4/3}$，所以 $\frac43$。接着，$\log 10^{-4.5} = -4.5$。
3. $2 \ln x + \ln y - 3$.
4. $\log_2 \frac{216}{27} = \log_2 8 = 3$.
5. $50 \cdot 0.4771 \approx 23.86$，因此共24位数字。
:::

::: answer chk:logl-change-base
1. $\log_7 100 = \frac{2}{\log 7} \approx 2.367$，和 $7^{2.367} \approx 100.0$。
2. $\log_{27} 3 = \frac13$，因为$27^{1/3} = 3$。接下来，$\log_9 27 = \frac{\log_3 27}{\log_3 9} = \frac32$。
3. $\log_{25} x = \frac{\log_5 x}{\log_5 25} = \frac12 \log_5 x$.
4. $\frac{\ln 5}{\ln 2} \cdot \frac{\ln 8}{\ln 5} = \frac{\ln 8}{\ln 2} = \log_2 8 = 3$.
:::

::: answer chk:logl-pitfalls
1. 不对。$\log 2 + \log 3 = \log 6 \approx 0.778$，而$\log 5 \approx 0.699$。
2. $(\log 0.01)^2 = (-2)^2 = 4$ 和 $\log(0.01^2) = \log 10^{-4} = -4$。
3. 由换底公式得$\frac{\log 81}{\log 3} = 4 = \log_3 81$；$\log 27 \approx 1.431$。
4. 对所有$x > 0$成立。当$x < 0$时，右边没有意义。
:::

::: answer chk:logl-tables
1. $\log 2.93 \approx 0.4669$ 和 $\log 0.0293 \approx -2 + 0.4669 = -1.5331$。
2. $0.3424 + 0.3979 = 0.7403$。这就是$\log 5.5$，因为$2.2 \cdot 2.5 = 5.5$。最后一位小数与$0.7404$相差1，因为表中每个值都经过四舍五入。
3. $3 \cdot 2.5 = 7.5$.
4. 刻度$x$到起点的距离是$k \log x$。从1到2的距离是$0.301\,k$，从9到10的距离是$0.046\,k$。刻度上相等的长度对应相等的比值，而不是相等的差。
:::

## 练习题

::: solution exr:logl-evaluate
$\log_2 8 = 3$，$\log_6 36 = 2$，$\log 100 = 2$，$\log_3 27 = 3$和$\log_5 125^{1/4} = \frac34$。
:::

::: solution exr:logl-from-two
$\log 6 \approx 0.7781$，$\log 1.5 \approx 0.1761$，$\log 0.25 \approx -0.6020$，$\log 72 = 3\log 2 + 2\log 3 \approx 1.8572$，$\log 5 = 1 - \log 2 \approx 0.6990$和$\log \sqrt{12} \approx 0.5396$。
:::

::: solution exr:logl-expand
1. $2 + 3 \log x$
2. $\log_2 x - 2 - \log_2 y$
3. $2 + \frac12 \ln x$
4. $2 \log_3 x + \frac13 \log_3 y - 2 - 4 \log_3 z$
:::

::: solution exr:logl-combine
1. $\log \frac{x y^2}{z^3}$
2. $\log_3 \frac{\sqrt{x}}{9}$
3. $\ln \frac{ae}{b}$
4. $\log \frac{8 \cdot 5}{10} = \log 4$
:::

::: solution exr:logl-calculator
$\log_5 17 \approx 1.760$，$\log_{0.5} 10 \approx -3.322$和$\log_{12} 1000 \approx 2.780$。
:::

::: solution exr:logl-swap
$1$，$\frac12$，$-4$和$\frac{\log_2 8}{\log_2 \sqrt{2}} = \frac{3}{1/2} = 6$。
:::

::: solution exr:logl-true-false
1. 不对：取$x = 10$，则$\log 20 \approx 1.301$，而$2 \log 10 = 2$。
2. 对，根据商的对数法则和$\log 10 = 1$。
3. 不对：取$x = 10$，则$\log 20 \ne 2$。
4. 对，根据幂的对数法则，取$r = \frac12$。
5. 错：对于$x = 100$、$\log 10^6 = 6$和$2^3 = 8$。
:::

::: solution exr:logl-count-digits
$40 \cdot 0.84510 \approx 33.80$，所以$7^{40}$有34位数字。$1000 \cdot 0.30103 \approx 301.03$，所以$2^{1000}$有302位数字。
:::

::: solution exr:logl-paper-rule
结果是6、7.5和3.2。要用2.5除8，把C刻度上的2.5放在D刻度上的8上方，再读出C刻度上1下方的D刻度数值。
:::

::: solution exr:logl-chain
将三个对数都化为以$e$为底的对数：$\frac{\ln b}{\ln a} \cdot \frac{\ln c}{\ln b} \cdot \frac{\ln a}{\ln c} = 1$。
:::

::: solution exr:logl-power-base
通过换底为底数$b$，得$\log_{b^m} x = \frac{\log_b x}{\log_b b^m} = \frac{1}{m} \log_b x$。因此$\log_8 32 = \frac13 \log_2 32 = \frac53$和$\log_{\sqrt{3}} 27 = 2 \log_3 27 = 6$。
:::

::: solution exr:logl-swap-powers
左边取以$b$为底的对数，得$\log_b c \cdot \log_b a$，这是根据幂的运算法则。右边的对数是$\log_b a \cdot \log_b c$。对数相等，则对应的数相等。验证：$4^{\log_2 8} = 4^3 = 64$和$8^{\log_2 4} = 8^2 = 64$。
:::

::: solution exr:logl-quotient-again
$\log_b \frac{x}{y} = \log_b \left(x \cdot \frac1y\right) = \log_b x + \log_b \frac1y = \log_b x - \log_b y$.
:::

::: solution exr:logl-sum-true
当$a + b = ab$时，方程成立，因此也当$b(a - 1) = a$时成立。对于$a \le 1$，不存在正的$b$。对于$a > 1$，$b = \frac{a}{a - 1} > 1$。两组解：$a = b = 2$；以及$a = 3$，$b = 1.5$。
:::

::: solution exr:logl-bounds
由$2^{10} > 10^3$得$10 \log 2 > 3$；由$2^{13} < 10^4$得$13 \log 2 < 4$。由于$\log_2 10 = \frac{1}{\log 2}$，我们得到$3.25 < \log_2 10 < \frac{10}{3}$。
:::

::: hint exr:logl-not-fraction
由于$\log_2 3 > 0$，假设$\log_2 3 = \frac{p}{q}$，其中$p, q \ge 1$。则$3^q = 2^p$，一边为奇数，另一边为偶数。对于$\log 2 = \frac{p}{q}$，可得$2^q = 10^p = 2^p 5^p$。两边除以$2^p$。
:::

::: hint exr:logl-squares-scale
A量尺上的$x^2$刻度位于距离$\frac{k}{2} \log x^2 = k \log x$处。求$\sqrt{20}$时，在A量尺右半部分找到20，在D量尺上读出约4.47。
:::

::: hint exr:logl-product-base
由@prop:logl-swap，$\frac{1}{\log_{ab} x} = \log_x (ab)$。使用乘积法则。例题给出$\frac16 + \frac13 = \frac12$，所以$\log_8 x = 2$，$x = 64$。
:::
