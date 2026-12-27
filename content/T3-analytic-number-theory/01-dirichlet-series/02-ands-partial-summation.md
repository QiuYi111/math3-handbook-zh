---
title: 分部求和
---

已知一个数列的和$A(x) = \sum_{n \le x} a_n$，想求$a_n f(n)$的和，其中$f$是光滑函数。例如，$a_n = 1$和$f(t) = \frac1t$求的就是调和和。对积分，分部积分法能做到这一点。@fig:ands-partial-summation表明，对求和也可以做同样的事。

::: figure fig:ands-partial-summation {fig=t3-ands-partial-summation width=1}
$\sum_{n \le 6} \tau(n) f(n)$ 作为 $f(t) = 4/(t + 1)$ 的一个面积。 (a) 宽度为 $\tau(n)$、高度为 $f(n)$ 的列并排摆放。 (b) 相同面积以水平条带形式表示。在高度 $f(6)$ 到 $f(1)$ 之间，高度为 $f(t)$ 处条带的长度为 $A(t)$，低于 $f(6)$ 处的长度为 $A(6)$（浅色）。
:::

在（b）中，浅色矩形的面积是$A(6) f(6)$。其余部分的面积是$\int A(t)\, \lvert f'(t) \rvert\, dt$，因为$t$到$t + dt$的一小步会使高度降低$\lvert f'(t) \rvert\, dt$。

::: theorem thm:ands-partial-summation (分部求和)
设$m \ge 1$为整数，$a_m, a_{m+1}, \dots$为复数，并令$A(t) = \sum_{m \le n \le t} a_n$。设$x \ge m$为实数，且$f \colon [m, x] \to \mathbb{C}$具有连续导数。则
$$ \sum_{m \le n \le x} a_n f(n) = A(x) f(x) - \int_m^x A(t) f'(t)\, dt . $$ {#eq:ands-partial-summation}
:::

::: proof
对于$m \le n \le x$，有$f(n) = f(x) - \int_n^x f'(t)\, dt$。乘以$a_n$，再对$n$求和。含$f(x)$的项给出$A(x) f(x)$。在积分中，项$n$恰好对满足$t \ge n$的点贡献被积函数中的$a_n f'(t)$。因此，把它们加起来就是$[m, x]$上的一个积分，被积函数为$f'(t) \sum_{m \le n \le t} a_n = A(t) f'(t)$。
:::

这就是**分部求和**。你在实数情形下从@prop:bv-abel-summation中已经知道它。我们需要$a_n$和$f$为复数，如$f(t) = t^{-s}$。

## 估算及其正负号

设$g(x) > 0$。若存在常数$C$，使得对所有$x \ge x_0$都有$\lvert f(x) \rvert \le C g(x)$，我们就写$f(x) = O(g(x))$表示$x \ge x_0$。像$H(x) = \log x + \gamma + O(\frac1x)$这样的等式说明$H(x)$与$\log x + \gamma$之差为$O(\frac1x)$。我们写$f(x) = o(g(x))$表示$f(x)/g(x) \to 0$，写$f(x) \sim g(x)$表示$f(x)/g(x) \to 1$，其中$x \to \infty$。如果常数依赖于某个字母，该字母就是指标。例如，对$x \ge 1$和每个$\varepsilon > 0$，有$\log x = O_\varepsilon(x^\varepsilon)$，其中常数为$\frac{1}{e\varepsilon}$。

再次反复使用三条规则。每一条都源于定义。

- 若$f(t) = O(g(t))$对$t \ge x_0$成立，则$\int_{x_0}^x f(t)\, dt = O\big( \int_{x_0}^x g(t)\, dt \big)$。对求和也成立。
- 若$f(t) = O(g(t))$对$t \ge x_0$成立，且$\int_{x_0}^\infty g(t)\, dt$收敛，则$\int_{x_0}^x f(t)\, dt = c + O\big( \int_x^\infty g(t)\, dt \big)$，其中常数$c = \int_{x_0}^\infty f(t)\, dt$。像$\gamma$这样的常数就是这样出现的。
- 如果$f(x) = O(g(x))$和$g$有界，则$e^{f(x)} = 1 + O(g(x))$。

