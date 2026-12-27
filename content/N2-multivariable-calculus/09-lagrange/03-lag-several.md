---
title: 多个约束条件
---

$\mathbb{R}^3$中的一条曲线通常由两个方程给出，比如用平面从球面截出的圆。一般地，$m$个方程$g_1 = c_1, \dots, g_m = c_m$在$\mathbb{R}^n$中独立时，截出一个$n - m$维的集合。我们把它们合为一个映射$\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$，于是约束为$\mathbf{g}(\mathbf{x}) = \mathbf{c}$。雅可比矩阵$D\mathbf{g}(\mathbf{a})$（@def:jacobian-matrix）是一个$m \times n$矩阵，其各行为$\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$。

一个约束时，条件是$\nabla g(\mathbf{a}) \ne \mathbf{0}$。对于$m$个约束，条件是$m$个梯度线性无关，即$D\mathbf{g}(\mathbf{a})$的秩为$m$。于是$\mathbf{c}$在$\mathbf{a}$附近是第8章意义下的正则值（@def:regular-value）。

## 经过约束集内一点的曲线

在@sec:lag-curve中我们看到，$\nabla f(\mathbf{a})$与$S$中经过极值点$\mathbf{a}$的每条曲线的速度都正交。要利用这一点，我们需要许多这样的曲线。下一个引理说明，$D\mathbf{g}(\mathbf{a})$的核中每个向量都是某条这样的曲线的速度。第8章称这个核为$S$在$\mathbf{a}$处的切空间（@def:tangent-space-level-set，@prop:tangent-space-kernel）。

::: lemma lem:lag-tangent-curves (具有给定速度的曲线)
设 $U$ 是 $\mathbb{R}^n$ 的一个开集，设 $\mathbf{g} \colon U \to \mathbb{R}^m$ 关于 $C^1$ 属于 $m < n$，设 $S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$，且设 $\mathbf{a}$ 是 $S$ 中的一个点，其中 $D\mathbf{g}(\mathbf{a})$ 的秩为 $m$。那么，对于每个满足 $D\mathbf{g}(\mathbf{a}) \mathbf{v} = \mathbf{0}$ 的 $\mathbf{v}$，存在一个 $\delta > 0$ 和一条满足 $\boldsymbol{\gamma}(0) = \mathbf{a}$ 与 $\boldsymbol{\gamma}'(0) = \mathbf{v}$ 的 $C^1$ 曲线 $\boldsymbol{\gamma} \colon (-\delta, \delta) \to S$。
:::

::: proof
矩阵$D\mathbf{g}(\mathbf{a})$的秩为$m$，所以它有$m$个线性无关的列。把变量重新编号，使这些列排在最后$m$列，并写成$\mathbf{x} = (\mathbf{u}, \mathbf{w})$，其中$\mathbf{u}$在$\mathbb{R}^{n-m}$中，$\mathbf{w}$在$\mathbb{R}^m$中，且$\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$。相应地分块，得$D\mathbf{g}(\mathbf{a}) = (A \;\; B)$，其中$A$的大小为$m \times (n - m)$，$B$的大小为$m \times m$。矩阵$B$可逆。

由隐函数定理（@thm:implicit-function），存在一个包含$\mathbf{b}$的开集$V$，以及一个$C^1$映射$\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$，满足$\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$，且对所有$\mathbf{u}$∈$V$有$\mathbf{g}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$。在$\mathbf{u} = \mathbf{b}$处用链式法则，得$A + B \, D\boldsymbol{\varphi}(\mathbf{b}) = 0$，所以$D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A$。

用同样的方式写$\mathbf{v} = (\mathbf{p}, \mathbf{q})$。则$D\mathbf{g}(\mathbf{a}) \mathbf{v} = A \mathbf{p} + B \mathbf{q} = \mathbf{0}$，所以$\mathbf{q} = -B^{-1} A \mathbf{p} = D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}$。取$\delta > 0$，使$\mathbf{b} + t \mathbf{p}$在$V$中对$|t| < \delta$成立，并令
$$ \boldsymbol{\gamma}(t) = \big( \mathbf{b} + t \mathbf{p}, \; \boldsymbol{\varphi}(\mathbf{b} + t \mathbf{p}) \big) . $$
这条曲线是$C^1$类的，位于$S$中，并在$t = 0$时经过$\mathbf{a}$。它在0处的速度是$(\mathbf{p}, D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v}$。
:::

::: lean lem:lag-tangent-curves
:::

## 定理

