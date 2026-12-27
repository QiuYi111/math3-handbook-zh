---
title: 练习
---

::: exercise exr:pcd-pcg-hand {level=1}
设 $A = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}$、$b = (1, 2)^{\mathsf T}$ 和 $M = \operatorname{diag}(A)$。

1. 用手算执行@alg:pcd-pcg的两步。证明$\alpha_0 = 19/23$和$x_2 = (1/11, 7/11)^{\mathsf T}$。
2. 验证$r_0^{\mathsf T} M^{-1} r_1 = 0$，如@prop:pcd-pcg所述。
:::

::: exercise exr:pcd-scaling-2x2 {level=1}
设 $A = \begin{pmatrix} 100 & 1 \\ 1 & 1 \end{pmatrix}$。证明 $\kappa(A) \approx 101.03$，且对 $D = \operatorname{diag}(A)$ 有 $\kappa(D^{-1/2} A D^{-1/2}) = 11/9 \approx 1.2222$。@thm:pcd-van-der-sluis 对 $A$ 的其他对角缩放有何说明？
:::

::: exercise exr:pcd-ic0-tridiagonal {level=1}
证明：对称正定三对角矩阵的IC(0)就是它的Cholesky分解。分解因子中哪些位置可能产生填充？
:::

::: exercise exr:pcd-breakdown {level=1}
按@alg:pcd-ic0计算矩阵@eq:pcd-breakdown的IC(0)，并验证主元$3$、$5/3$、$3/5$和$-5$。验证$(1, \sqrt{2}, 1, 0)^{\mathsf T}$是$A$的特征向量，对应特征值$3 - 2\sqrt{2} > 0$。
:::

::: exercise exr:pcd-three-eigenvalues {level=2}
设$n = 2$、$m = 1$、$A = I$和$B = (1, 0)$。写出@thm:pcd-saddle-three的$K$、$S$和$P$，并直接求出$P^{-1} K$的特征值。哪个特征向量对应特征值1？
:::

::: exercise exr:pcd-left-right {level=2}
1. 证明若$\lVert M^{-1} r_k \rVert \le \epsilon \lVert M^{-1} b \rVert$，则$\lVert r_k \rVert \le \kappa(M) \, \epsilon \lVert b \rVert$。
2. 设 $A = I$、$M = \operatorname{diag}(1, 2)$ 和 $b = (1, 1)^{\mathsf T}$。求使用左预处理和右预处理的第一步GMRES迭代，并说明它们不同。
:::

::: exercise exr:pcd-neumann {level=2}
设$A$按行严格对角占优，且对角元$D$为正，$D^{-1/2} A D^{-1/2} = I - B$。证明$\rho(B) < 1$，因此@prop:pcd-neumann适用。对于$p_2$，预条件子用$A$和$D$如何表示？
:::

::: exercise exr:pcd-spai-columns {level=2}
用你自己的话证明@prop:pcd-spai-columns。对于$A = \operatorname{tridiag}(-1, 2, -1)$以及$A$的稀疏模式，求一个内部列对应的$\lvert J_j \rvert$和$\lvert I_j \rvert$。
:::

::: exercise exr:pcd-split-symmetric {level=2}
设$A$和$M = C C^{\mathsf T}$为对称正定矩阵。证明$C^{-1} A C^{-\mathsf T}$是对称正定的，而$M^{-1} A$一般不对称。证明$M^{-1} A$在内积$\langle x, y \rangle_M = x^{\mathsf T} M y$下是自伴的。
:::

::: exercise exr:pcd-ilu1-diagonal {level=2}
对于按自然顺序排列的$m \times m$网格的5点矩阵，证明ILU(1)在$L$中添加一条位于偏移$m - 1$处的对角线，其中有$(m - 1)^{2}$个元素。验证$225 - 176 = 49$中@fig:pcd-ilu-pattern的数量。
:::

::: exercise exr:pcd-equivalence-proof {level=3}
证明@thm:pcd-equivalence无需对$M$进行因式分解：使用广义特征问题$A x = \lambda M x$以及一个$M$-正交归一的特征向量基。
:::

::: exercise exr:pcd-van-der-sluis {level=3}
证明@thm:pcd-van-der-sluis。证明中在哪一部分使用了$A$是正定的？在哪一部分使用了每一行至多有$q$个非零项？
:::

::: exercise exr:pcd-meijerink {level=3}
证明@thm:pcd-meijerink：对对角元为正的严格对角占优Z矩阵做ILU(0)时，只需证明每一步约化得到的矩阵仍严格对角占优。
:::

::: exercise exr:pcd-saddle-three {level=3}
证明@thm:pcd-saddle-three。然后改为令$P = \operatorname{diag}(A, -S)$，并说明$P^{-1} K$的特征值是1和$(1 \pm \sqrt{3} i)/2$。
:::

::: exercise exr:pcd-mic-order {level=4 source=gustafsson1978}
阅读古斯塔夫松对修正不完全因式分解的分析，概述为何@thm:pcd-mic中的扰动$c h^{2} \operatorname{diag}(A)$会给出$\kappa(M^{-1} A) = O(h^{-1})$。行和条件$L U e = A e$在哪里起作用？
:::

::: exercise exr:pcd-survey {level=4 source=benzi2002}
阅读本齐的预处理技术调查。选择两种本章未涉及的预处理器，例如因子化近似逆或多级ILU，并说明它们适用于哪些矩阵。
:::

::: exercise exr:pcd-compute {level=2 compute=true}
使用`examples/C3/precond`或你自己的程序。对模型问题，取$m = 15, 31, 63, 127$，$b$为全1向量，统计不使用预条件子、Jacobi、SSOR（取$\omega_{\mathrm{opt}}$）、IC(0)和MIC时，PCG达到$10^{-8}$所需的迭代步数。将每种方法的步数增长按$h^{-1}$拟合，并与@fig:pcd-kappa-h和@prop:cgm-steps比较。
:::

::: exercise exr:pcd-lean {level=2 lean=true}
在Lean中使用Mathlib，证明$\varphi = (1 + \sqrt{5})/2$满足$\varphi^{2} - \varphi - 1 = 0$，因此它是@thm:pcd-saddle-three中的特征值。使用`Real.sq_sqrt`和`ring`。
:::

## 讨论

- 一个预处理子若使迭代步数减半、每步成本加倍，就没有任何收益。你会在自己的机器上如何衡量这种收益？你会向同事报告什么？
- @thm:pcd-saddle-three需要精确的舒尔补，但没有人实际构造它。为什么这样一个理想的结果仍然值得了解？
