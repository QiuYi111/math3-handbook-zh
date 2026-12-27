---
title: 共轭梯度法与切比雪夫界
---

@fig:cgm-opening展示了第9章模型问题在三个网格上的共轭梯度法。每一步的误差均低于常数C1所给出的界$2\sigma^k$，并最终以比该界更快的速度下降。本章证明了该界是条件数所能提供的最优界限，并解释了为何该方法仍能超越这一界限。

::: figure fig:cgm-opening {fig=c3-cgm-opening width=0.85}
CG迭代误差的能量范数除以其初始值，在$m \times m$网格的5点系统中，针对$m = 15$、$31$和$63$（实线），以及$2/(\sigma^k + \sigma^{-k})$和@cor:cgm-kappa-bound的界限（虚线）。误差分别在第42、83和166步达到$10^{-6}$，第74、148和296步达到$2\sigma^k$。
:::

C1 给出了共轭梯度法的第一个误差界，A2 证明了它们在能量范数下最小化误差。这里我们从第10章的兰茨拉斯过程出发推导该方法。我们证明了切比雪夫极小极大定理及其最佳常数和唯一的极小化点，并将其转化为步数的计数。然后我们考察误差界所看不到的内容：异常值、聚类现象、超线性阶段以及舍入误差的影响。最后一节使用 CGLS 和 LSQR 求解最小二乘问题。程序见 `examples/C3/cg/`。

## 目标

学完本章后，你可以：

- 由Lanczos过程和一个$L D L^{\mathsf T}$分解推导出CG方法，并解释其搜索方向为何共轭；
- 证明缩放的切比雪夫多项式在区间上满足极小极大问题，并推导出界 $2 / (\sigma^k + \sigma^{-k})$。
- 预测从$\kappa$出发的步数，并说明异常值和聚类如何影响这一预测。
- 解释为什么浮点运算下的CG需要更多步数，并估计运行过程中的误差；
- 用 CGLS 和 LSQR 解最小小二乘问题，并说明它们的收敛速率。

## 先决条件

从C1：共轭梯度法及其多项式形式（@prop:itm-cg-polynomial, @cor:itm-cg-distinct, @thm:itm-cg-chebyshev），最陡下降法（@sec:itm-descent），以及切比雪夫多项式（@def:bap-chebyshev-t, @eq:bap-chebyshev-outside）。从A2：Krylov子空间及共轭梯度法的最优性（@def:nla-krylov-subspace, @thm:nla-cg-optimal）。从第9章：模型问题（@sec:cit-opening）和切比雪夫加速法（@thm:cit-chebyshev-semi）。从第10章：Lanczos过程（@def:arn-lanczos），Ritz特征值（@def:arn-ritz）和Paige定理（@thm:arn-paige）。从第5章：Golub-Kahan双对角化（@thm:svdc-golub-kahan）。
