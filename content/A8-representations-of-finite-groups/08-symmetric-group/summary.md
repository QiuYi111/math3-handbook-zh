---
title: 本章小结
---

- $S_n$的共轭类与$n$的分拆一一对应，所以$S_n$有$p(n)$个不可约特征标。循环型为$\lambda$的置换，其中心化子的阶为$z_\lambda = \prod_k k^{m_k} m_k!$（@prop:symr-class-count，@prop:symr-centralizer-order）。
- 杨氏置换模$M^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1$作用于托布利德，其特征$\xi^\lambda$数的是把循环放入各行的方法数（@def:symr-young-subgroup，@def:symr-tabloid，@def:symr-permutation-module）。
- $\lambda' \trianglerighteq \mu'$当且仅当$\mu \trianglerighteq \lambda$。若$\lambda$的一个填充的各行与$\mu$的一个填充的各列至多交于一个数，则$\mu \trianglerighteq \lambda$（@prop:symr-dominance-transpose，@lem:symr-row-column）。
- 双陪集$S_\nu \backslash S_n / S_\lambda$与行和为$\lambda$、列和为$\nu$的矩阵一一对应（@lem:symr-double-cosets）。
- $\xi^\lambda$和$\varepsilon\xi^{\lambda'}$恰好共有一个不可约特征标$\chi^\lambda$，而它们就是$S_n$的全部不可约特征标。$\chi^{\lambda'} = \varepsilon\chi^\lambda$（@thm:symr-unique-common，@thm:symr-irreducibles，@prop:symr-conjugate）。
- $\xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu$，所以按字典序从大到小做格拉姆–施密特正交化，就得到上表，且$S_n$的所有特征标值都是整数（@prop:symr-triangular，@prop:symr-gram，@cor:symr-rational）。
- 在$A_n$上，当$\lambda \ne \lambda'$时$\chi^\lambda$仍不可约；当$\lambda = \lambda'$时它分裂成两个特征标（@prop:symr-alternating-split）。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $\lambda'$ | 共轭分拆，其各部分为$\lambda$的图的列长 | @sec:symr-opening |
| $z_\lambda$ | 循环型为$\lambda$的置换的中心化子的阶 | @sec:symr-opening |
| $S_\lambda$ | 保持$\lambda$的每个块不变的置换所成的杨氏子群 | @sec:symr-young-modules |
| $\{t\}$ | 由填法$t$得到的托布利德 | @sec:symr-young-modules |
| $M^\lambda$ | 形状为$\lambda$的托布利德上的杨氏置换模 | @sec:symr-young-modules |
| $\xi^\lambda$ | $M^\lambda$的特征标，即固定托布利德的个数 | @sec:symr-young-modules |
| $\mu \trianglerighteq \lambda$ | $\mu$支配$\lambda$ | @sec:symr-dominance |
| $\mu \triangleright \lambda$ | 分拆的严格支配关系：$\mu$支配$\lambda$，且$\mu$与$\lambda$不相等 | @sec:symr-dominance |
| $\chi^\lambda$ | 分拆$\lambda$对应的$S_n$的不可约特征标 | @sec:symr-characters |
| $f^\lambda$ | 杨氏格中从空图到$\lambda$的路径数 | @sec:symr-lattice |
