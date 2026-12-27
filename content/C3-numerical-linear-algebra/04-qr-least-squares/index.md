---
title: QR分解与最小二乘法
---

A1用两种方法计算了QR分解，即Gram-Schmidt方法和Householder反射法，并发现两者的精度不同。本章衡量这种差异，并证明它来自何处。取一个60行12列、条件数为$10^{6}$的矩阵。经典Gram-Schmidt返回一个$Q$，其各列的正交性大约能保持五位数字。修正Gram-Schmidt能保持大约十位数字，Householder QR则能保持全部十六位数字。@fig:qrl-orthogonality展示了从10到$10^{14}$的每个条件数下这三种方法的表现。

::: figure fig:qrl-orthogonality {fig=c3-qrl-orthogonality width=0.9}
四种方法在60行12列的矩阵上正交性损失$\lVert I - Q^{\mathsf T} Q \rVert_2$与$\kappa_2(A)$的关系，刻度均为10的幂次。经典Gram-Schmidt（带点的圆点）保持在线$u \kappa^{2}$附近或以下，从$\kappa = 10^{9}$开始完全失去正交性。修正Gram-Schmidt（黑色圆点）沿着$u \kappa$变化。运行两次的经典Gram-Schmidt（灰色圆圈）和Householder QR（黑色方块）保持在虚线$u$附近。
:::

本章研究反射与旋转，证明Householder QR是向后稳定的，并从这一证明推出修正Gram-Schmidt的表现。后半部分讨论最小二乘问题：它的条件数、增广系统，以及低数值秩矩阵的列主元选取。

程序位于`examples/C3/qr/`。

## 目标

学完本章后，你可以：

- 经典Gram-Schmidt方法、修正Gram-Schmidt方法和Householder QR方法在计算过程中会因舍入误差导致正交性损失，其损失速率分别为$u \kappa^{2}$、$u \kappa$和$u$。
- 选择Householder向量的符号，应用反射而不显式构造该向量，计算Householder QR的浮点运算次数，并构建反射乘积的紧凑WY形式；
- 计算一个避免溢出的Givens旋转，并通过$n - 1$个旋转对Hessenberg矩阵进行分解；
- 证明Householder QR是向后稳定的，并且修正Gram-Schmidt等价于在填充矩阵上做Householder QR。
- 界定最小二乘解随数据变化而产生的变化，并说明正规方程何时与QR分解同样可靠；
- 建立并缩放最小二乘问题的增广系统；
- 使用带有列置换的QR分解来求数值秩，并了解其失效的Kahan矩阵。

## 先决条件

从A1部分你需要QR分解（@def:qr-factorization、@thm:qr）、Gram-Schmidt正交化（@alg:gram-schmidt）以及Householder反射（@def:householder-reflection、@prop:orth-householder、@alg:householder-qr）。你还需要正规方程（@thm:normal-equations）、基于QR的最小二乘法（@thm:least-squares-qr）及其对$b$的敏感性（@prop:lsq-sensitivity），以及伪逆（@thm:pseudoinverse）。从A2部分你需要@prop:nla-householder-stable，本章将证明它。从C1部分你需要正规方程的条件（@prop:dls-normal-equations-condition）以及三角求解的后向误差（@thm:dls-triangular-backward）。从第一章你需要条件数和2-范数，从第二章你需要模型@eq:bks-model以及$\gamma_n$的规则（@lem:bks-gamma-rules）。
