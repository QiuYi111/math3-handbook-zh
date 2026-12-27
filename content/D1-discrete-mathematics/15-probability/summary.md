---
title: 本章小结
---

- 有限概率空间是一个有限集合$\Omega$，上面的权重$p(\omega) \ge 0$之和为1（@def:finite-probability-space）。事件是子集$A$，而$\mathbb{P}(A)$是其权重之和（@def:event）。在均匀概率空间$\mathbb{P}(A) = \lvert A \rvert / \lvert \Omega \rvert$上。
- 补集、并集以及并集界的法则由有限和的可加性推出（@prop:dp-rules）。
- 条件概率为$\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$（@def:conditional-probability-finite）。全概率公式（@thm:total-probability-finite）和贝叶斯公式（@thm:bayes-finite）由此推出。
- 当各事件交集的概率等于它们概率的乘积时，这些事件相互独立（@def:independent-events）。乘积空间中不同坐标上的事件相互独立（@prop:dp-product-independent）。
- 随机变量是定义在$\Omega$上的函数（@def:random-variable-finite），其期望是其取值的加权和（@def:expectation-finite）。所有随机变量的期望都具有线性性（@thm:linearity-expectation-finite），事件的示性函数的均值为$\mathbb{P}(A)$（@def:indicator-variable）。
- 方差是到均值的距离平方的平均值（@def:variance-finite）。独立随机变量的方差可加（@prop:dp-variance-rules）。切比雪夫不等式用$\operatorname{Var}(X)/t^2$界定$\mathbb{P}(\lvert X - \mu \rvert \ge t)$（@thm:chebyshev-finite）。
- $n$次独立试验中成功的次数服从二项分布，其均值为$nq$，方差为$nq(1 - q)$（@prop:dp-binomial）。等待一次成功所需的平均时间为$1/q$。
- 当生日有$N$种等可能取值时，大约在$\sqrt{N}$人之后，出现相同生日就变得可能；当$N = 365$时，约为23人（@prop:birthday）。优惠券收集问题平均需要$n H_n$次抽取（@prop:coupon-collector）。
- 概率方法：随机变量以至少等于其均值的值取值，而均值小于 1 的计数有时为 0（@prop:dp-first-moment）。因此每个图都有一个包含其一半边的割（@prop:large-cut），并且存在某个有$2^{k/2}$个顶点的图，它既不含团，也不含大小为$k$的独立集（@prop:dp-random-graph）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Omega$ | 样本空间，所有可能结果的集合 | @sec:finite-spaces |
| $\mathbb{P}(A)$ | 事件$A$的概率，为其结果的权重之和；带横线时，$\mathbb{P}(A \mid B)$是$A$在$B$条件下的条件概率 | @sec:finite-spaces |
| $\chi_{A}$ | 子集的示性函数，子集上取值为1，其余地方取值为0 | @sec:expectation-finite |
| $\mathbb{E}[X]$ | 随机变量 $X$ 的期望值 | @sec:expectation-finite |
| $\operatorname{Var}(X)$ | 随机变量 $X$ 的方差 | @sec:variance-chebyshev |
| $H_{n}$ | 第$n$个调和数 $1 + 1/2 + \dots + 1/n$ | @sec:birthdays-coupons |
