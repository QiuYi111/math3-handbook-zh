---
title: 本章小结
---

- 良序是严格的线性序，其中每个非空子集都有最小元（@def:wo-well-order）。有限线性序、$\mathbb{N}$、$\mathbb{N}$后接一个点，以及良序的字典序积（@prop:wo-lex-product）都是良序；$\mathbb{Z}$和$[0, 1]$中的有理数则不是（@ex:wo-not-well）。良序没有无限递减序列（@prop:wo-basic-facts）。
- @alg:wo-check判断有限关系是否为良序，是通过逐轮取最小元素来实现的。
- 序同构是递增的双射（@def:wo-isomorphism）。良序$W$的真初始段是某个点下方的段$W_a$（@def:wo-initial-segment，@prop:wo-segments-are-wa）。
- 一个良序到自身的递增映射具有$f(x) \ge x$（@lem:wo-increasing）。所以，没有良序与其某个段的子集同构（@prop:wo-no-segment-iso），且良序之间的同构是唯一的（@prop:wo-iso-unique）。
- 对于两个良序，其中一个与另一个同构，或与另一个的某个段同构，并且只有一种情形成立（@thm:wo-comparison）。证明把对应关系写成数对$(a, b)$的集合，其中$A_a \cong B_b$。@alg:wo-compare对有限序的情形说明了这一点。
- 序数是按$\in$良序的传递集（@def:wo-ordinal）。序数的每个元素都是序数，即它标出的那个段（@prop:wo-ordinal-elements）。序数按$\in$线性有序，即真包含关系（@prop:wo-ordinal-trichotomy）。每个非空序数集合都有最小元，每个序数集合都有上确界，即它的并（@prop:wo-sup）。
- 由替换公理，每个良序与恰好一个序数同构，这个序数称为它的序型（@thm:wo-ordinal-type，@def:wo-order-type）。
- $\alpha$的后继是$\alpha \cup \{\alpha\}$（@def:wo-successor）。每个序数都是$0$，即零、后继或极限（@def:wo-limit，@prop:wo-three-kinds）。最小的极限是$\omega$。
- 不存在所有序数的集合（@thm:wo-burali-forti），一个序数类是集合当且仅当它是有界的（@prop:wo-bounded）。
- 每一个可数线性序都嵌入在$\mathbb{Q}$（@thm:wo-countable-in-q）中。序数$\omega^2$、$\omega^n$和$\omega^\omega$是具有简单规则的有理数集合。可数序数构成序数$\omega_1$，即最小的不可数序数。
- 在 Mathlib 中，`IsWellOrder`是一个良序，`Ordinal.type`和`Ordinal.typein`给出序型，`ZFSet.IsOrdinal`是冯·诺伊曼的定义，`not_small_ordinal`是布尔巴基-福尔蒂悖论。
