---
title: 等差数列中的素数定理
---

到$10^6$为止，模8的四个奇数类分别有19 552、19 653、19 623和19 669个素数。$\operatorname{li}(10^6)$的四分之一是$19\,656.6$。因此各部分的份额几乎相等，@fig:anpr-counts显示了这些微小的差异。

::: figure fig:anpr-counts {fig=t3-anpr-counts width=0.95}
$\pi(x; 8, a) - \frac14 \pi(x)$对$x \le 10^5$（$a = 1$与$3$，实线）、$5$（虚线）和$7$（点划线）的差值。在右端每个类约有2 400个素数，差值始终低于40。
:::

在第三章中，素数定理来自一个事实：$\zeta(s)$在直线$\sigma = 1$上没有零点。对一个类，我们需要它对所有模$q$的$L(s, \chi)$成立。

::: theorem thm:anpr-line (线上没有零点)
设$\chi$为模$q$的特征。

1. 若$\chi \ne \chi_0$，则$L(1 + it, \chi) \ne 0$对所有实数$t$成立。
2. 若$\chi = \chi_0$，则$L(1 + it, \chi_0) \ne 0$对所有实数$t \ne 0$成立，且$L(s, \chi_0)$在$s = 1$处有一个单极点。
:::

::: proof
*主角*。这里 $L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$。对于 $\sigma = 1$，我们有 $|p^{-s}| = \frac1p < 1$，因此有限乘积中的任何因子都不为 0。由 @thm:gz-no-zeros-line可知，$\zeta(1 + it) \ne 0$对 $t \ne 0$成立。极点是 @prop:anch-continuation的一部分。

$\chi \ne \chi_0$且$t = 0$的情形。这是@thm:anpr-nonvanishing。

