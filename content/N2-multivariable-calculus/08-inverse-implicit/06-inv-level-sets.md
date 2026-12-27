---
title: 水平集与切空间
---

水平集$\{\mathbf{x} : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$可以是光滑曲面，比如球面，也可以有角点和交叉，比如圆锥在其顶点处，或八字形在其中心处。隐函数定理把好点和坏点区分开：在雅可比矩阵满秩的点，水平集是一个图形，其切方向构成一个子空间。第 9 章用这些事实求水平集上的极值。

## 正则值

::: definition def:regular-value (正则点和正则值)
设 $U \subseteq \mathbb{R}^n$ 是开集，$\mathbf{F} \colon U \to \mathbb{R}^m$ 是 $C^1$ 类映射，且 $m \le n$。若矩阵 $D\mathbf{F}(\mathbf{x})$ 的秩为 $m$，则称 $U$ 中的点 $\mathbf{x}$ 为 $\mathbf{F}$ 的**正则点**。若 $U$ 中每个满足 $\mathbf{F}(\mathbf{x}) = \mathbf{c}$ 的点 $\mathbf{x}$ 都是正则点，则称 $\mathbb{R}^m$ 中的向量 $\mathbf{c}$ 为 $\mathbf{F}$ 的**正则值**。当 $\mathbf{F}(\mathbf{a}) = \mathbf{c}$ 且 $\mathbf{a}$ 是正则点时，我们称 $\mathbf{c}$ 是 $\mathbf{a}$ 附近的正则值。
:::

::: lean def:regular-value
:::

秩$m$是$m \times n$矩阵可能达到的最大秩。这意味着$D\mathbf{F}(\mathbf{x})$的$m$行（即各分量的梯度$F_1, \dots, F_m$）线性无关。对于单个函数$m = 1$，若$\nabla F(\mathbf{x}) \ne \mathbf{0}$，则该点就是正则点，因此非正则点就是第7章讨论过的临界点（@def:critical-point）。函数$\mathbf{F}$不取到的值也是正则值，因为没有点需要检验。

“在$\mathbf{a}$附近为正则值”这一说法可以由连续性来保证。如果$D\mathbf{F}(\mathbf{a})$的秩为$m$，那么它的某$m$列构成一个行列式非零的矩阵。这个行列式是$D\mathbf{F}(\mathbf{x})$的元素的多项式（@thm:det-formula），因此是关于$\mathbf{x}$的连续函数，并且会在$\mathbf{a}$附近的一个球上保持非零。所以在$\mathbf{a}$附近的所有点也都是正则点。

::: corollary cor:inv-level-set-graph (正则点附近的水平集) {lean="none: the statement chooses m of the n coordinates and puts them last, and this library states the implicit function theorem only for a given split of the coordinates"}
设 $U \subseteq \mathbb{R}^n$ 是开集，$\mathbf{F} \colon U \to \mathbb{R}^m$ 是 $C^1$ 类映射，且 $m < n$；设 $\mathbf{a}$ 是 $\mathbf{F}$ 的正则点，且 $\mathbf{F}(\mathbf{a}) = \mathbf{c}$。设 $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$。那么存在 $m$ 个坐标和一个包含 $\mathbf{a} \in W$ 的开集 $W$，使得 $S$ 在 $W$ 中的点构成一个 $C^1$ 映射的图像。这个映射把这 $m$ 个坐标表示为其余 $n - m$ 个坐标的函数。
:::

::: proof
矩阵$D\mathbf{F}(\mathbf{a})$有$m$个线性无关的列。由这些列构成的方阵是可逆的。重新编号坐标，使这些列位于最后，并应用@thm:implicit-function。
:::

所以，在正则点附近，等值集看起来像一段在空间中弯曲的$\mathbb{R}^{n-m}$：当$n - m = 1$时是曲线，当$n - m = 2$时是曲面。

## 切空间

从等值集 $S$ 上的点 $\mathbf{a}$ 出发，可以沿哪些方向走而仍然留在 $S$ 中？经过点 $\mathbf{a}$ 的 $S$ 中的曲线在 $\mathbf{a}$ 处有一个速度向量，我们把这些速度向量收集起来。

::: definition def:tangent-space-level-set (水平集的切空间)
设 $S$ 是 $\mathbb{R}^n$ 的子集，设 $\mathbf{a} \in S$。若存在一个 $\delta > 0$ 和一条在 $S$ 中取值的 $C^1$ 类曲线 $\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$，使得 $\boldsymbol{\gamma}(0) = \mathbf{a}$ 且 $\boldsymbol{\gamma}'(0) = \mathbf{v}$，则称 $\mathbb{R}^n$ 中的向量 $\mathbf{v}$ 是 $S$ 在 $\mathbf{a}$ 处的切向量。$S$ 在 $\mathbf{a}$ 处的所有切向量组成的集合，称为 $S$ 在 $\mathbf{a}$ 处的**切空间**，记作 $T_{\mathbf{a}}S$。
:::

::: lean def:tangent-space-level-set
:::

零向量始终是切向量：取常数曲线。对于正则点处的水平集，切空间是一个子空间，雅可比矩阵描述了它。

::: proposition prop:tangent-space-kernel (切空间是一个核)
设 $U \subseteq \mathbb{R}^n$ 是开集，$\mathbf{F} \colon U \to \mathbb{R}^m$ 是 $C^1$ 类映射，且 $m < n$，设 $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$，并设 $\mathbf{a}$ 是 $S$ 中 $\mathbf{F}$ 的正则点。那么
$$ T_{\mathbf{a}}S = \ker D\mathbf{F}(\mathbf{a}) = \{ \mathbf{v} \in \mathbb{R}^n : D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0} \} . $$ {#eq:inv-tangent-kernel}
特别地，$T_{\mathbf{a}}S$是$\mathbb{R}^n$的一个子空间，维数为$n - m$。
:::

::: proof
设 $\mathbf{v}$ 是切向量，对应的曲线为 $\boldsymbol{\gamma}$。则当 $|t| < \delta$ 时，$\mathbf{F}(\boldsymbol{\gamma}(t)) = \mathbf{c}$。由链式法则（@thm:chain-rule-rn）在 $t = 0$ 处求导：$D\mathbf{F}(\mathbf{a})\boldsymbol{\gamma}'(0) = \mathbf{0}$。所以 $\mathbf{v}$ 属于该核。

反之，设 $D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0}$。将坐标重新编号如 @cor:inv-level-set-graph，使得 $D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$成立，且 $B$可逆，$\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$成立，并以相同方式写出 $\mathbf{v} = (\mathbf{p}, \mathbf{q})$。则 $A\mathbf{p} + B\mathbf{q} = \mathbf{0}$，因此 $\mathbf{q} = -B^{-1}A\mathbf{p}$。从 @thm:implicit-function中取出 $V$、$W$和 $\boldsymbol{\varphi}$。由于 $V$是开集，存在一个 $\delta > 0$，使得 $\mathbf{b} + t\mathbf{p} \in V$对 $|t| < \delta$成立。设
$$ \boldsymbol{\gamma}(t) = \big(\mathbf{b} + t\mathbf{p}, \ \boldsymbol{\varphi}(\mathbf{b} + t\mathbf{p})\big) . $$
由@eq:inv-implicit-graph，这条曲线位于$S$中；它是$C^1$类的，$\boldsymbol{\gamma}(0) = \mathbf{a}$，且由链式法则和@eq:inv-implicit-jacobian
$$ \boldsymbol{\gamma}'(0) = \big(\mathbf{p}, \ D\boldsymbol{\varphi}(\mathbf{b})\mathbf{p}\big) = (\mathbf{p}, \ -B^{-1}A\mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v} . $$
所以$\mathbf{v}$是一个切向量。重新编号坐标不会改变这个论证，因为这会以相同的方式对$\mathbf{v}$的坐标和$D\mathbf{F}(\mathbf{a})$的列进行排列。

