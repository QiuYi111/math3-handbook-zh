---
title: 计算 L-函数
---

## 特征表

::: algorithm alg:anch-character-table (所有模 q 的乘法特征)
**输入：** 一个整数 $q \ge 1$。

1. 对于$q$中的每个奇素数幂$P = p^k$，找出模$P$的原根$g$，并记录每个单位$g^j$的指数。对于$P = 4$，使用$g = 3$，跳过$P = 2$。对于满足$k \ge 3$的$P = 2^k$，存下两个数$i$和$j$以及$n \equiv (-1)^i 5^j$。
2. 设$m$为这些指数的值$m_1, \dots, m_r$的最小公倍数。
3. 对于每个向量$(j_1, \dots, j_r)$与$0 \le j_i < m_i$，以及每个与$q$互素的$n$，存储$h(n) = \sum_i j_i \operatorname{ind}_i(n) \frac{m}{m_i}$模$m$。

**输出：** 一张含$\varphi(q)$个表的表，由$\chi(n) = e(\frac{h(n)}{m})$给出，按@eq:anch-index-form排列。
:::

程序保持整数$h(n)$，所以乘积和导子无需舍入。在列表中，`Axes(q)`为每个指数返回一条记录，表`Ind`模素数幂`P`，而$-1$标记不与$P$互素的$n$。

```go file=examples/T3/characters/characters.go region=all
axes := Axes(q)
m := 1
for _, a := range axes {
    m = m / GCD(m, a.Order) * a.Order
}
roots := make([]complex128, m)
for k := range roots {
    roots[k] = E(k, m)
}
var list []*Character
for i := 0; i < Phi(q); i++ {
    c := &Character{Modulus: q, Exponent: m, Index: make([]int, len(axes)), phase: make([]int, q), roots: roots}
    for r, rest := 0, i; r < len(axes); r++ {
        c.Index[r], rest = rest%axes[r].Order, rest/axes[r].Order
    }
    for n := range c.phase {
        for r, a := range axes {
            if a.Ind[n%a.P] < 0 {
                c.phase[n] = -1
                break
            }
            c.phase[n] = (c.phase[n] + c.Index[r]*a.Ind[n%a.P]*(m/a.Order)) % m
        }
    }
    list = append(list, c)
}
return list
```

对于导子，按递增顺序测试$q$的因数$d$，直到对所有模$d$的单位$n \equiv 1$都有$\chi(n) = 1$（@lem:anch-induced）。

## 值

::: algorithm alg:anch-l-value (带界的 L 函数值)
**输入：** 模$q$的特征$\chi \neq \chi_0$，复数$s$，以及满足$\sigma > -2K - 1$的整数$N \ge 0$和$K \ge 0$。

1. 对每个满足$1 \le a \le q$和$\gcd(a, q) = 1$的$a$，计算@eq:anch-hurwitz-em中$\zeta(s, \frac aq)$的和，并给出其误差的界。用$\frac{x^{1 - s} - 1}{s - 1}$代替$\frac{x^{1 - s}}{s - 1}$。
2. 将这些和以权重$\chi(a)$相加，并将这些界相加。
3. 将第一个结果乘以$q^{-s}$，将第二个结果乘以$q^{-\sigma}$。

**输出：** $L(s, \chi)$ 及除舍入外的误差界。
:::

第一步从每个赫尔维茨ζ函数中减去$\frac{1}{s - 1}$。这不改变结果，因为$\sum_a \chi(a) = 0$。新项在$s = 1$处的极限为$-\log x$。

```go file=examples/T3/characters/lfunc.go region=lvalue
q := c.Modulus
for a := 1; a <= q; a++ {
    if c.Phase(a) >= 0 {
        v, b := Hurwitz(s, float64(a)/float64(q), N, K)
        value += c.At(a) * v
        bound += b
    }
}
p := zeta.Power(float64(q), s)
return p * value, cmplx.Abs(p) * bound
```

对于$L(1, \chi_{-4}) = \frac\pi4 = 0.785398163397\ldots$和$N = K = 5$，程序给出$0.785398163404$，其界为$1.6 \cdot 10^{-11}$。代价约为$\varphi(q) (N + K)$步，且$N$必须略大于$\frac{|t|}{2}$，如第2.9节所述。

## 零点

在临界线上，@eq:anch-xi-reflection表明$\xi(\frac12 + it, \chi) = W(\chi) \, \overline{\xi(\frac12 + it, \chi)}$。选取满足$w^2 = W(\chi)$的$w$。则$w^{-1} \xi(\frac12 + it, \chi)$为实数。除以@eq:anch-xi中$L$之前的因子的绝对值：
$$ Z(t, \chi) = \frac{w^{-1} \, \xi(\frac12 + it, \chi)}{\big| (\frac q\pi)^{(s + a)/2} \, \Gamma(\frac{s + a}{2}) \big|} , \quad s = \tfrac12 + it , \qquad |Z(t, \chi)| = |L(\tfrac12 + it, \chi)| . $$ {#eq:anch-hardy}
这个实函数只确定到相差一个符号，每次符号变化都是$L(s, \chi)$在临界线上的零点。在程序中，`logFactor`是该因子的对数。

```go file=examples/T3/characters/lfunc.go region=hardy
w := cmplx.Sqrt(RootNumber(c))
return func(t float64) float64 {
    s := complex(0.5, t)
    f := cmplx.Exp(complex(0, imag(logFactor(s, c)))) // the factor of ξ(s, χ), without its absolute value
    return real(f * L(s, c) / w)
}
```

| $D$ | $L(1, \chi_D)$ | $L(\frac12, \chi_D)$ | 满足$\gamma > 0$的首批零点$\frac12 + i\gamma$ |
|---|---|---|---|
| $-3$ | $0.604600$ | $0.480868$ | $8.039737$, $11.249206$ |
| $-4$ | $0.785398$ | $0.667691$ | $6.020949$, $10.243770$ |
| $5$ | $0.430409$ | $0.231751$ | $6.648453$, $9.831444$ |
| $-163$ | $0.246069$ | $0.068532$ | $0.202901$, $2.368534$, $4.055069$ |

对于$D = -163$，第一个零点接近$0$（@fig:anch-real-line），搜索可能漏掉它。从$t = -\frac14$起以步长$\frac12$搜索时，零点$\pm 0.202901$落在同一步内，$Z$在两端同号。所以从$t = 0$开始。

::: figure fig:anch-real-line {fig=t3-anch-real-line width=0.85}
$L(\sigma, \chi_D)$对$0 \le \sigma \le 2$和$D = -4$（实线）、$-3$（虚线）、$5$（点线）和$-163$（点划线）。点表示$\sigma = 1$处的值。没有曲线在$\sigma > 0$时达到$0$，但最后一条从$\frac12$到$1$一直低于$0.25$。
:::

由@thm:argp-argument-principle，$\xi(s, \chi)$在矩形内的零点数等于$\xi(s, \chi)$沿边界绕$0$的圈数。对于$\chi_{-4}$和矩形$-\frac12 \le \sigma \le \frac32$、$0 \le t \le 30$，程序数出$10$的圈数，而$Z$在$0 < t < 30$上有$10$次符号变化。所以高度直到$30$的零点都在临界线上，且都是单零点。这不是证明，因为舍入误差没有界。第7.3节给出了零点数的公式。

::: check chk:anch-computing
1. @alg:anch-l-value对$L(\frac12 + 100i, \chi)$（其中$q = 100$）大约需要多少步？
2. 对于复数$\chi$，为何寻找零点时也必须使用负的$t$？
:::
