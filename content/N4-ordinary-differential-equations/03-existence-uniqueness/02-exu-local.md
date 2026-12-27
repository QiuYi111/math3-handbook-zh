---
title: 局部存在性与唯一性
---

N3的局部定理给出了初始时刻右侧一个短时间区间的解。本节补充左侧部分，并对定义在开集上的系统给出该定理。它还证明了若两个解在某一时刻相等，则它们在整个共同存在的区间上都相等。这两个陈述构成了本章其余内容的基础。

## 定理

::: theorem thm:exu-picard-lindelof (方程组的Picard–Lindelöf定理)
设$\mathbf{f} \colon U \to \mathbb{R}^n$连续，且关于$\mathbf{x}$局部利普希茨，设$(t_0, \mathbf{x}_0) \in U$。取$a, r > 0$，使得盒子
$$ R = [t_0 - a, t_0 + a] \times \bar B(\mathbf{x}_0, r) $$
包含于$U$，设$M > 0$是$\lVert \mathbf{f} \rVert$在$R$上的上界，设$h = \min(a, r/M)$。则初值问题@eq:exu-system、@eq:exu-initial在$[t_0 - h, t_0 + h]$上有唯一解，且其值在$\bar B(\mathbf{x}_0, r)$中。Picard迭代一致收敛到它。
:::

::: proof
盒子$R$是紧的，因此@lem:exu-compact-lipschitz给出$\mathbf{f}$在$R$上的利普希茨常数$L$。由@thm:cmap-picard-local知，在$[t_0, t_0 + h]$上有唯一解$\mathbf{x}_+$，其值在球内。N3用的是最大范数；对别的范数，同样的证明也成立，因为它只用到三角不等式和积分范数的上界。

在左侧，令反射框中的 $\mathbf{g}(s, \mathbf{y}) = -\mathbf{f}(2t_0 - s, \mathbf{y})$。它具有相同的上界 $M$ 和相同的常数 $L$。一个映射 $\mathbf{x}$ 在 $[t_0 - h, t_0]$ 上解了 $\mathbf{f}$，当且仅当 $\mathbf{y}(s) = \mathbf{x}(2t_0 - s)$ 解 $\mathbf{y}' = \mathbf{g}(s, \mathbf{y})$，$\mathbf{y}(t_0) = \mathbf{x}_0$ 在 $[t_0, t_0 + h]$ 上成立，由链式法则可知。因此，存在唯一一个解 $\mathbf{x}_-$ 在 $[t_0 - h, t_0]$ 上，其值在球内。

设$\mathbf{x}$在$\mathbf{x}_-$上满足$[t_0 - h, t_0]$，且在$\mathbf{x}_+$上满足$[t_0, t_0 + h]$。两者在其区间上都满足积分方程@eq:exu-integral，因此$\mathbf{x}$在其并集$[t_0 - h, t_0 + h]$上也满足该方程。它连续，故由@lem:ode-integral-equation可知它是解。在整个区间上取值于球内的解，其限制在两个半区间上分别为$\mathbf{x}_-$和$\mathbf{x}_+$。由N3知，在每个半区间上迭代序列收敛，因此在整个区间上收敛。
:::

::: lean thm:exu-picard-lindelof
:::

这个界$h \le r/M$有一个直观图像。解从$\mathbf{x}_0$出发，在盒子内移动时速度满足$\lVert \mathbf{x}' \rVert \le M$。在时间$|t - t_0|$内，它至多移动距离$M|t - t_0|$，所以在$|t - t_0| = r/M$之前不可能离开球。图@fig:exu-picard-box以一个方程为例展示这一点：解停留在过初始点、斜率为$\pm M$的锥内，当$r/M < a$时，锥从盒子的侧面穿出。

::: figure fig:exu-picard-box {fig=n4-exu-picard-box width=0.75}
对$y' = y^2$、$y(0) = 1$，取$a = 1$、$r = 1$的定理。盒子$R = [-1, 1] \times [0, 2]$给出$M = 4$，所以$h = \tfrac14$。虚线是$y = 1 \pm 4t$，解$y = 1/(1 - t)$（高亮）停留在它们之间的阴影锥内。定理保证解在$[-\tfrac14, \tfrac14]$上存在。解存在于$(-\infty, 1)$上，并在$t = \tfrac12$时离开盒子。
:::

