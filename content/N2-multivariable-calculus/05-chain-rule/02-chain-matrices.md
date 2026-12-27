---
title: 矩阵中的链式法则
---

A1 表明，线性映射的复合的矩阵是它们矩阵的乘积（@thm:composition-matrix）。结合链式法则，这便得到雅可比矩阵的运算规则。

::: theorem thm:jacobian-product (复合映射的雅可比矩阵)
在@thm:chain-rule-rn的假设下，
$$ J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, J_{\mathbf{f}}(\mathbf{a}) . $$
写成元素形式，对$i = 1, \dots, p$和$j = 1, \dots, n$，
$$ \frac{\partial (g_i \circ \mathbf{f})}{\partial x_j}(\mathbf{a}) = \sum_{k=1}^{m} \frac{\partial g_i}{\partial y_k}(\mathbf{f}(\mathbf{a})) \, \frac{\partial f_k}{\partial x_j}(\mathbf{a}) . $$ {#eq:chain-entries}
:::

::: proof
由@thm:jacobian-represents-derivative，$J_{\mathbf{f}}(\mathbf{a})$是$D\mathbf{f}(\mathbf{a})$的矩阵；对$\mathbf{g}$在$\mathbf{f}(\mathbf{a})$处，以及$\mathbf{g} \circ \mathbf{f}$在$\mathbf{a}$处，也同样成立。由@thm:chain-rule-rn，$D(\mathbf{g} \circ \mathbf{f})(\mathbf{a})$是复合$D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$，再由@thm:composition-matrix，它的矩阵是那两个矩阵的乘积。公式@eq:chain-entries就是乘积（@def:matrix-product）中第$i$行第$j$列元素的法则。
:::

::: lean thm:jacobian-product
:::

尺寸匹配：$J_{\mathbf{g}}$是$p \times m$，$J_{\mathbf{f}}$是$m \times n$，因此乘积为$p \times n$，即从$\mathbb{R}^n$到$\mathbb{R}^p$的映射的雅可比矩阵的大小。求和的索引$k$遍历中间变量，即$\mathbb{R}^m$的$m$坐标。

::: example ex:chain-matrix-example (一个$2 \times 3$矩阵与一个$3 \times 2$矩阵的乘积)
令 $\mathbf{f}(s, t) = (st, \ s + t, \ t^2)$ 从 $\mathbb{R}^2$ 到 $\mathbb{R}^3$，且 $\mathbf{g}(x, y, z) = (xz, \ x + y^2)$ 从 $\mathbb{R}^3$ 到 $\mathbb{R}^2$。在 $(s, t) = (1, 2)$ 处我们有 $\mathbf{f}(1, 2) = (2, 3, 4)$ 和
$$ J_{\mathbf{g}}(2, 3, 4) J_{\mathbf{f}}(1, 2) = \begin{bmatrix} z & 0 & x \\ 1 & 2y & 0 \end{bmatrix} \begin{bmatrix} t & s \\ 1 & 1 \\ 0 & 2t \end{bmatrix} = \begin{bmatrix} 4 & 0 & 2 \\ 1 & 6 & 0 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 1 \\ 0 & 4 \end{bmatrix} = \begin{bmatrix} 8 & 12 \\ 8 & 7 \end{bmatrix} . $$
验证一下：$\mathbf{g}(\mathbf{f}(s, t)) = \big( st^3, \ st + (s + t)^2 \big)$。它在$(1, 2)$处的偏导数，第一行为$t^3 = 8$和$3st^2 = 12$，第二行为$t + 2(s + t) = 8$和$s + 2(s + t) = 7$。
:::

## 三种特殊情形

*沿曲线的函数。* 设 $\boldsymbol{\gamma} \colon I \to U$ 是开区间 $I$ 上的可微曲线，且 $f \colon U \to \mathbb{R}$ 可微。则 $J_{\boldsymbol{\gamma}}(t)$ 是所有元素均为列向量的矩阵 $\boldsymbol{\gamma}'(t)$，即 @def:cur-velocity 的速度行向量，而 $J_f$ 是行向量 $\nabla f^{\mathsf T}$。它们的乘积是一个数：
$$ (f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sum_{k=1}^{n} \frac{\partial f}{\partial x_k}(\boldsymbol{\gamma}(t)) \, \gamma_k'(t) . $$ {#eq:chain-along-curve}
@sec:chain-classical绘制了这个公式，并将其应用于水平集。

*行列式。* 对于$n = m = p$，雅可比矩阵是方阵。矩阵乘积的行列式等于行列式的乘积（@thm:det-product），所以
$$ \det J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = \det J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, \det J_{\mathbf{f}}(\mathbf{a}) . $$ {#eq:chain-det}
A1 将 $|\det A|$ 理解为 $A$ 放大面积和体积的倍数（@thm:det-volume）。在 $\mathbf{a}$ 附近，映射 $\mathbf{f}$ 接近线性映射 $D\mathbf{f}(\mathbf{a})$，因此会把小面积放大到大约 $|\det J_{\mathbf{f}}(\mathbf{a})|$ 倍。于是 @eq:chain-det 说明两个映射的倍数相乘。@sec:chain-coordinates 用 @eq:chain-det 求球面映射的行列式，第 11 章则把这个倍数转化为积分中的变量替换。

*反函数。* 设 $\mathbf{f} \colon U \to V$ 是 $\mathbb{R}^n$ 中两个开集之间的双射，在 $\mathbf{a}$ 处可微，并假设其反函数 $\mathbf{f}^{-1}$ 在 $\mathbf{b} = \mathbf{f}(\mathbf{a})$ 处也可微。复合 $\mathbf{f}^{-1} \circ \mathbf{f}$ 是 $U$ 上的恒等映射，它的雅可比矩阵是单位矩阵 $I$。于是 @thm:jacobian-product 给出
$$ J_{\mathbf{f}^{-1}}(\mathbf{b}) \, J_{\mathbf{f}}(\mathbf{a}) = I . $$
因此 $J_{\mathbf{f}}(\mathbf{a})$ 可逆，且 $J_{\mathbf{f}^{-1}}(\mathbf{b}) = J_{\mathbf{f}}(\mathbf{a})^{-1}$（@def:inverse-matrix）。在一元情形下，这就是法则 $(f^{-1})'(b) = 1/f'(a)$。该论证假设 $\mathbf{f}^{-1}$ 可微。第 8 章证明：当 $\mathbf{f}$ 是 $C^1$ 类且 $\det J_{\mathbf{f}}(\mathbf{a}) \ne 0$ 时，这在 $\mathbf{a}$ 附近成立。

::: example ex:chain-affine (仿射映射)
设 $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{c}$，其中 $m \times n$ 矩阵 $A$。则 $\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + A\mathbf{h}$ 的余项为 $\mathbf{0}$，因此在每一点都有 $J_{\mathbf{f}}(\mathbf{a}) = A$。对于 $g \colon \mathbb{R}^m \to \mathbb{R}$，函数 $g(A\mathbf{x} + \mathbf{c})$ 的梯度是 $A^{\mathsf T} \nabla g(A\mathbf{x} + \mathbf{c})$，即行向量 $\nabla g^{\mathsf T} A$ 的转置。例如，$\nabla \big( \sin(2x + 3y) \big) = \cos(2x + 3y) \, (2, 3)$。
:::

::: check chk:chain-matrices
1. 设 $\mathbf{f} \colon \mathbb{R}^3 \to \mathbb{R}^2$ 和 $\mathbf{g} \colon \mathbb{R}^2 \to \mathbb{R}^4$。$J_{\mathbf{f}}$、$J_{\mathbf{g}}$ 和 $J_{\mathbf{g} \circ \mathbf{f}}$ 的大小是多少？
2. 设 $\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$。求 $\det J_{\mathbf{f}}(x, y)$，然后用 @eq:chain-det求 $\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1)$。
:::
