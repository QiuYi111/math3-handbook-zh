---
title: 有限域的代数闭包
---

第五章对每个$n$构造了一个域$\mathbb{F}_{p^n}$，并求出了它的子域。本节把它们都放进同一个域，即一个塔的并。它的自同构群是本章的第一个无穷伽罗瓦群。

## 有限域的塔

由 @thm:ffld-subfields 可知，$\mathbb{F}_{p^m}$ 位于 $\mathbb{F}_{p^n}$ 中当且仅当 $m$ 整除 $n$。每个 $1!, 2!, 3!, \dots$ 都整除其后一个，且每当 $n \geq d$ 成立时，每个 $d$ 都整除 $n!$。因此，一系列大小为 $p^{n!}$ 的域覆盖了所有次数。

设$K_1 = \mathbb{F}_p$。对$n \geq 2$，设$K_n$是$x^{p^{n!}} - x$在$K_{n-1}$上的分裂域。$K_{n-1}$中每个元素都满足$a^{p^{(n-1)!}} = a$。把这一点用$n$次，得到$a^{p^{n!}} = a$，所以$K_{n-1}$在根之中。于是$K_n$由这些根在$\mathbb{F}_p$上生成，而@thm:ffld-existence说明$K_n$恰有$p^{n!}$个元素。

$K_1 \subseteq K_2 \subseteq \cdots$构成一条链。它们的并集$\Omega$是一个域：两个元素位于同一个$K_n$中，它们的和、积与商都在该域中计算。

::: proposition prop:igal-closure-fp (有限域的代数闭包) {lean="none: the statement is about the union of a chosen tower of finite fields, which is left to a later pass"}
设$\Omega = \bigcup_n K_n$如上所述。

1. 对于每一个$d \geq 1$，$\Omega$恰好有一个子域，包含$p^d$个元素，即集合$\{a \in \Omega : a^{p^d} = a\}$。称之为$\mathbb{F}_{p^d}$。
2. $\Omega$的每一个元素都属于某个$\mathbb{F}_{p^d}$，且$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$当且仅当$m \mid d$。
3. 每个次数至少为1、系数在$\Omega$中的多项式，在$\Omega$中都有一个根。
:::

::: proof
1. 取$n \geq d$，于是有$d \mid n!$。由@thm:ffld-subfields，$K_n$有一个含$p^d$个元素的子域，即$x^{p^d} - x$在$K_n$中的根。设$a$是含$p^d$个元素的子域中的元素，由该子域单位群上的拉格朗日定理，它满足$a^{p^d} = a$。该多项式在$\Omega$中至多有$p^d$个根，因此$\Omega$中含$p^d$个元素的子域就是这些根的集合。

2. $\Omega$的一个元素属于某个$K_n = \mathbb{F}_{p^{n!}}$。如果$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^d}$，则$m \mid d$由@thm:ffld-subfields得出。如果$m \mid d$，那么$x^{p^m} - x$的每一个根都是$x^{p^d} - x$的根。

3. $f$的系数属于某个$K_n$。设$g$是$f$在$K_n$上的不可约因式，次数为$e$，设$\alpha$是$g$在$K_n$的某个扩张中的一个根。则$K_n(\alpha)$有$p^N$个元素，且满足$N = n!\,e$。因此，如上所述，它是$x^{p^N} - x$在$K_n$上的分裂域。$\Omega$的子域$\mathbb{F}_{p^N}$包含$K_n$，因为$n! \mid N$；它也是一个这样的分裂域。由@thm:splf-uniqueness可知，存在一个固定$K_n$的同构$K_n(\alpha) \to \mathbb{F}_{p^N}$。它将$\alpha$映射到$\Omega$中$g$的一个根，因而是$f$的根。
:::

第三部分说明$\Omega$是代数闭域，且$\Omega$中的每一个元素都关于$\mathbb{F}_p$是代数的。这样的域称为$\mathbb{F}_p$的代数闭包，任何两个这样的域在$\mathbb{F}_p$（@thm:aclo-uniqueness）上同构。这里我们手工构造了一个，今后将用$\overline{\mathbb{F}}_p$表示$\Omega$。@fig:igal-opening画出了其子域格的一个有限片段。

