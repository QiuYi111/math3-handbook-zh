---
title: 艾森斯坦判别法
---

上一节的检验需要约化后不可约。艾森斯坦判别法适用于相反的情形：模$p$约化后可约得不能再可约，即一个常数乘以$x^n$。再对常数项增加一个条件，就能排除在$\mathbb{Z}$上的因式分解。

## 准则

::: definition def:irrt-eisenstein (艾森斯坦多项式)
设$f = a_n x^n + \dots + a_1 x + a_0$是$\mathbb{Z}[x]$中次数为$n \geq 1$的多项式，又设$p$是素数。如果下列条件成立，就把$f$称为在$p$处的**艾森斯坦多项式**：

1. $p$整除$a_0, a_1, \dots, a_{n-1}$；
2. $p$不整除$a_n$；
3. $p^2$不整除$a_0$。
:::

::: lean def:irrt-eisenstein
:::

例如，$x^3 + 6x^2 - 9x + 3$是关于3的艾森斯坦多项式，$2x^5 - 10x + 15$是关于5的艾森斯坦多项式。多项式$x^2 + 2x + 4$不是关于2的艾森斯坦多项式，因为$4$能被$2^2$整除。

::: theorem thm:irrt-eisenstein (艾森斯坦判别法)
在素数$p$处的艾森斯坦多项式$f$在$\mathbb{Q}[x]$中不可约。如果$f$也是本原的，那么它也在$\mathbb{Z}[x]$中不可约。
:::

这个结论称为**艾森斯坦判别法**。证明先模$p$约化，再利用$\mathbb{F}_p[x]$中的唯一分解性。

::: proof
设$c$是$f$的内容，则$f_0 = f/c$是本原多项式。素数$p$不整除$c$，因为$c$整除$a_n$。所以$f_0$在$p$处也是艾森斯坦多项式。事实上，$p \mid a_i$和$p \nmid c$推出：对$i < n$，有$p \mid a_i / c$；素数$p$不整除$a_n / c$；若$p^2 \mid a_0/c$，则会推出$p^2 \mid a_0$。

假设$f$，因而$f_0$在$\mathbb{Q}[x]$中分解为次数为$m \geq 1$和$k \geq 1$的两个因式。由@prop:pring-irreducible-over-fraction-field，在$\mathbb{Z}[x]$中有$f_0 = gh$，其中$\deg g = m$且$\deg h = k$。对$p$取模。$f_0$除首项外的所有系数都为零，所以
$$ \overline{g} \, \overline{h} = \overline{f_0} = \overline{b} \, x^n , $$
其中$b \neq 0$在$\mathbb{F}_p$中是$f_0$的首项系数的类。多项式$x$不可约，所以由唯一分解，$\overline{g}$与$\overline{h}$的首一因式都是$x$的幂。$\overline{g}$与$\overline{h}$的次数分别至多为$m$和$k$，且二者之和为$n = m + k$。所以$\overline{g} = u x^m$且$\overline{h} = v x^k$，其中常数为$u$和$v$。

由于$m \geq 1$和$k \geq 1$，$\overline{g}$与$\overline{h}$的常数项为$0$。所以$p$整除常数项$g(0)$和$h(0)$，因而$p^2$整除它们的乘积$g(0) h(0) = a_0 / c$。这与第三个条件矛盾。所以$f$在$\mathbb{Q}[x]$中不可约。

如果$f$是本原的，那么它在$\mathbb{Z}[x]$中分解成非单位的乘积时，除$\pm 1$外不会出现常数因子单拎出来，正如@thm:irrt-mod-p的证明那样。因此它会含有两个次数至少为1的因式，而这种情形我们已经排除了。
:::

::: lean thm:irrt-eisenstein
:::

证明仅在最后使用第三个条件，且该条件是必要的。多项式$x^2 - 4 = (x - 2)(x + 2)$在素数2处满足前两个条件。它的因式化为$x$和$x$，且$2^2$整除$-4$。

## 两个推论

::: corollary cor:irrt-x-n-minus-p (多项式$x^n - p$)
对于每一个$n \geq 1$和每一个素数$p$，多项式$x^n - p$在$\mathbb{Q}$上不可约。
:::

::: proof
这个多项式在$p$处是艾森斯坦多项式：素数$p$整除除首项外的所有系数，首项系数为1，且$p^2 \nmid -p$。
:::

::: lean cor:irrt-x-n-minus-p
:::

