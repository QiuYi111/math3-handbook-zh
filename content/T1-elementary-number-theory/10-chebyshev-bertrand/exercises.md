---
title: 练习
---

::: exercise exr:cheb-small-values {level=1}
计算$\pi(30)$$\theta(30)$和$\psi(30)$，将$\theta$和$\psi$写成整数的对数。验证$e^{\psi(30)}$是$1, 2, \dots, 30$的最小公倍数。
:::

::: exercise exr:cheb-legendre-guess {level=1}
对$x = 10^3$$10^6$和$10^9$，将$\pi(x)$与$x/\log x$比较，也与勒让德的$x/(\log x - 1.08366)$比较，使用@sec:cheb-counting中的数值。哪一个更接近？在$10^9$处的相对误差各是多少？
:::

::: exercise exr:cheb-factorial-zeros {level=1}
$1000!$的末尾有多少个零？用@thm:cheb-legendre-formula的两种形式计算$v_7(1000!)$。
:::

::: exercise exr:cheb-legendre-digits {level=2}
证明$v_2(n!) = n - s_2(n)$。推出当$n \geq 1$时，$2^n \nmid n!$成立，并且$v_2(n!) = n - 1$成立当且仅当$n$是2的幂。
:::

::: exercise exr:cheb-kummer-rows {level=2}
使用@prop:cheb-kummer证明帕斯卡三角形的第$n$行恰好有$2^{s_2(n)}$个奇数项。哪些行仅包含奇数项？检查@fig:cheb-kummer中第30行和第31行的奇数项数量。
:::

::: exercise exr:cheb-central-lower {level=2}
由数学归纳法证明$\binom{2n}{n} \geq 4^n/(2\sqrt n)$对于$n \geq 1$成立。与@prop:cheb-central-bounds比较。
:::

::: exercise exr:cheb-lcm {level=2}
证明$\psi(n) = \log \operatorname{lcm}(1, 2, \dots, n)$对$n \geq 1$成立。然后用@prop:cheb-central-primes证明$\binom{2n}{n}$整除$\operatorname{lcm}(1, \dots, 2n)$，并推出$\psi(2n) \geq n \log 4 - \log 2n$。
:::

::: exercise exr:cheb-theta-pi {level=3}
证明三个命题$\pi(x) \log x / x \to 1$、$\theta(x)/x \to 1$和$\psi(x)/x \to 1$等价。提示：对于$0 < \varepsilon < 1$，$(x^{1 - \varepsilon}, x]$中的素数给出$\theta(x) \geq (1 - \varepsilon) \log x \, \bigl(\pi(x) - x^{1 - \varepsilon}\bigr)$。
:::

::: exercise exr:cheb-nth-prime {level=3}
设$p_k$是第$k$个素数。用@thm:cheb-bounds证明存在常数$a, b > 0$，使得对所有$k \geq 2$，$a\, k \log k \leq p_k \leq b\, k \log k$都成立。
:::

::: exercise exr:cheb-factorial-square {level=2}
用@thm:cheb-bertrand证明$n!$对$n \geq 2$不是完全平方数。
:::

::: exercise exr:cheb-harmonic-integer {level=2}
证明当$n \geq 2$时，$1 + \frac12 + \cdots + \frac1n$不是整数。提示：取一个素数$p$满足$n/2 < p \leq n$，再乘以$\operatorname{lcm}(1, \dots, n)$。
:::

::: exercise exr:cheb-erdos-reciprocals {level=3}
这是埃尔德什证明$\sum 1/p$发散的证明@erdos1938。假设它收敛，选取$k$满足$\sum_{i > k} 1/p_i < 1/2$。证明少于$N/2$个数$n \leq N$有素因子$p_i$且满足$i > k$。证明至多$2^k \sqrt N$个数$n \leq N$的所有素因子都在$p_1, \dots, p_k$中，通过将$n = r s^2$写成$r$的无平方因子形式实现。这与$N = 4^{k + 1}$矛盾。
:::

::: exercise exr:cheb-cyclotomic-compute {level=1}
计算$\Phi_8$$\Phi_9$$\Phi_{10}$和$\Phi_{12}$。验证$\Phi_9(x) = \Phi_3(x^3)$和$\Phi_{10}(x) = \Phi_5(-x)$。
:::

::: exercise exr:cheb-run-proof {level=1}
从空列表开始，对$n = 4$分两步按$k = 1$运行@thm:cheb-primes-one-mod-n的证明。然后分别对$n = 3$和$n = 5$各运行一步。
:::

::: exercise exr:cheb-five-mod-six {level=2}
证明满足$p \equiv 5 \pmod 6$的素数有无穷多个。提示：考虑$6 p_1 \cdots p_r - 1$。为什么这个论证对$1 \pmod 6$这一类不成立？
:::

::: exercise exr:cheb-chebyshev-source {level=4 source=chebyshev1852}
切比雪夫使用了$T(x) = \log \lfloor x \rfloor !$和$U(x) = T(x) + T(x/30) - T(x/2) - T(x/3) - T(x/5)$。证明$T(x) = \sum_{n \leq x} \psi(x/n)$。解释为什么$\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$成立。说明估计$U(x) = Ax + O(\log x)$（其中$A = \log\bigl(2^{1/2} 3^{1/3} 5^{1/5} 30^{-1/30}\bigr)$）如何给出@rem:cheb-chebyshev-constants中的常数。
:::

::: exercise exr:cheb-gaps-compute {level=2 compute=true}
用 Go 函数`Pi`计算$\pi(10^9)$。然后找出小于$10^6$的相邻素数之间的最大间隔。对每个满足$1000 \leq n \leq 10^6$的$n$，令$p$为满足$p > n$的最小素数。求$(p - n)/n$的最大值，并与伯特兰假设中的界$p \leq 2n$比较。
:::
