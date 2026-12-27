---
title: 齐格蒙迪定理
---

$n = 1, 2, 3, \dots$时的数$2^n - 1$为$1, 3, 7, 15, 31, 63, 127, 255, \dots$，其中几乎每一个都带来一个以前没有出现过的质数：3、7、5、31，然后$63 = 3^2 \cdot 7$中没有新质数，接着是127和17。

::: definition def:oly-primitive-divisor (原始素因子)
设$a > b \geq 1$是互素的整数，且$n \geq 1$。素数$p$称为$a^n - b^n$的一个**本原素因子**，如果$p \mid a^n - b^n$，且对$1 \leq k < n$有$p \nmid a^k - b^k$。
:::

对于$b = 1$而言，这说明$a$对模$p$的阶为$n$。然后$n \mid p - 1$，因此$p \equiv 1 \pmod n$且$p > n$。

::: theorem thm:oly-zsigmondy (齐格蒙迪定理)
设$a > b \geq 1$为互素整数，且$n \geq 2$。那么$a^n - b^n$有一个本原素因子，以下两种情形除外：$n = 2$且$a + b$是2的幂；以及$a = 2$、$b = 1$、$n = 6$。
:::

Bang 于1886年证明了情形$b = 1$[@bang1886]，齐格蒙迪于1892年证明了一般情形[@zsigmondy1892]。这个结果常称为**齐格蒙迪定理**。情形$n = 2$是例外，因为$a^2 - b^2 = (a - b)(a + b)$；而且当$a + b$是2的幂时，每个素因子都整除$a - b$。例如$3^2 - 1 = 8$。情形$2^6 - 1$就是上面列表中的那一种。@fig:oly-zsigmondy展示了$n \leq 24$时$2^n - 1$的本原素因子。

::: figure fig:oly-zsigmondy {fig=t1-oly-zsigmondy width=0.85}
$2 \leq n \leq 24$时$2^n - 1$的本原素因子$p$，以$\log_{10} p$的形式画出。除了$n = 6$，每个$n$都至少有一个。它们都在虚线$p = n + 1$的上方，因为$p \equiv 1 \pmod n$。当$n = 11$时它们是23和89，当$n = 23$时它们是47和178481。
:::

## 当$a \geq 3$时的证明

我们对情形$b = 1$且$a \geq 3$给出证明，用的是@def:cheb-cyclotomic中的分圆多项式。$a^n - 1$的本原素因子整除$\Phi_n(a)$。事实上，$x^n - 1$是$n$的各正因数$k$所对应的$\Phi_k(x)$的乘积。对真因数$k$，数$\Phi_k(a)$整除$a^k - 1$，而本原素因子不整除它。由@prop:cheb-cyclotomic-divisors，$\Phi_n(a)$的素因子$q$若满足$q \nmid n$，就是本原素因子。其余的素因子很少。

::: proposition prop:oly-zsigmondy-weak ($\Phi_n(a)$中不是本原素因子的那些素因子)
设$a \geq 2$且$n \geq 3$，设$q$是$\Phi_n(a)$的素因子，但不是$a^n - 1$的本原素因子。那么$q$是$n$的最大素因子，且$q^2 \nmid \Phi_n(a)$。若$a \geq 3$，则$a^n - 1$有一个本原素因子。
:::

::: proof
设$d$是$a$模$q$的阶。那么$d \mid n$且$d < n$，并且由@prop:cheb-cyclotomic-divisors得$q \mid n$。写成$n = dm$，其中$m > 1$。对$m$的素因子$r$，$n/r$的每个因数都是$n$的真因数，所以$\Phi_n(x)(x^{n/r} - 1)$整除$x^n - 1$。因此$q$整除
$$
Q_r = \frac{a^n - 1}{a^{n/r} - 1} .
$$
如果$q$是奇数，就对$A = a^d$和$1$应用@thm:oly-lte，得到$v_q(Q_r) = v_q(m) - v_q(m/r)$：当$r = q$时它为1，否则为0。所以$m$的每个素因子都是$q$，且$n = d q^j$。由于$d \mid q - 1$，$d$的所有素因子都小于$q$，所以$q$是$n$的最大素因子。还有$v_q(\Phi_n(a)) \leq v_q(Q_q) = 1$。

