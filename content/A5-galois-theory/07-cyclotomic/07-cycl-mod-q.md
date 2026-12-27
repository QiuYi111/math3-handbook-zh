---
title: 模素数的分圆多项式
---

$\Phi_n$在$\mathbb{Q}$上不可约，但模素数$q$时可能分解。A4 在$q \nmid n$（@prop:irrt-cyclotomic-mod-q）时求出了各因式的次数。这里第五章的弗罗贝尼乌斯自同构用一行就给出了同样的答案。一个推论是欧几里得关于素数$q \equiv 1 \pmod n$的论证。

## 因式分解

设$q$为质数，且$q \nmid n$成立，设$e$为$q$对模$n$的阶，即最小的$e \geq 1$使得$q^e \equiv 1 \pmod n$成立。记$\bar\Phi_n$为$\Phi_n$在$\mathbb{F}_q[x]$中的像。

::: theorem thm:cycl-mod-q (模素数的分圆多项式)
设$q$为素数，且$q \nmid n$成立，设$e$为$q$对模$n$的阶。则$\bar\Phi_n$是$\mathbb{F}_q[x]$中$\varphi(n)/e$个互异的首一不可约多项式的乘积，每个次数为$e$。特别地：

1. $\bar\Phi_n$是线性因式的乘积，当且仅当$q \equiv 1 \pmod n$；
2. $\bar\Phi_n$不可约当且仅当$q$生成$(\mathbb{Z}/n\mathbb{Z})^\times$。
:::

::: proof
设$F$是$x^n - 1$在$\mathbb{F}_q$上的分裂域。由@prop:cycl-roots-cyclic，它的$n$次单位根构成一个阶为$n$的循环群。首先我们证明：对每个$d \mid n$，$\bar\Phi_d$是$x - \beta$在阶为$d$的$\beta \in F$上的乘积。把@prop:cycl-product模$q$约化得到$x^d - 1 = \prod_{c \mid d} \bar\Phi_c$。按阶对$x^d - 1$的根分组，也得到$x^d - 1 = \prod_{c \mid d} \prod_{\operatorname{ord}\beta = c} (x - \beta)$。通过对$d$归纳，对应于$c < d$的因子相同，在$F[x]$中消去它们便得到关于$d$的结论。

设$\beta \in F$的阶为$n$。由@prop:ffld-conjugates，$\beta$在$\mathbb{F}_q$上的共轭是$\beta, \beta^q, \beta^{q^2}, \dots$，即它在弗罗贝尼乌斯自同构下的轨道。现在$\beta^{q^k} = \beta$当且仅当$q^k \equiv 1 \pmod n$，所以轨道有$e$个元素。因此$\beta$的最小多项式次数为$e$。$\bar\Phi_n$的每个不可约因式是它的某个根的最小多项式，所以次数为$e$。这些因式互不相同，因为$x^n - 1$没有重根。因式的个数为$\varphi(n)/e$。

第一部分是情形$e = 1$。第二部分是情形$e = \varphi(n)$，当$q$的幂填满阶为$\varphi(n)$的群时。
:::

::: lean thm:cycl-mod-q
:::

证明是小范围的伽罗瓦对应。弗罗贝尼乌斯自同构$F$作用于原根的方式为$\beta \mapsto \beta^q$，即$q \in (\mathbb{Z}/n\mathbb{Z})^\times$的作用。$\bar\Phi_n$的因式与由$q$生成的子群的陪集相匹配。

::: example ex:cycl-phi7-mod-q (多项式Φ_7模小素数)
2的幂模7为$2, 4, 1$，因此$e = 3$，而$\Phi_7$是模2下两个三次多项式的乘积：
$$ x^6 + x^5 + \dots + 1 \equiv (x^3 + x + 1)(x^3 + x^2 + 1) \pmod 2 . $$
$q = 3$ 的阶为 6，$\Phi_7$ 模 3 不可约。$q = 13$ 的阶为 2，对应三个二次多项式。$q = 29 = 4 \cdot 7 + 1$ 的阶为 1，$\Phi_7$ 在 $\mathbb{F}_{29}$ 中有六个根，即阶为 7 的元素。@fig:cycl-mod-q 展示了小于 50 的素数的规律。
:::

