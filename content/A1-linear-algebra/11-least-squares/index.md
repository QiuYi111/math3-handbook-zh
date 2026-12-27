---
title: 最小二乘法
---

第4章中，列向量为$\mathbf{a}_1 = (1, 1, 0)$和$\mathbf{a}_2 = (0, 1, 1)$、右端为$\mathbf{b} = (1, 0, 0)$的方程组无解，因为$\mathbf{b}$不在两列向量张成的平面上。本章找出最接近的$\hat{\mathbf{x}}$，它是$\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$，而$A\hat{\mathbf{x}} = (\tfrac23, \tfrac13, -\tfrac13)$是从$\mathbf{b}$到该平面的垂足，如@fig:least-squares-opening所示。剩余部分$\mathbf{b} - A\hat{\mathbf{x}} = (\tfrac13, -\tfrac13, \tfrac13)$的长度为$1/\sqrt3$，其他任何$\mathbf{x}$都不能使它更短。

::: figure fig:least-squares-opening {fig=a1-least-squares-opening width=0.7}
方程组$A\mathbf{x} = \mathbf{b}$的列向量为$\mathbf{a}_1 = (1, 1, 0)$和$\mathbf{a}_2 = (0, 1, 1)$及$\mathbf{b} = (1, 0, 0)$，无解。最小二乘解$\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$将$A\hat{\mathbf{x}}$映射到$\mathbf{b}$在$C(A)$上的投影$\mathbf{p}$，残差$\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$与平面垂直。
:::

数据时常给出这类方程组。每次测量给出一个方程，测量次数多于未知数，因此测量误差可以相互抵消。这些方程会略有矛盾，没有$\mathbf{x}$能同时满足它们。最小二乘法选择使误差平方和最小的$\mathbf{x}$。用第10章的话说，这就是把$\mathbf{b}$投影到列空间。本章从这幅图景出发推导正规方程，用数据拟合直线、多项式、圆和轨道，并用$A = QR$以稳定方式求解。本章用相同的投影，以正弦与余弦之和逼近函数，最后初步讨论数据中的误差如何影响解。

## 目标

学完本章后，你将能够：

- 解释什么是最小二乘解，为什么用别的话说它就是第10章中的投影；
- 写出并求解正规方程$A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$，并判断解何时唯一；
- 用数据点拟合回归直线、多项式、圆或圆锥曲线；
- 用分解$A = QR$求解最小二乘问题，并解释为什么计算机更愿意用它而不是正规方程；
- 用带傅里叶系数的正弦与余弦之和，求采样函数的最佳逼近；
- 估计数据中的误差能使最小二乘解改变多少。

## 预备知识

你需要第10章的内积、正交补、正交投影和投影矩阵，以及最佳逼近定理和QR分解。你还需要第3至第5章的转置、列空间、零空间、线性无关和秩。@sec:normal-equations有一次用到了第7章的行列式，用来测量面积。