::: pitfall pit:ands-exponential
不能对不趋于0的误差取指数。由$\log F(x) = G(x) + O(1)$只能得到$F(x)/e^{G(x)}$介于两个正常数之间。也不能对估计式求导。
:::

## 两个再次出现的和

表格比较了调和和$H(x) = \sum_{n \le x} \frac1n$与$\log x + \gamma$，以及阶乘的对数与$x \log x - x$。

| $x$ | $H(x)$ | $\log x + \gamma$ | $\log x!$ | $x \log x - x$ |
| --- | --- | --- | --- | --- |
| $10$ | 2.92897 | 2.87980 | 15.10 | 13.03 |
| $10^2$ | 5.18738 | 5.18239 | 363.74 | 360.52 |
| $10^3$ | 7.48547 | 7.48497 | 5 912.13 | 5 907.76 |

第一个误差约为$\frac{1}{2x}$。第二个误差逐行增长约$\frac12 \log 10$。

::: proposition prop:ands-basic-sums (两个基本求和)
对实数$x \ge 1$有
$$ \sum_{n \le x} \frac1n = \log x + \gamma + O\Big( \frac1x \Big) , $$ {#eq:ands-harmonic}
以及 $x \ge 2$
$$ \log \lfloor x \rfloor ! = \sum_{n \le x} \log n = x \log x - x + O(\log x) . $$ {#eq:ands-log-factorial}
在第一个公式中，误差的绝对值最多为$\frac1x$。
:::

::: proof
取 $a_n = 1$，得 $A(t) = \lfloor t \rfloor = t - \{t\}$，其小数部分为 $0 \le \{t\} < 1$。由 $f(t) = \frac1t$可得
$$ \sum_{n \le x} \frac1n = \frac{\lfloor x \rfloor}{x} + \int_1^x \frac{\lfloor t \rfloor}{t^2}\, dt = 1 - \frac{\{x\}}{x} + \log x - \int_1^x \frac{\{t\}}{t^2}\, dt . $$
由@ex:bv-harmonic得$\gamma = 1 - \int_1^\infty \frac{\{t\}}{t^2}\, dt$。因此，和与$\log x + \gamma$之差为$\int_x^\infty \frac{\{t\}}{t^2}\, dt - \frac{\{x\}}{x}$。两项都在0与$\frac1x$之间，所以它们之差的绝对值至多为$\frac1x$。

由$f(t) = \log t$可得
$$ \sum_{n \le x} \log n = (x - \{x\}) \log x - \int_1^x \frac{t - \{t\}}{t}\, dt = x \log x - x + 1 - \{x\} \log x + \int_1^x \frac{\{t\}}{t}\, dt . $$
最后三项位于$1 - \log x$和$1 + \log x$之间。
:::

::: example ex:ands-theta-pi (从π到θ)
当$n$是质数时取$a_n = 1$，否则取$a_n = 0$。则$A(t) = \pi(t)$。取$f(t) = \log t$和$m = 2$，得$\theta(x) = \sum_{p \le x} \log p = \pi(x) \log x - \int_2^x \frac{\pi(t)}{t}\, dt$。

由@thm:cheb-bounds$\pi(t) \le \frac{4t}{\log t}$对$t \ge 2$成立。（T1 对整数成立，对实数$t$也成立。）因此积分至多为$\int_2^x \frac{4\, dt}{\log t}$。在$\sqrt x$处截断。第一部分至多为$\frac{4 \sqrt x}{\log 2}$，第二部分至多为$\frac{4x}{\log \sqrt x}$。所以$\theta(x) = \pi(x) \log x + O\big( \frac{x}{\log x} \big)$对$x \ge 2$成立。对于$x = 10^6$，两项分别为$\pi(x) \log x = 1\,084\,490$和$\theta(x) = 998\,484$，去掉积分后误差几乎为9%。
:::

::: check chk:ands-partial-summation
1. 手动检验 @eq:ands-partial-summation 对于 $a_n = 1$、$f(t) = t^2$、$m = 1$ 和 $x = 3$ 的情形。
2. $x^2 + 5x = O(x^2)$对$x \ge 1$成立吗？它是$x^2 + O(1)$吗？是$x^2 + 5x \sim x^2$吗？
3. 求$\sum_{n \le x} \frac{\log n}{n}$，误差为$O\big( \frac{\log x}{x} \big)$，常数不必算出。
:::
