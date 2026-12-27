---
title: 补充阅读
---

## 历史

霍普夫在1927年一篇六页的论文中证明了一般算子的强最大值原理[@hopf1927b]。它只需要有界系数，其在环中的比较仍是通行的证明。他于1952年发表了关于法向导数的引理[@hopf1952]。伯恩斯坦1915年的定理指出，定义在整个平面上的极小图是平的[@bernstein1915]。

移动平面中的反射源自几何。Alexandrov 用它证明具有常平均曲率的闭嵌入曲面是球面[@alexandrov1962]。Serrin 在1971年把它引入微分方程。他证明了@exr:emx-serrin，它源自管道中液体流动的一个问题[@serrin1971]。Gidas、Ni 和 Nirenberg 在1979年证明了@thm:emx-moving-planes，并给出了许多其他情形[@gidas1979]。Berestycki 和 Nirenberg 用小域原理代替了对边界的研究[@berestyckinirenberg1991]。我们的证明遵循他们的做法。Coffman 找到了环域中非径向的解[@coffman1984]。

## 它去了哪里

在第六章，@prop:emx-bound的界去掉了 Schauder 估计中的$\sup |u|$项，由此得到$c \ge 0$的狄利克雷问题的解。第八章把@ex:emx-threshold中的数$\pi^2$换成$L$的主特征值：该特征值为正时，最大值原理恰好成立。第十章证明了一个最大值原理，其中$f$只通过它在$L^n$中的范数出现。第十一章中，边界上的比较函数给出拟线性方程解的梯度的界。

漂移能有多大？对于$n \ge 3$，@thm:emx-weak-solutions中的条件$b \in L^\infty$可以换成$b \in L^n(U)$。条件$b \in L^2(U)$还不够。设$n \ge 3$、$\kappa > n - 2$和$b = \kappa x / |x|^2$在单位球内。则$u = 1 - |x|^{\kappa - n + 2}$对$x \ne 0$满足$-\Delta u + b \cdot \nabla u = 0$。它属于$H_0^1(B_1)$，对$C_c^\infty(B_1)$中的检验函数是弱解，但它不是$0$。这里$|b| = \kappa / |x|$对所有$q < n$都属于$L^q$。

## 其他书籍

[@gilbargtrudinger2001, Chapter 3] 是非散度型算子的标准教材，其中有@exr:emx-cube的梯度界。使用同一检验函数的弱解原理见 [@gilbargtrudinger2001, Section 8.1]。弱解和强解原理见 [@evans2010, Section 6.4]，占了几页；其中的第 9.3 节和第 9.5 节讲了迭代法和移动平面法。韩青和林芳华的著作 [@hanlin2011, Chapter 2] 补充了许多先验估计，以及薄区域和小区域上的版本。

Mathlib 有全纯函数的最大模原理和一元函数的二阶导数判别法 [@mathlib2026]。撰写本文时，我们在那里没有找到椭圆算子的最大值原理。@exr:emx-lean-maximum是第一步。