秩为$m$的$m \times n$矩阵的核的维数为$n - m$，根据秩-零度定理（@thm:rank-nullity-maps）。
:::

::: lean prop:tangent-space-kernel
:::

核由与 $D\mathbf{F}(\mathbf{a})$ 的所有行向量（即梯度 $\nabla F_1(\mathbf{a}), \dots, \nabla F_m(\mathbf{a})$）都正交的向量组成。对于单个方程，$T_{\mathbf{a}}S$ 是与 $\nabla F(\mathbf{a})$ 正交的平面，如第5章（@prop:chain-gradient-level-set）所述。集合 $\mathbf{a} + T_{\mathbf{a}}S$ 是切平面；当 $n - m = 1$ 时是切线。当 $S$ 是两个变量的函数的图像时，这就是第4章（@def:tangent-plane）中的切平面。

## 例子

::: example ex:inv-ellipsoid (一个椭球体)
设 $F(x, y, z) = x^2 + 2y^2 + 3z^2$。其梯度 $(2x, 4y, 6z)$ 仅在原点处为零，其中 $F = 0$。因此每一个值 $c \ne 0$ 都是正则值，且对于 $c > 0$，水平集是一个椭球面。取 $c = 6$ 和 $\mathbf{a} = (1, 1, 1)$。则 $\nabla F(\mathbf{a}) = (2, 4, 6)$，且
$$ T_{\mathbf{a}}S = \{ \mathbf{v} : 2v_1 + 4v_2 + 6v_3 = 0 \} = \{ \mathbf{v} : v_1 + 2v_2 + 3v_3 = 0 \} . $$
切平面 $\mathbf{a} + T_{\mathbf{a}}S$ 是 $x + 2y + 3z = 6$，如 @fig:inv-level-surface 所示。由于 $F_z(\mathbf{a}) = 6 \ne 0$，在 $\mathbf{a}$ 附近，椭球面可表示为图形 $z = \varphi(x, y)$，即此处 $\varphi(x, y) = \sqrt{(6 - x^2 - 2y^2)/3}$，且
$$ \frac{\partial \varphi}{\partial x}(1, 1) = -\frac{F_x}{F_z} = -\frac13, \qquad \frac{\partial \varphi}{\partial y}(1, 1) = -\frac{F_y}{F_z} = -\frac23 . $$
该图像在相同点处的切平面是同一平面：$z = 1 - \tfrac13(x - 1) - \tfrac23(y - 1)$。
:::

