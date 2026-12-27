---
title: 解答
---

> 本节为节选，部分内容未收录。

## 自我检验

::: answer chk:prt-cost
1. $560 = (1000110000)_2$有 10 个二进制位，其中 3 位是 1。所以需要 9 次平方和 2 次乘法。
2. 不超过$\sqrt{10^{20}} = 10^{10}$的奇数，大约需要$5 \cdot 10^9$次除法。
3. 大约 8 毫秒，因为代价按位数的立方增长。
:::

::: answer chk:prt-fermat
1. $4^{14} = 16^7 \equiv 1 \pmod{15}$，所以 15 是以 4 为底的伪素数。但$2^{14} \equiv 4 \pmod{15}$，所以不是以 2 为底的伪素数。
2. $2821$是无平方因子的，且$6$、$12$和$30$都整除$2820$。所以它是卡迈克尔数。
3. $\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$，且$560 = 7 \cdot 80$。
:::

::: answer chk:prt-solovay
1. 由$5 \equiv 1 \pmod 4$，二次互反律给出$\left(\frac{5}{561}\right) = \left(\frac{561}{5}\right) = \left(\frac{1}{5}\right) = 1$，但$5^{280} \equiv 67 \not\equiv 1$。
2. $1^{(n-1)/2} = 1 = \left(\frac{1}{n}\right)$。当$n \equiv 1 \pmod 4$时，$(n - 1)/2$是偶数，所以$(-1)^{(n-1)/2} = 1 = \left(\frac{-1}{n}\right)$。
3. 底数满足$\left(\frac{a}{n}\right) = 0$时，有$\gcd(a, n) > 1$，所以$n$是合数，而底数必须给出那个答案。但单靠同余式本身可能通过检验：例如取$n = 9$和$a = 3$，就有$3^4 = 81 \equiv 0 = \left(\frac{3}{9}\right)$。
:::

::: answer chk:prt-miller-rabin
1. $1104 = 2^4 \cdot 69$，链为$967, 259, 781, 1, 1$。由于$781^2 \equiv 1$且$781 \not\equiv \pm 1$，$\gcd(780, 1105) = 65$和$\gcd(782, 1105) = 17$都是真因子。
2. $8 = 2^3 \cdot 1$。说谎者满足$a \equiv 1$，或$a \equiv -1$，或$a^2 \equiv -1$，或$a^4 \equiv -1 \pmod 9$。模 9 的单位的平方是 1、4、7，四次方也是 1、4、7，所以两者都不是$8$。说谎者是 1 和 8。
3. $4^{-t} \leq 2^{-128}$ 等价于 $t \geq 64$。
:::

::: answer chk:prt-proofs
1. $96 = 2^5 \cdot 3$。那么$5^{96} = (5^{48})^2 \equiv 1$，而$5^{48} \not\equiv 1$和$5^{32} \not\equiv 1$，所以 97 是素数。当$a = 3$时，关于$q = 2$的条件不成立，所以该检验什么也证明不了；3 不是模 97 的原根。
2. $4, 14, 194 \equiv 8, 62 \equiv 0$。所以$s_3 \equiv 0$，因此 31 是素数。
3. $2^{20} - 1 = 1048575$次平方。
:::







::: answer chk:prt-rsa
1. $2753 = 45 \cdot 60 + 53 = 52 \cdot 52 + 49$，且$53 \cdot 38 = 2014 = 33 \cdot 61 + 1$。


:::

## 习题

::: solution exr:prt-fermat-91
模 7，$2^{90} = (2^3)^{30} \equiv 1$；模 13，$2^{90} = 2^{84} \cdot 2^6 \equiv 64 \equiv -1$。所以$2^{90} \not\equiv 1 \pmod{91}$，因此底数 2 证明 91 是合数。对底数 3，模 7 时$3^6 \equiv 1$，模 13 时$3^3 \equiv 1$，所以$3^{90} \equiv 1 \pmod{91}$，因此 91 是以 3 为底的伪素数。
:::





::: solution exr:prt-561-direct
令$\gcd(a, 561) = 1$。由费马定理，$a^2 \equiv 1 \pmod 3$、$a^{10} \equiv 1 \pmod{11}$和$a^{16} \equiv 1 \pmod{17}$。由于 2、10 和 16 都整除 560，$a^{560} \equiv 1$模 3、11 和 17，从而由@thm:chinese-remainder模 561。
:::

::: solution exr:prt-carmichael-small
$1105 = 5 \cdot 13 \cdot 17$，且 4、12 和 16 整除$1104$。$1729 = 7 \cdot 13 \cdot 19$，且 6、12 和 18 整除$1728$。对 1729，$1728 = 2^6 \cdot 27$，底数 2 给出的链是$645, 1065, 1, \dots$。由于$1065 \not\equiv \pm 1$，底数 2 就能揭穿它，并得到$\gcd(1064, 1729) = 133$。
:::

::: solution exr:prt-carmichael-shape
由@thm:prt-korselt的证明，偶合数$n$不是卡迈克尔数。卡迈克尔数无平方因子且不是素数，所以它至少有两个素因子。若$n = pq$且$p < q$，则$n - 1 = p(q - 1) + (p - 1) \equiv p - 1 \pmod{q - 1}$，且$0 < p - 1 < q - 1$。所以$q - 1 \nmid n - 1$，与科塞尔特判别法矛盾。
:::

