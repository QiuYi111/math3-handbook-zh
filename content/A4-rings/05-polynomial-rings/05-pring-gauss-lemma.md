---
title: 高斯引理
---

本章开头将两个本原多项式相乘，得到一个本原的乘积。本节证明这一点总是成立，并得出主要结论：一个在$R$上的多项式，如果能在$K$上分解，那么它也能在$R$上分解。如同@sec:pring-content，$R$是唯一分解整环，且$K = \operatorname{Frac} R$。

## 引理

::: theorem thm:pring-gauss-lemma (高斯引理)
设$R$为一个唯一分解整环。$R[x]$中两个本原多项式的乘积仍是本原多项式。
:::

::: proof
设$f$和$g$是本原多项式，且假设$fg$不是本原多项式。则$R$中的素元$p$整除$fg$的每一个系数。理想$(p)$是素理想（@prop:ufd-prime-ideal），所以$R/(p)$是整环（@thm:rquo-prime-maximal）。设$f \mapsto \bar f$为将每个系数对$p$取模的同态$R[x] \to (R/(p))[x]$（@prop:pring-universal）。则
$$ \bar f \, \bar g = \overline{fg} = 0 . $$
环$(R/(p))[x]$由@prop:pring-degree可知是整环，所以$\bar f = 0$或$\bar g = 0$。也就是说，$p$整除$f$的所有系数或$g$的所有系数。这与假设$f$和$g$为本原多项式相矛盾。
:::

::: lean thm:pring-gauss-lemma
:::

这个命题称为**多项式的高斯引理**，以区别于数论中关于二次剩余的高斯引理。证明将关于$R$中整除性的问题，转化为域上多项式环没有零因子这一事实。@fig:pring-mod-p展示了两个非本原多项式的情形。

::: figure fig:pring-mod-p {fig=a4-pring-mod-p width=0.9}
乘积$(4x + 6)(3x + 3) = 12x^2 + 30x + 18$，其内容为$6$，分别模它的两个素因子来看。左：模$2$时，第一个因子变为$0$，第二个因子变为$x + 1$。右：模$3$时，第一个因子变为$x$，第二个因子变为$0$。每个整除乘积所有系数的素数，都整除其中一个因子的所有系数。
:::

这个引理给出了乘积的内容。

::: proposition prop:pring-content-product (乘积的内容)
对于$R[x]$中非零的$f$和$g$，$\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$。
:::

::: proof
写$f = c f_1$和$g = d g_1$，其中$c = \operatorname{cont}(f)$，$d = \operatorname{cont}(g)$，$f_1$和$g_1$都是本原的。则$fg = cd \, (f_1 g_1)$，且$f_1 g_1$由@thm:pring-gauss-lemma可知是本原的。由@prop:pring-content-primitive中的唯一性，$cd$是$fg$的内容。
:::

::: lean prop:pring-content-product
:::

::: example ex:pring-content-product (整数上乘积的内容)
设$f = 4x + 6$和$g = 3x + 3$。则$\operatorname{cont}(f) = 2$，$\operatorname{cont}(g) = 3$，且乘积$12x^2 + 30x + 18$的内容为$6$。对于$f = 6x^2 + 10x + 15$和$g = 10x + 3$，两者的内容都是$1$，且本章开头得到的乘积$60x^3 + 118x^2 + 180x + 45$的内容为$1$。
:::

## 在R上不可约与在K上不可约

具有整数系数的多项式可能在$\mathbb{Q}$中因式分解，其因式中含有分数。例如，
$$ 6x^2 + 5x + 1 = (x + \tfrac12)(6x + 2) . $$
把因子$2$从第二个因子移到第一个因子中，两个因子就都有整数系数：$6x^2 + 5x + 1 = (2x + 1)(3x + 1)$。高斯引理说明这样修理总是可行。

::: lemma lem:pring-divides-primitive (除以一个本原多项式)
设$f$在$R[x]$中本原，设$g \in R[x]$。若$f$在$K[x]$中整除$g$，则$f$在$R[x]$中整除$g$。
:::

