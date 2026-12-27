---
title: 答案与解法
---

## 自我检测

::: answer chk:anpt-opening
1. 关于$\frac{1000}{\log 10^8} = 54.3$。
2. 在$x = 10$处，误差是$0.3$和$1.1$，所以$\frac{x}{\log x}$更好。在$10^2$处它仍然更好，为$3.3$对$4.1$。从$10^3$起，$\operatorname{li}(x)$更好。
3. 五个值不能决定一个极限。大于1的值即使下降，极限也可能是1；而从$10^3$起，这些值确实在下降。
:::

::: answer chk:anpt-equivalents
1. 它们是$4, 8, 16, 32, 64$，然后是$9, 27, 81$，以及$25$和$49$。共十个。
2. 取$x = p_n$。则$n \ge \frac{c\, p_n}{\log p_n}$，所以$\log n \ge \log p_n - \log \log p_n + \log c$。又有$n \le p_n$。两边除以$\log p_n$。$\frac{\log n}{\log p_n}$的两个界都趋于1。
3. $\frac{x}{\log x - a} = \frac{x}{\log x} \cdot \frac{1}{1 - a/\log x} = \frac{x}{\log x} + \frac{ax}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$。所以$a = 1$。
:::

::: answer chk:anpt-line
1. 在$s = 1$处留数为1；在重数为$m$的零点处，留数为$-m$。
2. 我们用它说明$\frac{s}{s - 1}$在$1 + it$附近有界，并且那里的唯一奇点来自一个零点。当$t = 0$时，函数$\Phi$在1处全纯。于是两个极限都是0，此论证不适用。
3. $(\sigma - 1)\, \lvert \Phi(\sigma + it) \rvert$的上极限至多为$\frac{\lvert 1 + it \rvert}{10} \le \frac{\sqrt{82}}{10} < 1$。该极限也等于$m$，而$m$是整数。所以$m = 0$：不存在这样的零点。
:::

::: answer chk:anpt-tauberian
1. 在$C_+$上需要它，在$C_-'$上估计$g_T$也需要它。没有它，被积函数在$C_+$上的界为$\frac{B e^{-xT}}{x} \cdot e^{xT} \cdot \frac1R = \frac{B}{xR}$。它在$\pm iR$附近无界，且在$C_+$上的积分发散。
2. $g(z) = \frac{1}{z + 1}$，它在$z \ne -1$时全纯。两者之差是$1 - (1 - e^{-T}) = e^{-T}$。
3. $F(s) = \sum_{k \ge 0} 2^{-ks} = \frac{1}{1 - 2^{-s}}$，它的所有极点的实部都是$\sigma = 0$。所以假设在$c = 0$时成立。这里$A(x) = \lfloor \frac{\log x}{\log 2} \rfloor + 1$，且$\frac{A(x)}{x} \to 0$。
:::

::: answer chk:anpt-wiener-ikehara
1. 乘积为$8$、$2 \cdot 4$、$4 \cdot 2$和$2 \cdot 2 \cdot 2$，所以$h(8) = 4$。这个法则给出$h(1) + h(2) + h(4) = 1 + 1 + 2 = 4$。（在这个法则中，$d$是除最后一个因子外所有因子的乘积。）
2. 在弱界证明的第1步，以及第4步和第5步中用到。第2步和第4步用到$A(x) \ge 0$。
3. 不能。对每个$c$，函数$F(s) - \frac{c}{s - 1}$在$s = 1$附近无界，所以不能连续延拓到这一点。
:::

::: answer chk:anpt-mobius
1. 数值为$1, -1, -1, 0, -1, 1, -1, 0, 0, 1$和$M(10) = -1$。第二个和是$1 - \frac12 - \frac13 - \frac15 + \frac16 - \frac17 + \frac{1}{10} = \frac{19}{210} = 0.0905$。
2. 无平方因子数的密度为$\frac{6}{\pi^2}$。两类数的个数相差$M(x) = o(x)$。因此每类数的密度为$\frac{3}{\pi^2} = 0.304$。
3. 仍然 $-2\gamma$，因为级数 $\sum \frac{\mu(n)}{n}$ 收敛于 0。
:::

::: answer chk:anpt-selberg
1. 这些值是$0$、$\log^2 2$、$\log 2 \log 4 + \log^2 2 = 3 \log^2 2$、$2 \log 2 \log 3$和$0$。对于$n = 6$，其因数和$1, 2, 3, 6$为$\log^2 2 + \log^2 3 + 2 \log 2 \log 3 = (\log 2 + \log 3)^2 = \log^2 6$。
2. 对于恰好有一个或恰好有两个不同质因数的$n$。
3. $h(1) = 4\gamma^2 - 2\gamma = 0.178$和$\log^2 1 = 0$。$h(2) = 2 \log 2 - 4\gamma + 4\gamma^2 = 0.410$和$\log^2 2 = 0.480$。一般来说，这些函数彼此并不接近。对于质数$n$，有$h(n) = 2 \log n - 4\gamma + 4\gamma^2$，当$n$很大时，它远小于$\log^2 n$。只有和一致。
:::

::: answer chk:anpt-uses
1. $\pi(10^{100}) - \pi(10^{99})$大约是$\frac{10^{100}}{100 \log 10} - \frac{10^{99}}{99 \log 10} = 3.9 \cdot 10^{97}$。
2. 根是$e^{\theta(n)/n}$，它趋于$e$。
3. 是的，因为只有$\pi(\sqrt x)$个正方形。对于$x = 10^6$，有$\pi(1000) = 168$个。
:::

