---
title: 内容与本原多项式
---

多项式$12x^2 + 18x + 6$的系数有公因数$6$，且$12x^2 + 18x + 6 = 6(2x^2 + 3x + 1)$。因子$6$是常数，在$\mathbb{Q}$上它是单位。在$\mathbb{Z}$上它不是单位：在$\mathbb{Z}[x]$中，分解为不可约因子的结果是$2 \cdot 3 \cdot (2x + 1)(x + 1)$，有两个常数因子。本节将在 UFD 上把多项式的常数部分分离出来。

从本章开始，$R$是一个唯一分解整环，$K = \operatorname{Frac} R$是它的分式域。主要情形是$R = \mathbb{Z}$与$K = \mathbb{Q}$，以及$R = F[t]$与$K = F(t)$。

## 内容

在 UFD 中，任意有限个元素都有最大公因数，且在相伴意义下唯一（@sec:ufd-ufd）。把每个元素写成一个单位乘以若干素因子的乘积，指数$0$是允许的。于是最大公因数取每个素因子的最小指数。

::: definition def:pring-content (内容)
设$f = a_0 + a_1 x + \dots + a_n x^n$是$R[x]$中的非零多项式。$f$的**内容**，记作$\operatorname{cont}(f)$，是系数$a_0, \dots, a_n$的最大公因数。
:::

::: lean def:pring-content
:::

内容在相伴元意义下是确定的。在$\mathbb{Z}[x]$中我们选择符号，使得$f / \operatorname{cont}(f)$的首项系数为正，而这正是包`zpoly`返回的结果。因此$\operatorname{cont}(12x^2 + 18x + 6) = 6$和$\operatorname{cont}(-6x^2 + 4) = -2$。

::: definition def:pring-primitive (本原多项式)
一个非零多项式$f$在$R[x]$中是**本原多项式**，当且仅当它的内容是单位。等价地，$R$中的任何素元都不整除$f$的所有系数。
:::

::: lean def:pring-primitive
:::

两种说法是一致的，因为非单位的内容必有素因子，而这个素因子整除每个系数。每个首一多项式都是本原的。在域上，每个非零元素都是单位，所以每个非零多项式都是本原的，这一概念在这里没有意义。

::: example ex:pring-primitive (本原的与非本原的)
1. 在$\mathbb{Z}[x]$中，$2x^2 + 3x + 1$和$6x^2 + 10x + 15$都是本原的。第二个没有等于$\pm 1$的系数，它的任意两个系数都有公共素因子，但没有一个素因子同时整除这三个系数。
2. 在$\mathbb{Z}[x]$中，$4x + 6$不是本原的。它的内容是$2$。
3. 在$R[y]$中取$R = \mathbb{Q}[x]$，多项式$x y^2 + x^2 y + x$的内容为$x$，而$y^2 + x y + 1$是本原的。
:::

## 本原部分

::: proposition prop:pring-content-primitive (内容乘以一个本原多项式)
$R[x]$中的每个非零元素$f$都可写成乘积$f = c f_1$，其中$c = \operatorname{cont}(f)$属于$R$，$f_1$是本原的。如果另有$f = d g_1$，其中$d \in R$，且$g_1$是本原的，则$d = uc$和$g_1 = u^{-1} f_1$，其中$u$是$R$的单位。
:::

::: proof
内容$c$整除每个系数$a_i$，所以$a_i = c b_i$，其中$b_i \in R$，且$f = c f_1$，其中$f_1 = \sum b_i x^i$。对每个素元素$p$，$p$在$a_i$中的最小指数，等于它在$c$中的指数加上它在$b_i$中的最小指数。由$c$的选取，前两个相等，所以$b_i$中的最小指数为$0$。因此没有素元素能整除所有$b_i$，而$f_1$是本原的。

现在设$f = d g_1$，其中$g_1$是本原的。用同样的指数比较，把$c$换成$d$，可知$d$是$f$的系数的最大公因数。所以$d \sim c$（@def:ufd-associates），设$d = uc$。则$c f_1 = uc g_1$，又因为$R[x]$是整环，所以$f_1 = u g_1$。
:::

::: lean prop:pring-content-primitive
:::

称$f_1$为$f$的*本原部分*。它在相差$R$的一个单位的意义下唯一。@fig:pring-content展示了$12x^2 + 18x + 6$的分解。

