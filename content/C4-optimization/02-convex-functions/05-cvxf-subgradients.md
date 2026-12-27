---
title: 次梯度
---

函数$\lvert x \rvert$是凸函数，但在$0$处没有导数。然而在$0$处，许多直线位于其图像之下且与图像相切：每条直线$y = gx$与$-1 \le g \le 1$。子梯度是这样的直线的斜率。子梯度替代了凸函数在角点处的梯度。

本节中$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$是凸且恰当的。

::: theorem thm:cvxf-continuity (凸函数是连续的)
凸函数$f$在$\operatorname{dom} f$的内部连续。更精确地说，每一个内部点$x$都有一个定义域内的球$B(x, 2r)$，使得$f \le M$成立，且$f$在$B(x, r)$上是利普希茨连续的，常数为$2 (M - f(x)) / r$。
:::

::: lean thm:cvxf-continuity
:::

证明分为三个步骤，@exr:cvxf-continuity-proof要求列出这些步骤。首先，$f$在具有顶点$x \pm \delta e_i$的交叉多面体上被其在顶点处的取值以及詹森不等式所限制，因此在其中的一个内部球上成立。其次，$f$在该球上被下方有界，因为$f(x) \le \frac12 f(x + h) + \frac12 f(x - h)$。第三，$f$沿$B(x, r)$中的每条线段的斜率由距离$r$到$B(x, 2r)$边界的两个边界值所控制。在定义域的边界上连续性可能失效：函数在$(0, 1)$上等于$0$，在$0$和$1$处等于$1$，在$[0, 1]$上是凸函数。

