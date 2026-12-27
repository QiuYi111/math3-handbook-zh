---
title: 练习
---

::: exercise exr:cond-norms-by-hand {level=1}
设 $x = (2, -6, 3)$。

1. 计算 $\lVert x \rVert_1$、$\lVert x \rVert_2$ 和 $\lVert x \rVert_\infty$。
2. 对三个范数分别找出$x$的一个对偶向量，并分别验证$\lVert y \rVert_D = 1$和$y^* x = \lVert x \rVert$。
3. 证明对这个$x$，三个对偶向量各只有一个。修改$x$的一个元素，使 1-范数的对偶向量不唯一；再修改一个元素，使$\infty$-范数的对偶向量不唯一。
:::

::: exercise exr:cond-kappa-by-hand {level=1}
设 $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$。

1. 求 $A^{-1}$，并计算 $\kappa_1(A)$ 和 $\kappa_\infty(A)$。
2. $A$是对称且正定的。求其特征值，并证明$\kappa_2(A) = (7 + 3\sqrt5)/2 \approx 6.854$。
3. 验证$\kappa_2(A) \le \kappa_\infty(A)$是否与@eq:cond-two-norm-bound相符。
:::

::: exercise exr:cond-skeel-by-hand {level=1}
设$A$为@exr:cond-kappa-by-hand的矩阵。

1. 计算 $|A^{-1}| \, |A|$ 和 $\operatorname{cond}(A)$，并与 $\kappa_\infty(A)$ 比较。
2. 分别当$x = (1, 0)$和当$x = (1, -1)$时，计算$\operatorname{cond}(A, x)$。
3. 求@thm:cond-bauer-scaling的缩放$D$，并验证$\kappa_\infty(DA) = \operatorname{cond}(A)$。
:::

::: exercise exr:cond-distance-by-hand {level=1}
设$A$为@exr:cond-kappa-by-hand的矩阵。

1. 使用@thm:cond-gastinel-kahan，在$\infty$-范数下计算$\operatorname{dist}(A)$。
2. 仿照定理的证明，找出一个奇异矩阵$A + \Delta A$，满足$\lVert \Delta A \rVert_\infty = \operatorname{dist}(A)$。验证它的行列式为 0。
3. 计算 2-范数下的距离，并与 $\infty$-范数下的距离进行比较。
:::

::: exercise exr:cond-norm-equivalence {level=2}
1. 证明 $\lVert x \rVert_2 \le \lVert x \rVert_1 \le \sqrt n \, \lVert x \rVert_2$对 $x \in F^n$ 成立，并找出所有 $x$，使每个不等式都能取到等号。
2. 推导出 $\lVert A \rVert_2 / \sqrt n \le \lVert A \rVert_1 \le \sqrt n \, \lVert A \rVert_2$ 对于每一个 $n \times n$ 矩阵 $A$ 成立。
3. 证明 $\kappa_1(A)$ 和 $\kappa_2(A)$ 最多相差一个因子 $n$，$\kappa_2(A)$ 和 $\kappa_\infty(A)$ 也是如此。$\kappa_1(A)$ 和 $\kappa_\infty(A)$ 的因子是多少？因此，若一个矩阵在其中一个范数下是病态的，那么它在所有这些范数下都是病态的。
:::

::: exercise exr:cond-weighted-dual {level=2}
设$W$为可逆的$n \times n$矩阵，$1 \le p \le \infty$，共轭指数为$q$。

1. 证明 $\lVert x \rVert_W = \lVert W x \rVert_p$ 是 $F^n$ 上的一个范数。
2. 其对偶范数为$\lVert y \rVert_{W, D} = \lVert W^{-*} y \rVert_q$，其中$W^{-*}$是$W^*$的逆。
3. 求 $\lVert x \rVert = \max(|x_1 + x_2|, |x_1 - x_2|)$ 在 $\mathbb R^2$ 上的对偶范数。用一个更简单的公式来说明这个范数。
:::

::: exercise exr:cond-dual-one-inf {level=2}
由@def:cond-dual-norm直接证明，不依赖@thm:cond-holder，可得1-范数的对偶是$\infty$-范数，而$\infty$-范数的对偶是1-范数。

