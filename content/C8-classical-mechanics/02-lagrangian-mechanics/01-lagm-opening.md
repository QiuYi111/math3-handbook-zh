---
title: 约束与构型
---

一个由$N$个点组成、位于空间中的系统具有位置$\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N) \in \mathbb{R}^d$，其中$d = 3N$；若点位于平面内，则$d = 2N$。杆、导轨和曲面都不允许点自由移动。本节描述允许的位置，它们满足@arnold1989[§§17-18]。

## 完整约束

摆长为$\ell$的单摆满足方程$x^2 + y^2 = \ell^2$。这是一个位置之间的方程，其中不出现速度。

::: definition def:lagm-holonomic-constraint (完整约束)
设$W \subseteq \mathbb{R}^d$为开集，设$\mathbf{g} = (g_1, \dots, g_k) \colon W \to \mathbb{R}^k$为光滑函数，设$\mathbf{c}$为$\mathbf{g}$的正则值，且$\mathbf{g}^{-1}(\mathbf{c})$非空。由$\mathbf{g}$和$\mathbf{c}$给出的**完整约束**是位置满足的条件
$$ \mathbf{g}(\mathbf{x}(t)) = \mathbf{c} \qquad \text{at every time } t . $$ {#eq:lagm-constraint}
:::

::: lean def:lagm-holonomic-constraint
:::

在正则值处，水平集上每一点的梯度$\nabla g_1(\mathbf{x}), \dots, \nabla g_k(\mathbf{x})$线性无关。因此，即使是一阶情况下，约束方程也不会重复。

::: definition def:lagm-configuration-space (配置空间)
**配置空间**是具有约束 @eq:lagm-constraint 的系统的 $Q = \mathbf{g}^{-1}(\mathbf{c})$。根据 @thm:sie-regular-level-set，它是 $\mathbb{R}^d$ 中的一个嵌入子流形，维度为 $n = d - k$，其切空间为
$$ T_{\mathbf{x}}Q = \{ \mathbf{v} \in \mathbb{R}^d : \nabla g_j(\mathbf{x}) \cdot \mathbf{v} = 0 \text{ for } j = 1, \dots, k \} . $$ {#eq:lagm-tangent}
无约束时，$Q$是$\mathbb{R}^d$中的开集。数$n$是该系统的自由度数。
:::

::: lean def:lagm-configuration-space
:::

::: example ex:lagm-spaces (四个配置空间)
1. 平面单摆：$\lvert\mathbf{x}\rvert^2 = \ell^2$在$\mathbb{R}^2$中。梯度$2\mathbf{x}$在该处不等于$\mathbf{0}$。所以$Q$是一个圆，且$n = 1$。
2. 球面摆：杆可在任意方向转动：$\lvert\mathbf{x}\rvert^2 = \ell^2$在$\mathbb{R}^3$中。所以$Q$是一个球面（@thm:smf-sphere），且$n = 2$。
3. 平面双摆：$\lvert\mathbf{x}_1\rvert^2 = \ell_1^2$和$\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert^2 = \ell_2^2$在$\mathbb{R}^4$中。梯度$(2\mathbf{x}_1, \mathbf{0})$和$2(\mathbf{x}_1 - \mathbf{x}_2, \mathbf{x}_2 - \mathbf{x}_1)$线性无关，因为$\mathbf{x}_1 \ne \mathbf{0}$和$\mathbf{x}_2 \ne \mathbf{x}_1$。所以$n = 2$。在@exr:lagm-torus中请你证明$Q$是由$T^2$给出的环面@ex:smf-torus。
4. 具有一个固定点$\mathbf{0}$的刚体：设刚体在第一个位置时其各点位于$\mathbf{b}_1, \dots, \mathbf{b}_N$，且不全部位于过$\mathbf{0}$的一条直线上。其他每个位置都是$\mathbf{x}_i = A\mathbf{b}_i$，对应恰好一个旋转$A$。因此$Q = SO(3)$是一个$3$维紧致流形（@thm:smf-so3）。自由刚体还具有其质心的位置，且$Q = \mathbb{R}^3 \times SO(3)$的维数为$6$。
:::

在第4部分中，我们没有写出位置之间的方程。重要的是流形本身，而不是把它切出来的函数$\mathbf{g}$。

## 广义坐标

::: definition def:lagm-generalized-coordinates (广义坐标)
具有配置空间$Q$的系统的**广义坐标**是$Q$的一个光滑坐标卡的坐标$q = (q^1, \dots, q^n)$。在该坐标卡中描述运动时，我们写出$q(t)$，并用$q'(t)$表示广义速度。该坐标卡的逆映射是从$\mathbf{x} = \mathbf{X}(q)$到$\mathbb{R}^d$的映射，向量$\partial \mathbf{X}/\partial q^i$构成$T_{\mathbf{x}}Q$的一组基。
:::

::: lean def:lagm-generalized-coordinates
:::

最后一条结论成立，因为$\mathbf{X}$是$Q$在一个坐标卡中的包含映射。这个包含映射是一个浸入，其微分把坐标向量映到$\partial\mathbf{X}/\partial q^i$。@fig:lagm-pendulums展示了三个单摆的坐标。角度从最低位置量起，第三个轴指向向上：
$$ \begin{aligned} \text{pendulum:} \quad & \mathbf{X}(q) = \ell(\sin q, -\cos q) , \\ \text{double pendulum:} \quad & \mathbf{X}_1 = \ell(\sin\theta_1, -\cos\theta_1) , \quad \mathbf{X}_2 = \mathbf{X}_1 + \ell(\sin\theta_2, -\cos\theta_2) , \\ \text{spherical pendulum:} \quad & \mathbf{X}(\theta, \varphi) = \ell(\sin\theta\cos\varphi, \sin\theta\sin\varphi, -\cos\theta) . \end{aligned} $$ {#eq:lagm-pendulum-charts}
这个双摆由两个等长的杆组成。它的两个角度都是从竖直方向测量的，而$\theta_2$不是从上杆测量的。

::: figure fig:lagm-pendulums {fig=c8-lagm-pendulums width=1.0}
三个单摆及其广义坐标。（a）一个角度$q$。（b）两个角度，都从竖直方向量起。（c）角度$\theta$从竖直方向量起，角度$\varphi$绕它转动。虚线圆表示$\theta$相同的所有位置构成的圆。
:::

::: pitfall pit:lagm-one-chart (一张图表往往不够。)
角度$q$在$(-\pi, \pi)$中取不到竖直位置，而且没有一张坐标卡能覆盖整个圆、环面或球面。坐标$\theta, \varphi$在两极处也失效，因为那里$\partial\mathbf{X}/\partial\varphi = \mathbf{0}$。坐标失效并不是力学失效：在极点附近，你可以改用另一张坐标卡，例如$(x, y)$。
:::

并非每个约束都是完整约束。在桌面上滚动的圆盘，其速度之间有一个方程。在@exr:lagm-rolling-disk中请你证明，无法用位置之间的方程来代替它。

::: check chk:lagm-opening
1. 两个点在空间中运动，并由一根长为$1$的杆连接。求$Q$的维数。它是什么流形？
2. 对于$\mathbb{R}^2$上的$g(x, y) = x^2 - y^2$，$g = 0$是否按@def:lagm-holonomic-constraint的定义是完整约束？$g = 1$呢？
3. 计算球面单摆的$\partial\mathbf{X}/\partial\theta$和$\partial\mathbf{X}/\partial\varphi$，并验证它们与球面相切。
:::
