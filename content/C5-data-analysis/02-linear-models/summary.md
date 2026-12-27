---
title: 本章小结
---

- 392辆汽车的燃油经济性对重量的最小二乘直线为$\hat y = 46.217 - 7.647\, x$，其中$x$以千磅为单位，$R^2 = 0.693$。它的残差向量与列空间正交。
- QR法在近似拟合时误差量级为$u\,\kappa$，而正规方程组则平方$\kappa$。中心化在各种平移方式中得到最小的条件数（@thm:linm-centring）。
- 基函数展开使模型在$\beta$上保持线性。原始幂次给出$\kappa_2 \ge m^d$关于$\lvert x_i \rvert \ge m \ge 1$，并在$[-1, 1]$上产生$\kappa_2 \ge 2^{d-1}$（@prop:linm-vandermonde）。
- 次数为 $k$、结点为 $K$ 的样条构成一个维度为 $k + 1 + K$ (@prop:linm-spline-dimension) 的空间。B-样条是该空间的一个局部的、非负且良条件的基。
- 一个分类预测变量通过指示变量进入模型，而交互项使斜率在不同水平间有所差异。使用指示变量时，拟合结果是每个水平的单独直线（@prop:linm-interaction）。
- 残差图显示汽车数据的弯曲和逐渐增大的离散程度。杠杆值和Cook距离能找出对拟合影响最大的汽车。
- 最小二乘法遇到一个异常点就会失效，而中位数能抵抗一半数据的干扰（@thm:linm-breakdown）。Huber损失是凸函数且导数有界（@prop:linm-huber-convex），迭代重加权最小二乘法（IRLS）在每一步都降低目标函数（@thm:linm-irls-descent）。
- 检验损失$\rho_\tau$的最小化解是样本分位数（@thm:linm-quantile-minimizer）。分位数回归是一个线性规划问题，其最优拟合经过$p$个点（@thm:linm-quantile-lp）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa_2(X)$ | 设计矩阵的条件数 | @sec:linm-computing |
| $B_{j,k}(x)$ | 度为$k$的B样条曲线，起始于结点$t_j$ | @sec:linm-basis |
| $\varepsilon^*$ | 估计量的有限样本破坏点 | @sec:linm-robust |
| $\rho_c$ | 兰兰提出的带有截断的Huber损失函数 $c$ | @sec:linm-robust |
| $\psi_c$ | 哈伯损失的导数，$\max(-c, \min(c, r))$ | @sec:linm-robust |
| $w_i$ | 观测值 $i$ 在迭代加权最小二乘法一步中的权重 $\min(1, c/\lvert r_i \rvert)$ | @sec:linm-robust |
| $\rho_\tau$ | 第$\tau$层的检查损失 | @sec:linm-quantile |
| $F_\tau$ | 在水平 $\tau$ 上，分位数回归的目标 | @sec:linm-quantile |