::: proof
若$g = 0$，则$g = f \cdot 0$。设$g \neq 0$，设$g = fh$满足$h \in K[x]$。写$h = c h_1$，其中$c \in K$且$h_1$在$R[x]$中本原（@prop:pring-content-fraction）。则$g = c \, (f h_1)$，且$f h_1$由@thm:pring-gauss-lemma可知是本原的。又有$g = \operatorname{cont}(g) g_1$，其中$g_1$本原。@prop:pring-content-fraction中的唯一性给出$c = u \operatorname{cont}(g)$，其中$u$是$R$中的单位，所以$c \in R$。于是$h = c h_1$属于$R[x]$。
:::

::: lean lem:pring-divides-primitive
:::

::: proposition prop:pring-irreducible-over-fraction-field (在R上不可约与在K上不可约)
设$f$是$R[x]$上的一个本原多项式，次数至少为$1$。

1. 若$f = GH$在$K[x]$中成立，其中$\deg G = m$且$\deg H = n$，那么$f = gh$在$R[x]$中成立，其中$\deg g = m$且$\deg h = n$。事实上，对某个$a \in K$，有$g = aG$和$h = a^{-1}H$。
2. $f$在$R[x]$中不可约，当且仅当它在$K[x]$中不可约。
:::

::: proof
1. 写$G = a^{-1} g$，其中$a \in K$且$g$在$R[x]$中本原（@prop:pring-content-fraction）。则$g$在$K[x]$中整除$f$，所以由@lem:pring-divides-primitive得$f = gh$，其中$h \in R[x]$。因为$gh = (aG)h = f = GH$，我们得到$h = a^{-1}H$，且次数正确。

2. $K[x]$的单位是非零常数，$R[x]$的单位是$R$的单位（@prop:pring-units）。设$f$在$K[x]$中不可约，设$f = gh$属于$R[x]$。在$K[x]$中，一个因式是单位，所以它的次数为$0$，例如$g = b \in R$。则$b$整除$f$的每个系数，所以$b$是$R$的单位，因为$f$是本原的。因此$f$在$R[x]$中不可约。反之，设$f$在$K[x]$中可约。则$f = GH$，其中$\deg G, \deg H \geq 1$，因为$f$不是$K[x]$的单位。第一部分给出$f = gh$，在$R[x]$中，且$\deg g, \deg h \geq 1$。两个因式都不是单位，所以$f$在$R[x]$中可约。
:::

::: lean prop:pring-irreducible-over-fraction-field
:::

“本原”这个词在第二部分中是必要的。多项式$2x + 2$在$\mathbb{Q}[x]$中不可约，因为它的次数为$1$。在$\mathbb{Z}[x]$中它是$2 \cdot (x + 1)$，且两个因式都不是单位。

::: example ex:pring-gauss-tests (整数上的检验)
1. $x^3 - 3x + 1$在$\mathbb{Q}[x]$中不可约吗？若它在$\mathbb{Q}$上能分解，就会有一个次数为$1$的因式，从而有一个有理根。由第1部分，它在$\mathbb{Z}[x]$中会有一个因式$bx + a$，比较最高次项和常数项可得$b = \pm 1$和$a = \pm 1$。在$\pm 1$处的值是$-1$和$3$，所以没有根。这个多项式在$\mathbb{Q}$上不可约。
2. 多项式$x^4 + 1$没有有理根。在$\mathbb{Q}$上，它可能是两个二次多项式的乘积。由第1部分，我们可以取它们为$\mathbb{Z}[x]$中的首一多项式：$(x^2 + ax + b)(x^2 + cx + d)$。则$bd = 1$，$a + c = 0$和$b + d + ac = 0$。所以$b = d = \pm 1$且$a^2 = \pm 2$，这没有整数解。所以$x^4 + 1$在$\mathbb{Q}$上不可约。@exr:pring-x4-plus-1补充了这些步骤。
:::

例题第2部分的搜索是有限的，因为因式有整数系数。在$\mathbb{Q}$上会有无穷多个候选。第6章在同样的想法上建立更快的检验方法。

::: check chk:pring-gauss-lemma
1. 求$(6x + 4)(15x^2 + 10)$的内容，无需展开乘法。
2. 将$\tfrac14(8x^2 + 2x - 3)$在$\mathbb{Q}[x]$中分解为两个次数为$1$的因式，然后对它们进行缩放，得到$8x^2 + 2x - 3$在$\mathbb{Z}[x]$中的因式分解。
3. $3x + 6$在$\mathbb{Z}[x]$中不可约吗？在$\mathbb{Q}[x]$中呢？
:::
