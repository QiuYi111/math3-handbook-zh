---
title: 答案与解法
---

## 自我检测

::: answer chk:arf-functions
1. $30 = 2 \cdot 3 \cdot 5$给出$\tau = 8$、$\sigma = 3 \cdot 4 \cdot 6 = 72$、$\mu = \lambda = -1$。$32 = 2^5$给出$\tau = 6$、$\sigma = 63$、$\mu = 0$、$\lambda = -1$。$45 = 3^2 \cdot 5$给出$\tau = 6$、$\sigma = 13 \cdot 6 = 78$、$\mu = 0$、$\lambda = -1$。
2. 对$k$个不同质数的乘积，有$\Omega(n) = k$，所以$\lambda(n) = (-1)^k = \mu(n)$。并且$\mu(n) \neq 0$当且仅当$n$为无平方因子的。
3. 对于$n = 1$以及质数的情况。对于$p^a$与$a \geq 2$，$\Lambda = \log p < \log n$；否则为$\Lambda(n) = 0 < \log n$。
:::

::: answer chk:arf-multiplicative
1. $1000 = 2^3 \cdot 5^3$，所以$\tau(1000) = 4 \cdot 4 = 16$且$\sigma(1000) = 15 \cdot 156 = 2340$。此外$\sigma_2(12) = (1 + 4 + 16)(1 + 9) = 210$。
2. 是，因为对互质的$m$和$n$有$\omega(mn) = \omega(m) + \omega(n)$。它不是完全乘性的：$f(4) = 2$，但$f(2)^2 = 4$。
3. 由@thm:arf-multiplicative-sum，这个和是乘性的；在$p^a$处，它是$1 + 1 = 2$。
:::

::: answer chk:arf-perfect
1. $496 = 2^4 \cdot 31$给出$\sigma = 31 \cdot 32 = 992 = 2 \cdot 496$。$8128 = 2^6 \cdot 127$给出$\sigma = 127 \cdot 128 = 16256 = 2 \cdot 8128$。
2. $2^3 - 1 = 7$和$2^5 - 1 = 31$整除$2^{15} - 1$；7和$2^7 - 1 = 127$整除$2^{21} - 1$。
3. 证明表明$m$是质数$2^k - 1$。所以$m = 3$、$k = 2$，而$n = 6$是唯一的情况。
:::

::: answer chk:arf-convolution
1. $(\mathrm{id} * \mathrm{id})(n) = \sum_{d \mid n} d \cdot (n/d) = n \, \tau(n)$，所以12处的值是$12 \cdot 6 = 72$。
2. $g(n) = -\sum_{d \mid n, d < n} g(d)$给出$1, -1, -1, 0, -1, 1$，即$\mu$的值。
3. 取 $f = \varepsilon$ 和 $g(n) = n + 1$。则 $f * g = g$ 不是乘性函数。
:::

::: answer chk:arf-mobius
1. 第一个和为 0，因为$60 > 1$。由@prop:arf-phi-mobius，第二个和是$(\mu * \mathrm{id})(60) = \varphi(60) = 16$。
2. $P_2(6) = 2^6 - 2^3 - 2^2 + 2 = 54$，所以有$54/6 = 9$个原始项链。取最短的旋转代表，它们是$000001$，$000011$，$000101$，$000111$，$001011$，$001101$，$001111$，$010111$和$011111$。
3. $N_5(2) = (25 - 5)/2 = 10$ 和 $N_3(3) = (27 - 3)/3 = 8$。
:::

::: answer chk:arf-averages
1. 对于$n = 1, \dots, 10$，$\tau$的值为$1, 2, 2, 3, 2, 4, 2, 4, 3, 4$，其和为$D(10) = 27$。取$s = 3$：得$2(10 + 5 + 3) - 9 = 27$。
2. $10 \log 10 = 23.03\ldots$，所以界为$13.03\ldots < 27 \leq 33.03\ldots$。
3. $\Phi(10) = 1 + 1 + 2 + 2 + 4 + 2 + 6 + 4 + 6 + 4 = 32$，$C(10) = 63$。所以$C(10)/100 = 0.63$，而$6/\pi^2 = 0.6079\ldots$。
:::

## 练习题

