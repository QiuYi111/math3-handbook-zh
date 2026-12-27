---
title: T1中的分圆多项式
---

## T1中的分圆多项式 {#sec:irrt-cyclotomic-link link=T1}

本节将本章与数论卷联系起来，书中其余部分并不依赖于此。T1第10章将分圆多项式$\Phi_n$定义为$x - \zeta$在所有本原$n$次单位根$\zeta$上的乘积（@def:cheb-cyclotomic）。该章证明了$x^n - 1 = \prod_{d \mid n} \Phi_d$，并说明$\Phi_n$的系数是整数。然后利用$\Phi_n(a)$的值的素因子来证明有无穷多个素数$p \equiv 1 \pmod n$（@thm:cheb-primes-one-mod-n）。T1从不讨论$\Phi_n$是否不可约，也不需要讨论。

本章通过平移$x \mapsto x + 1$后用艾森斯坦判别法（@prop:irrt-cyclotomic-prime）来证明$n = p$的不可约性。同样的平移对$n = p^k$也成立，因为$\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$（@exr:irrt-phi9）。对一般的$n$，多项式$\Phi_n$在$\mathbb{Q}$上仍不可约，但证明需要其他工具。当$n$有两个不同的奇素因子时，艾森斯坦判别法失效：此时$\Phi_n$对任何素数取模都不是$(x - a)^{\varphi(n)}$的常数倍，而经过平移后成为艾森斯坦多项式的多项式必须具有这一性质（@sec:irrt-eisenstein）。A5 证明每个$\Phi_n$都不可约。

模一个素数约化，可以清楚地看出T1的论证。设$q$是不整除$n$的素数，设$e$是$q$模$n$的阶，即使$q^e \equiv 1 \pmod n$成立的最小$e \geq 1$。

::: proposition prop:irrt-cyclotomic-mod-q (模 q 的分圆多项式)
设$q$是满足$q \nmid n$的素数，设$e$是$q$模$n$的阶。那么$\Phi_n$模$q$的每个不可约因式次数都是$e$。
:::

::: proof
首先，$x^n - 1$在$\mathbb{F}_q[x]$中没有平方因子。它的导数是$n x^{n-1}$，在$\mathbb{F}_q$中$n \neq 0$，并且只有$x$的幂能整除它，而$x$不能整除$x^n - 1$。因此@lem:irrt-squarefree成立。

设$g$是$\Phi_n$模$q$的一个首一不可约因式，次数为$d$，并设$\alpha$是$x$在域$K = \mathbb{F}_q[x]/(g)$中的类。则$\alpha^n = 1$。假设对$n$的某个因式$m < n$有$\alpha^m = 1$。则$g$整除$x^m - 1$，它是$\Phi_c$与$c \mid m$的乘积。所以$g$整除$\Phi_n$及某个满足$c \neq n$的$\Phi_c$，并且$g^2$整除$x^n - 1$，这是不可能的。因此$\alpha$在含$q^d - 1$个元素的群$K^\times$中的阶恰好是$n$，由拉格朗日定理$n \mid q^d - 1$。所以$e \mid d$。

反过来，$q^e \equiv 1 \pmod n$和$\alpha^n = 1$推出$\alpha^{q^e} = \alpha$。所以$g$整除$x^{q^e} - x$，再由@prop:irrt-frobenius-product得$d \mid e$。因此$d = e$。
:::

该包的测试对搜索较快的所有$n \leq 30$和素数$q < 50$验证该命题。例如，$\Phi_5 = x^4 + x^3 + x^2 + x + 1$模 2 不可约，因为 2 模 5 的阶为 4。它模 19 是两个二次因式的乘积，因为$19 \equiv -1$的阶为 2；模 11 是四个一次因式的乘积，因为$11 \equiv 1$。

现在T1主要步骤（@prop:cheb-cyclotomic-divisors）的后一半有了简短的证明。如果$q \mid \Phi_n(a)$且$q \nmid n$，那么$\Phi_n$模$q$有根$a$，所以它有一个一次因式，且$e = 1$。也就是说，$q \equiv 1 \pmod n$。该命题也解释了@sec:irrt-x4-plus-1，因为$x^4 + 1 = \Phi_8$。每个奇数$q$都满足$q^2 \equiv 1 \pmod 8$，所以$e$是 1 或 2，而$\Phi_8$模$q$从来不可约。情形$e = 1$就是$q \equiv 1 \pmod 8$，与@prop:irrt-x4-plus-1-roots一致。一般地，$\Phi_n$模$q$不可约当且仅当$e = \varphi(n)$，也就是$q$是模$n$的原根。这只有在模$n$的单位群是循环群时才能发生。

T1还记载了：$\Phi_n$的系数是$0$和$\pm 1$$n < 105$时，以及$\Phi_{105}$的系数是$-2$。@fig:irrt-cyclotomic-coeffs展示了这一点。本章的测试再次用包`zpoly`计算$\Phi_n$：将$x^n - 1$精确除以$\Phi_d$，其中$d \mid n$、$d < n$，并验证了这两个事实。

::: figure fig:irrt-cyclotomic-coeffs {fig=a4-irrt-cyclotomic-coeffs width=0.95}
分圆多项式的系数。左图：$\Phi_n$系数的最大绝对值，$n = 1, \dots, 105$。对每个$n < 105$它都是 1，对$n = 105 = 3 \cdot 5 \cdot 7$是 2。右图：次数为 48 的$\Phi_{105}$的 49 个系数，按列排列。两个系数$-2$位于$x^7$和$x^{41}$处。
:::
