---
title: 结构稳定性
---

系统$x' = 1 - x^2$、$y' = xy$有两个鞍点，分别在$(-1, 0)$和$(1, 0)$；两点之间的线段是一条轨道，它从第一个鞍点出发，进入第二个鞍点。在第二个方程中加上一个常数$\varepsilon$，如@fig:sst-opening所示。对任意小的$\varepsilon \ne 0$，从第一个鞍点出发的轨道都会错过第二个鞍点，并在中点处偏离$\pi\varepsilon$。相图已经改变：原来终止于第二个鞍点上方的轨道，现在终止于它下方。带有这种轨道的模型不可信，因为每个测得的系数都有一点误差。哪些系统在任意小的改动下都能保持相图不变？

::: figure fig:sst-opening {fig=n10-sst-opening panels=3 width=1.0}
系统$x' = 1 - x^2$、$y' = xy + \varepsilon$有两个鞍点（用点表示）：左侧鞍点的不稳定流形（实线）和右侧鞍点的稳定流形（虚线）。竖直线$x = -1$和$x = 1$是另外两条分离线：左侧鞍点的稳定流形和右侧鞍点的不稳定流形。（b）当$\varepsilon = 0$时，它们重合，形成鞍点连接。（a）当$\varepsilon = -0.15$时，以及（c）当$\varepsilon = 0.15$时，这种连接断开，灰色轨道在分支之间分别通向右侧鞍点的两侧。
:::

本章回答低维映射和流的问题。如果某个系统附近的所有系统，连同它们的导数都与它很接近，都与它共轭，就说这个系统是结构稳定的。

## 目标

学完本章后，你可以：

- 计算两个映射的$C^1$距离，并解释为何$C^0$距离对稳定性来说太弱。
- 证明双曲不动点在小$C^1$变化下保持存在，估计其移动距离，并追踪其在族中的运动；
- 证明：具有双曲不动点的区间上的递增微分同胚是结构稳定的；
- 计算猫映射的周期点，并按@alg:sst-cat-period计算它在$N \times N$网格上的周期；
- 证明猫映射在结构上是稳定的且具有扩张性，并且其稳定线与不稳定线是稠密的。
- 证明圆上的扩张映射与$x \mapsto dx$共轭，并由@alg:sst-circle-conjugacy计算共轭；
- 由平衡点、周期轨道和鞍结连接判断平面流是否具有结构稳定性；
- 检查在环面上的梯度流是否为Morse-Smale系统。

## 预备知识

从第1章你需要用到：共轭（@def:orb-conjugacy、@thm:orb-conjugacy-keeps），圆周映射的提升和度数（@def:orb-lift、@def:orb-degree），以及圆周的旋转（@thm:orb-irrational-rotation）。从第2章你需要用到：双曲不动点（@def:hgr-hyperbolic-fixed-point），适配范数（@thm:hgr-adapted-norm），两个扰动的共轭（@lem:hgr-unique），以及周期轨道的乘子（@prop:hgr-cycle-multipliers）。从第3章你需要用到横截相交（@def:stm-transverse）。从N4你需要用到：流的共轭（@def:lzn-conjugate），极限集（@def:pbt-omega-limit），庞加莱–本迪克松定理（@thm:pbt-poincare-bendixson），以及梯度系统（@def:lyap-gradient-system）。从N3你需要用到压缩映射定理（@thm:cmap-banach）和隐函数定理（@thm:bder-implicit-function）。从G1你需要用到：把环面看作正方形的商（@fig:spq-torus）。