::: answer chk:anpt-computing
1. 这里$a = \pi(\sqrt{30}) = 3$。我们得到$\phi(30, 1) = 15$、$\phi(30, 2) = 15 - \phi(10, 1) = 10$和$\phi(30, 3) = 10 - \phi(6, 2) = 10 - 2 = 8$。所以$\pi(30) = 8 + 3 - 1 = 10$。
2. $V = \{100, 50, 33, 25, 20, 16, 14, 12, 11, 10, 9, 8, \dots, 1\}$。对于$p = 7$，只有满足$v \ge 49$的项改变，这些值是100和50。
3. 当循环到达$p$时，所有小于$p$的质数都已使用。因此，所有不超过$p$的合数都已被移除，因为它们都有一个小于$p$的质因数。接着是$S(p) = \pi(p)$和$S(p - 1) = \pi(p - 1)$。它们不同，当且仅当$p$是质数。
:::

## 练习题

::: solution exr:anpt-prime-sum
用部分求和，质数处取1，其余取$f(t) = t$，得到$\sum_{p \le x} p = x\, \pi(x) - \int_2^x \pi(t)\, dt$。第一项是$\sim \frac{x^2}{\log x}$。

分部积分得到$\int_2^x \frac{t}{\log t}\, dt = \frac{x^2}{2 \log x} - \frac{2}{\log 2} + \frac12 \int_2^x \frac{t}{\log^2 t}\, dt$。最后一个积分在$\sqrt x$之前至多为$\frac{x}{\log^2 2}$，此后至多为$\frac{x^2}{\log^2 \sqrt x}$。所以$\int_2^x \frac{t}{\log t}\, dt \sim \frac{x^2}{2 \log x}$。它趋于无穷大，且$\pi(t) \sim \frac{t}{\log t}$，所以$\int_2^x \pi(t)\, dt \sim \frac{x^2}{2 \log x}$也趋于无穷大。它们的差是$\sim \frac{x^2}{2 \log x}$。

对于$x = 10^6$，和是$37\,550\,402\,023$，商是$1.0376$。
:::

::: solution exr:anpt-log-square
分部积分得到$\int_2^x \frac{dt}{\log^2 t} = \frac{x}{\log^2 x} - \frac{2}{\log^2 2} + 2 \int_2^x \frac{dt}{\log^3 t}$。在$\sqrt x$处截断最后一个积分。它至多为$\frac{\sqrt x}{\log^3 2} + \frac{x}{\log^3 \sqrt x} = \frac{\sqrt x}{\log^3 2} + \frac{8x}{\log^3 x}$。对于$x \ge 2$，两项和常数都是$O\big( \frac{x}{\log^3 x} \big)$。

对于$x = 10^6$，积分是$6247.0$，且$\frac{x}{\log^2 x} = 5239.2$。误差仍然很大，因为$\frac{2}{\log x}$是$0.14$。
:::

::: solution exr:anpt-doubling
@cor:anpt-short-intervals与$\varepsilon = 1$相加，得到$\pi(2x) - \pi(x) \sim \frac{x}{\log x} \sim \pi(x)$。对于$x = 10^6$，$(x, 2x]$中有$70\,435$个质数，且$\frac{70\,435}{78\,498} = 0.897$。
:::

::: solution exr:anpt-powers-of-two
不成立。假设对所有$n \ge n_0$都存在一个。不同的$n$产生不同的幂次。配对$p_n, p_{n + 1}$满足$n \ge n_0$，再加上$p_{n + 1} \le x$，会给出至少$\pi(x) - n_0$个不超过$x$的2的幂。但不超过$x$的2的幂只有$\lfloor \frac{\log x}{\log 2} \rfloor + 1$个。当$x$很大时，它小于$\pi(x) - n_0$，因为$\pi(x) \sim \frac{x}{\log x}$。
:::

::: solution exr:anpt-transfer-log
使用@prop:anpt-transfer与$E(x) = \frac{x}{\log^2 x}$。我们有$\frac{E(x)}{\log x} = \frac{x}{\log^3 x}$，且$\frac{\sqrt x}{\log x}$小于一个常数乘以这个量。积分是$\int_2^x \frac{dt}{\log^4 t}$。在$\sqrt x$处截断：它至多为$\frac{\sqrt x}{\log^4 2} + \frac{16x}{\log^4 x} = O\big( \frac{x}{\log^3 x} \big)$。
:::

::: solution exr:anpt-minus-one
1. 对于$\log x \ge 2 \lvert a \rvert$，几何级数给出$\frac{x}{\log x - a} = \frac{x}{\log x} + \frac{ax}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$。由@prop:anpt-li-expansion，取$K = 2$并结合假设，得$\pi(x) = \frac{x}{\log x} + \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$。相减。对于$a \ne 1$，差值大小为$\frac{x}{\log^2 x}$；对于$a = 1$，它是$O\big( \frac{x}{\log^3 x} \big)$。所以当$x$很大时，$a = 1$是最好的。
2. $\pi(x) - \frac{x}{\log x - a}$ 的差异如下。

| $x$ | $a = 1$ | $a = 1.08366$ |
| --- | --- | --- |
| $10^6$ | $467.6$ | $-45.2$ |
| $10^{12}$ | $57\,718\,368$ | $-60\,615\,397$ |