计数可以检验第二部分。设$N_d$是$\mathbb{F}_p$上次数为$d$的首一不可约多项式的个数。由@thm:ffld-factor-xq知，$x^{p^n} - x$是那些满足$d \mid n$的多项式的乘积。比较次数，
$$ \sum_{d \mid n} d\, N_d = p^n . $$
对于$p = 2$，数$N_1, \dots, N_6$是$2, 1, 2, 3, 6, 9$。对于$n = 6$，和为$1 \cdot 2 + 2 \cdot 1 + 3 \cdot 2 + 6 \cdot 9 = 64 = 2^6$。每个次数为$d$的不可约多项式的$d$个根都在$\mathbb{F}_{p^d}$中，且不在任何更小的域中。函数`CountIrreducible`用莫比乌斯反演计算$N_d$，检验再与直接计数比较。

```go file=examples/A5/profinite/profinite.go region=count
// Mobius returns the Mobius function of n >= 1.
func Mobius(n int) int {
    mu := 1
    for l := 2; l*l <= n; l++ {
        if n%l == 0 {
            n /= l
            if n%l == 0 {
                return 0
            }
            mu = -mu
        }
    }
    if n > 1 {
        mu = -mu
    }
    return mu
}

func ipow(b, e int) int {
    r := 1
    for ; e > 0; e-- {
        r *= b
    }
    return r
}

// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, (1/n) sum over d | n of mu(d) p^(n/d).
func CountIrreducible(p, n int) int {
    s := 0
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            s += Mobius(d) * ipow(p, n/d)
        }
    }
    return s / n
}

// BruteIrreducible counts the monic irreducible polynomials of degree n over
// F_p by striking out every product of two monic polynomials of lower degree.
// A monic polynomial of degree d is coded as the integer p^d + sum c_i p^i.
func BruteIrreducible(p, n int) int {
    reducible := map[int]bool{}
    for d := 1; 2*d <= n; d++ {
        for f := ipow(p, d); f < 2*ipow(p, d) && f < ipow(p, d+1); f++ {
            for g := ipow(p, n-d); g < ipow(p, n-d+1); g++ {
                if g/ipow(p, n-d) != 1 {
                    continue
                }
                reducible[code(mul(poly(f, p), poly(g, p), p), p)] = true
            }
        }
    }
    return ipow(p, n) - len(reducible)
}

// poly decodes an integer into its coefficients, the constant term first.
func poly(c, p int) []int {
    var f []int
    for ; c > 0; c /= p {
        f = append(f, c%p)
    }
    return f
}

func code(f []int, p int) int {
    c := 0
    for i := len(f) - 1; i >= 0; i-- {
        c = c*p + f[i]
    }
    return c
}
```

## 自同构作为相容族

设 $G = \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$。弗罗贝尼乌斯映射 $\operatorname{Fr}(a) = a^p$是 $\overline{\mathbb{F}}_p$ 的一个自同构。它是一一对应的，且通过 @thm:ffld-galois-cyclic 将每个 $\mathbb{F}_{p^n}$ 映射到自身，因此是满射。每个 $\sigma \in G$ 将 $x^{p^n} - x$ 的根映射到根，因此将 $\mathbb{F}_{p^n}$ 映射到自身。由 @thm:ffld-galois-cyclic 知，$\sigma$ 在 $\mathbb{F}_{p^n}$ 上的限制在恰好一个 $a \in \mathbb{Z}/n$ 处是 $\operatorname{Fr}^{a}$。称其为 $a_n(\sigma)$。

::: definition def:igal-zhat (有限整数)
相容族是序列$(a_n)_{n \geq 1}$，其中每一项有$a_n \in \mathbb{Z}/n$，并且当$m \mid n$时，有$a_n \equiv a_m \pmod m$。**有限整数**$\widehat{\mathbb{Z}}$就是这样的相容族，按每一层分别定义加法和乘法。
:::

::: lean def:igal-zhat
:::