::: figure fig:pring-content {fig=a4-pring-content width=0.85}
$12x^2 + 18x + 6$可看作三个系数格组成的一行，它分成内容$6$和本原部分的一行$2, 3, 1$。每个系数都以其素因子形式画出：三个格共有的因子$2$和$3$移到内容中，其余留在本原部分。
:::

同样的分解也适用于系数在$K$中的多项式。先去掉分母，再提取内容。

::: proposition prop:pring-content-fraction (分式域上的多项式)
$K[x]$中的每个非零元素$h$都可写成乘积$h = c f_1$，其中$c \in K$、$c \neq 0$，且$f_1$是$R[x]$中的本原多项式。如果另有$h = d g_1$，其中$d \in K$，且$g_1$是$R[x]$中的本原多项式，则$d = uc$和$g_1 = u^{-1} f_1$，其中$u$是$R$的单位。
:::

::: proof
设$b \in R$为$h$各系数分母的乘积。则$bh$属于$R[x]$，由@prop:pring-content-primitive可得$bh = c' f_1$。所以$h = (c'/b) f_1$。为证唯一性，设$c f_1 = d g_1$，并把$d/c = s/t$写成$s, t \in R$非零的形式。则$t f_1 = s g_1$在$R[x]$中。两边都是$R$中的元素乘以一个本原多项式，由@prop:pring-content-primitive可知$s = ut$，其中$u$是$R$的单位。于是$d/c = u$，且$f_1 = u g_1$。
:::

::: lean prop:pring-content-fraction
:::

::: example ex:pring-content-fraction (去分母)
设$h = \tfrac12 x^2 - \tfrac13 x + \tfrac56$属于$\mathbb{Q}[x]$。乘以$6$得$3x^2 - 2x + 5$，它是本原的。所以$h = \tfrac16 (3x^2 - 2x + 5)$。对$k = \tfrac43 x + 2$，乘以$3$得$4x + 6 = 2(2x + 3)$，所以$k = \tfrac23 (2x + 3)$。
:::

## 计算内容

在$\mathbb{Z}$上，内容是各系数的最大公因数，用 F1 中的欧几里得算法逐个系数计算。

::: algorithm alg:pring-content (整数上的内容与本原部分)
1. $c \gets 0$
2. 对$f$的每个系数$a_i$
3. | $c \gets \gcd(c, \lvert a_i \rvert)$
4. 如果$f$的首项系数为负数
5. | $c \gets -c$
6. 返回$c$和系数为$a_i / c$的多项式
:::

第一个最大公因数是$\gcd(0, \lvert a_0 \rvert) = \lvert a_0 \rvert$，所以循环不需要特殊的初值。第 6 步中的每次除法都是精确的。程序包`zpoly`按这些步骤进行：

```go file=examples/A4/zpoly/zpoly.go region=content
// Content returns the content of f: the gcd of its coefficients, with the
// sign of the leading coefficient, so that f = Content(f) PrimitivePart(f)
// and the primitive part has a positive leading coefficient. The content of
// the zero polynomial is 0.
func Content(f Poly) *big.Int {
    g := new(big.Int)
    for _, a := range f.c {
        g.GCD(nil, nil, g, new(big.Int).Abs(a))
    }
    if !f.IsZero() && f.Lead().Sign() < 0 {
        g.Neg(g)
    }
    return g
}

// PrimitivePart returns f / Content(f), and 0 for the zero polynomial.
func PrimitivePart(f Poly) Poly {
    if f.IsZero() {
        return Zero()
    }
    c := Content(f)
    d := make([]*big.Int, len(f.c))
    for i, a := range f.c {
        d[i] = new(big.Int).Quo(a, c) // exact: c divides each coefficient
    }
    return Poly{d}
}

// IsPrimitive reports whether the gcd of the coefficients of f is 1.
func IsPrimitive(f Poly) bool { return Content(f).CmpAbs(big.NewInt(1)) == 0 }
```

::: check chk:pring-content
1. 求$15x^3 - 25x + 10$及$-8x^2 - 12$在$\mathbb{Z}[x]$中的内容部分与原始部分。
2. 将$\tfrac23 x^2 + \tfrac49 x - 2$写成$c f_1$，其中$c \in \mathbb{Q}$且$f_1$在$\mathbb{Z}[x]$中本原。
3. $2x + 4$在$\mathbb{Q}[x]$中是原始的吗？在$\mathbb{Z}[x]$中是原始的吗？
:::
