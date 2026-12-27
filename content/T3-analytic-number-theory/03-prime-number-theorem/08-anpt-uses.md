---
title: 最初的应用
---

关于$\pi(x)$的渐近公式，回答了切比雪夫界所未能回答的问题。

## 短区间内的素数

伯特兰公设表明，$n$与$2n$之间有一个素数。区间$(x, 1.1x]$中的素数个数，在$x = 10^4$时为106，在$x = 10^6$时为7216。素数定理能解释这些数字。

::: corollary cor:anpt-short-intervals (x与(1 + ε)x之间的素数)
设$\varepsilon > 0$。则当$x \to \infty$时$\pi((1 + \varepsilon)x) - \pi(x) \sim \frac{\varepsilon x}{\log x}$。所以存在数$x_0(\varepsilon)$，使得对每个$x \ge x_0(\varepsilon)$都有素数$p$满足$x < p \le (1 + \varepsilon)x$。
:::

::: proof
因为$\log((1 + \varepsilon)x) \sim \log x$，由@thm:anpt-prime-number得$\pi((1 + \varepsilon)x) \cdot \frac{\log x}{x} \to 1 + \varepsilon$。再减去$\pi(x) \cdot \frac{\log x}{x} \to 1$。
:::

特别地，$\frac{p_{n + 1}}{p_n} \to 1$。

::: pitfall pit:anpt-short
在推论中，$\varepsilon$固定，而$x \to \infty$。定理没有谈到区间$(x, x + \sqrt x]$，因为它的误差$o\big( \frac{x}{\log x} \big)$可能比其中素数的个数还大。
:::

## 最小公倍数

由T1（@exr:cheb-lcm）得$\psi(n) = \log \operatorname{lcm}(1, 2, \dots, n)$。所以根据$\psi(n) \sim n$，有$\operatorname{lcm}(1, 2, \dots, n) = e^{n + o(n)}$，并且这个数的$n$次方根趋于$e$。当$n = 100$时，这个倍数有41位数字，其100次方根为$e^{0.940453} = 2.561$。当$n = 10^6$时，该方根为$e^{0.99958660} = 2.7172$。由@prop:anpt-equivalents，素数定理等价于这个极限。

## 素数之间的间隔

相邻两个素数相差多远？前$N$个间隔的平均值是$\frac{p_{N + 1} - 2}{N} \sim \log N$，因为$p_{N + 1} \sim N \log N$。当$N = 78\,498$时，素数$p_{N + 1}$为$1\,000\,003$，平均间隔是$12.739$。单个间隔与平均值相差很远。在$492\,113$与下一个素数之间有一个长为114的间隔，这是低于$10^6$的素数中最大的间隔。而间隔2在接近$10^6$的地方仍会出现，例如在$999\,959$与$999\,961$之间。

## 两个质数的乘积

不超过$x$的整数中，有多少个是两个素数的乘积？当$x = 30$时，共有$4, 6, 9, 10, 14, 15, 21, 22, 25, 26$，也就是十个数。对于较大的$x$，我们对较小的素数$p$求和。对每个小的$p$，满足$pq \le x$的素数$q$大约有$\frac{x}{p \log x}$个，而$\sum \frac1p$约为$\log \log x$。

::: proposition prop:anpt-two-primes (两个质数的乘积)
设$\pi_2(x)$为满足$n \le x$、形如$n = pq$的整数个数，其中$p \le q$为素数。平方数$p^2$也计入。当$x \to \infty$时
$$ \pi_2(x) \sim \frac{x \log \log x}{\log x} . $$ {#eq:anpt-two-primes}
:::

::: proof
较小的素数满足$p \le \sqrt x$。对每个这样的$p$，素数$q$从$p$取到$\frac xp$。所以$\pi_2(x) = \sum_{p \le \sqrt x} \big( \pi(\frac xp) - \pi(p) + 1 \big)$。部分$\sum_{p \le \sqrt x} (\pi(p) - 1)$至多为$\pi(\sqrt x)^2 = O\big( \frac{x}{\log^2 x} \big)$。这同时刻画了平方数的个数。

设$\varepsilon > 0$。对$p \le \sqrt x$，有$\frac xp \ge \sqrt x$。所以当$x$足够大时，所有这些数都落在$\pi(y)$与$\frac{y}{\log y}$相差至多$\varepsilon \frac{y}{\log y}$的范围内。我们需要求和$S(x) = \sum_{p \le \sqrt x} \frac{1}{p \log(x/p)}$。设$u = \frac{\log p}{\log x} \le \frac12$，则有$\log \frac xp = (1 - u) \log x$和$1 \le \frac{1}{1 - u} \le 1 + 2u$。由@thm:ands-mertens得$\sum_{p \le \sqrt x} \frac1p = \log \log \sqrt x + O(1) = \log \log x + O(1)$和$\sum_{p \le \sqrt x} \frac{\log p}{p} = O(\log x)$。所以
$$ S(x) = \frac{1}{\log x} \Big( \log \log x + O(1) + \frac{2}{\log x}\, O(\log x) \Big) = \frac{\log \log x}{\log x} + O\Big( \frac{1}{\log x} \Big) . $$
所以$\pi_2(x)$在$(1 - \varepsilon)\, x S(x)$与$(1 + \varepsilon)\, x S(x)$之间，误差至多$O\big( \frac{x}{\log^2 x} \big)$。这对每个$\varepsilon > 0$和充分大的$x$都成立，于是结论得证。
:::

| $x$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| $\pi_2(x)$ | 34 | 299 | 2 625 | 23 378 | 210 035 |
| $\frac{x \log \log x}{\log x}$ | 33.2 | 279.8 | 2 410.7 | 21 223.7 | 190 061.2 |

当$10^6$时，这个商为$1.105$。下一项只小一个因子$\log \log x$，当$10^6$时该因子为$2.6$。所以两个素数的乘积比素数更常见，多出一个缓慢变化的因子$\log \log x$。关于$k$个素数的乘积，见@exr:anpt-k-primes。

::: check chk:anpt-uses
1. 大约有多少个恰好有100位的质数？
2. 极限$\sqrt[n]{p_1 p_2 \cdots p_{\pi(n)}}$是否为不超过$n$的所有质数的乘积的$n$次方根？
3. 去掉平方数后，@eq:anpt-two-primes是否仍成立？在不超过$10^6$的 210035 个乘积中，有多少个是平方数？
:::
