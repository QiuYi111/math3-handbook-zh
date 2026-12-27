---
title: 分数形式的ζ函数
---

黎曼ζ函数是对所有正数求和。我们对所有首一多项式也这样做。

## 多项式环的ζ函数

对于$s \in \mathbb{C}$与$\operatorname{Re}s > 1$，设$\zeta_A(s) = \sum_a \lvert a \rvert^{-s}$，其对所有首一多项式$a \in A$求和。绝对值仅取值$q^n$，因此一切皆是$u = q^{-s}$的函数。存在$q^n$个次数为$n$的首一多项式。故有$Z(u) = \sum_a u^{\deg a}$
$$ Z(u) = \sum_{n = 0}^\infty q^nu^n = \frac1{1 - qu} , \qquad \zeta_A(s) = \frac1{1 - q^{1 - s}} . $$ {#eq:lpos-zeta}
唯一分解给出欧拉乘积。
$$ Z(u) = \prod_P \frac1{1 - u^{\deg P}} . $$ {#eq:lpos-euler-product}
作为$u$的级数，两个公式都是恒等式，无需讨论收敛性，因为仅有有限多个$P$具有给定次数。作为函数，它们在$\lvert u \rvert < \frac1q$上成立。

因此zeta函数在$u = \frac1q$处有一个极点，没有零点。这足以精确计算素数的个数。设$N_d$为次数为$d$的首一不可约多项式的个数。我们对两个公式都取$u\frac d{du}\log$。这样得到$\sum_n q^nu^n = \sum_d dN_d\sum_{k \geq 1} u^{dk}$，其中$n \geq 1$，即
$$ q^n = \sum_{d \mid n} d\,N_d . $$ {#eq:lpos-count}
对于$n = 2$我们得到$N_2 = \frac{q^2 - q}2$。一般地，$N_n = \frac{q^n}n$的误差最多为$\frac{2q^{n/2}}n$（@chk:lpos-zeta）。对于不超过$x$的素数个数，与$\int_2^x \frac{ds}{\log s}$相比，黎曼猜想会给出误差最多为常数乘以$\sqrt x\log x$。

## 二次扩张的L函数

设$q$为奇数，$g \in A$为次数$n \geq 1$的无平方因子多项式，首项系数为$c$。$F(\sqrt g)$中地点的分裂被包含在一个函数中，
$$ L(u, g) = \sum_{a \text{ monic}} \left(\frac ga\right)u^{\deg a} = \prod_P \frac1{1 - \left(\frac gP\right)u^{\deg P}} . $$ {#eq:lpos-l}

::: proposition prop:lpos-zeta (L函数是一个多项式) {lean="none: Mathlib has no L-functions of characters of polynomial rings"}
1. $L(u, g)$是关于$u$的整系数多项式，次数不超过$n - 1$。
2. 如果$n$是偶数，则$1 - \chi(c)u$整除$L(u, g)$。
:::

::: proof
设$g = cg_1$，其中$g_1$是首一多项式，并设$a$是次数为$m$的首一多项式。若$a$和$g_1$没有公因式，则由@eq:lpos-constant和@cor:lpos-jacobi
$$ \left(\frac ga\right) = \chi(c)^m\left(\frac{g_1}a\right) = \chi(c)^m(-1)^{\frac{q - 1}2nm}\left(\frac a{g_1}\right) . $$ {#eq:lpos-flip}
若它们有公因式，则两边都是$0$。因此，$L(u, g)$中$u^m$的系数是$\pm S_m$，其中$S_m = \sum \left(\frac a{g_1}\right)$对次数为$m$的首一多项式$a$求和。

*第一部分.* 设$m \geq n$。模$g_1$的每个类中恰好有$q^{m - n}$个次数为$m$的首一多项式。因此$S_m$等于$q^{m - n}$乘以对所有模$g_1$的类$a$求和$\left(\frac a{g_1}\right)$。我们证明这个和$T$等于$0$。设$P$是$g_1$的一个素因子。由中国剩余定理，存在一个$b$，它在模$P$下不是平方，且模$\frac{g_1}P$等于$1$。这里我们用到了$g$是无平方因子的。于是$\left(\frac b{g_1}\right) = -1$。乘以$b$会置换模$g_1$的单位。所以$T = -T$，且$T = 0$。

*第二部分.* 设$n$为偶数。则@eq:lpos-flip中的符号为$\chi(c)^m$。因此对于$\varepsilon = \chi(c)$，我们有$L(\varepsilon, g) = \sum_{m < n} S_m$，这是对所有满足$\deg a < n$的首一$a$求和$\left(\frac a{g_1}\right)$。模$g_1$的每个非零类都可写成$c'a$，其中恰好有一个这样的$a$和一个$c' \in \mathbb{F}_q^\times$，且$\left(\frac{c'}{g_1}\right) = \chi(c')^n = 1$。所以$T = (q - 1)L(\varepsilon, g)$。因为$T = 0$，所以也有$L(\varepsilon, g) = 0$。
:::

在第二部分中，该因子属于地点$\infty$。由@prop:lpos-quadratic可知，$\infty$在$\chi(c) = 1$时分裂，在$\chi(c) = -1$时惰性。该因子会被欧拉乘积中$\infty$的因子抵消。

::: example ex:lpos-l-functions ($\mathbb{F}_3$上的两个L函数)
设$q = 3$。由第一部分可知，三次多项式$g$有$L(u, g) = 1 + a_1u + a_2u^2$。系数$a_1$是$\chi(g(x))$在$x \in \mathbb{F}_3$上的和，因为$\left(\frac g{t - x}\right) = \chi(g(x))$。系数$a_2$是九个多项式对应的和。其中六个是两个一次多项式的乘积，三个是不可约的。我们使用@ex:lpos-two-cubics中的符号。

- 对于$g_1 = t^3 - t$，所有一次多项式的符号都是$0$，次数为$2$的不可约多项式的符号是$1$。所以$L(u, g_1) = 1 + 3u^2$。
- 对于$g_2 = t^3 - t + 1$，一次多项式的符号是$1$，次数为$2$的多项式的符号是$-1$。所以$a_1 = 3$和$a_2 = 6 - 3 = 3$，以及$L(u, g_2) = 1 + 3u + 3u^2$。

零点在第一种情况下是$\pm\frac i{\sqrt3}$，在第二种情况下是$\frac{-3 \pm i\sqrt3}6$。四个零点的绝对值都是$\frac1{\sqrt3}$。
:::

系数$a_1$计算点数。方程$y^2 = g(x)$对每个$x$有$1 + \chi(g(x))$个解$y$。所以它在$\mathbb{F}_q^2$中有$q + a_1$个解：$g_1$有三个，$g_2$有六个。

四个零点都在同一个圆上，这并非偶然。Weil在1948年证明了这总是成立。

*此处陈述，未证明* [@weil1948b]。*设$g$为次数$n \geq 1$的无平方因子多项式。$L(u, g)$的每个零点$u$，若满足$u \neq \pm1$，则有$\lvert u \rvert = q^{-1/2}$。*

取$u = q^{-s}$时，这表示$\operatorname{Re}s = \frac12$。因此黎曼猜想在右栏中是一个定理。在@fig:lpos-zeta中，列出了许多$g$的零点。Weil的证明用了曲线$y^2 = g(x)$的几何。对于次数为$3$的多项式，@exr:lpos-weil-cubic从较弱的估计推出精确的半径。书[@rosen2002]给出了一个不需要曲面几何的证明。

::: figure fig:lpos-zeta {fig=t5-lpos-zeta width=0.95}
所有$\mathbb{F}_3$上次数为$3$（左）和次数为$5$（右）的首一无平方因子$g$的$L(u, g)$的零点。这样的多项式分别有$18$个和$162$个，许多有相同的L函数。所有零点都在半径为$3^{-1/2}$的圆上。虚线圆的半径为$1$。
:::

::: check chk:lpos-zeta
1. 求$q = 2$时的$N_3$和$N_4$，并列出次数为$3$的多项式。
2. 用@eq:lpos-count证明$q^n - 2q^{n/2} \leq nN_n \leq q^n$。特别地，对每个$n$，$N_n > 0$。
3. 计算$L(u, g)$（针对$g = t$）以及$g = c$（一个不是平方数的常数）。在第二种情形下，定义@eq:lpos-l是有意义的，但该命题并不适用。
:::
