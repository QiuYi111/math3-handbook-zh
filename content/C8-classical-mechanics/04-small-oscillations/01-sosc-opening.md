---
title: 在平衡附近
---

单摆可以在最低点静止，轻轻一推，就只产生很小的运动。它也可以在最高点静止，但最小的推力就会使它下落。本节说明哪些平衡属于第一类。

## 系统能在何处静止

设$(Q, L)$是子系统$L = T - U$的一个自然力学系统。动能矩阵$(g_{ij}(q))$是正定的，因此由@prop:lagm-second-order-field可知，运动是$TQ$上光滑向量场$Z$的积分曲线。如果常值曲线$\gamma(t) = p$是一个运动，那么点$p \in Q$就是该系统的一个平衡点。此时系统的状态是$TQ$中的点$(p, 0)$，其中位置为$p$，速度为$0$。

::: proposition prop:sosc-equilibria (自然系统的平衡)
点$p \in Q$是$L = T - U$的平衡点，当且仅当$p$是$U$的临界点，即$dU(p) = 0$。向量场$Z$的零点就是满足$dU(p) = 0$的点$(p, 0)$。
:::

这一点将在@exr:sosc-equilibria中证明。@ex:lagm-double-pendulum的双摆有$U = -2\cos\theta_1 - \cos\theta_2$，其临界点满足$\sin\theta_1 = \sin\theta_2 = 0$。因此环面上有四个平衡点，两根杆各自向下或向上。

## 极小值是稳定的

稳定性是状态的属性，也就是同时涉及位置和速度。在自然坐标卡中，如果$(p, 0)$是$Z$的稳定平衡（@def:lyap-stable），那么平衡点$p$就是稳定的。也就是说，从$p$附近以很小的速度出发，运动将始终保持在$p$附近，并且速度很小，对所有$t \ge 0$都如此。换坐标卡不会改变结论，因为坐标变换在两个方向上都连续。

::: theorem thm:sosc-lagrange-dirichlet (拉格朗日与狄利克雷)
如果自然力学系统的势能$U$在$p$处有严格局部极小值，那么$p$是稳定的平衡点。
:::

这就是**拉格朗日-狄利克雷定理**。思路是：能量是一个李雅普诺夫函数（@def:lyap-function）。取
$$ V(q, v) = E(q, v) - U(p) = T(q, v) + \bigl( U(q) - U(p) \bigr) $$ {#eq:sosc-lyapunov}
其中$q$在$p$附近。这两项都非负。因为极小值是严格的，所以两项只在$(p, 0)$处同时为零。能量沿每条运动不变，所以$\dot{V} = 0$。证明见@exr:sosc-lagrange-dirichlet。@fig:sosc-well以一维情形说明原因：能量小的运动被困在势阱里。

::: figure fig:sosc-well {fig=c8-sosc-well width=0.95}
系统$q'' = -U'(q)$满足$U = \frac12q^2 - \frac13q^3$。（a）势能在$0$处有严格极小值，在$1$处有极大值，其高度为$\frac16$。（b）当$E = 0.02$、$0.07$和$0.13$取这些值时，$E = \frac12v^2 + U$的等值线包含围绕$(0, 0)$的闭合曲线（实线）。等值线$\frac16$（虚线）经过$(1, 0)$。任何能量满足$E > \frac16$的运动都会逃逸。
:::

$U$的海森矩阵给出一个快速判定方法。如果$U$在临界点$p$处的二阶导数矩阵是正定的，那么$U$在该点有严格局部极小值（@thm:second-derivative-test-rn），并且$p$是稳定的。对于两根杆都竖直向下的双摆，这个矩阵是以$2$和$1$为对角元的对角矩阵。因此这个平衡是稳定的。

## 最大值是不稳定的

::: proposition prop:sosc-maximum-unstable (在最大值处的不稳定性)
设$p$是$U$的临界点，它在某坐标图中的二阶导数矩阵是负定的。那么$p$是不稳定平衡。
:::

::: proof
取一个满足$q(p) = 0$的坐标图，令$U_0$是$U$在$0$处的二阶导数矩阵。我们使用切塔耶夫定理（@thm:lyap-chetaev），所用函数为
$$ V(q, v) = \sum_i q^i p_i , \qquad p_i = \frac{\partial L}{\partial v^i} = \sum_j g_{ij}(q)v^j . $$
沿一条运动$p_i' = \partial L/\partial q^i$，所以
$$ \dot{V} = \sum_i v^i p_i + \sum_i q^i\frac{\partial L}{\partial q^i} = 2T(q, v) + \tfrac12\sum_{i,j,k} q^i\frac{\partial g_{jk}}{\partial q^i}v^j v^k - \sum_i q^i\frac{\partial U}{\partial q^i} . $$
在$0$附近存在常数$c, C > 0$满足$2T \ge c\lVert v\rVert^2$，并且第二项不超过$-C\lVert q\rVert\lVert v\rVert^2$。第三项为$-q \cdot U_0q$加上一个误差项，该误差项为$o(\lVert q\rVert^2)$。由于$-U_0$是正定的，因此对某个$c' > 0$，当$0$足够接近时它至少为$c'\lVert q\rVert^2$。所以存在一个以$(0, 0)$为中心的球$B_r$，其闭包包含在坐标图的定义域内，使得$\dot{V} > 0$在$B_r$上成立，中心点除外。

设$G$是$B_r$中满足$V > 0$的所有点组成的集合。它是开集。当$s > 0$很小且$x \ne 0$任意时，点$(sx, sx)$属于$G$，因为$V(sx, sx) = s^2\sum g_{ij}(sx)x^i x^j > 0$。因此，以$(0, 0)$为中心的每个球都与$G$相交。在$G$上，$V$和$\dot{V}$都为正；而在$B_r$中属于$G$的边界点上，由连续性有$V = 0$。所以$(0, 0)$是不稳定的。
:::

根据这个命题，两根杆都竖直向上的双摆是不稳定的。在它的另外两个平衡位置，海森矩阵有一个正元素和一个负元素，所以这两个结论都不适用。第4.3节会再讨论它们。

::: pitfall pit:sosc-converse (该定理没有说明的内容)
极小值必须是严格的。对于$Q = \mathbb{R}$，$L = \frac12v^2$和$U = 0$，每个点都是局部极小值。但这些运动为$q = a + bt$，当$b \ne 0$时它们会离开每个有界邻域。所以没有稳定的点。

逆命题不成立。设$U(q) = e^{-1/q^2}\cos(1/q)$对$q \ne 0$成立，且$U(0) = 0$。这个函数是光滑的，并且在任意接近$0$的地方取负值，所以$0$不是局部极小值。但$0$仍是稳定的。对于满足$a = 1/(2\pi k)$、$k \ge 1$的点$\pm a$，势能的值为$h = e^{-1/a^2}$，且在它们之间$\lvert U\rvert \le h$。从它们之间出发且能量小于$h$的运动永远不会到达$\pm a$，并且$\frac12v^2 = E - U(q) < 2h$。当$k$增大时，$a$和$h$都趋于$0$。
:::

::: check chk:sosc-opening
1. 求$L = \frac12v^2 - \frac14(q^2 - 1)^2$在$\mathbb{R}$上的平衡点，并判断每个平衡点的稳定性。
2. 一个球静止在水平桌面上。它的势能在那里达到最小值。这种平衡是否在@def:lyap-stable的意义上是稳定的？
3. 在证明@prop:sosc-maximum-unstable时，计算单摆$L = \frac12v^2 - \cos q$在其最高点$q = 0$处的$V$和$\dot{V}$。
:::
