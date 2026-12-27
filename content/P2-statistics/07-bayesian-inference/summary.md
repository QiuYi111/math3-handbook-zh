---
title: 本章小结
---

- 先验$\pi(\theta)$与模型$f(x \mid \theta)$给出联合分布。后验是给定数据时$\theta$的条件分布：$\pi(\theta \mid x) \propto \pi(\theta)L(\theta)$（@def:conj-prior，@def:conj-posterior）。先验概率为0的值仍然为0（@pit:conj-zero-prior）。
- 贝塔先验与二项数据给出贝塔后验：$\operatorname{Beta}(a + k, b + n - k)$。后验均值是先验均值与$\frac kn$的加权平均，且数据的权重趋于1（@thm:conj-beta-binomial，@prop:conj-posterior-mean-weights）。
- 一次更新一个观测值，得到的后验分布与一次性更新所有数据相同（@prop:conj-sequential）。在均匀先验条件下，下一次试验成功的概率为 $\frac{k+1}{n+2}$（@prop:conj-rule-of-succession）。
- 伽马先验对泊松分布和指数分布的数据是共轭的，正态先验对方差已知的正态数据是共轭的，此时精度相加。每一个指数族都有一个共轭族（@prop:conj-gamma-poisson，@thm:conj-normal-normal，@thm:conj-expfam-conjugate）。
- 可信区间以指定的后验概率包含$\theta$。HPD区间是最短的，@alg:conj-hpd由分位数求出它。可信区间不是置信区间（@def:conj-credible，@def:conj-hpd，@pit:conj-credible-confidence）。
- 后验均值使平方损失下的贝叶斯风险最小，后验中位数使绝对损失下的贝叶斯风险最小。贝叶斯估计量是有偏的，它们用偏差换取方差的减小（@thm:conj-posterior-mean-optimal，@prop:conj-posterior-median）。
- 预测分布是在后验分布上对模型取平均得到的。它比代入估计值的分布更宽；对于二项数据，它是贝塔-二项分布（@def:conj-predictive，@prop:conj-beta-binomial-predictive）。
- 非正常先验可能给出正常的后验，但必须加以检验。杰弗里斯先验$\sqrt{I(\theta)}$不依赖于参数的选择（@def:conj-improper，@pit:conj-improper-posterior，@prop:conj-jeffreys-invariant）。
- 当正态数据的两个参数都未知时，正态-伽马先验是共轭的，且$\mu$的边际后验分布是$t$分布。先验$\frac{1}{\sigma^2}$再现了$t$区间（@thm:conj-normal-gamma，@cor:conj-flat-t）。
- 后验分布在真值处集中，并趋于正态。贝叶斯因子用于比较模型，在大样本下它们可能与p值不一致（@prop:conj-concentration，@def:conj-bayes-factor，@ex:conj-lindley）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\pi(\theta)$ | 参数的先验密度；$\pi(\theta \mid x)$是后验密度 | @sec:conj-posterior |
| $m(x)$ | 数据的边际密度，似然的先验均值 | @sec:conj-posterior |
| $\operatorname{NG}(\mu_0, \kappa_0, a_0, b_0)$ | 正态均值与精度的正态-伽马分布 | @sec:conj-normal-gamma |
| $L(\theta, a)$ | 当真值为$\theta$时估计量$a$的损失 | @sec:conj-decision |
| $r(\pi, \delta)$ | 在先验$\pi$下估计量$\delta$的贝叶斯风险 | @sec:conj-decision |
| $\operatorname{BetaBin}(m, a, b)$ | 进行$m$次试验、参数为$a$和$b$的贝塔-二项分布 | @sec:conj-predictive |
| $\pi_J$ | 杰弗里斯先验，与费舍尔信息的平方根成正比 | @sec:conj-priors |
| $B_{01}$ | 模型 $M_0$ 对模型 $M_1$ 的贝叶斯因子 | @sec:conj-large-samples |
