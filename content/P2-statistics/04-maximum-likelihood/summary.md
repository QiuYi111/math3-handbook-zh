---
title: 本章小结
---

- 似然是观测数据作为参数的函数时的概率或密度，对数似然是它的对数（@def:mle-likelihood）。只有似然的比值有意义，似然不是$\theta$的密度（@pit:mle-not-probability）。
- 最大似然估计量使似然函数（@def:mle-mle）达到最大值。它可能位于边界上（@ex:mle-uniform），也可能不存在（@pit:mle-may-not-exist），且与参数的任意函数可交换（@prop:mle-invariance）。在指数族中，它等于充分统计量的期望值（@prop:mle-expfam）。
- 得分是对数似然的导数，在真值处均值为 0（@def:mle-score，@prop:mle-score-mean-zero）。费舍尔信息是得分的方差，等于平均曲率（@def:mle-fisher-information，@thm:mle-information-identity），并且在独立观测间可相加（@prop:mle-information-additive）。
- 克拉梅尔-拉奥下界 $\frac{g'(\theta)^2}{nI(\theta)}$ 给出了正则模型中每个无偏估计量方差的下限（@thm:mle-cramer-rao）。达到该下界的估计量是有效估计量，这迫使模型属于指数族（@def:mle-efficient，@cor:mle-efficiency）。没有正则性条件时，该下界可能不成立（@pit:mle-cr-regularity）。
- KL散度非负，仅当分布相等时为零（@def:mle-kl，@thm:mle-gibbs）。对数似然的平均值收敛到一个在真实值处取得峰值的函数，因此最大似然估计量是一致的：在参数空间有限的情况下（@prop:mle-consistency-finite），且在对数似然为凹函数时（@thm:mle-consistency）。
- 在正则模型中，$\sqrt n(\hat\theta_n - \theta_0)$趋近于$\mathcal N(0, \frac{1}{I(\theta_0)})$（@def:mle-asymptotic-normal，@thm:mle-asymptotic-normal）。正态极限在尾部可能表现不佳（@pit:mle-asymptotic-tails）。
- 牛顿法和费舍尔打分法在没有显式公式时用于计算最大似然估计（@alg:mle-newton）；在指数族中二者一致（@prop:mle-fisher-scoring）。得分方程的解可能是局部最大值，但不是全局最大值（@ex:mle-cauchy，@pit:mle-local-maximum）。
- 标准误是$\frac{1}{\sqrt{I_n(\hat\theta)}}$或$\frac{1}{\sqrt{J_n(\hat\theta)}}$，其中$J_n$是观测信息（@def:mle-observed-information）。轮廓似然法处理干扰参数，并给出符合似然偏斜形状的区间（@def:mle-profile）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L_n(\theta)$ | 样本量为 $n$时，数据的联合密度或概率质量函数关于参数的函数 | @sec:mle-likelihood |
| $\ell_n(\theta)$ | 样本量为$n$时的对数似然，即似然的对数 | @sec:mle-likelihood |
| $S_n(\theta)$ | 样本量为$n$时的得分，即对数似然关于参数的导数 | @sec:mle-information |
| $I(\theta)$ | 一个观测值的费舍尔信息，其得分的方差 | @sec:mle-information |
| $I_n(\theta)$ | 样本量为$n$时的费舍尔信息，即单个观测值信息的$n$倍 | @sec:mle-information |
| $D(f \,\|\, g)$ | 密度或质量函数$g$相对于$f$的 KL 散度 | @sec:mle-consistency |
| $J_n(\theta)$ | 样本量为$n$时的观测信息，即对数似然二阶导数的负值 | @sec:mle-standard-errors |
| $\ell_p(\psi)$ | 一个参数的轮廓对数似然，即在其他参数上取最大对数似然值 | @sec:mle-standard-errors |
