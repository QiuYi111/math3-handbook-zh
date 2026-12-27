---
title: 本章小结
---

- 一个序数$\alpha$的子集称为共终的，当且仅当$\alpha$中没有元素位于该子集的所有元素之上（@def:cof-cofinal）。共终性$\operatorname{cf} \alpha$是共终子集的最小序型（@def:cof-cofinality）。它是一个基数，且$\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$（@prop:cof-cof-cof）。
- 在$\varepsilon_0$以下，共终性为$0$、$1$或$\omega$，而@alg:cof-ordinal用正规形中的共终序列来计算它。
- 无穷基数是正则的，如果它等于自己的共终性；否则是奇异的（@def:cof-regular，@def:cof-singular）。在选择公理下，每个后继基数都是正则的（@thm:cof-successor-regular）。对于极限基数$\alpha$，有$\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$，所以$\aleph_\omega$是奇异的（@prop:cof-aleph-omega）。
- 柯尼希定理：若对每个$i$都有$\kappa_i < \lambda_i$，则$\sum_i \kappa_i < \prod_i \lambda_i$（@thm:cof-konig）。证明是对角线论证，而@alg:cof-konig-finite计算有限族的对角点。康托尔定理是它的一个特例（@prop:cof-cantor-special）。
- 对每个无限基数 $\kappa$，$\kappa < \kappa^{\operatorname{cf} \kappa}$（@thm:cof-power-cof），且 $\operatorname{cf} 2^\kappa > \kappa$（@cor:cof-cof-power）。所以 $2^{\aleph_0} \ne \aleph_\omega$（@cor:cof-continuum-not-aleph-omega）。
- $\mathsf{CH}$说$2^{\aleph_0} = \aleph_1$，而$\mathsf{GCH}$说$2^\kappa = \kappa^+$，对每一个无限$\kappa$（@def:cof-ch，@def:cof-gch）皆成立。若ZFC一致，则ZFC既不能证明也不能反驳$\mathsf{CH}$。根据东斯顿定理，对于正则$\kappa$，$2^\kappa$可以是任意满足$\operatorname{cf} 2^\kappa > \kappa$（@rem:cof-easton）的非递减函数。
- 强极限基数大于每个更小的$\lambda$的$2^\lambda$（@def:cof-strong-limit）。在$\mathsf{GCH}$下，$\kappa^\lambda$是$\kappa$、$\kappa^+$还是$\lambda^+$，取决于$\operatorname{cf} \kappa$（@prop:cof-gch-powers）。豪斯多夫公式$\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$在 ZFC 中成立（@thm:cof-hausdorff）。
- 在 Mathlib 中，`Ordinal.cof`、`Cardinal.IsRegular`、`isRegular_succ`、`sum_lt_prod`和`lt_power_cof_ord`叙述了本章的结果，而$2^{\aleph_0} \ne \aleph_\omega$仅占用五行。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{cf} \alpha$ | $\alpha$的共尾数 | @sec:cof-cofinality |
| $\mathsf{CH}$ | 连续统假设 | @sec:cof-continuum |
| $\mathsf{GCH}$ | 广义连续统假设 | @sec:cof-continuum |
