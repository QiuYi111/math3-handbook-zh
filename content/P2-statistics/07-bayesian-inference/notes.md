---
title: 补充阅读
---

## 历史

托马斯·贝叶斯于1761年去世。他的朋友理查德·普莱斯在他遗稿中发现一篇论文，并将其寄给皇家学会，该学会于1763年卷中刊印了这篇论文@bayes1763。在论文中，一个球被投掷到水平桌面上，其位置是均匀分布的，后续投掷结果落在其左或右。贝叶斯求出了未知位置位于两个界限之间的概率，这是参数的首个后验概率。物理实验设置使他的均匀先验成为实验的一部分。

皮埃尔-西蒙·拉普拉斯于1773年撰写关于原因概率的论文，并于1774年发表[@laplace1774]。他提出：各原因的概率与在每种原因下事件发生的概率成正比，这正是先验概率相等时的贝叶斯法则。在同一篇论文中，他针对从罐中抽签的问题，得出了如今称为“后继规则”的结果。斯蒂芬·斯蒂格勒翻译了这篇论文，并在其历史著作中作了介绍；他指出，拉普拉斯撰写时并不知道贝叶斯的工作[@stigler1986, 第3章]。

瓦迪斯瓦夫·冯·博特基维茨于1898年发表马踢致死次数的数据，用于研究罕见事件[@bortkiewicz1898]。哈罗德·杰弗里斯于1946年提出了不变先验，适用于一个参数和多个参数的情形[@jeffreys1946]。丹尼斯·林德利于1957年描述了显著性检验与大样本后验概率之间的冲突[@lindley1957]。

## 后续去向

共轭先验只能对少数模型给出精确的后验结果。对其他模型，后验没有闭式表达式，后续分卷用马尔可夫链蒙特卡洛方法计算后验，所用收敛结果来自马尔可夫链那一卷。P7 从@sec:conj-decision的贝叶斯风险出发发展决策理论、容许性与极小极大估计量，并证明 Bernstein–von Mises 定理。P17 把先验放在无限维集合上，比如分布空间上的狄利克雷过程。机器学习用的也是同样的思想：正则化估计量是后验众数，岭回归是正态先验下的后验均值，后验预测分布则是贝叶斯预测的基础。

## 进一步阅读

Gelman 等人（2013）结合实际数据讲述了共轭模型、分层模型和模型检验[@gelman2013]。Wasserman（2004）用一章的篇幅比较了贝叶斯推断与频率学推断[@wasserman2004]。Efron 与 Hastie（2016）讨论了贝叶斯方法在现代统计学中的地位，包括经验贝叶斯[@efron2016]。

## Lean 代码

Mathlib 将先验与马尔可夫核的后验定义为 `ProbabilityTheory.posterior` 在 `Mathlib/Probability/Kernel/Posterior.lean` 中，一般空间形式为 @def:conj-posterior。事件的贝叶斯法则为 `ProbabilityTheory.cond_eq_inv_mul_cond_mul`。@def:conj-bayes-estimator 的贝叶斯风险为 `ProbabilityTheory.bayesRisk`，即在先验上的风险平均值为 `ProbabilityTheory.avgRisk`，贝叶斯估计量是谓词 `ProbabilityTheory.IsBayesEstimator`。贝塔分布与伽玛分布分别为 `ProbabilityTheory.betaPDFReal`、`ProbabilityTheory.betaMeasure`、`ProbabilityTheory.gammaPDFReal` 和 `ProbabilityTheory.gammaMeasure`。Lean 模块 `Math3/P2/Ch07BayesianInference.lean` 将证明 @thm:conj-beta-binomial、@thm:conj-normal-normal 和 @thm:conj-posterior-mean-optimal，这些内容在 Mathlib 中无对应。
