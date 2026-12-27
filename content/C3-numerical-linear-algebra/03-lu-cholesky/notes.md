---
title: 补充阅读
---

## 历史

A.-L. Cholesky 是一位法国军官兼大地测量学家，他提出了用于测量平差正规方程的分解方法。Cholesky 在第一次世界大战中去世后，E. Benoit 于1924年发表了这个方法[@benoit1924]。A. Turing 在1948年将消去法描述为三角矩阵的分解，并研究了其舍入误差[@turing1948]。J. Wilkinson 利用增长因子证明了消去法的后向误差界，给出了完全主元选法的界@eq:luc-complete-bound，并使用矩阵$W_n$说明$2^{n - 1}$对部分主元选法是紧的[@wilkinson1961]。

曾有猜想：完全主元选法对实矩阵满足$\rho_n \le n$。N. Gould 通过数值优化找到了一个13阶的反例[@gould1991]，A. Edelman 对数据稍作修改后，在精确算术下证实了这一反例[@edelman1992]。鲁克主元选法的界于1997年被证明[@foster1997]。L. Trefethen 和 R. Schreiber 测量了随机矩阵的增长，发现增长率分别为$n^{2/3}$和$n^{1/2}$[@trefethenschreiber1990]。

J. Bunch 和 B. Parlett 在1971年使用2阶主元，并搜索整个活动块[@bunchparlett1971]。J. Bunch 和 L. Kaufman 将搜索限制在两列之内，并引入由@eq:luc-alpha得到的常数$\alpha$[@bunch1977]。C. Ashcraft、R. Grimes 和 J. Lewis 证明了 Bunch-Kaufman 主元选法中的因子$L$可能无界，并提出了有界的变体。LAPACK 现在在原始方法之外，还提供了鲁克变体[@ashcraft1998]。

等级1的BLAS于1979年出现[@lawson1979]，等级2的BLAS于1988年出现[@dongarra1988]，等级3的BLAS于1990年出现[@dongarra1990]。LAPACK 基于等级3运算构建，其中的分块LU分解就是@sec:luc-lu中的算法。W. Hager 在1984年提出了@sec:luc-estimate的估计[@hager1984，N. Higham 将其实现为LAPACK中使用的代码[@higham1988]。C. Moler 分析了使用扩展精度残差的迭代精化[@moler1967]。E. Carson 和 N. Higham 给出了三精度分析，使半精度因子的迭代精化成为可行[@carsonhigham2018]。

## 它去了哪里

第四章用正交变换取代消去法，正交变换无增长因子，但代价是原方法的两倍。第十一章完成对@sec:luc-refinement的叙述：用低精度因子预处理的GMRES法求解具有$u_f \kappa(A) > 1$的矩阵的修正方程。第十三章将不完全LU因子和不完全Cholesky因子作为预处理子，而@sec:luc-schur的Schur补则说明此类因子的存在条件。

## 其他书籍

N. Higham [@higham2002, Chapters 9 to 12 and 15] 完整论述了本章内容：LU分解及其增长因子、Cholesky分解与对称不定情形、迭代精化与条件估计。G. Golub 和 C. Van Loan [@golubvanloan2013] 第3章和第4章给出了循环顺序、分块算法以及对称分解及其代价。L. Trefethen 和 D. Bau [@trefethenbau1997] 第20至23讲简要介绍了LU分解、主元选择、消去法与Cholesky分解的稳定性，以及@fig:luc-growth-random的随机增长。
