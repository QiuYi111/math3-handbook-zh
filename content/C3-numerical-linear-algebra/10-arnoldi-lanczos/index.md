---
title: Arnoldi方法与Lanczos方法
---

@fig:arn-opening展示了Lanczos过程如何用30步求出一个10,000阶稀疏矩阵谱的两端。

::: figure fig:arn-opening {fig=c3-arn-opening width=0.85}
图中是$100 \times 100$网格5点矩阵（$n = 10{,}000$）的Lanczos$k$步的Ritz值，取值$k = 1, \dots, 30$，初始向量的元素为伪随机数。谱填充在$[0.0019, 7.9981]$范围内，范围标在右侧。第30步后紧挨着的空心点表示幂法经过30次乘积后的Rayleigh商。
:::

A2 引入了Krylov子空间和Arnoldi关系。本章利用它们来求解大稀疏矩阵的几个特征值。Arnoldi过程构建Krylov子空间的一个正交基，Rayleigh-Ritz方法则将一个小矩阵的特征值作为近似值。对于对称矩阵，该小矩阵为三对角矩阵，递推关系包含三项，且该小矩阵构成一个高斯求积公式。切比雪夫多项式解释了为何谱的两端特征值最先被求出。在浮点运算中，Lanczos向量会失去正交性，Paige的理论说明了其原因。重启机制可保持存储空间较小。相关程序见`examples/C3/krylov/`。

## 目标

学完本章后，你可以：

- 运行Arnoldi过程，证明Arnoldi关系，并计算$k$步的计算代价；
- 计算Ritz值及其残差，并证明$H_k$的特征多项式是最佳首一多项式；
- 推导Lanczos递推关系，并把它理解为正交多项式的递推关系和高斯求积公式；
- 用切比雪夫多项式给出最大Ritz值的误差界，并解释为什么谱的两端最先收敛；
- 解释浮点运算中的正交性损失，并选择一种重正交化方法；
- 隐式重启Arnoldi过程，并通过平移反演求解内部特征值。

## 先决条件

来自A2：Krylov子空间（@def:nla-krylov-subspace）、Arnoldi关系（@prop:nla-arnoldi）、Hessenberg矩阵与QR步骤（@thm:nla-qr-step）。同样来自A2：Cayley-Hamilton定理（@thm:minp-cayley-hamilton），以及Courant-Fischer定理与Cauchy交错定理（@thm:man-courant-fischer、@cor:man-interlacing）。来自A1：Rayleigh商与Gram-Schmidt。来自C1：幂法及其收敛速度（@thm:evc-power-rate）、逆迭代。同样来自C1：正交多项式及其递推关系（@thm:bap-three-term）、高斯求积（@def:qdr-gauss）、切比雪夫多项式（@def:bap-chebyshev-t、@eq:bap-chebyshev-outside）、三对角矩阵与离散Laplacian算子（@prop:itm-laplacian-eigen）。
