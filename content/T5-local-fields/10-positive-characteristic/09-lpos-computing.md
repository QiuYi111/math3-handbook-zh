---
title: 右边一列的计算
---

精确计算在$\mathbb{F}_q[t]$中比在$\mathbb{Z}$中更容易，因为没有进位且系数不会增长。本节包含两种算法：@sec:lpos-artin-schreier的简化形式和@sec:lpos-zeta的L函数。程序适用于$q = p$。对于$q = p^f$，仅常数的运算发生变化。

## 约化形式

::: algorithm alg:lpos-reduce (右端的约化形式)
输入：具有至多$N$阶极点的$a \in \mathbb{F}_q((t))$。输出：$a$在$K/\wp(K)$中的约化元。

1. 省略所有含$t$正幂次的项。
2. 对于$i = N, N - 1, \dots, 1$：若$p \mid i$，则将$c$与$c^p = a_{-i}$相加，加到$t^{-i/p}$的系数上，并设$a_{-i} = 0$。对于$q = p^f$，我们有$c = a_{-i}^{p^{f - 1}}$。
3. 把常数$a_0$替换为$\operatorname{Tr}(a_0)c_0$。
:::

这个算法是@thm:lpos-artin-schreier的证明。循环从大到小进行$i$，因此一个从$i$移动到$\frac ip$的项会被再次考察。对于$q = p$，我们有$c = a_{-i}$和$\operatorname{Tr}(a_0) = a_0$。

```go file=examples/T5/funcfield/funcfield.go region=reduce
// Reduce returns the reduced element in the class of a modulo z^p - z over
// F_p((t)). The entry i of a and of the result is the coefficient of t^(-i).
// The terms with positive powers of t do not change the class.
func Reduce(p int, a []int) []int {
    r := append([]int{0}, a...)[1:]
    for i := len(r) - 1; i > 0; i-- {
        if i%p == 0 {
            r[i/p] = (r[i/p] + r[i]) % p
            r[i] = 0
        }
    }
    return trim(r)
}

// Break returns the break m of y^p - y = a and the exponent of the different.
// It returns -1, 0 for an unramified extension of degree p, and ok = false if
// the equation has its roots in F_p((t)).
func Break(p int, a []int) (m, d int, ok bool) {
    r := Reduce(p, a)
    switch len(r) {
    case 0:
        return 0, 0, false
    case 1:
        return -1, 0, true
    }
    m = len(r) - 1
    return m, (p - 1) * (m + 1), true
}
```

分歧跳$-1$对应无分歧扩张，因为群$G_{-1} = G$的第一个分歧跳是$-1$。如果约化形式是$0$，方程的根都在$K$中，没有扩张。

## 符号与 L 函数

@cor:lpos-jacobi给出了一个永不分解多项式的$\left(\frac ab\right)$算法。它是带符号的最大公因数算法。

::: example ex:lpos-symbol-steps (单个符号的步骤)
设 $q = 5$、$a = t^3 + 2$ 和 $b = t^4 + t + 1$。现在 $\frac{q - 1}2 = 2$ 是偶数，所以互反律不产生符号变化。只有下项为奇数次时，其首项系数才有影响。

1. $a$的次数小于$b$，且$a$是首一多项式。因此$\left(\frac ab\right) = \left(\frac ba\right)$。我们有$t^4 = t \cdot t^3 \equiv -2t$模$a$。所以$b \equiv -t + 1 = -(t - 1)$。
2. 下项$a$的次数$3$是奇数，且$\chi(-1) = 1$。因此$\left(\frac ba\right) = \left(\frac{t - 1}{t^3 + 2}\right) = \left(\frac{t^3 + 2}{t - 1}\right)$。
3. 在$t = 1$处，$t^3 + 2$的值为$3$，且$\chi(3) = -1$。

所以 $\left(\frac ab\right) = -1$。我们没有问 $b$ 是否不可约。如果不可约，那么 $a$ 不是模 $b$ 的平方。如果可约，结论仍然成立，因为对$b$的某个素因子，该符号为$-1$。
:::

::: algorithm alg:lpos-l-function (通过计数计算L函数)
输入：一个奇数$q$，和一个次数为$n \geq 1$的无平方因子多项式$g \in \mathbb{F}_q[t]$。输出：$L(u, g)$的系数$a_0, \dots, a_{n - 1}$。

1. 对于$m = 0, \dots, n - 1$，遍历$q^m$个首一多项式$a$，次数为$m$。
2. 计算$\left(\frac ga\right)$：用下项除上项，用@eq:lpos-constant提出首项系数，用@cor:lpos-jacobi交换两项，重复直到下项为$1$。如果余数为$0$，则符号为$0$。
3. $a_m$是这些符号的和。
:::

```go file=examples/T5/funcfield/funcfield.go region=symbol
// Chi returns 1, -1 or 0 if c is a nonzero square, no square, or 0 in F_p.
func Chi(p, c int) int {
    if c = power(p, c, (p-1)/2); c == p-1 {
        return -1
    }
    return c
}

// Symbol returns the quadratic symbol (a/b) for a monic polynomial b.
func Symbol(p int, a, b Poly) int {
    s := 1
    for b.Deg() > 0 {
        a = Rem(p, a, b)
        if len(a) == 0 {
            return 0
        }
        c := a[len(a)-1]
        if b.Deg()%2 == 1 {
            s *= Chi(p, c)
        }
        if (p-1)/2%2 == 1 && a.Deg()%2 == 1 && b.Deg()%2 == 1 {
            s = -s
        }
        a, b = b, Mul(p, a, Poly{inverse(p, c)})
    }
    return s
}
```

