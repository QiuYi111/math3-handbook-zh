---
title: 本章小结
---

- 简单特征值的条件数为$\kappa(\lambda) = \lVert y \rVert \lVert x \rVert / \lvert y^{*} x \rvert$（@def:evc-eigenvalue-condition），变化$E$会使其移动$y^{*} E x / y^{*} x + O(\lVert E \rVert^{2})$（@prop:evc-condition-first-order）。对于正规矩阵，$\kappa = 1$。大小为$n$的若尔当块会把变化$\varepsilon$转化为量级为$\varepsilon^{1/n}$的移动（@prop:evc-jordan-perturbation）。
- 幂法收敛到主特征向量的速度为 $\lvert \lambda_2 / \lambda_1 \rvert$（@thm:evc-power-rate）。对于对称矩阵，瑞利商的误差为 $(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$，因此其收敛速度为该速率的平方（@thm:evc-rayleigh-symmetric）。
- 带移位$\sigma$的反向迭代以速率$\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$收敛（@prop:evc-inverse-rate），而且近乎奇异的求解不会造成问题。对于对称矩阵，瑞利商迭代三次收敛（@thm:evc-rqi-cubic）。
- QR 算法是对单位矩阵的同步迭代：$A^{k} = \bar Q_k \bar R_k$和$A_k = \bar Q_k^{\mathsf T} A \bar Q_k$（@thm:evc-qr-simultaneous）。在 Hessenberg 形式上，采用压缩和 Wilkinson 移位（@def:evc-wilkinson-shift），每个特征值只需几步，全部特征值约需$10 n^{3}$次浮点运算。
- 对于对称三对角矩阵，Sturm计数$\nu(x)$，即$T - xI$中负主元的个数，等于小于$x$（@thm:evc-sturm-count）的特征值个数，二分法每比特可找到一个特征值，耗时$O(n)$次浮点运算。雅可比方法每次旋转使$\operatorname{off}(A)^{2}$减少$2 a_{pq}^{2}$（@prop:evc-jacobi-off）。
- 多项式的根是其伴随矩阵的特征值（@prop:evc-companion），高斯节点是正交多项式的 Jacobi 矩阵的特征值。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\kappa(\lambda)$ | 简单特征值的条件数 | @sec:evc-conditioning |
| $R(x)$ | Rayleigh 商 $x^{\mathsf T} A x / x^{\mathsf T} x$ | @sec:evc-power |
| $\operatorname{off}(A)$ | 方阵对角线以外元素平方和的平方根 | @sec:evc-sturm |
| $\nu(x)$ | Sturm 计数，即小于$x$的特征值个数 | @sec:evc-sturm |
