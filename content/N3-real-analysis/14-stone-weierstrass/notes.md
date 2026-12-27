---
title: 补充阅读
---

## 历史

卡尔·魏尔斯特拉斯于1885年发表了他的逼近定理，分两部分刊登在柏林科学院的报告中@weierstrass1885。他用热方程的核$e^{-t^2/s}$对连续函数进行光滑化，如@exr:sw-heat所示，然后用其幂级数的部分和代替这个光滑函数。同一篇论文还证明了三角多项式逼近每个连续周期函数。随后出现了许多新的证明。亨利·勒贝格在其1898年的第一篇论文中，将该定理化简为单个函数$|x|$@lebesgue1898的情形。他用二项级数的部分和逼近$|x| = \sqrt{1 - (1 - x^2)}$，并用折线逼近每个连续函数，而折线是函数$|x - c|$的若干倍数之和。埃德蒙·兰道于1908年给出了@thm:sw-weierstrass的证明，使用了多项式核$(1 - t^2)^n$@landau1908。谢尔盖·伯恩斯坦于1912年给出了N1的证明，利用了抛硬币的大数定律@bernstein1912。艾伦·平库斯讲述了这些证明的历史@pinkus2000。

马歇尔·斯通于1937年在一篇关于紧空间上连续函数环的长文中发现了这个一般定理@stone1937。1948年，他发表了一个更简单、面向更广读者的证明@stone1948。其结构是@sec:sw-lattices和@sec:sw-theorem：逼近$|t|$，对最大值和最小值封闭，以及紧性论证。路易·德布兰热于1959年给出了一个不同思路的简短证明@debranges1959。它用到在代数上为零的测度，以及这类测度的凸集的极点，这些由N7提供。赫尔曼·闵茨于1914年证明了@exr:sw-muntz关于幂$x^{\lambda_k}$的定理，回答了伯恩斯坦提出的一个问题@muntz1914。

帕夫努季·切比雪夫于1854年开始研究最佳一致逼近，出处是一篇关于蒸汽机活塞杆连杆的论文@chebyshev1854。他求给定次数、首项系数为$1$、在区间上与零偏差最小的多项式，并找到了多项式$T_n$@prop:sw-chebyshev-minimal。他还发现了误差在极值点处交替的现象。对于所有连续函数，以@thm:sw-equioscillation形式给出的定理的完整证明直到20世纪初才出现。叶夫根尼·雷梅兹于1934年发表了交换算法@remez1934。在计算机时代，它成为计算函数库中基本函数的多项式和有理逼近的标准方法。

## 后续内容

N7 泛函分析用测度描述$C(K)$的对偶空间，并以德布兰热的风格将其用于稠密性证明。C1 数值分析用切比雪夫点做插值，并用切比雪夫级数和雷梅兹算法在浮点运算中逼近函数。

## 其他书籍

[@rudin1976, 第7章] 用兰道核证明魏尔斯特拉斯定理，如@sec:sw-weierstrass所述，然后证明斯通–魏尔斯特拉斯定理的实形式和复形式。[@trefethen2019] 讨论切比雪夫多项式、切比雪夫插值、最佳逼近和雷梅兹算法，并附有数值实验。[@pinkus2000] 综述1885年以来魏尔斯特拉斯定理的各种证明。在Mathlib中，一个集合上的多项式构成子代数`polynomialFunctions`，它们在区间上的稠密性是`polynomialFunctions_closure_eq_top'`，单个函数的情形是`exists_polynomial_near_of_continuousOn`，伯恩斯坦证明是`bernsteinApproximation_uniform`。子代数的闭包是`Subalgebra.topologicalClosure`，分离点由`Subalgebra.SeparatesPoints`表示。格的各步骤是`ContinuousMap.abs_mem_subalgebra_closure`、`ContinuousMap.sup_mem_subalgebra_closure`和`ContinuousMap.sublattice_closure_eq_top`。定理是`ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints`，复形式是`ContinuousMap.starSubalgebra_topologicalClosure_eq_top_of_separatesPoints`。三角多项式的稠密性是`span_fourier_closure_eq_top`，切比雪夫多项式是`Polynomial.Chebyshev.T`。Mathlib中没有@thm:sw-equioscillation的形式@mathlib2026。
