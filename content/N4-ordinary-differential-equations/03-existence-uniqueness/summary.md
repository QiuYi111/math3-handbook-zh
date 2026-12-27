---
title: 本章小结
---

- 系统$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$与$\mathbf{x}(t_0) = \mathbf{x}_0$等价于积分方程@eq:exu-integral。场局部利普希茨，是指每个点都有一个邻域，邻域内有利普希茨常数（@def:exu-locally-lipschitz）。$C^1$类的场是局部利普希茨的，且局部利普希茨场在每个紧集上都有一个常数（@prop:exu-c1-lipschitz，@lem:exu-compact-lipschitz）。
- 在有界$M$的盒子上，皮卡-林德洛夫定理给出在$[t_0 - h, t_0 + h]$上满足$h = \min(a, r/M)$的唯一解（@thm:exu-picard-lindelof）。两个解如果在某一时刻相等，则在它们的公共区间上也相等（@lem:exu-uniqueness）。
- 解可以粘合，每个初值问题恰有一个最大解，定义在开区间$(\omega_-, \omega_+)$上（@lem:exu-gluing，@thm:exu-maximal）。解的公式可能看不出它在哪里终止（@ex:exu-quadratic-maximal）。
- 一个最大解会离开$U$（@thm:exu-blowup）中的每一个紧子集。在条带区域上，具有$\omega_+ < \beta$的解会出现$\lVert \mathbf{x}(t) \rVert \to \infty$，即有限时间爆破（@cor:exu-blowup-strip）。线性增长场不会发生爆破（@prop:exu-linear-growth），而运行示例$y' = y^2 - t$在$y(0) \ge 1$时发生爆破（@ex:exu-riccati-blowup）。
- 连续场有解，但解不一定唯一：$y' = 3y^{2/3}$经过$(0, 0)$有无穷多个解（@ex:exu-cube-root），而程序只显示其中一个（@pit:exu-numerics-nonunique）。奥斯古德条件$\int_0^1 dr/\omega(r) = \infty$给出唯一性（@def:exu-osgood-condition，@thm:exu-osgood）。
- 一个自治系统具有流 $\varphi_t$ 以及 $\varphi_t \circ \varphi_s = \varphi_{t + s}$（@def:exu-flow, @thm:exu-flow）。轨道要么相等，要么互不相交，因此它们不会相交，且解不可能在有限时间内到达平衡点（@def:exu-orbit, @prop:exu-orbits-disjoint）。不变集是轨道的并集（@def:exu-invariant）。
- 把场乘以一个正函数会改变速度，但不改变轨道（@prop:exu-time-change）；每个场都有一种时间变换，使解对所有时间都存在（@ex:exu-bounded-speed）。首次积分沿解为常数，所以每条轨道都位于一个等值集内（@def:exu-first-integral）。单摆的能量，以及捕食者与其猎物的函数$x - \log x + y - \log y$，就是例子（@ex:exu-pendulum-energy，@ex:exu-lotka-volterra-time-change）。
