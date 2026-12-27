---
title: 前向稳定、后向稳定与混合稳定
---

一个算法用 $\hat{y}$ 代替 $y = f(x)$ 进行计算。C1 用两种方式衡量结果（@def:flp-forward-backward）。前向误差是比较 $\hat{y}$ 与 $y$。后向误差是使 $f(x + \Delta x) = \hat{y}$ 成立的数据的最小相对改变量 $\Delta x$。A2 把一个算法称为后向稳定的，如果对每个 $x$，这个改变量都不超过 $c u \lVert x \rVert$，其中常数 $c$ 只依赖于问题的规模，不依赖于 $x$（@def:nla-backward-stable）。本章开头的 @fig:bks-backward-forward 画出了这两种误差。

## 三种稳定性

后向稳定性是很高的要求，有些好算法并不满足它。@sec:bks-products 的矩阵乘积就是一个例子，如 @prop:bks-outer-product 所示。有两个较弱的提法可以涵盖这类算法。

::: definition def:bks-mixed-stable (前向稳定与混合稳定) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设一个算法对 $y = f(x)$ 计算 $\hat{y}$，并设 $\kappa_f(x)$ 为 $f$ 在 $x$ 处的相对条件数（@def:flp-condition-number）。
1. 如果对所有 $x$ 都有 $\lVert \hat{y} - y \rVert \le c \, \kappa_f(x) \, u \lVert y \rVert$，则该算法是**前向稳定的**。
2. 如果对所有 $x$ 都有下式成立，则该算法是**混合前向-后向稳定的**
$$ \hat{y} + \Delta y = f(x + \Delta x) , \qquad \lVert \Delta y \rVert \le c u \lVert y \rVert , \quad \lVert \Delta x \rVert \le c u \lVert x \rVert . $$ {#eq:bks-mixed}

这里$c$取决于问题的规模，但与$x$无关。
:::

所以，前向稳定的算法具有后向稳定算法那样的前向误差，但没有后向误差。混合前向-后向稳定的算法对几乎正确的数据给出几乎正确的答案。后向稳定性是混合稳定性在 $\Delta y = 0$ 时的情形；下一定理表明，当 $\kappa_f(x) \ge 1$ 时混合稳定性蕴含前向稳定性。本卷的大多数算法都是后向稳定的，分析只需两步：求出后向误差，再乘以条件数。

## 从后向误差到前向误差

C1 对一元函数证明了“前向误差 ≤ 条件数 × 后向误差”这一规则（@thm:flp-forward-backward）。这里给出数据在 $\mathbb{R}^n$ 中、结果在 $\mathbb{R}^m$ 中、两个空间上各取任意范数时的形式。

::: theorem thm:bks-forward-from-backward (由后向误差得到前向误差) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设 $f$ 把 $x \ne 0$ 在 $\mathbb{R}^n$ 中的邻域映到 $\mathbb{R}^m$，且 $f(x) \ne 0$ 具有二阶连续导数。设 $J$ 为它在 $x$ 处的雅可比矩阵，并设
$$ \kappa = \frac{\lVert J \rVert \, \lVert x \rVert}{\lVert f(x) \rVert} , $$ {#eq:bks-kappa-jacobian}
其中为 $J$ 的算子范数。若 $\hat{y} + \Delta y = f(x + \Delta x)$，且 $\lVert \Delta x \rVert \le \varepsilon \lVert x \rVert$、$\lVert \Delta y \rVert \le \varepsilon' \lVert y \rVert$，则存在只依赖于 $f$ 和 $x$ 的常数 $C$，使得当 $\varepsilon$ 足够小时
$$ \frac{\lVert \hat{y} - y \rVert}{\lVert y \rVert} \le \kappa \, \varepsilon + \varepsilon' + C \varepsilon^2 . $$ {#eq:bks-forward-from-backward}
:::

::: proof
由带余项的泰勒定理，存在以 $x$ 为中心的球和常数 $K$，使得对球内的任意 $x + h$ 都有 $\lVert f(x + h) - f(x) - J h \rVert \le K \lVert h \rVert^2$。当 $\varepsilon$ 足够小时，点 $x + \Delta x$ 位于这个球内。于是
$$ \lVert \hat{y} - y \rVert \le \lVert f(x + \Delta x) - f(x) \rVert + \lVert \Delta y \rVert \le \lVert J \rVert \, \lVert \Delta x \rVert + K \lVert \Delta x \rVert^2 + \varepsilon' \lVert y \rVert . $$
代入 $\lVert \Delta x \rVert \le \varepsilon \lVert x \rVert$ 并除以 $\lVert y \rVert = \lVert f(x) \rVert$。这得到 @eq:bks-forward-from-backward，其中 $C = K \lVert x \rVert^2 / \lVert f(x) \rVert$。
:::

由 @eq:bks-kappa-jacobian 得到的数 $\kappa$ 是 $f$ 在 $x$ 处（对所选范数）的相对条件数。对 $f(b) = A^{-1} b$，它是 $\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert A^{-1} b \rVert$，即 @prop:cond-matvec 的个数。对 $\Delta y = 0$，该定理就是 A2 的经验法则（@eq:nla-rule）。当 $\Delta y \ne 0$ 时，它表明混合稳定算法是前向稳定的，其在 $u$ 的一阶近似下的常数约为 $2c$，只要 $\kappa \ge 1$。

## 外积

两个向量的外积 $A = x y^{\mathsf T}$ 每个元素只需一次乘法，因此 $\hat{a}_{ij} = x_i y_j (1 + \delta_{ij})$，其中 $\lvert \delta_{ij} \rvert \le u$。每个元素都有一个小误差。但该算法不是后向稳定的，原因在于结构。

::: proposition prop:bks-outer-product (外积不是向后稳定的) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
计算出的外积满足 $\lvert \hat{A} - x y^{\mathsf T} \rvert \le u \lvert x \rvert \, \lvert y \rvert^{\mathsf T}$，所以它是前向稳定且混合稳定的。一般地，$\hat{A}$ 不是秩一的，因此不存在向量 $\Delta x$ 和 $\Delta y$ 使 $\hat{A} = (x + \Delta x)(y + \Delta y)^{\mathsf T}$ 成立。
:::

::: proof
第一个结论是 $\lvert \hat{a}_{ij} - x_i y_j \rvert = \lvert \delta_{ij} \rvert \, \lvert x_i y_j \rvert$。它给出 @eq:bks-mixed，其中 $\Delta x = 0$，并以矩阵 $E = x y^{\mathsf T} - \hat{A}$ 作为输出扰动 $\Delta y$。对第二个结论，取双精度及 $x = y = (1, a)$，其中 $a = 1 + 2^{-52}$。则 $a^2 = 1 + 2^{-51} + 2^{-104}$，舍入后为 $1 + 2^{-51}$。其余三个乘积都精确，所以
$$ \hat{A} = \begin{bmatrix} 1 & a \\ a & 1 + 2^{-51} \end{bmatrix} , \qquad \det \hat{A} = 1 + 2^{-51} - a^2 = -2^{-104} \ne 0 . $$
一个矩阵$(x + \Delta x)(y + \Delta y)^{\mathsf T}$的秩至多为一，当它为$2 \times 2$时，其行列式为零。所以$\hat{A}$不是这种形式。
:::

测试 `TestOuterProduct` 用精确算术计算这个 $\hat{A}$ 及其行列式 $-2^{-104}$。同样的论证适用于矩阵乘积：$\hat{C}$ 逐元素接近 $AB$，但一般地，当 $AB$ 是低秩时，若 $\Delta A$ 和 $\Delta B$ 很小，则有 $\hat{C} \ne (A + \Delta A)(B + \Delta B)$。所以 @thm:bks-matmul 是一个前向界，其精度达到了乘积条件数所允许的程度。

::: check chk:bks-stability
1. 对 $\mathbb{R}^2$ 上带 $\infty$-范数的 $f(x) = x_1 - x_2$，计算 @eq:bks-kappa-jacobian 在 $x = (1, 1 - 10^{-6})$ 处的 $\kappa$。
2. 计算出的和 $\operatorname{fl}(x_1 + x_2) = (x_1 + x_2)(1 + \delta)$ 是后向稳定的。把它写成 $f(x + \Delta x)$，并用 @thm:bks-forward-from-backward 估计它的前向误差。
3. 计算出的 $\hat{A}$ 是否在 @prop:bks-outer-product 的证明中是可逆的？这说明了它与秩一矩阵的距离如何？
:::
