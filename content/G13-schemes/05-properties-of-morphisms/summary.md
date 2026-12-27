---
title: 本章小结
---

- 本章的性质是针对目标空间的局部性质，因此只需一个仿射覆盖即可检验它们（@lem:mph-communication，@thm:mph-affine-local）。这些性质在复合下保持不变，除准有限性外，其余性质在此处被证明在基变换下也保持不变。
- 有限型意味着在仿射部分上由有限多个生成元给出，且是准紧致的（@def:mph-finite-type）。在诺特方案上，这等价于有限呈现。
- 一个可构造集在有限型态射下的像仍是可构造的（@thm:mph-chevalley）。如果一般纤维非空，则像包含一个非空开集（@cor:mph-generic-image）。
- 有限意味着作为模是有限生成的。一个有限态射是闭合的，其纤维是有限的（@prop:mph-finite-closed）。有限性与有限型一起蕴含整性。
- 在一个有限型方案上，若其定义在域上或在$\mathbb{Z}$一个点上，则其闭点当且仅当其剩余域是该域的有限扩张，或是一个有限域。闭点在每一个闭集内是稠密的（@prop:mph-closed-points）。
- 在域上，$\dim X$是函数域的超越次数，且$\dim Z + \operatorname{codim}(Z, X) = \dim X$适用于不可约的$X$（@prop:mph-dimension）。
- 通过$x$的纤维维数只能在源空间的闭集上跃升（@thm:mph-fibre-dimension）。
- 满射、有限且同构从一般纤维推广到基的某个开集（@prop:mph-spreading）。
- 每一个积分方案都有一个正规化。对于有限型场上的方案以及数域的整环（@thm:mph-normalization），其正规化是有限的。
- 一个分离的有限型态到诺特方案是开嵌入后接一个有限态（@thm:mph-zariski，此处未证明）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $f^{-1}(V) \to V$ | $f$在目标的开集$V$上的限制 | @sec:mph-permanence |
| $N_d$ | 有限域上次数为$d$的闭点个数 | @sec:mph-closed-points |
| $\dim X$ | 方案的维数 | @sec:mph-dimension |
| $\operatorname{codim}(Z, X)$ | 不可约闭子集的余维数 | @sec:mph-dimension |
| $\dim_x X$ | 包含$x$的构件的最大维数 | @sec:mph-dimension |
| $X_\eta$ | 方案$X$在具有通用点$\eta$的积分方案上的通用纤维 | @sec:mph-spreading |
| $f_\eta$ | $f$在一般纤维上诱导出的态射 | @sec:mph-spreading |
| $X_V$ | 开集$V$的基中的原像在$X$ | @sec:mph-spreading |
| $f_V$ | $f$在底空间一个开集$V$的原像上的限制 | @sec:mph-spreading |
