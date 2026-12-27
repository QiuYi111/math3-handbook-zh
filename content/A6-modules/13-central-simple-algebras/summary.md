---
title: 本章小结
---

- 四元数代数$(a, b)_k$的基是$1, i, j, ij$，满足$i^2 = a$、$j^2 = b$和$ji = -ij$（@def:csa-quaternion-algebra）。范数具有乘性，且$x$是单位当且仅当$N(x) \neq 0$（@prop:csa-quaternion-norm）。该代数是除环或$M_2(k)$（@prop:csa-quaternion-simple）。
- 中心单代数是$M_n(D)$的形式，其中$D$是中心除法代数；它的维数是平方数（@def:csa-central-simple，@prop:csa-dimension-square）。中心单代数的张量积仍是中心单代数（@thm:csa-tensor）。
- 中心单代数的每个自同构都是内自同构（@thm:csa-skolem-noether），且$\operatorname{Aut}_{\mathbb{R}} \mathbb{H} \cong \mathrm{SO}(3)$（@prop:csa-rotations）。
- 对于中心单代数$A$的简单子代数$B$，有$\dim B \cdot \dim C_A(B) = \dim A$和$C_A(C_A(B)) = B$（@thm:csa-double-centralizer）。中心除法代数的极大子域会把它分裂（@prop:csa-maximal-subfield，@prop:csa-subfield-splits）。
- Brauer 类在$\otimes$运算下构成群$\operatorname{Br}(k)$（@thm:csa-brauer-group）。由 Frobenius 定理，$\operatorname{Br}(\mathbb{R}) \cong \mathbb{Z}/2$（@thm:csa-frobenius）；并且由于有限除环是域，$\operatorname{Br}(\mathbb{F}_q) = 0$（@thm:csa-little-wedderburn）。