若$q = 2$，则$a$是奇数，且$d = 1$。对奇素数$r$，$Q_r$是$r$个$a$的奇次幂之和，因而是奇数，所以$m$和$n$都是2的幂。于是$n \geq 4$和$\Phi_n(a) = a^{n/2} + 1 \equiv 2 \pmod 4$，因为$a^{n/2}$是奇数的平方。

现在设 $a \geq 3$，设 $P$为 $n$的最大质因数。若 $a^n - 1$没有本原质因数，则由第一部分可知 $\Phi_n(a)$整除 $P$。但每个本原的 $n$ 次单位根 $\zeta \neq 1$ 都有 $|a - \zeta| > a - 1 \geq 2$，所以 $|\Phi_n(a)| > 2^{\varphi(n)}$。由于 $P \mid n$、$\varphi(n) \geq P - 1$ 和 $2^{P-1} \geq P$。因此 $|\Phi_n(a)| > P$，矛盾。
:::

对于 $a = 2$，界限 $|\Phi_n(2)| > 1$ 太弱；事实上 $\Phi_6(2) = 3$ 是 6 的最大质因数。完整证明给出了 $\Phi_n(2)$ 更紧的界限[@zsigmondy1892]。

## 使用该定理

找出所有满足 $2^n - 1 = 3^k$ 的 $n \geq 1$ 和 $k \geq 1$。质数 3 整除 $2^2 - 1$，所以它只在 $n = 2$ 时是本原的。对于 $n \geq 3$ 且 $n \neq 6$，数 $2^n - 1$ 有本原质因数，它不等于 3。对于 $n = 6$，$63$ 不是 3 的幂，而 $n = 1$ 给出 $1$。所以 $n = 2$，$k = 1$ 是唯一的解。

@alg:oly-zsigmondy无需完全分解 $a^n - b^n$ 就能找出本原质因数。

::: algorithm alg:oly-zsigmondy (原始素因子)
1. 给定互素的$a > b \geq 1$和$n \geq 1$；设$m = a^n - b^n$
2. 对 $n$ 的每个真因数 $k$
3. | 而当$g = \gcd(m, a^k - b^k) > 1$时，将$m$替换为$m/g$
4. 返回 $m$ 的质因数
:::

```go file=examples/T1/olympiad/olympiad.go region=zsigmondy
// Primitive returns the primitive prime divisors of a^n - b^n for
// a > b >= 1 with gcd(a, b) = 1: the primes that divide a^n - b^n and no
// a^k - b^k with 1 <= k < n. It divides out the common factors with
// a^k - b^k for every proper divisor k of n; what is left has only
// primitive prime factors, which it finds with factor.Factor. The part left
// must be below 2^63.
func Primitive(a, b int64, n int) []uint64 {
    m := diff(a, b, n)
    g := new(big.Int)
    for k := 1; k < n; k++ {
        if n%k != 0 {
            continue
        }
        d := diff(a, b, k)
        for g.GCD(nil, nil, m, d).Cmp(big.NewInt(1)) != 0 {
            m.Quo(m, g)
        }
    }
    if !m.IsUint64() || m.Uint64() >= 1<<63 {
        panic("olympiad: primitive part too large")
    }
    ps := factor.Factor(m.Uint64())
    return slices.Compact(ps)
}
```

测试对所有互素的 $1 \leq b < a \leq 10$ 和所有满足 $a^n - b^n < 2^{62}$ 的 $n \geq 2$ 运行该步骤。它找出例外 $2^6 - 1$、$3^2 - 1$、$5^2 - 3^2$、$7^2 - 1$ 和 $9^2 - 7^2$，它们都属于 @thm:oly-zsigmondy 中的两种类型。

::: check chk:oly-zsigmondy
1. 求$2^{10} - 1$和$3^4 - 1$的原始素因子。
2. 为什么当 $n \geq 2$ 时，2 永远不是 $a^n - 1$ 的本原质因数？
3. 证明$5^2 - 3^2$没有原初素因子。
:::
