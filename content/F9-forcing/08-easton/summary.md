---
title: 本章小结
---

- ZFC 证明了连续统函数的两个定律：$2^\kappa$不下降，且$\operatorname{cf}(2^\kappa) > \kappa$（@prop:east-laws）。
- 在满足GCH的一个模型中，若$\kappa$是正则的且$\operatorname{cf}(\lambda) > \kappa$成立，则$\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$推出$2^\kappa = \lambda$。其他值是两个法则所允许的最小值（@thm:east-one）。
- 两步顺序颠倒可能使基数消失，因为新模型的偏序集含有新的条件（@prop:east-order）。如果两个偏序集都来自基模型，则顺序无关。
- Easton引理：设$\mathbb{P}$具有$\lambda^+$-链条件，且$\mathbb{Q}$在$M$中是$\lambda^+$-闭的。那么$\mathbb{P}$在$\mathbb{Q}$之后仍有其链条件，且$\mathbb{Q}$在$\mathbb{P}$之后不添加从$\lambda$到序数的函数（@lem:east-easton）。
- Easton积对$E$定义域中的每个基数有一个坐标，其支撑在每个不可达基数之下有界（@def:east-product）。它在每个正则基数$\lambda$处可拆成两部分：一部分具有$\lambda^+$-链条件，一部分是$\lambda^+$-闭的（@lem:east-split）。
- Easton定理：在GCH模型之上，每个作为集合的Easton函数$E$都给出一个模型，其基数相同，且满足$2^\kappa = E(\kappa)$（@thm:east-easton）。该定理对可定义类也成立（@thm:east-class），但并非每个条件类都保持ZFC公理。
- 在这些模型中，对奇异基数$\kappa$，$2^\kappa$等于$2^{<\kappa}$或它的后继（@prop:east-singular），且奇异基数假设成立（@prop:east-sch-models）。
- Silver定理：余终性不可数的奇异基数绝不会是GCH首次失效的基数（@thm:east-silver）。对$\aleph_\omega$这一点可能不同，只要某些大基数是相容的。
- 在SCH下，正则基数上的值$2^\kappa$决定了所有幂$\kappa^\lambda$（@prop:east-powers）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $2^{<\kappa}$ | $2^\mu$的基数$\mu < \kappa$的上确界 | @sec:east-opening |
| $E$ | Easton函数 | @sec:east-product |
| $\mathbb{P}_E$ | 对$E$的Easton积 | @sec:east-product |
| $\mathbb{P}_E^{\le \lambda}$, $\mathbb{P}_E^{> \lambda}$ | $\mathbb{P}_E$在$\lambda$处的下部和上部 | @sec:east-product |
| $G^{\le \lambda}$ | 通用滤子$G$在$\mathbb{P}_E^{\le \lambda}$中的部分 | @sec:east-theorem |
