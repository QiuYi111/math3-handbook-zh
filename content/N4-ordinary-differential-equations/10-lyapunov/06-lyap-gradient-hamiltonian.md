---
title: 梯度系统与哈密顿系统
---

有两类大系统自带李雅普诺夫函数。在梯度系统中，场指向函数 $V$ 的下坡方向，所以 $V$ 沿每个解减小。在哈密顿系统中，场沿着函数 $H$ 的等值集，所以 $H$ 保持不变。单摆属于第二类，摩擦使它转向第一类。

## 梯度系统

::: definition def:lyap-gradient-system (梯度系统)
设$V \colon W \to \mathbb{R}$在开集$W \subseteq \mathbb{R}^n$上属于类$C^2$。该系统
$$ \mathbf{x}' = -\nabla V(\mathbf{x}) $$ {#eq:lyap-gradient}
是$V$的**梯度系统**。
:::

::: lean def:lyap-gradient-system
:::

场 $-\nabla V$ 属于 $C^1$ 类，所以解存在且唯一。平衡点是 $V$ 的临界点，即梯度为零的点。由 @eq:lyap-vdot，
$$ \dot V = \nabla V \cdot (-\nabla V) = -\lVert \nabla V \rVert^2 , $$ {#eq:lyap-gradient-vdot}
并且它在每个不是平衡点的点处都是负的。在正则点处，场与过该点的 $V$ 的等值集正交，并指向值更低的方向。

::: proposition prop:lyap-gradient (梯度系统的性质) {lean="none: this library has only that `V` does not increase along a solution, not the statements on minima and limit points"}
设$\mathbf{x}' = -\nabla V(\mathbf{x})$是定义在$W$上的梯度系统。

1. 沿每一条非平衡解，$V$严格递减。特别地，该系统除了平衡点外，没有周期解。
2. 如果$\mathbf{p}$是$V$的一个严格局部极小值，且在$\mathbf{p}$附近没有其他$V$的临界点，则$\mathbf{p}$是渐近稳定的。
3. 若一个解对所有$t \ge 0$都保持在$W$的紧子集中，则其每一个极限点都是平衡点。
:::

::: proof
1. 过满足 $\nabla V \ne \mathbf{0}$ 的点的解，由唯一性永远不会到达平衡点。所以 @eq:lyap-gradient-vdot 在每一时刻都是负的，且 $V(\mathbf{x}(t))$ 严格递减。周期为 $T > 0$ 的周期解将满足 $V(\mathbf{x}(T)) = V(\mathbf{x}(0))$。

2. 选取一个球 $B_r$ 关于 $\mathbf{p}$ 在 $W$ 上，其中 $V(\mathbf{x}) > V(\mathbf{p})$ 对 $\mathbf{x} \ne \mathbf{p}$，且 $\nabla V(\mathbf{x}) \ne \mathbf{0}$ 对 $\mathbf{x} \ne \mathbf{p}$。则 $V - V(\mathbf{p})$ 是在 $\mathbf{p}$ 上关于 $B_r$ 的严格李雅普诺夫函数，由 @eq:lyap-gradient-vdot 所得。应用 @thm:lyap-asymptotic。

3. 设 $\mathbf{x}(t)$ 保持在紧集 $K$ 中。如同 @thm:lyap-lasalle 的证明中那样，$V(\mathbf{x}(t))$ 递减到极限 $L$，在 $\omega(\boldsymbol{\xi})$ 上有 $V = L$，并且在 $\omega(\boldsymbol{\xi})$ 的每一点处有 $\dot V = 0$，因为 $\omega(\boldsymbol{\xi})$ 是不变集（@lem:lyap-limit-set）。由 @eq:lyap-gradient-vdot，在那些点处 $\nabla V = \mathbf{0}$。
:::

平衡点 $\mathbf{p}$ 处的线性化是 $A = -D^2 V(\mathbf{p})$，即取 $V$ 的负海森矩阵。它是对称的（@prop:hessian-symmetric），所以其特征值是实数。因此，在海森矩阵可逆的平衡点附近，梯度系统没有螺旋也没有中心。当海森矩阵正定时，$\mathbf{p}$ 是严格局部极小点（@thm:second-derivative-test-rn），且 $A$ 的所有特征值都是负的。

::: example ex:lyap-gradient-two-wells (双势阱)
在 $\mathbb{R}^2$ 上取 $V = x_1^4 - 2 x_1^2 + x_2^2$。梯度系统是
$$ x_1' = 4 x_1 - 4 x_1^3 , \qquad x_2' = -2 x_2 . $$
临界点是 $\mathbf{0}$ 和 $(\pm 1, 0)$。在 $(\pm 1, 0)$ 处，海森矩阵是 $\operatorname{diag}(8, 2)$，所以这些点是严格极小点，且 $V = -1$，它们是渐近稳定的。在 $\mathbf{0}$ 处，海森矩阵是 $\operatorname{diag}(-4, 2)$，线性化 $\operatorname{diag}(4, -2)$ 是一个鞍点。

这里两个方程不耦合，我们可以精确求出吸引域。$x_1' = 4 x_1 (1 - x_1^2)$（@thm:foe-phase-line）的相线表明，当 $x_1(0) > 0$ 时有 $x_1(t) \to 1$，当 $x_1(0) < 0$ 时有 $x_1(t) \to -1$。还有 $x_2(t) = x_2(0) e^{-2t} \to 0$。所以 $(1, 0)$ 的吸引域是半平面 $x_1 > 0$，$(-1, 0)$ 的吸引域是半平面 $x_1 < 0$。$x_2$ 轴上的解趋于鞍点。@fig:lyap-gradient 展示了轨道。
:::

::: figure fig:lyap-gradient {fig=n4-lyap-gradient width=1.0}
$V = x_1^4 - 2 x_1^2 + x_2^2$的梯度系统。$V$的等值线图绘制于$V = -0.75, -0.4, 0, 0.6, 1.6$上，曲线$V = 0$是一条经过鞍点$\mathbf{0}$的八字形曲线。轨道（带重音）垂直穿过等值线，并沿其一侧流向最低点。$x_2$轴分隔了两个吸引盆地。
:::

## 哈密顿系统

设 $n = 2m$，并将 $\mathbf{x} = (\mathbf{u}, \mathbf{v})$ 用 $\mathbf{u}, \mathbf{v} \in \mathbb{R}^m$ 表示。设
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , $$
用$m \times m$块$0$和$I$。然后$J^{\mathsf T} = -J$。

::: definition def:lyap-hamiltonian (哈密顿系统) {lean="none: this library has it only in the plane, not in every even dimension"}
设$H \colon W \to \mathbb{R}$在开集$W \subseteq \mathbb{R}^{2m}$上属于类$C^2$。该系统
$$ \mathbf{x}' = J \nabla H(\mathbf{x}) , \qquad \text{that is,} \qquad \mathbf{u}' = \frac{\partial H}{\partial \mathbf{v}} , \quad \mathbf{v}' = -\frac{\partial H}{\partial \mathbf{u}} , $$ {#eq:lyap-hamiltonian}
是$H$的**哈密顿系统**。函数$H$是它的哈密顿函数。
:::

单摆$x_1' = x_2$、$x_2' = -\sin x_1$是能量$H = \frac12 x_2^2 + 1 - \cos x_1$的哈密顿系统，具有$m = 1$。在平面中，$J \nabla H$是梯度顺时针旋转90度，因此该场与$H$的等值线相切。

::: proposition prop:lyap-hamiltonian (哈密顿系统的性质) {lean="none: this library has only that `H` is constant along the solutions in the plane, not the stability of the extrema of `H`"}
设$\mathbf{x}' = J \nabla H(\mathbf{x})$是定义在$W$上的哈密顿系统。

1. $H$是一个一阶积分：它在每条解上都是常数。
2. 如果$\mathbf{p}$是$H$的严格局部极小值或严格局部极大值，则$\mathbf{p}$是一个平衡点，且该平衡点是稳定的，但不是渐近稳定的。
:::

::: proof
1. 由@eq:lyap-vdot，$\dot H = \nabla H \cdot J \nabla H = \nabla H^{\mathsf T} J \nabla H$。这个数等于其转置$\nabla H^{\mathsf T} J^{\mathsf T} \nabla H = -\dot H$，所以$\dot H = 0$。

2. 在局部极值点$\nabla H(\mathbf{p}) = \mathbf{0}$，因此$\mathbf{p}$是平衡点。设$\mathbf{p}$为严格局部最小值。在点$\mathbf{p}$的某个邻域$B_r$内，函数$H - H(\mathbf{p})$除在$\mathbf{p}$处外均为正，且其沿解的导数为$0$。因此它是一个李雅普诺夫函数，且$\mathbf{p}$由@thm:lyap-stability稳定。对于严格极大值，使用$H(\mathbf{p}) - H$，它也沿解保持不变。

假设$\mathbf{p}$是渐近稳定的，从$B_\eta$出发的每一个解都趋向于$\mathbf{p}$。对于$\boldsymbol{\xi} \in B_\eta$、$H(\boldsymbol{\xi}) = H(\varphi_t(\boldsymbol{\xi})) \to H(\mathbf{p})$，因此有$H(\boldsymbol{\xi}) = H(\mathbf{p})$。对于$\boldsymbol{\xi} \ne \mathbf{p}$接近$\mathbf{p}$的情况，这与严格极值相矛盾。
:::

该命题比线性化说明得更多。在平衡点处，线性化为$A = J \, D^2 H(\mathbf{p})$。对于$m = 1$，其迹为$0$，因此其特征值为$\pm \lambda$，具有$\lambda$实部或纯虚部。当海森矩阵正定时，特征值为纯虚数，线性化无法判断（第10.1节）。$J \nabla H$的散度也为$0$，因此由@thm:dep-liouville可知，每一次时间$t$映射的导数的行列式为$1$：流保持面积。

::: example ex:lyap-double-well (一个双阱中的粒子)
取$H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$。哈密顿系统是
$$ x_1' = x_2 , \qquad x_2' = x_1 - x_1^3 . $$
它描述了一个处在势能$\frac14 x_1^4 - \frac12 x_1^2$中的粒子，该势能具有位于$x_1 = \pm 1$处的两个阱。平衡点为$\mathbf{0}$和$(\pm 1, 0)$。在$(\pm 1, 0)$处，函数$H$的海森矩阵为$\operatorname{diag}(2, 1)$，因此这些点是严格极小值点，且具有$H = -\frac14$。根据@prop:lyap-hamiltonian，这些点是稳定的，但不是渐近稳定的。其线性化系统的特征值为$\pm i\sqrt2$。

在$\mathbf{0}$处，线性化为$x_1' = x_2$，$x_2' = x_1$，特征值为$\pm 1$，因此$\mathbf{0}$是不稳定的。每条轨道位于$H$的一个等值线内。对于$-\frac14 < c < 0$，等值线$H = c$由两个闭合曲线组成，分别位于两个势阱中；而对于$c > 0$，等值线则是一个围绕两个势阱的闭合曲线。该场在这些曲线上不为零，因此每条曲线都是一个周期轨道。@fig:lyap-hamiltonian展示了它们。对比@fig:lyap-gradient：相同函数的梯度系统其轨道穿过等值线，而哈密顿系统则沿等值线运动。
:::

::: figure fig:lyap-hamiltonian {fig=n4-lyap-hamiltonian width=1.0}
哈密顿系统$H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$。轨道是两个阱内的等值曲线$H = -0.2$和$-0.1$，以及环绕两个阱的轨道$H = 0.15$和$0.6$。这些轨道顺时针运行。八字形轨道$H = 0$（重音）由鞍点$\mathbf{0}$及两条趋近于它的轨道组成，分别在$t \to \infty$和$t \to -\infty$处趋近。
:::

::: pitfall pit:lyap-euler-energy (数值方法可以改变系统的稳定性。)
哈密顿系统的计算轨道不一定会保持$H$不变。例如，对于$x_1' = x_2$、$x_2' = -x_1$，用步长$h$做一步欧拉法，会把$(x_1, x_2)$映射到$(x_1 + h x_2, x_2 - h x_1)$。简单计算可得$(x_1 + h x_2)^2 + (x_2 - h x_1)^2 = (1 + h^2)(x_1^2 + x_2^2)$。因此，计算点会向外螺旋，原本稳定的中心看起来不稳定。经典龙格-库塔方法（@alg:foe-rk4）对$H$的改变小得多，但也不能精确保持它。在相信一幅轨道图之前，请先检查沿计算轨道的$H$值。
:::

::: check chk:lyap-gradient-hamiltonian
1. $x_1' = -2 x_1$、$x_2' = -4 x_2$是梯度系统吗？$x_1' = x_2$、$x_2' = -x_1$是吗？
2. 求$x_1' = x_2$、$x_2' = -x_1 + x_1^2$的一个哈密顿量$H$。哪些平衡点是稳定的？
3. 梯度系统在平衡点处的线性化可以具有特征值$\pm i$吗？
:::
