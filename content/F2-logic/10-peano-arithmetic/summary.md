---
title: 本章小结
---

- 皮亚诺系统的归纳公理涉及所有子集。一阶逻辑只能对公式所定义的集合表述归纳，每个公式一个公理（@def:pa-induction-schema）。
- 罗宾逊算术$\mathsf{Q}$有八条公理，涉及$0$、$S$、$+$、$\cdot$和$<$（@def:pa-robinson）。它用数码（@prop:pa-numerals）进行计算，但不能证明诸如$x + y = y + x$（@prop:pa-q-not-commutative）这样的普遍定律。
- 皮亚诺算术$\mathsf{PA}$是$\mathsf{Q}$加上归纳公理模式（@def:pa-peano-arithmetic）。它证明了算术与序的定律、最小数原理以及带余除法（@prop:pa-add-commutative、@prop:pa-order、@prop:pa-least-number、@prop:pa-division）。
- $\mathsf{Q}$判定每一个有界句子（@prop:pa-delta-zero-absolute），并证明每一个真的$\Sigma_1$句子。有界搜索可以算出有界公式的真值（@alg:pa-delta-zero）。
- 每组在$\mathfrak{N}$中成立的句子，都有一个可数的非标准模型（@thm:pa-nonstandard-exists）。它的标准部分是一个初始段（@prop:pa-standard-initial），序型是$\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$（@thm:pa-order-type）。
- 超溢：在每一个标准元素处都为真的公式，在某个非标准元素处也为真（@thm:pa-overspill）。所以标准部分不可定义（@prop:pa-standard-not-definable），并且存在一个非标准元素，它能被每个标准数整除（@prop:pa-divisible-element）。
- 普里斯伯格算术，即不含乘法的加法理论，是完备且可判定的（@thm:pa-presburger-complete）。乘法不能由加法定义出来（@prop:pa-mul-not-definable）。
- 古德斯坦定理和帕里斯-哈林顿定理在$\mathfrak{N}$中为真，但在$\mathsf{PA}$中不可证（@thm:pa-goodstein）。$\mathsf{PA}$的非标准模型都没有可计算的运算（@thm:pa-tennenbaum）。
