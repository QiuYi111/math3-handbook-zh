---
title: 本章小结
---

- 欧几里得公设在有理平面上成立，其中他的第一命题中的两个圆不相交（@ex:hax-rational-plane）。普莱费尔公设指出：过直线外一点，至多存在一条平行线（@def:hax-playfair）。
- 关联几何包含点与直线，并满足公理 I1 至 I3（@def:hax-incidence-geometry），模型是指满足这些公理的结构（@def:hax-model）。芬诺平面没有平行线（@prop:hax-fano-no-parallels），因此普莱费尔公设不能从 I1 至 I3 推出（@prop:hax-parallels-independent）。
- 顺序公理 B1 至 B4 以及帕施公理（@def:hax-betweenness，@def:hax-pasch）给出平面分离性：每条直线将平面分成两个半平面（@thm:hax-plane-separation）。从角的顶点出发、指向角内部的一条射线，会与对边相交（@thm:hax-crossbar）。
- 全等公理 C1 至 C6 以 SAS（@def:hax-congruence）结束，希尔伯特平面满足关联公理、顺序公理和全等公理（@def:hax-hilbert-plane）。在希尔伯特平面中，等腰三角形的底角相等，ASA 和 SSS 成立，并且外角大于每一个不相邻的内角（@thm:hax-isosceles、@thm:hax-asa、@thm:hax-sss、@thm:hax-exterior-angle）。
- 根据阿基米德公理（@def:hax-archimedes），每个三角形的内角和至多为$180$（@thm:hax-saccheri-legendre）。普莱费尔公理成立，当且仅当内角和为$180$，当且仅当存在矩形，当且仅当存在两个相似但不全等的三角形（@thm:hax-parallel-equivalents）。
- 笛卡尔平面是满足普莱费尔公理的希尔伯特平面（@thm:hax-cartesian-model），再加上阿基米德公理和完备性公理，它就成为唯一的模型（@thm:hax-categorical）。有理平面不是希尔伯特平面（@ex:hax-rational-not-hilbert），出租车平面表明 SAS 是独立的（@prop:hax-taxicab-sas）。
- 有$q$个元素的有限域上的平面是一个有限仿射平面，共有$q^2$个点（@prop:hax-plane-over-field）。每个有限仿射平面都有某个阶$n$，每条直线上有$n$个点，总共有$n^2$个点（@prop:hax-finite-affine-counts）。@alg:hax-check-axioms用来检验有限结构的公理。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\ell \parallel m$ | 直线 $\ell$ 和 $m$ 平行 | @sec:hax-incidence |
| $\angle BAC$ | 顶点为$A$，射线为$AB$和$AC$的角 | @sec:hax-betweenness |
| $AB \cong CD$ | 两条线段、两个角或两个三角形全等 | @sec:hax-congruence |
| $d_T(P, Q)$ | 点$P$与点$Q$的出租车距离 | @sec:hax-cartesian |
