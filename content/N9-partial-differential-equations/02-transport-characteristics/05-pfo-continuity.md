---
title: 守恒量
---

输运方程传递数值：粒子运动路径上，数值$u$保持不变。密度表现不同。若粒子聚集在一起，密度会增加，尽管没有添加新的粒子。保持不变的是总质量。

设$\rho(x, t)$为一种物质的密度，该物质以速度$b(x)$运动。N2的平衡定律给出连续性方程
$$ \rho_t + \operatorname{div}(\rho b) = 0 . $$ {#eq:pfo-continuity}
由乘积法则，它变为$\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$。因此这是一个带源项的输运方程，且两个方程一致当且仅当$(\operatorname{div} b) \rho = 0$。沿粒子路径，$z(t) = \rho(\varphi_t(\xi), t)$满足
$$ z' = -(\operatorname{div} b)(\varphi_t(\xi)) \, z . $$ {#eq:pfo-density-ode}
扩散的流使密度变小。

利奥维尔公式给出了解的几何形式。设$J_t(\xi) = \det D\varphi_t(\xi)$为流的雅可比行列式。它说明在时间$t$时，初始位于$\xi$的小体积已增长了多少，以及
$$ J_t(\xi) = \exp \int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds > 0 . $$ {#eq:pfo-jacobian}

::: proposition prop:pfo-continuity (流动所携带的密度) {lean="none: needs the Liouville formula for the Jacobian of a flow, which Mathlib does not have"}
设$b \colon \mathbb{R}^n \to \mathbb{R}^n$属于类$C^2$，设$x' = b(x)$的每一个最大解对所有时间都存在，且$\rho_0 \in C^1(\mathbb{R}^n)$成立。则@eq:pfo-continuity在$\mathbb{R}^n \times [0, \infty)$上恰有一个属于类$C^1$的解$\rho$，满足$\rho(x, 0) = \rho_0(x)$，即
$$ \rho(x, t) = \rho_0\big( \varphi_{-t}(x) \big) \, J_{-t}(x) , \qquad J_{-t}(x) = \det D\varphi_{-t}(x) . $$ {#eq:pfo-density}
如果$A \subseteq \mathbb{R}^n$是可测的，且$\rho_0$在$A$上可积，则
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho_0(\xi) \, d\xi \qquad (t \ge 0) . $$ {#eq:pfo-mass}
:::

::: proof
唯一性。设$\rho$为一个解。由@eq:pfo-density-ode和@eq:pfo-jacobian
$$ \rho(\varphi_t(\xi), t) = \rho_0(\xi) \exp \Big( -\int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds \Big) = \frac{\rho_0(\xi)}{J_t(\xi)} . $$ {#eq:pfo-density-along}
因为$\varphi_{-t} \circ \varphi_t$是恒等式，链式法则给出$J_{-t}(\varphi_t(\xi)) J_t(\xi) = 1$。结合$x = \varphi_t(\xi)$，得到@eq:pfo-density。

存在性。由@cor:dep-ck和$k = 2$可知，映射$(t, \xi) \mapsto \varphi_t(\xi)$属于$C^2$类。所以作为一阶导数的多项式，$J_{-t}(x)$在$(x, t)$中属于$C^1$类，函数@eq:pfo-density也属于$C^1$类。它在$t = 0$处取值为$\rho_0$，并且满足@eq:pfo-density-along。对@eq:pfo-density-along关于$t$求导：在点$(\varphi_t(\xi), t)$处得到$\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$。所有满足$t \ge 0$的点都有这种形式。

质量。映射$\varphi_t$是$\mathbb{R}^n$的$C^1$微分同胚，且$J_t > 0$。由@thm:cvar-change-of-variables和@eq:pfo-density-along可知，
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho(\varphi_t(\xi), t) \, J_t(\xi) \, d\xi = \int_A \rho_0(\xi) \, d\xi . $$
:::

为什么这里$b$是$C^2$类，而在@thm:pfo-transport中只是$C^1$类？解中含有流的导数。如果$b$只是$C^1$类，那么$J_t$连续，但可能在$x$处没有导数，于是$\rho$不一定是$C^1$类。公式@eq:pfo-mass对@eq:pfo-density的$\rho$仍然成立。

集合$A$随着粒子运动。因此@eq:pfo-mass说明云团的质量不变，而其形状会改变。

::: example ex:pfo-compress (一种压缩流动)
设$n = 1$，$b(x) = -x$。每个粒子都向$0$移动，且$\varphi_t(\xi) = e^{-t}\xi$，$J_t = e^{-t}$。因此
$$ \rho(x, t) = e^{t} \rho_0(e^{t} x) . $$
具有相同$b$的输运方程有解$u(x, t) = g(e^t x)$，不带这个因子。在@fig:pfo-density中，密度的初值是$\rho_0(x) = e^{-x^2}$。位于$-1$和$1$之间的云团收缩成从$-e^{-t}$到$e^{-t}$的区间，其质量保持为$\int_{-1}^{1} e^{-x^2} dx = 1.4936$。
:::

::: figure fig:pfo-density {fig=n9-pfo-density width=0.9}
$\rho = e^t \rho_0(e^t x)$是@ex:pfo-compress在$t = 0$、$0.5$和$1$时的密度。阴影区域是起始于$[-1, 1]$的粒子的质量。每个区域的面积都是$1.4936$。
:::

若$\operatorname{div} b = 0$，则$J_t = 1$：流保持体积（@prop:dep-volume），密度和函数$u$满足同一个方程。这样的流称为不可压缩流。@ex:pfo-shear中的剪切旋转就是这样的流。这时，每个积分$\int h(u(x, t)) \, dx$在$\mathbb{R}^n$上都不随时间变化（只要它存在）（@exr:pfo-square-integral）。

::: check chk:pfo-continuity
1. 设 $b(x) = x$ 在 $\mathbb{R}^3$ 上。计算 $J_t$，并求解 @eq:pfo-continuity。
2. 设$n = 1$，并设$\rho$是满足$\rho_0 > 0$的解。证明$\int_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} \rho \, dx$由@eq:pfo-continuity和积分上限、下限都移动的积分求导法则可得为常数。
3. $b(x) = (x_2, -\sin x_1)$在$\mathbb{R}^2$上的场是不可压缩的吗？
:::
