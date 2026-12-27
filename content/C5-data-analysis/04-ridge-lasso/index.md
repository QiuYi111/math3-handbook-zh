---
title: 岭回归与套索回归
---

第一章红葡萄酒的最小二乘法使用了全部十一项测量值，其中几个系数与0无法区分（@fig:rgl-opening）。两种估计方法都接受较小的偏差，以换取更小的方差。岭回归加入惩罚项$\lambda \lVert b \rVert^2$，沿主方向收缩拟合结果。套索回归加入$\lambda \lVert b \rVert_1$，使某些系数恰好为0，因此它也能挑选测量值。

::: figure fig:rgl-opening {fig=c5-rgl-opening width=0.85}
对@sec:rgl-opening中1199款标准化训练葡萄酒做最小二乘法。每行代表一项测量值：圆点是其系数，横线从圆点向两侧各延伸两个标准误差。各行按系数大小排序。
:::

本章把这两种方法用于葡萄酒数据，并在400款任何拟合都没见过的葡萄酒上检验每一项预测。章中用坐标下降法计算套索回归，用最小角回归计算其整条路径。随后通过模拟展示套索回归何时能找到真正的非零系数，最后一节证明了其误差的上界。

程序位于`examples/C5/shrink/`。

## 目标

学完本章后，你可以：

- 用奇异值分解拟合岭回归，并计算其有效自由度；
- 将岭回归视为后验模式，也视为球内的最小二乘问题。
- 陈述并运用套索回归的最优性条件，用带热启动的坐标下降法求解；
- 证明套索路径是分段线性的，并用最小角回归计算它；
- 在留出数据上比较岭回归、套索回归和最小二乘法，并说明这种比较不能说明什么；
- 证明套索回归的慢速率，并说明它在什么条件下能恢复真实的支撑集。

## 预备知识

P2 需要设计矩阵的多重共线性、方差膨胀因子（@prop:ols-vif）、岭回归（@def:ols-ridge、@prop:ols-ridge-svd、@thm:ols-ridge-mse）、帽子矩阵，以及贝叶斯模型的先验和后验。A1 需要最小二乘法、奇异值、迹和正定矩阵。C3 需要作为滤波器的 Tikhonov 正则化（@thm:svdc-filter）。C4 需要次梯度与次微分（@def:cvxf-subgradient、@prop:cvxf-optimality-subgradient、@prop:cvxf-subdifferential-rules）、软阈值（@def:prox-soft-thresholding、@prop:prox-soft-thresholding）、套索回归与近端梯度法（@def:prox-lasso、@alg:prox-ista），以及坐标下降法（@alg:gdes-coordinate）。第一章需要标准化数据（@def:dmx-standardized），第三章需要主方向（@def:eym-scores）。
