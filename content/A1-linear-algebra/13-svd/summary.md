---
title: 本章小结
---

- 每个实$m \times n$矩阵都把单位球面映到一个椭球上，椭球可能被压扁。椭球的半轴长度是奇异值$\sigma_1 \ge \sigma_2 \ge \dots$，即$A^{\mathsf T}A$的特征值的平方根（@prop:ellipse）。
- 每个矩阵都有奇异值分解$A = U\Sigma V^{\mathsf T}$，其中$U$和$V$是正交矩阵（@thm:svd）。$V$的列是$A^{\mathsf T}A$的特征向量，且$\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$。每个映射依次是旋转或反射、沿坐标轴的伸缩，以及再一次旋转或反射。
- 秩是正奇异值的个数；$U$和$V$的列分别是四个子空间的标准正交基，由$A\mathbf{v}_i = \sigma_i\mathbf{u}_i$配对（@thm:svd-rank）。
- $A$是$r$个秩一矩阵之和，$\sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$。保留前$k$个矩阵，得到谱范数和弗罗贝尼乌斯范数下秩为$k$的最佳近似（@thm:eckart-young）。
- 谱范数是 $\sigma_1$，弗罗贝尼乌斯范数是 $\sqrt{\sigma_1^2 + \dots + \sigma_p^2}$，对于方阵 $A$（@thm:norm-sigma），有 $|\det A| = \sigma_1\cdots\sigma_n$。
- 条件数$\kappa(A) = \sigma_1/\sigma_n$给出：解$A\mathbf{x} = \mathbf{b}$时，$\mathbf{b}$的相对误差最多能放大多少。在`float64`中，大约会损失16位有效数字中的$\log_{10}\kappa$位。形成$A^{\mathsf T}A$会使$\kappa$平方。
- 伪逆$A^{+} = V\Sigma^{+}U^{\mathsf T}$反转正奇异值。$A^{+}\mathbf{b}$是$A\mathbf{x} = \mathbf{b}$的最短最小二乘解（@thm:pseudoinverse）。
- 好的程序永远不会形成$A^{\mathsf T}A$。单侧雅可比方法旋转$A$的列，直到它们正交，并能以完全相对精度找到小的奇异值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sigma_i$ | 矩阵的第$i$个奇异值，按降序排列 | @sec:circle-to-ellipse |
| $\Sigma$ | 奇异值分解中奇异值的矩阵 | @sec:decomposition |
| $\lVert A \rVert$ | 矩阵的谱范数，其最大的奇异值 | @sec:norms |
| $\lVert A \rVert_F$ | 矩阵的弗罗贝尼乌斯范数，其元素平方和的平方根 | @sec:norms |
| $\kappa(A)$ | 可逆矩阵的条件数，即最大与最小奇异值之比 | @sec:norms |
| $A^{+}$ | 矩阵的伪逆 | @sec:pseudoinverse |
