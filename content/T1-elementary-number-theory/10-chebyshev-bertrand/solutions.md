---
title: 答案与解法
---

## 自我检测

::: answer chk:cheb-counting
1. $\pi(50) = 15$. $\theta(12) = \log(2 \cdot 3 \cdot 5 \cdot 7 \cdot 11) = \log 2310$，和 $\psi(12) = \log(2^3 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11) = \log 27720$。
2. 以$n = 6$：$722, 723, 724, 725, 726$。五连质数中最短的一组是$24, 25, 26, 27, 28$，位于质数23与29之间。
3. $\psi(x) - \theta(x)$是$\log p$在素数幂$p^k \leq x$上的和，其中$k \geq 2$成立。这样的$p$具有$p \leq \sqrt x$，因此这些素数至多有$\sqrt x$个。每个素数至多有$\log x/\log p$个幂次不超过$x$，因此它最多贡献$\log x$。
:::

::: answer chk:cheb-legendre-formula
1. $33 + 11 + 3 + 1 = 48$。三进制中，$100 = 10201_3$，所以$s_3(100) = 4$和$(100 - 4)/2 = 48$。
2. $v_5(1000!) = 200 + 40 + 8 + 1 = 249$，以及$v_2$更大，所以是249个零。
3. $16 + 16 = 10000_2 + 10000_2$有一位进位，所以 $v_2\binom{32}{16} = 1$。$9 + 9 = 100_3 + 100_3 = 200_3$没有进位，所以 $v_3\binom{18}{9} = 0$。
:::

::: answer chk:cheb-central
1. $184756 = 2^2 \cdot 11 \cdot 13 \cdot 17 \cdot 19$. (1) $2^2 \leq 20$. (2) 上面的质数$\sqrt{20}$至多出现一次。 (3) $(10, 20]$中的质数是11、13、17和19，每个都只出现一次。 (4) 质数7出现在$(20/3, 10]$中，但不整除。
2. $\binom{2n}{n} = \binom{2n - 1}{n - 1} + \binom{2n - 1}{n} = 2\binom{2n - 1}{n - 1}$，因为两项由对称性相等。
3. 只有素数$p \leq 10$可以重复出现。根据库默定理$v_2 = 3$，$v_3 = 4$、$v_5 = 0$和$v_7 = 0$。因此是2和3。
:::

::: answer chk:cheb-bounds
1. 对于$n = 100$：$7.5 \leq 25 < 86.9$。对于$n = 1000$：$50.2 \leq 168 < 579.1$。
2. $\binom{3}{1} = 3 \leq 4$，$\binom{5}{2} = 10 \leq 16$和$\binom{7}{3} = 35 \leq 64$。
3. $\pi(n)/n < 4/\log n$，和 $4/\log n \to 0$。
:::

::: answer chk:cheb-bertrand
1. 11、101 和 1009。
2. 1259、2503 和 5003 都是质数，且 $1259 < 1262$、$2503 < 2518$ 和 $5003 < 5006$。
3. 将其应用于$n = 10^{d - 1}$。质数位于$(10^{d - 1}, 2 \cdot 10^{d - 1}]$，这些数字有$d$位。
:::

::: answer chk:cheb-reciprocals
1. $\sum_{p \leq 30} 1/p = 1.533$，而$\log \log 30 - 1 = 0.224$和$\log \log 30 + M = 1.486$。
2. 积为$1/P(x)$，证明显示$P(x) > \log x$。
3. 每一项至多为 $1/n^2$ 对于 $n = p$，且 $\sum 1/n^2$ 收敛。
:::

::: answer chk:cheb-progressions
1. $\Phi_3 = x^2 + x + 1$、$\Phi_6 = x^2 - x + 1$和$\Phi_8 = x^4 + 1$，次数分别为$2 = \varphi(3)$、$2 = \varphi(6)$和$4 = \varphi(8)$。
2. $\Phi_6(2) = 3$和$\Phi_6(5) = 21 = 3 \cdot 7$。素数7是$\equiv 1 \pmod 6$。素数3不是，但它整除$n = 6$，而@prop:cheb-cyclotomic-divisors排除了这类素数。
3. $P = 4$和$\Phi_4(4) = 17$，一个质数$\equiv 1 \pmod 4$。
:::

## 练习题

::: solution exr:cheb-small-values
$\pi(30) = 10$. $\theta(30) = \log(2 \cdot 3 \cdots 29) = \log 6469693230$. 兰兰的素数幂$p^k \leq 30$与$k \geq 2$是$4, 8, 16, 9, 27, 25$，因此$\psi(30) = \log(2^4 \cdot 3^3 \cdot 5^2 \cdot 7 \cdot 11 \cdots 29) = \log 2329089562800$。最小公倍数包含不超过30的每个素数的最高次幂，其乘积相同。
:::

::: solution exr:cheb-legendre-guess
对于$x = 10^3$、$10^6$和$10^9$，$x/\log x$是$145$、$72382$和$48254942$，而拉格朗日公式给出$172$、$78543$和$50917519$。真实值分别为168、78498和50847534。拉格朗日公式更接近。在$10^9$处，它比真实值大$0.14$个百分点，而$x/\log x$比真实值小$5.1$个百分点。
:::

