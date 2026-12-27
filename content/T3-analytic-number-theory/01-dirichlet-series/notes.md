---
title: 补充阅读
---

## 史料

欧拉于1737年[@euler1737]发现了$\zeta(s)$的乘积形式和$\sum \frac1p$的散度。狄利克雷于1849年[@dirichlet1849]求出了$\tau(n)$的平均值，误差为$O(\sqrt x)$。梅滕斯于1874年[@mertens1874]证明了他关于素数和与素数乘积的定理。半平面内的收敛性归功于J. L. W. V. Jensen（1884年）[@jensen1884]，E. Cahen于1894年[@cahen1894]发展了该理论。朗道于1905年[@landau1905]证明了他的引理，并用它来证明切比雪夫关于素数$4n + 1$和$4n + 3$的一个断言。@exr:ands-turan中的证明归功于P. Turán（1934年）[@turan1934]。

## 它去了哪里

第二章继续把$\zeta(s)$延拓到临界带。第三章逆转@prop:ands-integral-formula：围道积分给出$A(x)$的主项，由此证明素数定理。第七章使用朗道关于积分的引理，第九章再次讨论除数问题。

## 其他书籍

@montgomeryvaughan2007的第1、2章包含本章的理论和更多习题。@davenport2000的第7章讨论素数上的求和，@titchmarsh1986的第1章讨论由$\zeta(s)$构成的级数，@hardyriesz1915讨论一般狄利克雷级数的收敛性。

Mathlib 包含本章的大部分内容@mathlib2026。它用`sum_mul_eq_sub_integral_mul`处理分部求和，用`LSeries_eq_mul_integral`处理@prop:ands-integral-formula，用`LSeries_injOn`处理@thm:ands-uniqueness。$\mu$和$\Lambda$的级数分别是`ArithmeticFunction.LSeries_zeta_mul_Lseries_moebius`和`ArithmeticFunction.LSeries_vonMangoldt_eq_deriv_riemannZeta_div`。朗道引理的一部分是`LSeries.positive_of_differentiable_of_eqOn`，其中`LSeries`是一个绝对收敛的和。我们没有找到$\sigma_c$，也没有找到梅滕斯定理。本章的一个 Lean 模块是`Math3/T3/Ch01DirichletSeries.lean`。
