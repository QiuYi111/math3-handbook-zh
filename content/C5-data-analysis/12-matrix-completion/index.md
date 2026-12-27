---
title: 矩阵补全
---

随机隐藏第3章1797个数字中一半的像素。@fig:mcp-opening显示了六位数字隐藏前后的对比，以及用本章方法填补被隐藏像素后的同样六位数字。该方法对数字本身一无所知，它只假设所有图像组成的矩阵近似低秩。

::: figure fig:mcp-opening {fig=c5-mcp-opening width=1}
前六位数字（上图），相同数字用种子12、分数$\frac12$的掩码随机隐藏像素后的彩色结果（中图），以及用 soft-impute 补全后的数字（下图）。在全部1797个数字中，补全结果在隐藏像素上的相对误差为0.406。
:::

秩为$r$的矩阵，其自由变量远少于条目数，因此一部分条目就能确定其余条目。秩不具有凸性，寻找与样本一致且秩最小的矩阵是很困难的。核范数，即奇异值之和，可以替代秩。它的近邻算子会缩小奇异值；把这种缩小与填补隐藏条目交替进行的算法，就能补全这些数字。只有少数几列的分解$U V^{\mathsf T}$给出了第二种方法，即交替最小二乘法。核范数的一个变分公式把这种方法与第一种方法联系起来。

程序位于`examples/C5/complete/`。

## 目标

学完本章后，你可以：

- 计算核范数及其次梯度，并证明其变分形式；
- 证明核范数的近邻算子对奇异值进行软阈值化；
- 举例说明为什么某些低秩矩阵无法补全，并叙述非相干矩阵的恢复定理；
- 沿罚项路径用 soft-impute 补全矩阵，并证明每一步都使目标函数下降；
- 用交替最小二乘法完成矩阵，每行进行一次岭回归；
- 将矩阵分解为低秩部分和稀疏部分。

## 预备知识

从A1中你需要奇异值和SVD（@thm:svd）以及秩。从C3中你需要Schatten范数（@def:cond-schatten）、冯·诺依曼迹不等式（@eq:cond-trace-inequality）、对偶范数（@def:cond-dual-norm）和截断SVD（@prop:svdc-truncated-error）。从C4中你需要次微分（@def:cvxf-subgradient、@prop:cvxf-optimality-subgradient）、近邻算子（@def:prox-operator、@prop:prox-characterization）、软阈值化（@def:prox-soft-thresholding）和交替方向法（@def:prox-admm）。从P2中你需要岭回归（@prop:ols-ridge-svd）。从本卷中你需要第1章的缺失数据（@def:dmx-missing-mechanisms）和第3章的Eckart-Young-Mirsky定理（@thm:eym-mirsky-approximation）。
