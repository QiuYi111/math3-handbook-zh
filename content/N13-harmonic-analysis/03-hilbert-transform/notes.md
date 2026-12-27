---
title: 补充阅读
---

## 历史

矩阵$\frac{1}{i - j}$和$\frac{1}{i + j}$以希尔伯特命名，他研究了无穷多个变量的有界形式[@hilbert1906]。舒尔给出了二者有界的新证明，并证明$\pi$是$\frac{1}{i + j}$的最佳常数[@schur1911]。柯尔莫哥洛夫在1925年证明了共轭函数的弱型界[@kolmogorov1925]。他的证明是间接的：如果不存在这样的常数，那么适当选取的函数之和会与普里瓦洛夫定理矛盾，该定理说共轭函数在边界上几乎处处有极限。@exr:hht-kolmogorov-proof中用解析函数给出的证明是另一种证明。M. Riesz于1928年发表了他的定理，包括圆上的共轭函数和直线上的情形[@riesz1928]。他的证明用了解析函数的幂。Titchmarsh的著作对直线上的理论有完整阐述[@titchmarsh1937]。Cotlar不等式来自1955年[@cotlar1955]，指示函数的精确分布律由Stein和Weiss给出[@steinweiss1959】。Pichorides在1972年求出了Riesz定理的最佳常数[@pichorides1972]。

Rademacher[@rademacher1922]和Menshov[@menshov1923]证明了正交级数定理。1923年，柯尔莫哥洛夫构造了一个可积函数，其傅里叶级数几乎处处发散[@kolmogorov1923]。Carleson在1966年证明这种情况在$L^2$中不可能发生[@carleson1966]，Hunt把结果推广到$p > 1$[@hunt1968]。Fefferman[@fefferman1973]以及Lacey和Thiele[@laceythiele2000]给出了新的证明。

## 本章内容的去向

把函数分成好部分和坏部分、截断以及Cotlar不等式，在第4章对$\mathbb{R}^n$中的核再次出现。第5章利用$S_R$的界把频率分成二进块。在第7章，$H$把$L^\infty$映到有界平均振荡函数空间，从而完成@cor:hht-exponential的证明。第9章用权代替勒贝格测度。

## 其他书籍

@duoandikoetxea2001第三章和@grafakos2014第五节讨论了直线上的变换。@katznelson2004第三章讨论了圆上的共轭函数，@titchmarsh1937第五章采用经典方法讨论了希尔伯特变换。

Mathlib中没有希尔伯特变换[@mathlib2026]。它有缓增分布上的傅里叶乘子，因此可以在其中定义$L^2$上的算子。本章的定理不在其中。