$\chi \ne \chi_0$且$t \ne 0$的情形。设$\sigma > 1$。若$p \nmid q$，写成$\chi(p)^k p^{-ikt} = e^{i\alpha}$，其中$\alpha$是实数，依赖于$p$和$k$。分别取@eq:anpr-log-l在$\chi_0$于$\sigma$、$\chi$于$\sigma + it$、$\chi^2$于$\sigma + 2it$处的实部，权重为3、4和1：
$$ \log \big| L(\sigma, \chi_0)^3 \, L(\sigma + it, \chi)^4 \, L(\sigma + 2it, \chi^2) \big| = \sum_{p \nmid q} \sum_{k \ge 1} \frac{3 + 4 \cos \alpha + \cos 2\alpha}{k \, p^{k\sigma}} \ge 0 , $$ {#eq:anpr-three-four-one}
因为 $3 + 4 \cos \alpha + \cos 2\alpha = 2 (1 + \cos \alpha)^2$。所以其绝对值至少为1。

假设 $L(1 + it, \chi) = 0$。则 $|L(\sigma + it, \chi)| \le C (\sigma - 1)$ 对于 $1 < \sigma \le 2$ 成立。另外 $L(\sigma, \chi_0) \le \zeta(\sigma) \le \frac{2}{\sigma - 1}$。第三个因子在 $\sigma \to 1$ 时有界：若 $\chi^2 \ne \chi_0$，则 $L(s, \chi^2)$ 在 $\sigma > 0$ 上是全纯的。若 $\chi^2 = \chi_0$，唯一的极点位于 $s = 1$，且 $1 + 2it$ 是另一个点，因为 $t \ne 0$。因此该乘积为 $O\big( (\sigma - 1)^{4 - 3} \big)$ 且趋于 0。这与 @eq:anpr-three-four-one 相矛盾。
:::

对于$t = 0$和一个实数$\chi$，该论证不成立，因为$\chi^2 = \chi_0$在其点$1 + 2it = 1$处有极点。因此第5.4节是必要的，这条线无需其他内容。

::: theorem thm:anpr-prime-number (一个剩余类中的素数定理)
设 $q \ge 1$ 和 $\gcd(a, q) = 1$。对于 $x \to \infty$
$$ \psi(x; q, a) \sim \frac{x}{\varphi(q)} , \qquad \theta(x; q, a) \sim \frac{x}{\varphi(q)} , \qquad \pi(x; q, a) \sim \frac{\operatorname{li}(x)}{\varphi(q)} . $$ {#eq:anpr-prime-number}
所以 $\frac{\pi(x; q, a)}{\pi(x)} \to \frac{1}{\varphi(q)}$。
:::

这是**等差数列中的素数定理**。

::: proof
*第一步：级数。* 若$a_n = \Lambda(n)$，则$n \equiv a \pmod q$；若不然，则$a_n = 0$。于是有$a_n \ge 0$，且由@eq:anpt-psi-bound得$A(x) = \psi(x; q, a) \le \psi(x) \le 4x$。对于$\sigma > 1$，函数@eq:anpr-log-l的导数为$\frac{L'(s, \chi)}{L(s, \chi)} = -\sum \chi(n) \Lambda(n) n^{-s}$。由@eq:anch-class-sum
$$ F(s) = \sum_{n = 1}^\infty \frac{a_n}{n^s} = -\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \frac{L'(s, \chi)}{L(s, \chi)} . $$ {#eq:anpr-class-series}

*第2步：直线$\sigma = 1$。* 设$\chi \ne \chi_0$。满足$\sigma > 0$和$L(s, \chi) \ne 0$的$s$组成的集合是开集，由@thm:anpr-line可知，它包含所有满足$\sigma \ge 1$的$s$。在这个集合上，该商是全纯的。对于$\chi_0$，函数$g(s) = (s - 1) L(s, \chi_0)$在$\sigma > 0$上全纯，在满足$\sigma \ge 1$的范围内没有零点。所以$-\frac{L'(s, \chi_0)}{L(s, \chi_0)} = \frac{1}{s - 1} - \frac{g'(s)}{g(s)}$，在1处有简单极点，留数为1。合起来，$F(s) - \frac{1}{\varphi(q)} \cdot \frac{1}{s - 1}$在包含所有满足$s$且$\sigma \ge 1$的点的开集上全纯。

*第3步：陶伯型定理。* 由@thm:anpt-tauberian(b)取$c = \frac{1}{\varphi(q)}$，得到$\psi(x; q, a) \sim \frac{x}{\varphi(q)}$。

*第4步：从$\psi$到$\pi$。* 形如$p^k$的素数幂，其中$k \ge 2$，其贡献至多为$\psi(x) - \theta(x) \le 8 \sqrt x$（@eq:anpt-psi-theta）。因此$\theta(x; q, a) \sim \frac{x}{\varphi(q)}$。通过部分求和得$\pi(x; q, a) = \frac{\theta(x; q, a)}{\log x} + \int_2^x \frac{\theta(t; q, a)}{t \log^2 t} \, dt$。由于$\theta(t; q, a) \le 4t$，该积分至多为$4 \int_2^x \frac{dt}{\log^2 t} = O\big( \frac{x}{\log^2 x} \big)$。所以$\pi(x; q, a) \sim \frac{1}{\varphi(q)} \cdot \frac{x}{\log x} \sim \frac{\operatorname{li}(x)}{\varphi(q)}$。
:::

该定理是对一个固定的$q$和$x \to \infty$陈述的。当$q = 10^6$且$x = 10^6$时，每个类在不超过$x$的范围内至多有一个数，大多数类中没有素数。对$q$的依赖是第八章的内容，它重新引出了第5.4节的下界。

::: check chk:anpr-asymptotic
1. @eq:anpr-three-four-one对$\chi = \chi_0$且$t \ne 0$时说明了什么？
2. 若$\gcd(a, q) > 1$，求$\frac{\psi(x; q, a)}{x}$的极限。
3. 末位是1或9的素数占多少比例？
:::