::: definition def:cvxf-subgradient (次梯度与次导数)
设 $x \in \operatorname{dom} f$。向量 $g \in \mathbb{R}^n$ 是 $f$ 在 $x$ 处的 **子梯度**，当且仅当
$$ f(y) \ge f(x) + \langle g, y - x \rangle \qquad \text{for all } y \in \mathbb{R}^n . $$ {#eq:cvxf-subgradient}
函数$f$在$x$处所有子梯度组成的集合$\partial f(x)$，是$f$在$x$处的**次微分**。
:::

::: lean def:cvxf-subgradient
:::

用第一章的语言说，当超平面$\{ (y, s) : s = f(x) + \langle g, y - x \rangle \}$在$(x, f(x))$处支撑$f$的上图，且上图位于该超平面上方时，$g$就是$x$处的次梯度。@fig:cvxf-subgradients展示了斜率为$g \in [-1, 1]$且位于$\lvert x \rvert$下方的直线，也展示了光滑函数下方的直线：此时只有一条。

::: figure fig:cvxf-subgradients {fig=c4-cvxf-subgradients width=0.95}
(a) 在$0$处，函数$\lvert x \rvert$的次微分是$[-1, 1]$：过原点且斜率落在这个区间内的每一条直线都位于图像下方。图中画出了其中五条。(b) 在$x = 1$处，函数$\frac12 x^2$只有一条位于图像下方且与图像相切的直线，即切线，并且$\partial f(1) = \{ 1 \}$。
:::

子微分 $\partial f(x)$ 是 $\mathbb{R}^n$ 的一系列闭半空间的交集，每个对应一个 $y$，因此它是闭合且凸的。在定义域的某点上，它可能是空集：$f(x) = -\sqrt{x}$ 在 $x \ge 0$ 和 $+\infty$ 在 $x < 0$ 处于 $0$ 时没有子梯度，因为 $-\sqrt{x} \ge gx$ 对于小的 $x > 0$ 不成立。

::: theorem thm:cvxf-subgradient-exists (在内部存在次梯度) {lean="none: Mathlib has no existence result for subgradients of convex functions"}
设$x$是$\operatorname{dom} f$的内点。则$\partial f(x)$非空且有界。
:::

::: proof
引理$E$是凸的（@prop:cvxf-epigraph-convex），且$(x, f(x))$是其边界上的一个点，因为对每个$\varepsilon > 0$都有$(x, f(x) - \varepsilon) \notin E$。由@thm:cvxs-supporting可知存在$(a, \alpha) \ne (0, 0)$使得
$$ \langle a, y \rangle + \alpha s \le \langle a, x \rangle + \alpha f(x) \qquad \text{for all } (y, s) \in E . $$
取$y = x$和$s \to \infty$得$\alpha \le 0$。若$\alpha = 0$，则对球域$x$内的所有$y$有$\langle a, y - x \rangle \le 0$，所以$a = 0$，这不可能。因此$\alpha < 0$，且$g = -a / \alpha$满足$f(y) \ge f(x) + \langle g, y - x \rangle$对$y \in \operatorname{dom} f$。对于$y \notin \operatorname{dom} f$，此结论显然成立，故$g \in \partial f(x)$。关于上界，设$f \le M$在球域$B(x, r) \subseteq \operatorname{dom} f$上成立，如@thm:cvxf-continuity所示。对$g \in \partial f(x)$取$g \ne 0$，令$y = x + \frac{r}{2} g / \lVert g \rVert$。则$M \ge f(x) + \frac{r}{2} \lVert g \rVert$，所以$\lVert g \rVert \le 2 (M - f(x)) / r$。
:::

## 次梯度与梯度

::: proposition prop:cvxf-subgradient-gradient (可微函数的次梯度)
设$f$在$\operatorname{dom} f$的内点$x$处可导，则$\partial f(x) = \{ \nabla f(x) \}$。
:::

::: proof
对于$y \in \operatorname{dom} f$和$0 < t \le 1$，凸性给出$\frac1t (f(x + t(y - x)) - f(x)) \le f(y) - f(x)$，左边在$t \to 0$时趋于$\langle \nabla f(x), y - x \rangle$。所以$\nabla f(x)$是一个次梯度。设$g$为一个次梯度，且设$v \in \mathbb{R}^n$。当$t > 0$较小时，有$f(x + tv) - f(x) \ge t \langle g, v \rangle$。除以$t$并取极限$t \to 0$：得$\langle \nabla f(x), v \rangle \ge \langle g, v \rangle$。结合$v = g - \nabla f(x)$可得$\lVert g - \nabla f(x) \rVert^2 \le 0$。
:::

::: lean prop:cvxf-subgradient-gradient
:::

费马法则对凸函数不需要导数。

::: proposition prop:cvxf-optimality-subgradient (通过次梯度实现最优性)
一个点$x^*$在$f$上取最小值当且仅当$0 \in \partial f(x^*)$。
:::

::: proof
取$g = 0$时，对所有$y$，@eq:cvxf-subgradient都是$f(y) \ge f(x^*)$。
:::

::: lean prop:cvxf-optimality-subgradient
:::

本章第 3 章和第 10 章所用的那种最优性条件，就写成这种形式。要在闭凸集$C$上最小化在$f \colon \mathbb{R}^n \to \mathbb{R}$上可微的凸函数 f，就把该条件用于$f + \iota_C$。由于$f$处处有限，在$x \in C$处的次微分是$\nabla f(x) + N_C(x)$[@rockafellar1970，定理 23.8]，其中
$$ N_C(x) = \partial \iota_C(x) = \{ g : \langle g, y - x \rangle \le 0 \text{ for all } y \in C \} $$ {#eq:cvxf-normal-cone}
$C$ 是 $x$ 处的法锥，第 3 章研究它（@exr:cvxf-normal-cone）。因此，$x^*$ 在 $C$ 上最小化 $f$ 当且仅当 $-\nabla f(x^*) \in N_C(x^*)$，即对所有 $y \in C$ 都有 $\langle \nabla f(x^*), y - x^* \rangle \ge 0$。对 $f(x) = \frac12 \lVert x - z \rVert^2$，它就是 @eq:cvxs-obtuse，这正是@thm:cvxs-projection中 $z$ 在 $C$ 上投影的判据。在 $C$ 的内点处，法锥是 $\{ 0 \}$，条件为 $\nabla f(x^*) = 0$。在多边形的顶点处，法锥是两条边的外法线之间的锥。

## 亚微分的微积分

::: proposition prop:cvxf-subdifferential-rules (亚微分的规则) {lean="none: the sum rule needs a separation argument for subdifferentials that Mathlib does not have"}
设$f_1, f_2$在$\mathbb{R}^n$上是凸且处处有限的，并设$c > 0$。

1. $\partial (c f_1)(x) = c \, \partial f_1(x)$.
2. $\partial (f_1 + f_2)(x) = \partial f_1(x) + \partial f_2(x)$，闵可夫斯基和。
3. 对于$f = \max(f_1, f_2)$和$f_1(x) = f_2(x)$，次微分$\partial f(x)$是$\partial f_1(x) \cup \partial f_2(x)$的凸包。若$f_1(x) > f_2(x)$，则$\partial f(x) = \partial f_1(x)$。对于有限个函数的最大值，取在$x$处取值最大的那些函数的凸包。
4. 设$\phi$是$\mathbb{R}^m$上的凸且处处有限的函数，$A$是$m \times n$矩阵，$b \in \mathbb{R}^m$，$h(x) = \phi(Ax + b)$，则$\partial h(x) = A^{\mathsf T} \partial \phi(Ax + b)$。
:::

包含关系$\supseteq$在规则 2 和规则 4 中，而包含$\partial f(x)$在规则 3 中，二者都由@eq:cvxf-subgradient通过把不等式相加或复合得到，而@exr:cvxf-subdifferential-sum要求的正是这些包含关系。反向包含关系更深刻。它们的证明用到第 1 章的分离定理，我们取自[@rockafellar1970，定理 23.8 和定理 23.9]以及[@hiriarturruty1993，第 VI.4 节]。当定义域只在边界相交时，对于取值为$+\infty$的函数，规则 2 可能失效。

::: example
1-范数$\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$是每个坐标上的函数之和。由规则2和规则4可知，其在$x$处的次梯度是向量$g$的盒子。
$$ g_i = \operatorname{sign}(x_i) \text{ if } x_i \ne 0 , \qquad g_i \in [-1, 1] \text{ if } x_i = 0 . $$ {#eq:cvxf-l1-subdifferential}
在$x = (2, 0, -1)$处是$\{ (1, t, -1) : -1 \le t \le 1 \}$，是一条线段。
:::

::: example
欧几里得范数对$x \ne 0$满足$\partial \lVert \cdot \rVert (x) = \{ x / \lVert x \rVert \}$，由@prop:cvxf-subgradient-gradient得到。在$0$处，当$\lVert y \rVert \ge \langle g, y \rangle$对所有$y$成立时，$g$是次梯度；由柯西-施瓦茨不等式，这恰好等价于$\lVert g \rVert \le 1$。因此，$\partial \lVert \cdot \rVert (0)$是闭单位球。
:::

::: example
在$\mathbb{R}^2$上的函数$f(x) = \max(x_1, x_2)$，由规则 3：当$x_1 > x_2$时，$\partial f(x) = \{ (1, 0) \}$；当$x_1 < x_2$时，$\{ (0, 1) \}$；当$x_1 = x_2$时，是线段$[(1, 0), (0, 1)]$。@fig:cvxf-subdifferential画出三个仿射函数的最大值在三个函数取值相等处的次微分，是一个三角形。
:::

::: figure fig:cvxf-subdifferential {fig=c4-cvxf-subdifferential width=0.95}
(a) $f(x) = \max(x_1 + x_2, \ x_1 - x_2, \ -2x_1)$ 的等高线，这个函数由三个在原点相交的平面构成。(b) 它在原点的次微分：以$(1, 1)$、$(1, -1)$、$(-2, 0)$为顶点的三角形，这三个顶点是三个平面的梯度。它包含$0$，因此原点是最小值点，且$f(0) = 0$。
:::

::: check chk:cvxf-subgradients
分别求 $\partial f(0)$ 在 $f(x) = \lvert x \rvert + x^2$ 和 $f(x) = \max(x, 2x, 0)$（定义在 $\mathbb{R}$ 上）时的值。每种情况下，$0$ 是否为最小值点？
:::