所以$\mathbb{Q}[x]$中存在每个次数的不可约多项式。在$\mathbb{C}$上，根据代数基本定理，仅出现一次项；在$\mathbb{R}$上，仅出现一次项和二次项。该推论还表明$\sqrt[n]{p}$对$n \geq 2$是无理数。若$x^n - p$有有理根，则会出现一次因式。同样的证明适用于$x^n - m$，当某个素数$p$整除$m$而$p^2$不整除时。

这个准则有图示。对每个非零系数$a_i$，标出点$(i, v_i)$，其中$v_i$是$p$在$a_i$中的指数。对于艾森斯坦多项式，点$(n, 0)$位于最底层，点$(0, 1)$位于第二行，其余所有点的高度至少为1（@fig:irrt-eisenstein-newton）。从$(0, 1)$到$(n, 0)$的线段斜率为$-1/n$，且不经过其他具有整数坐标的点。这幅图是$f$在$p$处的牛顿多边形。其线段描述了$f$在$p$进数域上的因式分解，一条没有内部格点的线段表示一个因式。

::: figure fig:irrt-eisenstein-newton {fig=a4-irrt-eisenstein-newton width=0.9}
$p = 3$在$f = x^5 + 9x^4 + 3x^3 + 18x^2 + 27x + 6$各系数中的指数。横坐标$i$处的点位于高度$v_i$，即$3$在$a_i$中的指数。左图：所有点都位于从$(0, 1)$到$(5, 0)$的线段上或其上方，这条线段是它们凸包的下边界。右图：多项式$x^4 - 9 = (x^2 - 3)(x^2 + 3)$。它从$(0, 2)$到$(4, 0)$的线段经过格点$(2, 1)$，因此艾森斯坦准则不适用，这个多项式可以分解为因式。
:::

## 变量的平移

许多多项式在任意素数处都不是艾森斯坦多项式，但经过变量替换后会变成艾森斯坦多项式。

::: proposition prop:irrt-shift (平移保持不可约性)
设$R$为整环，$f \in R[x]$，$a \in R$。则$f(x)$在$R[x]$中不可约，当且仅当$f(x + a)$在$R[x]$中不可约。
:::

::: proof
映射 $\sigma : R[x] \to R[x]$ 与 $\sigma(g)(x) = g(x + a)$ 是环同态，因为代入保持加法和乘法。映射 $\tau$ 与 $\tau(g)(x) = g(x - a)$ 也是同态，且 $\sigma$ 和 $\tau$ 互为逆映射。因此 $\sigma$ 是环同构。同构将单位元映为单位元，将乘积映为乘积。所以它将不可约元素映为不可约元素，其逆映射也是如此。
:::

::: lean prop:irrt-shift
:::

主要例子是素数 $p$ 的多项式 $\Phi_p(x) = x^{p - 1} + x^{p - 2} + \dots + x + 1 = (x^p - 1)/(x - 1)$。它的根是除了 $1$ 以外的 $p$ 次单位根。

::: proposition prop:irrt-cyclotomic-prime (多项式 $\Phi_p$)
对于每一个素数$p$，多项式$\Phi_p(x) = x^{p-1} + \dots + x + 1$在$\mathbb{Q}$上不可约。
:::

::: proof
由@prop:irrt-shift可知，只需证明$\Phi_p(x + 1)$不可约。由$(x - 1)\Phi_p(x) = x^p - 1$可得$x \, \Phi_p(x + 1) = (x + 1)^p - 1$。二项式定理给出
$$ \Phi_p(x + 1) = \frac{(x + 1)^p - 1}{x} = \sum_{k=1}^{p} \binom{p}{k} x^{k - 1} = x^{p-1} + \binom{p}{p-1} x^{p-2} + \dots + \binom{p}{2} x + p . $$
首项系数为 1。其余每个系数$\binom{p}{k}$都满足$1 \leq k \leq p - 1$，且可被$p$整除（@lem:idom-binomial-mod-p）；而常数项$p$不能被$p^2$整除。因此$\Phi_p(x + 1)$是关于$p$的艾森斯坦多项式，从而不可约。@fig:irrt-shift展示的是情形$p = 5$。
:::

::: lean prop:irrt-cyclotomic-prime
:::

::: figure fig:irrt-shift {fig=a4-irrt-shift width=0.9}
$\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$与$\Phi_5(x + 1) = x^4 + 5x^3 + 10x^2 + 10x + 5$的系数排成列，各列对应次数$0$到$4$。左图：移位前，每个系数都是$1$，没有任何素数能整除它们。右图：移位后，系数是二项式系数$\binom{5}{k}$。除首项外，其余系数都能被$5$整除，而常数项$5$不能被$25$整除。
:::

