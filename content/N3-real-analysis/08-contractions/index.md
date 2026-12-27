---
title: 压缩映射原理及其应用
---

分析中的许多方程都具有形式$x = f(x)$，其中未知量$x$可以是数、向量、函数或集合。解是$f$的一个不动点。如果$f$按固定倍数把各点拉近，就有一种简单的方法来求这个解：从任意一点出发，反复作用$f$。在@fig:cmap-opening中，余弦函数在$[0, 1]$上的迭代点绕成一条螺旋，并收敛到图像与对角线相交的那一点。

::: figure fig:cmap-opening {fig=n3-cmap-opening width=0.6}
迭代点$x_{n+1} = \cos x_n$从$x_0 = 0$出发。竖直的一步从$x_n$走到图像上，水平的一步再回到对角线上，到达点$x_{n+1}$。每一步至多缩短为原来的$\sin 1 \approx 0.84$，螺旋最终收拢到不动点$p \approx 0.739$。
:::

N1 在闭区间上证明了这一方法。证明只用到直线上的距离和完备性，因此它在每个完备度量空间中同样成立。这就是巴拿赫压缩映射原理。本章用两个误差界来证明它，然后把它应用到前面各章中的完备空间上。

在算子的巴拿赫空间中，该原理给出 Neumann 级数：当$T$较小时，它给出$I - T$的逆，在$\mathbb{R}^n$中则导出线性方程组的 Jacobi 迭代法。在$C[a, b]$中，它用来解积分方程，并由此解初值问题$y' = f(t, y)$、$y(a) = y_0$。加权范数使积分算子在整个区间上是压缩映射，因此只要$f$是$y$的利普希茨函数，解就存在。同样的界也表明解连续依赖于数据。

最后一个应用是集合。完备空间中的非空紧集在豪斯多夫距离下构成一个完备空间。有限个压缩映射在这个空间上的作用整体是一个压缩映射，其不动点是一个分形，例如康托尔集、谢尔宾斯基三角形或蕨类植物。本章最后讨论由紧性和连通性、而非由压缩性得到的不动点。

## 目标

学完本章后，你可以：

- 判断一个映射是否为压缩映射，并用迭代法求其不动点，同时给出误差的先验界或后验界；
- 用 Neumann 级数求逆 $I - T$，用 Jacobi 迭代法求解对角占优的线性方程组；
- 用迭代法求解 Fredholm 积分方程和 Volterra 积分方程。
- 用加权范数证明 Picard–Lindelöf 定理在整个区间上成立，并估计数据变化所造成的影响；
- 计算豪斯多夫距离，并找出迭代函数系统的吸引子；
- 用程序绘制吸引子：既用混沌游戏，也用集合迭代。

## 预备知识

第3章需要：完备空间，以及柯西序列的几何步骤（@def:cmpl-complete, @prop:cmpl-geometric-steps, @thm:cmpl-closed-subspace）。第4章和第5章需要：紧集、完全有界性和 Lipschitz 映射（@def:cpt-compact, @cor:cpt-closed-totally-bounded, @thm:mcont-compact-image, @def:mcont-lipschitz）。第7章需要：Banach 空间、空间$L(V)$以及积分算子（@def:nsp-banach-space, @thm:nsp-ck-banach, @thm:nsp-absolute-series, @thm:nsp-bounded-continuous, @sec:nsp-operators）。N1 需要：区间上的不动点、梯形法则，以及用 Grönwall 不等式处理的初值问题（@thm:contraction-fixed-point, @thm:trapezoidal-error, @thm:picard-lindelof, @thm:gronwall）。
