---
title: 定律始终成立
---

我们为实数$b^x$构建了$x$，以确保运算顺序规则成立。指数法则在实数范围内也成立吗？$2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$是否等于$2^{2\sqrt{2}}$？在本节中，我们证明所有S15法则对实数指数都成立，且与@sec:rexp-squeeze中的夹逼原理一致。

## 实数指数的大小规则

我们需要关于数轴的一个事实：两个不同的实数之间总是有一个有理数。当$x < y$时，把$y$的小数位截到足够多位。截断得到的数是分数，它至多为$y$；只要截得足够晚，它就大于$x$。

::: proposition prop:rexp-order-real (实数指数的大小规则)
设$b > 1$，且设$x < y$为实数。则$b^x < b^y$。
:::

::: proof
选取有理数$r$和$s$，满足$x < r < s < y$。由@def:rexp-real-power，得$b^x \le b^r$，因为$x \le r$。同样地，$b^s \le b^y$。由@prop:rexp-order，得$b^r < b^s$。综上，$b^x \le b^r < b^s \le b^y$。
:::

因此，函数$x \mapsto b^x$在全体实数上随着$b > 1$而递增。此外，对每个$x$，都有$b^x > 0$：对于有理数$r \le x$，我们有$b^x \ge b^r > 0$。

## 积的法则

::: theorem thm:rexp-laws (实数指数的幂的运算法则)
设$a > 0$，$b > 0$；再设$x$和$y$为实数。则
$$b^x \cdot b^y = b^{x + y}, \qquad \frac{b^x}{b^y} = b^{x - y}, \qquad \left(b^x\right)^y = b^{xy}, \qquad (ab)^x = a^x b^x.$$
:::

我们完整证明$b > 1$的第一条法则，然后证明第二条和第三条。第四条法则在@exr:rexp-product-bases中有同类的证明。情形$0 < b < 1$可由情形$\frac{1}{b} > 1$推出，如@sec:rexp-bases所示。

::: proof
设$\varepsilon$是一个很小的正数。取有理数$r \le x \le s$和$r' \le y \le s'$，使$s - r \le \frac{1}{n}$和$s' - r' \le \frac{1}{n}$成立，其中整数$n$稍后再确定。根据定义，
$$b^r \le b^x \le b^s \quad \text{and} \quad b^{r'} \le b^y \le b^{s'}.$$
这些数都是正数，所以根据有理数指数的法则，可以把两式相乘：$b^{r + r'} \le b^x b^y \le b^{s + s'}$。又有$r + r' \le x + y \le s + s'$，所以由顺序法则得$b^{r + r'} \le b^{x + y} \le b^{s + s'}$。因此，两个数$b^x b^y$和$b^{x + y}$都落在从$b^{r + r'}$到$b^{s + s'}$的区间内。该区间的宽度是
$$b^{s + s'} - b^{r + r'} = b^{r + r'}\left(b^{(s - r) + (s' - r')} - 1\right) \le b^{s + s'}\left(b^{2/n} - 1\right) \le b^{s + s'} \cdot \frac{b^2 - 1}{n},$$
依照顺序规则和@prop:rexp-root-bound对底数$b^2$进行处理。这里$s + s' \le x + y + 2$，因此因子$b^{s + s'}$保持在某个固定数值之下，例如$b^t$对于整数$t \ge x + y + 2$而言。所以当$n$很大时，其宽度小于$\varepsilon$。位于每一段极小宽度区间内的两个数相等，如@sec:rexp-squeeze所示。所以$b^x b^y = b^{x + y}$。
:::

@fig:rexp-product-squeeze展示了证明的思想：两个数落在同一个小区间内。

::: figure fig:rexp-product-squeeze {fig=s18-rexp-product-squeeze width=0.9}
兰兰与本用一位小数说明了$b = 2$和$x = y = \sqrt{2}$的积的法则。两个数$2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$和$2^{2\sqrt{2}}$都位于$2^{2.8}$和$2^{3.0}$之间。小数位数越多，这个区间就越窄，而每次这个区间都同时包含这两个数。
:::

商的法则由积的法则推出：$b^{x - y} \cdot b^y = b^x$，所以$b^{x - y} = \frac{b^x}{b^y}$。取$x = 0$时，就得到$b^{-y} = \frac{1}{b^y}$。

为了证明幂的法则，设$b > 1$，$x, y > 0$。关键一步是底数的大小顺序：当$0 < u < v$、有理数$q > 0$> 0 时，有$u^q < v^q$，这一点在@exr:rexp-base-order中证明。对有理数$0 < r \le x \le s$和$0 < r' \le y \le s'$，由这一步和顺序法则可得
$$b^{rr'} = \left(b^r\right)^{r'} \le \left(b^x\right)^{r'} \le \left(b^x\right)^y \le \left(b^x\right)^{s'} \le \left(b^s\right)^{s'} = b^{ss'}.$$
又有$b^{rr'} \le b^{xy} \le b^{ss'}$，因为$rr' \le xy \le ss'$。区间像前面一样不断变窄，所以$\left(b^x\right)^y = b^{xy}$。$x$和$y$为其他符号的情形，可由$b^{-x} = \frac{1}{b^x}$推出。

## 运用这些法则

::: example ex:rexp-root-two-twice
$\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$。连续两次使用无理数指数，结果是一个整数。@fig:rexp-two-steps展示了这两步。
:::

::: figure fig:rexp-two-steps {fig=s18-rexp-two-steps width=0.85}
幂运算$\sqrt{2}$的两步。第一步把 2 提升到$2^{\sqrt{2}} \approx 2.665$，第二步再把$2^{\sqrt{2}}$提升到$\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^2 = 4$。
:::

::: example ex:rexp-simplify
在$a > 0$时化简：

(a) $3^{1 + \sqrt{5}} \cdot 3^{1 - \sqrt{5}} = 3^{(1 + \sqrt{5}) + (1 - \sqrt{5})} = 3^2 = 9$.

(b) $\dfrac{a^{\pi + 2}}{a^{\pi}} = a^{(\pi + 2) - \pi} = a^2$.

(c) $\left(a^{\sqrt{3}}\right)^{\sqrt{12}} = a^{\sqrt{36}} = a^6$.

（d）$2^{\sqrt{2}} \cdot 5^{\sqrt{2}} = 10^{\sqrt{2}}$，由同底数幂的乘法法则得出。
:::

::: pitfall pit:rexp-multiply-exponents (该相乘时却相加了)
本写下了$2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$。但幂的乘积要将指数相加：$2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{2\sqrt{2}} \approx 7.10$。只有在幂的幂时，指数才相乘，例如@ex:rexp-root-two-twice。用整数验证可以发现错误：$2^3 \cdot 2^3 = 64$，而不是$2^9$。
:::

::: check chk:rexp-laws
1. 化简$5^{\sqrt{3}} \cdot 5^{2 - \sqrt{3}}$和$\left(7^{\sqrt{2}}\right)^{\sqrt{8}}$。
2. 把$\dfrac{4^{\pi}}{2^{\pi}}$写成一个幂。
3. $\left(3^{\sqrt{2}}\right)^2$等于$3^{\sqrt{2} + 2}$还是等于$3^{2\sqrt{2}}$？
4. 找出两个有理数，位于$\sqrt{2}$和$1.415$之间。
:::