::: example ex:exu-box-quadratic ($y' = y^2$的区间)
取$U = \mathbb{R}^2$上的$y' = y^2$、$y(0) = 1$。取$a > 0$和$r > 0$得到盒子，给出$M = (1 + r)^2$和$h = \min(a, r/(1 + r)^2)$。函数$r/(1 + r)^2$在$r = 1$处取最大值$\tfrac14$，所以无论怎样选盒子，h都不超过$h = \tfrac14$。解$1/(1 - t)$存在于$(-\infty, 1)$上。定理只看到一个盒子，看不出解还能继续。由@sec:exu-maximal把解从一个盒子延拓到下一个盒子。
:::

## 在每一个公共区间上具有唯一性

该定理给出的是值在球内的解的唯一性。短区间上的解根据速度的论证仍在球内，但长区间上的解可能离开球，这时定理就什么也说不出了。Grönwall不等式在不需要球的条件下给出唯一性。

::: lemma lem:exu-uniqueness (唯一性)
设$\mathbf{f}$在$U$上连续，且关于$\mathbf{x}$局部利普希茨。设$\mathbf{x}$和$\mathbf{y}$是@eq:exu-system分别在区间$J_1$和$J_2$上的解，且对某个$\tau \in J_1 \cap J_2$有$\mathbf{x}(\tau) = \mathbf{y}(\tau)$。则在$J_1 \cap J_2$上有$\mathbf{x} = \mathbf{y}$。
:::

::: proof
集合$J = J_1 \cap J_2$是包含$\tau$的区间。取$J$中的点$t_1 > \tau$，我们证明$\mathbf{x}(t_1) = \mathbf{y}(t_1)$。$\tau$左边的点可由上一证明的反射得到。

集合$K = \{ (t, \mathbf{x}(t)) : \tau \le t \le t_1 \} \cup \{ (t, \mathbf{y}(t)) : \tau \le t \le t_1 \}$是两个连续映射在$[\tau, t_1]$上的像之并，所以它是$U$的紧子集（@thm:mcont-compact-image）。对每个$t$，点$(t, \mathbf{x}(t))$和$(t, \mathbf{y}(t))$都在$K$中，因此@lem:exu-compact-lipschitz给出$L$，使得
$$ \lVert \mathbf{f}(t, \mathbf{x}(t)) - \mathbf{f}(t, \mathbf{y}(t)) \rVert \le L \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \qquad (\tau \le t \le t_1) . $$
设 $u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$。从同一初始值 $\tau$ 出发的 $\mathbf{x}$ 和 $\mathbf{y}$ 的积分方程给出
$$ u(t) = \Big\lVert \int_\tau^t \big( \mathbf{f}(s, \mathbf{x}(s)) - \mathbf{f}(s, \mathbf{y}(s)) \big) \, ds \Big\rVert \le L \int_\tau^t u(s) \, ds . $$
函数$u$连续且$u \ge 0$，所以对$C = 0$应用Grönwall不等式（@thm:gronwall），可得在$[\tau, t_1]$上有$u = 0$。
:::

这个引理说明了利普希茨条件的重要性。存在性只需连续性，正如@sec:exu-peano所示。唯一性需要更多条件，没有它，解可能会分裂。

该定理有两种情形无需框定。若 $\mathbf{f}$ 在区间 $J$ 上的 $J \times \mathbb{R}^n$ 处连续，并在每条带形区域 $[a, b] \times \mathbb{R}^n$ 上以 $[a, b] \subseteq J$ 满足 Lipschitz 条件，则 @thm:cmap-picard-lindelof 在每个包含 $t_0$ 的此类 $[a, b]$ 上给出解。由引理，这些解在区间相交处一致，故它们在全部 $J$ 上定义了一个解。这适用于第 5 章研究的、在 $J$ 上系数连续的线性系统 $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$，也适用于 $\mathbb{R}$ 上的摆。

::: example ex:exu-picard-pendulum (摆的Picard迭代)
对于@eq:exu-pendulum与$\mathbf{x}(0) = (0, 1)$的摆，迭代从常数$(0, 1)$开始。第一次迭代是$\varphi_1(t) = (t, 1)$，因为$x_2 = 1$且$\sin 0 = 0$。第二次迭代是$\varphi_2(t) = \big( t, 1 - \int_0^t \sin s \, ds \big) = (t, \cos t)$。第三次迭代是$\varphi_3(t) = (\sin t, \cos t)$，因为$\int_0^t \cos s \, ds = \sin t$且$\int_0^t \sin s \, ds = 1 - \cos t$。这是线性摆$\theta'' = -\theta$的解，当$t$较小时接近真解。由全局利普希茨常数$L = 1$，迭代在每个区间上收敛，但区间较长时收敛慢：N3的界含有因子$e^{2L(b - a)}$。
:::

::: check chk:exu-local
1. 对于$y' = 1 + y^2$、$y(0) = 0$，计算盒子具有$a = 2$和$r = 1$时的@thm:exu-picard-lindelof的区间$[-h, h]$。哪一个$r$给出最大的$h$？
2. 为什么@thm:exu-picard-lindelof在$[t_0 - h, t_0 + h]$上的解，都与同一问题在公共区间上的任何其他解（即使那个解离开了球）一致？
3. 函数$y = 0$和$y = t^3$都满足$y' = 3y^{2/3}$、$y(0) = 0$。@lem:exu-uniqueness的哪个假设不成立？
:::
