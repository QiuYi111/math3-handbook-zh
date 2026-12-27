---
title: 补充阅读
---

## 历史

兰兰和本于1952年发表了CG方法[@hestenes1952]，该方法具有能量范数最小性、有限终止性，以及@exr:cgm-hestenes的2-范数下降。同年，兰茨[@lanczos1952]用他1950年论文中的过程[@lanczos1950]求解线性方程组，而@thm:cgm-lanczos-cg指出这两种方法本质上是同一个方法。相关多项式可追溯到切比雪夫[@chebyshev1854]。Kaniel[@kaniel1966]和Daniel[@daniel1967]在20世纪60年代证明了@cor:cgm-kappa-bound的界。

二十年间，CG被视为一种直接方法，但它在浮点运算中会失效。自20世纪70年代起，随着稀疏矩阵和预处理技术的发展，CG作为迭代方法的用途日益增多。C. C. Paige和M. A. Saunders于1975年提出了SYMMLQ和MINRES[@paige1975]，并于1982年提出了LSQR[@paige1982]。A. van der Sluis和H. A. van der Vorst于1986年借助Ritz值解释了超线性收敛[@vandersluisvandervorst1986]。A. Greenbaum于1989年证明了@thm:cgm-greenbaum[@greenbaum1989]。Z. Strakoš和P. Tichý[@strakostichy2002]表明，对@thm:cgm-error-estimate的估计在浮点运算中也成立。G. Meurant和Strakoš[@meurantstrakos2006]对整个领域作了综述。

## 它去了哪里

第13章通过预处理改变$\kappa$，这是CG在实际中的应用方式。@prop:cgm-steps随后计算预处理矩阵的迭代步数。在C4优化中，加速梯度法对光滑凸函数达到相同的收敛速率$\sqrt{\kappa}$，非线性CG将该方法推广到二次以外的情形。在C10中，CG和LSQR用于求解大规模最小二乘与正则化问题，其中停止步数起到正则化参数的作用。

## 其他书籍

Greenbaum[@greenbaum1997]严谨地证明了本章的界以及浮点运算结果。Liesen和Strakoš[@liesen2013]通过矩和高斯求积来展开CG。Saad[@saad2003]给出了算法及其多种变体。Björck[@bjorck1996]讨论了求解最小二乘问题的CGLS和LSQR。Golub和Van Loan[@golubvanloan2013]以及Trefethen和Bau[@trefethenbau1997]给出了较简要的论述，Higham[@higham2002]讨论了迭代方法的舍入误差。
