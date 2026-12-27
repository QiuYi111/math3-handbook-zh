---
title: 练习
---

::: exercise exr:oly-valuations {level=1}
使用@thm:oly-lte和@thm:oly-lte-two求出$v_3(10^{27} - 1)$、$v_7(2^{42} - 1)$和$v_2(5^{1024} - 1)$。
:::

::: exercise exr:oly-power-residues {level=1}
列出模 13 的立方和模 5 的四次方。下列哪一个模数表明$x^4 + y^4 = 5z + 3$无整数解？
:::

::: exercise exr:oly-order-13 {level=1}
证明对每个$n \geq 1$，$13 \nmid 3^n + 1$成立。求所有满足$13 \mid 2^n + 1$的$n$。
:::

::: exercise exr:oly-markov-descend {level=1}
从马尔可夫三元组$(13, 34, 1325)$出发，用韦达跳跃把最大的数替换掉，直到得到$(1, 1, 1)$。列出途中经过的所有三元组。
:::

::: exercise exr:oly-2n-3n {level=2}
求所有满足$2^n \mid 3^n - 1$的$n \geq 1$。
:::

::: exercise exr:oly-n2n1 {level=2}
证明：$n^2 + n + 1$的每个素因子都是 3 或$\equiv 1 \pmod 3$。由此推出有无穷多个素数满足$\equiv 1 \pmod 3$。
:::

::: exercise exr:oly-n-divides-2n-plus-2 {level=2}
验证$n = 6$和$n = 66$满足$n \mid 2^n + 2$。然后证明不存在奇数$n > 1$满足它。第二部分：令$s = v_2(n - 1)$，并把 2 模$n$的每个素因子的阶中$v_2$的幂次与$s$比较。
:::

::: exercise exr:oly-2n-plus-1 {level=2}
用@thm:oly-zsigmondy求所有满足$2^n + 1 = 3^k$的$n, k \geq 1$。
:::

::: exercise exr:oly-fifth-powers {level=2}
证明$y^2 = x^5 - 4$无整数解。选取符合@sec:oly-moduli规则的模数。
:::

::: exercise exr:oly-vieta-fib {level=2}
求所有满足$x^2 + y^2 + 1 = 3xy$的正整数$x, y$。证明它们是$F_1, F_3, F_5, \dots$中连续的项，并证明此时$5y^2 - 4$是完全平方数。
:::

::: exercise exr:oly-vieta-k4 {level=2}
列出满足$x^2 + y^2 = 4(xy + 1)$和$x \leq 2000$的数对$x \geq y \geq 0$。证明它们构成一条链，并给出$(x, y)$之后的下一个数对。
:::

::: exercise exr:oly-markov-primes {level=2}
设$(x, y, z)$是马尔可夫三元组。证明各项两两互素，且$z$的每个奇素因子都满足$\equiv 1 \pmod 4$。
:::

::: exercise exr:oly-lte-two {level=3}
证明@thm:oly-lte-two中指数为偶数的情形。写$n = 2^s m$，其中$m$为奇数，并把$a^n - b^n$分解为$a^m - b^m$乘以$s$个因子$a^{2^j m} + b^{2^j m}$。
:::

::: exercise exr:oly-imo1990 {level=3}
完成 IMO 1990 第 3 题@imo1990：求所有满足$n^2 \mid 2^n + 1$的$n > 1$。对$p = 3$用@sec:oly-orders，再用@thm:oly-lte求$v_3(n)$，最后对$n/3^k$的最小素因子用同样的阶论证。
:::

::: exercise exr:oly-imo2007 {level=3}
设$a$和$b$为正整数，且满足$4ab - 1 \mid (4a^2 - 1)^2$。证明$a = b$@imo2007。先证明$4ab - 1 \mid (a - b)^2$，再用韦达跳跃。
:::

::: exercise exr:oly-pq {level=3}
求所有满足$pq \mid 2^p + 2^q$的素数$p, q$。
:::

::: exercise exr:oly-zsigmondy-source {level=4 source=zsigmondy1892}
证明@thm:oly-zsigmondy在$b = 1$=1、$a = 2$=2 时成立。由@prop:oly-zsigmondy-weak，只需证明对$n \geq 7$有$\Phi_n(2) > P$，其中$P$是$n$的最大素因子。用$\Phi_n(2) = \prod_{d \mid n} (2^d - 1)^{\mu(n/d)}$。
:::

::: exercise exr:oly-markov-source {level=4 source=markov1880}
马尔可夫证明，胡尔维茨定理（@prop:cfr-hurwitz）中$\sqrt 5$之后的常数，对马尔可夫数$m$而言为$\sqrt{9m^2 - 4}/m$@aigner2013。当$m = 2$时，证明对每个$\epsilon > 0$，当$q$足够大时，每个分数$p/q$都满足$|\sqrt 2 - p/q| > 1/((\sqrt 8 + \epsilon) q^2)$。证明这些常数增大并趋于 3。
:::

::: exercise exr:oly-booker-source {level=4 source=booker2019}
Booker 搜索了$z$以及$33 - z^3$的因数$d$，从而把$33$表示成三个立方数之和$x^3 + y^3 + z^3$。解释为什么$d = x + y$整除$33 - z^3$，以及如何由$d$和$z$通过一个二次方程推出$x$和$y$。
:::

::: exercise exr:oly-compute-primitive {level=2 compute=true}
用@alg:oly-zsigmondy中的 Go 函数，列出$n \leq 60$时$2^n - 1$的原初素因子。哪些$n$恰好只有一个？验证每个都满足$\equiv 1 \pmod n$，且当$n$为奇数时满足$\equiv 1 \pmod{2n}$。
:::
