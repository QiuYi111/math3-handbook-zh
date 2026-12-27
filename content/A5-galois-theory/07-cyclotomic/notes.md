---
title: 补充阅读
---

## 历史

高斯@gauss1801以圆周分割一节作为《算术研究》的结尾。他证明了当$p$为素数时$\Phi_p$不可约，把根分组成周期，并借助一串次数较低的方程求出周期。当$p = 17$时，这串方程中的每个方程都是二次方程，由此得到了正十七边形，这是1796年发现的（@exr:cycl-gauss-17）。高斯指出，正$n$边形可构造，当且仅当$n$是2的幂乘以不同的费马素数。他只证明了充分性，旺策尔@wantzel1837于1837年证明必要性。里歇洛于1832年算出了257边形，赫尔墨斯花了约十年研究65537边形。

高斯的不可约性证明适用于素数。克罗内克于1854年证明$\Phi_n$对每个$n$都不可约，戴德金于1857年给出了通过模素数约化证明@sec:cycl-irreducible的论证。

库默尔@kummer1847研究了环$\mathbb{Z}[\zeta_p]$，希望把$x^p + y^p$分解为一次因式，从而证明费马大定理。当$p = 23$时，该环中元素的分解不唯一，他用理想素因子（@exr:cycl-kummer）恢复了唯一性。戴德金把这些理想素因子发展为A4中的理想。

克罗内克@kronecker1853于1853年陈述：每个$\mathbb{Q}$的阿贝尔扩张都包含在某个分圆域中。韦伯@weber1886于1886年发表了一个证明，希尔伯特于1896年给出了完整证明。克罗内克年轻时梦想用解析函数的特殊值，以同样的方式刻画其他域的扩张。对于虚二次域，用椭圆函数可以做到，这导致了类域论。

## 后续发展

第八章把$n$次根$\sqrt[n]{a}$添加到已经包含$\zeta_n$的域中，并得到循环伽罗瓦群。根式扩张分两层构造：一层是分圆扩张，由@thm:cycl-galois-group可知其为阿贝尔扩张；另一层是其上的Kummer扩张。第八章用它证明可根式求解的方程具有可解群，第九章再将其应用于五次方程。第十章把多项式模素数约化，以找出伽罗瓦群中的循环类型，正如$\Phi_n$的情形中@thm:cycl-mod-q所做的那样。第十二章把所有$\mathbb{Q}(\zeta_{p^k})$放进$\mathbb{Q}$的一个无限扩张中，其伽罗瓦群是$p$进整数的单位群。数论部分接着介绍$\mathbb{Z}[\zeta_n]$、其单位与理想。

`cyclotomic``cyclotomic`用A4中的整系数多项式`zpoly`构造$\Phi_n$。在 Mathlib@mathlib2026中，`Polynomial.cyclotomic n R`是环$R$上的$\Phi_n$。引理`Polynomial.prod_cyclotomic_eq_X_pow_sub_one`就是@prop:cycl-product。`Polynomial.cyclotomic.irreducible_rat`是@thm:cycl-irreducible，而`Polynomial.natDegree_cyclotomic`给出次数$\varphi(n)$。`CyclotomicField n ℚ`是这个域，类`IsCyclotomicExtension`断言：域由单位根生成。`IsCyclotomicExtension.Rat.galEquivZMod`是@thm:cycl-galois-group，而`IsPrimitiveRoot.autToPow`把$\sigma$映到指数$a$，其中满足$\sigma(\zeta) = \zeta^a$。`Nat.exists_prime_gt_modEq_one`是@prop:cycl-primes-1-mod-n的第2部分。Mathlib 没有高斯周期，也没有克罗内克—韦伯定理。

## 其他书籍

@dummitfoote2004的第13.6节和第14.5节内容相同：分圆多项式、它们的不可约性、伽罗瓦群，以及带周期的正十七边形。Ireland 和 Rosen@irelandrosen1990讲算术方面。他们的第6章用高斯和证明二次互反律，第13章研究环$\mathbb{Z}[\zeta_p]$及其中素数的分裂。Cox@cox2011全面讲解高斯周期与多边形的构造，并附有历史。
