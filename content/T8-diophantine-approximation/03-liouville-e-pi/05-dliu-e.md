---
title: $e$是超越数
---

各部分都已准备好。 @prop:dliu-hermite-fractions 的整数 $Q, P_1, \dots, P_m$ 逼近 $e$ 的幂，我们可以选择零点 $s$ 的顺序。证明取素数 $s = p$。

::: theorem thm:dliu-e (埃尔米特定理) {lean="none: not in the pinned Mathlib, which has LindemannWeierstrass.exp_polynomial_approx; later versions have transcendental_e"}
数$e$是超越数。
:::

$e$是超越数的定理称为**埃尔米特定理**。证明的计划如下，分为四个步骤：

1. 这个关系是一个次数为$m$的多项式，其根为$e$。辅助函数在@eq:dliu-hermite-function中是$f$的，具有$s = p$。
2. 数字$N = a_0Q + a_1P_1 + \dots + a_mP_m$很小，因为所有$Qe^k - P_k$都很小。
3. $N$不等于$0$，因为$p$能整除除第一项以外的所有项。
4. $N$是整数，所以$\lvert N\rvert \geq 1$。

::: proof
假设$e$是代数数。那么存在$m \geq 1$和整数$a_0, \dots, a_m$，它们不全为$0$，使得
$$ a_0 + a_1e + \dots + a_me^m = 0 . $$ {#eq:dliu-relation}
我们可以取$a_0 \neq 0$。否则除以$e$的某个幂。这样除后，次数仍至少为$1$，因为不是$0$的常数不是$0$。从现在起，$m$和$a_k$固定不变。

设$p$是一个素数，满足$p > m$和$p > \lvert a_0\rvert$。从@prop:dliu-hermite-fractions中取$s = p$时的$Q, P_1, \dots, P_m$，并令
$$ N = a_0Q + a_1P_1 + \dots + a_mP_m . $$

*$N$不是$0$。*根据命题的第1部分，$p$能整除$P_1, \dots, P_m$，并且根据第2部分
$$ N \equiv a_0Q \equiv a_0\bigl((-1)^mm!\bigr)^p \pmod p . $$
因为 $p > m$，素数 $p$ 不整除 $m!$。因为 $0 < \lvert a_0\rvert < p$，它也不整除 $a_0$。一个整除乘积的素数也整除其因子。所以 $p \nmid N$，尤其地 $N \neq 0$。

$N$很小。从$N$中减去$Q$乘以@eq:dliu-relation，并使用命题的第3部分：
$$ \lvert N\rvert = \Bigl\lvert\sum_{k=1}^{m}a_k(P_k - Qe^k)\Bigr\rvert \leq \Bigl(\sum_{k=1}^{m}\lvert a_k\rvert ke^k\Bigr)\frac{m^{(m+1)p-1}}{(p-1)!} . $$ {#eq:dliu-e-small}
括号内的因子与$p$无关。素数有无穷多个，当$p \to \infty$时，右边的式子趋于$0$。因此，我们最后可以把$p$选得足够大，使右边小于$1$。于是$\lvert N\rvert < 1$，但$N$是一个不为$0$的整数。这是矛盾。
:::

这个素数在关系式确定之后才选定。一个素数不能适用于所有关系式。

为什么选素数？数$F(0)$能被$(p-1)!$整除，但不能被$p!$整除，而所有满足$k \geq 1$的$F(k)$都能被$p!$整除。这一因子的差别$p$正是第3步的全部内容。如果阶数$s$是合数，数$a_0(m!)^s$可能被$s$整除，这样第3步就什么也说明不了。

::: example ex:dliu-prime (哪个素数就够了？)
多项式$x^2 - 2x - 2$在$e$处的值是$-0.0475\ldots$。定理说它不是$0$，但哪个素数能说明这一点？这里$m = 2$，$\lvert a_0\rvert = 2$，所以$p \geq 3$。@eq:dliu-e-small中的界是
$$ (2e + 2e^2)\,\frac{2^{3p-1}}{(p-1)!} = 20.21\ldots \cdot \frac{2^{3p-1}}{(p-1)!} . $$
当$p = 23$时，它约为$5.3$；当$p = 29$时，它约为$0.0051$。所以，使这个界成立的最小素数就是$p = 29$。如果用$\lvert f\rvert$的实际最大值，这个值要小得多，更小的素数就够了（@exr:dliu-degree-two）。
:::

该证明不只排除了$0$。假设对整数$a_k$有$a_0 + a_1e + \dots + a_me^m = \eta$，且$a_0 \neq 0$。那么$N = Q\eta + \sum a_k(P_k - Qe^k)$。取一个素数$p$，满足$p > m$和$p > \lvert a_0\rvert$，从而$N \neq 0$。如果$p$也足够大，使该和的绝对值至多为$\frac12$，那么
$$ \lvert\eta\rvert \geq \frac{1}{2\lvert Q\rvert} . $$ {#eq:dliu-eta}
这是多项式在$e$处的值的一个下界。它是显式的，因为$p$和$Q$可以由$m$和$a_k$算出。@sec:dliu-classes给这类界起了个名字。

::: pitfall pit:dliu-small-not-zero
数值表不能代替第3步。数$e$满足$\lvert 71e - 193\rvert < 0.002$，并且有些整系数多项式在$e$处的值可以任意小。小的值永远不能证明它是$0$；而要证明“不是$0$”，需要像整除性这样的论证。
:::

::: check chk:dliu-e
1. 证明在哪里用到$p > m$，又在哪里用到$p > \lvert a_0\rvert$？
2. 关系式$a_0 + a_1e + \dots + a_me^m = 0$中$a_0 = 0$且$a_1 \neq 0$。证明从哪里开始？
3. 证明能说明$e^2$是超越数吗？
:::
