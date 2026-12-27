---
title: T1中的高斯和与互反律
---

## 高斯和与互反律在 T1 中 {#sec:cycl-link-t1 link=T1}

本节把本章与数论卷联系起来，本书其余部分不依赖它。T1第4章用高斯和（@def:rcp-gauss-sum）证明了二次互反律（@thm:rcp-reciprocity）。从本章观点看，该证明是域$\mathbb{Q}(\zeta_p)$中的一次计算。

对奇素数$p$，T1中的勒让德符号$\left(\frac{a}{p}\right)$是@sec:cycl-quadratic的同态$\chi$。因此高斯和$g = \sum_a \left(\frac{a}{p}\right)\zeta_p^a$等于数$\tau = \eta_0 - \eta_1$，即@prop:cycl-quadratic-subfield。T1用多项式模$x^p - 1$证明了$g^2 = \left(\frac{-1}{p}\right)p$（@thm:rcp-gauss-sum-square）。这里同一恒等式表明，$\mathbb{Q}(\sqrt{p^*})$是$\mathbb{Q}(\zeta_p)$的二次子域。

接着，互反律比较了将奇素数$q \neq p$作用于$\tau$的两种方式。由@thm:cycl-galois-group的自同构$\sigma_q$得到
$$ \sigma_q(\tau) = \sum_a \chi(a)\zeta^{qa} = \chi(q)\sum_a \chi(qa)\zeta^{qa} = \chi(q)\tau . $$
所以$\sigma_q$固定$\sqrt{p^*}$当且仅当$q$是模$p$的平方。另一方面，取$q$次幂是模$q$的弗罗贝尼乌斯映射。T1把它写成$G(x)^q \equiv G(x^q) \pmod q$（@prop:rcp-frobenius-sum），即在$\mathbb{Z}[\zeta]$中有$\tau^q \equiv \sigma_q(\tau)$模$q$。另外$\tau^q = \tau(p^*)^{(q-1)/2}$，欧拉判别法（@thm:qres-euler-criterion）给出$(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right) \pmod q$。比较并消去$\tau$（因为$\tau^2 = p^*$与$q$互素，所以它在模$q$下可逆），
$$ \left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right) , $$
这就是一条线上的二次互反律。用本章的语言来说：自同构 $\sigma_q$，即 $q$ 的弗罗贝尼乌斯元，固定 $\sqrt{p^*}$ 当且仅当 $p^*$ 是模 $q$ 的平方，也就是当且仅当 $x^2 - p^*$ 模 $q$ 分裂。

T1也定义了分圆多项式（@def:cheb-cyclotomic），并证明了有无穷多个素数满足$\equiv 1 \pmod n$（@thm:cheb-primes-one-mod-n）。该证明就是@prop:cycl-primes-1-mod-n的证明。在T1中，$a$模$q$的阶就是乘法阶。@prop:cycl-primes-1-mod-n第1部分的证明说明，$a$模$\Phi_n(a)$的素因子$q \nmid n$的阶为$n$。
