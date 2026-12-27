---
title: 正态线性模型：Gauss-Markov 与 Cochran
---

第十章一次检验一个系数，使用了$t$统计量。科学中的许多问题需要同时考察多个系数。是否需要曲线，还是直线就足够了？四种肥料的平均产量是否相同？包含十个自变量的模型是否比包含三个自变量的模型解释力更强？每一个问题都是将一个小模型与包含它的较大模型进行比较。@fig:nlm-opening展示了在$\mathbb{R}^3$中的这种比较。数据向量$\mathbf{y}$被投影到较大模型所在的平面上，以及投影到较小模型所在的直线上。两个残差以及两个拟合值的差构成一个直角三角形。

::: figure fig:nlm-opening {fig=p2-nlm-opening width=1}
数据$\mathbf{y} = (1, 3, 2)$在$\mathbb{R}^3$中，平面$L$由$\mathbf{1}$和$\mathbf{x} = (1, 2, 3)$张成，直线$L_0$属于$\mathbf{1}$。平面中的拟合为$\hat{\mathbf{y}} = (1.5, 2, 2.5)$，直线上的拟合为$\hat{\mathbf{y}}_0 = (2, 2, 2)$。残差的平方长度为$\operatorname{RSS} = 1.5$和$\operatorname{RSS}_0 = 2$，边$\hat{\mathbf{y}} - \hat{\mathbf{y}}_0$的平方长度为$0.5 = 2 - 1.5$。
:::

$F$统计量比较两个平方长度，每个长度除以其自由度数。当误差服从正态分布且较小模型为真时，该比率的分布是精确的，适用于任意样本量。其证明基于两个定理。高斯-马尔可夫定理指出，最小二乘法给出最优线性无偏估计量，且无需假设正态性。科克伦定理将正态变量的平方和分解为相互独立的卡方部分，从而直接得出$F$定律。

## 学习目标

学完本章后，你可以：

- 写出正态线性模型，求其最大似然估计量，并解释为什么$\sigma^2$的估计量$\frac{\operatorname{RSS}}{n}$是有偏的；
- 判断系数的线性函数是否可估，并找出它的所有线性无偏估计量；
- 证明 Gauss-Markov 定理的标量形式和矩阵形式，并解释为什么岭回归不违背该定理；
- 用广义最小二乘法或加权最小二乘法拟合具有相关或异方差误差的模型，并通过白化证明艾肯定理。
- 求正态向量上二次型的分布，证明Cochran定理，并应用非中心卡方分布；
- 推导线性假设的精确$F$检验，计算其功效，并证明它等于似然比检验。
- 绘制两个系数的置信椭圆，并使用Scheffé区间和Working-Hotelling带。
- 指出哪些结果需要正态性，当方差不相等时使用沙拉标准误；
- 用 Go 计算$F$检验、广义最小二乘拟合和置信椭圆。

## 预备知识

从A1部分你需要投影矩阵（@def:orthogonal-projection、@prop:orth-projection-matrix）、秩和迹（@def:rank、@def:trace）以及二次型（@def:quadratic-form）。你还需要谱定理（@thm:spectral-real）、正定和半正定矩阵（@def:positive-definite、@def:positive-semidefinite）、Cholesky分解（@thm:cholesky）以及柯西-施瓦茨不等式（@thm:cauchy-schwarz）。从A2部分你需要直和（@thm:inv-direct-sum-many）以及正算子的平方根（@thm:spec-square-root）。从P1部分你需要矩生成函数（@thm:mgf-uniqueness）。从第二章你需要法向量及其投影（@thm:sdist-mvn-affine、@thm:sdist-mvn-independence、@prop:sdist-orthogonal-invariance、@cor:sdist-independent-projections、@thm:sdist-projection-chi-squared）以及$F$定律（@def:sdist-f）。从第四章和第六章你需要最大似然估计（@def:mle-mle）以及似然比检验（@def:hyt-lrt）。从第十章你需要线性模型、最小二乘估计及其矩（@def:ols-linear-model、@thm:ols-estimator-formula、@thm:ols-moments、@thm:ols-normal-inference）。
