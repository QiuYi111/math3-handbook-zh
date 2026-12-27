---
title: 在多个位处计算
---

## 接近给定数字的数

@thm:labs-weak-approximation的证明是一个算法，但会得出很长的分数。对$\mathbb{Q}$，@ex:labs-2657的方法更好。给定不同的素数$p_i$、有理数$a_i$、整数$k_i \geq 1$、一个有理数$a$和$\varepsilon > 0$，我们要找$x \in \mathbb{Q}$满足
$$ \lvert x - a_i \rvert_{p_i} \leq p_i^{-k_i} \quad \text{for all } i , \qquad \lvert x - a \rvert_\infty \leq \varepsilon . $$ {#eq:labs-task}

1. *先通分。* 设 $d$ 是各 $a_i$ 的分母中 $p_i$ 的幂的乘积（即分母的最小公倍数）。则 $da_i$ 在每个 $p_i$ 处都是整的。我们找 $y = dx$，满足 $\lvert y - da_i \rvert_{p_i} \leq p_i^{-e_i}$，其中 $e_i = k_i + v_{p_i}(d)$。
2. *解同余式。* 设 $M = \prod_i p_i^{e_i}$。中国剩余定理给出 $n$，它对所有 $i$ 都满足 $n \equiv da_i \pmod{p_i^{e_i}}$。
3. *选一个分母。* 取整数$j \geq \frac{1}{2\varepsilon d}$，令$e = 1 + jM$。若$l \equiv n \pmod M$，则$y = \frac le$在所有素数处都满足条件，因为$e \equiv 1 \pmod M$。
4. *靠近$a$。* 这些分数相邻两个之间的距离是$\frac Me < 2\varepsilon d$。离$da$最近的那个最多相距$\varepsilon d$，而$x = \frac yd$到$a$的距离最多为$\varepsilon$。

::: algorithm alg:labs-approximate ($\mathbb{Q}$上多个位处的近似值)
输入：不同素数$p_i$下的条件$(p_i, a_i, k_i)$（其中$k_i \geq 1$），目标$a$和$\varepsilon > 0$。输出：满足@eq:labs-task的有理数$x$。

```go file=examples/T5/places/places.go region=approximate
// Cond asks for |x - A|_P <= P^-K with a prime P and K >= 1.
type Cond struct {
    P int64
    A *big.Rat
    K int
}

// Approximate returns a rational number x that satisfies all conditions, for
// different primes, and |x - a| <= eps on the real line, for eps > 0.
func Approximate(conds []Cond, a, eps *big.Rat) *big.Rat {
    d := big.NewInt(1) // d times each c.A has no c.P in the denominator
    for _, c := range conds {
        d.Mul(d, pow(c.P, order(c.A.Denom(), c.P)))
    }
    dr := new(big.Rat).SetInt(d)
    n, m := big.NewInt(0), big.NewInt(1) // d*x = n mod m is the congruence so far
    for _, c := range conds {
        q := pow(c.P, c.K+order(d, c.P))
        y := new(big.Rat).Mul(dr, c.A)
        u := new(big.Int).Sub(new(big.Int).Mul(y.Num(), inverse(y.Denom(), q)), n)
        u.Mod(u.Mul(u, inverse(m, q)), q)
        n.Add(n, u.Mul(u, m))
        m.Mul(m, q)
    }
    // the fractions l/e with l = n mod m have the distance m/e <= 2*eps*d
    half := new(big.Rat).Quo(big.NewRat(1, 2), new(big.Rat).Mul(eps, dr))
    e := ceil(half)
    e.Add(e.Mul(e, m), big.NewInt(1)) // e = 1 mod m
    w := new(big.Rat).Mul(new(big.Rat).Mul(a, dr), new(big.Rat).SetInt(e))
    w.Quo(w.Sub(w, new(big.Rat).SetInt(n)), new(big.Rat).SetInt(m))
    l := nearest(w)
    l.Add(l.Mul(l, m), n)
    return new(big.Rat).SetFrac(l, e.Mul(e, d))
}
```
:::

函数`order`返回一个整数中某素数的指数，`inverse`求模$q$的逆元，`nearest`返回最接近的整数。

::: example ex:labs-approximate (更小的分母)
对于@eq:labs-three-wishes中的条件，我们有$d = 1$、$M = 72$、$n = 65$和$\varepsilon = \frac{1}{100}$。所以$j = 50$和$e = 1 + 50 \cdot 72 = 3601$。我们需要在$1800.5$附近的$l \equiv 65 \pmod{72}$，并且$l = 65 + 24 \cdot 72 = 1793$。答案是$\frac{1793}{3601} = 0.4979\dots$，它的分母比@ex:labs-2657中的$5329$小。
:::

分母大约是$\frac{M}{2\varepsilon}$。所以每多一位精确度，答案就要多一位数字。

## 函数的阶

对$\frac gh \in \mathbb{F}_p(t)$，把 $g$ 和 $h$ 尽可能多地除以所有次数为 $1$ 的首一多项式，再除以次数为 $2$ 的，依此类推。能整除剩余部分的多项式$q$是不可约的，因为次数更小的因子都已被除掉。当$2d$大于剩余部分的次数时，剩余部分要么是常数，要么不可约。

::: algorithm alg:labs-orders (有理函数的阶)
输入：$\mathbb{F}_p$上的非零多项式$g, h$。输出：$\frac gh$的阶不同于$0$的位，以及它们的度数和阶。我们用下面的程序把$g$和$h$分解因式。在$P$处的阶等于$g$中的指数减去$h$中的指数，在$\infty$处的阶是$\deg h - \deg g$。

```go file=examples/T5/places/places.go region=orders
// Place is a place of F_p(t) with the order of a function there. The place at
// infinity has P = nil and the degree 1.
type Place struct {
    P        Poly
    Deg, Ord int
}

// Factor returns the monic irreducible factors of g != 0 with their exponents.
func Factor(g Poly, p int) []Place {
    var places []Place
    for d := 1; 2*d < len(g); d++ { // while 2d <= deg g
        for k := 0; ; k++ {
            q := monic(d, k, p)
            if q == nil {
                break
            }
            n := 0
            for quo, r := divmod(g, q, p); len(r) == 0; quo, r = divmod(g, q, p) {
                g, n = quo, n+1
            }
            if n > 0 {
                places = append(places, Place{q, d, n})
            }
        }
    }
    if len(g) > 1 { // no factor of degree <= deg(g)/2 is left
        c := inverseMod(g[len(g)-1], p)
        places = append(places, Place{Mul(g, Poly{c}, p), len(g) - 1, 1})
    }
    return places
}
```
:::

函数`monic`列出次数为$d$的首一多项式，`divmod`做带余除法。次数为$n$时，时间按$p^{n/2}$增长，所以这方法只适合小例子。测试检查了$\mathbb{F}_2$、$\mathbb{F}_3$、$\mathbb{F}_5$和$\mathbb{F}_7$上随机取的$200$个函数是否满足乘积公式。

::: check chk:labs-computing
1. 第三步为何在$e$仅与$M$互素，而与$1$模$M$不互素时失败？
2. 使用$\lvert x - 1 \rvert_3 \leq \frac13$和$\lvert x - 10 \rvert_\infty \leq \frac12$的四步法。
3. 为何@alg:labs-orders不检验多项式$q$是否不可约？
:::
