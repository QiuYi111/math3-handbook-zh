---
title: 本章小结
---

- 置信集是一个随机集合 $C(X)$，其覆盖概率 $\gamma(\theta)$是指它包含真实值（@def:cint-confidence-set，@def:cint-coverage）的概率。置信水平是方法的一个属性，而不是数据输入后参数的概率（@pit:cint-probability-of-mu）。
- 枢轴是一个依赖于数据和参数但其分布规律与参数无关的函数，其分位数可给出精确区间（@def:cint-pivot，@thm:cint-pivot-interval）。在正态样本中，$t$区间覆盖$\mu$，卡方区间覆盖$\sigma^2$（@thm:cint-t-interval，@prop:cint-variance-interval）。两者均依赖于正态性，方差区间依赖程度最高（@pit:cint-normality）。
- 两个独立样本在方差相等时给出$\mu_1 - \mu_2$的合并区间，在方差可能不等时给出Welch区间（@thm:cint-two-sample-t，@prop:cint-welch）。配对数据需要均值差的区间（@prop:cint-paired，@pit:cint-paired-as-independent）。
- 对于比例，Wald区间的覆盖效果很差，即使$n$很大也是如此（@pit:cint-wald-proportion）。Wilson区间通过反演得分统计量得到，覆盖率接近指定水平（@def:cint-wilson，@prop:cint-wilson-solves）。Clopper-Pearson区间通过反演二项分布尾部得到，覆盖率从不低于指定水平（@def:cint-clopper-pearson，@thm:cint-clopper-pearson-coverage）。精确覆盖率是一个有限和（@alg:cint-coverage）。
- 在正则模型中，最大似然估计给出的瓦尔德区间$\hat\theta_n \pm z_{\alpha/2} / \sqrt{n I(\hat\theta_n)}$具有渐近水平$1 - \alpha$（@thm:cint-wald-asymptotic）。一个方差稳定变换使标准误与$\theta$无关（@prop:cint-variance-stabilizing）。
- 似然区间保留满足$\ell_n(\theta) \ge \ell_n(\hat\theta_n) - \frac12 \chi^2_{1, \alpha}$的$\theta$。它具有渐近水平，能反映似然的偏斜，并且在任何重参数化下都不变（@def:cint-likelihood-interval，@prop:cint-likelihood-asymptotic，@pit:cint-wald-boundary）。
- 预测区间涵盖一个新的观测值，其宽度比均值的置信区间宽约$\sqrt{n+1}$（@def:cint-prediction-interval，@prop:cint-prediction，@pit:cint-prediction-normality）。区间宽度决定了研究的规模（@prop:cint-sample-size）。
- 多个水平为$1 - \alpha$的区间同时失效的可能性，可能远大于$\alpha$。Bonferroni规则对$k$个区间中的每个区间使用水平$1 - \frac\alpha k$（@prop:cint-bonferroni）；而根据数据看过之后选出的区间会失去其水平（@pit:cint-selected）。

## 符号

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $C(X)$ | 置信集，由数据计算出的一组参数值 | @sec:cint-meaning |
| $\gamma(\theta)$ | 参数值$\theta$处置信集的覆盖概率 | @sec:cint-meaning |
| $t_{k, \alpha}$ | 上端点 $\alpha$ 的 $t$ 分布，自由度为 $k$ | @sec:cint-pivots |
| $\chi^2_{k, \alpha}$ | 渐近分布中卡方分布的上$\alpha$点，自由度为$k$ | @sec:cint-pivots |
| $S_p^2$ | 两个样本的合并方差 | @sec:cint-two-samples |
| $F_{m, n, \alpha}$ | 上端点 $\alpha$ 的 $F$ 分布，具有 $m$ 和 $n$ 个自由度 | @sec:cint-two-samples |
| $z_\alpha$ | 标准正态分布的上$\alpha$点 | @sec:cint-proportion |
| $J_n(\theta)$ | 样本量为$n$时的观测信息 | @sec:cint-wald |