::: figure fig:inv-level-surface {fig=n2-level-surface width=0.6}
椭球面$x^2 + 2y^2 + 3z^2 = 6$是某个正则值的等值面。在$\mathbf{a} = (1, 1, 1)$处，梯度$(2, 4, 6)$垂直于表面，切平面$x + 2y + 3z = 6$与之相切。
:::

::: example ex:inv-lemniscate (八字形曲线)
设 $F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$。其梯度为
$$ \nabla F(x, y) = \big( 4x(x^2 + y^2 - 1), \ 4y(x^2 + y^2 + 1) \big) . $$
第二个分量仅在$y = 0$时为零，此时第一个分量在$x = 0$和$x = \pm 1$时也为零。因此临界点为$(0, 0)$，对应$F = 0$，以及$(\pm 1, 0)$，对应$F = -1$。除$0$和$-1$外，所有值$c$均为正则值。@fig:inv-figure-eight展示了等值线。当取$c = -0.6$时，等值线为两个卵形闭合曲线，当取$c = 0.6$时，等值线为一个闭合曲线。这两条曲线均为光滑曲线，在每一点处均有切线。

水平集 $F = 0$ 是伯努利双纽线，形状像一个八字。在原点附近，$F(x, y) = -2(x^2 - y^2) + (x^2 + y^2)^2$，曲线看起来像两条直线 $y = \pm x$。在 $(0, 0)$ 附近，它不能表示成关于任一坐标轴的函数图像。经过原点的曲线在其中可取的速度包括 $(1, 1)$ 和 $(1, -1)$，但不包括它们之和 $(2, 0)$。事实上，若 $C^1$ 类曲线 $\boldsymbol{\gamma}$ 位于双纽线中，且 $\boldsymbol{\gamma}(0) = \mathbf{0}$、$\boldsymbol{\gamma}'(0) = \mathbf{v}$，就把 $F(\boldsymbol{\gamma}(t)) = 0$ 除以 $t^2$，并令 $t \to 0$。这得到 $v_1^2 = v_2^2$。所以原点处的切向量不构成子空间。水平集 $F = -1$ 由两个点 $(\pm 1, 0)$ 组成，根本不是曲线。
:::

::: figure fig:inv-figure-eight {fig=n2-figure-eight width=0.75}
$F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$的等值线。等值线$0$是lemniscate，它在临界点$(0, 0)$处自交。正则等值线$-0.6$（围绕最小值点$(\pm 1, 0)$的两个卵形曲线）和$0.6$（一条曲线）是光滑曲线。
:::

::: example ex:inv-cone (圆锥面)
水平集 $x^2 + y^2 - z^2 = 0$ 是一个双锥面。梯度 $(2x, 2y, -2z)$ 在顶点 $\mathbf{0}$ 处为零，因此 $0$ 不是正则值。每条包含 $v_1^2 + v_2^2 = v_3^2$ 的直线 $t\mathbf{v}$ 都位于锥面上，因此每个这样的 $\mathbf{v}$ 都是顶点处的切向量。其他向量则不是：一条位于锥面内的 $C^1$ 曲线满足 $\boldsymbol{\gamma}(0) = \mathbf{0}$，将 $\gamma_1(t)^2 + \gamma_2(t)^2 = \gamma_3(t)^2$ 除以 $t^2$ 并令 $t \to 0$ 得到 $v_1^2 + v_2^2 = v_3^2$。因此，顶点处的切向量构成锥面本身，而该锥面不是子空间。在锥面上的其他每个点处，梯度均不为零，因此锥面在这些点处是一个光滑曲面。
:::

::: check chk:inv-level-sets
1. 求$F(x, y) = x^3 - 3x - y^2$的临界值。对于哪些$c$，水平集$F = c$在其每一点都是光滑曲线？
2. 设 $\mathbf{F}(x, y, z) = (x^2 + y^2 - z^2, \ z)$。证明 $(0, \sqrt2)$是 $\mathbf{F}$的正则值，并求水平集 $\mathbf{F} = (0, \sqrt2)$在 $(1, 1, \sqrt2)$处的切空间。
:::