::: solution exr:cheb-factorial-zeros
由@chk:cheb-legendre-formula可知，$1000!$以249个零结尾。接着，$v_7(1000!) = 142 + 20 + 2 = 164$。在七进制中，$1000 = 2626_7$，因此$s_7(1000) = 16$和$(1000 - 16)/6 = 164$。
:::

::: solution exr:cheb-legendre-digits
将$p = 2$代入@thm:cheb-legendre-formula。由于$s_2(n) \geq 1$对$n \geq 1$成立，故$v_2(n!) \leq n - 1 < n$。等式$v_2(n!) = n - 1$意味着$s_2(n) = 1$，即$n$仅有一个二进制数字1，因此$n$是2的幂。
:::

::: solution exr:cheb-kummer-rows
由@prop:cheb-kummer，当$k + (n - k)$在二进制中没有进位时，$\binom{n}{k}$为奇数。这恰好发生在$k$的二进制数字 1 都包含在$n$中时，此时$n - k$有其余的 1。所以奇数项对应$n$的$s_2(n)$个数字 1 的子集，共有$2^{s_2(n)}$个。当$2^{s_2(n)} = n + 1$时，即$n = 2^m - 1$时，所有项都是奇数。第$30 = 11110_2$行有 16 个奇数项，第$31 = 11111_2$行有 32 个。
:::

::: solution exr:cheb-central-lower
对于$n = 1$，两边都是2。相邻项的比值是$\binom{2n + 2}{n + 1}/\binom{2n}{n} = (2n + 1)(2n + 2)/(n + 1)^2 = 2(2n + 1)/(n + 1)$。只要这个比值至少为$4\sqrt n/\sqrt{n + 1}$，即$(2n + 1)^2 \geq 4n(n + 1)$，也就是$1 \geq 0$。该界限比$4^n/(2n)$好一个因子$\sqrt n$。
:::

::: solution exr:cheb-lcm
$p$在$\operatorname{lcm}(1, \dots, n)$中的指数是最大的$k$，满足$p^k \leq n$，也就是具有$p^k \leq n$的$k \geq 1$的个数。所以$\log \operatorname{lcm}(1, \dots, n) = \sum_p \sum_{p^k \leq n} \log p = \psi(n)$。由@prop:cheb-central-primes(1)知，$p^{v_p(N)} \leq 2n$对$N = \binom{2n}{n}$成立，因此$v_p(N)$至多等于$p$在$\operatorname{lcm}(1, \dots, 2n)$中的指数。故$N$能整除它，并且$\psi(2n) \geq \log N \geq n \log 4 - \log 2n$被@prop:cheb-central-bounds整除。
:::

::: solution exr:cheb-theta-pi
由@chk:cheb-counting、$\theta(x) \leq \psi(x) \leq \theta(x) + \sqrt x \log x$和$\sqrt x \log x / x \to 0$可知。所以$\theta(x)/x \to 1$当且仅当$\psi(x)/x \to 1$。接下来，$\theta(x) \leq \pi(x) \log x$。在另一方向上，提示给出
$$
\frac{\theta(x)}{x} \geq (1 - \varepsilon) \Big( \frac{\pi(x) \log x}{x} - \frac{\log x}{x^{\varepsilon}} \Big) ,
$$
并且 $\log x / x^\varepsilon \to 0$。若 $\pi(x) \log x/x \to 1$，则 $\limsup \theta(x)/x \leq 1$ 和 $\liminf \theta(x)/x \geq 1 - \varepsilon$ 对每一个 $\varepsilon$ 成立，因此 $\theta(x)/x \to 1$。若 $\theta(x)/x \to 1$，则 $\liminf \pi(x) \log x/x \geq 1$ 和 $\limsup \pi(x)\log x/x \leq 1/(1 - \varepsilon)$ 对每一个 $\varepsilon$ 成立。
:::

::: solution exr:cheb-nth-prime
写出$p = p_k$，所以$\pi(p) = k$。@thm:cheb-bounds的上界给出$k < 4p/\log p$。由于$p \geq k$，故$p > \frac14 k \log p \geq \frac14 k \log k$。下界给出$k \geq c\, p/\log p$及$c = \frac12 \log 2$。由于$\log p \leq \sqrt p$，故$p/\log p \geq \sqrt p$，所以$\sqrt p \leq k/c$和$\log p \leq 2 \log(k/c)$。然后$p \leq (k/c) \log p \leq (2k/c) \log(k/c)$，且对$k \geq 2$有$\log(k/c) \leq \log k + \log(1/c) \leq 3 \log k$。因此$b = 6/c$成立。
:::

::: solution exr:cheb-factorial-square
写$n = 2m$或$n = 2m + 1$，并写$m \geq 1$。由@thm:cheb-bertrand可知存在一个素数$p$，满足$m < p \leq 2m \leq n$。然后$p \geq m + 1 > n/2$，因此$2p > n$且$v_p(n!) = 1$。指数1是奇数，所以$n!$不是平方数。
:::

