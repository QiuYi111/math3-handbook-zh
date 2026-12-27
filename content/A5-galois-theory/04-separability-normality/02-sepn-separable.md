---
title: 可分多项式
---

根互不相同的多项式，根的个数等于它的次数，这些正是第二章中计数精确成立的多项式。它们有个名字。

## 可分多项式与元素

::: definition def:sepn-separable (可分离的)
设$K$是一个域。

1. 一个次数至少为1的多项式$f \in K[x]$在分裂域中没有重根时称为**可分离多项式**。否则$f$称为**不可分离多项式**。
2. 设$L/K$是一个扩张。如果$\alpha \in L$中的元素在$K$上是代数的，并且它在$K$上的最小多项式$m_\alpha$是可分离的，那么该元素在$K$上是**可分离元**。
3. 代数扩张$L/K$是**可分离扩张**，当且仅当$L$中的每一个元素对$K$都是可分离的。
:::

::: lean def:sepn-separable
:::

由@thm:sepn-multiple-root可知，$f$可分离当且仅当$\gcd(f, f') = 1$，且此性质与分裂域无关。多项式$x^2 - 2$在$\mathbb{Q}$上是可分离的。多项式$(x - 1)^2$在任意域上均不可分离。一些较旧的书籍将多项式称为可分离的，当且仅当它的每一个不可约因式都有互异的根，因此$(x - 1)^2$会被认为是可分离的。我们遵循Mathlib的定义，其中`Polynomial.Separable f`指出$f$与$f'$互素。

对于不可约多项式，gcd检验变为对$f'$本身的检验。

::: theorem thm:sepn-char-zero (不可约多项式与导数)
设$f \in K[x]$不可约。

1. $f$可分离当且仅当$f' \neq 0$。
2. 若$K$的特征为0，则$f$是可分离的。因此，特征为0的域的每一个代数扩张都是可分离的。
:::

::: proof
1. $d$＝gcd（$f$，$f'$），它整除$f$。由于$f$不可约，$d$是1，或是$f$除以其首项系数。若$f' \neq 0$，则$\deg f' < \deg f$，所以$f$不能整除$f'$，而且$d = 1$。若$f' = 0$，则$d = \gcd(f, 0)$的次数与$f$相同，即至少为1。由@thm:sepn-multiple-root可知，在第一种情形下$f$可分离，在第二种情形下不可分离。

2. 设$f = a_nx^n + \dots + a_0$，其中$n \geq 1$且$a_n \neq 0$。$x^{n-1}$在$f'$中的系数为$na_n$；在特征0下，它不为0。因此$f' \neq 0$，第一部分适用。对于代数扩张，每个最小多项式都不可约，因而可分离。
:::

::: lean thm:sepn-char-zero
:::

所以在$\mathbb{Q}$、$\mathbb{R}$和$\mathbb{C}$上，每个不可约多项式都有互异的根，每个代数扩张都可分离。“不可约”这一假设至关重要：$x^2$在$\mathbb{Q}$上不可分离。

## 特征 $p$

在特征 $p$时，@thm:sepn-char-zero的第一部分仍然成立，但 $f' = 0$可能发生。下一个命题说明了具体情形。

::: proposition prop:sepn-inseparable-form (不可约多项式的形式)
设域$K$的特征为$p > 0$，并设$f \in K[x]$。

1. $f' = 0$当且仅当存在某个$g \in K[x]$，使得$f = g(x^p)$，即$f$中只出现$x^{kp}$形式的幂。
2. 一个不可约的不可分离$f$的形式为$g(x^p)$。
:::

::: proof
1. $x^{i-1}$在$f'$中的系数是$ia_i$。在特征为$p$的域中，$i \cdot 1 = 0$当且仅当$p \mid i$。所以$ia_i = 0$当且仅当$a_i = 0$或$p \mid i$。当且仅当对每个与$p$互素的$i$，都有$a_i = 0$时，所有这些系数都为0。

2. 由@thm:sepn-char-zero可知，不可约不可分离的$f$满足$f' = 0$，于是第一部分适用。
:::

::: lean prop:sepn-inseparable-form
:::

在$\mathbb{F}_p$本身上，这样的$f$永远不会是不可约的，下一节将展示这一点。我们需要一个更大的域。令$K = \mathbb{F}_p(t)$为$\mathbb{F}_p[t]$的分式域，即关于变量$t$的有理函数域（A4，@thm:idom-fraction-field）。

::: example ex:sepn-xp-t (一个不可约的不可分离多项式)
设$K = \mathbb{F}_p(t)$和$f = x^p - t \in K[x]$。则$f' = px^{p-1} = 0$。

设$\beta$是$f$在分裂域$L$中的一个根，则$\beta^p = t$。由@prop:idom-frobenius-hom可知，在$L[x]$中取$p$次幂是环同态，所以
$$ x^p - t = x^p - \beta^p = (x - \beta)^p . $$
所以$f$只有一个根$\beta$，其重数为$p$。

多项式$f$不可约。$K[x]$中$f$的首一因式也是$L[x]$中$(x - \beta)^p$的首一因式。在$L[x]$中由唯一分解性可知，它等于$(x - \beta)^k$乘以某个$k$。假设$1 \leq k \leq p - 1$。$(x - \beta)^k$中$x^{k-1}$的系数为$-k\beta$，且位于$K$中。由于$k \cdot 1 \neq 0$属于$K$，故得$\beta \in K$。将$\beta = a/b$写成$a, b \in \mathbb{F}_p[t]$与$b \neq 0$之和。则$tb^p = a^p$成立。其在$t$中的次数给出$1 + p\deg b = p\deg a$，这在模$p$下矛盾。因此不存在这样的$k$，$f$不可约。
:::

@fig:sepn-inseparable将此情形与特征为0的情形并列。在$\mathbb{C}$上，多项式$x^5 - 2$在圆上具有五个不同的根。在$\mathbb{F}_5(t)$上，多项式$x^5 - t$的五个根合并为一个。

::: figure fig:sepn-inseparable {fig=a5-sepn-inseparable width=0.9}
左：$x^5 - 2$在$\mathbb{C}$中的五个根，互不相同且分布在圆上，正如特征0下每个不可约多项式那样。右：在$K = \mathbb{F}_5(t)$上，多项式$x^5 - t$不可约，且等于$(x - \beta)^5$，只有一个根$\beta$，重数为5。
:::

例中的元素$\beta$对$K$是次数为$p$的代数元，且不可分离。因此$K(\beta)/K$是次数为$p$的不可分离扩张。这在$\mathbb{Q}$上不可能发生，由@thm:sepn-char-zero可知。

## 无平方因子分解

与导数的最大公约数所做的远不止是检测重根。反复进行时，它按因子的重数对 $f$ 的因子进行排序。在 $\mathbb{Q}$ 上，写出
$$ f = c\,a_1a_2^2a_3^3\cdots a_k^k , $$
其中$a_i$是首一多项式，具有互异的根，且彼此没有公共根。这是$f$的平方自由分解。每个$a_i$是$f$的不可约因式的乘积，其重数为$i$，但我们无需进行因式分解即可得到它。

由@thm:sepn-multiple-root的第4部分，$g = \gcd(f, f') = a_2a_3^2\cdots a_k^{k-1}$。所以$b = f/g$恰好含有$f$的每个根一次。然后，Yun算法逐个剥离出$a_1$、$a_2$……。

::: algorithm alg:sepn-squarefree (无平方因子分解)
1. $g \gets \gcd(f, f')$, $b \gets f/g$, $c \gets f'/g$, $d \gets c - b'$
2. 而当$\deg b > 0$时：
3. | $a \gets \gcd(b, d)$并把$a$添加到列表中
4. | $b \gets b/a$, $c \gets d/a$, $d \gets c - b'$
5. 返回列表 $a_1, a_2, \dots$
:::

```go file=examples/A5/separable/separable.go region=yun
g := poly.GCD(f, Derivative(f)) // the multiple part of f
b, _ := poly.DivMod(f, g)       // each root once
c, _ := poly.DivMod(Derivative(f), g)
d := poly.Sub(c, Derivative(b))
for b.Degree() > 0 {
    a := poly.GCD(b, d) // the roots of multiplicity len(out) + 1
    out = append(out, a)
    b, _ = poly.DivMod(b, a)
    c, _ = poly.DivMod(d, a)
    d = poly.Sub(c, Derivative(b))
}
```

```go file=examples/A5/separable/separable.go region=yunfp
c := fpoly.GCD(f, DerivativeFp(f))
w, _ := f.DivMod(c) // the factors of multiplicity prime to p, once each
for i := 1; w.Deg() > 0; i++ {
    y := fpoly.GCD(w, c)
    if z, _ := w.DivMod(y); z.Deg() > 0 {
        out[i] = z // the factors of multiplicity exactly i
    }
    w = y
    c, _ = c.DivMod(y)
}
if c.Deg() > 0 { // now c' = 0, so c = h(x^p) = h(x)^p
    for k, g := range SquareFreeFp(PthRoot(c)) {
        out[k*p] = g
    }
}
```

例如，在$\mathbb{F}_5$上，多项式$x^5 - 2$的导数为0。循环中什么也没找到，$p$次根是$x - 2$，结果是$x^5 - 2 = (x - 2)^5$。

::: check chk:sepn-separable
1. 多项式$x^4 + 1$在$\mathbb{Q}$上可分离吗？多项式$x^4 + x^2 + 1$在$\mathbb{Q}$上不可约吗？它可分离吗？
2. 在$\mathbb{F}_3(t)$上，下列多项式中，哪些的导数为0：$x^3 - t$、$x^6 - t$、$x^3 - x - t$？
3. 为何@ex:sepn-xp-t的论证对$x^p - t^p$不成立？
:::
