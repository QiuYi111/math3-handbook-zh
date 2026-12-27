---
title: 本章小结
---

- 一个方程比未知数多的方程组$A\mathbf{x} = \mathbf{b}$通常无解。最小二乘解$\hat{\mathbf{x}}$使残差$\mathbf{r} = \mathbf{b} - A\mathbf{x}$的长度最小，因而使误差平方和最小。
- $A\hat{\mathbf{x}}$是$\mathbf{b}$在$C(A)$上的正交投影$\mathbf{p}$，残差$\mathbf{b} - \mathbf{p}$与$C(A)$正交。最小二乘解总是存在。
- 最小二乘解是正规方程 $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$（@thm:normal-equations）的解。
- $N(A^{\mathsf T}A) = N(A)$和$\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$。最小二乘解唯一，当且仅当$A$的各列线性无关，此时$\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$。一般情况下，解构成$\hat{\mathbf{x}} + N(A)$。
- $\sqrt{\det(A^{\mathsf T}A)}$是由$A$的独立列向量张成的平行六面体的体积。
- 回归线经过均值点，斜率为$\sum (t_i - \bar t)(y_i - \bar y) / \sum (t_i - \bar t)^2$。当未知数线性出现时，多项式、圆和二次曲线的拟合方法相同。
- 令$A = QR$，最小二乘解满足$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$。QR法损失的精度大约是正规方程的一半。
- 在$N$个等距采样点上，采样得到的$1, \cos jt, \sin jt$（其中$j < N/2$）两两正交。最佳三角多项式由离散傅里叶系数确定，每个系数都只是一个点积。
- 若$\delta\mathbf{b}$发生变化，$\hat{\mathbf{x}}$的相对变化不超过$\kappa(A)\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$，其中$\kappa(A)$是$A$的最大拉伸与最小拉伸之比。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat{\mathbf{x}}$ | 方程$A\mathbf{x} = \mathbf{b}$的最小二乘解 | @sec:inconsistent-systems |
| $\mathbf{r}$ | 残差 $\mathbf{b} - A\mathbf{x}$ | @sec:inconsistent-systems |
