---
title: R[x] 是一个唯一分解整环
---

环$\mathbb{Z}[x]$不是主理想整环，因为理想$(2, x)$不是主理想（@exr:pring-two-x）。所以第4章的链“欧几里得整环→主理想整环→唯一分解整环”不能说明$\mathbb{Z}[x]$有唯一分解。高斯引理给出了直接证明。它对任意唯一分解整环$R$上的$R[x]$都成立，并通过归纳法对多元多项式也成立。

如前，$R$是一个唯一分解整环且$K = \operatorname{Frac} R$。由@cor:ufd-polynomial-field，$K[x]$是主理想整环，所以它是唯一分解整环，且它的不可约元素都是素元（@prop:ufd-ufd-irreducible-prime）。该证明把这一事实从$K[x]$下移到$R[x]$。

## R[x] 的不可约元素

::: proposition prop:pring-irreducibles (R[x] 的不可约元素)
$R[x]$中的元素不可约，当且仅当它是以下两种之一：

1. 一个在$R$中不可约的常数$p \in R$；
2. 一个次数至少为$1$且在$K[x]$中不可约的本原多项式。

这两种元素在$R[x]$中都是素元。
:::

::: proof
设$f$在$R[x]$中不可约。若$\deg f = 0$，则$f = p \in R$。在$R$中的分解$p = ab$也是在$R[x]$中的分解，而$R[x]$的单位就是$R$的单位（@prop:pring-units）。所以$p$在$R$中不可约。若$\deg f \geq 1$，写$f = \operatorname{cont}(f) f_1$。因式$f_1$不是单位，因为它的次数至少为$1$。所以$\operatorname{cont}(f)$是单位，且$f$是本原的。则$f$由@prop:pring-irreducible-over-fraction-field可知在$K[x]$中不可约。

反之，设$p \in R$在$R$中不可约，设$p = gh$属于$R[x]$。次数之和为$0$（@prop:pring-degree），所以$g$和$h$属于$R$，且其中一个是单位。第2类元素由@prop:pring-irreducible-over-fraction-field可知在$R[x]$中不可约。

现在我们证明每个元素都是素元。设$p \in R$不可约。由@prop:ufd-ufd-irreducible-prime，它在$R$中是素元。常数整除$R[x]$中的多项式，当且仅当它整除该多项式的含量。若$p \mid gh$在$R[x]$中成立，则$p$整除$\operatorname{cont}(gh) \sim \operatorname{cont}(g) \operatorname{cont}(h)$（@prop:pring-content-product）。所以$p$整除$\operatorname{cont}(g)$或$\operatorname{cont}(h)$，于是$p \mid g$或$p \mid h$。

设$f$是二类多项式，且$f \mid gh$在$R[x]$中。则$f \mid gh$在$K[x]$中，其中$f$不可约，因此是素元。所以在$K[x]$中，$f$整除$g$或$h$，不妨设$g$。由于$f$是本原的，由@lem:pring-divides-primitive可知，在$R[x]$中$f$整除$g$。
:::

::: lean prop:pring-irreducibles
:::

在$\mathbb{Z}[x]$中，不可约元素是素数$\pm 2, \pm 3, \pm 5, \dots$和在$\mathbb{Q}$上不可约的本原多项式，例如$x + 1$、$2x + 3$和$x^2 + 1$。多项式$2x + 2$两类都不是。

## 定理

::: theorem thm:pring-ufd (R[x] 是唯一分解整环)
如果$R$是唯一分解整环，则$R[x]$是唯一分解整环。
:::

::: proof
环 $R[x]$是整环（@prop:pring-degree）。由 @prop:ufd-prime-criterion 和 @prop:pring-irreducibles可知，只需证明$R[x]$中的每一个非零非常元 $f$都是不可约元素的乘积。

写$f = c f_1$，其中$c = \operatorname{cont}(f)$，且$f_1$是本原的。若$c$不是单位，则它是$R$中不可约元素的乘积，而这些元素在$R[x]$中也不可约。剩下的问题是当$\deg f_1 \geq 1$时分解$f_1$。我们按次数归纳。若$f_1$不可约，就完成了。否则$f_1 = gh$，其中$g$和$h$都不是单位。这两个因子都不是常数：常数因子整除$f_1$的所有系数，所以它是单位，因为$f_1$是本原的。因此$g$和$h$的次数至少为$1$，且小于$\deg f_1$。它们都是本原的，因为整除$g$所有系数的素数也整除$f_1$的所有系数。由归纳假设，$g$和$h$都是不可约元素的乘积，$f_1$也是。
:::

