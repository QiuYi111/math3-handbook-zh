---
title: 预处理
---

@fig:pcd-opening在$63 \times 63$网格上求解第九章的模型问题五次。共轭梯度法需要118步。以$A$的不完全Cholesky因子作预条件子时，只需51步；用另外两种廉价的预条件子时，约为35步。对Krylov方法的任何修改都无法取得这样的效果。

::: figure fig:pcd-opening {fig=c3-pcd-opening width=0.85}
预条件CG在$63 \times 63$网格的5点系统上、$b = (1, \dots, 1)^{\mathsf T}$时的残差$\lVert r_k \rVert / \lVert b \rVert$。普通CG与Jacobi给出相同的曲线，都在第118步达到$10^{-8}$。IC(0)在第51步达到，MIC在第36步达到，取最优$\omega$的SSOR在第34步达到。
:::

C1引入了预条件子，并证明了预条件CG就是在变换后的矩阵上做CG。本章讨论什么样的预条件子好，以及如何构造预条件子。我们比较施加$M$的三种方式和GMRES随后所最小化的范数。谱等价把二次型的界转化为对$\kappa$的界。接着介绍几大主要类别：对角缩放、不完全因式分解、分裂、多项式法和稀疏近似逆。对于鞍点系统，块预条件子只留下三个特征值。程序见`examples/C3/precond/`。

## 目标

学完本章后，你可以：

- 在左侧、右侧或分裂方式下施加预条件子，并说明每种GMRES形式所最小化的是哪个残差；
- 用二次型给出$\kappa(M^{-1} A)$的界，并证明Jacobi缩放几乎是最优的对角缩放；
- 计算IC(0)、ILU(0)、ILU($k$)和ILUT，并证明对M矩阵而言IC(0)存在；
- 构造SSOR、多项式和稀疏近似逆预条件子，并比较它们的成本；
- 对鞍点系统做预条件，使MINRES在三步内结束。

## 预备知识

来自C1：预条件子和预条件CG（@def:itm-preconditioner，@prop:itm-pcg）、模型问题上的不完全Cholesky（@fig:itm-preconditioning），以及GMRES（@def:itm-gmres）。来自第8章：矩阵的图和填充路径定理（@thm:spm-fill-path）。来自第9章：M矩阵（@def:cit-m-matrix，@thm:cit-m-matrix）、正则分裂（@thm:cit-regular-splitting）和SSOR（@prop:cit-ssor-split）。来自第11章：GMRES和MINRES（@alg:gmr-gmres，@alg:gmr-minres）。来自第12章：CG及其收敛速度（@thm:cgm-lanczos-cg，@cor:cgm-kappa-bound）。