整数$k$给出族$(k \bmod n)_n$，不同的整数给出不同的族，所以$\mathbb{Z} \subseteq \widehat{\mathbb{Z}}$。@sec:igal-limits表明$\widehat{\mathbb{Z}}$的元素多得多。

::: theorem thm:igal-galois-fp (有限域的代数闭包的伽罗瓦群) {lean="none: Mathlib has no isomorphism from the Galois group of the algebraic closure of a finite field to the profinite integers"}
映射$\sigma \mapsto (a_n(\sigma))_{n \geq 1}$是群的同构
$$ \operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \widehat{\mathbb{Z}} , $$
在右边进行加法。它将$\operatorname{Fr}^k$映射到整数$k$的家族。
:::

::: proof
相容：设$m \mid n$，则$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$。在$\mathbb{F}_{p^m}$上，映射$\operatorname{Fr}^m$是恒等映射，所以$\operatorname{Fr}^{a_n}$限制为$\operatorname{Fr}^{a_n \bmod m}$。于是$a_m = a_n \bmod m$。

同态：在$\mathbb{F}_{p^n}$上，$\sigma\tau$是$\operatorname{Fr}^{a_n(\sigma)}\operatorname{Fr}^{a_n(\tau)} = \operatorname{Fr}^{a_n(\sigma) + a_n(\tau)}$。单射：如果每一个$a_n(\sigma)$都是0，则$\sigma$固定每一个$\mathbb{F}_{p^n}$，且这些覆盖$\overline{\mathbb{F}}_p$。