在$10^6$处，勒让德的值好十倍。在$10^{12}$处，两者几乎相等，$a = 1$略好。
:::

::: solution exr:anpt-dense
设$0 < a < b$。我们找满足$a < \frac pq < b$的质数。设$\varepsilon = \frac{b - a}{2a}$，使得$(1 + \varepsilon)\, a = \frac{a + b}{2} < b$。取一个很大的质数$q$，使得$aq \ge x_0(\varepsilon)$。由@cor:anpt-short-intervals，存在质数$p$，满足$aq < p \le (1 + \varepsilon)\, aq < bq$。两边除以$q$。
:::

::: solution exr:anpt-reciprocal-log
1. 由于$p_n \sim n \log n$，当$n$很大时，有$p_n \ge \frac12 n \log n$，也有$p_n \ge n$。所以当$n$很大时，有$\frac{1}{p_n \log p_n} \le \frac{2}{n \log^2 n}$。级数$\sum \frac{1}{n \log^2 n}$收敛，因为$\int_2^\infty \frac{dt}{t \log^2 t}$是有限的。
2. 设$f(t) = \frac{1}{t \log t}$，使得$-f'(t) = \frac{\log t + 1}{t^2 \log^2 t}$。在$x$与$Y$之间用部分求和，再取$Y \to \infty$，得到
$$ \sum_{p > x} \frac{1}{p \log p} = -\frac{\pi(x)}{x \log x} + \int_x^\infty \pi(t)\, \frac{\log t + 1}{t^2 \log^2 t}\, dt . $$
第一项是$O\big( \frac{1}{\log^2 x} \big)$。当$t \to \infty$时，被积函数是$\frac{1 + o(1)}{t \log^2 t}$，所以积分是$\frac{1 + o(1)}{\log x}$。

对于$x = 10^7$，有$\frac{1}{\log x} = 0.0620$。所以整个和大约是$1.5746 + 0.0620 = 1.6366$。该级数收敛很慢：不超过$10^7$的质数留下的误差是$0.06$。素数定理给出了这个误差。
:::

::: solution exr:anpt-mobius-to-psi
设 $F(y) = \sum_{n \le y} f(n)$ 与 $f = \log - \tau + 2\gamma$。由 @eq:ands-log-factorial 和 @thm:ands-divisor，三个求和式的主项分别为 $y \log y - y$、$-y \log y - (2\gamma - 1)\, y$ 和 $2\gamma y$。它们的和为 0。因此存在一个常数 $C$，满足 $\lvert F(y) \rvert \le C \sqrt y$ 对于 $y \ge 1$ 成立。

把@eq:anpt-mobius-bridge对$n \le x$求和，并用@lem:ands-hyperbola，取$\frac xz$和$z$，其中$z \ge 1$固定且$x \ge z$：
$$ \psi(x) - \lfloor x \rfloor = \sum_{a \le x/z} \mu(a)\, F\Big( \frac xa \Big) + \sum_{b \le z} f(b)\, M\Big( \frac xb \Big) - M\Big( \frac xz \Big)\, F(z) - 2\gamma . $$
第一个和的绝对值至多为$C \sqrt x \sum_{a \le x/z} \frac{1}{\sqrt a} \le C \sqrt x \cdot 2 \sqrt{\frac xz} = \frac{2Cx}{\sqrt z}$。第二个和只有有限项，且当$x \to \infty$时每项都是$o(x)$，因为$M(x) = o(x)$，且$b$有界。第三个项也是$o(x)$。所以
$$ \limsup_{x \to \infty} \frac{\lvert \psi(x) - \lfloor x \rfloor \rvert}{x} \le \frac{2C}{\sqrt z} $$
对于每个$z \ge 1$。设$z \to \infty$。极限为 0，且$\psi(x) \sim x$。
:::

::: solution exr:anpt-k-primes
对于$k = 1$这是素数定理。设$k \ge 2$和$j = k - 1$，并设$l = \log \log x$。所有常数依赖于$k$。

*两个和。* 设$\Omega(m)$是$m$的质因数个数（计重数），并设$S(x) = \sum \frac1m$对所有满足$\Omega(m) = j$的$m \le x$求和。我们要证$S(x) = \frac{l^j}{j!} + O(l^{j - 1})$。设$P(x) = \sum_{p \le x} \frac1p = l + O(1)$（@thm:ands-mertens）。恰有$j$个不同质因数的$m$，恰好来自$j!$个有序质数元组；其他$m$来自更少的元组。所以$j!\, S(x) \ge P(x^{1/j})^j = (l + O(1))^j$。另一方面，含不同质因数的$m$对$j!\, S(x)$的贡献至多为$P(x)^j$。其余项（$j = 1$时没有）形如$p^2 m'$，其中$\Omega(m') = j - 2$，它们贡献至多为$j! \sum_p \frac{1}{p^2} \cdot P(x)^{j - 2} = O(l^{j - 1})$。

同样地，用有序元组和$\log m = \log p_1 + \dots + \log p_j$，
$$ \sum_{m \le x,\ \Omega(m) = j} \frac{\log m}{m} \le j \sum_{p \le x} \frac{\log p}{p} \cdot P(x)^{j - 1} = O(l^{j - 1} \log x) . $$