::: theorem thm:lagrange-several-constraints (拉格朗日，多个约束)
设$U$是$\mathbb{R}^n$的开集，$f \colon U \to \mathbb{R}$和$\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$属于$C^1$类，且$S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$。假设$f$在$S$上于$\mathbf{a}$处有局部极值，且梯度$\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$线性无关。则存在唯一的数$\lambda_1, \dots, \lambda_m$，使得
$$ \nabla f(\mathbf{a}) = \lambda_1 \nabla g_1(\mathbf{a}) + \dots + \lambda_m \nabla g_m(\mathbf{a}) . $$ {#eq:lag-several-rule}
:::

::: proof
若$m = n$，则$n$个独立梯度构成$\mathbb{R}^n$的一个基，此结论显然成立。因此设$m < n$，且设$M = D\mathbf{g}(\mathbf{a})$。对每个$\mathbf{v}$属于零空间$N(M)$，@lem:lag-tangent-curves给出一条通过$\mathbf{a}$、速度为$\mathbf{v}$的$S$中的曲线，而@prop:lag-curve-velocity给出$\nabla f(\mathbf{a}) \cdot \mathbf{v} = 0$。所以$\nabla f(\mathbf{a})$位于$N(M)^\perp$中。

由@prop:fundamental-orthogonality、$N(M) = C(M^T)^\perp$，以及由@thm:complement、$N(M)^\perp = (C(M^T)^\perp)^\perp = C(M^T)$。列空间$C(M^T)$是$M$各行的线性组合构成的集合，这些行就是梯度$\nabla g_i(\mathbf{a})$。所以$\nabla f(\mathbf{a})$是这样一个组合，其值为@eq:lag-several-rule。数$\lambda_i$是唯一的，因为梯度线性无关。
:::

::: lean thm:lagrange-several-constraints
:::

这些数$\lambda_1, \dots, \lambda_m$再次是拉格朗日乘子，每一个对应一个约束，拉格朗日函数是
$$ L(\mathbf{x}, \boldsymbol{\lambda}) = f(\mathbf{x}) - \sum_{i=1}^{m} \lambda_i \big( g_i(\mathbf{x}) - c_i \big) . $$
它的临界点是方程@eq:lag-several-rule的解，同时也满足$m$个约束条件：$n + m$个方程，$n + m$个未知数。@sec:lag-theorem法可以照搬，只需把第二步改为：找出$S$上梯度$\nabla g_i$线性相关的点。

换句话说，该定理指出，在极值点处，$\nabla f$在$S$方向上没有分量。它与$S$的切空间正交，因此位于法空间中，而该法空间由约束的梯度所张成。

::: example ex:lag-two-constraints (椭圆的最高点)
平面$x + y + z = 1$与圆柱面$x^2 + y^2 = 1$相交，交线是一个椭圆。求它的最高点和最低点，如图@fig:lag-two-constraints所示。这里$f(x, y, z) = z$，$g_1 = x^2 + y^2$与$c_1 = 1$，$g_2 = x + y + z$与$c_2 = 1$。

椭圆是闭且有界的：$|x| \le 1$、$|y| \le 1$和$|z| = |1 - x - y| \le 3$在其上。所以$f$在其上有最大值和最小值。梯度$\nabla g_1 = (2x, 2y, 0)$和$\nabla g_2 = (1, 1, 1)$仅在$\nabla g_1$是$(1, 1, 1)$的倍数时才线性相关，这需要$x = y = 0$，而这样的点不在圆柱面上。因此，第二步没有候选点。

方程 @eq:lag-several-rule如下
$$ 0 = 2\lambda_1 x + \lambda_2 , \qquad 0 = 2\lambda_1 y + \lambda_2 , \qquad 1 = \lambda_2 . $$
所以 $\lambda_2 = 1$ 和 $2 \lambda_1 x = 2 \lambda_1 y = -1$。然后 $\lambda_1 \ne 0$ 和 $x = y$。圆柱给出 $2x^2 = 1$，因此 $x = y = \pm 1/\sqrt2$，而平面给出 $z = 1 - 2x$。两个候选解是
$$ \Big( -\tfrac{1}{\sqrt2}, -\tfrac{1}{\sqrt2}, 1 + \sqrt2 \Big) \quad \text{and} \quad \Big( \tfrac{1}{\sqrt2}, \tfrac{1}{\sqrt2}, 1 - \sqrt2 \Big) . $$
最高点有$z = 1 + \sqrt2 \approx 2.414$，最低点有$z = 1 - \sqrt2 \approx -0.414$。
:::

::: figure fig:lag-two-constraints {fig=n2-two-constraints width=0.6}
圆柱体$x^2 + y^2 = 1$与平面$x + y + z = 1$的交线是一个椭圆。该椭圆的最高点和最低点位于对角线$x = y$上，此时高度的梯度$(0, 0, 1)$是圆柱体与平面法向量的组合。
:::

另一种解法是把$z = 1 - x - y$代入$f$。问题转化为在圆$x^2 + y^2 = 1$上求$1 - x - y$的最大值，只有一个约束。当约束容易解出时，可以这样去掉约束；当约束不容易解出时，乘子法起同样的作用。

::: check chk:lag-several
1. 在球面 $x^2 + y^2 + z^2 = 1$ 与平面 $y + z = 1$ 的交线（即圆）上，求函数 $f(x, y, z) = x$ 的极值。
2. 证明：在圆上每一点处，第1部分中两个约束的梯度线性无关。
:::
