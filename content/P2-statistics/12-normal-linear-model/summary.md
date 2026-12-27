---
title: 本章小结
---

- 正态线性模型是$\mathbf{Y} \sim \mathcal{N}_n(X\boldsymbol{\beta}, \sigma^2 I_n)$。其最大似然估计是$\hat{\boldsymbol{\beta}}$的最小二乘估计，以及$\hat{\sigma}^2 = \frac{\operatorname{RSS}}{n}$，后者有向下偏倚（@def:nlm-normal-linear-model，@prop:nlm-mle，@pit:nlm-mle-variance）。
- 线性估计量$\mathbf{c}^{\mathsf T}\mathbf{Y}$在$X^{\mathsf T}\mathbf{c} = \mathbf{a}$时是$\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$的无偏估计。线性函数是可估的，当且仅当$\mathbf{a}$位于$X$的行空间中（@def:nlm-linear-unbiased，@eq:nlm-unbiased，@prop:nlm-estimable）。
- 高斯-马尔可夫定理：当误差项不相关且有相等方差时，$\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$在所有线性无偏估计量中方差最小，且$\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$是半正定的。该结论不涉及有偏估计量或非线性估计量（@thm:nlm-gauss-markov，@pit:nlm-best-in-class）。
- 用$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2V$，广义最小二乘法$(X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y}$最佳。它是对数据经$V^{-1/2}$白化后的最小二乘法，当$V$为对角阵时即为加权最小二乘法（@def:nlm-gls，@thm:nlm-aitken，@alg:nlm-gls）。
- 设$\mathbf{Z}$为标准正态，$A$为对称阵，则$\mathbf{Z}^{\mathsf T}A\mathbf{Z}$恰好服从卡方分布当且仅当$A^2 = A$，自由度为$\operatorname{rank}A$。两个这样的二次型在$AB = 0$时相互独立（@thm:nlm-idempotent-chi-squared，@prop:nlm-craig）。
- 科克伦定理：若$I_n = \sum_i A_i$，其中$A_i$为对称阵且$\sum_i\operatorname{rank}A_i = n$，则各二次型$\mathbf{Z}^{\mathsf T}A_i\mathbf{Z}$是独立的卡方变量（@thm:nlm-cochran，@eq:nlm-three-pieces）。
- 在原假设之外，这些分布为非中心分布，其均值为$r + \lambda$对于$\chi^2(r, \lambda)$；检验的效力随$\lambda$（@def:nlm-noncentral-chi-squared，@prop:nlm-noncentral-mean）增大而增加。
- 在$H_0 : C\boldsymbol{\beta} = \mathbf{0}$下，$F$统计量为$\frac{(\operatorname{RSS}_0 - \operatorname{RSS})/q}{\operatorname{RSS}/(n - p)}$。它服从$F(q, n - p, \lambda)$分布，是似然比检验；$t$检验和单因素方差分析是它的特例（@thm:nlm-f-test，@prop:nlm-f-lrt，@cor:nlm-t-test，@cor:nlm-anova-f）。
- $\boldsymbol{\beta}$的置信椭球来自相同的$F$定律。它在所有方向上的投影给出谢夫区间，在回归线上的投影给出工作-霍特利带（@prop:nlm-ellipsoid，@prop:nlm-scheffe-shadows，@prop:nlm-working-hotelling）。
- 在非正态条件下，估计量的均值和协方差不变；当帽子值较小时，大样本下$F$检验是正确的。方差不相等时，三明治估计量能给出相合的标准误，但在小样本中偏小（@prop:nlm-large-sample、@prop:nlm-sandwich、@pit:nlm-sandwich-small-n）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat{\sigma}^2$ | 误差方差的最大似然估计量 $\operatorname{RSS}/n$ | @sec:nlm-model |
| $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ | 广义最小二乘估计量 | @sec:nlm-gls |
| $s_V^2$ | 从广义最小二乘法残差中得到 $\sigma^2$ 的无偏估计量 | @sec:nlm-gls |
| $\operatorname{RSS}_0$ | 减少模型的残差平方和 | @sec:nlm-f-test |
| $P_0$ | 减少模型的帽子矩阵 | @sec:nlm-f-test |
| $\hat V$ | 最小二乘估计量协方差的沙拉估计量 | @sec:nlm-robustness |
