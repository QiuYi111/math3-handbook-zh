---
title: 本章小结
---

- 一个端是乘积的等化子（@prop:cody-existence）。hom 函子把第一位置上的余端变成端（@prop:cody-hom），两个端或两个余端可以互换（@thm:cody-fubini）。
- 余端下的 hom 函子可以消去：$\int^x \mathcal{C}(x, a) \times F(x) \cong F(a)$（@thm:cody-co-yoneda）。用这一规则，左 Kan 扩张是一个余端（@prop:cody-kan）。
- 预层与函子的张量积满足$w f \otimes x = w \otimes f x$（@def:cody-tensor）。它左伴随于 hom 函子（@prop:cody-tensor-hom）。$\operatorname{Hom}_K(V, V)$的余端是$K$，以迹作为泛映射（@prop:cody-trace）。
- Profunctor 通过中间范畴上的余端复合（@def:cody-profunctor，@prop:cody-composition）。函子给出一对伴随的 profunctor（@prop:cody-representable）。
- Karoubi 包络为每个幂等元添加一个像，并在此性质下是泛的（@thm:cody-karoubi）。一个小范畴的所有幂等元都可分裂，当且仅当每个（作为从$\mathsf{1}$出发的 profunctor 具有右伴随的）预层都可表示（@prop:cody-cauchy）。
- Day 卷积使小单子范畴上的函子成为闭单子范畴（@thm:cody-day）。它的幺半群是松单子函子（@thm:cody-day-monoids）。对 species 而言，它把一个集合分成两部分（@prop:cody-species）。
- 单子函子$\mathcal{A} \to \mathcal{E}$可扩展到$\mathcal{A}$上的预层，且在同构意义下方式是唯一的，如果该扩展保持余极限（@thm:cody-day-universal）。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\int_c T(c, c)$, $\int^c T(c, c)$ | $T$的端与余端 | @sec:cody-ends |
| $S \cdot E$ | $E$的若干拷贝的余积，集合$S$的每个元素对应一个拷贝 | @sec:cody-co-yoneda |
| $W \otimes_{\mathcal{C}} F$ | 预层$W$与函子$F$的张量积 | @sec:cody-tensor |
| $Q \circ P$ | 两个 profunctor 的复合 | @sec:cody-profunctors |
| $H_{\mathcal{A}}$ | $\mathcal{A}$的单位 profunctor，即它的 hom 函子 | @sec:cody-profunctors |
| $F_*$ | 函子$F$的 profunctor$(b, a) \mapsto \mathcal{B}(b, F(a))$ | @sec:cody-profunctors |
| $F^*$ | 函子$F$的 profunctor$(a, b) \mapsto \mathcal{B}(F(a), b)$ | @sec:cody-profunctors |
| $\operatorname{Kar}(\mathcal{C})$ | $\mathcal{C}$的 Karoubi 包络 | @sec:cody-karoubi |
| $\mathcal{C}^{\oplus}$ | $\mathcal{C}$中对象的有限序列构成的范畴，态射为矩阵 | @sec:cody-karoubi |
| $F * G$ | $F$与$G$的 Day 卷积 | @sec:cody-day |
| $x * y$ | $F * G$的生成元，属于$x \in F(a)$和$y \in G(b)$ | @sec:cody-day |
| $J$ | Day 卷积的单位$\mathcal{A}(I, -)$ | @sec:cody-day |
| $\widehat{F}$ | 单子函子$F$到预层的扩展 | @sec:cody-universal |