::: solution exr:prt-chain-2047
$2046 = 2 \cdot 1023$，以及$3^{1023} \equiv 1565$、$3^{2046} \equiv 1013 \pmod{2047}$。所以 2047 甚至不是以 3 为底的伪素数，也不是强伪素数。
:::

::: solution exr:prt-pepin-small
模 257，$3^{2^k}$（其中$k = 0, \dots, 7$）的值为$3, 9, 81, 136, 249, 64, 241, 256$。最后一个值是$3^{128} \equiv -1$，所以 257 是素数。模 65537，有$3^{32768} \equiv 65536 = -1$，所以 65537 是素数。
:::

::: solution exr:prt-chain-prime
由@thm:fermat-little，$a^{2^s d} = a^{n-1} \equiv 1$。假设$a^d \not\equiv 1$，并令$r$为满足$a^{2^{r+1} d} \equiv 1$的最小指标，所以$r < s$。那么$x = a^{2^r d}$满足$x^2 \equiv 1$和$x \not\equiv 1$。模素数时，这会迫使$x \equiv -1$。所以每个底数都满足@def:prt-strong-pseudoprime的条件，因此，若某个底数使一个数$n$不满足该条件，这个数就不可能是素数。
:::

::: solution exr:prt-chernick
乘积为$n = 1296k^3 + 396k^2 + 36k + 1$，所以$n - 1 = 36k(36k^2 + 11k + 1)$。这是$36k$的倍数，从而是$6k$、$12k$和$18k$的倍数。这些因子是不同的素数，所以由@thm:prt-korselt，$n$是卡迈克尔数。取前$k$个值为 1 时，得到$7 \cdot 13 \cdot 19 = 1729$；取值为 6 时，得到$37 \cdot 73 \cdot 109 = 294409$。
:::

::: solution exr:prt-ll-converse
由于$p$是奇数，$M \equiv 3 \pmod 4$和$M \equiv 2 - 1 = 1 \pmod 3$。由二次互反律，$\left(\frac{3}{M}\right) = -\left(\frac{M}{3}\right) = -1$。又$M \equiv 7 \pmod 8$，所以$\left(\frac{2}{M}\right) = 1$。在$X$中，欧拉判别法给出$(\sqrt 3)^M = 3^{(M-1)/2} \sqrt 3 = -\sqrt 3$，以及$2^{(M-1)/2} = 1$。由于$M$整除二项式系数$\binom{M}{k}$（$0 < k < M$），$(a + b\sqrt 3)^M = a^M + b^M (\sqrt 3)^M = a - b\sqrt 3$。现在$(1 + \sqrt 3)^2/2 = 2 + \sqrt 3 = \omega$，并且
$$
\omega^{(M+1)/2} = \frac{(1 + \sqrt 3)(1 + \sqrt 3)^M}{2 \cdot 2^{(M-1)/2}} = \frac{(1 + \sqrt 3)(1 - \sqrt 3)}{2} = -1 .
$$
这里$(M + 1)/2 = 2^{p-1}$。所以在$X$中$s_{p-2} = \omega^{2^{p-2}} + \bar\omega^{2^{p-2}} = \bar\omega^{2^{p-2}}(\omega^{2^{p-1}} + 1) = 0$，即$M \mid s_{p-2}$。
:::





::: solution exr:prt-miller-source
Miller 检验在底数不超过某个界的范围内对@sec:prt-miller-rabin进行检验。如果广义黎曼假设成立，那么每个合数$n$都有一个底数，能在不超过常数乘以$(\log n)^2$的范围内揭露出它，因此该检验在多项式时间内运行。论文的证明方法是：先说明那些说谎的底数位于一个真子群中，再由该假设在子群之外给出一个较小的元素 [@miller1976]。
:::

::: solution exr:prt-rabin-source
Rabin 证明，至多四分之一的底数是强说谎者，因此$t$个随机底数给出错误答案的概率至多为$4^{-t}$。这个概率来自底数的随机选择，与输入无关，所以对每个$n$都成立；增加轮数可以使它任意小 [@rabin1980]。
:::

::: solution exr:prt-aks-source
当$\gcd(a, n) = 1$时，$n$是素数，当且仅当作为多项式有$(x + a)^n \equiv x^n + a$（模$n$）。对素数来说，中间的二项式系数都为零。对合数$n$，若素数$p$满足$p^k$恰好整除$n$，则$p^k \nmid \binom{n}{p}$，所以$x^p$的系数不为 0。该检验针对某个较小的$r$和几个$a$，检查该恒等式模$x^r - 1$和模$n$是否成立，并证明这仍能判定素性 [@agrawal2004]。
:::

::: solution exr:prt-carmichael-source
他们选取有很多因子的$L$，并找到许多满足$p - 1 \mid L$的素数$p$。这些素数模$L$的余数落在模$L$的单位群中。计数论证表明，这些素数中许多不同素数的乘积都$\equiv 1 \pmod L$。每个这样的乘积$n$对其每个素因子都满足$p - 1 \mid L \mid n - 1$，所以按 Korselt 判别法，它是 Carmichael 数 [@alford1994]。
:::





::: solution exr:prt-compute-test
两种检验结果一致。这些数中恰好有两个是素数，$10^{100} + 267$和$10^{100} + 949$。由于$\log 10^{100} \approx 230$，素数定理预测约有$1000/230 \approx 4.3$个素数。
:::