1. 对于1-范数，用$\max_i |y_i| \sum_i |x_i|$来界定$|y^* x|$，并选择一个合适的$k$，取$x = e_k$。
2. 对于$\infty$-范数，选择$x_i = y_i / |y_i|$，其中$y_i \ne 0$。
3. 利用第1部分及@lem:cond-rank-one，证明矩阵$ab^*$满足$\lVert ab^* \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty$。
:::

::: exercise exr:cond-frobenius {level=2}
1. 证明 Frobenius 范数不是 $n \ge 2$ 的算子范数，因为 $\lVert I \rVert_F = \sqrt n$。
2. 证明弗罗贝尼乌斯范数具有一致性。对$AB$的每个元素应用柯西-施瓦茨不等式。
3. 证明更紧的界限$\lVert AB \rVert_F \le \lVert A \rVert_2 \, \lVert B \rVert_F$。逐列进行计算。
:::

::: exercise exr:cond-kappa-two {level=2}
设$A$为一个可逆的$n \times n$矩阵，其奇异值为$\sigma_1 \ge \dots \ge \sigma_n > 0$。

1. 证明$\kappa_2(A) = \sigma_1 / \sigma_n$，并证明对酉矩阵$U$和$V$有$\kappa_2(UAV) = \kappa_2(A)$。
2. 证明 $\kappa_2(A^* A) = \kappa_2(A)^2$。
3. 对于$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$，从$\sigma_1^2 + \sigma_2^2 = \lVert A \rVert_F^2$和$\sigma_1 \sigma_2 = |\det A|$求出$\sigma_1$和$\sigma_2$，并计算$\kappa_2(A)$和$\kappa_2(A^* A)$。第四章将再次涉及最小二乘法中的这个平方。
:::

::: exercise exr:cond-schatten-two {level=2}
1. 证明：施特拉滕 2-范数是弗罗贝尼乌斯范数，施特拉滕 $\infty$-范数是 2-范数，Ky Fan $\nu$-范数是施特拉滕 1-范数。
2. 证明对于一个$2 \times 2$矩阵$A$，有$\lVert A \rVert_{S_1}^2 = \lVert A \rVert_F^2 + 2 |\det A|$。
3. 求@exr:cond-kappa-two在$p = 1, 2, \infty$时的三个 Schatten 范数，并验证$\lVert A \rVert_{S_\infty} \le \lVert A \rVert_{S_2} \le \lVert A \rVert_{S_1}$。
:::

::: exercise exr:cond-column-scaling {level=2}
@eq:cond-row-scaling指出，改变行的比例不会改变$\operatorname{cond}(A)$，改变列的比例则会改变它。设$A$为@exr:cond-kappa-by-hand和$D_t = \operatorname{diag}(1, t)$中的矩阵，其中$t > 0$。

1. 证明 $\operatorname{cond}(A D_t) = \max(3 + 2t, \, 3 + 4/t)$。
2. 证明当$t \to 0$和$t \to \infty$趋近于无穷大时，$\operatorname{cond}(A D_t)$趋于无穷大，且其最小值为$3 + 2\sqrt2 \approx 5.83$，出现在$t = \sqrt2$处。
3. 改变列的比例，相当于改变$x$的单位。说明为什么$\operatorname{cond}(A D_t)$衡量的是新单位下的误差。
:::

::: exercise exr:cond-residual {level=2}
设 $Ax = b$与 $b \ne 0$，设 $\hat x$为近似解，其残差为 $r = b - A \hat x$。

1. 证明 $\lVert \hat x - x \rVert / \lVert x \rVert \le \kappa(A) \, \lVert r \rVert / \lVert b \rVert$。
2. 对于@eq:cond-opening-inverse中的矩阵，取$b = (2, 2 + \delta)$和$\hat x = (2, 0)$，计算$\infty$-范数下的残差。证明残差很小，而误差却很大。
3. 一个小的残差本身并不能说明$\hat x$是准确的。
:::

::: exercise exr:cond-dual-operator {level=3}
给定一个关于$F^n$的范数和一个关于$F^m$的范数，其对偶范数为$\lVert \cdot \rVert_D$。设$A$为一个$m \times n$矩阵。

