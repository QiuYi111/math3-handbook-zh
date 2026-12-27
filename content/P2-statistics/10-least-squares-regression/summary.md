---
title: 本章小结
---

- 最小二乘直线使纵向误差的平方和最小。其斜率为$\frac{S_{xy}}{S_{xx}} = r\frac{s_y}{s_x}$，因此$y$的预测值偏离其均值的标准差数少于$x$：这是回归效应（@eq:ols-line，@pit:ols-regression-fallacy）。
- 线性回归模型为$\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$，设计矩阵的秩为$p$，误差项互不相关且方差为$\sigma^2$（@def:ols-linear-model，@def:ols-design-matrix）。
- 最小二乘估计量是 $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$，拟合值 $H\mathbf{Y}$是数据在列空间（@thm:ols-estimator-formula，@prop:ols-hat-properties）上的正交投影。
- $\hat{\boldsymbol{\beta}}$无偏，协方差为$\sigma^2(X^{\mathsf T}X)^{-1}$，且$s^2 = \frac{\operatorname{RSS}}{n - p}$是$\sigma^2$（@thm:ols-moments，@prop:ols-rss-expectation）的无偏估计。
- 当误差服从正态分布时，$\frac{\hat\beta_j - \beta_j}{\operatorname{se}_j}$服从分布$t(n - p)$。由此可得到系数的区间、均值响应的区间和新响应的区间（@thm:ols-normal-inference，@prop:ols-mean-response，@prop:ols-prediction-interval）。这些区间以模型（@pit:ols-extrapolation）为前提。
- $h_{ii}$ 位于 $[0, 1]$ 中，用于衡量第 $i$ 行与其他行之间的偏离程度。Cook 距离将其与残差结合，等于当该点被删除时拟合值的移动量（@def:ols-hat-value、@def:ols-cooks-distance、@lem:ols-delete-one）。
- 几乎线性相关的列会使方差按$\operatorname{VIF}_j = \frac{1}{1 - R_j^2}$放大（@prop:ols-vif）。岭回归会缩小估计值并引入偏差，并且在$\lambda$合适时，其均方误差比最小二乘法小（@def:ols-ridge，@thm:ols-ridge-mse）。
- 增加列时，训练误差总是下降。留一交叉验证用捷径$\frac1n\sum_i\big(\frac{e_i}{1 - h_{ii}}\big)^2$（@def:ols-loocv，@thm:ols-loocv-shortcut）估计预测误差，只需进行一次拟合。
- 用 Householder QR 法计算拟合，而不用正规方程，因为$\kappa(X^{\mathsf T}X) = \kappa(X)^2$（@alg:ols-qr，@ex:ols-ill-conditioned）。

## 本章符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S_{xx}$ | $x$值与其均值之差的平方和 | @sec:ols-line |
| $\hat{\boldsymbol{\beta}}$ | 线性回归模型系数向量的最小二乘估计量 | @sec:ols-estimator |
| $H$ | 帽子矩阵$X(X^{\mathsf T} X)^{-1}X^{\mathsf T}$ | @sec:ols-estimator |
| $\operatorname{RSS}$ | 残差平方和，即残差的平方和 | @sec:ols-estimator |
| $s^2$ | 残差方差$\operatorname{RSS}/(n - p)$，是误差方差的无偏估计量 | @sec:ols-moments |
| $h_{ii}$ | 观测值$i$对应的帽子值，即帽子矩阵的对角元素$(i, i)$ | @sec:ols-diagnostics |
| $r_i$ | 观测值$i$的标准化残差 | @sec:ols-diagnostics |
| $\hat{\boldsymbol{\beta}}_{(i)}$ | 去掉观测值$i$后，由其余数据得到的最小二乘估计 | @sec:ols-diagnostics |
| $D_i$ | 观测值$i$的库克距离 | @sec:ols-diagnostics |
| $\operatorname{TSS}$ | 总平方和，即响应值与其均值之间偏差的平方和 | @sec:ols-diagnostics |
| $R^2$ | 决定系数 $1 - \operatorname{RSS}/\operatorname{TSS}$ | @sec:ols-diagnostics |
| $\operatorname{VIF}_j$ | 回归变量$j$的方差膨胀因子 | @sec:ols-ridge |
| $\hat{\boldsymbol{\beta}}_\lambda$ | 惩罚为$\lambda$时的岭回归估计量 | @sec:ols-ridge |
| $\bar R^2$ | 调整后的决定系数，$1 - \frac{\operatorname{RSS}/(n - p)}{\operatorname{TSS}/(n - 1)}$ | @sec:ols-model-choice |
| $\operatorname{CV}$ | 模型的留一交叉验证误差 | @sec:ols-model-choice |
