---
title: 本章小结
---

- 本章拟合了来自11项标准化测量的1599款红葡萄酒的品质，其中1199款用于训练，400款用于测试（@eq:rgl-test-error）。最小二乘法的测试误差为0.436，两个共线列（固定酸度和密度）的区间最宽。
- 岭回归最小化 $\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$（@eq:rgl-ridge）。在奇异值分解$X = UDV^{\mathsf T}$中，它将$y$沿第$j$个主成分得分的分量乘以$d_j^2/(d_j^2 + \lambda)$（@eq:rgl-ridge-svd），所以它在数据变化最小的地方收缩最多。@alg:rgl-ridge用一次奇异值分解算出整条路径。
- 线性拟合$Hy$的有效自由度为$\operatorname{tr} H$（@def:rgl-effective-df）。岭回归的有效自由度为$\sum_j d_j^2/(d_j^2 + \lambda)$，它从$p$降到0（@thm:rgl-effective-df）。岭回归也是在球上的最小二乘，它还是在方差比$\lambda = \sigma^2/\tau^2$的正态先验下的后验均值（@prop:rgl-ridge-prior）。
- 套索最小化$\frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$（@eq:rgl-lasso）。一个向量是解，当且仅当每个协方差$x_j^{\mathsf T} r / n$在非零系数处等于$\lambda \operatorname{sign} b_j$，在其余系数处落在$[-\lambda, \lambda]$中（@thm:rgl-lasso-kkt）。当列正交时，套索对最小二乘系数做软阈值，岭回归对它们做缩放，最佳子集选择则对它们做硬阈值（@thm:rgl-orthonormal）。
- 坐标下降法每次更新一个系数，用的是软阈值（@prop:rgl-coordinate-update，@alg:rgl-lasso-cd）。借助热启动，它在葡萄酒数据上只需几千次廉价的扫描就能算出100个权重，并且优于C4的近端梯度法。
- 套索路径从$\lambda_{\max} = \lVert X^{\mathsf T} y \rVert_\infty / n$开始（@prop:rgl-lambda-max），拟合唯一（@prop:rgl-fit-unique），并且是分段线性的（@thm:rgl-path-linear）。带套索修正的最小角回归逐节点地沿着它走（@alg:rgl-lars）。在葡萄酒数据上，有系数会离开路径又返回。
- 在测试葡萄酒上，岭回归的误差达到0.430，套索用六个测量达到0.432。两者相对最小二乘的改进都在一个标准误差之内。沿路径得到的最小测试误差偏乐观，要诚实地选取$\lambda$，需要用到没有参与测试的数据。
- 若$\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$，则无论设计矩阵如何，拟合误差至多为$3\lambda \lVert \beta^* \rVert_1$（@thm:rgl-slow-rate）。在受限特征值条件下，其量级为$k\lambda^2/\kappa$（@def:rgl-restricted-eigenvalue，@prop:rgl-fast-rate）。在不可表示条件下，当系数足够大时，套索能找出支持集（@def:rgl-irrepresentable，@thm:rgl-support）。
- 弹性网在套索的基础上加上岭惩罚（@def:rgl-elastic-net）。它能让一组相关的列一起进出，并且有唯一解。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lambda$ | 惩罚的权重 | @sec:rgl-ridge |
| $\hat\beta_\lambda$ | 权重为$\lambda$时的岭估计或套索估计 | @sec:rgl-ridge |
| $H_\lambda$ | 岭回归的帽子矩阵 $X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$ | @sec:rgl-ridge |
| $\operatorname{df}(\lambda)$ | 拟合的有效自由度 | @sec:rgl-ridge |
| $F(b)$ | Lasso 的目标 | @sec:rgl-lasso |
| $S_\lambda$ | 在 $\lambda$ 处进行软阈值化 | @sec:rgl-lasso |
| $\lambda_{\max}$ | 使套索解为0的最小权重 | @sec:rgl-path |
| $\beta^*$ | 真实系数，其支持集$S$的大小为$k$ | @sec:rgl-recovery |
| $\kappa$ | 限制特征值条件的常数 | @sec:rgl-recovery |
| $\gamma$ | 可表示条件的常数 | @sec:rgl-recovery |
| $\alpha$ | 弹性网络惩罚中1-范数的占比 | @sec:rgl-recovery |
