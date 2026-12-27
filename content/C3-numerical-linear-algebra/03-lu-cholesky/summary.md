---
title: 本章小结
---

- 对矩阵$W_n$做部分选主元，得到增长因子$\rho_n = 2^{n - 1}$，尽管$\kappa_\infty(W_n) = n$；当$n = 60$时，用双精度计算出的解有六个错误的元素（@thm:luc-wilkinson-matrix，@fig:luc-wilkinson-solve）。这类矩阵在实践中很少见。
- LU 是一系列秩为一的更新（@eq:luc-outer）。分块算法大部分浮点运算集中在块矩阵乘法上，这些属于三级 BLAS，每浮点运算移动 $O(1/n)$ 个数，而不是 $O(1)$（@def:luc-blocked、@eq:luc-blocked、@def:luc-blas、@prop:luc-blas-ratio）。
- 完全选主元有$f(n)$的界@eq:luc-complete-bound，车选主元有$\rho_n \le 1.5 \, n^{\frac{3}{4} \ln n}$，部分选主元有$2^{n - 1}$（@def:luc-rook，@prop:luc-growth-order）。在随机矩阵上，增长因子要小得多，三种策略按增长因子从小到大排列为部分选主元、车选主元、完全选主元（@fig:luc-growth-random）。
- 舒尔补$S = A_{22} - A_{21} A_{11}^{-1} A_{12}$是经过$k$步消元后的活跃块。它给出$\det A = \det A_{11} \det S$，并保持正定性和严格对角占优（@def:luc-schur-complement、@prop:luc-schur-det、@thm:luc-schur-spd、@prop:luc-dominance-kept）。
- 一个对称不定矩阵具有因式分解 $P A P^{\mathsf T} = L D L^{\mathsf T}$，其中 $D$ 中的块阶数为 1 和 2。Bunch-Kaufman 选主元采用常数 $\alpha = (1 + \sqrt{17})/8$，每步最多搜索两列，并具有 $\rho_n \le 2.57^{n - 1}$（@def:luc-ldlt，@def:luc-bunch-kaufman，@eq:luc-alpha，@thm:luc-bunch-kaufman-growth）。
- 条件数估计器在$A$完成因式分解之后，用$O(n^{2})$次运算给出$\lVert A^{-1} \rVert$的一个下界。Hager 方法在 1-范数的单位球面上爬升一个凸函数，结果常常是精确的（@def:luc-condition-estimator，@alg:luc-hager，@thm:luc-hager）。
- 当 LU 因子以精度$u_f$计算、残差以精度$u$计算时，只要$u_f \kappa(A)$远小于 1，迭代精化就会收敛。它能达到在精度$u$下做向后稳定求解所达到的精度（@alg:luc-mixed-refinement，@thm:luc-mixed-refinement，@fig:luc-refinement）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $W_n$ | 阶数为$n$的矩阵：主对角线和最后一列的元素为 1，主对角线下方为$-1$，其余元素为 0 | @sec:luc-opening |
| $b$ | 分块算法的块大小 | @sec:luc-lu |
| $f(n)$ | 完全主元选法增长因子的威尔金森界限 | @sec:luc-pivoting |
| $S$ | 块$A_{11}$的舒尔补$A_{22} - A_{21} A_{11}^{-1} A_{12}$ | @sec:luc-schur |
| $\alpha$ | Bunch-Kaufman 选主元法中的常数$(1 + \sqrt{17})/8 \approx 0.6404$ | @sec:luc-symmetric |
| $\lambda$，$\sigma$ | Bunch-Kaufman 选主元法中，活动块第$k$列和第$r$列对角线以外的最大元素 | @sec:luc-symmetric |
| $\gamma$ | Hager 方法中$\lVert B \rVert_1$的估计值 | @sec:luc-estimate |
| $u_f$ | 因子计算所用精度的单位舍入误差 | @sec:luc-refinement |
