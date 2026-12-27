---
title: 练习
---

::: exercise exr:ord-by-hand {level=1}
求2、3、5模17的阶，以及3、7模20的阶。使用@prop:ord-divides，只计算指数整除$\varphi(n)$的那些幂。
:::

::: exercise exr:ord-find-roots {level=1}
求模13、模17和模25的所有原根。对每个模数，验证其原根的个数等于$\varphi(\varphi(n))$。
:::

::: exercise exr:ord-small-periods {level=1}
求$1/7$、$1/13$和$1/17$的小数周期。写出$2/7, 3/7, \dots, 6/7$的十进制表示，并解释为什么它们使用相同的六个数字，且循环顺序也相同。
:::

::: exercise exr:ord-index-solve {level=1}
利用@fig:ord-index-table中以2为底模13的指数表，求解$x^2 \equiv 10 \pmod{13}$和$5^x \equiv 8 \pmod{13}$。
:::

::: exercise exr:ord-product-roots {level=2}
设$p > 3$为素数。证明：在$1, \dots, p - 1$中，所有模$p$的原根之积为$\equiv 1 \pmod p$。当$p = 3$时，情况如何？
:::

::: exercise exr:ord-inverse-order {level=2}
设 $n \geq 3$ 和 $\gcd(a, n) = 1$。证明 $\operatorname{ord}_n(n - 1) = 2$ 和 $\operatorname{ord}_n(a^{-1}) = \operatorname{ord}_n(a)$。若 $\operatorname{ord}_n(a)$ 是奇数，$\operatorname{ord}_n(-a)$ 是多少？
:::

::: exercise exr:ord-fifth-powers {level=2}
使用@thm:ord-power-residue证明$x^5 \equiv 3 \pmod{11}$无解，且$x^3 \equiv 3 \pmod{11}$有且仅有一个解。求出该解。模11下，单位的五次方有多少个不同类？
:::

::: exercise exr:ord-fermat-primes {level=2}
设 $p = 2^{2^m} + 1$ 是素数，且 $m \geq 1$。证明：模 $p$ 的单位是原根，当且仅当它不是模 $p$ 的平方；并求出原根的个数。验证 3 是模 17 的原根。（第 4 章已说明，对每个这样的素数，3 都是原根。）
:::

::: exercise exr:ord-order-crt {level=2}
设 $\gcd(m, n) = 1$ 和 $\gcd(a, mn) = 1$。证明 $\operatorname{ord}_{mn}(a) = \operatorname{lcm}(\operatorname{ord}_m(a), \operatorname{ord}_n(a))$。求 $\operatorname{ord}_{91}(2)$ 和 $\operatorname{ord}_{143}(3)$。
:::

::: exercise exr:ord-safe-prime {level=3}
设$p$和$q = 2p + 1$为奇素数。证明对每个满足$1 < a < q - 1$的$a$，它模$q$的阶是$p$或$2p$，且$a$与$-a$中恰有一个是模$q$的原根。验证当$q = 23$且$a = 5$时此结论成立。
:::

::: exercise exr:ord-power-sums {level=3}
设$p$是素数，且$k \geq 1$。证明
$$
1^k + 2^k + \dots + (p - 1)^k \equiv \begin{cases} -1 \pmod p & \text{if } (p - 1) \mid k, \\ 0 \pmod p & \text{otherwise.} \end{cases}
$$
:::

::: exercise exr:ord-universal-exponent {level=3}
1. 证明对每一个$n \geq 2$，都有$\lambda_C(n) \mid \varphi(n)$，且对$n \geq 3$，$\lambda_C(n)$为偶数。
2. 证明当且仅当$n$是 3、4、6、8、12 或 24 时，$\lambda_C(n) = 2$成立。因此，当$n \geq 2$时，对每个单位$a$，$a^2 \equiv 1 \pmod n$都成立，当且仅当$n \mid 24$。
:::

::: exercise exr:ord-midy {level=3}
1. 设 $\gcd(n, 10) = 1$ 和 $\gcd(a, n) = 1$。证明 $a/n$ 的十进制循环节为 $\operatorname{ord}_n(10)$。求 $1/49$ 和 $1/77$ 的循环节。
2. 设$p$是一个素数，它的十进制循环节$2k$是偶数。证明$10^k \equiv -1 \pmod p$。推得$1/p$的循环节分成两半后，两半之和为$10^k - 1$，就像$142 + 857 = 999$对$p = 7$那样。
:::

::: exercise exr:ord-hooley {level=4 source=hooley1967}
胡利证明了：在广义黎曼假设下，以 2 为原根的素数$p \leq x$的个数约为$A \cdot x/\log x$，其中$A = \prod_q \bigl(1 - \frac{1}{q(q - 1)}\bigr)$是对所有素数$q$求积。用小于 1000 的素数计算$A$，并与小于$10^5$的素数中以 2 为原根的比例 37.6% 比较。解释$q$对应的因子：当$q \mid p - 1$时，2 不是模$p$的原根，原因是$q$，且 2 是$q$次幂剩余。
:::

::: exercise exr:ord-heath-brown {level=4 source=heathbrown1986}
希思-布朗证明了至多有两个素数不满足阿廷猜想。

1. 推导出在无穷多个素数模下，2、3 和 5 中至少有一个是原根。
2. 设 $p$ 为奇素数，$a$、$b$ 是模 $p$ 的单位，且都不是平方。用指标证明 $ab$ 是平方。因此，$a$、$b$、$ab$ 中至多有两个是模 $p$ 的原根。
:::

::: exercise exr:ord-diffie-hellman-paper {level=4 source=diffie1976}
Diffie 和 Hellman 在 1976 年提出了他们的交换方法。解释为什么能计算模$p$的离散对数的窃听者能找到密钥。没人知道，能从$p$、$g$、$g^a$和$g^b$求得$g^{ab}$的窃听者，是否也能计算离散对数。然后用$p = 101$和$g = 2$，以秘密值$a = 37$和$b = 58$进行交换。
:::

::: exercise exr:ord-least-roots-compute {level=2 compute=true}
利用函数`PrimitiveRoot`的`modarith`，计算每个小于$10^5$的素数的最小原根。哪一个素数的最小原根最大？有多少比例的素数其最小原根为2？这与常数$0.3739558$的@sec:ord-decimals相比如何？然后计算小于$10^5$的素数中，10是原根的比例。
:::