1. 证明 $|y^* A x| \le \lVert A \rVert \, \lVert x \rVert \, \lVert y \rVert_D$ 对于 $x \in F^n$ 和 $y \in F^m$。
2. 使用@prop:cond-dual-dual证明$\lVert A \rVert = \max \{ |y^* A x| : \lVert x \rVert = 1, \lVert y \rVert_D = 1 \}$。
3. 推导：从$F^m$到$F^n$的算子范数，把$A^*$从$\lVert \cdot \rVert_D$映到$\lVert \cdot \rVert_D$上，等于$\lVert A \rVert$。为什么这能推出$\lVert A^* \rVert_1 = \lVert A \rVert_\infty$？
:::

::: exercise exr:cond-unitarily-bounds {level=3}
设$\lVert \cdot \rVert$是$m \times n$矩阵上的酉不变范数，并已缩放，使$\lVert E_{11} \rVert = 1$，其中$E_{11}$在$(1, 1)$位置有一个元素1。

1. 证明：对$\mathbb R^\nu$上的范数$g$，有$\lVert A \rVert = g(\sigma_1, \dots, \sigma_\nu)$成立；并且$g$满足绝对性，任意置换它的参数后值不变。
2. 使用@prop:cond-absolute-monotone证明$\lVert A \rVert \ge \sigma_1 = \lVert A \rVert_2$。
3. 利用三角不等式证明 $\lVert A \rVert \le \sigma_1 + \dots + \sigma_\nu = \lVert A \rVert_{S_1}$。
:::

::: exercise exr:cond-p-monotone {level=3}
设 $x \in F^n$ 和 $1 \le p \le r \le \infty$。

1. 证明 $\lVert x \rVert_r \le \lVert x \rVert_p$。将 $x$按比例缩放，使得 $\lVert x \rVert_p = 1$成立，并将 $|x_i|^r$与 $|x_i|^p$进行比较。
2. 将@thm:cond-holder应用于具有分量$|x_i|^p$和$1$的向量，指数为$r/p$，并证明$\lVert x \rVert_p \le n^{1/p - 1/r} \lVert x \rVert_r$。
3. 推导出 $\lVert x \rVert_p \to \lVert x \rVert_\infty$ 等于 $p \to \infty$，并解释 @fig:cond-unit-balls 中的嵌套单位球。
:::

::: exercise exr:cond-componentwise-sharp {level=3}
本题说明$\operatorname{cond}(A, x)$在@eq:cond-componentwise中一阶成立。设$A$为实数，$Ax = b$，$\Delta b = 0$。设$A^{-1}$的元素为$\xi_{jk}$，并设$|A^{-1}| \, |A| \, |x|$中元素$i$为最大者。

1. 设 $\Delta A = -\varepsilon D_1 |A| D_2$，其中 $D_1 = \operatorname{diag}(\operatorname{sign} \xi_{i1}, \dots, \operatorname{sign} \xi_{in})$ 和 $D_2 = \operatorname{diag}(\operatorname{sign} x_1, \dots, \operatorname{sign} x_n)$。证明 $|\Delta A| \le \varepsilon |A|$。
2. 证明$\Delta x = -A^{-1} \Delta A \, x + O(\varepsilon^2)$，且$-A^{-1} \Delta A \, x$的第$i$个元素为$\varepsilon \big( |A^{-1}| \, |A| \, |x| \big)_i$。
3. 得出 $\lVert \Delta x \rVert_\infty / \lVert x \rVert_\infty \ge \varepsilon \operatorname{cond}(A, x) - O(\varepsilon^2)$。
:::

::: exercise exr:cond-dual-unique {level=3}
1. 设 $1 < p < \infty$。证明杨不等式 @eq:cond-young 仅在 $a^p = b^q$ 时取等号。
2. 推导：每个$x \ne 0$在$p$-范数下恰好有一个对偶向量，即@thm:cond-holder的证明中的向量除以$\lVert x \rVert_p^{p - 1}$。
3. 求$x = (1, 1)$在$\infty$-范数下的所有对偶向量，以及$x = (1, 0)$在1-范数下的所有对偶向量。说明这些结果与@fig:cond-unit-balls中单位球的顶点和边有何联系。
:::

::: exercise exr:cond-trace-inequality {level=4 source=hornjohnson2013}
证明冯·诺依曼迹不等式@eq:cond-trace-inequality。一种方法是把它化归为双随机矩阵：写出$A = U \Sigma_A V^*$和$B = X \Sigma_B Y^*$，并利用酉矩阵$W = U^* X$和$Z = Y^* V$，把$|\operatorname{tr}(A^* B)|$界定为不超过$\sum_{i,j} |w_{ij}| \, |z_{ji}| \, \sigma_i(A) \sigma_j(B)$。然后像霍恩和约翰逊那样，应用伯克霍夫关于双随机矩阵的定理。推导施特恩范数的三角不等式。
:::

