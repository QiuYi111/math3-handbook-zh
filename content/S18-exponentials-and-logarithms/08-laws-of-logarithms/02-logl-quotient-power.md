---
title: 商与幂
---

一个乘积变成一个和。同样，一个商变成一个差，一个幂变成一个乘积。这些两条法则都是指数法则的逆向读法。

## 商的法则

::: theorem thm:logl-quotient (商的法则)
设 $b > 0$与 $b \ne 1$，且设 $x > 0$和 $y > 0$。则
$$ \log_b \frac{x}{y} = \log_b x - \log_b y. $$
:::

::: proof
$x = \frac{x}{y} \cdot y$两个因数都为正数，因此乘积法则（@thm:logl-product）给出$\log_b x = \log_b \frac{x}{y} + \log_b y$。两边同时减去$\log_b y$。
:::

第二种证明和@sec:logl-product的证法一样。设$m = \log_b x$和$n = \log_b y$。则$\frac{x}{y} = \frac{b^m}{b^n} = b^{m - n}$由@thm:rexp-laws得，所以$\log_b \frac{x}{y} = m - n$。

::: example ex:logl-quotient (一个商)
计算 $\log_2 96 - \log_2 3$，无需使用计算器。

由商的对数法则，$\log_2 96 - \log_2 3 = \log_2 \frac{96}{3} = \log_2 32 = 5$。$\log_2 96$和$\log_2 3$都不是整数，但它们的差是整数。
:::

## 幂法则

第三条法则把对数里的指数移到前面。

::: theorem thm:logl-power (幂法则)
设$b > 0$与$b \ne 1$，设$x > 0$，且设$r$为一个实数。则
$$ \log_b \left(x^r\right) = r \log_b x. $$
:::

::: proof
设$m = \log_b x$，则$b^m = x$。由实数指数的幂的幂法则（@thm:rexp-laws），
$$ x^r = \left(b^m\right)^r = b^{rm}. $$
所以$rm$是从底数$b$得到$x^r$的指数，因此$\log_b \left(x^r\right) = rm = r \log_b x$。
:::

当$r = k$是整数时，幂的法则就是$k$个相等因数的积法则：$\log_b x^k = \log_b x + \dots + \log_b x = k \log_b x$。但这个定理对每个实数$r$都成立。取$r = \frac12$时，它给出平方根的对数；取$r = -1$时，它又给出@prop:logl-reciprocal。

::: example ex:logl-root (根与幂)
计算 $\log_3 \sqrt{27}$ 和 $\log 0.001^5$。

因为$\sqrt{27} = 27^{1/2}$，$\log_3 \sqrt{27} = \frac12 \log_3 27 = \frac{3}{2}$。接下来，$\log 0.001^5 = 5 \log 0.001 = 5 \cdot (-3) = -15$。
:::

@fig:logl-power展示了对数的幂法则$r = 2$。函数$y = \log_2 (x^2)$在$x > 0$上的图像，是把函数$y = \log_2 x$的图像沿竖直方向拉伸2倍得到的。

::: figure fig:logl-power {fig=s18-logl-power width=0.75}
图上的幂法则。曲线$y = \log_2 (x^2)$和曲线$y = 2 \log_2 x$在$x > 0$上是同一条曲线：在每个$x$处，$\log_2 x$的高度都翻倍。虚线曲线是$y = \log_2 x$。在$x = 4$处，高度分别为2和4。
:::

## 三条定律一起

**对数法则**就是本章的三条法则，与证明它们的幂法则并列。在表中，设$b > 0$且$b \ne 1$，数字$x$和$y$都是正数，$r$是实数。

| 对数法则 | 背后的幂法则 |
|---|---|
| $\log_b (xy) = \log_b x + \log_b y$ | $b^m b^n = b^{m+n}$ |
| $\log_b \frac{x}{y} = \log_b x - \log_b y$ | $\frac{b^m}{b^n} = b^{m-n}$ |
| $\log_b \left(x^r\right) = r \log_b x$ | $\left(b^m\right)^r = b^{mr}$ |

借助这三条法则，我们可以把复杂表达式的对数展开成几个简单项的和。这就是“展开对数”。

::: example ex:logl-expand (展开对数)
在$x > 0$和$y > 0$的条件下，展开$\log_2 \dfrac{8x^3}{\sqrt{y}}$。

先用法则化简商，再用积的法则，最后处理幂。
$$ \log_2 \frac{8x^3}{\sqrt{y}} = \log_2 \left(8x^3\right) - \log_2 y^{1/2} = \log_2 8 + \log_2 x^3 - \frac12 \log_2 y = 3 + 3\log_2 x - \frac12 \log_2 y. $$
:::

反过来，我们也可以把几个对数的和合并成一个对数。因为法则是等式，所以可以从右往左读。先用幂法则把每个对数前面的系数移到指数上，再用积的法则和商的法则合并。

::: example ex:logl-combine (合并对数)
把$2\log 5 + \log 12 - \log 3$写成一个对数，并计算它。

根据幂的法则，$2 \log 5 = \log 25$。然后
$$ \log 25 + \log 12 - \log 3 = \log \frac{25 \cdot 12}{3} = \log 100 = 2. $$
:::

## 大幂次

幂的运算规律能帮助我们解答那些数字太大、计算器也无法处理的问题。

::: example ex:logl-digits (有多少位数字？)
$2^{100}$有多少位？它以哪个数字开头？

根据幂法则，$\log 2^{100} = 100 \log 2 \approx 30.103$。所以$2^{100} = 10^{30.103} = 10^{0.103} \cdot 10^{30}$。由于$10^{0.103} \approx 1.27$，这个数约为$1.27 \cdot 10^{30}$。它有31位，第一位数字是1。
:::

在第一章中，棋盘上有$2^{64} - 1$粒米。同样的方法得到$\log 2^{64} = 64 \log 2 \approx 19.27$，因此$2^{64} \approx 1.8 \cdot 10^{19}$，这是一个有20位数字的数。

一般地，整数$N \ge 1$有$k$位，当且仅当$10^{k-1} \le N < 10^k$，也就是当且仅当$k - 1 \le \log N < k$。位数等于$\log N$的整数部分加1。对于$N = 2^n$这样的幂，这个整数部分沿着直线$y = n \log 2$变化，如@fig:logl-digits所示。

::: figure fig:logl-digits {fig=s18-logl-digits width=0.75}
$2^n$的位数随$n = 1, \dots, 40$的变化（点）。这些点呈阶梯状上升，$n$每增加3或4，就上一级台阶，并且都位于直线$y = n \log 2$和$y = n \log 2 + 1$之间。
:::

::: check chk:logl-quotient-power
1. 计算 $\log_6 72 - \log_6 2$。
2. 计算 $\log_2 \sqrt[3]{16}$ 和 $\log 10^{-4.5}$。
3. 展开 $\ln \dfrac{x^2 y}{e^3}$ 得到 $x > 0$ 和 $y > 0$。
4. 将$3 \log_2 6 - \log_2 27$写成一个对数，并计算它。
5. $3^{50}$有多少位？使用$\log 3 \approx 0.4771$。
:::