::: solution exr:arf-compute
$210 = 2 \cdot 3 \cdot 5 \cdot 7$: $\tau = 16$, $\sigma = 3 \cdot 4 \cdot 6 \cdot 8 = 576$, $\varphi = 1 \cdot 2 \cdot 4 \cdot 6 = 48$, $\mu = 1$.

$1024 = 2^{10}$: $\tau = 11$, $\sigma = 2^{11} - 1 = 2047$, $\varphi = 512$, $\mu = 0$.

$2025 = 3^4 \cdot 5^2$: $\tau = 5 \cdot 3 = 15$, $\sigma = 121 \cdot 31 = 3751$, $\varphi = 54 \cdot 20 = 1080$, $\mu = 0$.
:::

::: solution exr:arf-sigma-odd
由于$\sigma$是乘性函数，$\sigma(n)$为奇数当且仅当每个因子$\sigma(p^a)$均为奇数。$\sigma(2^a) = 2^{a+1} - 1$是奇数。对于奇数$p$，$\sigma(p^a)$是$a + 1$个奇数项之和，当且仅当$a$为偶数时是奇数。因此，$\sigma(n)$是奇数当且仅当$n = 2^b m^2$中$m$为奇数：当$b$为偶数时是平方数，当$b$为奇数时是两倍平方数。
:::

::: solution exr:arf-convolution-12
对于$(\mu * \tau)(12)$，$d = 1, 2, 3, 4, 6, 12$对应的各项$\mu(d) \tau(12/d)$为$6, -4, -3, 0, 2, 0$，其和为1。这与$\mu * \tau = \mu * \mathbf{1} * \mathbf{1} = \mathbf{1}$一致。对于$(\varphi * \sigma)(12)$，各项为$28, 12, 14, 8, 6, 4$，其和为72。事实上$\varphi * \sigma = \varphi * \mathbf{1} * \mathrm{id} = \mathrm{id} * \mathrm{id}$即$n \tau(n)$，在4处取值为12，在3处取值为6。
:::

::: solution exr:arf-amicable
由于$k \geq 2$，质数$p$和$q$是奇数且不同于$r$，因此公式@prop:arf-tau-sigma-formulas适用。结合$p + 1 = 3 \cdot 2^{k-1}$、$q + 1 = 3 \cdot 2^k$和$r + 1 = 9 \cdot 2^{2k-1}$，
$$
\sigma(2^k p q) = (2^{k+1} - 1) \cdot 9 \cdot 2^{2k-1} = \sigma(2^k r) .
$$
展开得，$pq + r = 9 \cdot 2^{2k} - 9 \cdot 2^{k-1} = 9 \cdot 2^{k-1}(2^{k+1} - 1)$，因此$2^k p q + 2^k r$是$\sigma$的共同值。

对于$k = 2$：$p = 5$，$q = 11$，$r = 71$，这一对是$(220, 284)$。对于$k = 4$：$p = 23$，$q = 47$，$r = 1151$，这一对是$(17296, 18416)$。对于$k = 3$：$p = 11$和$q = 23$是质数，但$r = 287 = 7 \cdot 41$不是。
:::

::: solution exr:arf-inverse-completely
假设$f$是完全乘性的，则$f(d) f(n/d) = f(n)$，所以
$$
(f * \mu f)(n) = \sum_{d \mid n} f(d) \, \mu(n/d) f(n/d) = f(n) \sum_{d \mid n} \mu(n/d) = f(n) \, \varepsilon(n) = \varepsilon(n) .
$$
反之，若$f * \mu f = \varepsilon$，则在$p^a$处仅剩两项：$f(p^a) - f(p^{a-1}) f(p) = 0$。由归纳法得$f(p^a) = f(p)^a$，因此$f$是完全乘性的。最后$\lambda^{-1} = \mu \lambda = \mu^2$，因为$\lambda = \mu$，其中$\mu \neq 0$。
:::

::: solution exr:arf-liouville-sum
和为$(\lambda * \mathbf{1})(n)$，是一个乘性函数。在$p^a$处，它等于$1 - 1 + 1 - \dots + (-1)^a$，当$a$为偶数时值为1，当$a$为奇数时值为0。因此，当$n$中的每一个指数均为偶数时，乘积为1，即$n$是完全平方数；否则乘积为0。
:::