```go file=examples/T5/funcfield/funcfield.go region=lfunction
// LFunction returns the coefficients of L(u, g) for a squarefree polynomial g
// of degree n >= 1 over F_p with odd p.
func LFunction(p int, g Poly) []int {
    l := make([]int, max(1, g.Deg()))
    for m := range l {
        Monic(p, m, func(a Poly) { l[m] += Symbol(p, g, a) })
    }
    return l
}

// Monic calls f for each monic polynomial of degree m. The argument is valid
// only during the call.
func Monic(p, m int, f func(Poly)) {
    a := make(Poly, m+1)
    a[m] = 1
    for {
        f(a)
        i := 0
        for i < m && a[i] == p-1 {
            a[i] = 0
            i++
        }
        if i == m {
            return
        }
        a[i]++
    }
}
```

由@prop:lpos-zeta，从$n$起的系数都是$0$，所以和是有限且精确的。步数约为$q^{n - 1}$。对大域上的曲线$y^2 = g(x)$，这太慢了。有快得多的方法，T4会再讲。

::: example ex:lpos-all-cubics (所有三次多项式)
在$\mathbb{F}_3$上，次数为$3$的首一无平方因子多项式有$27 - 9 = 18$个；在$\mathbb{F}_5$上有$125 - 25 = 100$个。总有$a_2 = q$。表格给出每个$a_1$出现的次数。

| $a_1$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 在$\mathbb{F}_3$上 | $0$ | $1$ | $3$ | $3$ | $4$ | $3$ | $3$ | $1$ | $0$ |
| 在$\mathbb{F}_5$上 | $5$ | $10$ | $15$ | $10$ | $20$ | $10$ | $15$ | $10$ | $5$ |

表格是对称的。如果$c$不是平方，且$g$是次数为$3$的首一多项式，那么$g^*(x) = c^3g(\frac xc)$也是首一的，且$\chi(g^*(x)) = -\chi(g(\frac xc))$。因此$a_1$改变符号。

一个二次多项式$1 + a_1u + qu^2$的两个零点都在半径为$q^{-1/2}$的圆上，当且仅当$a_1^2 \leq 4q$。这意味着$\lvert a_1 \rvert \leq 3$对$q = 3$成立，且$\lvert a_1 \rvert \leq 4$对$q = 5$成立。表格同时达到这两个边界，且永远不会超过它们。
:::

## 卡尔利茨多项式

这个程序包还有一个计算$C_a(x)$的函数。多项式$\sum g_ix^{q^i}$是$t$中多项式$g_i$的列表。做复合时，我们只需要规则$(gx^{q^j})^{q^i} = g^{q^i}x^{q^{i + j}}$。

```go file=examples/T5/funcfield/funcfield.go region=carlitz
// Carlitz returns the coefficients of C_a(x) over F_p[t]. The entry i belongs
// to x^(p^i).
func Carlitz(p int, a Poly) []Poly {
    sum := make([]Poly, len(a))
    pow := []Poly{{1}} // C_1(x) = x
    for i, c := range a {
        for j, g := range pow {
            sum[j] = Add(p, sum[j], Mul(p, Poly{c}, g))
        }
        if i < a.Deg() {
            pow = Compose(p, []Poly{{0, 1}, {1}}, pow)
        }
    }
    return sum
}

// Compose returns f(g(x)) for two polynomials in x, x^p, x^(p^2), ...
func Compose(p int, f, g []Poly) []Poly {
    r := make([]Poly, len(f)+len(g)-1)
    for i, a := range f {
        for j, b := range g {
            for range i {
                b = Frobenius(p, b)
            }
            r[i+j] = Add(p, r[i+j], Mul(p, a, b))
        }
    }
    return r
}

// Frobenius returns a^p.
func Frobenius(p int, a Poly) Poly {
    if len(a) == 0 {
        return nil
    }
    r := make(Poly, p*a.Deg()+1)
    for i, c := range a {
        r[p*i] = c
    }
    return r
}
```

这些测试检验了所有次数不超过$3$的monic不可约多项式对在$\mathbb{F}_3$和$\mathbb{F}_5$上的互反律，并使用欧拉准则中的符号。它们检验了所有次数不超过$2$的monic$a$和$b$在$\mathbb{F}_2$和$\mathbb{F}_3$上的$C_{ab}(x) = C_a(C_b(x))$，以及@lem:lpos-carlitz的第3部分直到次数$4$。另有一个测试遍历模$16$的所有剩余类，采用Terjanian的形式$h$。

::: check chk:lpos-computing
1. 用@alg:lpos-reduce计算$\mathbb{F}_2$上的$t^{-8} + t^{-6} + t^{-5} + t^{-4}$，得到什么？求出分歧跳和不同指数的值。
2. 在$\mathbb{F}_3$上计算$\left(\frac{t^2 + t + 2}{t^3 + 2t + 1}\right)$，按@alg:lpos-l-function的步骤进行。
3. 利用表格，求$\mathbb{F}_5^2$中形如$y^2 = g(x)$的方程在$g$为首一、无平方因子、次数为$3$时，解的个数的最大值和最小值。
:::
