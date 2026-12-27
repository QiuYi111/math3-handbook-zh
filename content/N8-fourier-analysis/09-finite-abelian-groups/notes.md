---
title: 补充阅读
---

## 历史

高斯早在计算机出现之前就发现了一种快速变换。他用拉丁文写的一篇论著论述了用余弦和正弦的和做插值，把一组等间距的值分成更小的组，再把结果合并。这篇论著写于约1805年，直到1866年才在高斯的文集[@gauss1866]中印出。[@heideman1984]介绍了这篇文献以及后来接近它的工作。库利和图基于1965年发表了他们那篇五页的论文[@cooley1965]。

狄利克雷于1837年证明了他关于算术级数中素数的定理[@dirichlet1837]。他用单位根写出特征，当时还没有群的一般概念。沃尔什于1923年引入了一组区间上的完备标准正交函数，这些函数在跳跃点以外只取$1$和$-1$[@walsh1923]。

## 延伸方向

第十章将圆、直线、整数和有限群纳入一个理论——庞特里亚金对偶性。第十一章回到$\mathbb{Z}/N\mathbb{Z}$，说明一个函数及其变换不可能同时仅有少数非零值。卷T3利用狄利克雷特征来研究素数，卷C6则使用快速变换来滤波和压缩信号。

## 其他书籍

[@steinshakarchi2003a, 第7和第8章] 讨论有限阿贝尔群，然后完整地证明了狄利克雷定理。[@levin2017] 是一本关于混合时间的书，[@higham2002, 第24章] 研究快速变换的舍入误差。

在数学库中，有限阿贝尔群的特征表示为`AddChar G ℂ`；对于$\mathbb{Z}/N\mathbb{Z}$，其与对偶群的同构是`AddChar.zmodAddEquiv`[@mathlib2026]。@thm:fagr-orthogonality是`AddChar.wInner_cWeight_eq_boole`，在@eq:fagr-dual-orthogonality中的特征上的和是`AddChar.sum_apply_eq_ite`，特征的基是`AddChar.complexBasis`。$\mathbb{Z}/N\mathbb{Z}$上的变换是`ZMod.dft`，由`ZMod.dft_apply`给出的普通和，其逆变换是`ZMod.invDFT_apply`。@thm:fagr-double-dual是`AddChar.doubleDualEquiv`。狄利克雷特征是`DirichletCharacter`，狄利克雷定理是`Nat.infinite_setOfPred_prime_and_eq_mod`。我们在数学库中没有找到快速变换，也没有找到沃尔什-哈达玛变换。本章对应的Lean模块将是`Math3/N8/Ch09FiniteAbelianGroups.lean`。