*上界。* 写$n = mq$，其中$q$是$n$的最大质因数。则$\Omega(m) = j$，且$m$中每个质数都不超过$q \le \frac xm$。所以$m \le \big( \frac xm \big)^{k - 1}$，从而$m \le x^{1 - 1/k}$和$\frac xm \ge x^{1/k}$。因此$\pi_k(x) \le \sum_m \pi(\frac xm)$对这些$m$求和。设$\varepsilon > 0$。当$x$很大时，每个$\pi(\frac xm)$都不超过$(1 + \varepsilon) \frac{x}{m \log(x/m)}$。由$u = \frac{\log m}{\log x} \le 1 - \frac1k$有$\log \frac xm = (1 - u) \log x$和$\frac{1}{1 - u} = 1 + \frac{u}{1 - u} \le 1 + ku$。所以
$$ \pi_k(x) \le \frac{(1 + \varepsilon)\, x}{\log x} \Big( S(x) + \frac{k}{\log x} \sum_{m \le x,\ \Omega(m) = j} \frac{\log m}{m} \Big) = \frac{(1 + \varepsilon)\, x}{\log x} \Big( \frac{l^j}{j!} + O(l^{j - 1}) \Big) . $$

*下界。* 只取满足$\Omega(m) = j$的$m \le y = x^{1/(2k)}$，以及满足$y < q \le \frac xm$的质数$q$。则$q$是$mq$的最大质因数，所以不同的配对给出不同的$n$。这给出当$x$很大时的$\pi_k(x) \ge \sum_{m \le y} \big( \pi(\frac xm) - y \big) \ge (1 - \varepsilon) \frac{x}{\log x}\, S(y) - y^2$。这里$y^2 \le \sqrt x$，且$\log \log y = l - \log 2k$。所以$S(y) = \frac{l^j}{j!} + O(l^{j - 1})$。由于$\varepsilon$是任意正数，结论得证。
:::

::: solution exr:anpt-newman-power
选$R$和$0 < R < 1$，使闭圆盘$\lvert w - 1 \rvert \le R$落在开集内。在这个圆盘上取$\lvert f(w) \rvert \le B$。设$f_N(w) = \sum_{n < N} a_n w^n$，并且
$$ K(w) = \frac{(w - w_+)(w - w_-)}{R^2} , \qquad K(1) = \frac{\lvert 1 - w_+ \rvert^2}{R^2} = 1 . $$
点 0 在圆盘外。因此，用$C$——圆周$\lvert w - 1 \rvert = R$，留数定理给出
$$ f(1) - f_N(1) = \frac{1}{2\pi i} \oint_C \big( f(w) - f_N(w) \big)\, w^{-N} K(w)\, \frac{dw}{w - 1} . $$

*因子。* 设$w = 1 + Re^{i\varphi}$和$w_\pm = 1 + Re^{\pm i\varphi_0}$。则$\lvert w \rvert^2 = 1 + 2R \cos \varphi + R^2$，当$\varphi = \varphi_0$时它为 1。所以$\lvert w \rvert^2 - 1 = 2R(\cos \varphi - \cos \varphi_0)$。又有$(e^{i\varphi} - e^{i\varphi_0})(e^{i\varphi} - e^{-i\varphi_0}) = e^{i\varphi}(2 \cos \varphi - 2 \cos \varphi_0)$。所以
$$ \lvert K(w) \rvert = \lvert 2 \cos \varphi - 2 \cos \varphi_0 \rvert = \frac{\big\lvert \lvert w \rvert^2 - 1 \big\rvert}{R} . $$
我们记作$r = \lvert w \rvert$。在$C$上有$\frac{\lvert dw \rvert}{\lvert w - 1 \rvert} = d\varphi$，因此若不写出$\frac{dw}{w - 1}$，只对被积函数用界$b$，其贡献至多为$b$。

在单位圆内。设$\varepsilon_N$为$\lvert a_n \rvert$在$n \ge N$上的最小上界。对于$r < 1$，有$\lvert f(w) - f_N(w) \rvert \le \varepsilon_N \frac{r^N}{1 - r}$。该上界为$\frac{\varepsilon_N}{1 - r} \cdot \frac{1 - r^2}{R} \le \frac{2\varepsilon_N}{R}$，且其趋于0。

*外面，$f$的部分。* 对于$r > 1$，有$r \le 1 + R \le 2$，所以$\lvert K(w) \rvert \le \frac{3(r - 1)}{R}$。对于$j \ge 1$，有$r^j \ge 1 + j(r - 1)$，所以$r^{-j}(r - 1) \le \frac1j$。取$j = N$时，界为$\frac{3B}{RN}$，它趋于0。

*外面，$f_N$的部分。* 其界为$\frac3R \sum_{n < N} \lvert a_n \rvert\, r^{-(N - n)}(r - 1)$。固定数$H$，令$N > H$。满足$n \ge H$的项之和至多为$\varepsilon_H \sum_{j \ge 1} r^{-j}(r - 1) = \varepsilon_H$。满足$n < H$的项之和至多为$\frac{\varepsilon_0 H}{N - H}$。当$N \to \infty$时，这一部分的上界至多为$\frac{3 \varepsilon_H}{R}$。这对每个$H$都成立，且$\varepsilon_H \to 0$。所以极限为0。

各个部分趋于 0，且 $f_N(1) \to f(1)$。需要条件 $a_n \to 0$：对于 $a_n = (-1)^n$，函数 $\frac{1}{1 + w}$在 1 处是全纯的，但级数发散。
:::

