---
title: k(t) 的位置
---

## 多项式处的阶

设$k$是域，$K = k(t)$。在$\mathbb{C}$上，线性因子$t - a$给出了这些位置。在其他域上，次数更高的不可约多项式也起作用。

设$P \in k[t]$是首一不可约多项式。对$f \in K^\times$，设$\operatorname{ord}_P(f)$为$P$在$f$的不可约分解中的指数（分母的指数取负）。设$f = \frac gh$，其中$g, h \in k[t]$。我们定义$\operatorname{ord}_\infty(f) = \deg h - \deg g$。它只依赖于$f$。固定$c > 1$，对$f \neq 0$定义
$$ \lvert f \rvert_P = c^{-\deg(P) \operatorname{ord}_P(f)} , \qquad \lvert f \rvert_\infty = c^{-\operatorname{ord}_\infty(f)} = c^{\deg g - \deg h} . $$ {#eq:labs-place-values}
若$k$有限，有$q$个元素，通常取$c = q$。此时$\lvert P \rvert_P = \frac{1}{q^{\deg P}}$，而$q^{\deg P}$是$k[t]/(P)$中元素的个数。因此这类似于$\lvert p \rvert_p = \frac1p$。

这些都是非阿基米德绝对值。对$P$，原因与素数相同。满足$\operatorname{ord}_P \geq n$的两个函数$f_1, f_2$都是$P^n$乘以分母不被$P$整除的分式，因此它们的和也是这样。对无穷远点，令$t = \frac1u$。满足$a_n \neq 0$的多项式$a_nt^n + \dots + a_0$变成$u^{-n}(a_n + \dots + a_0u^n)$，且括号中的和不能被$u$整除。于是$k(t)$上的$\operatorname{ord}_\infty$就是$k(u)$上多项式$u$处的阶。

::: theorem thm:labs-rational-places (在$k$上平凡的$k(t)$的位置)
设$k$是域，设$\lvert f \rvert$是$k(t)$上的非平凡绝对值，且对所有$a \in k^\times$有$\lvert a \rvert = 1$。则下面两种情形恰有一种成立：

1. $\lvert f \rvert$对某个首一不可约多项式$P \in k[t]$等价于$\lvert f \rvert_P$；
2. $\lvert f \rvert$等价于$\lvert f \rvert_\infty$。

剩余域在第一种情形是$k[t]/(P)$，在第二种情形是$k$。
:::

::: lean thm:labs-rational-places
:::

这个计划是奥斯特罗夫斯基定理的内容。如果$t$不大，那么低次多项式构成一个素理想，并给出$P$。如果$t$很大，最高次项起决定作用，我们处于无穷远处。

::: proof
整数$n \cdot 1$都在$k$中，所以它们的绝对值至多为$1$。由@prop:padl-nonarchimedean，该绝对值是非阿基米德的。

*情形 1：$\lvert t \rvert \leq 1$。* 则由强三角不等式，对所有$g \in k[t]$有$\lvert g \rvert \leq 1$。令$\mathfrak{a} = \{g \in k[t] : \lvert g \rvert < 1\}$。这是一个理想，且$1 \notin \mathfrak{a}$。若$g, h \notin \mathfrak{a}$，则$\lvert gh \rvert = 1$，从而$gh \notin \mathfrak{a}$。因此$\mathfrak{a}$是素理想。它不是$0$，否则所有非零多项式及其商的大小都会是$1$。于是$\mathfrak{a} = (P)$，其中$P$是首一不可约多项式。每个$f \in K^\times$形如$P^n\frac gh$，其中$n = \operatorname{ord}_P(f)$，而多项式$g, h$不能被$P$整除。于是$\lvert g \rvert = \lvert h \rvert = 1$且$\lvert f \rvert = \lvert P \rvert^{\operatorname{ord}_P(f)}$。因为$0 < \lvert P \rvert < 1$，这就是$\lvert f \rvert_P$的正整数次幂。

*情形 2：$\lvert t \rvert > 1$。* 设$g = a_nt^n + \dots + a_0$，其中$a_n \neq 0$。非零项的绝对值为$\lvert t \rvert^i$，而$\lvert t \rvert^n$比其他项都大。所以$\lvert g \rvert = \lvert t \rvert^{\deg g}$。对$f = \frac gh$，得到$\lvert f \rvert = \lvert t \rvert^{-\operatorname{ord}_\infty(f)}$，即$\lvert f \rvert_\infty$的正整数次幂。

*两两不等价。* 多项式$P$满足$\lvert P \rvert_P < 1$和$\lvert P \rvert_\infty > 1$。对另一个首一不可约多项式$Q$，有$\lvert P \rvert_Q = 1$。若两个绝对值等价，它们对“一个绝对值是否小于$1$”的回答相同。

*剩余域。* 设$\mathcal{O}$是$P$的赋值环，极大理想为$\mathfrak{m}$。映射$k[t] \to \mathcal{O}/\mathfrak{m}$的核为$(P)$。它是满射：设$\frac gh \in \mathcal{O}$，其中$P \nmid h$。因为$k[t]/(P)$是域，存在$h' \in k[t]$使$hh' \equiv 1 \pmod P$，于是$\frac gh - gh' = \frac{g(1 - hh')}{h} \in \mathfrak{m}$。所以剩余域为$k[t]/(P)$。位置$\infty$就是$k(u)$的位置$u$，其剩余域为$k[u]/(u) = k$。
:::

