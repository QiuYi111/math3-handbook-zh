---
title: 练习
---

::: exercise exr:prox-abs-values {level=1}
计算 $\operatorname{prox}_{\lambda f}$ 在 $f(x) = \lvert x \rvert$ 和 $\lambda = 1$ 中于 $v = 3$、$0.5$ 和 $-2$ 的值。通过 @eq:prox-characterization 验证每个答案。
:::

::: exercise exr:prox-max-subgradient {level=1}
设$f(x) = \max(x, 2x - 1)$，定义在$\mathbb{R}$上。由@def:cvxf-subgradient求$\partial f(1)$，并求$\partial f(0)$和$\partial f(2)$。$f$有极小值点吗？
:::

::: exercise exr:prox-ista-identity {level=1}
设$A = I$、$b = (3, 0.5, -2)$和$\lambda = 1$在@eq:prox-lasso中。证明从任意$x_0$出发，经一步@eq:prox-ista得到$S_\lambda(b)$，且该点满足lasso问题。一元lasso问题$\frac12 (x - 3)^2 + \lvert x \rvert$的解是什么？
:::

::: exercise exr:prox-ball-box {level=2}
用@prop:prox-indicator-projection计算$\operatorname{prox}_{\lambda \iota_C}$在盒子$C = \{ x : l \le x \le u \}$和球$C = \{ x : \lVert x \rVert \le r \}$上的值。用@eq:prox-characterization检验球的公式。答案为什么与$\lambda$无关？
:::

::: exercise exr:prox-quadratic-forms {level=2}
计算$\lambda f$的近端算子：

1. $f(x) = \frac{\mu}{2} \lVert x \rVert^2$与$\mu > 0$；
2. $f(x) = \frac12 \lVert Ax - b \rVert^2$，由@eq:prox-quadratic给出。为什么一个 Cholesky 分解就够用于所有$v$？
3. 设$f(x) = \lvert x \rvert + \frac{\mu}{2} x^2$，定义在$\mathbb{R}$上，这是弹性网的惩罚项。证明$\operatorname{prox}_{\lambda f}(v) = S_\lambda(v)/(1 + \lambda \mu)$。
:::

::: exercise exr:prox-envelope-interval {level=2}
直接推导@eq:prox-huber：在$x > 0$、$x < 0$和$x = 0$上最小化$\lvert x \rvert + (x - v)^2/(2\lambda)$，并进行比较。然后令$C = [-1, 1]$。证明$M_{\lambda \iota_C}(v) = \frac{1}{2\lambda} \operatorname{dist}(v, C)^2$并计算其导数。对于$\lambda = 1$，通过@eq:prox-huber证明$M_{\lvert \cdot \rvert}(v) + M_{\iota_C}(v) = \frac12 v^2$。这个恒等式使用了哪一对共轭函数？
:::

::: exercise exr:prox-lasso-orthonormal {level=2}
设$A$的列$a_j$是正交归一的。证明 Lasso@eq:prox-lasso的解是$S_\lambda(A^{\mathsf T} b)$。由此推出这个$A$的@prop:prox-lasso-zero，并证明随$\lambda$减小，各项按$\lvert a_j^{\mathsf T} b \rvert$的大小顺序进入解。对一般的$A$，由最优性条件$A^{\mathsf T}(b - Ax) \in \lambda \partial \lVert x \rVert_1$证明@prop:prox-lasso-zero。@fig:prox-lasso-path中的列不是正交归一的。那里哪一项最先进入，为什么？
:::

::: exercise exr:prox-interval-firm {level=2}
证明到区间$[a, b]$上的投影$x \mapsto \max(a, \min(b, x))$单调不减，斜率至多为 $1$。由此推出它是坚定非扩张的。映射$I - P$也是坚定非扩张的吗？
:::

::: exercise exr:prox-l1-decomposition {level=2}
证明$f(x) = \lVert x \rVert_1$的共轭是盒子$\{ y : \lVert y \rVert_\infty \le 1 \}$的指示函数。逐项验证@eq:prox-moreau-decomposition对这个$f$的每个分量成立，并推出$v - S_\lambda(v)$是$v$到盒子$\{ y : \lVert y \rVert_\infty \le \lambda \}$的投影。
:::