满射：设$(a_n)$是相容族。对$x \in \mathbb{F}_{p^n}$，令$\sigma(x) = \operatorname{Fr}^{a_n}(x)$。如果另外还有$x \in \mathbb{F}_{p^{n'}}$，那么两个值都等于$\operatorname{Fr}^{a_{nn'}}(x)$，因为$a_{nn'} \equiv a_n \pmod n$并且$\operatorname{Fr}^n$固定$\mathbb{F}_{p^n}$。所以$\sigma$是良定义的。任意两个元素都属于同一个$\mathbb{F}_{p^n}$，其中$\sigma$是域自同构。所以$\sigma$是同态，而族$(-a_n)$给出它的逆。

最后 $\operatorname{Fr}^k$ 是 $\operatorname{Fr}^{k \bmod n}$ 在 $\mathbb{F}_{p^n}$ 上。
:::

所以$\operatorname{Aut}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$，其中弗罗贝尼乌斯对应于族$(1, 1, 1, \dots)$。在第五章中，$\mathbb{F}_{p^n}$的每个自同构都是弗罗贝尼乌斯的幂。在整个塔上，这一点不成立。

```go file=examples/A5/profinite/profinite.go region=compat
// A Family gives one residue a(n) in 0..n-1 for each level n >= 1.
type Family func(n int) int

// Compatible reports whether a(n) = a(m) mod m for all m | n <= N, the
// condition for the levels 1..N of a family to come from the inverse limit.
func Compatible(a Family, N int) bool {
    for n := 1; n <= N; n++ {
        for m := 1; m <= n; m++ {
            if n%m == 0 && Mod(a(n), m) != a(m) {
                return false
            }
        }
    }
    return true
}

// Power returns the family of the integer k, the residues k mod n. It is the
// family of the k-th power of the Frobenius in the Galois group of the
// algebraic closure of F_p.
func Power(k int) Family {
    return func(n int) int { return Mod(k, n) }
}

// TwoPart splits n = 2^e m with m odd, and returns 2^e and m.
func TwoPart(n int) (int, int) {
    t := 1
    for n%2 == 0 {
        n /= 2
        t *= 2
    }
    return t, n
}

// CRT returns the x in 0..m1*m2-1 with x = r1 mod m1 and x = r2 mod m2,
// for coprime m1 and m2.
func CRT(r1, m1, r2, m2 int) int {
    for x := Mod(r1, m1); x < m1*m2; x += m1 {
        if Mod(x, m2) == Mod(r2, m2) {
            return x
        }
    }
    panic("profinite: moduli not coprime")
}

// Odd is the family e with e(n) = 0 modulo the 2-part of n and e(n) = 1
// modulo the odd part. It is compatible, and it is not the family of any
// integer k: k would be divisible by every power of 2 and also 1 mod 3.
func Odd(n int) int {
    t, m := TwoPart(n)
    return CRT(0, t, 1, m)
}
```

::: example ex:igal-not-power (一个不是弗罗贝尼乌斯幂的自同构)
写$n = 2^j m$，其中$m$是奇数。由中国剩余定理（@cor:rcrt-f1），存在一个$e_n \in \mathbb{Z}/n$满足
$$ e_n \equiv 0 \pmod{2^j}, \qquad e_n \equiv 1 \pmod m . $$
对于$n = 1, \dots, 12$的值是$0, 0, 1, 0, 1, 4, 1, 0, 1, 6, 1, 4$。例如$e_{12} = 4$，因为$4 \equiv 0 \pmod 4$和$4 \equiv 1 \pmod 3$。

这个族是相容的。如果$m' \mid n$，那么$m'$的2-部分整除$2^j$，它的奇数部分整除$m$，所以$e_n$约化为$e_{m'}$。例如，$e_{12} = 4$约化为$e_6 = 4$、$e_4 = 0$和$e_3 = 1$。

它不是任何一个整数$k$给出的族。这样的$k$对每个$j$都被$2^j$整除，所以$k = 0$，同时$k \equiv 1 \pmod 3$。设$\sigma_e$是族为$e$的自同构（@thm:igal-galois-fp）。它在每个$\mathbb{F}_{p^{2^j}}$上都是恒等映射，而在每个$\mathbb{F}_{p^m}$上，当$m$为奇数时它是$\operatorname{Fr}$。
:::

在有限多个水平上，$\sigma_e$与弗罗贝尼乌斯的某次幂一致。该幂次$k$必须在每个选定的水平$n$上满足$k \equiv e_n \pmod n$，中国剩余定理可找到这样的幂次。在第4级和第3级上，最小的$k$是4。在第4、3和5级上，它是16；在第16、9、5和7级上，它是4096。在从1到15的所有级别上同时成立时，它是135136，且模其最小公倍数360360唯一。每次新增的2的幂次都会使$k$增大，因此不存在单一的$k$能适用于所有级别（@fig:igal-match）。

::: figure fig:igal-match {fig=a5-igal-match width=0.95}
$k$在0到80之间的整数中，在某一层上与@ex:igal-not-power的族$e$一致的，是$k \equiv 0 \pmod 4$、$k \equiv 1 \pmod 3$和$k \equiv 1 \pmod 5$。在$\mathbb{F}_{p^4}$、$\mathbb{F}_{p^3}$和$\mathbb{F}_{p^5}$上同时与$\sigma_e$一致的幂$\operatorname{Fr}^k$是满足$k = 16$和$k = 16 + 60 = 76$的幂，依此类推。
:::

```go file=examples/A5/profinite/profinite.go region=match
// Match returns the least k >= 0 with k = a(n) mod n for each n in levels,
// and the lcm L of the levels: the integers that agree with a on the levels
// are the k + jL. A power of the Frobenius agrees with a on any finite set
// of levels, and this is why the powers are dense.
func Match(a Family, levels []int) (int, int) {
    k, L := 0, 1
    for _, n := range levels {
        g := Gcd(L, n)
        l := L / g * n
        x := k
        for Mod(x, n) != a(n) {
            x += L
            if x >= l {
                panic("profinite: levels not compatible")
            }
        }
        k, L = x, l
    }
    return k, L
}
```

::: check chk:igal-closure-fp
1. $\mathbb{F}_{p^4}$、$\mathbb{F}_{p^6}$和$\mathbb{F}_{p^{9}}$中哪些位于$\mathbb{F}_{p^{12}}$内部？$\overline{\mathbb{F}}_p$的哪个子域同时包含$\mathbb{F}_{p^4}$和$\mathbb{F}_{p^6}$，且是最小的？
2. 求@ex:igal-not-power的族$e$对应的$e_{20}$和$e_{24}$，并验证两者都约化为$e_4$。
3. $\operatorname{Fr}^{-1}$对应的族是什么？给出它在$n = 1, \dots, 6$时的各项。
:::
