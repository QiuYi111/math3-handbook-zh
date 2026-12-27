---
title: 随机矩阵与ε-网
---

第1至4章的不等式每次只界定一个随机数。矩阵的范数是球面上的最大值。在本章中，我们对元素、行或边随机的矩阵来界定它。第一个工具是一个有限点集，它接近球面上的每个点。

@fig:rmn-opening比较了随机$m \times n$矩阵$A$的固定方向与所有方向。

::: figure fig:rmn-opening {fig=p8-rmn-opening width=1.0 panels=2}
一个元素为$1{,}000 \times 250$个随机符号的矩阵$A$。(a) $250$个独立随机单位向量$x$的长度$\lvert Ax \rvert$的直方图。(b) $250$个奇异值的直方图。虚线分别在$\sqrt m - \sqrt n$和$\sqrt m + \sqrt n$处，每个子图中的实线在$\sqrt m$处。
:::

一个大型随机$m \times n$矩阵，其元素独立、轻尾、方差为$1$、且$m \ge n$，那么它的所有奇异值都以接近$1$的概率落在从$\sqrt m - \sqrt n$到$\sqrt m + \sqrt n$的区间内或附近。所以高随机矩阵几乎以相同的因子改变所有长度。而表格中的噪声相对于信号很小，所以表格的特征向量能显示信号。

## 目标

学完本章后，你可以：

- 用体积和计数来界定覆盖数和打包数；
- 用一个网来限制随机矩阵的范数；
- 证明：一个随机矩阵，其各列独立，服从各向同性子高斯分布，几乎是一个等距变换。
- 通过解耦处理二次型，并应用Hanson-Wright不等式；
- 用间隙来界定特征向量的变化，并在网络中找到两组。
- 界定了平方高斯矩阵的逆；
- 计算最大奇异值和最小奇异值。

## 先决条件

第一章：@thm:sgv-equivalence，@prop:sgv-norm，@thm:sgv-hoeffding，@lem:sgv-product，@thm:sgv-bernstein。第二章：@thm:rvd-norm，@def:rvd-isotropic，@def:rvd-sub-gaussian，@thm:rvd-sphere。P1：@thm:union-bound，@thm:markov-inequality，@thm:chebyshev-inequality，@thm:hoeffding。P3：@prop:lind-gaussian-linear，@thm:cexp-conditional-jensen。A1 和 A2：@thm:svd，@thm:norm-sigma，@thm:spectral-real，@cor:man-weyl。N3：@def:cpt-epsilon-net。N6：@thm:fub-tonelli，@prop:lsp-jensen。

本章中，$\lvert x \rvert$表示欧几里得长度，$\lVert A \rVert$表示$A$的最大奇异值，$\lVert A \rVert_F$表示弗罗贝尼乌斯范数。一个$m \times n$矩阵的奇异值为$s_1(A) \ge \cdots \ge s_n(A)$。字母$C$和$c$是正的通用常数，可以在不同陈述之间改变。带下标的随机符号如$\varepsilon_1$所示；不带下标的$\varepsilon$是一个很小的数。

程序位于`examples/P8/matrices/`。
