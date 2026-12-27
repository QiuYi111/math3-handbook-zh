---
title: 本章小结
---

- 对$H_0 : \theta \in \Theta_0$相对于$H_1 : \theta \in \Theta_1$的检验，当检验统计量落入预先确定的拒绝域（@def:hyt-hypotheses，@def:hyt-test）时拒绝$H_0$。不拒绝$H_0$并不能证明它（@pit:hyt-accept）。
- 水平是拒绝真实零假设的最大概率，功效函数$\beta(\theta)$给出在每个$\theta$（@def:hyt-size，@def:hyt-power-function）处的拒绝概率。对于z检验，$\beta(\mu) = \Phi(\sqrt n\, d - z_\alpha)$（@prop:hyt-power-normal）。
- p值是数据拒绝原假设（@def:hyt-p-value）的最小水平。在原假设下它服从均匀分布，对于离散数据则更大（@thm:hyt-p-uniform）。它不是原假设为真的概率（@pit:hyt-p-not-probability）。
- 对于简单原假设对简单备择假设，当$\frac{f_1}{f_0}$较大时拒绝的检验是最优的（@def:hyt-randomized，@thm:hyt-neyman-pearson）。
- 在具有单调似然比的分布族中，当统计量较大时拒绝的单边检验是UMP检验（@def:hyt-ump，@def:hyt-mlr，@thm:hyt-karlin-rubin）。对双侧备择假设，不存在UMP检验（@prop:hyt-no-two-sided-ump）。
- t 检验、Welch 检验和 F 检验适用于正态数据（@prop:hyt-t-test，@prop:hyt-two-sample）。在查看数据之前，应确定检验的单侧性（@pit:hyt-one-sided-after）。
- 似然比检验比较在$H_0$下的最优拟合与整体最优拟合（@def:hyt-lrt，@prop:hyt-t-test-lrt）。由威尔克斯定理，$-2 \ln \Lambda_n$趋于$\chi^2(r)$，其中$r$是$H_0$固定的参数个数（@thm:hyt-wilks），但不适用于$\Theta$的边界情形（@pit:hyt-wilks-boundary）。
- 皮尔逊统计量近似于计数的似然比（@prop:hyt-pearson-lr）。每个估计参数减少一个自由度，一个$r$乘以$c$的表格有$(r - 1)(c - 1)$（@prop:hyt-pearson-df，@prop:hyt-independence-test）个自由度。将预期计数较小的单元格合并（@pit:hyt-small-counts）。
- 一组检验所接受的值构成一个置信集，而一个置信集给出一个检验（@thm:hyt-duality）。
- 邦弗朗尼校正和霍姆程序在任何相依性下都能控制族错误率，且霍姆程序拒绝的至少与@def:hyt-fwer、@alg:hyt-holm、@prop:hyt-holm一样多。显著效应可能太小而没有实际意义（@pit:hyt-significant-not-important）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H_0$ | 原假设，即$\theta \in \Theta_0$| @sec:hyt-logic |
| $H_1$ | 备择假设，即$\theta \in \Theta_1$ | @sec:hyt-logic |
| $\Theta_0$ | 原假设的参数取值集合 | @sec:hyt-logic |
| $\beta(\theta)$ | 幂函数，检验在 $\theta$ 时拒绝的概率 | @sec:hyt-logic |
| $p(t)$ | 检验在观测统计量处的p值 $t$ | @sec:hyt-p-values |
| $\phi(x)$ | 一个测试函数，随机测试在 $x$ 处拒绝的概率 | @sec:hyt-neyman-pearson |
| $\Lambda_n$ | 样本量为$n$时的似然比统计量 | @sec:hyt-likelihood-ratio |
