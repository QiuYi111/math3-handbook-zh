---
title: 模素数约化
---

把$\mathbb{Z}$上的分解中每个系数都对素数$p$取模，仍得到分解。因此，若一个多项式模$p$不能分解，它在$\mathbb{Z}$上也不能分解。这把一个关于无限多个候选因式的问题，变成了在$\mathbb{F}_p$上的有限搜索。

## 约化映射

::: definition def:irrt-reduction (模 p 约化)
设$p$是素数。对$\mathbb{Z}[x]$中的$f = a_n x^n + \dots + a_1 x + a_0$，$f$的**模$p$约化**是多项式
$$ \overline{f} = \overline{a_n} x^n + \dots + \overline{a_1} x + \overline{a_0} \quad \text{in } \mathbb{F}_p[x] , $$
其中$\overline{a}$是整数$a$模$p$的剩余类。
:::

::: lean def:irrt-reduction
:::

两个多项式的和与积由它们系数的和与积算出。映射$a \mapsto \overline{a}$：从$\mathbb{Z}$到$\mathbb{F}_p$是环同态，所以
$$ \overline{f + g} = \overline{f} + \overline{g} , \qquad \overline{fg} = \overline{f} \, \overline{g} , \qquad \overline{1} = 1 . $$
所以$f \mapsto \overline{f}$是从$\mathbb{Z}[x]$到$\mathbb{F}_p[x]$的一个环同态，并且是满射。它的核是所有系数都能被$p$整除的多项式构成的理想$p\mathbb{Z}[x]$。次数只能减少：$\deg \overline{f} \leq \deg f$，当且仅当$p$不能整除首项系数$a_n$时，次数才相等。

例如，$f = 3x^3 + 5x^2 - x + 4$对 2 取模得到 $\overline{f} = x^3 + x^2 + x$，对 3 取模得到 $\overline{f} = 2x^2 + 2x + 1$。第一次约简保持次数，第二次则丢失了次数。

## 检验法

::: theorem thm:irrt-mod-p (模 p 不可约)
设$f \in \mathbb{Z}[x]$是本原多项式，次数为$n \geq 1$，$p$是不整除$f$的首项系数的素数。若$\overline{f}$在$\mathbb{F}_p[x]$中不可约，则$f$在$\mathbb{Z}[x]$中和$\mathbb{Q}[x]$中都不可约。
:::

::: proof
假设$f = gh$在$\mathbb{Z}[x]$中，其中$g$和$h$都不是单位。如果$g$是常数$c$，那么$c$会整除$f$的每个系数；由于$f$是本原的，可得$c = \pm 1$，从而$g$是单位。所以$\deg g \geq 1$；同理$\deg h \geq 1$。

$f$的首项系数$a_n$是$g$与$h$首项系数的乘积。由于$p \nmid a_n$，素数$p$不整除它们中的任何一个。所以$\deg \overline{g} = \deg g \geq 1$和$\deg \overline{h} = \deg h \geq 1$。约化是同态，所以$\overline{f} = \overline{g} \, \overline{h}$是两个次数更小的多项式的乘积。这与$\overline{f}$的不可约性矛盾。所以$f$在$\mathbb{Z}[x]$中不可约，由@prop:pring-irreducible-over-fraction-field知它在$\mathbb{Q}[x]$中也不可约。
:::

::: lean thm:irrt-mod-p
:::

需要假设首项系数。

::: pitfall pit:irrt-leading-coefficient (次数必须保持不变)
多项式$f = 2x^2 + 3x + 1 = (2x + 1)(x + 1)$是原始且可约的。模2时它变为$\overline{f} = x + 1$，这是不可约的。这与@thm:irrt-mod-p无矛盾，因为$2$整除首项系数：因子$2x + 1$变成了单位$1$。当次数降低时，因子可能变为单位，而该检验对此无言。
:::

该定理的逆命题不成立。多项式$x^2 + 1$在$\mathbb{Q}$上不可约，但模2时变为$(x + 1)^2$，模5时变为$(x - 2)(x + 2)$。一个多项式可能在某些素数模下可约，而在其他素数模下不可约。@sec:irrt-x4-plus-1给出一个在每个素数模下都可约的多项式，尽管它在$\mathbb{Q}$上不可约。

::: example ex:irrt-mod-3 (模3的五次多项式)
设$f = x^5 - x - 1$。它是首一多项式，所以模每个素数后次数都不变。模2时它为$x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$，所以素数2帮不上忙。模3时它为$x^5 + 2x + 2$，在$\mathbb{F}_3$中没有根，也没有次数为2的不可约因式。下一小节将检验这一点，而@alg:irrt-finite-field通过穷举完成这一检验。所以$\overline{f}$在$\mathbb{F}_3$上不可约，$f$在$\mathbb{Q}$上也不可约。
:::

## 在p元域上检验不可约性

该定理需要在$\mathbb{F}_p$上判断不可约性。最简单的检验是试除。如果$f = gh$且$\deg g \leq \deg h$，那么$\deg g \leq n/2$。我们也可以把$g$的最高次项系数移入$h$，使它成为首一多项式。因此只需尝试次数不超过$n/2$的首一多项式。

