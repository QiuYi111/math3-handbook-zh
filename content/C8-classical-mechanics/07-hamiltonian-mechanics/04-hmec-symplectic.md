---
title: 相空间及其标准形式
---

哈密顿方程在每一个自然坐标系中形式相同。其背后是$T^*Q$上的一个几何对象，即G4的辛$2$形式。

## 标准形式

我们回顾三个事实。在$T^*Q$上，全纯一形式$\lambda$在每个自然坐标系中都等于$\sum p_i\,dq^i$（@def:dfm-tautological-form）。标准形式是$\omega = -d\lambda$。在每个自然坐标系中，由@thm:dfm-symplectic-canonical可得，
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i . $$ {#eq:hmec-omega}
它是一个辛形式（@def:dfm-symplectic-form）：它是闭合的，且$i_X\omega = 0$仅在$X = 0$时成立。因此，一个光滑函数$H$恰好对应一个哈密顿向量场$X_H$，满足$i_{X_H}\omega = dH$（@def:dfm-hamiltonian-field）。

::: definition def:hmec-phase-space (相空间)
配置空间为$Q$的系统的**相空间**是余切丛$T^*Q$，并带形式$\omega = -d\lambda$。更一般地，相空间是带有辛形式$\omega$的流形$P$。其上的哈密顿函数是$P$上的光滑函数$H$，也可能依赖于$t$。它的运动是$z' = X_H(z)$的解，其中$X_H$在每个时刻取值。
:::

对于单摆，$Q = S^1$，而$T^*S^1$是一个圆柱面，如@fig:hmec-cotangent所示。角度绕圆柱转，动量是高度。@fig:hmec-opening在$q = \pm\pi$处的两端在圆柱面上是同一条线，两个鞍点是同一个点。

::: figure fig:hmec-cotangent {fig=c8-hmec-cotangent width=0.62}
单摆的相空间$T^*S^1$，能级为$H = \frac12p^2 - \cos q$。每条竖线是一个余切空间$T_q^*S^1$。分界线$H = 1$两次经过顶部的静止状态。其内部阴影部分的摆动面积为$16$，而旋转绕圆柱进行。
:::

::: proposition prop:hmec-coordinates (无坐标的哈密顿方程)
1. 在$T^*Q$的每个自然坐标系中，$z' = X_H(z)$的解就是哈密顿方程@eq:hmec-hamilton的解。因此，这些方程在所有自然坐标系中形式相同。
2. 设$F \colon P \to P'$是相空间之间的微分同胚，满足$F^*\omega' = \omega$，并设$H'$是$P'$上的函数。那么$F$把$H' \circ F$的运动映为$H'$的运动。
:::

::: proof
1. 设$X$沿$q^i$的分量为$a^i$，沿$p_i$的分量为$b_i$。由@eq:hmec-omega，$i_X\omega = \sum(a^i\,dp_i - b_i\,dq^i)$。这恰好就是$dH$，当且仅当$a^i = \partial H/\partial p_i$且$b_i = -\partial H/\partial q^i$。定义$X_H$时没有用到坐标卡。
2. 设$X$是$H' \circ F$的哈密顿场，设$Y = F_*X$是$P'$上$F$把它映到的场。则$F^*(i_Y\omega') = i_X(F^*\omega') = i_X\omega = d(H' \circ F) = F^*dH'$。由于$F$是微分同胚，$i_Y\omega' = dH'$，所以$Y = X_{H'}$。
:::

::: pitfall pit:hmec-conventions (符号约定与 q 的坐标卡片)
有些书籍定义了$\omega = d\lambda = \sum dp_i \wedge dq^i$，或通过$i_{X_H}\omega = -dH$来定义$X_H$。无论进行哪一种改变，哈密顿方程都保持不变。若只进行一次改变，每个箭头都会发生反转。本书采用$\omega = -d\lambda$和$i_{X_H}\omega = dH$。此外，一个新的$Q$图表会将$p$与$q$进行变换。如果你对$q$使用极坐标，并保持$p_x$和$p_y$不变，那么@eq:hmec-hamilton就不成立。
:::

::: example ex:hmec-polar-chart (平面上的极坐标)
在去掉$0$上各点的$T^*\mathbb{R}^2$上，余向量$p_x\,dx + p_y\,dy$等于$p_r\,dr + p_\theta\,d\theta$。由$x = r\cos\theta$和$y = r\sin\theta$可得$p_r = (xp_x + yp_y)/r$和$p_\theta = xp_y - yp_x$。由于$\lambda$是$T^*Q$上的一形式，$dx \wedge dp_x + dy \wedge dp_y = dr \wedge dp_r + d\theta \wedge dp_\theta$不必再做任何计算。
:::

## 一个不是余切丛的相空间

设$S^2$是$\mathbb{R}^3$中的单位球面，取外向定向及其面积形式。
$$ \omega_u(a, b) = \det(u, a, b) , \qquad a, b \in T_uS^2 . $$ {#eq:hmec-sphere-form}
它是闭的，因为它是曲面上的一个$2$-形式。它是辛的，因为$\omega_u(a, u \times a) = \lvert a\rvert^2$。

::: proposition prop:hmec-sphere (球面上的高度)
设$n$为单位向量，$H(u) = n \cdot u$。在$S^2$上，形式为@eq:hmec-sphere-form，$X_H(u) = n \times u$。它在时间$t$内的流动是关于$n$的旋转，从$n$的末端看为逆时针方向，角度为$t$。更一般地，若$F$在$S^2$附近是一个光滑函数，则其限制的场为$X_F(u) = \nabla F(u) \times u$。形式$\omega$不是$d\alpha$的任何$1$-形式$\alpha$在$S^2$上的。
:::

::: proof
向量$\nabla F(u) \times u$垂直于$u$，因此它属于$T_uS^2$。对于$b \in T_uS^2$，
$$ \det(u, \nabla F \times u, b) = b \cdot \bigl( u \times (\nabla F \times u) \bigr) = b \cdot \bigl( \nabla F - (u \cdot \nabla F)u \bigr) = b \cdot \nabla F = dF(b) . $$
所以$i_{X_F}\omega = dF$。对于$F(u) = n \cdot u$，梯度是$n$。方程$u' = n \times u$保持$n \cdot u$，并使$u$中垂直于$n$的部分以角速度$1$绕$n$正向旋转。若$\omega = d\alpha$，则由@thm:stk-stokes可得$\int_{S^2}\omega = 0$，因为$S^2$没有边界。但这个积分就是面积$4\pi$。
:::

::: lean prop:hmec-sphere
:::

在$T^*Q$上，标准形式是$-d\lambda$。因此，带有面积形式的球面不是带有标准形式的余切丛。它仍是一个相空间：其上的每个函数都给出一个流，后两节的定理对它也成立。对于$n = e_3$，该命题与@eq:dfm-rotation-interior一致，@fig:hmec-sphere展示了这个流。

::: figure fig:hmec-sphere {fig=c8-hmec-sphere width=0.55}
高度$H(u) = u_3$在单位球面上的流。$H$的等值线是纬线圈。所有点都以相同的角速度绕轴旋转。阴影区域移到较深的区域，其面积保持不变。
:::

极点是静止状态，因为$H$沿球面的梯度只在这些点处为零。

::: check chk:hmec-symplectic
1. 求$T^*\mathbb{R}$上对应$H = qp$的$X_H$，并求它的流。哪些曲线承载了运动？
2. 证明 $F(q, p) = (-p, q)$ 保持 $dq \wedge dp$。它将 $\frac12(p^2 + \nu^2q^2)$ 的运动映射到哪个函数？
3. 求单位球面上$H(u) = \frac12u_3^2$的场。哪些点是静止的？
:::
