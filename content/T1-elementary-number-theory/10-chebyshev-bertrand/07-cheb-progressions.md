---
title: 等差数列中的素数
---

欧几里得的证明可以推广到某些等差数列。F1 证明了形如$\equiv 3 \pmod 4$的素数有无穷多个（@exr:pc-4k3），而@prop:qres-primes-4k1证明了形如$\equiv 1 \pmod 4$的素数有无穷多个。本节用根为单位根的此类多项式，证明了：对每个$n$，形如$\equiv 1 \pmod n$的素数有无穷多个。

## 分圆多项式

满足$\zeta^n = 1$的复数$\zeta$叫作$n$次单位根。若对$0 < d < n$都有$\zeta^d \neq 1$，则称它是本原的。$n$次本原单位根是满足$1 \leq k \leq n$且$\gcd(k, n) = 1$的数$e^{2\pi i k/n}$，所以共有$\varphi(n)$个。

::: definition def:cheb-cyclotomic (分圆多项式)
对于$n \geq 1$，第$n$个**分圆多项式**（cyclotomic polynomial）是
$$
\Phi_n(x) = \prod_{\zeta} (x - \zeta) ,
$$
其中$\zeta$遍历本原$n$次单位根。
:::

于是$\Phi_1(x) = x - 1$、$\Phi_2(x) = x + 1$和$\Phi_4(x) = x^2 + 1$。当$p$是素数时，$\Phi_p(x) = 1 + x + \cdots + x^{p - 1}$，即@sec:rcp-gauss-sums的多项式。每个$n$次单位根恰好是一个$d$次本原单位根，对应$n$的唯一一个因数$d$（即阶）。把$x^n - 1$的$n$个根按阶分组，得到
$$
x^n - 1 = \prod_{d \mid n} \Phi_d(x) ,
$$
这个关系@sec:arf-mobius曾用来描述$\Phi_n$。它对$n$归纳，说明$\Phi_n$的系数是整数。事实上，$\Phi_n$等于$x^n - 1$除以所有满足$d \mid n$、$d < n$的$\Phi_d$的乘积。该乘积系数是整数，首项系数为 1，而除以这样的多项式做长除，结果仍是整数。Go 函数就是这样做的：

```go file=examples/T1/primes/primes.go region=cyclotomic
// Cyclotomic returns the coefficients c[0], ..., c[phi(n)] of Phi_n(x),
// lowest degree first. It divides x^n - 1 by Phi_d(x) for every proper
// divisor d of n. Each Phi_d is monic with integer coefficients, so the
// long division stays in the integers.
func Cyclotomic(n int) []int64 {
    num := make([]int64, n+1)
    num[0], num[n] = -1, 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            num = divide(num, Cyclotomic(d))
        }
    }
    return num
}

// divide returns a / b for a monic b that divides a exactly.
func divide(a, b []int64) []int64 {
    r := append([]int64(nil), a...)
    q := make([]int64, len(a)-len(b)+1)
    for i := len(q) - 1; i >= 0; i-- {
        c := r[i+len(b)-1]
        q[i] = c
        for j, bj := range b {
            r[i+j] -= c * bj
        }
    }
    return q
}
```

例如 $\Phi_{12}(x) = x^4 - x^2 + 1$。$\Phi_n$的系数在每一个 $n < 105$处都是 $0$ 和 $\pm 1$，但 $\Phi_{105}$在 $x^7$和 $x^{41}$处的系数是 $-2$。另外 $\Phi_n(0) = 1$对于 $n \geq 2$，因为 $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$中的常数项相乘得到 $-1$，且 $\Phi_1(0) = -1$。

## 取值中的素因子

在整数点上的$\Phi_n$具有特殊的质因数。

::: proposition prop:cheb-cyclotomic-divisors (分圆多项式的值中的素因子)
设$n \geq 1$和$a$为整数，设$q$为素数，且$q \mid \Phi_n(a)$与$q \nmid n$。那么$a$模$q$的阶是$n$，并且$q \equiv 1 \pmod n$。
:::

::: proof
本证明中的所有多项式系数都是整数，并且按模$q$理解它们。因为$\Phi_n(a)$整除$a^n - 1$，所以有$a^n \equiv 1 \pmod q$和$q \nmid a$。设$d$是$a$模$q$的阶（@def:ord-order）。由@prop:ord-divides可知$d \mid n$。

