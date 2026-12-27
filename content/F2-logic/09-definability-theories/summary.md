---
title: 本章小结
---

- 在一个结构中，若一个公式（带或不带参数）能选出其元素，则称该集合是可定义的（@def:dfn-definable）。保持参数不变的自同构将可定义集合映射到自身（@thm:dfn-automorphism），这说明某些集合是不可定义的。
- 一个理论有模型并且能判定每个句子时，称其为完备的（@def:dfn-complete-theory）。$\operatorname{Th}(\mathfrak{A})$是完备的；一个理论是完备的，当且仅当它的模型都初等等价（@prop:dfn-complete-iff-equivalent）。
- 由往返法可知，任意两个没有端点的可数稠密线性序都同构（@thm:dfn-cantor）。
- 在可数语言中，若一个理论没有有限模型，并且在某个无穷基数上是范畴的，那么它是完备的（@thm:dfn-vaught）。所以$\mathrm{DLO}$、$\mathrm{ACF}_0$和$\mathrm{ACF}_p$都是完备的。
- 对有限关系语言，复制者赢得$n$轮厄伦费尔特–弗拉伊赛游戏，当且仅当两个结构在量词秩不超过$n$的句子上一致（@thm:dfn-ef）。大小至少为$2^n - 1$的线性序直到秩$n$都无法区分，所以“大小为偶数”不是一阶性质（@prop:dfn-even-not-definable）。
- $\mathrm{DLO}$具有量词消去（@thm:dfn-dlo-qe），并且有一个程序逐个消去量词（@alg:dfn-dlo-qe）。$(\mathbb{Q}, <)$的可定义子集是有限个点和区间的并，而$(\mathbb{N}, +)$的可定义子集是从某一点起呈周期性的集合。
- 一个解释在另一个结构内定义了一个结构的副本（@def:dfn-interpretation），并翻译句子（@prop:dfn-interpretation-transfer），它将可判定性单向传递，将不可判定性反向传递。
- $\mathrm{ACF}_p$的完备性和紧致性给出 Lefschetz 原理（@lem:dfn-lefschetz）。由此，一个$\mathbb{C}^n$上的单射多项式映射是满射，因为同样的结论在有限域上也成立（@prop:dfn-ax-grothendieck）。
