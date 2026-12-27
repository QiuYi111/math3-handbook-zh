---
title: 用计算机进行因式分解
---

@thm:lhen-factorization的证明每一步只确定一位数字。如果计算机同时提升关系$ag + bh = 1$，它就能在每一步使数字位数加倍。

::: algorithm alg:lhen-lift (以加倍的精度提升因式分解)
输入：首一整系数多项式$f \in \mathbb{Z}[x]$，素数$p$，在模$p$下互素的多项式$g, h$，其中$g$首一，以及$f \equiv gh \pmod p$、$\deg h \leq \deg f - \deg g$和$n \geq 1$。输出：@thm:lhen-factorization模$p^n$的提升$g, h$。

1. 用欧几里得算法求$a, b$，使$ag + bh \equiv 1 \pmod p$。令$c = p$。
2. 如果$p^n$整除$c$，转到第4步。否则模$c^2$计算：令$r = f - gh$，用$\deg u < \deg g$除$br = sg + u$。把$g$换成$g + u$，把$h$换成$h + ar + sh$。
3. 用新的$g, h$，令$\varepsilon = ag + bh - 1$，并用$b\varepsilon = sg + u$作除法。把$b$换成$b - u$，把$a$换成$a - a\varepsilon - sh$。把$c$换成$c^2$，转到第2步。
4. 返回$g, h$模$p^n$。

```go file=examples/T5/hensel/hensel.go region=lift
// Lift takes f = g h modulo the prime p with g monic and g, h coprime, and
// returns the lifted factors modulo p^n.
func Lift(f, g, h Poly, p int64, n int) (Poly, Poly) {
    q := big.NewInt(p)
    _, a, b := GCD(g, h, q) // a g + b h = 1 modulo p
    for e := 1; e < n; e *= 2 {
        q = new(big.Int).Mul(q, q)
        r := f.Add(g.Mul(h), -1)
        s, u := b.Mul(r).DivMod(g, q)
        g, h = g.Add(u, 1).Mod(q), h.Add(a.Mul(r), 1).Add(s.Mul(h), 1).Mod(q)
        d := a.Mul(g).Add(b.Mul(h), 1).Add(New(1), -1)
        s, u = b.Mul(d).DivMod(g, q)
        a, b = a.Add(a.Mul(d), -1).Add(s.Mul(h), -1).Mod(q), b.Add(u, -1).Mod(q)
    }
    q = new(big.Int).Exp(big.NewInt(p), big.NewInt(int64(n)), nil)
    return g.Mod(q), h.Mod(q)
}
```
:::