假设$d < n$。那么$q$整除$a^d - 1 = \prod_{e \mid d} \Phi_e(a)$，所以对某个$e \mid d$有$q \mid \Phi_e(a)$。现在$e$和$n$是$n$的两个不同正因数，所以$\Phi_e(x)\Phi_n(x)$整除$x^n - 1$。这两个因子在模$q$下都在$a$处为零，因此每个在模$q$下都含有因子$x - a$，并且
$$
x^n - 1 \equiv (x - a)^2 g(x) \pmod q
$$
其中$g$是一个多项式。求导得$n x^{n - 1} \equiv (x - a)\bigl(2g(x) + (x - a)g'(x)\bigr)$。在$x = a$处，这给出$n a^{n - 1} \equiv 0 \pmod q$。但$q \nmid n$且$q \nmid a$，矛盾。

所以$d = n$。由费马小定理，$a^{q - 1} \equiv 1$，因此$n \mid q - 1$。
:::

例如$\Phi_{12}(2) = 13$和$\Phi_{12}(10) = 9901$，两者都是素数，且都满足$\equiv 1 \pmod{12}$。

::: theorem thm:cheb-primes-one-mod-n (同余于1模n的素数)
对每个$n \geq 1$，形如$p \equiv 1 \pmod n$的素数都有无穷多个。
:::

::: proof
设$p_1, \dots, p_r$是形如$\equiv 1 \pmod n$的素数组成的任意有限列表，可以为空。我们再找一个。令$P = n p_1 \cdots p_r$。对每个整数$k$，有$\Phi_n(kP) \equiv \Phi_n(0) = \pm 1 \pmod P$。因为$\Phi_n$的首项系数为1，次数是$\varphi(n) \geq 1$，所以对某个$k$有$|\Phi_n(kP)| > 1$。设$q$是$\Phi_n(kP)$的一个素因子。那么$q \nmid P$，所以$q \nmid n$，而$q$不在列表中。由@prop:cheb-cyclotomic-divisors可知$q \equiv 1 \pmod n$。
:::

取$n = 8 q_1 \cdots q_r$，就为@sec:qres-sums提供了所需的素数。

## 狄利克雷定理

对其他剩余类，初等方法只能给出特殊情况。一般定理需要用到分析学。

::: theorem thm:cheb-dirichlet (狄利克雷定理)
设$n \geq 1$和$a$为整数，且满足$\gcd(a, n) = 1$。则存在无穷多个素数$p \equiv a \pmod n$。
:::

这就是**狄利克雷定理**，是关于等差数列中素数的定理。它于1837年用群$(\mathbb{Z}/n\mathbb{Z})^\times$的特征和级数$\sum \chi(m) m^{-s}$得到证明 [@dirichlet1837]。这里不给出证明，T3会证明它。德·拉瓦莱普桑在1896年证明了更强的结论：$\varphi(n)$个剩余类中的素数同样多，也就是说，满足$p \equiv a \pmod n$的素数$p \leq x$的个数除以$\pi(x)$，会趋于$1/\varphi(n)$ [@vallee1896]。下图@fig:cheb-progressions显示了模10的四个剩余类中小于1000的素数。

::: figure fig:cheb-progressions {fig=t1-cheb-progressions width=0.7}
小于1000的素数按模10分成$1$、$3$、$7$和$9$四类。四类的个数分别是40、42、46和38，都接近平均数$41.5$（虚线）。素数2和5不属于任何一类。
:::

模4余3的类（不是模10的非平方剩余类），略占上风。切比雪夫在1853年注意到，对大多数$x$，形如$\equiv 3 \pmod 4$的素数会以同样方式领先形如$\equiv 1 \pmod 4$的素数。这种偏差并不与本定理矛盾，因为领先的幅度相对总数来说很小。

另一种意义上的“数列”，是具有固定差值的素数列表，例如$5, 11, 17, 23, 29$。2004年，格林和陶证明：素数中包含任意有限长度的这种列表 [@greentao2008]。

::: check chk:cheb-progressions
1. 计算$\Phi_3$、$\Phi_6$和$\Phi_8$，并验证它们的次数分别为$\varphi(3)$、$\varphi(6)$和$\varphi(8)$。
2. 分解$\Phi_6(2) = 3$和$\Phi_6(5) = 21$。哪个素因子不满足$\equiv 1 \pmod 6$？为什么这是允许的？
3. 用$n = 4$和空列表，执行@thm:cheb-primes-one-mod-n的证明。$k = 1$会给出哪个素数？
:::
