---
title: 通用链与主导测度定理
---

取坐标轴上的点$t_k = e_k/\sqrt{1 + \log k}$（$k \ge 1$），坐标轴在$\ell^2$中。高斯过程$X_k = \langle g, t_k \rangle$的上确界有限：其期望至多为$2.1$。Dudley 不等式给出界$\infty$。损失在哪里？能否弥补？@fig:gnc-opening给出了第12.1节的答案。每个单点的代价有界，但不同层级的最大代价出现在不同的点上，Dudley 的界把这些最大代价加了起来。

::: figure fig:gnc-opening {fig=p8-gnc-opening width=1.0 panels=2}
(a) 当$n$很大时，前$n$个点$t_k$与$\log_2 \log_2 k$的对比。长度为$a_k$（$t_k$）。竖直虚线位于$k = 2^{2^m}$，数字$m$标在达到层级$m$的点上。(b) 点$t_k$对应的总和@eq:gnc-one-point（实线）、数字$5.8$（虚线），以及@eq:gnc-sup-inside的部分和（点状）。
:::

本章为每个点赋予各自的链。得到的数值是$\gamma_2(T, d)$，它只依赖于集合$T$的距离。主定理说明，该数值与高斯过程上确界的期望相差不超过一个通用常数。

定理也适用于非高斯过程的有界性。我们将其用于有界集上的随机矩阵，并由此证明第11章未解决的样本协方差界。

## 学习目标

学完本章，你可以：

- 解释熵积分为何可能过大；
- 用你选择的可容许序列给出次高斯过程的上界；
- 用增长条件和划分序列证明主要化测度定理；
- 比较次高斯过程与高斯过程；
- 同时控制对上集合中所有$x$的长度$\lvert Ax \rvert$。
- 说明已知关于随机符号和随机子集的结果。

## 预备知识

第一章：@prop:sgv-norm, @thm:sgv-equivalence, @prop:sgv-sum, @prop:sgv-maximum, @lem:sgv-product, @eq:sgv-bernstein-weights。第二章：@thm:rvd-norm, @def:rvd-isotropic。第三章：@thm:cms-gauss。第六章：@def:rmn-covering, @prop:rmn-volume。第八章：@def:gcp-canonical-metric, @thm:gcp-sudakov-fernique, @thm:gcp-sudakov, @thm:gcp-chevet, @prop:gcp-width, @prop:gcp-width-table。第十章：@def:chn-process, @prop:chn-separable, @thm:chn-dudley, @prop:chn-gap。P1：@thm:borel-cantelli-first。

字母$c$和$C$表示正的通用常数，其值可逐行改变。在$T$上的距离$d$对于两个不同的点可能为$0$，过程的标准度量即是如此。除$\log_2$外，所有对数均为自然对数。相关程序位于`examples/P8/generic/`。
