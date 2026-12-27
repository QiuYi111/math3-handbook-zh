---
title: 本章小结
---

- 一个方阵$A$的特征向量是任意非零向量$\mathbf{v}$，满足$A\mathbf{v} = \lambda\mathbf{v}$。数$\lambda$称为它的特征值。在特征向量的直线上，$A$的作用相当于乘以$\lambda$。
- 数$\lambda$是特征值，当且仅当$\lambda I - A$是奇异矩阵，也就是当$p_A(\lambda) = \det(\lambda I - A) = 0$时。特征多项式$p_A$的次数为$n$，首项系数为 1，下一项系数为$-\operatorname{tr} A$，常数项为$(-1)^n \det A$。
- 对于一个$2 \times 2$矩阵，$p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A$。三角矩阵的特征值是其对角线上的元素。
- 特征子空间$E_\lambda = N(A - \lambda I)$是子空间。不同特征值对应的特征向量相互独立，不同特征子空间的基组合成一个线性无关的向量组。
- 一个矩阵可对角化，$A = PDP^{-1}$，当且仅当它有一组特征向量构成的基。$P$的列是特征向量，$D$的对角线上的元素是它们的特征值。具有$n$个不同特征值的矩阵是可对角化的。
- 几何重数$\dim E_\lambda$不超过$\lambda$作为$p_A$的根的重数。若$p_A$可分解成实线性因子的乘积，则$A$可对角化，当且仅当每个特征值的这两种重数相等。
- 相似矩阵$A$和$P^{-1}AP$具有相同的特征多项式，因此具有相同的特征值、迹和行列式。
- 在$\mathbb{C}$上，每个$n \times n$矩阵都有$n$个特征值（按重数计）。它们之和为$\operatorname{tr} A$，之积为$\det A$。实矩阵的非实特征值成共轭对出现；特征值为$a \pm bi$的实$2 \times 2$矩阵，在适当的基下是旋转缩放矩阵。
- 对角化矩阵的幂是 $A^k = PD^kP^{-1}$，因此 $\mathbf{u}_{k+1} = A\mathbf{u}_k$ 的解为 $\sum c_i\lambda_i^k\mathbf{v}_i$。这给出了斐波那契数列的Binet公式。
- 幂法反复乘以$A$，求出模最大的特征值，误差按$|\lambda_2/\lambda_1|^k$缩小。带位移$\sigma$的逆迭代求出最接近$\sigma$的特征值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $p_A(\lambda)$ | 特征多项式 $\det(\lambda I - A)$ | @sec:characteristic-polynomial |
| $\operatorname{tr} A$ | $A$的迹，其对角线元素之和 | @sec:characteristic-polynomial |
| $E_\lambda$ | 特征值$\lambda$的特征子空间$N(A - \lambda I)$ | @sec:eigenspaces |
| $\operatorname{diag}(d_1, \dots, d_n)$ | 对角矩阵，其对角线元素为 $d_1, \dots, d_n$ | @sec:diagonalization |
| $R(\mathbf{x})$ | 瑞利商$\mathbf{x} \cdot A\mathbf{x} / \mathbf{x} \cdot \mathbf{x}$ | @sec:power-method |