为什么第2步在模$c^2$下是正确的？多项式$r$能被$c$整除，$u$和$s$也能，因为$g$是首一的。由@eq:lhen-step知，新的乘积为
$$ (g + u)(h + ar + sh) = gh + (ag + bh)r + u(ar + sh) \equiv gh + r = f \pmod{c^2} . $$
在第3步中，新的关系是
$$ (a - a\varepsilon - sh)g + (b - u)h = (1 + \varepsilon) - \varepsilon(ag + bh) = 1 - \varepsilon^2 \equiv 1 \pmod{c^2} . $$ {#eq:lhen-bezout-step}
这里我们用了$sg + u = b\varepsilon$。因此，$n$位数字大约需要$\log_2 n$步。

## 从p进整数到整数

设$f \in \mathbb{Z}[x]$为首一且无重因式。我们要求其在$\mathbb{Z}$上的因式。由高斯引理（@thm:pring-gauss-lemma）可知，这些因式即为在$\mathbb{Q}$上的首一因式。选取一个素数$p$，使得$\bar f \in \mathbb{F}_p[x]$也无重因式，将$\bar f$分解，并进行提升。所有不整除$f$判别式的素数都是合适的。这给出了
$$ f = g_1g_2 \cdots g_r \qquad \text{in } \mathbb{Z}_p[x] , $$ {#eq:lhen-local-factors}
其中每个$g_i$都是不可约的。由$\mathbb{Q}_p[x]$中的唯一分解性，每个在$\mathbb{Z}$上的首一因式都是若干$g_i$的乘积。我们已知$g_i$模$p^n$。知道到这种程度，能确定整数系数吗？

::: lemma lem:lhen-coefficient-bound (因式的系数大小) {lean="none: the proof needs bounds for the roots of a polynomial, which this library has not stated yet"}
设$f(x) = x^d + a_{d - 1}x^{d - 1} + \dots + a_0 \in \mathbb{Z}[x]$，且$M = \max \lvert a_i \rvert$。那么$f$在$\mathbb{Z}$上的每个首一因式，只要次数至少为$1$，它的每个系数的绝对值都小于$(M + 2)^d$。
:::

::: proof
设$z \in \mathbb{C}$是$f$的一个根。那么$\lvert z \rvert < M + 1$。对$\lvert z \rvert \leq 1$和$M \geq 1$此式成立；对$M = 0$，唯一的根是$0$。若$\lvert z \rvert > 1$，则
$$ \lvert z \rvert^d \leq M(1 + \lvert z \rvert + \dots + \lvert z \rvert^{d - 1}) = M\,\frac{\lvert z \rvert^d - 1}{\lvert z \rvert - 1} < \frac{M\lvert z \rvert^d}{\lvert z \rvert - 1} , $$
所以$\lvert z \rvert - 1 < M$。首一因式$\prod_{i = 1}^m(x - z_i)$的系数为$\pm s_j$，其中$s_j$是$z_i$的初等对称函数。我们有$\lvert s_j \rvert \leq \binom mj(M + 1)^j$。这些数对$j$求和得$(M + 2)^m$；当$m \geq 1$时，其中不止一项为正。
:::

若$p^n > 2(M + 2)^d$，则整数系数是其所在类在$-p^n/2$与$p^n/2$之间唯一的代表。因此我们依次尝试提升后因子的乘积：先取一个，再取两个，依此类推。把每个乘积约化到这个范围内，再检验它能否在$\mathbb{Z}$上整除$f$。

::: algorithm alg:lhen-factor ($\mathbb{Z}$的因式)
输入：首一整系数多项式$f \in \mathbb{Z}[x]$，它模$p$的约化没有重因式；以及它在模$p$下的不可约因式在模$q = p^n > 2(M + 2)^d$下的提升。输出：$f$在$\mathbb{Z}$上的不可约因式。

```go file=examples/T5/hensel/hensel.go region=recombine
// Recombine returns the irreducible monic factors over Z of the monic f. The
// list fs holds its factors modulo q, and q is larger than twice each
// coefficient of a factor over Z.
func Recombine(f Poly, fs []Poly, q *big.Int) (out []Poly) {
    for size := 1; 2*size <= len(fs); {
        g, rest := pick(f, fs, size, New(1), nil, q)
        if g == nil {
            size++
            continue
        }
        out, fs = append(out, g), rest
        f, _ = f.DivMod(g, nil)
    }
    return append(out, f)
}

// pick looks for size factors from fs whose product with g divides f over Z.
func pick(f Poly, fs []Poly, size int, g Poly, skipped []Poly, q *big.Int) (Poly, []Poly) {
    if size == 0 {
        g = g.Centered(q)
        if _, r := f.DivMod(g, nil); len(r) > 0 {
            return nil, nil
        }
        return g, append(append([]Poly{}, skipped...), fs...)
    }
    for i := 0; i+size <= len(fs); i++ {
        left := append(append([]Poly{}, skipped...), fs[:i]...)
        if d, rest := pick(f, fs[i+1:], size-1, g.Mul(fs[i]).Mod(q), left, q); d != nil {
            return d, rest
        }
    }
    return nil, nil
}
```
:::

::: example ex:lhen-recombine (模5下的三个因式，在$\mathbb{Z}$上的两个因式)
设 $f(x) = x^6 - x^5 + 2x^4 + x^2 - x + 2$。模 $5$ 时，它等于 $x^2 + 2$、$x^2 + 3$ 和 $x^2 - x + 2$ 的乘积，且这三个因子均不可约。其中 $M = 2$ 与 $2 \cdot 4^6 = 8192$，因此提升至 $5^6 = 15625$，得到
$$ x^2 - 1068 , \qquad x^2 + 1068 , \qquad x^2 - x + 2 . $$
前两个因式不能整除$f$，因为$1068$不整除常数项$2$。第三个可以。对于其余的$x^4 + 1$，另外两个因式已经试过，所以$x^4 + 1$在$\mathbb{Z}$上不可约，并且$f(x) = (x^4 + 1)(x^2 - x + 2)$。数$1068$是$-1$模$5^6$的一个平方根（@fig:lhen-recombine）。
:::

::: figure fig:lhen-recombine {fig=t5-lhen-recombine width=0.95}
$x^6 - x^5 + 2x^4 + x^2 - x + 2$的因式分解。顶部：模$5$的不可约因式。中部：系数最小的模$5^6$提升后的因式。底部：模$\mathbb{Z}$上的不可约因式，每个都是提升后因式的乘积。
:::

需要测试的产品数量可能增长得像 $2^r$。多项式 $x^4 + 1$在 $\mathbb{Z}$上不可约，但在每一个素数模下至少有两个因式（@exr:lhen-quartic-every-prime）。对于每个 $s \geq 2$，都存在次数为 $2^s$的不可约多项式，其在每个素数模下的因式次数至多为 $2$。例如，一个平方根之和的最小多项式，涉及 $s$个不同的素数。这类情况的搜索过程较慢。兰兰、本和小金提出的方法，能在多项式时间内通过求解格中短向量的正确乘积来找到结果 [@lenstralenstralovasz1982]。

::: pitfall pit:lhen-precision (多少位数字才足以证明)
一个在$\mathbb{Z}$上整除$f$的乘积就是因式，不论精度多高。但$f$是否不可约，取决于那个界。若用$5^1$代替$5^6$，对因式$x^2 - 6$的候选就只能是$x^2 - 1$，我们就会漏掉一个真正的因式。
:::

::: check chk:lhen-computing
1. @alg:lhen-lift为得到$n = 1000$需要多少步？其中@thm:lhen-factorization的证明在$c = p$时又需要多少步？
2. 一个次数为$5$、系数在$\mathbb{Z}$中的首一多项式，模$3$可分解为次数分别为$2$和$3$的不可约因式之积，模$7$可分解为次数分别为$1$和$4$的不可约因式之积。两次约化都没有重因式。那么在$\mathbb{Z}$上能推出什么？
3. 求$x^4 + 4$模$5$的因式，再把它们合并成$\mathbb{Z}$上的因式。
:::