::: exercise exr:cond-turing {level=4 source=turing1948}
图灵对一个$n \times n$矩阵定义了两种条件数，其逆为$B = A^{-1}$：$N$-条件数$\lVert A \rVert_F \lVert B \rVert_F / n$和$M$-条件数$n \max_{ij} |a_{ij}| \max_{ij} |b_{ij}|$。

1. 证明两者均位于$\kappa_2(A)/n$与$n \kappa_2(A)$之间，且$N$-条件数至多为$\kappa_2(A)$。
2. 计算$H_2$的这两个条件数，@eq:cond-hilbert-two，并与$\kappa_2(H_2) \approx 19.3$比较。
3. 证明这两个数都至少是1，且$N$对$I$的条件数为1。然后阅读图灵论文中这些数以及“条件数”这一名称出现的那部分。
:::

::: exercise exr:cond-hilbert-compute {level=2 compute=true}
使用包`examples/C3/norms`中的`Hilbert`、`HilbertKappaInf`和`KappaInf`，以及包`examples/C3/mat`中的`Factor`和`Solve`。对于$n = 2, \dots, 13$，令$e = (1, \dots, 1)$和$b = H_n e$，以双精度计算。

1. 用部分主元 LU 分解求解$H_n \hat x = b$，并输出$\lVert \hat x - e \rVert_\infty$、相对残差$\lVert b - H_n \hat x \rVert_\infty / \lVert b \rVert_\infty$和$u \kappa_\infty(H_n)$。
2. 输出`KappaInf`（在双精度下计算$\kappa_\infty(H_n)$）与精确值之间的相对误差。
3. 说明为什么残差始终接近$u$，而误差随$\kappa_\infty(H_n)$增长。在哪个$n$时，$\hat x$的各位数字都不正确？
:::

::: exercise exr:cond-lean-hilbert {level=2 lean=true}
在 Lean 中验证@eq:cond-hilbert-two，范围是$\mathbb Q$。先逐元素证明$K_2 H_2 = I$，再用`Matrix.inv_eq_left_inv`推出$H_2^{-1} = K_2$。最后一条断言是$|H_2|$和$|K_2|$最大行和的乘积。

```lean
import Mathlib

open Matrix

def H₂ : Matrix (Fin 2) (Fin 2) ℚ := !![1, 1/2; 1/2, 1/3]

def K₂ : Matrix (Fin 2) (Fin 2) ℚ := !![4, -6; -6, 12]

theorem K₂_mul_H₂ : K₂ * H₂ = 1 := by
  sorry

theorem inv_H₂ : H₂⁻¹ = K₂ := by
  sorry

theorem kappa_inf_H₂ :
    max (|(1 : ℚ)| + |1/2|) (|(1/2 : ℚ)| + |1/3|) * max (|(4 : ℚ)| + |-6|) (|(-6 : ℚ)| + |12|) = 27 := by
  sorry
```
:::

## 讨论

- 一位同事说：“我的矩阵行列式为$10^{-20}$，所以它接近奇异。” 请结合$A = 10^{-1} I$且阶为20的矩阵、@thm:cond-gastinel-kahan和@eq:cond-kappa进行讨论。
- $\kappa(A)$是矩阵的性质，还是问题的性质？请结合@prop:cond-matvec、@sec:cond-componentwise中的逐元素数以及@fig:cond-scaling的缩放进行讨论。
- 经验法则@eq:cond-rule-of-thumb指出，我们会损失大约$\log_{10} \kappa(A)$位数字。这种情况何时过于悲观，何时又过于乐观？
- 小项目：编写一个 Go 程序，通过一次 LU 分解来估算 $\kappa_1(A)$，而无需形成 $A^{-1}$。对几个精心选取的向量 $c$求解 $A z = y$ 和 $A^{\mathsf T} y = c$，并将估算结果与希尔伯特矩阵和范德蒙德矩阵的精确值进行比较（矩阵阶数为 @sec:cond-pictures）。第 3 章介绍了 Hager 和 Higham 的方法。
