---
title: 本章小结
---

- 一个单子签名包含字母和方框，每个方框都有一个源词和一个目标词（@def:strd-signature）。弦图是有限多个层$(u, f, v)$组成的序列，这些层能够匹配（@def:strd-diagram）。
- 当一方框位于另一方框的右侧时，交换移动会交换这两个相邻的层；由词决定是否满足这一条件（@def:strd-interchange）。它涵盖源或目标为空的方框。
- 模去该移动所得的各图，构成签名@thm:strd-free上的自由严格单子范畴。
- 在任何单子范畴中，对源和目标的每一种加括号方式，一个图都恰有一个值（@thm:strd-value）。
- 图之间的等式在任何单子范畴中都成立（@cor:strd-sound），并且该移动可以找出在任何单子范畴中都成立的全部等式（@cor:strd-complete）。
- 渐进平面图的值在变形下不变（@thm:strd-joyal-street，已陈述）。
- 方框与等式构成一个严格单子范畴（@prop:strd-presentation）。标量通过每个方框，但不通过每条弦。
- 图的类是有限的，因此相等性是可判定的（@prop:strd-decidable）。对于上面的$a \to ()$到$() \to b$，它有3个图。
- 对于函子，区域是范畴。一个伴随是两条可以拉直的弯弦（@prop:strd-adjunction），它的单子律是一次移动和两个折线形移动。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\Sigma$ | 一个单子签名，字母为$S$，方框为$B$ | @sec:strd-diagrams |
| $s(f)$，$t(f)$ | 方框$f$的源和目标 | @sec:strd-diagrams |
| $(u, f, v)$ | 含有方框$f$的层，左边是词$u$，右边是$v$ | @sec:strd-diagrams |
| $x \cdot d \cdot y$ | 左边带有$x$的弦、右边带有$y$的弦的图$d$ | @sec:strd-diagrams |
| $d \sim e$ | $d$与$e$只相差有限多次交换移动 | @sec:strd-interchange |
| $\mathcal{D}(\Sigma)$ | 由$\Sigma$生成的自由严格单子范畴 | @sec:strd-interchange |
| $X_a$，$X_f$ | 赋值$X$中$a$的对象与$f$的态射 | @sec:strd-interchange |
| $d(X)$ | 在赋值$X$下图$d$的值 | @sec:strd-value |
| $d_{v, w}(X)$ | 从加括号的词$v$到$w$的$d$的值 | @sec:strd-value |
| $\sim_R$ | 图之间通过移动和$R$中的等式而建立的关系 | @sec:strd-calculus |
| $\mathcal{D}(\Sigma \mid R)$ | 由满足等式$R$的图构成的严格单子范畴 | @sec:strd-calculus |