若$k$是有限的，或在有限域上代数，则由@prop:labs-characteristic-p可知，每一个绝对值在$k$上都是平凡的。因此该定理给出了$k(t)$的所有点。不存在阿基米德点。对于$k = \mathbb{Q}$，存在许多更多的点，如@sec:labs-definition和@sec:labs-gauss-norm所示。

## 二元域上的位置

$k(t)$的一个位置的次数，是其剩余域在$k$上的次数。对$P$，这是$\deg P$；对$\infty$，这是$1$。

::: example ex:labs-places-f2 ($\mathbb{F}_2(t)$的低次数位置)
$\mathbb{F}_2$上一次数为$2$或$3$的多项式不可约，当且仅当它没有零点。在$0$处没有零点，意味着常数项是$1$；在$1$处没有零点，意味着项数为奇数。剩下的就是下面的列表。

| 次数 | 位置 | 剩余域 |
| --- | --- | --- |
| $1$ | $t$, $t + 1$, $\infty$ | $\mathbb{F}_2$ |
| $2$ | $t^2 + t + 1$ | $\mathbb{F}_4$ |
| $3$ | $t^3 + t + 1$, $t^3 + t^2 + 1$ | $\mathbb{F}_8$ |

@fig:labs-places展示了列表。
:::

::: figure fig:labs-places {fig=t5-labs-places width=0.95}
$\mathbb{F}_2(t)$的六个次数至多为$3$的位置。高度就是次数。次数为$d$的一个位置代表$\mathbb{F}_2$的代数闭包中的$d$个共轭点，画成小点。
:::

为什么几个点只给出一个位置？设$\alpha$和$\alpha + 1$是$t^2 + t + 1$在$\mathbb{F}_4$中的零点。若函数$f \in \mathbb{F}_2(t)$在$\alpha$处有零点，则它在$\alpha + 1$处也有零点，因为$\mathbb{F}_4$的非平凡自同构交换这两点，并且不改变$f$的系数。定义在$\mathbb{F}_2$上的函数无法区分这两个点。因此它们构成一个位置，并在阶的和中计两次。

## 乘积公式

::: proposition prop:labs-product-formula ($k(t)$的乘积公式) {lean="none: this library has the formula only for polynomials, not for rational functions"}
设$f \in k(t)^\times$。则除有限多个$P$外$\operatorname{ord}_P(f) = 0$，且
$$ \operatorname{ord}_\infty(f) + \sum_P \deg(P)\operatorname{ord}_P(f) = 0 , \qquad \text{that is,} \qquad \lvert f \rvert_\infty \cdot \prod_P \lvert f \rvert_P = 1 . $$ {#eq:labs-product-formula}
这里 $P$ 遍历 $k[t]$ 中的首一不可约多项式。
:::

::: proof
由唯一分解，$f = a\prod_P P^{n_P}$，其中$a \in k^\times$，$n_P = \operatorname{ord}_P(f)$，且除有限多个外$0$。分子的次数减去分母的次数等于$\sum_P n_P\deg P$，这就是$-\operatorname{ord}_\infty(f)$。第二种形式由@eq:labs-place-values得到。
:::

::: example ex:labs-product-f2 (一个关于$\mathbb{F}_2$的函数)
$f = \frac{t^4 + t}{t^3 + t + 1}$除以$\mathbb{F}_2$。分子是$t(t^3 + 1) = t(t + 1)(t^2 + t + 1)$。在$t$、在$t + 1$和在$t^2 + t + 1$，阶数为$1$；在$t^3 + t + 1$，阶数为$-1$，且$\operatorname{ord}_\infty(f) = 3 - 4 = -1$。以次数为权重的和是$1 + 1 + 2 - 3 - 1 = 0$。不加权重时是$1$。加上$c = 2$后，各因子的大小为$\frac12, \frac12, \frac14, 8, 2$，它们的乘积是$1$。
:::

乘积公式首次使用如下：一个非零函数在任何地方都没有极点，那么它也没有零点（@exr:labs-no-pole）。

$k(t)$在$t$处的完备化是$k((t))$，在$\infty$处是$k((\frac 1t))$。第2章描述了每个位置上的完备化。

::: check chk:labs-rational-functions
1. 求 $\frac{t^2 + 1}{t^3 + t^2 + 1}$ 关于 $\mathbb{F}_2$ 的所有阶，并验证乘积公式。
2. $\mathbb{F}_3(t)$有多少个次数为$1$的位置，多少个次数为$2$的位置？
3. $\mathbb{R}(t)$上在$\mathbb{R}$上平凡的点的次数是多少？它们的剩余域是什么？
:::
