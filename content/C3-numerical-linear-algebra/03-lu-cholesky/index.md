---
title: LU 分解、选主元与 Cholesky 分解
---

带部分选主元的高斯消元法是求解稠密线性方程组的各个库所采用的方法。它的向后误差受增长因子控制，而增长因子最大可达$2^{n - 1}$。在 C1 已经见过的 60 阶矩阵上，这个界被达到了；在双精度下，算出的解中有六个分量是 0，而正确答案中这些分量应为 1。然而在实际遇到的矩阵上，增长因子通常仍然很小，因此 LAPACK 默认按行选主元，除非用户要求更多。

::: figure fig:luc-growth-wilkinson {fig=c3-luc-growth-wilkinson width=0.9}
Wilkinson 矩阵$W_n$的增长因子随$n$的变化，采用以 10 的幂为刻度的对数坐标。部分选主元（带点标记）沿直线$2^{n - 1}$增长，并在$n = 54$时达到$1/u = 2^{53}$。车式选主元和完全选主元（灰色）对每个$n$的增长因子都是 2。
:::

@fig:luc-growth-wilkinson显示了这个界与其他策略之间的差距。本章把循环组织成块并使用 BLAS，比较三种选主元策略，并研究舒尔补。本章还讨论对称不定矩阵，用$O(n^{2})$次运算估计条件数，并用单精度因子改进解。程序位于`examples/C3/lu/`。

## 目标

学完本章后，你可以：

- 解释为什么 Wilkinson 矩阵能击败部分选主元，并证明它的增长因子是$2^{n - 1}$，而它的条件数是$n$；
- 把 LU 分解写成外积形式和分块算法形式，并用运算量与数据量之比解释为什么三级 BLAS 很快；
- 比较部分选主元、车式选主元和完全选主元的代价与增长因子；
- 用舒尔补计算行列式，并证明它保持正定性和对角占优性；
- 计算 LDLᵀ 分解，并说明为什么对称不定矩阵需要 2 阶主元；
- 用 Hager 方法估计$\lVert A^{-1} \rVert_1$，并证明它从不高估；
- 证明当$u_f \kappa(A)$较小时，使用低精度因子进行迭代修正会收敛，并对其进行测量。

## 预备知识

从A1部分，你需要掌握LU分解（@def:lu-factorization, @thm:lu, @alg:lu）、消元的代价（@prop:elimination-count）、三角矩阵的行列式、正定矩阵以及Cholesky分解（@thm:cholesky, @alg:cholesky）。从C1部分，你需要掌握部分主元、增长因子（@def:dls-growth-factor, @prop:dls-growth-bound）、完全主元、消元的后向误差（@thm:dls-wilkinson）以及Cholesky分解的后向误差（@thm:dls-cholesky-stable）、对角占优（@thm:dls-diagonal-dominance）和迭代精化（@thm:dls-refinement）。从第1章，你需要掌握矩阵的条件数，以及作为最大列和的1-范数（@sec:cond-matrix-norms）。从第2章，你需要掌握$\gamma_n$、单精度和半精度，以及混合精度（@sec:bks-precision）。