::: algorithm alg:irrt-finite-field (在$\mathbb{F}_p$上通过试除法判断不可约性)
1. 设 $n = \deg f$
2. 对每个$d = 1, 2, \dots, \lfloor n/2 \rfloor$
3. | 对$\mathbb{F}_p$上每个次数为$d$的首一多项式$g$
4. | | 如果$g$整除$f$，返回"可约"
5. 返回"不可约"
:::

包`irreducible`用函数`Monics`列出次数为$d$的首一多项式，并用第2章中包`fpoly`的函数`Mod`做整除检验。

```go file=examples/A4/irreducible/irreducible.go region=trial
// IsIrreducibleFp reports whether f of degree n >= 1 is irreducible over
// F_p, by trial division: f is reducible exactly when some monic g with
// 1 <= deg g <= n/2 divides f, since a factorization f = gh has a factor of
// degree at most n/2.
func IsIrreducibleFp(f fpoly.Poly) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    for d := 1; 2*d <= n; d++ {
        for _, g := range Monics(f.P, d) {
            if f.Mod(g).IsZero() {
                return false
            }
        }
    }
    return true
}
```

次数为$d$的首一多项式共有$p^d$个，所以最坏情况下搜索需要约$p^{n/2}$次整除。对于本章中较小的素数和次数，这已经很快。@sec:irrt-factoring介绍了计算量只随$n$和$\log p$的幂增长的方法。

## 因式的次数

即使$\overline{f}$是可约的，它的因式分解仍告诉我们一些信息。$f$在$\mathbb{Z}$上的一个因式会约化为$\overline{f}$上相同次数的因式，且$\overline{f}$的因式分解是唯一的。因此，模$p$的次数限制了在$\mathbb{Z}$上的次数。

::: proposition prop:irrt-mod-p-degrees (模 p 的因式次数)
设$f \in \mathbb{Z}[x]$是本原多项式，次数为$n$，又设$p$是不整除$f$首项系数的素数。设$\overline{f} = c\, g_1 g_2 \cdots g_r$，其中$c \in \mathbb{F}_p$，且各个$g_i$是次数为$d_1, \dots, d_r$的首一不可约多项式。如果$f$在$\mathbb{Z}[x]$中有次数为$k$的因式，那么$k$是$d_1, \dots, d_r$中某些数之和。
:::

::: proof
设 $f = gh$与$\deg g = k$。如同证明@thm:irrt-mod-p，素数$p$不整除首项系数，因此$\deg \overline{g} = k$和$\overline{g}$整除$\overline{f}$。将$\overline{g}$写成一个常数乘以若干首一不可约多项式的积。它们中的每一个都整除$\overline{f}$，因此由$\mathbb{F}_p[x]$（@prop:minp-unique-factorization）中的唯一分解性质，$\overline{g}$的因式是$g_i$中的一些因子，每个因子的重数不超过在$\overline{f}$中的重数。所以$k = \deg \overline{g}$是这些因子的次数之和。
:::

所以每个素数都给出一组可能的因式次数，而$\mathbb{Z}$上的因式，其次数必须在所有这些集合中。当这些集合没有共同次数满足$k$且$1 \leq k \leq n - 1$时，多项式$f$不可约。包中的函数`FactorDegrees`按递增顺序返回列表$d_1, \dots, d_r$。

::: example ex:irrt-degree-patterns (两个素数合起来)
再看$f = x^5 - x - 1$。模2时因式次数为$2, 3$，所以$f$在$\mathbb{Z}$上的因式次数只能是$2$或$3$。模23时因式次数为$1, 4$，所以因式次数只能是$1$或$4$。两个集合没有共同的次数，所以$f$不可约。这两个素数单独都不能证明这一点。@fig:irrt-mod-p-degrees给出了模50以下所有素数的次数。
:::

::: figure fig:irrt-mod-p-degrees {fig=a4-irrt-mod-p-degrees width=0.95}
$x^5 - x - 1$模每个素数$p < 50$的不可约因式的次数。每一行对应一个素数，每一段横条对应一个因式，长度等于它的次数。50以下出现四种情形：$5$；$2, 3$；$1, 4$；以及$1, 1, 3$。只有一段横条的行单独就能证明不可约，而$2, 3$和$1, 4$两行合起来也能证明。
:::

图中的规律并非随机。对于一个首一的、次数为$n$的$f$，若它在各素数下的约化都没有重因式，则模$p$的型就是$f$的$n$个复根的一个置换的轮换型。A5 用$f$的伽罗瓦群来解释这一点。弗罗贝尼乌斯的一个定理说，群中的每个轮换型都对应正比例个数的素数。

::: check chk:irrt-mod-p
1. 将$f = 6x^3 + 4x^2 - 3x + 9$分别模2、3和5约化。对其中哪些素数，有$\deg \overline{f} = \deg f$？
2. 用@thm:irrt-mod-p证明$x^3 + 3x^2 + 4x + 7$在$\mathbb{Q}$上不可约：把它模2约化。
3. 一个次数为6的本原多项式$f$在模某个素数时的因式次数为$3, 3$，模另一个素数时为$1, 5$。$f$不可约吗？
4. 为什么对$f = 2x^3 + x + 1$不能用$p = 2$来套用@thm:irrt-mod-p？
:::
