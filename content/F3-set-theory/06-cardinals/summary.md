---
title: 本章小结
---

- 初始序数是不与更小序数等势的序数，而基数就是初始序数（@def:crd-initial-ordinal，@def:crd-cardinal）。对于带良序的集合$A$，$|A|$是与$A$等势的最小序数，并且：$|A| \le |B|$当且仅当$A \preceq B$（@prop:crd-compare）。
- 哈托格定理指出，对每个集合$A$，存在最小的序数$h(A)$，它不能被单射映入$A$，且无需使用选择公理（@thm:crd-hartogs）。后继基数为$\kappa^+ = h(\kappa)$。
- 阿列夫有 $\omega_0 = \omega$、$\omega_{\alpha + 1} = \omega_\alpha^+$ 和 $\omega_\lambda = \sup_{\alpha < \lambda} \omega_\alpha$（@def:crd-aleph）。它们按顺序列出每一个无限基数（@prop:crd-alephs）。序数 $\omega_1$ 是可数序数的集合。
- 基数的和与积分别是不相交并集和乘积的大小（@def:crd-sum，@def:crd-product）。它们具有交换性与结合性，且乘法对加法满足分配律（@prop:crd-laws）。康托尔配对函数表明（$\aleph_0 \cdot \aleph_0 = \aleph_0$）（@alg:crd-cantor-pairing）。
- 典范序逐层列出序数对（@def:crd-canonical-order，@prop:crd-canonical-order，@alg:crd-canonical-order）。在$\omega_\alpha \times \omega_\alpha$上，它的序型是$\omega_\alpha$，所以对每个无限基数$\kappa$，都有$\kappa \cdot \kappa = \kappa$（@thm:crd-hessenberg）。因此，当其中一个为无限基数且两者都非零时，$\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$（@prop:crd-max）。
- 幂$\kappa^\lambda$是从$\lambda$到$\kappa$的函数集合的大小（@def:crd-power）。它满足$\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$和$(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$（@prop:crd-power-laws）。$|\mathcal{P}(A)| = 2^{|A|}$，并且$\kappa < 2^\kappa$。
- $|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0} = \mathfrak{c}$，以及 $|\mathbb{R}^n| = \mathfrak{c}$（@prop:crd-continuum）。
- 至多$|I|$个大小不超过$\kappa$的集合的并集，大小至多为$|I| \cdot \kappa$。证明中为每个集合选取一个枚举（@thm:crd-union-bound）。基数$\aleph_\omega$是可数多个更小集合的并集。
- beth 数是 $\beth_0 = \aleph_0$，$\beth_{\alpha + 1} = 2^{\beth_\alpha}$，以及极限情况下的上确界（@def:crd-beth）。$|C(\mathbb{R})| = \beth_1$，和 $|\mathbb{R}^{\mathbb{R}}| = |\mathcal{P}(\mathbb{R})| = \beth_2$（@prop:crd-continuous-functions）。
- 在Mathlib中，`Cardinal.mk`、`Cardinal.mul_eq_self`、`Cardinal.add_eq_max`、`Cardinal.cantor`、`Cardinal.aleph`、`Cardinal.beth`、`Cardinal.power_def`和`Cardinal.mk_real`陈述了本章的内容。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\lvert A \rvert$ | 集合$A$的基数，即与$A$等势的最小序数 | @sec:crd-cardinals |
| $\omega_\alpha$ | 索引为$\alpha$的初始序数，即作为序数的第$\alpha$个无穷基数 | @sec:crd-hartogs |
| $\aleph_\alpha$ | 阿列夫$\alpha$，索引为$\alpha$的无穷基数 | @sec:crd-hartogs |
| $h(A)$ | $A$的哈托格斯数，即不能单射到$A$的最小序数 | @sec:crd-hartogs |
| $\kappa^{+}$ | $\kappa$的后继基数，大于$\kappa$的最小基数 | @sec:crd-hartogs |
| $\mathfrak{c}$ | 连续统的基数，即阿列夫零的 2 次幂 | @sec:crd-exponentiation |
| $\beth_\alpha$ | beth 数$\alpha$，索引为$\alpha$的 beth 数 | @sec:crd-beth |