::: lean thm:pring-ufd
:::

证明还说明了如何在$R[x]$中分解$f$。先在$R$中分解内容，再在$K[x]$中分解本原部分。然后在$K$上把这些因子缩放成$R$上的本原多项式，如@prop:pring-irreducible-over-fraction-field所示。

::: example ex:pring-ufd-factor (在 Z[x] 中分解因式)
设$f = 4x^4 - 4$。它的内容是$4 = 2 \cdot 2$，它的本原部分是$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$。二次因式次数为$2$，且没有有理根，因为$x^2 + 1 > 0$，所以它在$\mathbb{Q}$上不可约。因此
$$ 4x^4 - 4 = 2 \cdot 2 \cdot (x - 1)(x + 1)(x^2 + 1) $$
是$f$在$\mathbb{Z}[x]$中分解为不可约元素的结果。另一个分解，例如$(-2) \cdot 2 \cdot (1 - x)(x + 1)(x^2 + 1)$，与它只是在单位$\pm 1$和因子的次序上不同。
:::

## 多个变量

由于$R[x, y] = R[x][y]$（@sec:pring-several），该定理再次适用。

::: corollary cor:pring-z-ufd (唯一分解整环型的多项式环)
若$R$是唯一分解整环，则对任意$n$，$R[x_1, \dots, x_n]$都是唯一分解整环。特别地，对域$F$，$\mathbb{Z}[x_1, \dots, x_n]$和$F[x_1, \dots, x_n]$都是唯一分解整环。环$\mathbb{Z}[x]$和$F[x, y]$是唯一分解整环，但不是主理想整环。
:::

::: proof
对$n$归纳，利用$R[x_1, \dots, x_n] = R[x_1, \dots, x_{n-1}][x_n]$和@thm:pring-ufd。由F1可知，环$\mathbb{Z}$是唯一分解整环；而域是没有非零非单位的唯一分解整环。$\mathbb{Z}[x]$中的理想$(2, x)$和$F[x, y]$中的理想$(x, y)$都不是主理想（@exr:pring-two-x和@prop:pring-not-principal）。
:::

::: lean cor:pring-z-ufd
:::

@fig:pring-hierarchy把这些环放进第四章的整环类链中。在不是主理想整环的唯一分解整环中，最大公因数仍然存在，但贝祖恒等式可能不成立。在$\mathbb{Z}[x]$中，$\gcd(2, x) = 1$，但$1$不在理想$(2, x)$中，所以对$\mathbb{Z}[x]$中任意$g$和$h$，都有$1 \neq 2g + xh$。

::: figure fig:pring-hierarchy {fig=a4-pring-hierarchy width=0.85}
第四章的整环类链，其中放入了多项式环。左图：嵌套的类，其中$\mathbb{Z}$和$F[x]$属于欧几里得整环，$\mathbb{Z}[x]$和$F[x, y]$属于不是主理想整环的唯一分解整环。右图：@thm:pring-ufd画的箭头，从唯一分解整环$R$指向$R[x]$，以及从$R[x]$指向$R[x, y]$。
:::

::: example ex:pring-circle (二元不可约多项式)
设$f = x^2 + y^2 - 1$在$\mathbb{R}[x, y] = \mathbb{R}[x][y]$中。把它看作$R = \mathbb{R}[x]$上关于$y$的多项式，它是首一的，因而是本原的。它关于$y$的次数为$2$，所以它在$K = \mathbb{R}(x)$上可约，当且仅当它在$K$中有根$y = r$，即当$1 - x^2 = r^2$时。由@cor:pring-rational-roots可知，这样的根必在$R$中。但$1 - x^2 = (1 - x)(1 + x)$有两个不同的不可约因子，每个的指数都是$1$，所以它在唯一分解整环$\mathbb{R}[x]$中不是平方。因此$f$在$\mathbb{R}[x, y]$中不可约，理想$(x^2 + y^2 - 1)$是素理想。
:::

::: check chk:pring-ufd
1. 把$6x^2 - 6$分解为$\mathbb{Z}[x]$中不可约元素的乘积。
2. $3$、$3x$、$3x + 3$和$3x + 1$中哪些在$\mathbb{Z}[x]$中不可约？
3. 证明 $x - y$ 在 $\mathbb{Q}[x, y]$ 中不可约。
:::