::: solution exr:cheb-harmonic-integer
如同@exr:cheb-factorial-square，存在一个素数$p$，满足$n/2 < p \leq n$。它是$p$在$n$以内的唯一倍数。令$L = \operatorname{lcm}(1, \dots, n)$，则$v_p(L) = 1$。在$L \cdot H(n) = \sum_{k \leq n} L/k$中，所有含$k \neq p$的项都是$p$的倍数，而项$L/p$不是。因此$p \nmid L \cdot H(n)$。若$H(n)$为整数，则$L \cdot H(n)$将是$L$的倍数，因而也是$p$的倍数。
:::

::: solution exr:cheb-erdos-reciprocals
$n \leq N$的倍数是$p_i$个数$\lfloor N/p_i \rfloor \leq N/p_i$。对$i > k$求和，少于$N/2$个数具有这样的因数。每两个$n \leq N$中有一个可表示为$n = r s^2$，其中$r$是无平方因子的。因数$r$是$p_1, \dots, p_k$中若干个的乘积，最多有$2^k$种选择，以及$s \leq \sqrt N$。因此，这样的$n$最多有$2^k \sqrt N$个。故得$N < N/2 + 2^k \sqrt N$，即$\sqrt N < 2^{k + 1}$。对于$N = 4^{k + 1}$，这不成立。
:::

::: solution exr:cheb-cyclotomic-compute
$\Phi_8 = x^4 + 1$，$\Phi_9 = x^6 + x^3 + 1$，$\Phi_{10} = x^4 - x^3 + x^2 - x + 1$和$\Phi_{12} = x^4 - x^2 + 1$。然后$\Phi_3(x^3) = x^6 + x^3 + 1 = \Phi_9(x)$，和$\Phi_5(-x) = x^4 - x^3 + x^2 - x + 1 = \Phi_{10}(x)$。
:::

::: solution exr:cheb-run-proof
对于$n = 4$，$P = 4$给出$\Phi_4(4) = 17$。借助列表$\{17\}$、$P = 68$和$\Phi_4(68) = 4625 = 5^3 \cdot 37$。5 和 37 都是$\equiv 1 \pmod 4$且为新发现的。对于$n = 3$，$\Phi_3(3) = 13$。对于$n = 5$，$\Phi_5(5) = 781 = 11 \cdot 71$，两者都是$\equiv 1 \pmod 5$。
:::

::: solution exr:cheb-five-mod-six
设$p_1, \dots, p_r$为素数$\equiv 5 \pmod 6$，且设$N = 6 p_1 \cdots p_r - 1$。则$N \equiv 5 \pmod 6$，因此$N$是奇数且不能被3整除。$N$的每一个素因子都是$\equiv 1$或$5 \pmod 6$。若所有因子均为$\equiv 1$，则$N \equiv 1$。因此存在一个素因子$q \equiv 5 \pmod 6$，且$q \neq p_i$因为$N \equiv -1 \pmod{p_i}$。对于类$1 \pmod 6$，一个数$\equiv 1 \pmod 6$可以是素因子$\equiv 5 \pmod 6$的乘积，如$25 = 5 \cdot 5$，因此无需强制出现该类因子。
:::

::: solution exr:cheb-chebyshev-source
由@ex:arf-mangoldt-inversion，得$\log m = \sum_{d \mid m} \Lambda(d)$。所以$T(x) = \sum_{m \leq x} \sum_{d \mid m} \Lambda(d)$。先按$n$计算配对项$(d, n)$与$dn \leq x$，得$T(x) = \sum_{n \leq x} \psi(x/n)$。然后$U(x) = \sum_n c_n \psi(x/n)$，结合$c_n = 1 + [30 \mid n] - [2 \mid n] - [3 \mid n] - [5 \mid n]$。$c_n$的部分和为0或1，当$n \leq 5$时为1，当$n = 6$时为0。由于$\psi(x/n)$在$n$上递减，分部求和得$\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$。斯特林公式给出$T(x) = x \log x - x + O(\log x)$。$x \log x - x$中的各项相互抵消，因为$1 + \frac{1}{30} - \frac12 - \frac13 - \frac15 = 0$，剩余部分为$Ax + O(\log x)$与$A = 0.92129$。所以$\psi(x) \geq U(x) \geq Ax - O(\log x)$。另外$\psi(x) - \psi(x/6) \leq Ax + O(\log x)$。在$x, x/6, x/36, \dots$处加上此式得$\psi(x) \leq \frac65 Ax + O(\log^2 x)$，且$\frac65 A = 1.10555$[@chebyshev1852]。
:::

::: solution exr:cheb-gaps-compute
$\pi(10^9) = 50847534$，包的测试在几秒钟内完成。低于$10^6$的最长间隔是114，从492113到492227。最大的比值是$(1361 - 1327)/1327 = 34/1327 \approx 0.026$。伯特兰允许比值最高为1，因此在此范围内这个界限远非紧致。
:::
