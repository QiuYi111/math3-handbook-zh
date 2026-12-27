---
title: 练习
---

::: exercise exr:zn-inverses {level=1}
求逆元，或说明逆元不存在：$7$模 31，$11$模 26，$9$模 40，以及$12$模 30。
:::

::: exercise exr:zn-solve-linear {level=1}
1. 解$5x \equiv 3 \pmod{17}$、$12x \equiv 18 \pmod{30}$和$14x \equiv 9 \pmod{21}$。
2. 证明$ab \equiv ac \pmod n$成立当且仅当$b \equiv c \pmod{n/\gcd(a, n)}$成立。
:::

::: exercise exr:zn-small-tables {level=1}
写出$\mathbb{Z}/5\mathbb{Z}$和$\mathbb{Z}/6\mathbb{Z}$的乘法表。标出单位和零因子，并给出每个单位的逆元。
:::

::: exercise exr:zn-residue-systems {level=1}
下列集合中哪些是模 7 的完全剩余系？分别说明理由。

1. $\{0, 8, 16, 24, 32, 40, 48\}$.
2. $\{1^2, 2^2, 3^2, 4^2, 5^2, 6^2, 7^2\}$.
3. $\{-3, -2, -1, 0, 1, 2, 3\}$.
:::

::: exercise exr:zn-crt-noncoprime {level=2}
解每个方程组，或说明它无解。

1. $x \equiv 5 \pmod{12}$, $x \equiv 11 \pmod{18}$.
2. $x \equiv 3 \pmod{10}$, $x \equiv 8 \pmod{15}$.
3. $x \equiv 1 \pmod 6$, $x \equiv 2 \pmod 4$.
:::

::: exercise exr:zn-square-roots-of-one {level=2}
设$N(n)$为$x^2 \equiv 1 \pmod n$的根的个数。

1. 证明：对于奇素数 $p$ 和 $k \geq 1$，有 $N(p^k) = 2$。
2. 证明：对$k \geq 3$，有$N(2) = 1$、$N(4) = 2$和$N(2^k) = 4$。
3. 给出$N(n)$的公式，再用@fig:zn-root-counts检验它。
:::

::: exercise exr:zn-wilson-13 {level=2}
不用计算机，求出$10! \bmod 11$、$12! \bmod 13$和$11! \bmod 13$。使用@fig:zn-wilson-pairs中的数对来计算后两个。
:::

::: exercise exr:zn-half-factorial {level=2}
设$p$为奇素数，且$h = (p - 1)/2$。在$(p - 1)!$中将$k$与$p - k$配对，以证明$(h!)^2 \equiv (-1)^{(p+1)/2} \pmod p$。由此推出：当$p \equiv 1 \pmod 4$时，$x^2 \equiv -1 \pmod p$有根，并求出$p = 13$的一个根。
:::

::: exercise exr:zn-many-roots {level=2}
1. 证明$x^2 \equiv x \pmod 6$有四个根，尽管它的次数是2。
2. 找一个次数为2的多项式，使它在模4的每个同余类中都有根。为什么这不违背@thm:zn-lagrange？
:::

::: exercise exr:zn-idempotents {level=2}
若$e^2 = e$，则称类$e$是幂等的。求模10、12和30的所有幂等元。用@prop:zn-root-count证明：当$n$有$r$个不同的质因数时，这样的幂等元有$2^r$个。
:::

::: exercise exr:zn-power-chain {level=2}
1. 计算@alg:zn-power-mod在$e = 23$和$e = 1000$中的平方运算与乘法运算次数。
2. 用六次乘法通过指数链计算 $x^{23}$。
3. 手算$3^{2002} \bmod 100$，先用欧拉定理，再用反复平方法。
:::

::: exercise exr:zn-hensel-singular {level=3}
求$x^3 \equiv 1$模3、9和27的所有根。用导数说明：为什么模3的根不能恰好提升为模9的一个根，而@thm:zn-hensel在根为单根时会给出这样的结果。
:::

::: exercise exr:zn-wolstenholme {level=3}
设$p \geq 5$为一个质数。证明分子为
$$ 1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{p - 1} $$
能被$p^2$整除。这是沃尔斯滕霍姆定理。
:::

::: exercise exr:zn-product-of-units {level=3}
设$n \geq 3$。证明所有模$n$的单位之积与$x^2 \equiv 1 \pmod n$的根之积同余。对$n = 15$和$n = 18$分别计算这两个乘积。
:::

::: exercise exr:zn-gauss-product {level=4 source=gauss1801}
高斯在《算术研究》中证明：所有模$n \geq 3$的单位之积，当$n$为4、$p^k$或$2p^k$（其中$p$为奇素数）时为$-1$，否则为$+1$。用@exr:zn-product-of-units和@exr:zn-square-roots-of-one证明这一点。
:::

::: exercise exr:zn-wilson-history {level=4 source=weil1984}
爱德华·沃林于1770年发表了威尔逊定理，但未给出证明；拉格朗日于1771年给出了证明。拉格朗日的证明比较了$(x + 1)(x + 2) \cdots (x + p - 1)$与$x^{p-1} - 1$的系数。证明：$1, 2, \dots, p - 1$的初等对称和$e_j$在$1 \leq j \leq p - 2$时满足$e_j \equiv 0 \pmod p$，并由$e_{p-1} = (p - 1)!$推出威尔逊定理。
:::

::: exercise exr:zn-roots-compute {level=2 compute=true}
编写一个程序，计算$x^2 \equiv a \pmod n$在所有$n \leq 200$和所有$a$中的根的个数。使用@prop:zn-root-count从模素数幂的计数结果中计算每个计数，并与直接计数进行比较。对于哪些$n$，$x^2 \equiv 1$的根最多？哪一对$(n, a)$给出的根最多？
:::
