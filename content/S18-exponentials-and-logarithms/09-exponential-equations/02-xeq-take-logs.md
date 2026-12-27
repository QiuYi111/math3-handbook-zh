---
title: 两边取对数
---

大多数指数方程都无法将两边写成同一底数的形式。在$3 \cdot 2^x = 50$中，数字$\frac{50}{3}$不是我们能写出的2的幂。第七章为所需的指数赋予了名称，第八章给出了计算它的规则。本节利用这些规则来求解所有形式为$a \cdot b^x = c$的方程。

## 第7和第8章中的工具

我们回顾三个事实。设 $b > 0$ 与 $b \ne 1$。

1. 对于$y > 0$，对数$\log_b y$是具有$b^x = y$（@def:logd-log）的那个数$x$。所以$b^{\log_b y} = y$和$\log_b \left(b^x\right) = x$。对于$y \le 0$，对数是没有定义的（@prop:logd-cancel和@thm:logd-exists）。
2. 对数的法则（@thm:logl-product、@thm:logl-quotient和@thm:logl-power）：对于$y, z > 0$以及每一个实数$t$、$\log_b (yz) = \log_b y + \log_b z$、$\log_b \frac{y}{z} = \log_b y - \log_b z$和$\log_b \left(y^t\right) = t \log_b y$。
3. 换底公式（@thm:logl-change）：$\log_b y = \frac{\log y}{\log b} = \frac{\ln y}{\ln b}$，其中$\log$是以10为底的常用对数，$\ln$是以$e$为底的自然对数。

第一个事实把指数方程转化为一个答案。第三个事实把这个答案化为计算器上的小数，而计算器只有$\log$和$\ln$两个对数键。

## 主要定理

::: theorem thm:xeq-solve (解方程$a \cdot b^x = c$)
设$a \ne 0$和$c$为数，设$b > 0$且$b \ne 1$。若$\frac{c}{a} > 0$，则方程$a \cdot b^x = c$有且仅有一个解。
$$ x = \log_b \frac{c}{a} = \frac{\log \frac{c}{a}}{\log b}. $$
如果$\frac{c}{a} \le 0$，该方程无解。
:::

::: proof
两边除以$a \ne 0$，得到等价方程$b^x = \frac{c}{a}$。由@thm:expf-range知，$b^x$的每个值都是正数，且每个正数恰好是$b^x$的一个值。所以若$\frac{c}{a} \le 0$，则无解。若$\frac{c}{a} > 0$，则有且仅有一个解，由对数的定义，它就是$\log_b \frac{c}{a}$。换底公式给出第二种形式。
:::

@fig:xeq-undo把该定理展示为一台机器及其逆过程。要由$x$计算$a \cdot b^x$，先把$b$取$x$次幂，再乘以$a$。求解时，按相反顺序做回去：先除以$a$，再取以$b$为底的对数。

::: figure fig:xeq-undo {fig=s18-xeq-undo width=0.9}
上一行由$x$计算出$y = a \cdot b^x$。下一行逆向执行两个步骤，得出$x = \log_b \frac{y}{a}$。
:::

::: example ex:xeq-bacteria
解$3 \cdot 2^x = 50$，引言中的问题。

两边除以 3：$2^x = \frac{50}{3}$。由该定理可得
$$ x = \log_2 \frac{50}{3} = \frac{\log \frac{50}{3}}{\log 2} \approx \frac{1.2218}{0.30103} \approx 4.059. $$
约 4.06 小时后，培养液达到 5 万个细胞。这与@fig:xeq-opening相符：$3 \cdot 2^4 = 48$略小于 50。
:::

我们先写精确答案，再写小数。精确答案$\log_2 \frac{50}{3}$就是解。小数$4.059$是近似值，可用于验算，也用于回答现实中的问题。

::: example ex:xeq-savings
年利率为 8% 时，5 的存款经过$t$年后变为$5 \cdot 1.08^t$。何时变为 20？

