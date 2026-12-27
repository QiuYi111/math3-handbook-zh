---
title: 练习
---

::: exercise exr:sqs-write {level=1}
把 97、221 和 1000 写成两个平方数之和，列出所有满足$x \geq y \geq 0$的写法。再把 31 和 60 写成四个平方数之和。
:::

::: exercise exr:sqs-criterion {level=1}
用@thm:sqs-two-squares判断 98、99、125、147 和 1001 中哪些是两个平方数之和。对每个能表示的，找出一种表示。
:::

::: exercise exr:sqs-factor {level=1}
将 2、5、13 和 65 分解为高斯素数。利用 65 的分解，找出所有形如 $x^2 + y^2$ 的表示，其中 $x \geq y \geq 0$。
:::

::: exercise exr:sqs-r2-325 {level=2}
计算 $r_2(325)$ 与 @prop:sqs-r2。然后列出 $325 = x^2 + y^2$ 和 $x \geq y \geq 0$ 的表示形式，并验证数量。
:::

::: exercise exr:sqs-gcd {level=2}
计算 $5 + 12i$ 与 $3 + 4i$ 的最大公因数，使用 @alg:sqs-gaussian-gcd。利用因子分解 $5 + 12i = (3 + 2i)^2$ 和 $3 + 4i = (2 + i)^2$ 来解释结果。
:::

::: exercise exr:sqs-rational {level=2}
设$n$是一个正整数，它可以表示为两个有理数平方的和。证明$n$可以表示为两个整数平方的和。
:::

::: exercise exr:sqs-hypotenuse {level=2}
设$p \equiv 1 \pmod 4$为质数。证明$p$是一个三边为整数的直角三角形的斜边。求出$p = 13$和$p = 29$对应的三角形。7能否作为这样的三角形的斜边？
:::

::: exercise exr:sqs-uniqueness {level=3}
设$p$为质数，且$p = a^2 + b^2 = c^2 + d^2$成立。证明$\{a^2, b^2\} = \{c^2, d^2\}$，因此$r_2(p) = 8$对$p \equiv 1 \pmod 4$成立。给出两种证明：一种使用@thm:sqs-gaussian-primes，另一种通过计算$(ac + bd)(ac - bd)$模$p$。
:::

::: exercise exr:sqs-x2-2y2 {level=3}
证明奇素数$p$可表示为$x^2 + 2y^2$当且仅当$p \equiv 1$或$3 \pmod 8$。用@thm:qres-supplements代替$\left(\frac{-2}{p}\right)$，并沿用@thm:sqs-two-squares-prime的证明方法，结合泰勒引理。
:::

::: exercise exr:sqs-sqrt-minus-5 {level=3}
设$\mathbb{Z}[\sqrt{-5}]$为具有$a, b \in \mathbb{Z}$的$a + b\sqrt{-5}$类数，其范数为$N(a + b\sqrt{-5}) = a^2 + 5b^2$。证明$2$、$3$、$1 + \sqrt{-5}$和$1 - \sqrt{-5}$除了$\pm 1$和$\pm$本身外没有其他因数。由此可得$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$是两种不同的分解方式，因此唯一分解律不成立。在此处，@prop:sqs-gaussian-division的哪一步失败了？
:::

::: exercise exr:sqs-descent {level=3}
证明$x^2 + y^2 + z^2 = 2xyz$在整数范围内的解仅有$x = y = z = 0$。考虑该方程对 4 取模，并像证明@thm:sqs-four-squares一样使用降维法。
:::

::: exercise exr:sqs-zagier {level=4 source=zagier1990}
证明：Zagier 关于@prop:sqs-zagier-involution的映射$\iota$把第一种情形映到第三种，把第三种映到第一种，把第二种映到自身，并且对每个$s \in S$都有$\iota(\iota(s)) = s$。然后画出$p = 29$的$S$风车，找出交换的不动点。
:::

::: exercise exr:sqs-liouville {level=4 source=hardy2008}
验证利奥维尔恒等式
$$
6 (a_1^2 + a_2^2 + a_3^2 + a_4^2)^2 = \sum_{1 \leq i < j \leq 4} \bigl( (a_i + a_j)^4 + (a_i - a_j)^4 \bigr) .
$$
由它及@thm:sqs-four-squares可知，每一个正整数均可表示为至多53个四次方的和，因此$g(4) \leq 53$。将$n = 6N + r$用$0 \leq r \leq 5$表示。
:::

::: exercise exr:sqs-count {level=2 compute=true}
计算能表示为两个平方数之和的$n \leq 10^6$，有两种方法：一种是标记所有$x^2 + y^2 \leq 10^6$，另一种是使用@thm:sqs-two-squares的判别准则并结合最小素因子的筛法。将结果与$x / \sqrt{\log x}$在$x = 10^6$处的值进行比较。
:::
