---
title: 数论函数
---

$n$有多少个因数？它们的和是多少？在不超过$n$的数中，有多少个与$n$互质？每个问题都给出了关于$n$的函数。

::: definition def:arf-arithmetic-function (数论函数)
**数论函数**是从正整数集到复数集的函数$f$。
:::

我们的大多数函数取整数值。本章中，和为或积的$d \mid n$表示$d$遍历$n$的所有正约数，而$p$始终表示素数。

## 约数函数

最初的例子是数$n$的约数并求和。**约数个数函数**$\tau(n)$是$n$的正约数的个数，**约数和函数**$\sigma(n)$是这些约数的和：
$$
\tau(n) = \sum_{d \mid n} 1, \qquad \sigma(n) = \sum_{d \mid n} d, \qquad \sigma_k(n) = \sum_{d \mid n} d^k .
$$
第三个函数是$k$次幂之和，即$\tau = \sigma_0$和$\sigma = \sigma_1$。例如，12 的约数是$1, 2, 3, 4, 6, 12$，所以$\tau(12) = 6$、$\sigma(12) = 28$、$\sigma_2(12) = 1 + 4 + 9 + 16 + 36 + 144 = 210$。有些书用$d(n)$表示$\tau(n)$。

由@prop:pc-divisors可知，$n = p_1^{a_1} \cdots p_r^{a_r}$的约数形如$p_1^{b_1} \cdots p_r^{b_r}$与$0 \leq b_i \leq a_i$的乘积。所以$\tau(n) = (a_1 + 1) \cdots (a_r + 1)$，正如 F1 在@exr:pc-divisor-count中让你证明的那样。@sec:arf-multiplicative用一种同时适用于多种函数的方法，证明了这一公式和$\sigma$的公式。

## 计算素因数

有两个函数计算$n$的素因数。设$\omega(n)$是整除$n$的不同素数的个数，$\Omega(n)$是素因数按重数计算的总个数。对于$n = p_1^{a_1} \cdots p_r^{a_r}$，
$$
\omega(n) = r, \qquad \Omega(n) = a_1 + \dots + a_r .
$$
所以$\omega(12) = 2$和$\Omega(12) = 3$，因为$12 = 2 \cdot 2 \cdot 3$。总有$\omega(n) \leq \Omega(n)$，等号成立当且仅当没有大于 1 的平方数整除$n$。这样的$n$称为无平方因子的。数$1, 2, 3, 5, 6, 7, 10, 11$是无平方因子的，而$4, 8, 9, 12$不是。

## 莫比乌斯函数、刘维尔函数和冯·曼戈尔特函数

接下来的三个函数初看很奇怪。它们的作用在@sec:arf-mobius和第 10 章中就会清楚。

::: definition def:arf-mobius (莫比乌斯函数)
对于正整数$n$，规定
$$
\mu(n) = \begin{cases} 1 & \text{if } n = 1, \\ (-1)^r & \text{if } n = p_1 p_2 \cdots p_r \text{ with distinct primes } p_i, \\ 0 & \text{if } p^2 \mid n \text{ for some prime } p. \end{cases}
$$
:::

这个$\mu$是**莫比乌斯函数**。在不是无平方因子的数上，它的值为 0；在无平方因子的$n$上，它的值为$(-1)^{\omega(n)}$。所以$\mu(2) = \mu(3) = -1$、$\mu(6) = 1$、$\mu(4) = 0$、$\mu(30) = -1$。@fig:arf-mobius在@sec:arf-mobius中列出了它在 100 以内的取值。

**刘维尔函数**是$\lambda(n) = (-1)^{\Omega(n)}$。它在无平方因子的数上与$\mu$相同，但永不为 0：$\lambda(4) = 1$和$\lambda(12) = -1$。**冯·曼戈尔特函数**是
$$
\Lambda(n) = \begin{cases} \log p & \text{if } n = p^k \text{ for a prime } p \text{ and some } k \geq 1, \\ 0 & \text{otherwise.} \end{cases}
$$
这里$\log$是自然对数。所以$\Lambda(8) = \log 2$、$\Lambda(9) = \log 3$和$\Lambda(12) = 0$。把$\Lambda(n)$对$n \leq x$求和，可度量为不超过$x$的素数，第 10 章用它证明切比雪夫界。

下表列出本节各函数在$n \leq 12$时的值。

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\tau(n)$ | 1 | 2 | 2 | 3 | 2 | 4 | 2 | 4 | 3 | 4 | 2 | 6 |
| $\sigma(n)$ | 1 | 3 | 4 | 7 | 6 | 12 | 8 | 15 | 13 | 18 | 12 | 28 |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |
| $\omega(n)$ | 0 | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 2 | 1 | 2 |
| $\Omega(n)$ | 0 | 1 | 1 | 2 | 1 | 2 | 1 | 3 | 2 | 2 | 1 | 3 |
| $\mu(n)$ | 1 | $-1$ | $-1$ | 0 | $-1$ | 1 | $-1$ | 0 | 0 | 1 | $-1$ | 0 |
| $\lambda(n)$ | 1 | $-1$ | $-1$ | 1 | $-1$ | 1 | $-1$ | $-1$ | 1 | 1 | $-1$ | $-1$ |
| $\Lambda(n)$ | 0 | $\log 2$ | $\log 3$ | $\log 2$ | $\log 5$ | 0 | $\log 7$ | $\log 2$ | $\log 3$ | 0 | $\log 11$ | 0 |

还有三个函数很简单，在@sec:arf-convolution中很有用。用$\mathbf{1}$表示常值函数$\mathbf{1}(n) = 1$，用$\mathrm{id}$表示恒等函数$\mathrm{id}(n) = n$，用$\varepsilon$表示满足$\varepsilon(1) = 1$和$\varepsilon(n) = 0$（当$n > 1$）的函数。

::: example ex:arf-360 (360 处的所有函数)
取$n = 360 = 2^3 \cdot 3^2 \cdot 5$。约数是$2^a 3^b 5^c$，其中$a \leq 3$、$b \leq 2$、$c \leq 1$，所以$\tau(360) = 4 \cdot 3 \cdot 2 = 24$。展开乘积$(1 + 2 + 4 + 8)(1 + 3 + 9)(1 + 5)$，每个约数恰好出现一次，所以$\sigma(360) = 15 \cdot 13 \cdot 6 = 1170$。进一步，$\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$、$\omega(360) = 3$、$\Omega(360) = 6$、$\mu(360) = 0$，因为$4 \mid 360$、$\lambda(360) = 1$；又因为 360 不是素数的幂，所以$\Lambda(360) = 0$。
:::

要把这些函数列成到$N$的表，下一节的@alg:arf-sieve可避免对每个$n$作因数分解。

::: check chk:arf-functions
1. 计算$\tau$、$\sigma$、$\mu$和$\lambda$在 30、32 和 45 时的值。
2. 证明：当$n$是无平方因子的数时，$\mu(n) = \lambda(n)$；并且$\mu(n)^2 = 1$也恰好在此时成立。
3. 怎样的$n$满足$\Lambda(n) = \log n$？
:::
