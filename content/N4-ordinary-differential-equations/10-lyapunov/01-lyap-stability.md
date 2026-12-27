---
title: 稳定平衡点与不稳定平衡点
---

平衡点是静止不动的解。本章要问的是：从它附近出发的解会怎样。本节给出一般系统的定义，并用例子说明两个自然性质——留在附近和返回——并不相同。本章中$\mathbf{f}$是开集$W \subseteq \mathbb{R}^n$上的$C^1$类函数，$\mathbf{p} \in W$是$\mathbf{x}' = \mathbf{f}(\mathbf{x})$的平衡点（@eq:exu-autonomous），所以$\mathbf{f}(\mathbf{p}) = \mathbf{0}$。我们用$\varphi_t$表示流（@def:exu-flow），用$\lVert \cdot \rVert$表示欧几里得范数，并记$B_r = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert < r \}$为以$\mathbf{p}$为中心的开球。

## 定义

::: definition def:lyap-stable (稳定平衡点)
若对每个$\varepsilon > 0$都存在$\delta > 0$，使得每个$\boldsymbol{\xi} \in B_\delta$的解都对所有$t \ge 0$有定义，且满足下式，则点$\mathbf{p}$称为**稳定平衡点**。
$$ \lVert \varphi_t(\boldsymbol{\xi}) - \mathbf{p} \rVert < \varepsilon \qquad \text{for all } t \ge 0 . $$ {#eq:lyap-stable}
不稳定的平衡点称为**不稳定平衡点**。
:::

::: lean def:lyap-stable
:::

有些书说“李雅普诺夫意义下的稳定”。只需对小$\varepsilon$验证定义，因为对$\varepsilon$成立的$\delta$对更大的值也成立。不稳定是其否定：存在$\varepsilon > 0$，使每个球$B_\delta$都含有一个点，其解在某个时刻$t \ge 0$离开$B_\varepsilon$，或不再存在。只要有一个解离开就够了，即使其他解都留在原处。

::: definition def:lyap-asymptotic (渐近稳定的平衡点)
若点$\mathbf{p}$稳定，且存在$\eta > 0$，使得对每个$\boldsymbol{\xi} \in B_\eta$都有当$t \to \infty$时$\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$，则称它为**渐近稳定的平衡点**。
:::

::: lean def:lyap-asymptotic
:::

第二个条件本身说明$\mathbf{p}$吸引其附近的点。对于线性系统$\mathbf{x}' = A\mathbf{x}$，当所有解趋近于$\mathbf{0}$（@def:stable）时，称A1为稳定系统。用本章的语言来说，这表示$\mathbf{0}$是一个渐近稳定的平衡点。由@cor:jor-stability可知，这种情况恰好发生在$A$的所有特征值的实部均为负时。

@fig:lyap-definitions展示了三种情形。在每个子图中，虚线圆的半径为$\varepsilon$，阴影圆盘的半径为$\delta$。

::: figure fig:lyap-definitions {fig=n4-lyap-definitions width=1.0}
(a) 中心点$x_1' = x_2$，$x_2' = -4 x_1$：轨道是椭圆$4 x_1^2 + x_2^2 = c$，从半径为$\delta = \varepsilon/2$的圆盘内出发的解始终留在半径为$\varepsilon$的圆盘内。(b) 稳定焦点$x_1' = -\frac14 x_1 + x_2$，$x_2' = -x_1 - \frac14 x_2$：解始终靠近$\mathbf{0}$并趋向于它。(c) 系统@ex:lyap-attract：除原点外，每条轨道都趋向平衡点$(1, 0)$，但从略高于该点的位置出发的轨道会绕圆周转一圈。
:::

## 线性系统的例子

::: example ex:lyap-linear-cases (平面线性系统)
设$\mathbf{x}' = A\mathbf{x}$，其中$2 \times 2$矩阵$A$为实矩阵，如@thm:lsys-classification所示。

1. 若两个特征值的实部均为负（即稳定节点或焦点），则$\mathbf{0}$是渐近稳定的。$t \ge 0$的界$\lVert e^{tA} \rVert \le M$给出了具有$\delta = \varepsilon / M$的稳定性。
2. 若$A$的特征值为$\pm i\omega$，其中$\omega > 0$（此时为中心点），则轨道是围绕$\mathbf{0}$的椭圆。解的大小受一个常数乘以其初始大小的限制，因此$\mathbf{0}$是稳定的。除$\mathbf{0}$外，没有解趋向于$\mathbf{0}$，所以它不是渐近稳定的。
3. 若有一个特征值$\lambda$是实数且为正，对应的特征向量为$\mathbf{v}$，则对任意非零常数$s \ne 0$，$\varphi_t(s\mathbf{v}) = s e^{\lambda t} \mathbf{v}$都会离开任意给定的球。因此$\mathbf{0}$是不稳定的。这涵盖了鞍点和不稳定节点两种情况。
:::

在非线性系统中，第九章将$\mathbf{f}$在$\mathbf{p}$附近与它的线性化$A = D\mathbf{f}(\mathbf{p})$进行比较。其关于吸引平衡点的定理指出，当$A$的所有特征值的实部均为负时，$\mathbf{p}$是渐近稳定的。当某个特征值的实部为正时，$\mathbf{p}$是不稳定的。当特征值位于虚轴上时，线性化无法判断。例如，$x' = -x^3$和$x' = x^3$在$0$处具有相同的线性化$x' = 0$。相线图显示，对于第一个方程，$0$是渐近稳定的，而对于第二个方程则是不稳定的。李雅普诺夫函数在平面及$\mathbb{R}^n$中决定了此类情况，其中不存在相线图。

## 吸引还不够。

在一维情形下，一个吸引其附近所有点的平衡点是稳定的。在平面中，这一点不成立。

::: example ex:lyap-attract (吸引且不稳定)
在$W = \mathbb{R}^2 \setminus \{\mathbf{0}\}$上考虑极坐标形式如下的系统
$$ r' = r (1 - r) , \qquad \theta' = \sin^2 (\theta / 2) . $$ {#eq:lyap-attract}
在坐标$x_1 = r\cos\theta$、$x_2 = r\sin\theta$下，该系统为$x_1' = (1 - r) x_1 - \frac12 (r - x_1) x_2 / r$、$x_2' = (1 - r) x_2 + \frac12 (r - x_1) x_1 / r$，因为$\sin^2(\theta/2) = \frac12 (1 - \cos\theta)$。右端在$W$上属于$C^1$类。它唯一的平衡点是$\mathbf{p} = (1, 0)$，在该点处$r = 1$，$\theta = 0$。

每个解都趋向于$\mathbf{p}$。半径满足$r' = r(1 - r)$，因此当$r(0) > 0$时$r(t) \to 1$。角满足$\theta' \ge 0$，而角度方程的平衡点是$2\pi$的整数倍。若$\theta(0) \in (0, 2\pi)$，则角度经过时间@thm:foe-phase-line增到$2\pi$；若$\theta(0) = 0$，则角度保持为$0$。两种情况下都有$\varphi_t(\boldsymbol{\xi}) \to (1, 0)$。

但$\mathbf{p}$不稳定。取$\varepsilon = 1$和任意$\delta > 0$，从$r = 1$出发，初始角$\theta(0) \in (0, \delta)$很小。解始终在单位圆上，其角从$\theta(0)$增到$2\pi$。途中它经过角$\pi$处对应的点$(-1, 0)$，该点到$\mathbf{p}$的距离为$2$。
:::

@fig:lyap-definitions的(c)图展示了这种流动。维诺格拉德曾在整个平面上构造过一个同类例子，其中原点是它唯一的平衡点。这些例子说明，证明渐近稳定性时必须同时证明稳定性。

::: check chk:lyap-stability
1. $0$是$x' = 0$的一个稳定平衡点吗？它是渐近稳定的吗？
2. 证明$0$是$x' = x^2$的一个不稳定平衡点，尽管所有从点$\xi < 0$出发的解都趋向于$0$。
3. 对于哪些实数$a$，$\mathbf{0}$是$x_1' = a x_1$、$x_2' = -x_2$的稳定平衡点？对于哪些$a$，它是渐近稳定的？
:::