::: solution exr:anpt-liouville
*第一种方法。* 数$1 + \lambda(n)$为0或2，它们的和为$\lfloor x \rfloor + L(x) = O(x)$。由@exr:ands-squarefree-series，$\lambda(n)$的级数为$\frac{\zeta(2s)}{\zeta(s)}$。函数$\zeta(2s)$在$\sigma > \frac12$上全纯，且$\frac{1}{\zeta(s)}$在包含所有满足$\sigma \ge 1$的$s$的开集上全纯。因此，取$c = 1$时，$\zeta(s) + \frac{\zeta(2s)}{\zeta(s)}$满足@thm:anpt-tauberian的假设。这给出$\lfloor x \rfloor + L(x) \sim x$，所以$L(x) = o(x)$。

*第二种方法。* 写$n = d^2 m$。$\lambda$的公式给出$L(x) = \sum_{d \le \sqrt x} M\big( \frac{x}{d^2} \big)$。设$\varepsilon > 0$。存在常数$C_\varepsilon$，使得对所有$y \ge 1$都有$\lvert M(y) \rvert \le \varepsilon y + C_\varepsilon$。因此$\lvert L(x) \rvert \le \varepsilon x \sum_d \frac{1}{d^2} + C_\varepsilon \sqrt x$，且$\limsup \frac{\lvert L(x) \rvert}{x} \le \varepsilon\, \zeta(2)$。这对每个$\varepsilon > 0$都成立。

数值为$L(10^2) = -2$、$L(10^4) = -94$和$L(10^6) = -530$。
:::

::: solution exr:anpt-one-sided
1. 设$b_n = a_n + 1 \ge 0$。各项之和为$A(x) + \lfloor x \rfloor = O(x)$，级数为$F(s) + \zeta(s)$，常数为$c + 1$。由第(b)部分，$\frac{A(x) + \lfloor x \rfloor}{x} \to c + 1$。减去$\frac{\lfloor x \rfloor}{x} \to 1$。
2. 可以假设$K > 0$。$\overline{a_n}$的级数为$\overline{F(\bar s)}$。它以同样的方式延拓到该开集的镜像，常数为$\bar c$。所以$\operatorname{Re} a_n = \frac12 (a_n + \overline{a_n})$的级数常数为$\operatorname{Re} c$，$\operatorname{Im} a_n$的级数常数为$\operatorname{Im} c$。数$\frac{\operatorname{Re} a_n}{K}$和$\frac{\operatorname{Im} a_n}{K}$是实数，且至少为$-1$。对每个数用第1部分，再乘以$K$。
3. 当$n$为偶数时，这些项为$a_n = -n$。它们没有下界，所以该序列没有正倍数满足第1部分的条件。
:::

