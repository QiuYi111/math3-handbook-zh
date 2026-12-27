---
title: 二项式系数的中心项
---

数$\binom{2n}{n}$是帕斯卡三角形第$2n$行的中间项。它是计数质数的好工具，原因有两个：它的大小接近$4^n$，而它的质因数都不超过$2n$，且每个质因数的指数都很小。

::: proposition prop:cheb-central-bounds (中间系数的大小)
对每个$n \geq 1$，
$$
\frac{4^n}{2n} \leq \binom{2n}{n} < 4^n .
$$
:::

::: proof
由二项式定理（@thm:binomial-theorem），$2n + 1$个数$\binom{2n}{k}$之和为$(1 + 1)^{2n} = 4^n$。它们都是正数，所以$\binom{2n}{n} < 4^n$。为了得到下界，把首尾两项$\binom{2n}{0} + \binom{2n}{2n} = 2$合并成一项。这样剩下$2n$项，总和为$4^n$，其中最大的项至少等于平均值$4^n/(2n)$。最大的项是$\binom{2n}{n}$，因为在$k < n$时总有$\binom{2n}{k + 1}/\binom{2n}{k} = (2n - k)/(k + 1) \geq 1$。它也至少为2。
:::

所以$\log \binom{2n}{n}$位于$n \log 4 - \log 2n$和$n \log 4$之间。对于$n = 30$，其上下界是$1.9 \cdot 10^{16}$和$1.2 \cdot 10^{18}$，且$\binom{60}{30} = 118264581564861424$位于它们之间。

## 它的质因数

根据勒让德公式，$\binom{2n}{n} = (2n)!/(n!)^2$中$p$的指数是
$$
v_p \binom{2n}{n} = \sum_{k \geq 1} \left( \left\lfloor \frac{2n}{p^k} \right\rfloor - 2 \left\lfloor \frac{n}{p^k} \right\rfloor \right) .
$$
对实数$y$，$\lfloor 2y \rfloor - 2\lfloor y \rfloor$是 0 或 1：当$y$的小数部分至少为$1/2$时，它是 1。因此求和的每一项都是 0 或 1，而当$p^k > 2n$时它为 0。

::: proposition prop:cheb-central-primes (中央系数中的质数)
设$n \geq 1$，设$p$为质数，且$N = \binom{2n}{n}$。

1. $p^{v_p(N)} \leq 2n$。特别地，$N$的每个素因子都不超过$2n$。
2. 如果 $p > \sqrt{2n}$，那么 $v_p(N) \leq 1$。
3. 如果 $n < p \leq 2n$，那么 $v_p(N) = 1$。
4. 如果$n \geq 3$和$2n/3 < p \leq n$，那么$p \nmid N$。
:::

::: proof
(1) 只有满足$p^k \leq 2n$的$k$才能产生 1 这一项；当$p^{v} \leq 2n < p^{v + 1}$时，这样的$k$最多有$v$个。所以$v_p(N) \leq v$，且$p^{v_p(N)} \leq p^v \leq 2n$。

(2) 若$p^2 > 2n$，则只有$k = 1$能产生 1 这一项。

(3) 这里$p^2 > 2n$，$\lfloor 2n/p \rfloor = 1$，$\lfloor n/p \rfloor = 0$，所以和为$1$。

(4) 这里$1 \leq n/p < 3/2$，所以$\lfloor n/p \rfloor = 1$，$\lfloor 2n/p \rfloor = 2$，而对应于$k = 1$的项为 0。又因$p > 2n/3 \geq 2$，所以$p \geq 3$，$p^2 \geq 3p > 2n$。所以其他项也都是 0。
:::

@fig:cheb-central展示了$n = 30$时的这些事实。31 到 59 之间的每个素数各出现一次。素数 23 和 29 位于$(20, 30]$中，但不出现。不超过$\sqrt{60} < 8$的素数可以以更高的幂出现，但这些素数中最大的$2^4 = 16$仍小于 60。

::: figure fig:cheb-central {fig=t1-cheb-central width=0.9}
$\binom{60}{30}$的分解：对每个素数$p \leq 60$，画一条高度为$\log p^{v_p}$的柱。没有柱越过虚线$\log 60$。$(20, 30]$中的素数不整除$\binom{60}{30}$，而$(30, 60]$中的每个素数各整除它一次。
:::

用$\theta$和$\pi$来表示，命题及其界限给出了两个估计。由(3)，$(n, 2n]$中素数的乘积整除$N$，所以
$$
\theta(2n) - \theta(n) \leq \log N < n \log 4 .
$$
由（1），$N \leq (2n)^{\pi(2n)}$，因此$\pi(2n) \log 2n \geq \log N \geq n \log 4 - \log 2n$。@sec:cheb-bounds将这些转化为切比雪夫界。

::: check chk:cheb-central
1. 把$\binom{20}{10} = 184756$分解成素数的乘积，并验证@prop:cheb-central-primes中的每一部分。
2. 为什么$\binom{2n}{n}$对每一个$n \geq 1$成立？
3. 哪些质数$p \leq 100$能整除$\binom{100}{50}$超过一次？
:::