::: solution exr:arf-tau-bound
将每个因数$d < \sqrt{n}$与$n/d > \sqrt{n}$配对。这样的配对少于$\sqrt{n}$组，再加上当$n$是平方数时的因数$\sqrt{n}$，因此$\tau(n) < 2\sqrt{n}$。

$\tau(n)/n^{1/3}$是$(a + 1)/p^{a/3}$在$n$中对$p^a$的乘积。对于$p \geq 8$，$p^{a/3} \geq 2^a \geq a + 1$。$p = 2, 3, 5, 7$的最大因数是$2$、$3/9^{1/3} < 1.45$、$2/5^{1/3} < 1.17$和$2/7^{1/3} < 1.05$，其乘积小于4。因此$\tau(n) \leq 4n^{1/3} \leq \sqrt{n}$适用于$n \geq 4^6 = 4096$。搜索发现有52个$n$的值满足$\tau(n) > \sqrt{n}$，其中最大值为$1260$。
:::

::: solution exr:arf-even-perfect-digits
由@thm:arf-euclid-euler和@prop:arf-mersenne-prime-exponent可得，$n = 2^{p-1}(2^p - 1)$，其中$p$为质数。

1. $p = 2$得6。$2^j$的末位数字依次循环为$2, 4, 8, 6$。当$p \equiv 1 \pmod 4$时，$n$以$6 \cdot 1$结尾；当$p \equiv 3 \pmod 4$时，以$4 \cdot 7 = 28$结尾。
2. $p = 3$给出$28 \equiv 1$。当$p \geq 5$时，$p \equiv 1$或$5 \pmod 6$，且$2^6 \equiv 1 \pmod 9$。所以$n \equiv 1 \cdot 1$或$n \equiv 16 \cdot 31 \equiv 7 \cdot 4 \equiv 1 \pmod 9$。
:::

::: solution exr:arf-mu-floor
$\lfloor x/n \rfloor$项计算具有$nm \leq x$的$m \geq 1$。将$(n, m)$按$k = nm$分组，
$$
\sum_{n \leq x} \mu(n) \Big\lfloor \frac{x}{n} \Big\rfloor = \sum_{k \leq x} \sum_{n \mid k} \mu(n) = \sum_{k \leq x} \varepsilon(k) = 1 .
$$
前两个和仅使用了$n \leq N = \lfloor x \rfloor$，因此取$x = N$。用$0 \leq \theta_n < 1$和$\theta_1 = 0$写出$\lfloor N/n \rfloor = N/n - \theta_n$。然后得到$N \sum_{n \leq N} \mu(n)/n = 1 + \sum_{n \leq N} \mu(n) \theta_n$，最后一个和的绝对值小于$N - 1$，对$N \geq 2$成立。所以$\big| \sum_{n \leq N} \mu(n)/n \big| \leq 1$，而对于$N = 1$，该和为1。
:::

::: solution exr:arf-irreducible
1. $N_2(n)$对于$n \leq 6$是$2, 1, 2, 3, 6, 9$。$N_3(2) = 3$：$x^2 + 1$，$x^2 + x + 2$和$x^2 + 2x + 2$，模3无根的首一二次多项式。
2. 在$n N_p(n) = \sum_{d \mid n} \mu(d) p^{n/d}$中，项$d = 1$是$p^n$。其他各项具有不同的指数$n/d \leq n/2$，因此它们的和的绝对值至多为
$$
\sum_{j=1}^{\lfloor n/2 \rfloor} p^j < \frac{p^{\lfloor n/2 \rfloor + 1}}{p - 1} \leq 2 p^{n/2} ,
$$
使用$p/(p - 1) \leq 2$。所以$n N_p(n) > p^n - 2p^{n/2} = p^{n/2}(p^{n/2} - 2)$，对于$n \geq 2$至少为0。对于$n = 1$，$N_p(1) = p$。因此$N_p(n) \geq 1$对每一个$n$成立。
3. 相同的上界给出$|n N_p(n)/p^n - 1| < 2 p^{-n/2}$，它趋于0。
:::

