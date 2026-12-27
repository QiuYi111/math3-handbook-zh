---
title: 希尔伯特的第七问题
---

数$2^{\sqrt2} = 2.66514\ldots$是代数数吗？函数$2^x$在所有分数处的值都是代数数。在$x = p/q$处，它的值是$y^q - 2^p$的根。点$\sqrt2$也是代数点，但我一时想不到$2^{\sqrt2}$的多项式。@fig:dgsc-power给出了图像。

1900年，希尔伯特把这个问题列入他的问题表。**希尔伯特第七问题**要求证明：若$\alpha$是代数数，且$\beta$是代数数但不是有理数，则$\alpha^\beta$是超越数，或至少是无理数。他举的例子是$2^{\sqrt2}$和$e^\pi$[@hilbert1902b]。据说他在约1920年的一次讲座中还认为这个问题比黎曼猜想更难[@reid1970]。解决的顺序并不一样：$2^{\sqrt2}$于1930年被解决，一般情形于1934年被解决。

## 定理

复数指数的幂有很多值。设$\alpha \neq 0$。$\alpha^\beta$的一个值是数$e^{\beta\lambda}$，其中$\lambda$是满足$e^\lambda = \alpha$的复数。每个这样的$\lambda$都是$\log\alpha$的一个值，任意两个这样的值相差$2\pi i$的整数倍。当$\alpha > 0$时，除非另有说明，我们用$\log\alpha$表示实数值。

::: theorem thm:dgsc-main (格尔丰德-施奈德定理) {lean="none: not in Mathlib; the integral formulas and Siegel's lemma are there"}
设$\alpha$和$\beta$是代数数，满足$\alpha \neq 0, 1$和$\beta \notin \mathbb{Q}$。则$\alpha^\beta$的每个值都是超越数。
:::

这就是**格尔丰德-施奈德定理**。这些排除条件是必要的。对$\alpha = 0$，不存在对数。值$1^\beta = e^{\beta \cdot 0} = 1$是代数数；而对有理数$\beta = p/q$，$\alpha^\beta$的每个值$w$都满足$w^q = \alpha^p$。证明一直进行到@sec:dgsc-proof。它使用对数$\lambda$，而不是$\alpha$，并且只需要$\lambda \neq 0$。

::: proposition prop:dgsc-logarithms (含对数的形式) {lean="none: a restatement of a theorem that is not in Mathlib"}
@thm:dgsc-main等价于以下命题：设$\lambda \neq 0$是一个非零复数，使$e^\lambda$为代数数；并设$\beta$是代数数但不是有理数。则$e^{\beta\lambda}$是超越数。
:::

::: proof
假设该命题成立，并设$\alpha \neq 0, 1$。每个值$\lambda$都是$\log\alpha$的值，且非零，因为$e^0 = 1 \neq \alpha$。所以$\alpha^\beta$的每个值$e^{\beta\lambda}$都是超越数。

现在设@thm:dgsc-main成立，并设$\lambda$和$\beta$如命题所述。若$e^\lambda \neq 1$，则$e^{\beta\lambda}$是当$\alpha = e^\lambda$时$\alpha^\beta$的一个值，定理适用。若$e^\lambda = 1$，则$\lambda = 2\pi ik$对某个整数$k \neq 0$成立。数$e^{\beta\pi i}$是$(-1)^\beta$的一个值，因此它是超越数。我们有
$$ e^{\beta\lambda} = \bigl(e^{\beta\pi i}\bigr)^{2k} . $$
如果它是代数数，那么它的倒数也是代数数，且$e^{\beta\pi i}$是$x^{2\lvert k\rvert} - c$的根，其中$c$是代数数。所以它是代数数（@prop:aclo-qbar-closed），矛盾。
:::

对数形式多包含一种情况。如果取的不是$0$的对数，底数可以是$\alpha = 1$，例如$\lambda = 2\pi i$。所以$e^{2\pi i\sqrt2}$是超越数。它是$1^{\sqrt2}$的一个值。

::: example ex:dgsc-first-values (三个数)
数$2^{\sqrt2}$是超越数，其中$\alpha = 2$，$\beta = \sqrt2$。数$\sqrt2^{\sqrt2} = 1.63252\ldots$是它的平方根，出于同样的原因也是超越数。对$e^\pi$，取$\lambda = i\pi$和$\beta = -i$。则$e^\lambda = -1$和$\beta\lambda = \pi$，所以$e^\pi = 23.14069\ldots$是$(-1)^{-i}$的一个值。指数$-i$是代数数但不是有理数，因此$e^\pi$是超越数。
:::

## 第4章的积分为何帮不上忙

写成$2^{\sqrt2} = e^{\sqrt2\log2}$。林德曼-魏尔斯特拉斯定理要求指数是代数数。但$\log2$是超越数，$\sqrt2\log2$也是超越数（@cor:dlwt-functions）。正如@pit:dlwt-exponent所说，该定理在这里用不上。

我们能修补这个证明吗？埃尔米特积分@eq:dliu-hermite-identity给出多项式在指数处的值$F(\alpha_k)$。只有当指数是代数数时，这些值才是代数数。对指数$\sqrt2\log2$，我们会得到关于未知数$\log2$的多项式，而关于代数数的不等式不适用于它们。

新想法是考察两个函数，而不是一个数。假设$\gamma = 2^{\sqrt2}$是代数数。那么函数$x$和$2^x$在所有点$s + t\sqrt2$（其中$s$、$t$为整数）处都取代数值，因为$2^{s + t\sqrt2} = 2^s\gamma^t$。因此，关于$x$和$2^x$的多项式在许多点上取代数值。我们证明这太多了。若一个函数有很多零点，它就是“小”的；而非零的代数数不可能太小。这个思想有两个版本。Schneider 在点$s + t\beta$使用$x$和$\alpha^x$。我们在@sec:dgsc-real中对实数这样做。Gelfond 在整数处使用$\alpha^x$和$\alpha^{\beta x}$，并借助导数。该证明在@sec:dgsc-gelfond和@sec:dgsc-proof中给出，完整地证明了整个定理。

两个证明都需要代数数的下界。格尔丰德的证明还需要线性方程的小整数解。

::: check chk:dgsc-opening
1. 哪些数是$1^{\sqrt2}$的值，其中哪些是代数数？
2. $(\sqrt3)^{1/\sqrt3}$是超越数吗？$8^{\log_23}$呢？
3. 对幂的每个取值，$i^{\sqrt[3]{2}}$都是超越数吗？
:::
