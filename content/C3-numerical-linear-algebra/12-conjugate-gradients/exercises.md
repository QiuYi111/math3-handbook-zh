---
title: 练习
---

::: exercise exr:cgm-hand {level=1}
设 $A = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}$ 和 $b = (1, 2)^{\mathsf T}$。

1. 手动执行@alg:cgm-cg两步。证明$\alpha_0 = 5/20$和$x_2 = (1/11, 7/11)^{\mathsf T}$。
2. 验证 $p_0^{\mathsf T} A p_1 = 0$。
3. 由@thm:cgm-lanczos-cg构造$J_2$，并将其特征值与$A$的特征值进行比较。
:::

::: exercise exr:cgm-sigma {level=1}
证明当$\kappa = 100$时$\sigma = 9/11$。求$1/T_1(\gamma)$，并与$2/(\sigma + \sigma^{-1})$比较。
:::

::: exercise exr:cgm-t3 {level=1}
证明 $T_3(x) = 4x^{3} - 3x$。求其在 $[-1, 1]$上的交替点，并依照 @fig:cgm-equioscillation将这些点映射到 $[1, 10]$。
:::

::: exercise exr:cgm-gamma {level=2}
由$T_k(\cosh t) = \cosh k t$可直接得出$1/T_k((\kappa + 1)/(\kappa - 1)) = 2/(\sigma^{k} + \sigma^{-k})$。
:::

::: exercise exr:cgm-steps-100 {level=2}
对于$\kappa = 100$和$\varepsilon = 10^{-6}$，证明@prop:cgm-steps要求80步，而$2\sigma^{k} \le \varepsilon$在$k = 73$时已经成立，在$k = 72$时不成立。
:::

::: exercise exr:cgm-outliers-m {level=2}
将@thm:cgm-outlier推广到$m$个大于$b$的特征值：证明它们最多需要$m$步。C1（@exr:itm-cg-cluster）得到过这个计数；这里我们给出证明。
:::

::: exercise exr:cgm-small-outlier {level=2}
设$\lambda_1 < a$，其余特征值位于$[a, b]$中。证明$\lVert e_k \rVert_A / \lVert e_0 \rVert_A \le \tfrac{b - \lambda_1}{\lambda_1} \cdot 2 \sigma_{b/a}^{k - 1}$，并估计多出的步数。
:::

::: exercise exr:cgm-cgnr {level=2}
由SVD可知$\kappa(A^{\mathsf T} A) = \kappa(A)^{2}$，CGNR的收敛速度为$1 - 2/(\kappa(A) + 1)$。
:::

::: exercise exr:cgm-conjugate {level=2}
证明方向$p_0, \dots, p_{k - 1}$与@alg:cgm-cg是共轭方向，使用证明@thm:cgm-lanczos-cg中的$P_k^{\mathsf T} A P_k = D_k$。证明共轭方向是线性无关的。
:::

::: exercise exr:cgm-stop {level=2}
证明@eq:cgm-stop。对于$A = \operatorname{diag}(1, 100)$和$e = A^{-1} r$，求单位向量$r$，使其分别满足$\lVert e \rVert_A = 1$和$\lVert e \rVert_A = 1/10$。
:::

::: exercise exr:cgm-minmax-unique {level=3}
由@thm:cgm-chebyshev-minmax中的零点计数证明唯一性，如同步骤2所示。令$\lvert p \rvert \le M$在$[a, b]$上成立，并证明$d = p^{*}_k - p$在$\{0\} \cup [a, b]$中有$k + 1$个零点，计重数。
:::

::: exercise exr:cgm-lanczos-cg {level=3}
证明@thm:cgm-lanczos-cg的第2部分以及第1部分中的符号。利用$v_{j + 1} = (-1)^j r_j / \lVert r_j \rVert$和@alg:cgm-cg中的递推关系，将$A v_{j + 1}$用$v_j, v_{j + 1}, v_{j + 2}$表示出来。
:::

::: exercise exr:cgm-error-estimate {level=3}
用高斯求积法证明@thm:cgm-error-estimate。证明$\lVert e_k \rVert_A^{2} = \lVert b \rVert^{2} \bigl( v_1^{\mathsf T} A^{-1} v_1 - e_1^{\mathsf T} J_k^{-1} e_1 \bigr)$，并证明$\lVert b \rVert^{2} e_1^{\mathsf T} J_k^{-1} e_1 = \sum_{j < k} \alpha_j \lVert r_j \rVert^{2}$。
:::

::: exercise exr:cgm-lsqr-cgls {level=3}
证明@eq:cgm-gkl给出正交归一的$u_j$和$v_j$，并满足关系@eq:cgm-gkl-relation。证明$B_k^{\mathsf T} B_k$是从$A^{\mathsf T} b$出发的$A^{\mathsf T} A$的Lanczos矩阵。
:::

::: exercise exr:cgm-hestenes {level=4 source=hestenes1952}
Hestenes和Stiefel证明了共轭梯度法的误差在2-范数下也减小：当$r_k \ne 0$时，$\lVert e_{k + 1} \rVert < \lVert e_k \rVert$。依照[@hestenes1952]证明这一点。
:::

::: exercise exr:cgm-greenbaum {level=4 source=greenbaum1989}
依照[@greenbaum1989]，证明扰动Lanczos递推的$k$步可以延拓为更大矩阵的精确Lanczos递推，该大矩阵的特征值接近$A$的特征值。由此推导@thm:cgm-greenbaum。
:::

::: exercise exr:cgm-compute {level=2 compute=true}
使用`examples/C3/cg`或你自己的程序。对$m = 15, 31, 63, 127, 255$的模型问题，在能量范数下运行CG直到$10^{-6}$，并在每一步检查@cor:cgm-kappa-bound的界。画出步数关于$m$的图，并与该界的步数比较。
:::

::: exercise exr:cgm-lean {level=2 lean=true}
在 Lean 和 Mathlib 中证明：次数不超过$n$的实多项式$P$，若在$[-1, 1]$上满足$\lvert P(x) \rvert \le 1$，则对$x \ge 1$有$P(x) \le T_n(x)$。使用`Polynomial.Chebyshev.eval_iterate_derivative_le_of_forall_abs_le_one`和$k = 0$。这正是@thm:cgm-chebyshev-minmax的唯一性证明中所用的不等式。
:::

## 讨论

- @cor:cgm-kappa-bound给出的界是$\kappa$所能给出的最好结果，而CG的步数往往是它的二分之一。如果要向计划做计算的人汇报，你会报告这个界，还是实测的步数？
- 浮点数中的CG法失去了其推导所依赖的性质，但仍能收敛。这说明什么关于精确算术中证明的意义？
