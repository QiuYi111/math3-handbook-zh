---
title: 练习
---

::: exercise exr:qra-unshifted-2x2 {level=1}
设$A$的两行分别为$(2, 1)$和$(1, 2)$。手算一次不带位移的QR步骤。元素$(2, 1)$缩小了多少倍？这与$\lambda_2 / \lambda_1$相比如何？
:::

::: exercise exr:qra-hessenberg-cost {level=1}
逐项计算@alg:qra-hessenberg中$n = 4$的浮点运算次数，并与$10 n^{3} / 3$比较。
:::

::: exercise exr:qra-block-complex {level=1}
当$b c < 0$时，求行$(a, b)$和$(c, a)$组成的块的特征值。这是LAPACK中$2 \times 2$块的标准形式。
:::

::: exercise exr:qra-tridiagonal-kept {level=2}
证明：带任意实位移的QR步骤仍保持对称三对角矩阵是对称三对角的。
:::

::: exercise exr:qra-rayleigh-fails {level=2}
证明 @prop:qra-rayleigh-fails。然后证明：每个对称 $2 \times 2$ 矩阵，若主对角线元素全为零，都是瑞利位移步骤的不动点。
:::

::: exercise exr:qra-first-column {level=2}
证明：对于上 Hessenberg 矩阵 $H$，$(H - \sigma_1 I)(H - \sigma_2 I)$ 的第一列至多有三个非零元；并且当 $H$ 为实矩阵且 $\sigma_2 = \bar\sigma_1$ 时，该列是实的。
:::

::: exercise exr:qra-interlace {level=2}
设 $d_1 < d_2$、$z_1 z_2 \ne 0$ 和 $\rho > 0$。直接证明 $\operatorname{diag}(d_1, d_2) + \rho z z^{\mathsf T}$ 的特征值满足 $d_1 < \lambda_1 < d_2 < \lambda_2$。当 $\rho < 0$ 时会发生什么？
:::

::: exercise exr:qra-cuppen-cost {level=2}
推导@eq:qra-cuppen-cost。若每次合并的成本为$r^{2}$而非$r^{3}$，计数会如何变化？
:::

::: exercise exr:qra-exact-shift {level=2}
设$H$未约简，$\lambda$为特征值。证明以移位$\lambda$进行一次QR步骤后得到$h'_{n, n - 1} = 0$和$h'_{nn} = \lambda$。
:::

::: exercise exr:qra-cyclic {level=2}
设$H$为阶数$n \ge 3$的循环移位矩阵，次对角线及$(1, n)$处为1。证明：利用@eq:qra-double-shift中各移位做一次弗朗西斯步骤，得到$H$只差符号。
:::

::: exercise exr:qra-implicit-q-proof {level=3}
证明 @thm:qra-implicit-q。然后找出$\operatorname{diag}(1, 1, 2)$化为 Hessenberg 形式的两个正交相似变换，它们有相同的首列，但结果不同。
:::

::: exercise exr:qra-rayleigh-quadratic-proof {level=3}
证明@thm:qra-rayleigh-quadratic。然后说明威尔金森移位也得到$\lvert h'_{n, n - 1} \rvert = O(\varepsilon^{2})$。
:::

::: exercise exr:qra-real-schur-proof {level=3}
证明@thm:qra-real-schur，并说明可以选取$2 \times 2$块，使得复数对按任意给定顺序出现。
:::

::: exercise exr:qra-secular-proof {level=3}
证明@thm:qra-secular，并由$D + \rho z z^{\mathsf T} - \lambda I$的行列式推导出@eq:qra-gu-eisenstat。
:::

::: exercise exr:qra-francis-kublanovskaya {level=4 source=francis1961}
阅读弗朗西斯[@francis1961; @francis1962]和库布拉诺夫斯卡娅[@kublanovskaya1962]的论文。他们各自是怎样得到QR算法的？弗朗西斯增加了什么使它切实可行？库布拉诺夫斯卡娅证明了什么收敛性结论？
:::

::: exercise exr:qra-wilkinson-global {level=4 source=wilkinson1968}
阅读威尔金森对@thm:qra-wilkinson-global的证明以及帕雷特在[@parlett1998, 第8章]中的版本。每一步中哪个量在减小？为何该论证对瑞利移位不成立？
:::

::: exercise exr:qra-laplacian {level=2 compute=true}
在 100 阶离散拉普拉斯矩阵上使用`examples/C3/hqr/`中的`Francis`、`SymmetricQR`和`DivideConquer`。将特征值与$2 - 2 \cos(k \pi / 101)$比较，并统计两种QR方法各自的迭代步数。
:::

::: exercise exr:qra-lean-trace {level=2 lean=true}
用 Lean 证明 $\operatorname{tr}(Q^{\mathsf T} A Q) = \operatorname{tr} A$ 对 $Q$ 在 `Matrix.orthogonalGroup` 中成立，使用 `Matrix.trace_mul_comm` 和 `Matrix.mem_orthogonalGroup_iff'`。因此，QR 算法保持迹不变。

```lean
import Mathlib

open Matrix

theorem qra_trace {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix n n ℝ) (Q : Matrix.orthogonalGroup n ℝ) :
    ((Q : Matrix n n ℝ)ᵀ * A * Q).trace = A.trace := by
  sorry
```
:::

## 讨论

- QR算法对非对称矩阵尚无全局收敛性的严格证明，然而每一套数值计算库都依赖它。是什么证据使其合理？
- 为什么要用 $O(n^{3})$ 的特征值方法求多项式的根，而不用牛顿法解 $p$？
- 对称三对角矩阵何时选用二分法、对称QR算法或分治法？
