---
title: 本章小结
---

- 决策问题由模型、行动集和损失组成。风险函数是规则在各$\theta$处的平均损失（@def:dcsn-problem，@def:dcsn-risk）。可容许规则没有更好的规则（@def:dcsn-admissible）。
- 对凸损失，给定充分统计量的条件期望至少同样好（@thm:dcsn-rao-blackwell）。对任何损失，只使用$T$的随机化规则有相同的风险（@prop:dcsn-sufficient-rules）。
- 贝叶斯规则使后验损失最小（@thm:dcsn-bayes）。若它在整个模型的零测集意义下唯一，则是可容许的（@prop:dcsn-bayes-admissible）。
- 风险处处不超过其贝叶斯风险的贝叶斯规则是最小最大规则（@thm:dcsn-minimax）。比例问题中的$(X + \frac12 \sqrt n)/(n + \sqrt n)$就是一个例子。正态数据的均值在任何维数下都是最小最大估计（@prop:dcsn-mean-minimax）。
- 布莱思的方法用一列测度证明可容许性（@thm:dcsn-blyth）。均值对$d = 1$是可容许的（@thm:dcsn-mean-admissible）。
- 当$d \ge 3$时，对每个$\theta$，James–Stein 规则的总平方误差都小于$X$的（@thm:dcsn-james-stein）。但某个坐标的误差可能变大。
- 对有限的$\Theta$，最小的最大风险是最大的$r(\pi)$（@thm:dcsn-minimax-finite），且每个风险有限的容许规则都是贝叶斯规则（@thm:dcsn-complete-class）。
- 在位置族中，皮特曼估计量是最佳等变估计量（@thm:dcsn-pitman）。重复博弈可以在$\sqrt{\ln k/(2N)}$的误差范围内找到最不利先验（@prop:dcsn-play）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R(\theta, \delta)$ | 规则$\delta$在$\theta$处的风险 | @sec:dcsn-risk |
| $r(\pi, \delta)$, $r(\pi)$ | $\delta$的贝叶斯风险，及其在所有规则上的下确界 | @sec:dcsn-bayes |
| $\rho(a \mid x)$ | 行动的后验损失 $a$ | @sec:dcsn-bayes |
| $\delta_{JS}$, $\delta_+$ | James–Stein 规则及其正部 | @sec:dcsn-stein |
| $S$, $V$ | 风险集合与有限 $\Theta$ 的最小最大值 | @sec:dcsn-finite |
| $\delta_P$ | 皮特曼估计量 | @sec:dcsn-equivariance |