::: solution exr:arf-odd-perfect
1. $\sigma(p^a)/p^a = (p^{a+1} - 1)/(p^a (p - 1)) < p/(p - 1)$，且$\sigma(n)/n$是乘性的。
2. $p/(p - 1)$随$p$增大而减小。至多有两个奇质数时，$\sigma(n)/n < \frac{3}{2} \cdot \frac{5}{4} = \frac{15}{8} < 2$。
3. 若$p \geq 5$，则乘积至多为$\frac{5}{4} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{385}{240} < 2$。所以$p = 3$。若$q \geq 7$，则乘积至多为$\frac{3}{2} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{231}{120} < 2$。所以$q = 5$。然后$\frac{15}{8} \cdot \frac{r}{r - 1} > 2$得出$15r > 16r - 16$，所以$r < 16$，且$r$为7、11或13。
:::

::: solution exr:arf-lambert
使用形式幂级数。每个系数都是有限和，因为$x^{mn}$的次数至少为$m$且$n$。

1. 设$F(x) = \sum_m \sum_n a_n x^{mn}$。收集$mn = N$的配对，就得到$x^N$的系数，因此它是$\sum_{n \mid N} a_n = (a * \mathbf{1})(N)$。
2. 设$\sum_m \mu(m) F(x^m) = \sum_m \mu(m) \sum_k b_k x^{mk}$，则$x^N$的系数为$\sum_{m \mid N} \mu(m) b_{N/m} = (\mu * b)(N) = a_N$，依据@thm:arf-mobius-inversion。
3. 由$a = \mathbf{1}$、$f(x) = x/(1 - x)$，得$F(x) = \sum_m x^m/(1 - x^m)$和$b = \mathbf{1} * \mathbf{1} = \tau$。同样地，$\sum_m \varphi(m) x^m/(1 - x^m)$中$x^N$的系数为$(\varphi * \mathbf{1})(N) = N$，且$\sum_N N x^N = x/(1 - x)^2$。
4. 取 $a = \varepsilon$，得 $f(x) = x$ 和 $F(x) = \sum_m x^m = x/(1 - x)$。第二部分给出 $x = \sum_m \mu(m) x^m/(1 - x^m)$。
:::

::: solution exr:arf-dirichlet-divisor
1. 写出$\lfloor x/d \rfloor = x/d - \theta_d$，其中$0 \leq \theta_d < 1$。则得$\sum_{d \leq s} \lfloor x/d \rfloor = x H(s) - \sum_{d \leq s} \theta_d$，再由@prop:arf-hyperbola得$D(x) = 2x H(s) - s^2 + E_1$，其中$|E_1| \leq 2s$。
2. 由$\log s = \frac{1}{2} \log x + \log(1 - u)$，其中$u = t/\sqrt{x} \leq 1/2$，$x \geq 4$。则由$\log(1 - u) = -u + \eta$，其中$|\eta| \leq u^2$，因此得$2x \log s = x \log x - 2t\sqrt{x} + E_2$，其中$|E_2| = 2x|\eta| \leq 2t^2$。$\eta$的界由级数得到：$|\log(1 - u) + u| \leq \frac{u^2}{2}(1 + u + u^2 + \dots) \leq u^2$。
3. 利用$H(s) = \log s + \gamma + \delta(s)$和$s^2 = x - 2t\sqrt{x} + t^2$，
$$
D(x) = x \log x + (2\gamma - 1) x + E_2 + 2x \delta(s) - t^2 + E_1 .
$$
$\pm 2t\sqrt{x}$项相互抵消。现在$|E_2| + t^2 < 3$、$|E_1| \leq 2\sqrt{x}$和$|2x\delta(s)| \leq 2x/s \leq 4\sqrt{x}$，因为$s \geq \sqrt{x} - 1 \geq \sqrt{x}/2$对$x \geq 4$成立。由于$3 \leq 1.5\sqrt{x}$，误差最多为$7.5\sqrt{x}$，所以$C = 8$成立。
:::

::: solution exr:arf-abundant-compute
用$\sigma(n)$填充一个@alg:arf-sieve的数组，即把每个$d$加到它的倍数上，并保留满足$\sigma(n) > 2n$的$n$。对$k = 2, \dots, 5$而言，小于$10^k$的计数为$21$、$245$、$2487$和$24794$，因此比例稳定在$0.248$附近。奇数从945、1575、2205开始。
:::
