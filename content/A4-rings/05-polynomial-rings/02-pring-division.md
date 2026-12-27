---
title: 带余数的除法
---

本书各卷处理实系数多项式的除法，而 A2 处理任意域上多项式的除法。在$\mathbb{Z}$上除法可能失败：没有整系数多项式$q$能使$x^2 - 2xq$的次数小于$1$，因为$2xq$的首项系数是偶数。问题在于除式的首项系数$2$不是单位。本节说明，在每个交换环上，首一除式总是可行的。

## 除以一个首一多项式

::: theorem thm:pring-division (除以一个首一多项式)
设$R$为交换环，设$g \in R[x]$为次数为$n \geq 0$的首一多项式。对每一个$f$∈$R[x]$，存在唯一的多项式$q$和$r$∈$R[x]$，使得
$$ f = qg + r , \qquad r = 0 \text{ or } \deg r < n . $$
当$g$的首项系数是$R$的单位时，同样成立。
:::

::: proof
存在性，按$f$的次数进行归纳。若$f = 0$或$\deg f < n$，取$q = 0$和$r = f$。设$\deg f = m \geq n$，其首项系数为$a$。则$f_1 = f - a x^{m - n} g$中不含次数为$m$的项，因为$g$是首一多项式。所以$f_1 = 0$或$\deg f_1 < m$。由归纳法知$f_1 = q_1 g + r$具有$r = 0$或$\deg r < n$，且$f = (a x^{m-n} + q_1) g + r$。

唯一性。设$qg + r = q'g + r'$，两者余式均为适当类型。则$(q - q')g = r' - r$。若$q \neq q'$，则$(q - q')g$的首项系数是$q - q'$的首项系数乘以$1$，因此不为零。由@prop:pring-degree知左边次数至少为$n$，而右边是$0$或次数小于$n$。所以$q = q'$，进而得$r = r'$。若$g$的首项系数$u$是单位，则对首一多项式$u^{-1}g$应用该结论。
:::

::: lean thm:pring-division
:::

证明采用长除法，如同教科书中的内容。每一步都消除余式的首项。@fig:pring-long-division列出了$x^4 + 3x + 1$除以$x^2 - x + 2$的步骤。

::: figure fig:pring-long-division {fig=a4-pring-long-division width=0.85}
$x^4 + 3x + 1$除以$x^2 - x + 2$在$\mathbb{Z}[x]$中的长除法。每行单元格代表一个多项式，每列对应$x$的一个幂次。商式的$x^2$、$x$和$-1$项分别消去一个首项。商为$x^2 + x - 1$，余式为$3$。
:::

::: example ex:pring-long-division (整数上的除法)
将$f = x^4 + 3x + 1$除以$g = x^2 - x + 2$得到$\mathbb{Z}[x]$。步骤如下：
$$ \begin{aligned} f - x^2 g &= x^3 - 2x^2 + 3x + 1 , \\ (x^3 - 2x^2 + 3x + 1) - x g &= -x^2 + x + 1 , \\ (-x^2 + x + 1) + g &= 3 . \end{aligned} $$
所以 $f = (x^2 + x - 1) g + 3$。商的每一项系数都是整数，因为我们从未除以除首项系数之外的任何数 $1$。
:::

包`zpoly`的除法方式相同。它允许带首项系数$1$或$-1$的除式，以及$\mathbb{Z}$的单位，对于其他任何除式均返回错误：

```go file=examples/A4/zpoly/zpoly.go region=divmonic
// DivModMonic returns q and r with f = q g + r and deg r < deg g. The
// leading coefficient u of g must be 1 or -1. Each step removes the leading
// term of r with the multiple (lead r / u) x^(deg r - deg g) of g, and the
// quotient lead r / u is an integer because u is a unit of Z.
func DivModMonic(f, g Poly) (q, r Poly, err error) {
    if g.IsZero() || g.Lead().CmpAbs(big.NewInt(1)) != 0 {
        return Zero(), Zero(), ErrNotMonic
    }
    u := g.Lead()
    q, r = Zero(), f
    for !r.IsZero() && r.Deg() >= g.Deg() {
        a := new(big.Int).Mul(r.Lead(), u) // lead r / u, since u = 1/u
        t := Monomial(1, r.Deg()-g.Deg()).Scale(a)
        q = q.Add(t)
        r = r.Sub(t.Mul(g))
    }
    return q, r, nil
}
```

在域$F$上，每个非零多项式的首项系数都是单位。所以$F[x]$总能除以任意非零的$g$并带余数，次数是一个欧几里得函数（@def:ufd-euclidean）。第4章正是这样证明了$F[x]$是主理想整环（@cor:ufd-polynomial-field）。环$\mathbb{Z}[x]$不是主理想整环（@exr:ufd-zx-not-pid），所以它上面不存在欧几里得函数。

## 环中的因式定理