::: figure fig:cycl-mod-q {fig=a5-cycl-mod-q width=0.95}
$\Phi_7$对每个素数$q < 50$模$q \neq 7$的因式次数，以条形表示分成各因式。颜色是$q$模7的阶$e$：$e = 1$有六个一次因式（$q = 29, 43$），$e = 2$有三个二次因式，$e = 3$有两个三次因式，$e = 6$有一个六次因式。阶只取决于$q \bmod 7$。
:::

次数可以不经因式分解而算出。该算法求出$q$的阶，并返回$\varphi(n)/e$个次数为$e$的因式。测试`TestModQ`通过与对A4做试除因式分解的结果比较来检验它。它用$n \leq 30$、$q < 50$、$q \nmid n$和$q^{\varphi(n)/2} \leq 10^5$检查了224组。

::: algorithm alg:cycl-mod-q (分圆多项式模q的因式次数)
1. $e \gets$ 满足 $q^k \equiv 1 \pmod n$ 的最小 $k \geq 1$
2. 返回 $\varphi(n)/e$ 个次数为 $e$ 的因式
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=modq
// ModQDegrees returns the degrees of the irreducible factors of Phi_n
// modulo a prime q that does not divide n: phi(n)/e factors, each of
// degree e, the order of q modulo n. The Frobenius map a -> a^q acts on
// the primitive n-th roots as zeta -> zeta^q, and its orbits have e
// elements.
func ModQDegrees(n, q int) []int {
    if n == 1 {
        return []int{1}
    }
    e := MultOrder(q, n)
    ds := make([]int, Totient(n)/e)
    for i := range ds {
        ds[i] = e
    }
    return ds
}
```

## 模1的素数

该定理的第一部分对$\Phi_n$在整数值处有逆定理。

::: proposition prop:cycl-primes-1-mod-n (模n余1的素数)
1. 设$a$为整数，$q$为质数且满足$q \nmid n$。若$q$整除$\Phi_n(a)$，则$q \equiv 1 \pmod n$。
2. 对于每一个$n \geq 1$，都存在无穷多个素数$q \equiv 1 \pmod n$。
:::

::: proof
1. 类 $\bar a \in \mathbb{F}_q$ 是类 $\bar\Phi_n$ 的根。根据 @thm:cycl-mod-q 的证明，它在 $\mathbb{F}_q^\times$ 中的阶为 $n$。由拉格朗日定理可知，$n$ 整除 $q - 1$。

2. 对于$n = 1$每一个素数都成立，因此设$n \geq 2$。假设$q_1, \dots, q_r$是所有素数$\equiv 1 \pmod n$，并令$a = nq_1 \cdots q_r$。由于$\Phi_n(0) = 1$，$\Phi_n(a) \equiv 1$对每个$a$的素因子同余。此外$\lvert\Phi_n(a)\rvert > 1$：每个原根$\zeta$都不等于1，所以$\lvert a - \zeta\rvert^2 = a^2 - 2a\operatorname{Re}\zeta + 1 > (a - 1)^2 \geq 1$。设$q$是$\Phi_n(a)$的一个素因子。则$q \nmid a$，因此$q \nmid n$，而$q$不是$q_i$中的任何一个。由第1部分可知$q \equiv 1 \pmod n$，矛盾。
:::

::: lean prop:cycl-primes-1-mod-n
:::

对于$n = 7$和$a = 7$，$\Phi_7(7) = (7^7 - 1)/6 = 137257 = 29 \cdot 4733$，且两个因式都$\equiv 1 \pmod 7$。测试`TestPrimeFactors`用许多$n$和$a$检验了第1部分。狄利克雷定理表明，每个步长为$\gcd(a, n) = 1$的数列$a, a + n, a + 2n, \dots$中都有无穷多个素数。其证明需要分析方法，而情形$a = 1$只需$\Phi_n$。

::: check chk:cycl-mod-q
1. $\Phi_{12}$模5分解成多少个几次的因式？模13呢？
2. 对于哪些素数 $q$，$\Phi_5$在模 $q$下不可约？
3. 找出$\Phi_5(2) = 31$和$\Phi_5(3)$的一个质因数，并验证每个结果都是$\equiv 1 \pmod 5$。
:::
