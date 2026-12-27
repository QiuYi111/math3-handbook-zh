---
title: 范数与条件数
---

考虑记作$(1, 1)$和$(1, 1 + 10^{-10})$的矩阵。它的两行几乎平行，所以$Ax = b$的两个方程描述了两条以小角度相交的直线。对于$b = (2, 2 + 10^{-10})$，解是$x = (1, 1)$。把$b$的第二个元素改变$10^{-10}$，变为$2 + 2 \cdot 10^{-10}$，解就变成$(0, 2)$。数据第十一位的改变，使答案的第一位变了。@fig:cond-opening以更大的角度展示同样的效应，以便用肉眼看清。

::: figure fig:cond-opening {fig=c3-cond-opening width=0.8}
直线$x_1 + x_2 = 2$和$x_1 + 1.2 x_2 = 2.2$在$(1, 1)$相交。当第二条直线的右侧从$2.2$变为$2.4$（虚线）时，交点移动到$(0, 2)$。此处$\delta = 0.2$和$\kappa_\infty(A) = (2 + \delta)^2/\delta = 24.2$。在$\delta = 10^{-10}$的情况下，两条直线在图中无法区分，且$\kappa_\infty(A) \approx 4 \cdot 10^{10}$。
:::

这里没有算法需要责备。问题本身会放大其数据的变化，而条件数$\kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert$正是用来衡量这种放大的程度。本章将对这一度量做出精确说明。它需要比A1和A2更丰富的向量和矩阵范数，因此从这些范数开始。

程序位于`examples/C3/mat/`和`examples/C3/norms/`，每个图形由位于`figs/C3/`的程序绘制，该程序会检查其数值。

## 目标

学完本章后，你可以：

- 计算向量的$p$-范数，证明霍尔德不等式，并求一个范数的对偶范数；
- 说一个范数是绝对的或单调的，并证明这两个性质是等价的。
- 计算矩阵的 1-范数、2-范数、$\infty$以及弗罗贝尼乌斯范数，并用其中一种范数界表示另一种。
- 定义酉不变范数，并从奇异值计算Schatten范数和Ky Fan范数；
- 求$x \mapsto Ax$、$b \mapsto A^{-1} b$和$A \mapsto A^{-1}$的条件数；
- 证明$Ax = b$在$A$和$b$发生变化时的扰动定理，并说明该定理是紧致的。
- 证明$1/\kappa(A)$是$A$到奇异矩阵的相对距离；
- 计算 Skeel 的条件数，并使用行缩放使 $\kappa_\infty$ 变小；
- 解释为什么 Hilbert 矩阵和 Vandermonde 矩阵是病态的，以及它们病态得有多快。

## 先决条件

从 N2 需要 $\mathbb{R}^n$（@def:rn-norm）上的范数，即最大范数和 1 范数（@def:max-norm），等价范数（@def:equivalent-norms）以及算子范数（@def:operator-norm）。从 A1 需要奇异值（@def:singular-value）、奇异值分解（@thm:svd）以及单位球的像（@prop:ellipse）。还需要谱范数和 Frobenius 范数（@thm:norm-sigma）、条件数（@def:condition-number）以及 Eckart 和 Young 的定理（@thm:eckart-young）。从 A2 需要算子范数及其公式（@def:man-operator-norm、@prop:man-norm-formulas）、谱半径（@prop:man-rho-norm）、关于接近可逆矩阵的矩阵引理（@lem:man-near-invertible）以及扰动定理（@thm:man-perturbation）。从 C1 需要相对条件数（@def:flp-condition-number）、单位舍入误差 $u$、Hilbert 矩阵（@def:bap-hilbert）、Vandermonde 矩阵以及 Chebyshev 点。
