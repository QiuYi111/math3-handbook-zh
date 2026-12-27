---
title: 本章小结
---

- 有符号测度是取实数值的可数可加集函数，例如$\mu_1 - \mu_2$或$f \cdot \mu$，用于可积的$f$（@def:radn-signed）。一个集合若是正的，则其所有可测子集都有$\nu \ge 0$（@def:radn-positive-set）。
- 每一个有限有符号测度都将空间分为一个正集$P$和一个负集$N$，且在零测集意义下唯一（@thm:radn-hahn，@alg:radn-hahn）。
- 每一个有限有符号测度都以恰好一种方式满足$\nu = \nu^+ - \nu^-$$\nu^+ \perp \nu^-$$|\nu| = \nu^+ + \nu^-$（@thm:radn-jordan，@def:radn-total-variation）。当$\nu = f \cdot \mu$时，其两个部分分别是$f^+ \cdot \mu$和$f^- \cdot \mu$（@prop:radn-density-parts）。在$\mathbb{R}$上，它是有界变差函数的若尔当分解（@prop:radn-distribution-jordan）。
- 当$\mu$的零测集都是$\nu$的零测集时，$\nu \ll \mu$成立（@def:radn-absolutely-continuous）。当$\nu$有限时，这等价于一个 ε-δ 条件（@thm:radn-epsilon-delta）。
- 若$\mu$和$\nu$是σ-有限的且$\nu \ll \mu$，则$\nu = g \cdot \mu$成立，且$g = \frac{d\nu}{d\mu}$在几乎处处意义下唯一（@thm:radn-radon-nikodym，@def:radn-derivative）。冯·诺依曼的证明使用了$L^2(\mu + \nu)$上的里斯表示。导数满足链式法则（@prop:radn-chain-rule）。
- 若$\mu$和$\nu$是σ-有限的，则$\nu = \nu_a + \nu_s$的表示方式恰好只有一种，且$\nu_a \ll \mu$，$\nu_s \perp \mu$（@thm:radn-lebesgue-decomposition）。在$\mathbb{R}$上，一个有界集上有限的测度可以写成$\nu_{ac} + \nu_{sc} + \nu_d$，即绝对连续部分、奇异连续部分和原子部分之和（@prop:radn-line-decomposition）。
- 若$\mu$在$\mathcal{G}$上是σ-有限的，则$\mathbb{E}[f \mid \mathcal{G}]$是一个$\mathcal{G}$-可测函数，它在$\mathcal{G}$的每个集合上的积分都与$f$相同（@def:radn-conditional）。它作为 Radon-Nikodym 导数存在，并满足塔法则（@thm:radn-conditional-exists，@prop:radn-tower）。
- 一个随机变量的密度是导数$\frac{d\mu_X}{dm}$，而$\mathbb{E}[Y \mid X]$来自$B \mapsto \mathbb{E}[Y \mathbf{1}_{\{X \in B\}}]$关于$\mu_X$的导数（@sec:radn-link-p1）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f \cdot \mu$ | 有符号测度 $A \mapsto \int_A f \, d\mu$ | @sec:radn-signed |
| $\nu^+$ | 一个有符号测度的正部 $\nu$ | @sec:radn-jordan |
| $\nu^-$ | 有符号测度的负部 $\nu$ | @sec:radn-jordan |
| $\lvert \nu \rvert$ | 有符号测度$\nu^+ + \nu^-$的总变差测度 | @sec:radn-jordan |
| $\mu \perp \nu$ | 测度彼此奇异 | @sec:radn-jordan |
| $\nu \ll \mu$ | 测度 $\nu$ 相对于 $\mu$ 是绝对连续的 | @sec:radn-absolute |
| $\frac{d\nu}{d\mu}$ | $\nu$ 相对于 $\mu$ 的 Radon-Nikodym 导数 | @sec:radn-theorem |
| $\nu_a$ | $\nu$在勒贝格分解中的绝对连续部分 | @sec:radn-lebesgue-decomposition |
| $\nu_s$ | $\nu$在勒贝格分解中的奇异部分 | @sec:radn-lebesgue-decomposition |
| $\nu_{ac}$ | 测度在$\mathbb{R}$上的绝对连续部分 | @sec:radn-lebesgue-decomposition |
| $\nu_{sc}$ | 测度在$\mathbb{R}$上的奇异连续部分 | @sec:radn-lebesgue-decomposition |
| $\nu_d$ | 测度在$\mathbb{R}$上的原子部分 | @sec:radn-lebesgue-decomposition |
| $\mathbb{E}[f \mid \mathcal{G}]$ | $f$关于σ-代数的条件期望 | @sec:radn-conditional |
