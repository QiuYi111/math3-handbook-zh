---
title: 本章小结
---

- 统计模型是数据的一族分布$\{P_\theta : \theta \in \Theta\}$（@def:pest-model）。当不同参数给出不同分布时，它是可识别的（@def:pest-identifiable）。关于估计量的每个结论都只在模型（@pit:pest-model-assumption）下成立。
- 估计量是一个统计量$T = t(X)$，用于猜测$g(\theta)$（@def:pest-estimator）。它的偏倚是$E_\theta T - g(\theta)$，当对每个$\theta$，偏倚都为0时，称为无偏（@def:pest-bias）。
- 均方误差等于方差加上偏倚的平方（@def:pest-mse，@thm:pest-bias-variance）。对于正态样本，有偏的$\hat\sigma_n^2$优于无偏的$S_n^2$（@prop:pest-s2-mse）。对于序号，最大值优于平均值（@prop:pest-uniform-max）。当没有公式时，模拟可以同时衡量两种误差（@alg:pest-mse）。
- 当估计量在每种$P_\theta$（@def:pest-consistent）下以概率收敛到$g(\theta)$时，称为一致估计量。均方误差趋于0就足够了（@prop:pest-mse-consistent），连续函数保持一致性（@lem:pest-continuous-map）。
- 矩法将模型的矩与样本矩相匹配（@def:pest-method-of-moments）。当矩映射具有连续逆时，该方法是强一致的（@thm:pest-moments-consistent）。
- 一个统计量是充分的，当给定它时，数据的条件分布不依赖于 $\theta$（@def:pest-sufficient）。因子分解定理用于寻找充分统计量（@thm:pest-factorization），指数族的充分统计量是和（@def:pest-exponential-family，@prop:pest-expfam-sufficient）。
- 以充分统计量为条件时，偏倚保持不变且不会增加误差（@thm:pest-rao-blackwell）。一个关于完备充分统计量的无偏函数是最小方差无偏估计量（@def:pest-complete，@thm:pest-lehmann-scheffe）。
- 误差曲线相交，因此没有估计量在所有$\theta$上都是最优的。相对效率通过比较两个估计量的误差来衡量，对于重尾分布，中位数优于均值（@prop:pest-median-efficiency）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\hat{\theta}$ | 参数 $\theta$ 的一个估计量 | @sec:pest-estimators |
| $b_T(\theta)$ | 估计量$T$的偏倚$E_\theta T - g(\theta)$ | @sec:pest-estimators |
| $\operatorname{MSE}_T(\theta)$ | 估计量$T$的均方误差$E_\theta (T - g(\theta))^2$ | @sec:pest-estimators |
