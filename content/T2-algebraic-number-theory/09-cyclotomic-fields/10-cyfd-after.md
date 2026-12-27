---
title: 仿照 Kummer
---

库默尔的工作留下了一些问题，后来的数学家用更强大的工具给出了解答。本节介绍其中四个答案。这里不作任何证明，后续章节也不依赖本节内容。

## 理想类之间的关系

设$\mathfrak{p}$是$\mathbb{Q}(\zeta_n)$中一个不含$n$的素理想。对于剩余域中阶为$n$的特征，用同样的方式定义雅可比和。它们的素因子只有$\mathfrak{p}$的共轭。因此，每个雅可比和都给出一个由$\sigma_a(\mathfrak{p})$的共轭构成的乘积，并且这个乘积是主理想。对于$n = 3$，这就是@prop:cyfd-jacobi-prime。施蒂克尔贝格尔发现了普遍规律[@stickelberger1890]。我们在这里对素数指数陈述这一规律。

::: theorem thm:cyfd-stickelberger (施蒂克尔贝格尔，1890) {lean="none: the theorem of Stickelberger needs the factorization of Gauss sums in the field of the p-th and q-th roots of unity, which Mathlib does not have"}
设$p$为奇素数，设$\mathfrak{a}$为$\mathbb{Z}[\zeta_p]$的一个非零理想。对于每个满足$p \nmid b$的整数$b$，$b \geq 2$，理想
$$ \prod_{a=1}^{p-1}\sigma_a^{-1}(\mathfrak{a})^{\left\lfloor \frac{ab}{p} \right\rfloor} $$ {#eq:cyfd-stickelberger}
是主理想。
:::

**施蒂克尔贝格尔定理**的主要内容是高斯和的分解，@eq:cyfd-stickelberger是它的一个推论。这个定理与@thm:nrmd-stickelberger中关于判别式的定理不同。它的价值在于：对一切理想和一切$p$都成立，而不需要知道类群。

::: example ex:cyfd-stickelberger ($b = 2$的关系式)
当$b = 2$时，指数$\lfloor 2a/p \rfloor$在$a < p/2$时取$0$，在$a > p/2$时取$1$。对$p = 23$，设$\mathfrak{P}$是$2$上方的一个素理想。它的分解群是模$23$的平方剩余构成的群$H$。在$12, \dots, 22$这些数中，有$4$个平方数，即$12$、$13$、$16$和$18$，其余$7$个不是平方数。因此定理说明$\mathfrak{P}^4\bar{\mathfrak{P}}^7$是主理想。由于$\mathfrak{P}\bar{\mathfrak{P}} = (2)$，这说明$\bar{\mathfrak{P}}^3$是主理想。这就是@prop:cyfd-twenty-three中$3$阶。
:::

## 哪些类群是不规则的？

库默尔判据说，如果某个$B_k$的分子能被$p$整除，则$p$是不规则的。指标$k$包含更多信息。伽罗瓦群$(\mathbb{Z}/p\mathbb{Z})^\times$作用在阶为$1$或$p$的理想类上。这个类群是$\mathbb{F}_p$上的向量空间，并分解为若干部分$C_i$，在每一部分上$\sigma_a$的作用是乘以$a^i$。这里$i$按模$p - 1$取值。

::: theorem thm:cyfd-herbrand-ribet (赫尔布兰，1932；里贝特，1976) {lean="none: the theorem of Herbrand and Ribet needs the Galois representations attached to modular forms, which Mathlib does not have"}
设$k$为偶数，且$2 \leq k \leq p - 3$。则$C_{p-k} \neq 0$，当且仅当$p$整除$B_k$的分子。
:::

赫尔布兰证明了$C_{p-k} \neq 0$可推出整除性@herbrand1932。里贝特证明了逆命题@ribet1976。他利用模形式构造了$\mathbb{Q}(\zeta_p)$的一个非分歧扩张。对于$p = 37$，有$k = 32$，因此存在一个阶为$37$的类，使得$\sigma_a$对它的作用是乘以$a^5$。该定理在此不加证明地陈述。

## 卡塔兰方程

$8 = 2^3$和$9 = 3^2$是相差$1$的两个幂。卡塔兰猜想，不存在其他这样的数对@catalan1844。

::: theorem thm:cyfd-mihailescu (米哈伊莱斯库 2004) {lean="none: Mathlib does not have the theorem of Mihailescu, which proves the conjecture of Catalan"}
方程$x^m - y^n = 1$在整数$x, y > 0$和$m, n > 1$中只有解$3^2 - 2^3 = 1$。
:::

该证明使用了分圆域[@mihailescu2004]。像费马方程那样，我们做因式分解。对于奇素数$p$，方程$x^p - 1 = y^q$给出因式$x - \zeta_p^i$。新思想是使用诸如@eq:cyfd-stickelberger这样的关系。这些关系不依赖类群的假设就给出主理想，所以不需要正则性条件。我们陈述这个定理，但不给出证明。

## 费马大定理

对于不规则指数，库默尔等人的方法逐个证明了各个指数的情况，计算量越来越大，却没有得到对所有指数的证明。对所有指数的一般证明来自怀尔斯，其中一部分由泰勒和怀尔斯完成[@wiles1995；@taylorwiles1995]。它不使用分解@eq:cyfd-factor。它表明，如果$p \geq 5$有解，就会得到一个不可能存在的椭圆曲线。T4 中有概述。下表列出本手册证明了该定理的哪些部分。

| 指数 | 陈述 | 本处状态 |
|---|---|---|
| $4$ | 在$xyz \neq 0$时无解 | 在 T1 中证明 |
| $3$ | 当$xyz \neq 0$ | @thm:cyfd-three，已证明 |
| $p$为规则素数 | 当$p \nmid xyz$ | @thm:cyfd-first-case，已证明 |
| $p$为规则素数 | 当$xyz \neq 0$ | @thm:cyfd-regular-flt，已陈述 |
| 每个 $n \geq 3$ | 无解于 $xyz \neq 0$ | 已说明 |

分圆域理论并未止步于这一证明。当$k = 1, 2, 3, \dots$变化时，域$\mathbb{Q}(\zeta_{p^k})$的类群遵循共同的规律。华盛顿的书是这方面的一本入门读物[@washington1997]。

::: check chk:cyfd-after
1. 对$p = 5$和$b = 2$，写出@thm:cyfd-stickelberger中的理想。
2. 对于$p = 3$和$b = 2$，定理称哪个理想是主理想？
3. 根据@thm:cyfd-herbrand-ribet，当$p = 157$时，哪些类群$C_i$不为$0$？
:::
