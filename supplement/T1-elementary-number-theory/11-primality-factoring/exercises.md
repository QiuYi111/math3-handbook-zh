---
title: 习题
---

> 本节为节选，部分内容未收录。

::: exercise exr:prt-fermat-91 {level=1}
以 2 和 3 为底，对$n = 91$运行费马检验，分别在模 7 和模 13 下计算。哪个底数证明 91 是合数？91 对另一个底数是伪质数吗？
:::





::: exercise exr:prt-561-direct {level=1}
不使用科塞尔特判别法，通过模 3、11 和 17 计算，证明对每个与 561 互质的$a$都有$a^{560} \equiv 1 \pmod{561}$。
:::

::: exercise exr:prt-carmichael-small {level=2}
证明$1105$和$1729$是卡迈克尔数。对 1729，找出使米勒-拉宾检验能暴露它的最小底数$a \geq 2$。
:::

::: exercise exr:prt-carmichael-shape {level=2}
用@thm:prt-korselt证明卡迈克尔数是奇数，并且至少有三个素因子。对第二部分，假设$n = pq$，其中$p < q$，并考察$n - 1$模$q - 1$。
:::

::: exercise exr:prt-chain-2047 {level=2}
计算$n = 2047$和$a = 3$对应的@alg:prt-miller-rabin链。2047 对底数 3 是伪质数吗？是强伪质数吗？
:::

::: exercise exr:prt-pepin-small {level=2}
手工证明$F_3 = 257$是质数：用@prop:prt-pepin，列出对$k = 0, \dots, 7$的$3^{2^k} \bmod 257$。然后用计算机对$F_4 = 65537$做同样的事。
:::

::: exercise exr:prt-chain-prime {level=2}
设$n$是奇质数，$n - 1 = 2^s d$，其中$d$是奇数，且$1 \leq a \leq n - 1$。证明$a^d \equiv 1$，或者对某个$r < s$有$a^{2^r d} \equiv -1$。由此推出质数永远不是强伪质数。
:::

::: exercise exr:prt-chernick {level=3}
设$k \geq 1$使得$6k + 1$、$12k + 1$和$18k + 1$都是素数。证明它们的乘积是卡迈克尔数。找出前两个这样的$k$。
:::

::: exercise exr:prt-ll-converse {level=3}
证明@thm:prt-lucas-lehmer的另一半：如果$M = M_p$是素数，那么$M \mid s_{p-2}$。利用其证明中取$q = M$时的环$X$，依次证明$\left(\frac{3}{M}\right) = -1$、$(a + b\sqrt 3)^M = a - b\sqrt 3$在$X$中成立、$\omega = (1 + \sqrt 3)^2/2$，以及$\omega^{(M+1)/2} = -1$。
:::





::: exercise exr:prt-miller-source {level=4 source=miller1976}
阅读米勒的论文。它给出了哪种检验？广义黎曼假设如何界定暴露一个合数所需的最小底数？
:::

::: exercise exr:prt-rabin-source {level=4 source=rabin1980}
阅读拉宾的论文。他如何给出说谎者所占比例的上界？关于算法中随机选择的使用，他又说了什么？
:::

::: exercise exr:prt-aks-source {level=4 source=agrawal2004}
阅读阿格拉瓦尔、卡亚尔和萨克塞纳的论文。陈述他们的检验所验证的恒等式，并解释为什么它对素数$n$成立，而对合数$n$不成立。
:::

::: exercise exr:prt-carmichael-source {level=4 source=alford1994}
阅读奥尔福德、格兰维尔和波默伦斯的论文。他们如何由素数$p$构造出许多卡迈克尔数，其中$p - 1$整除一个固定的数$L$？
:::





::: exercise exr:prt-compute-test {level=2 compute=true}
用 Go 程序包`primality`，以`ProbablyPrime`检验这些数$10^{100} + 1, \dots, 10^{100} + 1000$，并把结果与标准库中的`big.ProbablyPrime`比较。其中有多少个素数？素数定理又预测了多少个？
:::




