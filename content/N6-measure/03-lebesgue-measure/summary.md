---
title: 本章小结
---

- 勒贝格外测度 $m^*(E)$ 是 $E$ 的所有可数开区间覆盖的总长度的下确界（@def:omeas-lebesgue-outer）。它可数次可加（@prop:omeas-outer-properties），在可数集上为 $0$（@prop:omeas-countable-null），并给区间以它的长度（@thm:omeas-interval），但不可加。
- 外测度（@def:omeas-outer-measure）所保持的集合，是那些使每个测试集都被可加地分割的集合，@eq:omeas-caratheodory。它们构成一个 $\sigma$-代数，外测度在其上是测度，且零测集通过测试（@thm:omeas-caratheodory，@prop:omeas-null-measurable）。
- 勒贝格测度 $m$ 是其可测集构成的 $\sigma$-代数 $\mathcal{L}$ 上的 $m^*$（@def:omeas-lebesgue-measure）。$\mathcal{L}$ 包含博雷尔集（@prop:omeas-borel-measurable），在平移和伸缩下不变（@prop:omeas-translate-line），并包含康托尔集的所有子集，而康托尔集的测度为 $0$（@prop:omeas-cantor）。
- 每一个可测集都夹在两个几乎相同测度的闭集与开集之间，并且几乎处处是贝劳集（@thm:omeas-regularity，@cor:omeas-borel-modulo-null）。
- 预测度可延拓为测度，且在 $\sigma$-有限时延拓唯一（@thm:omeas-extension）。所以 $m$ 是博雷尔集上唯一使区间具有其长度的测度（@cor:omeas-length-unique）。
- 对每个递增的右连续函数 $F$，恰有一个博雷尔测度 $\mu_F$ 满足 $\mu_F((a, b]) = F(b) - F(a)$（@thm:omeas-stieltjes）。$F$ 的跳跃给出原子，而康托尔函数给出的测度没有原子，却集中在零测集上（@prop:omeas-cantor-measure）。
- 在 $\mathbb{R}^n$ 中，用盒子覆盖可得到勒贝格测度 $m_n$，对每个盒子有 $m_n(B) = \operatorname{vol}(B)$（@prop:omeas-box）。它与若尔当容度一致（@prop:omeas-jordan），在伸缩下乘以 $|r|^n$（@prop:omeas-dilation），并且是唯一满足 $m_n([0, 1]^n) = 1$ 的平移不变博雷尔测度（@thm:omeas-translation-unique）。
- $[0, 1]$ 上的均匀概率存在且唯一，每个分布函数恰对应 $\mathbb{R}$ 上的一个概率（@cor:omeas-cdf-exists），分位数函数把 $(0, 1)$ 上的勒贝格测度映成这个概率（@prop:omeas-quantile）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $m^*(E)$ | 实数集$E$的勒贝格外测度 | @sec:omeas-outer |
| $\mu^*(E)$ | 集合 $E$ 的外测度 | @sec:omeas-caratheodory |
| $\mathcal{M}_{\mu^*}$ | $\mu^*$ 的卡拉泰奥多里可测集构成的 $\sigma$-代数 | @sec:omeas-caratheodory |
| $\mathcal{L}$ | 直线上勒贝格可测集构成的 $\sigma$-代数 | @sec:omeas-lebesgue |
| $\mu_F$ | 递增的右连续函数 $F$ 对应的勒贝格-斯蒂尔杰斯测度 | @sec:omeas-stieltjes |
| $m_n(E)$ | $\mathbb{R}^n$ 中集合 $E$ 的勒贝格测度 | @sec:omeas-rn |