模$p$约化可以说明为什么平移1是合适的。弗罗贝尼乌斯映射给出$(x + 1)^p \equiv x^p + 1$模$p$的结论，因此$\Phi_p(x + 1) \equiv x^{p - 1}$。同样地，$\Phi_p(x) \equiv (x - 1)^{p-1}$模$p$。一个多项式经过平移$x \mapsto x + a$后，在素数$p$处成为艾森斯坦多项式，那么它模$p$必定具有$(x - a)^n$乘以一个常数的形式。由此可以快速排除某些平移。

::: example ex:irrt-no-shift (没有平移能适用于 $x^5 - x - 1$)
假设$f = x^5 - x - 1$，且$f(x + a)$是关于$p$的艾森斯坦多项式。则模$p$有$f \equiv (x - a)^5$。比较$x^4$的系数得$5a \equiv 0$，比较$x$的系数得$5a^4 \equiv -1$。若$p = 5$，第二个同余式变为$0 \equiv -1$。若$p \neq 5$，第一个同余式给出$a \equiv 0$，进而第二个同余式又变为$0 \equiv -1$。因此既没有可用的平移，也没有可用的素数，而证明这个多项式不可约需要@sec:irrt-mod-p。
:::

## 寻找素数与平移的搜索方法

对于整系数多项式，计算机可以在某个范围内尝试平移$a = 0, 1, -1, 2, -2, \dots$。对每个平移，候选素数就是$f(x + a)$的常数项$f(a)$的素因子。

::: algorithm alg:irrt-eisenstein (寻找艾森斯坦准则)
1. 对所有满足范围的$a = 0, 1, -1, 2, -2, \dots$
2. | 用霍纳法则计算 $g(x) = f(x + a)$
3. | 对每个素数$p$，取值到整除$g(0)$的一个界
4. | | 若$g$是位于$p$上的艾森斯坦多项式，则返回$p$和$a$
5. 返回“未找到素数和移位”
:::

```go file=examples/A4/irreducible/irreducible.go region=eisenstein
// IsEisenstein reports whether f = a_n x^n + ... + a_0 of degree n >= 1
// satisfies Eisenstein's criterion at the prime p: p divides a_0, ...,
// a_(n-1), p does not divide a_n, and p^2 does not divide a_0.
func IsEisenstein(f zpoly.Poly, p int64) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    bp := big.NewInt(p)
    r := new(big.Int)
    for i := 0; i < n; i++ {
        if r.Rem(f.Coeff(i), bp).Sign() != 0 {
            return false
        }
    }
    if r.Rem(f.Lead(), bp).Sign() == 0 {
        return false
    }
    return r.Rem(f.Coeff(0), new(big.Int).Mul(bp, bp)).Sign() != 0
}

// EisensteinSearch looks for a shift a with |a| <= maxShift, in the order
// 0, 1, -1, 2, -2, ..., and a prime p such that f(x + a) satisfies
// Eisenstein's criterion at p. The candidates for p are the prime factors of
// the constant term of f(x + a), found by trial division up to primeBound.
// It returns ok = false when no pair is found.
func EisensteinSearch(f zpoly.Poly, maxShift, primeBound int64) (p, a int64, ok bool) {
    for k := int64(0); k <= 2*maxShift; k++ {
        a = (k + 1) / 2
        if k%2 == 0 {
            a = -a
        }
        g := Shift(f, a)
        c := new(big.Int).Abs(g.Coeff(0))
        for _, q := range primesUpTo(primeBound) {
            if new(big.Int).Rem(c, big.NewInt(q)).Sign() == 0 && IsEisenstein(g, q) {
                return q, a, true
            }
        }
    }
    return 0, 0, false
}
```

这种搜索是一种单向检验：成功时，$f$不可约；失败时，我们得不到结论，因为$x^4 + 4$可约，$x^5 - x - 1$不可约，而搜索对两者都失败。该软件包的测试验证：对$\Phi_p$，当$p \leq 31$时能找出素数$p$和移位$1$；对$\Phi_9 = x^6 + x^3 + 1$，能找出素数$3$和移位$1$。

::: check chk:irrt-eisenstein
1. $x^4 - 6x + 3$、$x^4 + 4x^2 + 8$、$5x^3 + 7x + 14$和$x^3 + 9x + 18$中哪些是艾森斯坦多项式，分别在哪些素数处？
2. 证明$x^2 + x + 2$经变量平移后变为一个艾森斯坦多项式。
3. 证明 $x^{10} - 6$ 在 $\mathbb{Q}$ 上不可约。
4. 计算$\Phi_3(x + 1)$，并验证它是关于3的艾森斯坦多项式。
:::
