---
title: 本章小结
---

- $\operatorname{Unif}(a, b)$在$[a, b]$上的密度为$1/(b - a)$，均值为$(a + b)/2$，方差为$(b - a)^2/12$（@def:uniform-law，@prop:cl-uniform-facts）。
- $\operatorname{Exp}(\lambda)$的尾部为$e^{-\lambda t}$，均值为$1/\lambda$，方差为$1/\lambda^2$（@def:exponential-law，@prop:cl-exponential-moments）。它是缩放几何分布的极限（@prop:exponential-geometric-limit），也是$[0, \infty)$上唯一具有无记忆性的分布律（@thm:exponential-memoryless，@exr:cl-memoryless-characterization）。
- $\mathcal{N}(\mu, \sigma^2)$的均值为$\mu$，方差为$\sigma^2$，且正态变量的仿射变换仍是正态分布（@def:normal-law、@thm:normal-density-integrates、@thm:normal-affine）。因此，每一个正态概率都是$\Phi$（@eq:cl-normal-standardize）的取值。辛普森法则计算$\Phi$。
- $\operatorname{Gamma}(\alpha, \lambda)$的期望是$\alpha/\lambda$，方差是$\alpha/\lambda^2$。对于整数$\alpha = r$，它是第$r$个事件的等待分布（@def:gamma-law，@thm:gamma-mean-variance）。$\operatorname{Beta}(\alpha, \beta)$在$[0, 1]$上定义，其期望是$\alpha/(\alpha + \beta)$（@def:beta-law，@prop:cl-beta-moments）。
- 标准正态变量的平方服从$\chi^2(1)$，且$\chi^2(k) = \operatorname{Gamma}(\frac k2, \frac12)$（@def:cl-chi-squared）。柯西分布是均匀角度$\Theta$对应的$x_0 + \gamma \tan\Theta$的分布，它没有均值（@prop:cl-cauchy-tangent）。
- 要从分布函数为$F$的分布中抽样，对均匀随机数应用$F^{-1}$（@thm:quantile-transform，@sec:cl-sampling）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Unif}(a, b)$ | 均匀分布 | @sec:cl-uniform |
| $\operatorname{Exp}(\lambda)$ | 指数分布 | @sec:cl-exponential |
| $\mathcal{N}(\mu, \sigma^2)$ | 正态分布 | @sec:cl-normal |
| $\varphi(x)$ | 标准正态密度 | @sec:cl-normal |
| $\Phi(x)$ | 标准正态分布函数 | @sec:cl-normal |
| $\operatorname{Gamma}(\alpha, \lambda)$ | 伽马分布 | @sec:cl-gamma-beta |
| $\mathrm{B}(\alpha, \beta)$ | 贝塔函数 | @sec:cl-gamma-beta |
| $\operatorname{Beta}(\alpha, \beta)$ | 贝塔分布 | @sec:cl-gamma-beta |
| $\chi^2(k)$ | 卡方分布 | @sec:cl-normal-functions |
| $\operatorname{Cauchy}(x_0, \gamma)$ | 柯西分布 | @sec:cl-normal-functions |
