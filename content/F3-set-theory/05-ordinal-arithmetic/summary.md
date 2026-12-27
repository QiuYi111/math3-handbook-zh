---
title: 本章小结
---

- 序数的和、积和幂由对右自变量的超限递归得到，在极限情形取上确界（@def:oar-addition，@def:oar-multiplication，@def:oar-exponentiation）。
- 作为序类型，$\alpha + \beta$是$\alpha$后接$\beta$（@prop:oar-add-type），$\alpha \cdot \beta$是$\beta$个$\alpha$连在一起（@prop:oar-mul-type），$\alpha^\beta$是有限支撑的函数$\beta \to \alpha$的集合（@prop:oar-finite-support）。
- 加法与乘法都是结合的，对右变量严格递增且连续，且在左变量上可消去。它们不具备交换性：$1 + \omega = \omega \ne \omega + 1$和$2 \cdot \omega = \omega \ne \omega \cdot 2$。乘法在左分配于加法，不在右分配（@prop:oar-add-laws、@prop:oar-mul-laws）。幂满足$\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$和$(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$（@prop:oar-exp-laws），以及$2^\omega = \omega$。
- 序数可以从左边相减，并且可以带余除：$\alpha = \beta \cdot q + r$除以$r < \beta$，仅有一种方式（@thm:oar-division）。
- 每个序数$\alpha > 0$都可以唯一地写成$\omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$，其中$\beta_1 > \dots > \beta_k$且自然数$c_i > 0$（@thm:oar-cantor-normal-form）。在每个底数$b \ge 2$下也同样成立。
- 你逐项比较正规形（@prop:oar-normal-compare，@alg:oar-compare）。在和中，左边的较小项被吸收（@lem:oar-absorb，@alg:oar-add）。乘积来自左因子的主导项（@lem:oar-normal-arith，@alg:oar-mul）。
- 最小的艾普西隆数，即满足$\omega^\varepsilon = \varepsilon$的最小$\varepsilon$，是$\varepsilon_0 = \sup \{\omega, \omega^\omega, \omega^{\omega^\omega}, \dots\}$（@def:oar-epsilon-number，@prop:oar-epsilon-zero）。小于$\varepsilon_0$的序数构成由正规形组成的有限树。
- 每条好斯泰因序列都达到$0$，因为用继承表示法读出各项的序数，它们会低于$\varepsilon_0$（@thm:oar-goodstein）。皮亚诺算术无法证明这一点。
- 在Mathlib中，`Ordinal.one_add_omega0`、`Ordinal.mul_omega0`、`Ordinal.opow_add_one`、`Ordinal.opow_limit`、`Ordinal.div_add_mod`和`Ordinal.CNF`陈述了本章的内容。Goodstein定理不在Mathlib中。
