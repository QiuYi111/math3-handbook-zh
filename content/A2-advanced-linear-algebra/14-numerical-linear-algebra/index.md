---
title: 数值线性代数与未来之路
---

没有程序能从特征多项式求出$1000 \times 1000$矩阵的特征值。高次多项式的根，只要系数最后一位有变化，就会移动很远；而且根据阿贝尔定理，不可能用有限步公式求出这些根。计算机上运行的方法是迭代法，只用乘法、旋转和反射，并且以浮点数计算。@fig:nla-opening展示了最常用的QR算法的运行过程。

::: figure fig:nla-opening {fig=a2-nla-opening width=0.95}
一个$6 \times 6$上Hessenberg矩阵$H_k$在完成$k$个QR步骤后的形式，其特征值为$32, 16, 8, 4, 2, 1$。深色方格表示较大的元素，虚线方格为次对角线元素。每一步将次对角线元素$(i + 1, i)$除以约$\lambda_i / \lambda_{i + 1} = 2$，因此$H_k$趋向于一个对角线上具有特征值的三角矩阵。
:::

本章是对这个领域的一次简短浏览，也是全书的结尾。我们先确定一个浮点运算模型，再看一个好的算法能保证什么：算出的答案，就是数据稍作改动后的精确答案。然后我们研究三类方法。QR算法求出稠密矩阵的全部特征值。Krylov方法只用乘积$Av$，因此适用于科学和工程中的大型稀疏矩阵。随机化方法只需少量随机样本，就能找出大型矩阵的主要部分。最后一节介绍A2之后还有哪些分卷。

## 目标

学完本章后，你可以：

- 叙述浮点算术的模型，并估计内积的舍入误差；
- 区分前向误差和后向误差，并根据后向误差和条件数评判一个算法的优劣。
- 将矩阵化为赫申伯格形式，并运行移位QR算法；
- 用Arnoldi方法和Lanczos方法构造Krylov子空间，并用共轭梯度法求解正定方程组，同时给出误差界；
- 通过随机抽样求大型矩阵的近似奇异值分解；
- 在读完A2之后，选择下一册书来阅读。

## 预备知识

从N1中，你需要掌握浮点数和舍入误差界$\operatorname{fl}(x) = x(1 + \delta)$、$\lvert \delta \rvert \le u$（@def:num-float、@prop:num-rounding、@rem:num-ieee）。从A1中，你需要掌握舍入误差和部分主元法，LU分解和QR分解（@alg:lu、@thm:qr），Householder反射（@def:householder-reflection、@alg:householder-qr），以及幂法（@alg:power-method、@prop:power-method）。你还需要正定矩阵（@def:positive-definite），以及奇异值分解和Eckart–Young定理（@thm:svd、@thm:eckart-young）。

从第13章中，你需要掌握算子范数、线性方程组的条件数和解的后向误差（@thm:man-perturbation、@prop:man-backward-error），以及特征值的交错性（@cor:man-interlacing）。
