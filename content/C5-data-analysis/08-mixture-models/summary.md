---
title: 本章小结
---

- 有限混合分布是带隐含标签的两阶段实验的概率分布（@def:gmm-mixture）。高斯混合分布有$d = (k - 1) + kp + kp(p+1)/2$个自由参数（@def:gmm-gaussian-mixture，@eq:gmm-params）。
- 各个组件的$k!$种排列顺序的似然相同（@prop:gmm-label-switching）。它无上界，特征值的下限$\varepsilon$限制了它的大小（@thm:gmm-unbounded）。
- EM 方法在每一步最大化完全数据对数似然的期望$Q(\theta \mid \theta_t)$（@def:gmm-complete-likelihood、@def:gmm-em）。依据吉布斯不等式（@thm:gmm-em-ascent），每一步至少使$\ell$增加$Q$的提升量。
- EM 是对 ELBO 的坐标上升法 $F(q, \theta) \le \ell(\theta)$（@def:gmm-elbo、@prop:gmm-elbo、@prop:gmm-coordinate-ascent）。
- 对于高斯混合模型，M步是对每个成分进行加权均值和协方差计算（@thm:gmm-m-step，@alg:gmm-em）。
- 当权重相等、协方差为$\sigma^2 I$时，随着$\sigma \to 0$，EM 方法趋于 Lloyd 算法（@thm:gmm-hard-limit）。责任度衡量不确定性。
- EM 的极限点在吴氏条件下是关键点（@thm:gmm-wu）。其收敛速度是线性的。BIC 在剔除低于下限的拟合后，选择$k$（@eq:gmm-bic、@alg:gmm-bic）。
- 对于数据随机缺失的正态对，EM 算法收敛于最大似然估计。其填补值位于完整数据的回归线上（@thm:gmm-missing-normal、@alg:gmm-em-missing）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi_j$ | 混合模型中成分$j$的权重 | @sec:gmm-mixtures |
| $f(x; \mu, \Sigma)$ | 正态密度 | @sec:gmm-mixtures |
| $f(x; \theta)$ | 混合物的密度 | @sec:gmm-mixtures |
| $\ell(\theta)$ | 观测数据的对数似然 | @sec:gmm-mixtures |
| $\gamma_{ij}$ | 成分$j$对点$i$的责任度 | @sec:gmm-mixtures |
| $N_j$ | 成分$j$的软计数 | @sec:gmm-mixtures |
| $\varepsilon$ | 方差下限 | @sec:gmm-mixtures |
| $\ell_c(\theta; z)$ | 完整数据对数似然 | @sec:gmm-em |
| $Q(\theta \mid \theta')$ | 完全数据对数似然的期望值 | @sec:gmm-em |
| $F(q, \theta)$ | 证据下界 | @sec:gmm-em |
| $J$ | EM映射在极限处的导数 | @sec:gmm-convergence |
| $\tau^2$ | $y$在$x$条件下的条件方差 | @sec:gmm-missing |
