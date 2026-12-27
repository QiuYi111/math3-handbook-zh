---
title: 面积最小超曲面的正则性
---

面积最小的超曲面被发现为一个弱对象：一个有限周长的集合，其边界可能很不规则。事实上它有多光滑？在平面上，带角点的边界绝不是最短的，因为穿过角点的切割更短。@fig:mnsr-opening展示了这种切割及其节省的长度。本章探讨这一论点在高维空间中的残留情况。

::: figure fig:mnsr-opening {fig=n20-mnsr-opening width=0.95}
(a) 一个顶角为$\theta$的角点，在距顶点$t$处切开。(b) 每单位$t$节省的长度，它是$\theta$的函数。对一切$\theta < 180°$它都为正。
:::

该计划有三个步骤。首先，在一个球中几乎平坦的最小面积边界，在一个小些的球中是光滑的。其次，若在任意一点放大边界，我们看到极限情况下是一个锥体，当其中一个这样的锥体是平坦时，该点就是光滑的。第三，高维中的锥体可以约化为低维中的锥体。因此，奇点集很小，且有一个数值决定了其大小：具有最小面积的奇异锥体所对应的维度。

## 目标

学完本章后，你可以：

- 用一个竞争集合判定给定集合没有最小周长；
- 为小球内的极小化器证明体积和周长的上下界；
- 证明极小化序列的极限仍是极小化器，并说明是什么在收敛；
- 在极小化器和极小曲面方程的解之间建立对应；
- 利用Allard定理，由很小的过剩量推出正则性；
- 求集合在某点处的爆破锥，并用它们判断该点是否为正则点。
- 用Federer的维数降维方法证明奇点集的维数上界。
- 证明在$\mathbb{R}^2$和$\mathbb{R}^3$中不存在奇异的最小化锥；
- 指出哪些集合是近最小化集合，并说明关于它们的已知信息。
- 用牛顿法计算一个最小图，并验证结果。

## 先决条件

来自N6：收敛定理（@thm:mct-fatou，@thm:mct-dominated）。来自N11：弱解的光滑性（@thm:edg-smooth，@ex:edg-area）、极小曲面方程（@def:eql-minimal-surface）以及两个解的比较（@thm:eql-comparison）。

第一章：Hausdorff测度与内容（@def:hcov-hausdorff, @prop:hcov-content-density）以及弱*极限（@prop:hcov-weak-limits）。第三章：图形的面积（@prop:arco-surfaces）。第六章：周长与简化边界（@def:fper-perimeter, @def:fper-reduced-boundary）、紧致性（@thm:fper-compactness）、等周不等式（@cor:fper-isoperimetric, @thm:fper-relative）、与球的截面（@lem:fper-cut），以及De Giorgi和Federer的定理（@thm:fper-degiorgi, @thm:fper-federer）。第十章：一阶变分（@thm:vrfd-first-variation）、单调性公式（@thm:vrfd-monotonicity）以及Allard定理（@thm:vrfd-allard）。

“§11.3”等节号均指本章。始终有$n \ge 2$，$U$是$\mathbb{R}^n$的开子集。若$W$的闭包是$U$的紧子集，记作$W \Subset U$。球$B(x, r)$是开球，$\overline{B}(x, r)$是闭球。$\mathbb{R}^m$中单位球的体积是$\omega_m$。字母$C$表示常数或锥。