::: solution exr:anpt-ordered-products
1. 对实数$s > 1$，每一项$n^{-s}$随$n \ge 2$增大而减小，所以$\zeta$严格递减且连续。当$s \to 1$时，它趋于无穷；当$s \to \infty$时，它趋于1。因此，它恰好一次取到值2。$\sigma > \rho$时，有$\lvert \zeta(s) - 1 \rvert \le \zeta(\sigma) - 1 < 1$。由$k$个因子相乘得到$n$的个数，是$n^{-s}$在$(\zeta(s) - 1)^k$中的系数。在实点$\sigma$处，所有项都$\ge 0$，且对$k$的和有限。因此，在$s$，可以交换对$n$和$k$的求和次序，且@eq:anpt-ordered-series对$\sigma > \rho$成立。
2. 假设 $\zeta(\rho + it) = 2 = \zeta(\rho)$。差值的实部是 $\sum_{n \ge 1} n^{-\rho} \big( 1 - \cos(t \log n) \big) = 0$。所有项都是 $\ge 0$，因此全部为 0。对于 $n = 2$ 和 $n = 3$，这表示 $t \log 2 = 2\pi a$ 和 $t \log 3 = 2\pi b$，其中 $a$ 和 $b$ 为整数。若 $t \ne 0$，则 $a$ 和 $b$ 不为 0 且符号相同。于是 $a \log 3 = b \log 2$，所以 $3^{\lvert a \rvert} = 2^{\lvert b \rvert}$。这与唯一分解性矛盾。因此 $t = 0$。
3. 有$\zeta'(\rho) = -\sum \frac{\log n}{n^\rho} < 0$，所以$2 - \zeta(s)$在$\rho$处有简单零点。由第1和第2部分，它在$\sigma \ge \rho$时没有其他零点。所以，$F(s) - \frac{c}{s - \rho}$（其中$c = -\frac{1}{\zeta'(\rho)}$）在包含所有满足$\sigma \ge \rho$的$s$的开集上全纯。特别地，直到该直线为止，它是$C^1$。由@prop:ands-integral-formula和@cor:anpt-ikehara-power，$\sum_{n \le x} h(n) \sim C x^\rho$成立，其中$C = \frac c\rho = -\frac{1}{\rho\, \zeta'(\rho)}$。取$\rho = 1.728647$和$\zeta'(\rho) = -1.81815$，它等于$C = 0.318174$。
:::

::: solution exr:anpt-elementary
$O$中的常数是绝对的。我们使用$\psi(y) \le 4y$表示$y \ge 1$，并使用$\sum_{n \le x} \frac{\Lambda(n)}{n} = \log x + O(1)$（@thm:ands-mertens）。

*第1部分。* 由分部求和公式，$\sum_{n \le x} \Lambda(n) \log n = \psi(x) \log x + O(x)$。把它和$\psi(y) = y + R(y)$代入@eq:anpt-selberg-lambda。主项抵消，且对$x \ge 1$
$$ R(x) \log x + \sum_{n \le x} \Lambda(n)\, R\Big( \frac xn \Big) = O(x) . $$
称其为(A)。设$x \ge 2$。用$\log x$乘(A)。然后取在$\frac xm$处的(A)，用$\Lambda(m)$乘它，再对$m \le x$求和：
$$ \sum_{m \le x} \Lambda(m)\, R\Big( \frac xm \Big) \log \frac xm + \sum_{mn \le x} \Lambda(m) \Lambda(n)\, R\Big( \frac{x}{mn} \Big) = O\Big( x \sum_{m \le x} \frac{\Lambda(m)}{m} \Big) = O(x \log x) . $$
将第二个方程从第一个方程中减去。由于 $\log x - \log \frac xm = \log m$，
$$ R(x) \log^2 x = -\sum_{n \le x} \Lambda(n) \log n\; R\Big( \frac xn \Big) + \sum_{ab \le x} \Lambda(a) \Lambda(b)\, R\Big( \frac{x}{ab} \Big) + O(x \log x) . $$
取绝对值。两个权重之和为$\Lambda_2(n)$。

*第2部分。* 设$b_1 = 0$，并对$n \ge 2$设$b_n = \Lambda_2(n) - 2 \int_{n - 1}^n \log t\, dt$。由@eq:anpt-selberg-lambda，和$\beta(y) = \sum_{n \le y} b_n$为$O(y)$。设$G(y) = \psi(y) + y$。该函数递增，$G(y) \le 5y$，且
$$ \big\lvert \lvert R(y) \rvert - \lvert R(y') \rvert \big\rvert \le G(y) - G(y') \qquad (y \ge y' \ge 1) . $$
设$N = \lfloor x \rfloor$。分部求和给出
$$ \sum_{n \le x} b_n \Big\lvert R\Big( \frac xn \Big) \Big\rvert = \sum_{n < N} \beta(n) \Big( \Big\lvert R\Big( \frac xn \Big) \Big\rvert - \Big\lvert R\Big( \frac{x}{n + 1} \Big) \Big\rvert \Big) + \beta(N) \Big\lvert R\Big( \frac xN \Big) \Big\rvert . $$
以$\lvert \beta(n) \rvert \le Cn$计，则至多为$C \sum_{n < N} n \big( G(\frac xn) - G(\frac{x}{n + 1}) \big) + O(x)$。对$n$的求和至多为$\sum_{n \le N} G(\frac xn) \le 5x \sum_{n \le N} \frac1n = O(x \log x)$。因此可将$\Lambda_2(n)$替换为$2 \int_{n - 1}^n \log t\, dt$。

当$n - 1 \le t \le n$时，数$\lvert R(\frac xn) \rvert$和$\lvert R(\frac xt) \rvert$至多相差$G(\frac{x}{n - 1}) - G(\frac xn)$。权重至多为$2 \log n \le 2(n - 1)$。所以同一个和也界定了积分中将$R(\frac xn)$换成$R(\frac xt)$时的误差。积分其余部分从$N$到$x$的部分为$O(\log x)$。结果是
$$ \lvert R(x) \rvert \log^2 x \le 2 \int_1^x \Big\lvert R\Big( \frac xt \Big) \Big\rvert \log t\, dt + O(x \log x) . $$
设$x = e^\xi$和$t = e^{\xi - u}$。则$\lvert R(\frac xt) \rvert\, dt$变为$e^u \lvert V(u) \rvert\, e^{\xi - u}\, du = e^\xi \lvert V(u) \rvert\, du$。除以$e^\xi$。这就是$\xi \ge 1$时的断言。

*第3部分。* 取$t = e^u$，由分部求和得到
$$ \int_0^\xi V(u)\, du = \int_1^x \frac{\psi(t)}{t^2}\, dt - \log x = \sum_{n \le x} \frac{\Lambda(n)}{n} - \frac{\psi(x)}{x} - \log x = O(1) . $$
$[a, b]$的积分是两个此类积分的差，因此其绝对值最多为一个常数$C_0$。

设 $2 \le x < y \le 2x$。取 @eq:anpt-selberg-lambda 在 $y$ 和 $x$ 处的差值。所有项均为 $\ge 0$，所以
$$ (\psi(y) - \psi(x)) \log x \le 2y \log y - 2x \log x + O(x) = 2(y - x) \log x + 2y \log \frac yx + O(x) . $$
所以$0 \le \psi(y) - \psi(x) \le 2(y - x) + O\big( \frac{x}{\log x} \big)$。减去$y - x$，得$\lvert R(y) - R(x) \rvert \le (y - x) + O\big( \frac{x}{\log x} \big)$。取$x = e^u$和$y = e^{u + v}$，再除以$e^{u + v}$：
$$ \lvert V(u + v) \rvert \le \lvert V(u) \rvert + (1 - e^{-v}) + O\Big( \frac1u \Big) \le \lvert V(u) \rvert + v + O\Big( \frac1u \Big) . $$
对于$1 \le u$我们有$x \ge e$，因此这证明了结论。

*第四部分。* $V$有界，所以$\alpha$是有限的。设$\beta = \limsup_{\xi \to \infty} \frac1\xi \int_0^\xi \lvert V(u) \rvert\, du$。

*首先，$\alpha \le \beta$。* 有$\int_0^\xi (\xi - u)\, \lvert V(u) \rvert\, du = \int_0^\xi \big( \int_0^w \lvert V(u) \rvert\, du \big)\, dw$。当$\varepsilon > 0$时，内层积分至多为$(\beta + \varepsilon)\, w + O_\varepsilon(1)$。因此第2部分给出$\xi^2 \lvert V(\xi) \rvert \le (\beta + \varepsilon)\, \xi^2 + O_\varepsilon(\xi)$，并且对每个$\varepsilon > 0$，$\alpha \le \beta + \varepsilon$成立。

*于是，若$\alpha > 0$，则$\beta < \alpha$。* 设$\ell = \min\big( \frac\alpha2, \log 2 \big)$，并选取满足$L\alpha \ge C_0 + \frac32 \ell\alpha$的$L$。这些数不依赖于$\varepsilon$。设$0 < \varepsilon < 1$。对所有充分大的$a$，在$[a, a + L]$上有$\lvert V(u) \rvert \le \alpha + \varepsilon$。下面证明
$$ \int_a^{a + L} \lvert V(u) \rvert\, du \le L(\alpha + 2\varepsilon) - \frac{\ell\alpha}{2} . $$
情况一：$V$在$[a, a + L - \ell]$上不变号。则$\lvert V \rvert$在此区间上的积分是$\lvert \int V \rvert \le C_0$。其余部分至多为$\ell(\alpha + \varepsilon)$。总和至多为$L\alpha - \frac32 \ell\alpha + \ell\alpha + \ell\varepsilon$，且$\ell < L$。

情况2：$V$在该处变号。$V$是连续的，只在$u = \log n$处有高度$\frac{\Lambda(n)}{n}$的跳跃。所以在$[a, a + L - \ell]$中存在点$u_0$，使$V(u_0) = 0$，或使$V$从一个符号跳到另一个符号。两种情形下，当$a$大时$\lvert V(u_0) \rvert \le u_0 e^{-u_0} \le \varepsilon$成立。由第3部分，对$0 \le v \le \ell$及大的$a$，$\lvert V(u_0 + v) \rvert \le v + 2\varepsilon$成立。所以$[u_0, u_0 + \ell]$上的积分至多为$\frac{\ell^2}{2} + 2\varepsilon\ell \le \frac{\ell\alpha}{4} + 2\varepsilon\ell$。$[a, a + L]$的剩余部分至多给出$(L - \ell)(\alpha + \varepsilon)$。总和至多为$L(\alpha + 2\varepsilon) - \frac34 \ell\alpha$。

现在用长度为$L$的区间覆盖$[a, \xi]$。结果对每一个$\varepsilon$，当$0 < \varepsilon < 1$成立时，都有$\beta \le \alpha + 2\varepsilon - \frac{\ell\alpha}{2L}$。所以$\beta \le \alpha - \frac{\ell\alpha}{2L} < \alpha$。这与$\alpha \le \beta$矛盾。因此$\alpha = 0$，这意味着$\psi(x) - x = o(x)$。

*第五部分.* 兰兰以$\theta$代替$\psi$，以和代替积分。他的不等式（2.14）是$\lvert R(x) \rvert \le \frac{1}{\log x} \sum_{n \le x} \lvert R(\frac xn) \rvert$，误差为$O\big( \frac{x \log \log x}{\log x} \big)$。脚注提到一个带有因子$\frac{2}{\log^2 x}$且误差为$O\big( \frac{x}{\log x} \big)$的版本，这与我们的第二部分接近。他的第三部分包含了我们第三部分的两个事实。他在每个区间$(x, e^{K/\delta} x)$内找到一个更短的区间，使得$\lvert R(z) \rvert < 4\delta z$成立。这正是我们的要点$u_0$，只是区间稍有不同。在第四部分，一个界$\lvert R(x) \rvert < \alpha x$给出了更好的结果，他重复了这一步骤。我们使用了上界，因此只需一步即可。引言中描述了第一个证明，该证明使用了埃尔德什关于$x$与$x + \delta x$之间素数的定理。有关该定理，请参阅[@erdos1949]。
:::

::: solution exr:anpt-zagier
1. 设 $\Phi(s) = \sum_p \frac{\log p}{p^s}$。前三个步骤是（I）$\zeta(s)$的欧拉乘积，（II）将$\zeta(s) - \frac{1}{s - 1}$解析延拓至$\sigma > 0$，以及（III）$\theta(x) = O(x)$。第（IV）步说明$\zeta(s)$在$\sigma \ge 1$处没有零点，且$\Phi(s) - \frac{1}{s - 1}$在此处是全纯的。第（V）步说明$\int_1^\infty \frac{\theta(x) - x}{x^2}\, dx$收敛，（VI）是$\theta(x) \sim x$。在本书中，（I）是@thm:ands-euler-product，（II）是@thm:gz-zeta-continuation，（III）由@thm:cheb-bounds推出。关于（IV），参见@thm:gz-no-zeros-line和@lem:anpt-log-derivative。（V）和（VI）是@thm:anpt-tauberian的（a）和（b）。解析定理是@thm:anpt-newman。
2. 对于$\sigma > 1$我们有$-\frac{\zeta'(s)}{\zeta(s)} = \sum_p \sum_{j \ge 1} \frac{\log p}{p^{js}} = \sum_p \frac{\log p}{p^s - 1}$。与$\Phi(s)$的不同之处在于$\sum_p \frac{\log p}{p^s (p^s - 1)}$。设$\sigma \ge \sigma_0 > \frac12$。则$\lvert p^s - 1 \rvert \ge p^{\sigma_0} - 1 \ge \big( 1 - 2^{-1/2} \big)\, p^{\sigma_0}$。因此各项的绝对值至多为$4\, p^{-2\sigma_0} \log p$，这些上界之和为有限值。该级数在$\sigma \ge \sigma_0$上一致收敛，其和在$\sigma > \frac12$上是全纯的。
3. 设$\alpha \ne 0$为实数，并设$\zeta$在$1 + i\alpha$处有重数为$m \ge 0$的零点，在$1 + 2i\alpha$处有重数为$\nu \ge 0$的零点。点$1 - i\alpha$和$1 - 2i\alpha$具有相同的重数。由第 2 部分，当$\varepsilon \to 0$时，若$\beta$分别为$0$、$\pm \alpha$和$\pm 2\alpha$，则$\varepsilon\, \Phi(1 + \varepsilon + i\beta)$分别趋于$1$、$-m$和$-\nu$。现在
$$ \sum_{r = -2}^2 \binom{4}{2 + r}\, \Phi(1 + \varepsilon + ir\alpha) = \sum_p \frac{\log p}{p^{1 + \varepsilon}} \big( p^{i\alpha/2} + p^{-i\alpha/2} \big)^4 \ge 0 , $$
由于括号内是实数$2 \cos \frac{\alpha \log p}{2}$。乘以$\varepsilon$，并令$\varepsilon \to 0$。这得到$6 - 8m - 2\nu \ge 0$。所以$m = 0$，因为$m$是整数。不等式是已知的：$\big( 2 \cos \frac\alpha2 \big)^4 = (2 + 2 \cos \alpha)^2 = 2(3 + 4 \cos \alpha + \cos 2\alpha)$。
4. 原文说，带$g$的积分在$C_-$上趋于 0，因为$e^{zT}$在$\operatorname{Re} z < 0$的紧集上快速趋于 0，且收敛是一致的。但$C_-$不是这样的集合：它在$\pm iR$处终止。缺少的细节是这些点附近短弧上的界。在这些短弧上，被积函数的其余部分至多为$M$。因此，对每个$T$，弧上满足$-\eta \le \operatorname{Re} z \le 0$的部分至多贡献常数倍的$M\eta$。在$C_-$的其余部分上，收敛是一致的。先取小的$\eta$，再取大的$T$。我们的证明计算了弧上的积分，得到界$\frac{2M}{\pi T}$。
:::

::: solution exr:anpt-count-program
`PrimeCount` 是 @sec:anpt-computing 的一个程序。它给出表中的 $4, 25, 168, 1229, 9592, 78\,498$ 和 $\pi(10^{10}) = 455\,052\,511$ 的值。它需要 $614\,552$ 次减法用于 $x = 10^8$，需要 $15\,697\,618$ 次减法用于 $x = 10^{10}$。

两个计数的商是 $25.5$。界限 $x^{3/4}$ 会给出 $100^{3/4} = 31.6$。计数之所以更小，是因为只有素数$p$需要减去，而不是所有整数。素数的密度贡献了大小为$\frac{1}{\log x}$的因子，并且$31.6 \cdot \frac{8}{10} = 25.3$。
:::

::: solution exr:anpt-lean
该结论说明，对$x \ge 1$，$\lvert \psi(x) - \theta(x) \rvert \le 2 \sqrt x \log x$成立。因此差值是$O(\sqrt x \log x)$，而这是$o(x)$。陈述$\psi \sim x$意味着$\psi(x) - x$是$o(x)$，并且$\psi(x) - x$是$\psi(x) - \theta(x)$与$\theta(x) - x$的和。

```lean
import Mathlib.NumberTheory.LSeries.WeakPNT

open Filter Asymptotics Chebyshev

theorem psi_of_theta (h : θ ~[atTop] (id : ℝ → ℝ)) : ψ ~[atTop] (id : ℝ → ℝ) := by
  have hb : (fun x ↦ ψ x - θ x) =O[atTop] fun x ↦ √x * Real.log x := by
    refine IsBigO.of_bound 2 ?_
    filter_upwards [eventually_ge_atTop 1] with x hx
    have h1 := abs_psi_sub_theta_le_sqrt_mul_log hx
    have h2 : 0 ≤ √x * Real.log x := mul_nonneg (Real.sqrt_nonneg x) (Real.log_nonneg hx)
    rw [Real.norm_eq_abs, Real.norm_eq_abs, abs_of_nonneg h2]
    linarith
  have hl : (fun x ↦ √x * Real.log x) =o[atTop] (id : ℝ → ℝ) := by
    have h1 := (isBigO_refl (fun x : ℝ ↦ √x) atTop).mul_isLittleO
      (isLittleO_log_rpow_atTop (r := 1 / 2) (by norm_num))
    refine h1.congr' EventuallyEq.rfl ?_
    filter_upwards [eventually_ge_atTop 0] with x hx
    rw [← Real.sqrt_eq_rpow, Real.mul_self_sqrt hx, id]
  have hs : ψ - (id : ℝ → ℝ) = (fun x ↦ ψ x - θ x) + (θ - id) := by
    ext x
    simp
  rw [IsEquivalent, hs]
  exact (hb.trans_isLittleO hl).add h
```

Mathlib 也包含前半部分`Chebyshev.isLittleO_psi_sub_theta_id`，使得证明大大缩短：`(isLittleO_psi_sub_theta_id.add h).congr_left fun x ↦ by simp`。
:::
