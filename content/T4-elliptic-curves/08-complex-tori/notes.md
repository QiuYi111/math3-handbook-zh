---
title: 补充阅读
---

## 历史

阿贝尔和雅可比把勒让德的椭圆积分倒了过来。阿贝尔在1827年对积分求逆，发现了具有两个独立周期的函数@abel1827b，这是@exr:ctor-abel1827b这一步。雅可比在《新基础》中用自己的 θ 函数建立了同样的理论@jacobi1829。艾森斯坦用后来以他命名的格级数构造出椭圆函数@eisenstein1847。魏尔斯特拉斯在柏林讲座中给出了函数$\wp$。每个定义在$\mathbb{C}$上的三次曲线都来自一个格，这一点@thm:ell-uniformization依赖于模函数$j$。

高斯在1799年就遇到 agm 和双纽线，注意到$M(\sqrt2, 1)$等于$\pi$除以双纽线常数$\varpi$。这种@sec:ctor-periods的算法是他首先提出来的。

## 它去了哪里

第9章把@thm:ctor-maps中的映射［即同源］当作曲线的有理映射来研究，适用于任意域。第10章研究带额外映射的格，其中$\tau$是虚二次的，$j(\tau)$是代数整数。第12章在 Birch 和 Swinnerton-Dyer 猜想中使用实周期$\Omega_E$，与第4章的调节子并列。

@prop:ctor-galois-torsion的伽罗瓦作用引出塞尔（Serre）的开放像定理（1972）。对$\mathbb{Q}$上没有复乘的曲线，除有限多个素数$\ell$外，$\rho_\ell$都是满射。

## 其他书籍

［@silverman2009，第 VI 章］更深入地讨论了本章内容。［@mckeanmoll1997］从函数一侧建立理论，包括 AGM 和模群。［@cremona1997，第3章］给出用于周期和椭圆对数的 AGM 算法。

在 Mathlib [@mathlib2026]中，`PeriodPair`是由一组基给出的格，而`PeriodPair.weierstrassP`和`PeriodPair.derivWeierstrassP`分别是$\wp$和$\wp'$。

## 链接

N5 第13章构造了$\wp$，并把环面看作一条曲线（@prop:ell-torus-curve）。N2 第14章参数化了旋转环面（@eq:surf-torus）。G3 第10章定义了亏格（@def:ggb-genus），最后一节用到了它。
