---
title: 本章小结
---

- 双陪集$HgK$划分$G$，且$|HgK| = |H|\,|K|/|H \cap gKg^{-1}|$（@def:mck-double-coset，@prop:mck-double-coset-size）。
- Mackey公式：对$K \backslash G / H$求和，有$\operatorname{Res}_K\operatorname{Ind}_H\psi = \sum_{s}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi$，其中$K_s = K \cap sHs^{-1}$（@thm:mck-formula，@cor:mck-intertwining）。
- $\operatorname{Ind}\psi$不可约，当且仅当$\psi$不可约，且对每个$s \notin H$，${}^s\psi$与$\psi$在$H_s$上不交。若$H$正规，则${}^s\psi \ne \psi$（@thm:mck-criterion，@prop:mck-normal-criterion）。
- Clifford：有$\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$，其中$t = [G : I_G(\theta)]$；从$I_G(\theta)$诱导是在$\theta$上的不可约特征之间的双射（@thm:mck-clifford，@prop:mck-clifford-correspondence，@cor:mck-index-two）。
- 对$A \rtimes H$，若$A$为阿贝尔群，则不可约特征来自$\hat A$上的轨道及相应的小群（@thm:mck-little-group，@prop:mck-affine-group）。
- 含$q$个元素的域上的$\mathrm{GL}_2$，对每个次数$1$、$q$各有$q - 1$个特征，次数为$q + 1$的有$(q - 1)(q - 2)/2$个，次数为$q - 1$的尖点特征有$q(q - 1)/2$个（@thm:mck-principal-series，@thm:mck-gl2-degrees）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H \backslash G / K$ | HgK 的双陪集集合 | @sec:mck-opening |
| ${}^s\psi$ | $\psi$关于$s$的共轭，是$sHs^{-1}$上的一个类函数 | @sec:mck-formula |
| $K_s$ | $K$与$sHs^{-1}$的交集 | @sec:mck-formula |
| $I_G(\theta)$ | 正规子群上特征$\theta$的惯性群 | @sec:mck-clifford |
| $\operatorname{Irr}(G \mid \theta)$ | $G$在$\theta$上的不可约特征标 | @sec:mck-clifford |
| $\operatorname{Aff}(F)$ | 有限域上映射$x \mapsto ax + b$构成的仿射群 | @sec:mck-little-group |
| $\mathrm{St}$ | GL2 在有限域上的斯坦因伯格特征 | @sec:mck-gl2 |
| $W(\alpha, \beta)$ | 由$B$诱导出的主系特征 | @sec:mck-gl2 |