由方程$5 \cdot 1.08^t = 20$得$1.08^t = 4$，所以
$$ t = \log_{1.08} 4 = \frac{\log 4}{\log 1.08} \approx \frac{0.60206}{0.033424} \approx 18.01. $$
如@fig:xeq-savings所示，存款约 18 年后变为原来的四倍。无论存多少，答案都一样，因为第一步中存款被约去。
:::

::: figure fig:xeq-savings {fig=s18-xeq-savings width=0.65}
存款$5 \cdot 1.08^t$在$t = \log_{1.08} 4 \approx 18.01$年后达到 20 这条线。
:::

当底数为$e$时，自然对数是最便捷的工具。

::: example ex:xeq-natural
人口按$P(t) = 800 \cdot e^{0.05t}$增长，其中$t$以年为单位。何时达到 2000？

由$800 \cdot e^{0.05t} = 2000$得$e^{0.05t} = 2.5$，所以$0.05t = \ln 2.5$，从而$t = 20 \ln 2.5 \approx 18.33$年。
:::

## 对两边取对数

这个定理只需要一个幂。当有两个不同底数的幂时，我们对两边取对数。由于$\log$仅对正数有定义，因此只有在两边均为正数时才这样做。因为$y = z$得出$\log y = \log z$，而$\log y = \log z$得出$y = 10^{\log y} = 10^{\log z} = z$，这一步得到的是等价方程。

::: example ex:xeq-two-bases
解$2^x = 3^{x - 1}$。

两边均为正数。取常用对数，并使用第三条法则：
$$ x \log 2 = (x - 1) \log 3. $$
这是关于$x$的一次方程。把含$x$的项合并：$x \left(\log 3 - \log 2\right) = \log 3$，所以
$$ x = \frac{\log 3}{\log 3 - \log 2} = \frac{\log 3}{\log 1.5} \approx \frac{0.47712}{0.17609} \approx 2.710. $$
@fig:xeq-two-bases显示了交点。
:::

::: figure fig:xeq-two-bases {fig=s18-xeq-two-bases width=0.65}
曲线$y = 2^x$和$y = 3^{x - 1}$只相交一次，交点在$x \approx 2.710$，此时两者都约为 6.54。在右侧，$3^{x - 1}$增长得更快。
:::

::: example ex:xeq-ratio
解$2 \cdot 3^x = 5 \cdot 2^x$。

两边除以$2 \cdot 2^x > 0$：$\frac{3^x}{2^x} = \left(\frac{3}{2}\right)^x = \frac{5}{2}$。现在该定理适用于单个幂：
$$ x = \log_{1.5} 2.5 = \frac{\log 2.5}{\log 1.5} \approx 2.260. $$
:::

@ex:xeq-ratio的方法通常更简短：把含有$x$的各个幂都移到一边，合并成一个幂，再用@thm:xeq-solve。

::: pitfall pit:xeq-multiply-bases (连接$a$和$b$)
兰兰解$3 \cdot 2^x = 50$时写出$6^x = 50$。但$3 \cdot 2^x$不是$6^x$。指数只作用于 2。当$x = 2$时，$3 \cdot 2^2 = 12$，而$6^2 = 36$。先除以$a$。
:::

::: pitfall pit:xeq-log-of-sum (和的对数)
方程$2^x + 2^x = 12$不会变成$x \log 2 + x \log 2 = \log 12$，因为$\log (y + z)$不等于$\log y + \log z$。先合并：$2 \cdot 2^x = 12$，所以$2^x = 6$，从而$x = \log_2 6 \approx 2.585$。
:::

::: check chk:xeq-take-logs
1. 解$4 \cdot 3^x = 100$。给出精确答案和小数近似值。
2. 解$7 \cdot 0.9^x = -14$。
3. 解$5^x = 2^{x + 3}$。
4. 茶按$T(t) = 20 + 70 e^{-0.04t}$冷却，其中$t$以分钟为单位。何时茶温为 50 摄氏度？
:::