::: exercise exr:prox-subgradient-rate-proof {level=3}
证明 @thm:prox-subgradient-rate。
:::

::: exercise exr:prox-firmly-nonexpansive-proof {level=3}
证明 @thm:prox-firmly-nonexpansive。
:::

::: exercise exr:prox-moreau-smooth-proof {level=3}
证明 @thm:prox-moreau-smooth。
:::

::: exercise exr:prox-gradient-rate-proof {level=3}
证明@thm:prox-gradient-rate。
:::

::: exercise exr:prox-moreau-paper {level=4 source=moreau1965}
J.-J. Moreau 在希尔伯特空间中引入了近端算子与包络 [@moreau1965]。

1. 设$K$为一个闭凸锥，$K^\circ = \{ y : \langle y, x \rangle \le 0 \text{ for all } x \in K \}$为其对偶锥。证明$\iota_K$的共轭是$\iota_{K^\circ}$。由@eq:prox-moreau-decomposition推得$v = P_K(v) + P_{K^\circ}(v)$，并证明这两部分互相正交。
2. 证明对每一个$v$都成立$M_f(v) + M_{f^*}(v) = \frac12 \lVert v \rVert^2$。
3. 将第 1 部分应用于所有分量非负的向量构成的锥。
:::

::: exercise exr:prox-point-paper {level=4 source=rockafellar1976}
R. T. Rockafellar 研究了近端点法，包括步长 $x_{k+1} = \operatorname{prox}_{\lambda_k f}(x_k)$（其中$\lambda_k > 0$）和带误差的情形 [@rockafellar1976]。

1. 使用@eq:prox-basic与光滑部分$0$来证明$f(x_k) - f^* \le \lVert x_0 - x^* \rVert^2 / (2 \sum_{j<k} \lambda_j)$。
2. 每一步计算都会产生误差：$\lVert x_{k+1} - \operatorname{prox}_{\lambda_k f}(x_k) \rVert \le \varepsilon_k$与$\sum_k \varepsilon_k < \infty$。证明迭代值保持有界。
3. Rockafellar 把该方法用于约束问题的对偶问题。它在第 9 章对应哪种方法？
:::

::: exercise exr:prox-lasso-counts {level=2 compute=true}
构建@sec:prox-fista的 Lasso：$A$的大小为$50 \times 200$，$10$的$x^\circ$个分量取$\pm 1$，且$\lambda = 0.1 \lambda_{\max}$。从$x_0 = 0$出发，达到$F(x_k) - F^* \le 10^{-6}$所需的迭代步数：分别统计使用$1/L$的 ISTA、从$L_0 = 1$回溯（$\eta = 2$）的 ISTA、FISTA 和带重启的 FISTA。再对 ISTA、FISTA 和带重启的 FISTA 取$\lambda = 0.05 \lambda_{\max}$和$0.2 \lambda_{\max}$重复。步数如何变化，为什么？
:::

::: exercise exr:prox-consensus-rho {level=2 compute=true}
对@fig:prox-admm、$10$块的$5$个方程在$3$个未知数上的共识问题运行ADMM算法，迭代次数为$\rho = 0.1$、$1$和$10$。统计直到两个残差均不超过$10^{-6}$的步数，并将极限值$z$与堆叠系统的最小二乘解进行比较。对于$\rho = 0.1$，哪个残差更大？对于$\rho = 10$，哪个残差更大？
:::

::: exercise exr:prox-lean-projicc {level=2 lean=true}
到$[a, b]$上的投影是非扩张的。在 Lean 中用`Set.coe_projIcc`、`abs_le`，并对`le_total`分类讨论来证明。
```lean
import Mathlib
theorem prox_projIcc_nonexpansive (a b : ℝ) (h : a ≤ b) (x y : ℝ) :
    |(Set.projIcc a b h x : ℝ) - Set.projIcc a b h y| ≤ |x - y| := by
  sorry
```
:::

::: lean exr:prox-lean-projicc
:::