除以首一多项式$x - c$。余数是一个常数，且课本中已求得其值（@thm:rft-remainder，@thm:rft-factor）。相同的证明适用于每一个交换环。

::: proposition prop:pring-factor-theorem (余数定理与因式定理)
设$R$为一个交换环，$f \in R[x]$和$c \in R$。

1. 对多项式$q$在$R[x]$中，有$f = (x - c)q + f(c)$。
2. $x - c$整除$f$当且仅当$f(c) = 0$。
3. 在$c$处的评价值的核是理想$(x - c)$和$R[x]/(x - c) \cong R$。
:::

::: proof
由@thm:pring-division，$f = (x - c)q + r$与$r$为常数。在$c$处的取值是一个同态（@prop:pring-universal），因此$f(c) = 0 \cdot q(c) + r = r$。这是第一部分，第二部分由此推出。取值映射的核由$f$且满足$f(c) = 0$的元素构成，根据第二部分，这些元素是$x - c$的倍数。该映射是满射，因为常数$a$映射到$a$。第一个同构定理（@thm:rquo-first-isomorphism）得出第三部分。
:::

::: lean prop:pring-factor-theorem
:::

## 有多少个根

第三章证明了域上的非零多项式至多有与其次数相等的根（@prop:idom-roots）。因式定理给出了更精确的形式。

::: theorem thm:pring-roots (根与线性因式)
设$R$是整环，$f \in R[x]$非零，次数为$n$。如果$c_1, \dots, c_k$是$f$在$R$中互不相同的根，那么
$$ (x - c_1)(x - c_2) \cdots (x - c_k) \text{ divides } f . $$
所以$f$在$R$中至多有$n$个根。
:::

::: proof
归纳法证明$k$。对于$k = 1$，这是@prop:pring-factor-theorem。设$k \geq 2$。写出$f = (x - c_1)q$。对于$j \geq 2$，
$$ 0 = f(c_j) = (c_j - c_1) q(c_j) , $$
并且$c_j - c_1 \neq 0$。由于$R$是整环，$q(c_j) = 0$。所以$c_2, \dots, c_k$是$k - 1$个互不相同的根，都属于$q$由归纳法，$(x - c_2) \cdots (x - c_k)$整除$q$。于是全部$k$个因子的乘积整除$f$。这个乘积是首一的，次数为$k$，所以由@prop:pring-degree，它的非零倍式的次数至少为$k$。因此$k \leq n$。
:::

::: lean thm:pring-roots
:::

需要定义域。在$\mathbb{Z}/8$中，多项式$x^2 - 1$有四个根$1, 3, 5, 7$（@fig:pring-roots-z8）。它还有两种不同的分解为首一一次因式的形式，
$$ x^2 - 1 = (x - 1)(x + 1) = (x - 3)(x + 3) , $$
因为$9 = 1$在$\mathbb{Z}/8$中。且$(x - 1)(x - 3) = x^2 + 4x + 3$不能整除$x^2 - 1$：两者都是首一的、次数为$2$的多项式，且它们不同。

::: figure fig:pring-roots-z8 {fig=a4-pring-roots-z8 width=0.8}
在$\mathbb{Z}/8$的八个元素处，$x^2 - 1$的值以高度为$0$到$7$的条形表示。四个标记点$1, 3, 5, 7$是根。一个定义在域上的次数为$2$的多项式最多有两个根。
:::

在$\mathbb{F}_p$上，这个定理给出一个乘积公式。由费马小定理，$\mathbb{F}_p$中的每个$a$都是$x^p - x$的根。所以$p$个因子的乘积$x - a$整除$x^p - x$。两者都是首一的，次数都是$p$，因此
$$ x^p - x = \prod_{a \in \mathbb{F}_p} (x - a) . $$ {#eq:pring-fermat-product}
这是一个多项式恒等式，而不仅仅是一个函数恒等式。@exr:pring-lagrange中蕴含了威尔逊定理。

::: pitfall pit:pring-function (多项式不是它的函数。)
在$\mathbb{F}_2$上，多项式$x^2 + x$和$0$给出同一个函数，因为它们在$0$和$1$处的值都是$0$。但它们是不同的多项式。在无限整环上，这种情况不会发生：如果$f$和$g$在无限多个点处取值相同，那么$f - g$就有无限多个根，于是由@thm:pring-roots得$f - g = 0$。
:::

::: check chk:pring-division
1. 将$x^3 + 2x + 5$除以$x - 2$得到$\mathbb{Z}[x]$，并用@prop:pring-factor-theorem检验余数。
2. 将$3x^3 + x$除以$x^2 + 1$得到$(\mathbb{Z}/4)[x]$。
3. 求 $x^2 - 4$ 在 $\mathbb{Z}/12$ 中的根，并以两种不同方式将 $x^2 - 4$ 表示为monic一次因式的乘积。
:::
