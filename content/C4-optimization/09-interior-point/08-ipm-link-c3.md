---
title: 链接：内点法一步的线性代数
---

@sec:ipm-path-following和@sec:ipm-primal-dual中方法的每一步都要解一个阶数为$2n + m$的系统@eq:ipm-newton-system，而这几乎就是全部工作量。C3 求解这类系统。本节说明会出现哪些矩阵，以及如何利用它们的结构。后面的章节不依赖本节。

## 牛顿系统及其解 {#sec:ipm-link-newton-system link=C3}

### 牛顿系统的三种形式

@eq:ipm-newton-system的矩阵不对称，且大部分元素为零。经过两次消元，它被缩小。第三行给出$\Delta s = X^{-1}(r_c - S \Delta x)$，代入$D = X S^{-1}$后，第二行变成增广系统。
$$ \begin{bmatrix} -D^{-1} & A^{\mathsf T} \\ A & 0 \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta y \end{bmatrix} = \begin{bmatrix} r_d - X^{-1} r_c \\ r_p \end{bmatrix} . $$
它的矩阵是 C3 的负鞍点系统 @eq:pcd-saddle，具有正定块 $D^{-1}$ 和 $B = -A$。它有 $n$ 个负特征值和 $m$ 个正特征值，因此需要使用带对称主元的 $LDL^{\mathsf T}$ 分解（@def:luc-ldlt，@thm:luc-bunch-kaufman-growth）或不定矩阵的迭代方法。第一行给出 $\Delta x = D(A^{\mathsf T} \Delta y - r_d + X^{-1} r_c)$。将此式代入 $A \Delta x = r_p$ 得到正规方程。
$$ A D A^{\mathsf T} \Delta y = r_p - A S^{-1} (r_c - X r_d) . $$ {#eq:ipm-normal-equations}
矩阵$A D A^{\mathsf T}$是鞍点系统的舒尔补；当$A$的秩为$m$时（@thm:luc-schur-spd），它是正定的。本章的代码对它作 Cholesky 分解（@def:cholesky-factorization），然后求出$\Delta s$和$\Delta x$：

```go file=examples/C4/interior/primaldual.go region=normal-equations
u := make([]float64, n) // S⁻¹ (rc − X rd)
for j := range u {
    u[j] = (rc[j] - x[j]*rd[j]) / s[j]
}
r := mulVec(A, u)
for i := range r {
    r[i] = rp[i] - r[i]
}
dy = newton.CholSolve(L, r) // A D Aᵀ Δy = r
ds = mulTVec(A, dy)
dx = make([]float64, n)
for j := range ds {
    ds[j] = rd[j] - ds[j]               // Δs = rd − Aᵀ Δy
    dx[j] = (rc[j] - x[j]*ds[j]) / s[j] // Δx = S⁻¹ (rc − X Δs)
}
```

### 条件数

在线性规划的解附近，对每个$j$都有$x_j \to 0$或$s_j \to 0$，因此$D$的元素$x_j / s_j$趋于$0$或$\infty$。在饮食问题的最后一步，它们大约从$10^{-12}$变到$10^{12}$。尽管如此，那里$A D A^{\mathsf T}$的条件数只有$416$（`TestDiet`）。解$(1, 2)$是一个非退化顶点，$D$中恰好有$m = 3$个元素很大，即基本列对应的元素。因此$A D A^{\mathsf T}$接近$A_B D_B A_B^{\mathsf T}$，其中$A_B$是第 5 章中的非奇异基矩阵，进入其条件数的只有那些大元素之间的比值。在退化问题上，该矩阵的确会变得病态。这时计算出的$\Delta y$的误差主要落在无害的方向上，这些方法在实践中仍然收敛[@wright1997]。

### 稀疏性与成本

$A D A^{\mathsf T}$的零元素模式与$A A^{\mathsf T}$相同，对每个正的$D$都成立。因此，C3 的减少填充的排序和符号分解（@thm:spm-fill-path，@thm:spm-nested-dissection-grid）只需计算一次，之后每一步只按相同的模式重复数值分解。$A$中的一个稠密列会使$A A^{\mathsf T}$变稠密，代码会对这样的列单独处理。

单纯形法的一次主元变换更新基矩阵的一个分解，其代价远低于重新分解。内点法的每一步都需要对$A D A^{\mathsf T}$重新分解。单纯形法进行许多廉价的主元变换，通常是$m$的一个小倍数；内点法进行少量昂贵的步骤，在大多数问题上介于$10$和$50$之间。哪种方法更快取决于 Cholesky 因子的填充。

::: check chk:ipm-link-c3
对于@fig:ipm-short-step中在$x = (\frac12, \frac12)$、$y = -1$、$s = (2, 3)$处的问题，取$\sigma = 1$。计算$D$，即数$A D A^{\mathsf T}$，以及由@eq:ipm-normal-equations得到的步长。求出新的乘积$x_j s_j$。
:::
