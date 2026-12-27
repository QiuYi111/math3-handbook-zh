---
title: 换底
---

科学计算器上有两个对数键：$\log$以10为底，$\ln$以$e$为底。怎样用它计算$\log_2 10$或$\log_3 50$呢？要用换底公式。

## 公式

设$y = \log_2 10$。则$2^y = 10$。两边取常用对数，并在左边用幂法则：$y \log 2 = \log 10 = 1$。所以$y = \frac{1}{\log 2} \approx 3.3219$。这些步骤对任意两个底数都适用。**换底公式**是用一种底数的对数来表示另一种底数的对数。

::: theorem thm:logl-change (换底公式)
设$a$和$b$都是正数，且都不等于1，再设$x > 0$。则
$$ \log_b x = \frac{\log_a x}{\log_a b}. $$
:::

::: proof
令$y = \log_b x$，所以$b^y = x$。两边都是正数，所以可以取以$a$为底的对数。相等的数对数相等，再用幂法则（@thm:logl-power）可得
$$ y \log_a b = \log_a x. $$
因为$b \ne 1$，所以$\log_a b \ne 0$：对数为0的数只有1。因此可以除以$\log_a b$，得到$y = \dfrac{\log_a x}{\log_a b}$。
:::

取$a = 10$或$a = e$时，这个公式能从计算器按键上的对数算出任何对数：
$$ \log_b x = \frac{\log x}{\log b} = \frac{\ln x}{\ln b}. $$

::: example ex:logl-calculator (用计算器求对数)
计算$\log_3 50$和$\log_{1.05} 2$，精确到小数点后三位。

$\log_3 50 = \frac{\ln 50}{\ln 3} \approx \frac{3.9120}{1.0986} \approx 3.561$。验算：$3^{3.561} \approx 50.0$。接着算$\log_{1.05} 2 = \frac{\log 2}{\log 1.05} \approx \frac{0.30103}{0.021189} \approx 14.207$。所以每年增长5%的量，要过14年多一点才翻倍。第十章还会回到这个问题。
:::

## 两种互换基底

在换底公式中令$x = a$。因为$\log_a a = 1$，我们得到一条简短的法则。

::: proposition prop:logl-swap (交换底数与真数)
设$a$和$b$为正数，且均不等于1。则
$$ \log_b a = \frac{1}{\log_a b}, \qquad \text{so} \qquad \log_a b \cdot \log_b a = 1. $$
:::

::: proof
由@thm:logl-change，令$x = a$，得$\log_b a = \frac{\log_a a}{\log_a b} = \frac{1}{\log_a b}$。两边同乘$\log_a b$，得到第二种形式。
:::

例如，$\log_8 2 = \frac{1}{\log_2 8} = \frac13$。这与$8^{1/3} = 2$一致。

::: example ex:logl-four-nine (两个看似不同的对数)
求证：$\log_4 9 = \log_2 3$。

化为以2为底：$\log_4 9 = \frac{\log_2 9}{\log_2 4} = \frac{2 \log_2 3}{2} = \log_2 3$。这里$\log_2 9 = \log_2 3^2 = 2\log_2 3$由幂的法则得出。
:::

## 所有对数函数的图像都是同一个图像的变形

固定底数$a$。对任意另一个底数$b$，由换底公式可得
$$ \log_b x = c \cdot \log_a x, \qquad \text{with the constant } c = \frac{1}{\log_a b}. $$
所以$y = \log_b x$的图像，是把$y = \log_a x$的图像沿竖直方向拉伸$c$倍得到的。如果$b$在0和1之间，那么当$a > 1$时$\log_a b < 0$，系数$c$为负数：拉伸的同时还关于$x$轴作了镜像。图@fig:logl-bases展示了四个底数。

::: figure fig:logl-bases {fig=s18-logl-bases width=0.75}
$y = \log_2 x$、$y = \ln x$、$y = \log x$和$y = \log_{1/2} x$的图像。它们都经过$(1, 0)$。每条图像都是把$y = \log x$的图像沿竖直方向拉伸得到的：系数分别为$3.32$、$2.30$、1和$-3.32$。
:::

图@fig:logl-ratio显示了这个比值是恒定的。因此，使用某一种底数的科学家，总能用一次乘法换到另一种底数。计算机科学家常用以2为底，工程师常用以10为底，数学家常用以$e$为底。

::: figure fig:logl-ratio {fig=s18-logl-ratio width=0.85}
在$x = 0.25, 0.5, 2, 4, 8$这些点处，比值$\frac{\log_2 x}{\log x}$相同。高度在变，但比值始终是$\frac{1}{\log 2} \approx 3.32$。在$x = 1$处，两个高度都是0。
:::

::: proposition prop:logl-flip (底数及其倒数)
设$b > 0$，其中$b \ne 1$，再设$x > 0$。则$\log_{1/b} x = -\log_b x$。
:::

::: proof
用以$b$为底的换底公式，并利用@prop:logl-reciprocal，得
$$ \log_{1/b} x = \frac{\log_b x}{\log_b \frac{1}{b}} = \frac{\log_b x}{-1} = -\log_b x. $$
:::

所以$y = \log_{1/2} x$的图像，是$y = \log_2 x$的图像关于$x$轴的对称图形，如图@fig:logl-bases所示。

::: check chk:logl-change-base
1. 用计算器把$\log_7 100$算到小数点后三位，再用$x^y$键验算。
2. 不用计算器，计算$\log_{27} 3$和$\log_9 27$。
3. 证明：对任意$x > 0$，都有$\log_{25} x = \frac12 \log_5 x$。
4. 化简 $\log_2 5 \cdot \log_5 8$。
:::
