---
title: 函数空间与紧开拓扑
---

从一个空间到另一个空间的连续映射构成一个集合，本章把它变成一个空间。说两个映射接近有很多方式：在有限个点上接近、处处同时接近，或在每个紧集上接近。最后一种方式给出紧开拓扑；它的基本开集要求映射的图像穿过紧集上方的窗口（@fig:fsp-opening）。在这个拓扑下，两个映射间的同伦就是映射空间中的一条路径。

::: figure fig:fsp-opening {fig=g1-fsp-opening width=0.8}
紧开拓扑在$C(\mathbb{R}, \mathbb{R})$上的一个次基本开集$V(K, U)$。窗口是矩形$K \times U$，其中$K = [a, b]$是紧集，$U$是开区间。映射$f$属于$V(K, U)$，因为它在$K$上的图像留在窗口中。映射$g$离开窗口，所以不属于$V(K, U)$。
:::

第 1 节赋予所有映射构成的集合乘积拓扑，即点态收敛拓扑。第 2 节把它与一致收敛和紧集上收敛作比较。第 3 节定义紧开拓扑，它不需要度量。第 4 节证明求值映射连续，并证明二元映射就是映入映射空间的映射；于是同伦就是一条路径。第 5 节证明 Ascoli 定理，它求出映射空间中的紧集。第 6 节回顾本卷。

## 目标

学完本章后，你可以：

- 描述映射在点态收敛拓扑、一致收敛拓扑和紧收敛拓扑中的邻域，并比较这些拓扑；
- 定义紧开拓扑，并证明当目标空间是度量空间时，它就是紧收敛拓扑；
- 证明对局部紧豪斯多夫空间$X$，求值映射在$C(X, Y) \times X$上连续，并使用指数律；
- 将同伦视为映射空间中的路径；
- 证明 Ascoli 定理，并求出$C(X, \mathbb{R}^n)$中的紧集。

## 先决条件

从 N3 部分，你需要一致收敛、等度连续性以及 Arzelà–Ascoli 定理（@def:nsp-uniform-convergence，@thm:nsp-uniform-limit，@def:asc-equicontinuous-at，@def:asc-pointwise-bounded，@thm:asc-arzela-ascoli）。从本卷，你需要乘积拓扑、路径、紧性、局部紧性、网以及 Tychonoff 定理（@def:spq-product，@def:tcon-path-component，@thm:tcpt-tube，@def:tcpt-locally-compact，@lem:cplt-lch-closures，@def:fil-net-limit，@thm:tych-tychonoff）。
