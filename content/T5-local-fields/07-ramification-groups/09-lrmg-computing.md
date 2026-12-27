---
title: 从多项式读出断点
---

分歧群的定义涉及自同构。实际中，域由多项式给出，而自同构未知。对完全分歧扩张，牛顿多边形仍能显示所有断点。

设$L/K$是完全分歧扩张，次数为$n$，并设$g(x) = \sum_i a_ix^i$是素元$\Pi$的极小多项式。它是艾森斯坦多项式。我们考虑
$$ h(x) = \frac{g(\Pi x + \Pi)}{\Pi^n} = \sum_{j = 1}^n c_jx^j . $$ {#eq:lrmg-shifted}
它的根是数$\frac{\Pi'}\Pi - 1$，其中$\Pi'$取遍$\Pi$的共轭。所以$0$是一个根；若$L/K$可分，则它是单根。点$(j, v_L(c_j))$ 的牛顿多边形（$1 \leq j \leq n$）是$g(x)$的*分歧多边形*。

::: proposition prop:lrmg-ramification-polygon (分歧多边形) {lean="none: the statement uses the ramification polygon, which this library has not stated yet"}
设$L/K$是完全分歧且可分的扩张，次数为$n$。

1. 对于$1 \leq j \leq n$
$$ v_L(c_j) = \min_{j \leq i \leq n} \Bigl( n\,v_K\bigl( \tbinom ij a_i \bigr) + i - n \Bigr) . $$ {#eq:lrmg-polygon-points}
2. 若$L/K$是伽罗瓦扩张，群为$G$，则多边形的所有斜率都是整数$\leq 0$。对$m \geq 0$，斜率为$-m$的边长为$\lvert G_m \rvert - \lvert G_{m + 1} \rvert$。若不存在这样的边，则$G_m = G_{m + 1}$。
:::

::: proof
*第1部分。* 我们展开$a_i(\Pi x + \Pi)^i = a_i\Pi^i(x + 1)^i$，得到
$$ c_j = \sum_{i = j}^n \binom ij a_i\Pi^{i - n} . $$
数$\binom ij a_i$在$K$中，所以其赋值$v_L$是$n$或$\infty$的倍数。因此非$0$的项具有模$n$互不相同的赋值。其中最小的是和的赋值。

*第2部分。* $h(x)$的非零根是$n - 1$个数$\frac{\sigma(\Pi)}\Pi - 1$，其中$\sigma \neq 1$。由@eq:lrmg-i-uniformizer，这样的数的赋值为$i_G(\sigma) - 1$。由@thm:lext-newton-polygon，$\frac{h(x)}x$的多边形中斜率为$-m$的边长等于赋值为$m$的根的个数。$h(x)$的多边形与它相同，只是向右平移了$1$。而$i_G(\sigma) - 1 = m$表示$\sigma \in G_m$且$\sigma \notin G_{m + 1}$。
:::

所以不需要在$L$中做算术：系数与二项式系数的赋值已经足够。

::: example ex:lrmg-polygon-eight ($\mathbb{Q}_2(\zeta_8)$的多边形)
$\zeta - 1$的极小多项式是$(x + 1)^4 + 1 = x^4 + 4x^3 + 6x^2 + 4x + 2$。这里$n = 4$和$v_L(2) = 4$。对$j = 2$，这些项是$a_2 = 6$与$4 + 2 - 4 = 2$、$3a_3 = 12$与$8 + 3 - 4 = 7$以及$6a_4 = 6$与$4$。所以$v_L(c_2) = 2$。同样地，四个点是
$$ (1, 5), \quad (2, 2), \quad (3, 7), \quad (4, 0) . $$
多边形有一条边长为$1$、斜率为$-3$的边，以及一条边长为$2$、斜率为$-1$的边。所以$\lvert G_4 \rvert = 1$、$\lvert G_3 \rvert = \lvert G_2 \rvert = 2$和$\lvert G_1 \rvert = \lvert G_0 \rvert = 4$。
:::

若$L/K$不是伽罗瓦扩张，多边形仍有意义，但其斜率可以是分数。

::: example ex:lrmg-polygon-cubic ($\mathbb{Q}_3$上的两个三次域)
对$g(x) = x^3 - 3$，只有$a_3$和$a_0$不为$0$。所以$c_1 = c_2 = 3$和$c_3 = 1$，点为$(1, 3)$、$(2, 3)$、$(3, 0)$。@fig:lrmg-polygon中的多边形只有一条边，斜率为$-\frac32$。这两个根在$L = \mathbb{Q}_3(\sqrt[3]3)$的正规化中的赋值为$\frac32$。伽罗瓦闭包$M$满足$e(M/L) = 2$。所以它们的赋值为$v_M = 3$，这是@ex:lrmg-s3的断点$3$。

对$g(x) = (x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$，点是$(1, 1)$、$(2, 2)$和$(3, 0)$。斜率为$-\frac12$。在$M$中，这给出赋值$1$，与@ex:lrmg-s3中一样。
:::

::: figure fig:lrmg-polygon {fig=t5-lrmg-polygon width=0.8}
$x^3 - 3$在$\mathbb{Q}_3$上的分歧多边形。点为$(1, 3)$、$(2, 3)$和$(3, 0)$。唯一的边长为$2$，斜率为$-\frac32$。所以$x^3 - 3$不构成$\mathbb{Q}_3$的伽罗瓦扩张。
:::

::: algorithm alg:lrmg-breaks (分歧群的阶)
输入：一个艾森斯坦多项式$g(x) = \sum_i a_ix^i$，次数为$n$，其根生成伽罗瓦扩张$L/K$。输出：$G_0, G_1, \dots$的阶，直到首次出现$1$。

1. 对$j = 1, \dots, n$，由@eq:lrmg-polygon-points计算$v_L(c_j)$。
2. 由@alg:lext-newton-polygon求点$(j, v_L(c_j))$的下凸包的边。
3. 如果斜率不是整数，停止：该扩张不是伽罗瓦扩张。
4. 对$m = 0, 1, 2, \dots$，令$\lvert G_m \rvert$等于$1$加上所有斜率$\leq -m$的边的长度之和。首次遇到$1$时停止。
:::

第3步的检验能发现输入中的一些错误，但并非全部。域$\mathbb{Q}_2(\sqrt[4]2)$在$\mathbb{Q}_2$上不是伽罗瓦扩张，但$x^4 - 2$的点为$(1, 8)$、$(2, 4)$、$(3, 8)$、$(4, 0)$，斜率$-4$和$-2$都是整数。

若$L/K$不是完全分歧扩张，我们使用域$L_0$上的艾森斯坦多项式。当$m \geq 0$时，群$G_m$不变。

```go file=examples/T5/ramify/ramify.go region=polygon
// Side is a side of the ramification polygon. Its slope is -Num/Den, and Len
// roots of the polynomial g(Pi x + Pi) have the valuation Num/Den.
type Side struct{ Num, Den, Len int }

// Points returns the valuations v_L(c_j) for j = 1, ..., n, where c_j is the
// coefficient of x^j in g(Pi x + Pi)/Pi^n. The polynomial g has the
// coefficients a[0], ..., a[n], and it is an Eisenstein polynomial for p.
func Points(p int64, a []*big.Int) []int {
    n := len(a) - 1
    c := make([]int, n+1)
    for j := 1; j <= n; j++ {
        c[j] = inf
        for i := j; i <= n; i++ {
            b := new(big.Int).Binomial(int64(i), int64(j))
            if v := val(b.Mul(b, a[i]), p); v < inf {
                c[j] = min(c[j], n*v+i-n)
            }
        }
    }
    return c[1:]
}

// Polygon returns the sides of the lower convex hull, from left to right.
func Polygon(c []int) []Side {
    var out []Side
    for j := 0; j+1 < len(c); {
        k := j + 1
        for i := k + 1; i < len(c); i++ { // the smallest slope, and the longest side
            if (c[i]-c[j])*(k-j) <= (c[k]-c[j])*(i-j) {
                k = i
            }
        }
        out = append(out, Side{c[j] - c[k], k - j, k - j})
        j = k
    }
    return out
}
```

```go file=examples/T5/ramify/ramify.go region=orders
// Orders returns the orders of G_0, G_1, ..., up to the first group of order 1.
// It fails if a slope is not a whole number: then the field is not Galois.
func Orders(p int64, a []*big.Int) ([]int, error) {
    g := []int{len(a) - 1}
    sides := Polygon(Points(p, a))
    for m := 1; g[m-1] > 1; m++ {
        order := 1
        for _, s := range sides {
            if s.Num%s.Den != 0 {
                return nil, fmt.Errorf("ramify: slope -%d/%d, not a Galois extension", s.Num, s.Den)
            }
            if s.Num >= m*s.Den {
                order += s.Len
            }
        }
        g = append(g, order)
    }
    return g, nil
}
```

第二个算法从群的阶计算赫布兰德函数。我们使用精确分数。

::: algorithm alg:lrmg-herbrand (赫布兰德函数)
输入：$G_0, \dots, G_s$的阶$g_0 \geq g_1 \geq \dots \geq g_s = 1$，以及分数$u \geq 0$。输出：$\varphi_{L/K}(u)$，或对给定$v \geq 0$时的$\psi_{L/K}(v)$。

1. 对$\varphi_{L/K}(u)$，从$m - 1$到$m$依次经过区间，其中$m = 1, 2, \dots$，直到达到$u$。长度为$\lambda$的一段增加$\lambda\frac{g_m}{g_0}$。最后一群之后的斜率为$\frac1{g_0}$。
2. 对$\psi_{L/K}(v)$，同样依次经过这些区间。只要$v$的剩余值仍大于$\frac{g_m}{g_0}$且$g_m > 1$，就减去它，并把$1$加到结果上。最后加上剩余值乘以$\frac{g_0}{g_m}$。
:::

```go file=examples/T5/ramify/ramify.go region=herbrand
// Phi returns Herbrand's function at u. The orders of G_0, G_1, ... are g, and
// the last one is 1.
func Phi(g []int, u *big.Rat) *big.Rat {
    if u.Sign() <= 0 {
        return new(big.Rat).Set(u)
    }
    sum, rest := new(big.Rat), new(big.Rat).Set(u)
    one := big.NewRat(1, 1)
    for m := 1; rest.Sign() > 0; m++ {
        step, slope := rest, big.NewRat(1, int64(g[0]))
        if m < len(g)-1 {
            slope = big.NewRat(int64(g[m]), int64(g[0]))
            if rest.Cmp(one) > 0 {
                step = one
            }
        }
        sum.Add(sum, new(big.Rat).Mul(step, slope))
        rest = new(big.Rat).Sub(rest, step)
    }
    return sum
}

// Psi returns the inverse of Phi at v.
func Psi(g []int, v *big.Rat) *big.Rat {
    if v.Sign() <= 0 {
        return new(big.Rat).Set(v)
    }
    u, rest := new(big.Rat), new(big.Rat).Set(v)
    for m := 1; ; m++ {
        order := 1
        if m < len(g) {
            order = g[m]
        }
        slope := big.NewRat(int64(order), int64(g[0]))
        if order == 1 || rest.Cmp(slope) <= 0 {
            return u.Add(u, new(big.Rat).Quo(rest, slope))
        }
        rest.Sub(rest, slope)
        u.Add(u, big.NewRat(1, 1))
    }
}
```

这些测试将$\mathbb{Q}_p(\zeta_{p^n})$与@prop:lrmg-cyclotomic的顺序进行比较，对所有$p^n \leq 128$与$p \leq 11$的情况都如此。对于最高次项$p^n = 121$，该多项式具有次数$110$。它们还检查了塔结构的公式，并通过搜索$x$和$y$模$2^{10}$来找出$\mathbb{Q}_2$的七个二次扩张的范群。

::: check chk:lrmg-computing
1. 计算$x^2 - 2x - 2$相对于$\mathbb{Q}_2$的分岔多边形。它是哪个域？
2. 证明$c_n = 1$，并证明$v_L(c_1) = v_L(g'(\Pi)) - (n - 1)$。
3. 哪些顺序属于$g_0, g_1, \dots$、$\varphi(1) = 1$、$\varphi(3) = \frac32$，以及在$3$之后的斜率$\frac18$？
:::
